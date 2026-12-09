---
description: >-
  Install DIGIT 3.0 with Vault PII encryption on a single-node k3s VM with one
  command.
---

# Quick Install

## Overview

This page installs DIGIT 3.0 with a single command, `install.sh`. It is for anyone who wants a working installation without running each phase by hand. Follow it top to bottom.

`install.sh` runs every installation phase in order: cluster, secrets, backbone, Vault, deploy, and seed with verification. It prompts for anything you do not pass as a flag. It is a thin wrapper over the numbered phase scripts, which you can still run on their own (see Step-by-Step Installation). Every phase is idempotent, so re-running after any interruption is safe.

## Pre-requisites

Complete the Prerequisites: workstation tools, an Ubuntu 22.04 virtual machine (VM) with a Domain Name System (DNS) name and port 22 open, a Secure Shell (SSH) key, and both repositories cloned.

## Use Cases

* Install a working DIGIT 3.0 environment with one command, answering prompts as you go.
* Install without prompts, for example from a continuous integration (CI) pipeline, by passing every flag.
* Resume an interrupted installation: re-run the same command and the completed phases finish as no-ops.
* Install images you built yourself with `--local-images` (see Build Images from Source).

## Steps

#### 1. Choose a deployment shape

Decide how the 16 DIGIT 3.0 services are grouped into containers. Deploy exactly **one** shape at a time: all shapes publish the same ingress paths and Kong prefixes.

<table><thead><tr><th width="184.2734375">Shape (--shape)</th><th width="127.8671875">Containers</th><th>Description</th></tr></thead><tbody><tr><td><code>single-container</code></td><td>1</td><td>All 16 services in one Java virtual machine (JVM), about 0.5 GB. Smallest footprint. <strong>Recommended.</strong></td></tr><tr><td><code>domain-bundles</code></td><td>4</td><td>Identity, notification, billing and admin bundles. Scale each group separately.</td></tr><tr><td><code>per-service</code></td><td>16</td><td>Every service in its own pod (about 5 GB). Classic microservices.</td></tr><tr><td><code>&#x3C;path>/&#x3C;name>.package.yaml</code></td><td>your choice</td><td>A custom grouping. See Custom Bundling.</td></tr></tbody></table>

The earlier names `dev-bundle`, `domain-split` and `services` are still accepted as synonyms for `single-container`, `domain-bundles` and `per-service`. See Deployment Shapes for the trade-offs.

#### 2. Choose an image tag

