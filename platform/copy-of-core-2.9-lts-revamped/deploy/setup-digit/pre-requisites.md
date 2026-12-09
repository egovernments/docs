---
description: >-
  Workstation tools, virtual machine sizing, network and DNS, SSH access, Docker
  Hub credentials and repositories you need before installing DIGIT 3.0.
---

# Pre-requisites

## Overview

This page lists everything you must have in place before you run the installer. Complete every section before you start.

The installation scripts run on your **workstation** (a macOS or Linux machine) and drive a single Ubuntu **virtual machine (VM)** over Secure Shell (SSH). You need:

* the workstation tools listed below;
* one Ubuntu 22.04 VM with a Domain Name System (DNS) name;
* an SSH private key that can log in to the VM;
* (recommended) a Docker Hub account with a read-only access token;
* local clones of the `DIGIT-DevOps` and `digit3` repositories.

## Workstation Tools

Install these on the machine you run the installation **from**, not on the VM.

<table><thead><tr><th width="185.68359375">Tool</th><th width="150.3671875">Version</th><th>Needed for</th></tr></thead><tbody><tr><td><code>kubectl</code></td><td>any current</td><td>All phases</td></tr><tr><td><code>helm</code></td><td>v4</td><td>All phases</td></tr><tr><td><code>helmfile</code></td><td>v1.7 or later</td><td>All phases</td></tr><tr><td><code>sops</code></td><td>any current</td><td>Encrypting and decrypting the secrets file</td></tr><tr><td><code>age</code></td><td>any current</td><td>The encryption key used by <code>sops</code></td></tr><tr><td><code>jq</code></td><td>any current</td><td>Inspecting JavaScript Object Notation (JSON) output during checks</td></tr><tr><td><code>python3</code> with <code>pyyaml</code> and <code>requests</code></td><td>3.x</td><td>Scripts, Kong programming</td></tr><tr><td><code>ssh</code>, <code>curl</code>, <code>openssl</code></td><td>any current</td><td>Reaching the VM, the image preflight and generating secrets (preinstalled on macOS and most Linux distributions)</td></tr><tr><td><code>docker</code> with <code>buildx</code></td><td>any current</td><td>Only for building images locally</td></tr><tr><td>Java Development Kit (JDK) 25 (Temurin) and Maven 3.9 or later</td><td>—</td><td>Only for <a href="../customise-digit/build-images-from-source.md">building images from source</a></td></tr></tbody></table>

{% hint style="info" %}
**Note:** The three stock deployment shapes use **published images** from Docker Hub. You do not need Docker, a JDK or Maven unless you build images yourself.
{% endhint %}

#### macOS

Install with Homebrew:

```bash
brew install kubernetes-cli helm helmfile sops age jq
pip3 install pyyaml requests
# Optional, only for building images locally:
# brew install --cask docker    # start Docker Desktop once so the daemon runs
```

If `pip3` refuses with `externally-managed-environment` (Homebrew Python), install the two packages in a virtual environment instead (`python3 -m venv ~/.venvs/digit3 && source ~/.venvs/digit3/bin/activate && pip install pyyaml requests`) and keep it activated when you run the scripts.

#### Ubuntu

Install `kubectl`, `helm`, `helmfile`, `sops`, `age`, `jq`, `docker.io` and `docker-buildx` (`05-build.sh` runs `docker buildx build`), `python3-yaml` and `python3-requests` from your package manager or from each project's release page. For example:

```bash
sudo apt-get update
sudo apt-get install -y jq python3-yaml python3-requests docker.io docker-buildx   # docker-buildx is in jammy-updates
# kubectl, helm (v4), helmfile (v1.7+), sops and age: install from each project's release page
```

#### Verify the toolchain

```bash
for t in kubectl helm helmfile sops age jq ssh curl openssl docker python3; do command -v $t || echo "MISSING $t"; done
python3 -c "import yaml, requests; print('python deps ok')"
helm version --short          # expect v4.x
helmfile --version            # expect v1.7 or later
```

The scripts do not check for these tools up front; a missing tool makes the phase that needs it fail, so run this check before you start.

## Virtual Machine

Provision one VM before you start. This is the only manual infrastructure step.

<table><thead><tr><th width="251.89453125">Item</th><th>Requirement</th></tr></thead><tbody><tr><td>Operating system</td><td>Ubuntu 22.04</td></tr><tr><td>Central processing unit (CPU)</td><td>8 virtual CPUs (vCPUs) or more</td></tr><tr><td>Memory</td><td>16 GB minimum; 32 GB recommended</td></tr><tr><td>Disk</td><td>100 GB</td></tr><tr><td>Login user</td><td>A user that your SSH key can log in as, with passwordless <code>sudo</code> (the scripts run <code>sudo</code> over non-interactive SSH). The scripts default to <code>azureuser</code>; pass <code>--vm-user</code> (or the third argument of <code>01-cluster.sh</code>) for a different user.</td></tr></tbody></table>

The installer installs k3s on the VM for you. k3s provides the default `local-path` storage class and a built-in load balancer that gives the ingress controller the node's Internet Protocol (IP) address on ports 80 and 443, so you need no extra storage or load-balancer setup.

#### Sizing by deployment shape

The same VM baseline applies to every shape. What changes is how much memory the DIGIT 3.0 services themselves use; the backbone (PostgreSQL, Kafka, Redis, MinIO, cert-manager, ingress-nginx and Vault) and Keycloak are the same in every shape.

