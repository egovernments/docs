---
description: >-
  Install DIGIT 3.0 phase by phase, running each numbered script yourself and
  verifying the cluster between phases.
---

# Step-by-Step Installation

## Overview

This page runs the installation one phase at a time, with a verification check after each phase. It produces the same result as Quick Install.

Each phase is a numbered script in `DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts`. Every script is idempotent (a completed phase converges to a no-op when re-run) and prints the next command when it finishes.

## Pre-requisites

Complete the Prerequisites first. Phases 02 onwards read the connection settings that phase 01 saves to `scripts/.env`, so always start with Phase 01.

Placeholders on this page: `<key>` is your Secure Shell (SSH) private key, `<domain>` is the Domain Name System (DNS) name of the virtual machine (VM), and `<tag>` is a published image tag (`modulith-<sha>`).

## Use Cases

* Understand what each installation phase does.
* Inspect the cluster between phases.
* Recover or re-run a single phase.

## Steps

#### 1. Cluster

Installs k3s on the VM with Traefik disabled, because the platform uses ingress-nginx. It then opens an SSH tunnel to the Kubernetes application programming interface (API) on `127.0.0.1:16443`, writes a tunnel-ready kubeconfig to `~/modulith-kubeconfig.yaml`, and saves `SSH_KEY`, `DOMAIN`, `VM_USER` and `KUBECONFIG_PATH` to `scripts/.env`.

