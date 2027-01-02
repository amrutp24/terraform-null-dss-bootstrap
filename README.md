# terraform-null-dss-bootstrap

Renders the script that installs [Dataiku DSS](https://www.dataiku.com/) on a
Linux host.

> This is an independent community project. It is not affiliated with,
> endorsed by or supported by Dataiku. Dataiku and Dataiku DSS are
> trademarks of Dataiku. DSS is Dataiku's software under Dataiku's licence:
> this module downloads it from Dataiku and contains none of it.

This module **creates no infrastructure and declares no provider**. It takes a
DSS version and some settings and gives back a shell script and a cloud-init
document. Where that runs is your choice, which is what keeps it usable on any
cloud, on bare metal, or in an image build.

```
┌─────────────────┐   install_script   ┌──────────────────┐   dataiku provider   ┌──────────────┐
│  this module    │ ─────────────────► │ compute you own  │ ───────────────────► │ projects,    │
│                 │                    │ VM / host / AMI  │                      │ code envs, etc │
└─────────────────┘                    └──────────────────┘                      └──────────────┘
```

Most people want one of the modules that already wires this to a platform:

| | |
| --- | --- |
| AWS | [`amrutp24/dss/aws`](https://registry.terraform.io/modules/amrutp24/dss/aws) |
| GCP | [`amrutp24/dss/google`](https://registry.terraform.io/modules/amrutp24/dss/google) |
| Azure | [`amrutp24/dss/azurerm`](https://registry.terraform.io/modules/amrutp24/dss/azurerm) |

Use this one directly when your target is not among them.

Terraform >= 1.5. No providers, so nothing to install and nothing to
authenticate against.

## Usage

```hcl
module "bootstrap" {
  source  = "amrutp24/dss-bootstrap/null"
  version = "~> 0.1"

  dss_version  = "15.0.0"
  license_json = var.dss_license_json
}
```

Then hand `module.bootstrap.install_script` to whatever runs it.

## Outputs

| Output | Use |
| --- | --- |
| `install_script` | The rendered script. Run it as root on a Linux host. |
| `cloud_init` | The same script as cloud-config, for targets that take cloud-init. |
| `api_key_path` | Where the bootstrap left the admin key, or null when `create_api_key` is off. |
| `data_dir`, `dss_port`, `url_path` | Echoed back so callers can build a URL and pick a disk mount point. |

`install_script` and `cloud_init` are marked sensitive, because a `license_json`
you pass in is rendered into both. Re-exporting either from your own root module
needs `sensitive = true` on your output, or the plan fails.

## Wiring it to a target

The script wants to run as root on a fresh Linux host with outbound HTTPS.
Every target below consumes the same output.

**Any cloud VM that takes cloud-init**

```hcl
user_data = module.bootstrap.cloud_init
```

**EC2**

```hcl
resource "aws_instance" "dss" {
  user_data = module.bootstrap.install_script
}
```

**Compute Engine**

```hcl
resource "google_compute_instance" "dss" {
  metadata_startup_script = module.bootstrap.install_script
}
```

**Azure**

```hcl
resource "azurerm_linux_virtual_machine" "dss" {
  custom_data = base64encode(module.bootstrap.cloud_init)
}
```

**A host you already have, over SSH**

```hcl
resource "terraform_data" "dss" {
  connection {
    host = var.dss_host
    user = var.ssh_user
  }

  provisioner "remote-exec" {
    inline = ["sudo bash -c '${module.bootstrap.install_script}'"]
  }
}
```

**Baking an image with Packer**

Write `install_script` to a file and use it as a shell provisioner, so instances
boot with DSS already installed rather than downloading two gigabytes each time.

## What the script does

Follows Dataiku's documented install order: create the service user, download
and unpack, install OS dependencies, run `installer.sh` as that user, register
the boot service, start DSS.

The script is idempotent, which matters because cloud-init re-runs on reboot: it
checks for an existing data directory and exits rather than reinstalling over a
live one. DSS never runs as root. With `create_api_key` left on, the script waits
for the backend to answer before calling `dsscli`, so minting the key does not
race startup.

## Changing the script under a running machine

The script runs once, at first boot. Changing an input later installs nothing
on a host that is already up, but the cloud still sees a different script, and
what it does about that depends on the resource:

| Resource | Attribute | A changed script |
|----------|-----------|------------------|
| `aws_instance` | `user_data` | Stops and starts the instance, or replaces it when `user_data_replace_on_change` is on |
| `google_compute_instance` | `metadata_startup_script` | Replaces the instance |
| `azurerm_linux_virtual_machine` | `custom_data` | Replaces the machine |

A replaced machine gets a new boot disk. If DSS keeps its data there, the data
goes with the old one. When you wire this module in yourself, tell Terraform to
leave the script alone once the machine exists:

```hcl
resource "google_compute_instance" "dss" {
  metadata_startup_script = module.bootstrap.install_script

  lifecycle {
    ignore_changes = [metadata_startup_script]
  }
}
```

Upgrading this module can change the script as well, without any input of
yours changing. 0.4.0 did that to callers with `containerized_execution` on:
it moved one block and reworded one message. 0.4.1 renders the 0.3.1 script
again for them, byte for byte, and two tests now pin the hash of the default
script and of the containerized execution one so that a release cannot change
either by accident.

## Containerized execution (Elastic AI)

Off by default. `containerized_execution = true` also prepares the host to run
[containerized execution](https://doc.dataiku.com/dss/latest/containers/index.html):

```hcl
module "bootstrap" {
  source  = "amrutp24/dss-bootstrap/null"
  version = "~> 0.1"

  dss_version             = "15.0.0"
  containerized_execution = true
  kubectl_version         = "v1.31.0"
}
```

| Variable | Default | What it does |
| --- | --- | --- |
| `containerized_execution` | `false` | Installs a Docker daemon, adds `dss_user` to the `docker` group, installs kubectl. |
| `kubectl_version` | `""` | kubectl release, e.g. `v1.31.0`. Empty takes the current `stable`. |
| `gcloud_registry_host` | `""` | Installs the gcloud CLI and runs `gcloud auth configure-docker <host>` as the DSS user. |
| `gke_cluster_name` | `""` | Installs the gcloud CLI and fetches a kubeconfig for this cluster, as the DSS user. |
| `gke_cluster_zone` | `""` | Zone for the above. Set both or neither; a plan with one fails. |
| `build_base_image` | `false` | Runs `dssadmin build-base-image --type container-exec` after DSS is installed. |

Docker comes from Docker's own install script rather than the distribution
package, because on the RHEL family `dnf install docker` gives you
podman-docker and Dataiku states plainly that DSS is not compatible with
podman.

Dataiku requires that "the `docker` command on the DSS machine must be fully
functional and usable by the user running DSS", including access to the socket,
but does not say how to arrange it. The socket is `root:docker` mode 0660 on a
stock install, so the module puts `dss_user` in the `docker` group. That happens
before DSS starts, on purpose: supplementary groups are fixed when a process
starts, so granting the group to an already-running backend does nothing until
someone restarts it.

The two GCP variables are gated separately from `containerized_execution`, and
from each other, so the module stays cloud-neutral. Nothing GCP-specific is
rendered unless you ask for it, and the same script still boots on EC2, on
Azure, on bare metal and inside a Packer build.

`build_base_image` is its own variable because it is slow and pushes large
images, but it requires `containerized_execution` and the plan fails without it.
The build needs the Docker socket, and this script creates the DSS user, so that
user can only join the `docker` group here: without it the build hits permission
denied whatever the machine image ships. Setting both costs a host that already
has Docker nothing, since the install is skipped when the `docker` command is
already present. It runs last, after DSS is installed and answering, and a
failure warns rather than aborting: nothing else in the script depends on it and
re-running it is one command. The GKE credential fetch warns for the same kind of reason: a
cluster that Terraform is still creating, or a service account that does not yet
have `container.clusters.get`, should not kill a boot that already downloaded
1.9 GB. Everything else in this section aborts the boot on failure, because a
host that comes up looking healthy with no Docker daemon only reveals that when
somebody runs a recipe days later.

### What this does not do

- **It does not configure DSS.** Nothing here creates the containerized
  execution config, the Kubernetes cluster, the node pools, the registry, the
  service account or its IAM. Those belong in your cloud module and in the
  `dataiku` provider. This module only prepares the host.
- **It does not manage the cluster.** `gke_cluster_name` fetches a kubeconfig
  for a cluster you already have. For EKS, `eks_tools` below installs what
  Dataiku's EKS plugin needs and the plugin does the rest. There is no
  equivalent for AKS: install the CLI yourself in your own user-data, or bake
  it into the image.
- **It assumes outbound internet.** `get.docker.com`, `dl.k8s.io`,
  `dl.google.com`, `awscli.amazonaws.com` and `github.com` are hardcoded,
  unlike `download_base_url`. An air-gapped host needs a machine image that
  already carries these tools; each install step is skipped when the command
  is already present, so that works.
- **It does not pin Docker.** kubectl and aws-iam-authenticator have version
  variables. kubectl needs one most, because it tolerates one minor version of
  skew from the cluster and will eventually stop talking to it.
- **It does not rerun on reboot.** The existing "DSS is already installed" guard
  exits before any of this, so a reboot does not reinstall Docker, and equally,
  turning `containerized_execution` on for an instance that is already up does
  nothing until you rebuild it or run the steps by hand.
- **It does not verify anything worked.** There is no post-install check that
  the DSS user can actually reach the socket.

## Amazon EKS tools

Off by default. `eks_tools = true` installs what
[Dataiku's EKS plugin](https://doc.dataiku.com/dss/latest/containers/eks/managed.html)
calls on the host, so that DSS can create an EKS cluster or attach to one:

```hcl
module "bootstrap" {
  source  = "amrutp24/dss-bootstrap/null"
  version = "~> 0.4"

  dss_version = "15.2.0"
  eks_tools   = true
}
```

| Variable | Default | What it does |
| --- | --- | --- |
| `eks_tools` | `false` | Installs kubectl, the AWS CLI (version 2) and aws-iam-authenticator. |
| `kubectl_version` | `""` | As above. Shared with `containerized_execution`. |
| `aws_iam_authenticator_version` | `""` | Release to install, e.g. `0.7.25`, without a leading v. Empty takes the newest. |

The plugin downloads eksctl itself, so that is not here. aws-iam-authenticator
is, because the plugin runs `aws-iam-authenticator version` before anything
else and stops when it is missing.

It does not need `containerized_execution`. Creating, starting, stopping and
attaching a cluster work without a Docker daemon on the host. Set both on a
host that will also run recipes in the cluster, since those need images built.

This installs tools and nothing else. The plugin uses the host's own
credentials, so on EC2 the instance needs a role that may do what you ask of
it. To let DSS create clusters that is the set of policies eksctl documents
as [its minimum](https://docs.aws.amazon.com/eks/latest/eksctl/minimum-iam-policies.html).

The three downloads give up and retry when a connection stalls for 30
seconds. A stalled download is not an error to curl, so without that a host
can wait on one for good.

Checked by running the block in Ubuntu 24.04 and AlmaLinux 9 containers, and
the same three tools at the same versions were on the host when DSS 15.2.0
created and deleted an EKS cluster through the plugin.

## Getting the API key out

The [`dataiku` provider](https://registry.terraform.io/providers/amrutp24/dataiku/latest)
needs an API key, and on a brand-new instance the only way to mint one without a
browser is on the host itself. With `create_api_key` set, the bootstrap runs
`dsscli api-key-create` and writes the result to `api_key_path` as JSON, mode
0600.

`dsscli` writes an array of one object rather than a bare object, so whatever
reads the file has to index into it:

```json
[{ "id": "...", "key": "...", "label": "terraform", "description": "Managed by Terraform" }]
```

```bash
sudo python3 -c 'import json;print(json.load(open("/var/lib/dataiku-terraform-key.json"))[0]["key"])'
```

Retrieving it is the one genuinely platform-specific step, so this module leaves
it to you. A cloud secret manager is the cleanest option: extend the script to
push the key into Secrets Manager, Secret Manager or Key Vault, then read it back
with that provider's data source, so nothing sensitive passes through Terraform
state. Fetching the file over SSH with a `remote-exec` or an `external` data
source works too.

Or skip it entirely. Set `create_api_key = false` and create a global API key
under Administration -> Security once the instance is up.

## Sizing

DSS drops into a low-memory mode below roughly 16 GB and says so in its logs.
The data directory holds every project and all configuration, so put it on a
persistent disk you back up, separate from the boot disk.

## Tests

```bash
terraform test
```

The module creates nothing, so every check happens at plan time against the
rendered script: no credentials, no cloud, no cleanup, and it runs in about a
second. Forty-nine cases, 86 assertions, covering the conditional blocks, the
reinstall guard, that the installer never runs as root, that the containerized
execution and EKS blocks are absent until asked for and correctly ordered when
they are, and that each variable validation actually fires on the input it is
meant to reject.

Assertions that name a command match line by line with everything from a `#`
onwards removed, so a comment mentioning the command cannot satisfy them. Two
weaker versions of that check passed against a script where the command had been
replaced by a comment naming it.

Two of those cases are regressions from real boots that failed after the 1.9 GB
download had already succeeded: a CRLF checkout turning the shebang into
`bash\r`, and package indexes stale enough that `install-deps.sh` could not find
a package that exists. Both are the kind of failure that only shows up on a real
machine, so both now have a test that fails without the fix.

## Licensing DSS

The `dataiku` provider talks to the DSS public REST API.

Dataiku's documentation says DSS
[requires a licence](https://doc.dataiku.com/dss/latest/operations/license.html).
The Free Edition one costs nothing and comes from the registration form DSS
shows on first start. Whether a given instance then serves the API depends
on the version and the licence, so check rather than assume. A registered
Free Edition of DSS 14.7.0, in Docker, answered it. An older `dataiku/dss`
container refused with `DSS API is not available with your Free Edition
license`.

The check that matters is whether the API answers at all:

```bash
curl -su "$DATAIKU_API_KEY:" "$DSS_URL/public/api/admin/general-settings/" -o /dev/null -w '%{http_code}'; echo
```

`200` means the provider will work. `401` is a bad key. A licence error names
itself in the body, and then you need a licence with API access.

There are two ways to give the instance a licence, and one of them keeps the
licence out of Terraform.

`license_json` takes the licence itself. It is simpler, and it is rendered
into the script, so it reaches instance metadata and Terraform state. Supply
it from a secret store rather than a file in your repository.

`license_fetch_command` takes a command the instance runs at boot, which must
print the licence on standard output. The instance writes the file itself, so
no licence material travels through Terraform: only the command does, and
that names where the licence lives rather than carrying one. Whatever it
needs to authenticate has to belong to the instance, which on AWS means an
instance profile and on GCP a service account, so the variable stays cloud
agnostic. For example, reading a SecureString parameter on AWS:

```hcl
license_fetch_command = "aws ssm get-parameter --name /dss/license --with-decryption --query Parameter.Value --output text"
```

A command that fails, or that prints something which is not JSON, leaves the
instance unlicensed rather than half configured, and says which in the boot
log. The opposite is worse: the installer takes any file it is given, and DSS
rejects a bad licence much later where the cause is no longer visible.

`license_json` wins if both are set, since it is the explicit value.

Neither removes the DSS login page. DSS always asks for credentials. What
they remove is the Free Edition registration form, which otherwise needs a
human in a browser on every rebuild. Whether your licence allows more than
one instance is between you and Dataiku, so check its terms before reusing
one.

## License

Mozilla Public License 2.0.