<table><thead><tr><th width="164.46484375">Shape</th><th width="99.55078125">Service containers</th><th width="243.984375">Measured service memory</th><th>Notes</th></tr></thead><tbody><tr><td><code>single-container</code></td><td>1</td><td>about 0.5 GB</td><td>Smallest footprint; recommended starting point.</td></tr><tr><td><code>domain-bundles</code></td><td>4</td><td>about 1.3 GB across the four Java virtual machines (JVMs)</td><td>Scale each domain group separately.</td></tr><tr><td><code>per-service</code></td><td>16</td><td>about 5 GB</td><td>Classic microservices; needs the most headroom. Prefer the 32 GB VM.</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** Kubernetes schedules pods on CPU **requests**, not on actual usage. On a VM with fewer vCPUs than recommended, pods can stay `Pending` with `Insufficient cpu` even though the node is mostly idle, especially after you add the License & Permits overlay. Stay at 8 vCPUs or more.
{% endhint %}

See Deployment Shapes for the trade-offs between shapes.

## Network, DNS & Ports

1. Map the VM's public IP address to a DNS name, for example `my-digit.example.org`. You pass this name to the installer as `--domain` (hostname only, no `user@`).
2. Open the ports below in the VM's firewall or network security group.

<table><thead><tr><th width="118.41796875">Port</th><th width="152.3203125">When</th><th>Why</th></tr></thead><tbody><tr><td>22 (SSH)</td><td>Now</td><td>The scripts install k3s, open the application programming interface (API) tunnel, load images and run in-cluster calls over SSH.</td></tr><tr><td>80 and 443</td><td>Later, when you want public access</td><td>cert-manager obtains Let's Encrypt certificates through an HTTP-01 challenge, and the ingress serves the platform publicly. Everything in the installation works without them.</td></tr><tr><td>6443</td><td>Do not open</td><td>The Kubernetes API is reached through an SSH tunnel on your workstation (<code>127.0.0.1:16443</code>), so it never needs to be exposed.</td></tr></tbody></table>

## SSH Key

You need an SSH **private key** on your workstation to log in to the VM. The scripts use it for every remote operation, and `01-cluster.sh` records its absolute path in `scripts/.env` for later phases.

```bash
ssh -i ~/path/to/ssh-key azureuser@my-digit.example.org 'hostname'
```

If this command prompts for a password or fails, fix SSH access before you continue.

## Docker Hub Credentials (recommended)

The DIGIT 3.0 images are public (`egovio/*`), but Docker Hub limits **anonymous** pulls to 100 per hour per source IP. A `per-service` installation pulls 42 images, so a second installation from the same VM within the hour fails with `429 Too Many Requests`. Any Docker Hub account with a **read-only access token** lifts this limit; the images themselves stay public.

When credentials are available, `01-cluster.sh` writes them to `/etc/rancher/k3s/registries.yaml` on the VM (mode `600`) before k3s starts, so that the node's container runtime pulls as an authenticated user. The token travels to the VM over standard input, never on a command line.

Provide the credentials in one of these ways, in order of preference:

#### 1. A private file on your workstation (preferred)

The scripts source this file automatically.

```bash
mkdir -p ~/.config/digit3
cat > ~/.config/digit3/dockerhub.env <<'EOF'
DOCKERHUB_USER=<dockerhub-user>
DOCKERHUB_TOKEN=<read-only-token>
EOF
chmod 600 ~/.config/digit3/dockerhub.env
```

#### 2. Environment variables

Export `DOCKERHUB_USER` and `DOCKERHUB_TOKEN` in the shell that runs the installer.

#### 3. Installer flags (least preferred)

`install.sh --hub-user <dockerhub-user> --hub-token <read-only-token>`.

{% hint style="info" %}
**Warning:** A token passed as a command-line flag is visible in the process list (`ps`) to every user on the workstation for the whole installation. Use the file or environment variables instead, and always create a **read-only** token.
{% endhint %}

## Clone Repositories

You need both repositories, side by side:

<table><thead><tr><th width="245.9375">Repository</th><th>Holds</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3"><code>egovernments/DIGIT-DevOps</code></a></td><td>Helm charts, environment files, the bundle chart generator and the installation scripts</td></tr><tr><td><a href="https://github.com/digitnxt/digit3"><code>digitnxt/digit3</code></a></td><td>Service source, the bundle manifests (<code>src/bundles/*.package.yaml</code>) and the Kong bootstrap (<code>src/services/kong/setup.py</code>)</td></tr></tbody></table>

```bash
cd ~/Documents        # or wherever you keep repositories
git clone -b modulith https://github.com/egovernments/DIGIT-DevOps.git
git clone -b modulith https://github.com/digitnxt/digit3.git
```

The installation scripts live in `DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts`.

## Checklist

<table><thead><tr><th width="217.015625">Item</th><th>Ready when</th></tr></thead><tbody><tr><td>Workstation tools</td><td>The verification loop prints no <code>MISSING</code> lines.</td></tr><tr><td>VM</td><td>Ubuntu 22.04, 8 vCPU, 16 to 32 GB random access memory (RAM), 100 GB disk.</td></tr><tr><td>DNS</td><td>Your domain resolves to the VM's public IP.</td></tr><tr><td>Ports</td><td>22 open; 80 and 443 planned for later.</td></tr><tr><td>SSH</td><td><code>ssh -i &#x3C;key> &#x3C;user>@&#x3C;domain></code> logs in without a password.</td></tr><tr><td>Docker Hub</td><td><code>~/.config/digit3/dockerhub.env</code> exists with a read-only token (recommended).</td></tr><tr><td>Repositories</td><td>Both cloned with the commands above.</td></tr></tbody></table>

Next: [Quick Install](quick-install.md) or [Step-by-Step Installation](step-by-step-installation.md).