If Docker Hub credentials are available (`DOCKERHUB_USER`/`DOCKERHUB_TOKEN` or `~/.config/digit3/dockerhub.env`), it first writes the VM's `/etc/rancher/k3s/registries.yaml` so that image pulls are authenticated.

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
./01-cluster.sh <key> <domain>             # add a third argument if the VM user is not azureuser
```

**Verify:**

```bash
export KUBECONFIG=~/modulith-kubeconfig.yaml
kubectl get nodes                          # one node, STATUS Ready
```

Keep this kubeconfig in its own file rather than merging it into `~/.kube/config`, so that commands cannot accidentally target another cluster. The deploy wrapper refuses to run against the default kube context.

#### 2. Secrets

Creates (or reuses) the age key at `~/.config/sops/age/keys.txt`, registers its public recipient in `.sops.yaml`, and generates the per-environment secrets file `environments/azure-k3s-secrets.<domain>.yaml` with fresh random credentials, encrypted in place. An existing secrets file is never overwritten; its credentials are reused.

```bash
./02-secrets.sh
```

{% hint style="info" %}
**Warning:** Back up the age key at `~/.config/sops/age/keys.txt`. It is the only key to the secrets file.
{% endhint %}

The generated file contains database, MinIO, Keycloak database and administrator, hash-based message authentication code (HMAC), client-secret and Kafka KRaft credentials, plus placeholders for Simple Mail Transfer Protocol (SMTP), short message service (SMS) and the payment gateway, and empty Vault entries that phase 04 fills in. The script also ensures two conditions without which an installation fails:

* `db.password` and `db.flywayPassword` are the same value (both belong to the one `postgres` superuser);
* the Kafka KRaft cluster identifier (ID) never starts with `-` or `_`.

**Verify** (from the `scripts` directory):

```bash
ls ../../../environments/azure-k3s-secrets.<domain>.yaml
sops -d ../../../environments/azure-k3s-secrets.<domain>.yaml >/dev/null && echo "decrypts ok"
```

#### 3. Backbone

Deploys `backboneservices-helmfile.yaml`: `cluster-configs` (namespaces, ConfigMaps and Secrets) first, then cert-manager, ingress-nginx, PostgreSQL, Redis, MinIO, Kafka and Vault (Vault is initialised and unsealed in phase 04). On a fresh cluster, the first sync fails on cert-manager's ClusterIssuer because its webhook is not yet serving; the script detects this, waits for the webhook and re-syncs. It then creates the MinIO bucket that File Store uses, waits for PostgreSQL **and** Kafka to be ready, and creates the Keycloak database **and** role from the `kc-db` secret.

```bash
./03-backbone.sh
```

**Verify:**

```bash
kubectl get pods -n backbone               # kafka controller, redis, minio, ingress-nginx Running
kubectl get pods -n egov                   # postgresql-lts-0 Running
kubectl get pods -n cert-manager           # cert-manager, cainjector, webhook Running
```

#### 4. Vault

Re-syncs the HashiCorp Vault release that phase 03 installed, initialises it with a single unseal key (the unseal key and root token go straight into the encrypted secrets file, never onto disk), unseals it, enables the transit engine and AppRole authentication, and writes the AppRole credentials into the secrets file. Stored credentials are kept if they log in to this Vault instance and re-minted otherwise. Whenever it stores new credentials, it re-syncs `cluster-configs` so that the `vault-approle` Kubernetes secret is re-rendered (through the last deployed shape's helmfile, if a shape is already deployed).

```bash
./04-vault.sh
```

Skip this phase only if you do not want personally identifiable information (PII) encryption, and only after setting Vault off: `VAULT_ENABLED: "false"` under `byMember.individual` in `environments/bundle-defaults.yaml` for the bundle shapes, or `vault-enabled: "false"` in `environments/azure-k3s.yaml` for `per-service`. With Vault on and not deployed, the services that hold PII crash-loop at start-up.

**Verify:**

```bash
kubectl exec -n vault vault-0 -- vault status | grep -E 'Initialized|Sealed'   # Initialized true, Sealed false
```

See PII Encryption (Vault) for how services use Vault.

#### 5. Build images (optional)

Skip this phase when you use published images, which is the normal path. Run it only to build bundle images from your own digit3 tree; it builds them, loads them into the node's container runtime, and records the tag for phase 06.

```bash
./05-build.sh ~/Documents/digit3          # optional; local image build
```

See Build Images from Source.

#### 6. Deploy a shape

For bundle shapes and custom groupings, regenerates everything shape-specific from the shape's manifest (bundle charts, `<shape>-helmfile.yaml`, `environments/generated/<shape>-bundles.yaml.gotmpl` and `environments/generated/<shape>-service-hosts.yaml`); `per-service` uses its committed helmfile. It then:

1. stops if the local secrets file would change Secrets already in the cluster (set `ALLOW_SECRET_CHANGES=1` only for an intended rotation);
2. syncs the shape's helmfile with the image tag supplied as `DIGIT_TAG`;
3. waits for the rollouts and for Kong's Admin API to answer;
4. programs Kong's routes for the domain and its in-cluster hostnames;
5. records `scripts/.last-shape` and `scripts/.last-owners`, which phase 07 (and a later `04-vault.sh` re-run) read.

```bash
./06-deploy.sh ~/Documents/digit3 single-container <tag>   # or domain-bundles | per-service
```

When you omit the tag, phase 06 uses the tag recorded by `05-build.sh`.

**Verify:**

```bash
kubectl get pods -n egov                    # shape pods and kong-kong Running
kubectl get pods -n keycloak                # keycloak Running
```

<table><thead><tr><th width="186.53515625">Shape</th><th>Expected pods in egov</th></tr></thead><tbody><tr><td><code>single-container</code></td><td><code>dev-bundle</code>, Kong, PostgreSQL</td></tr><tr><td><code>domain-bundles</code></td><td><code>identity-bundle</code>, <code>notification-bundle</code>, <code>billing-bundle</code>, <code>admin-bundle</code>, Kong, PostgreSQL</td></tr><tr><td><code>per-service</code></td><td>16 service pods, Kong, PostgreSQL</td></tr></tbody></table>

Pods start only after their init container has migrated the public database schema, which takes one to four minutes depending on the shape.

#### 7. Seed and verify

Creates a tenant through the Account service (which creates the tenant's Keycloak realm and publishes the event every service turns into its tenant schema), waits until all 15 tenant-migrating services have finished, seeds the runtime lookups (one-time password (OTP) configurations for login and registration; ID generation templates `individual`, `registryId`, `BillNumber`, `ReceiptNumber` and `TxnID`; and the `sms-otp-login` notification template), and prints the tenant administrator's password **once**.

With `--verify` it also proves the Vault pipeline end to end: the API returns a plain-text mobile number, the database stores `vault:v1:` ciphertext with an HMAC blind index, and a per-tenant transit key exists in Vault.

```bash
./07-seed.sh "My Tenant" <admin-email> --verify
```

{% hint style="info" %}
**Warning:** Store the printed password immediately. A server-generated password would never be delivered, because SMTP is a placeholder in a fresh installation. Re-running phase 07 for an existing tenant reports "tenant already exists" and leaves the password unchanged.
{% endhint %}

Omit `--verify` if you skipped Vault. The optional third argument sets the administrator's phone number in E.164 format.

**Verify:** the script prints `verification PASSED` and three `PASS` lines.

#### 8. Mint an API token

Mints a bearer token that the Kong gateway accepts for a tenant user, and prints a sample `curl`. The tenant code is the tenant name in uppercase with spaces removed (`"My Tenant"` becomes `MYTENANT`).

```bash
./08-token.sh MYTENANT <admin-email>                      # password prompted silently
./08-token.sh MYTENANT <admin-email> '<password>'         # for scripts
```

See Post-Installation Checks for why the token must be minted this way.

## Sample Configuration

Each phase script takes these arguments:

<table><thead><tr><th width="129.1484375">Phase</th><th width="159.375">Script</th><th>Arguments</th></tr></thead><tbody><tr><td>01</td><td><code>01-cluster.sh</code></td><td><code>&#x3C;ssh-key> &#x3C;domain> [vm-user]</code></td></tr><tr><td>02</td><td><code>02-secrets.sh</code></td><td>none</td></tr><tr><td>03</td><td><code>03-backbone.sh</code></td><td>none</td></tr><tr><td>04</td><td><code>04-vault.sh</code></td><td>none</td></tr><tr><td>05 (optional)</td><td><code>05-build.sh</code></td><td><code>&#x3C;digit3-path> [manifest]</code></td></tr><tr><td>06</td><td><code>06-deploy.sh</code></td><td><code>&#x3C;digit3-path> &#x3C;shape or path/name.package.yaml> [tag]</code></td></tr><tr><td>07</td><td><code>07-seed.sh</code></td><td><code>&#x3C;tenant-name> &#x3C;email> [phone-E164] [--verify]</code></td></tr><tr><td>08</td><td><code>08-token.sh</code></td><td><code>&#x3C;TENANT-CODE> &#x3C;email> [password]</code></td></tr></tbody></table>

## Ongoing Operations

<table><thead><tr><th width="198.44921875">Situation</th><th>Action</th></tr></thead><tbody><tr><td>Vault pod restarted</td><td>Re-run <code>./04-vault.sh</code>. Vault reseals on every restart; the script detects the initialised state and only unseals it. PII encryption calls fail while Vault is sealed.</td></tr><tr><td>VM rebooted, or <code>kubectl</code> times out</td><td>Re-run <code>./01-cluster.sh &#x3C;key> &#x3C;domain></code> to re-open the tunnel.</td></tr><tr><td>New image tag</td><td>Re-run <code>./06-deploy.sh &#x3C;digit3> &#x3C;shape> &#x3C;new-tag></code>. See upgrade considerations.</td></tr><tr><td>Switch shapes</td><td>Uninstall the old shape's releases (<code>helm uninstall &#x3C;release> -n egov</code> for each), then <code>./06-deploy.sh &#x3C;digit3> &#x3C;new-shape> &#x3C;tag></code>. All shapes use the same <code>postgres</code> database with tenants separated by schema, so data remains in place.</td></tr><tr><td>New tenant</td><td><code>./07-seed.sh "Name" &#x3C;email></code>. Seeding includes the <code>individual</code> ID generation template; without it, creating individuals fails with <code>idgen 404 template not found</code>.</td></tr><tr><td>Custom grouping</td><td>See Custom Bundling. Phases 01 to 04 are identical.</td></tr></tbody></table>

If anything fails, see Troubleshooting.