Pick a published image tag of the form `modulith-<sha>`, built by the digit3 GitHub Actions pipeline. `<sha>` is the short hash of the digit3 commit the images were built from. To find one, list the tags of an image your shape uses on Docker Hub (for example [`egovio/dev-bundle` tags](https://hub.docker.com/r/egovio/dev-bundle/tags?name=modulith-) for `single-container`) and choose a `modulith-<sha>` tag without an `-amd64` or `-arm64` suffix. Not every commit has published images.

Before deploying, the installer checks that **every** image the chosen shape needs, and its `-db` migration image, exists on Docker Hub at that tag. It stops if any image is missing.

To deploy images you built yourself, see Build Images from Source and the `--local-images` flag.

#### 3. Run the installer

Change to the scripts directory:

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
```

Run the installer. In this interactive form, it prompts for the shape (a three-way menu), the digit3 path, the image tag and the tenant details:

```bash
./install.sh --key ~/path/to/ssh-key --domain my-digit.example.org
```

To run without prompts, pass every flag, as in the Sample Configuration.

After the image check and before the first phase runs, the installer prints its plan (shape, tag, domain, digit3 path, whether Vault is used, tenant and email). It does not pause for confirmation.

#### 4. Wait for the phases to complete

The installer runs these phases in order and prints the current phase as it goes. See What the installer runs for details.

```
preflight    verify every image the shape needs exists at --tag
01-cluster   k3s install + SSH tunnel + kubeconfig
02-secrets   age key, sops rule, encrypted secrets (fresh random passwords)
03-backbone  backbone sync + Keycloak database and role + MinIO bucket
04-vault     init/unseal, transit + AppRole, credentials into sops (skipped with --skip-vault)
06-deploy    chart generation + shape helmfile sync with DIGIT_TAG + Kong programming
07-seed      tenant (with admin password) + runtime seeds + Vault encryption verification (not with --skip-vault)
```

#### 5. Record the outputs

On success, the installer prints:

* the **tenant administrator's one-time password**. Store it now: Simple Mail Transfer Protocol (SMTP) is a placeholder in a fresh installation, so this output is the only place the password is delivered;
* the `export KUBECONFIG=...` line for using `kubectl` against the VM (by default `~/modulith-kubeconfig.yaml`);
* how to mint an application programming interface (API) token: `./08-token.sh <TENANT-CODE> <admin-email>`.

The tenant **code** is the tenant name in uppercase with spaces removed. For example, `"Demo Tenant"` becomes `DEMOTENANT`.

#### 6. Back up the encryption key

{% hint style="info" %}
**Warning:** Back up `~/.config/sops/age/keys.txt` to a safe location off your workstation. It is the only key that decrypts the secrets file, and the secrets file holds every generated credential, including Vault's unseal key and root token. If you lose this key, you cannot redeploy, unseal Vault after a restart, or recover the credentials.
{% endhint %}

#### 7. Verify the installation

Continue with Post-Installation Checks.

***

## Sample Configuration

A fully specified, non-interactive installation. This form is required for CI: when the installer is not attached to a terminal, a missing flag stops it with an error instead of waiting on a prompt.

```bash
./install.sh \
  --key    ~/path/to/ssh-key \
  --domain my-digit.example.org \
  --shape  single-container \
  --tag    modulith-<sha> \
  --digit3 ~/Documents/digit3 \
  --tenant "Demo Tenant" \
  --email  <admin-email>
```

#### Flags

<table><thead><tr><th width="152.46875">Flag</th><th width="383.24609375">Meaning</th><th>Prompted if omitted?</th></tr></thead><tbody><tr><td><code>--key</code></td><td>Path to the SSH private key for the VM.</td><td>Yes</td></tr><tr><td><code>--domain</code></td><td>The VM's host name, without <code>user@</code>.</td><td>Yes</td></tr><tr><td><code>--shape</code></td><td><code>single-container</code>, <code>domain-bundles</code>, <code>per-service</code>, or <code>&#x3C;path>/&#x3C;name>.package.yaml</code> for a custom grouping.</td><td>Yes (three-way menu, default <code>single-container</code>)</td></tr><tr><td><code>--tag</code></td><td>Published image tag (<code>modulith-&#x3C;sha></code>). Checked against Docker Hub before deploying.</td><td>Yes</td></tr><tr><td><code>--digit3</code></td><td>Path to your <code>digit3</code> checkout.</td><td>Yes</td></tr><tr><td><code>--tenant</code></td><td>Name of the tenant to seed. The tenant code is derived from it in uppercase.</td><td>Yes (default <code>Demo Tenant</code>)</td></tr><tr><td><code>--email</code></td><td>Tenant administrator's email address.</td><td>Yes (default <code>admin@example.org</code>)</td></tr><tr><td><code>--vm-user</code></td><td>SSH user on the VM.</td><td>No (default <code>azureuser</code>)</td></tr><tr><td><code>--skip-vault</code></td><td>Skip Vault. Personally identifiable information (PII) is then stored in plain text. You must first set Vault off in the environment files; see the warning below.</td><td>No</td></tr><tr><td><code>--local-images</code></td><td>The images were built on this workstation, not published. The image check uses the local Docker instead of Docker Hub, and right after phase 01 every image and its <code>-db</code> pair is loaded into the node's container runtime.</td><td>No</td></tr><tr><td><code>--hub-user</code> / <code>--hub-token</code></td><td>A Docker Hub account and <strong>read-only</strong> access token for authenticated pulls. Prefer <code>~/.config/digit3/dockerhub.env</code> or environment variables; see Prerequisites.</td><td>No</td></tr><tr><td><code>-h</code>, <code>--help</code></td><td>Print usage.</td><td>No</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** Vault is on by default. If you pass `--skip-vault` without first disabling it, the services that hold PII (otp and individual, or any bundle that contains individual) crash-loop at start-up. Before installing, set `VAULT_ENABLED: "false"` under `byMember.individual` in `environments/bundle-defaults.yaml` for the bundle shapes, or `vault-enabled: "false"` in `environments/azure-k3s.yaml` for `per-service`.
{% endhint %}

{% hint style="info" %}
**Warning:** Without Docker Hub credentials, pulls are anonymous and capped at 100 per hour per VM Internet Protocol (IP) address. A `per-service` installation needs 42 pulls, so repeating it within the hour fails with `429 Too Many Requests`.
{% endhint %}

### What the installer runs

<table><thead><tr><th width="108.23046875">Phase</th><th width="162.8046875">Script</th><th>What it does</th></tr></thead><tbody><tr><td>Preflight</td><td><code>install.sh</code></td><td>Resolves the shape, then confirms every image and its <code>-db</code> image exists at <code>--tag</code> on Docker Hub (or in the local Docker with <code>--local-images</code>).</td></tr><tr><td>01 Cluster</td><td><code>01-cluster.sh</code></td><td>Writes Docker Hub credentials to the VM if available, installs k3s with Traefik disabled, opens an SSH tunnel to the Kubernetes API on <code>127.0.0.1:16443</code>, writes <code>~/modulith-kubeconfig.yaml</code>, and saves the connection settings to <code>scripts/.env</code>.</td></tr><tr><td>02 Secrets</td><td><code>02-secrets.sh</code></td><td>Creates or reuses the age key, registers it in <code>.sops.yaml</code>, and generates the per-environment secrets file <code>environments/azure-k3s-secrets.&#x3C;domain>.yaml</code> with fresh random credentials, encrypted in place. Never overwrites an existing file.</td></tr><tr><td>03 Backbone</td><td><code>03-backbone.sh</code></td><td>Deploys the backbone, retrying through the known cert-manager webhook race; creates the MinIO bucket for File Store; waits for PostgreSQL and Kafka; creates the Keycloak database and role.</td></tr><tr><td>04 Vault</td><td><code>04-vault.sh</code></td><td>Deploys Vault, initialises it (keys go straight into the encrypted secrets file), unseals it, enables the transit engine and AppRole, stores the AppRole credentials and renders the <code>vault-approle</code> secret. Skipped with <code>--skip-vault</code>.</td></tr><tr><td>06 Deploy</td><td><code>06-deploy.sh</code></td><td>For bundle shapes and custom groupings, generates the shape's helmfile, bundle charts, bundle values and <code>egov-service-host</code> map from its manifest (<code>per-service</code> uses its committed helmfile); checks that the local secrets match the cluster; syncs the shape with the image tag supplied as <code>DIGIT_TAG</code>; waits for Kong's Admin API and programs Kong's routes.</td></tr><tr><td>07 Seed</td><td><code>07-seed.sh</code></td><td>Creates the tenant (its Keycloak realm and database schema), waits until all 15 tenant-migrating services (every service except Account) have created their tables, seeds one-time password (OTP) configurations, identifier (ID) generation templates and the OTP short message service (SMS) template, prints the administrator password once, and (with <code>--verify</code>, which <code>install.sh</code> passes unless you use <code>--skip-vault</code>) proves the Vault PII pipeline end to end.</td></tr></tbody></table>

`05-build.sh` is **not** run by `install.sh`. It is the optional path for building images from your own digit3 tree; the stock shapes pull the published images. See Build Images from Source.

Phase 06 generates its output deterministically, so a stock shape leaves the repository unchanged; a custom grouping also gets an overlay file holding only the domain. The domain comes from `scripts/.env`, and image tags come only from `DIGIT_TAG`.

### If a phase fails

The installer stops at the failing phase and prints the exact command to resume. To recover:

1. Find the symptom in Troubleshooting and apply the fix.
2. Either re-run the same `./install.sh ...` command (earlier phases complete as no-ops) or run only the failed phase script.

{% hint style="info" %}
**Note:** The most common transient failure is a dropped SSH tunnel: `kubectl` reports `TLS handshake timeout` or `connection refused 127.0.0.1:16443` mid-run. Re-open it with `./01-cluster.sh <key> <domain>`, then continue.
{% endhint %}

## Summary

<table><thead><tr><th width="124.1171875">Step</th><th>What to do</th></tr></thead><tbody><tr><td>Prepare</td><td>Complete the Prerequisites.</td></tr><tr><td>Choose</td><td>Pick a shape and a published <code>modulith-&#x3C;sha></code> tag.</td></tr><tr><td>Run</td><td><code>./install.sh</code> with flags, or interactively.</td></tr><tr><td>Record</td><td>Store the one-time administrator password and the <code>KUBECONFIG</code> path.</td></tr><tr><td>Back up</td><td>Copy <code>~/.config/sops/age/keys.txt</code> off the workstation.</td></tr><tr><td>Verify</td><td>Follow Post-Installation Checks.</td></tr></tbody></table>
