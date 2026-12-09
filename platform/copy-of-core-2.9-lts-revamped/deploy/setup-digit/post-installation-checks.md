---
description: >-
  Verify a new DIGIT 3.0 installation, call an API through Kong, back up keys,
  enable TLS, and plan upgrades and redeployments.
---

# Post-Installation Checks

## Overview

This page is for the engineer who ran the installation and anyone who will operate it.

Run these checks after installing DIGIT 3.0 to confirm that the platform works and to prepare it for ongoing use. They cover the pods, an application programming interface (API) call, Keycloak, key backups, Transport Layer Security (TLS) and upgrades.

<table><thead><tr><th width="245.46875">Check</th><th>Purpose</th></tr></thead><tbody><tr><td>Pods and endpoints</td><td>Every workload is running and the gateway answers.</td></tr><tr><td>Token and API call</td><td>Authentication and authorisation work end to end.</td></tr><tr><td>Keycloak</td><td>You can administer identities.</td></tr><tr><td>Backups</td><td>You can recover the secrets.</td></tr><tr><td>TLS</td><td>The platform is safely reachable from the internet.</td></tr><tr><td>Upgrades</td><td>You know what a new image tag requires.</td></tr></tbody></table>

## Pre-requisites

A completed installation from Quick Install or Step-by-Step Installation. All commands assume:

```bash
export KUBECONFIG=~/modulith-kubeconfig.yaml
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
```

If `kubectl` times out, re-open the Secure Shell (SSH) tunnel with `./01-cluster.sh <key> <domain>`.

## Use Cases

* Confirm that a fresh installation works end to end.
* Prepare the platform for public access.
* Plan upgrades, redeployments and shape changes.

## Steps

#### 1. Verify pods and endpoints

**Check pod status**

```bash
kubectl get pods -A
```

Every pod should show `Running` (or `Completed` for one-off jobs) with all containers ready. Check these namespaces in particular:

<table><thead><tr><th width="201.8515625">Namespace</th><th>Expected workloads</th></tr></thead><tbody><tr><td><code>egov</code></td><td>The shape's service pods: Kong (<code>kong-kong</code>), PostgreSQL (<code>postgresql-lts-0</code>)</td></tr><tr><td><code>keycloak</code></td><td><code>keycloak</code></td></tr><tr><td><code>vault</code></td><td><code>vault-0</code> (unless you skipped Vault)</td></tr><tr><td><code>backbone</code></td><td>Kafka controller, Redis, MinIO, ingress-nginx</td></tr><tr><td><code>cert-manager</code></td><td>cert-manager, cainjector, webhook</td></tr></tbody></table>

If a pod is not running, describe it and read its logs, including the init container that runs database migrations:

```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --all-containers
```

**Check memory use**

```bash
kubectl top pods -n egov
```

For reference: about 430 Mi for the `single-container` shape's `dev-bundle`, and about 1.3 GB across the four `domain-bundles` Java virtual machines (JVMs).

**Check the gateway**

Kong's proxy is reached on its ClusterIP from the virtual machine (VM). Anonymous requests to a service prefix must return `401` (a token is required) and `/keycloak` must return `303` (a redirect):

```bash
KIP=$(kubectl get svc kong-kong-proxy -n egov -o jsonpath='{.spec.clusterIP}')
ssh -i <key> <vm-user>@<domain> \
  "curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: <domain>' http://$KIP:8000/idgen/"     # 401
ssh -i <key> <vm-user>@<domain> \
  "curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: <domain>' http://$KIP:8000/keycloak"   # 303
```

{% hint style="info" %}
**Note:** `kubectl port-forward` through the SSH tunnel is unreliable for data transfer. For in-cluster calls, run `curl` on the VM against the ClusterIP, as shown.
{% endhint %}

#### 2. Mint a token and call an API

Every request through Kong is authorised by a Keycloak-based plugin that performs a User-Managed Access (UMA) permission check against Keycloak's **in-cluster** uniform resource locator (URL). A working token must meet three conditions, each of which produces a distinct error when missed:

<table><thead><tr><th width="500.23046875">Requirement</th><th>Error when missed</th></tr></thead><tbody><tr><td>Issued by the cluster Domain Name System (DNS) URL that the plugin uses (<code>http://keycloak.keycloak.svc.cluster.local:8080/keycloak</code>), not the public URL or a ClusterIP.</td><td><code>401 "Token rejected by Keycloak"</code></td></tr><tr><td>Issued through the confidential <code>auth-server</code> client, not <code>admin-cli</code>.</td><td><code>403 "No roles found in token"</code></td></tr><tr><td>The user holds realm roles. Tenant administrators created by the Account service get <code>SUPERUSER</code> and <code>ADMIN</code>.</td><td>Authorisation denied</td></tr></tbody></table>

`08-token.sh` meets all three. It reads the Keycloak administrator credentials from the encrypted secrets file, fetches the realm's `auth-server` client secret, and mints the user token on the VM. Secret material travels over standard input and is never displayed.

```bash
./08-token.sh <TENANT-CODE> <admin-email>          # password prompted silently
```

It prints the token and a sample call. Run the call on the VM; the Sample Configuration shows its form.

Kong's header-enrichment plugin injects the user identity from the token, so `X-User-ID` is not needed on gateway calls; it is needed only on direct in-cluster calls that bypass Kong. See API Gateway (Kong) and Security & Identity.

#### 3. Log in to Keycloak

Keycloak is served under `/keycloak` on your domain. Once ports 80 and 443 are open and a certificate is issued (see step 5), open the administration console at `https://<domain>/keycloak/admin/`.

<table><thead><tr><th width="201.12890625">Account</th><th width="149.34375">Realm</th><th>Credentials</th></tr></thead><tbody><tr><td>Keycloak administrator</td><td><code>master</code></td><td><code>cluster-configs.secrets.kc-admin</code> in the encrypted secrets file</td></tr><tr><td>Tenant administrator</td><td><code>&#x3C;TENANT-CODE></code></td><td>The tenant administrator's email and the one-time password printed by phase 07</td></tr></tbody></table>

Read the Keycloak administrator credentials locally, without writing them to disk:

```bash
SECRETS=../../../environments/azure-k3s-secrets.<domain>.yaml
sops -d --extract '["cluster-configs"]["secrets"]["kc-admin"]["username"]' "$SECRETS"
sops -d --extract '["cluster-configs"]["secrets"]["kc-admin"]["password"]' "$SECRETS"
```

The core installation includes no end-user web interface; the root path routes to Kong. The License & Permits (LnP) user interfaces (UIs) are added by the LnP overlay. To manage users and roles, see Users, Roles & Access.

#### 4. Back up the keys

{% hint style="info" %}
**Warning:** `~/.config/sops/age/keys.txt` is the **only** key to the encrypted secrets file, which holds every generated credential, including Vault's unseal key and root token. Copy it to secure storage off the workstation now. Without it you cannot redeploy, unseal Vault after a restart, or recover any credential.
{% endhint %}

Also keep:

<table><thead><tr><th width="184.94921875">Item</th><th width="209.0234375">Where</th><th>Why</th></tr></thead><tbody><tr><td>Encrypted secrets file</td><td><code>environments/azure-k3s-secrets.&#x3C;domain>.yaml</code></td><td>It holds this environment's credentials. Redeploy from the checkout that holds it; phase 06 stops if a different file would change the cluster's Secrets.</td></tr><tr><td>Tenant administrator password</td><td>Printed once by phase 07</td><td>It cannot be displayed again.</td></tr><tr><td><code>scripts/.env</code></td><td>DIGIT-DevOps checkout</td><td>Records the key path, domain, VM user and kubeconfig path that all scripts use.</td></tr></tbody></table>

#### 5. Enable TLS and public access

The installation works without public ports: every check above runs over SSH. To serve the platform publicly:

1. Open ports **80** and **443** in the VM's firewall or network security group.
2. Wait for cert-manager's Automatic Certificate Management Environment (ACME) HTTP-01 solver pods (`cm-acme-http-solver-*`) to complete and for the certificates to be issued from the `letsencrypt-prod` ClusterIssuer.
3. Confirm that `https://<domain>/<service>` answers from outside (a `401` for an anonymous API call is the expected answer).

```bash
kubectl get certificates -A
kubectl get pods -A | grep cm-acme-http-solver     # should disappear once issued
```

{% hint style="info" %}
**Warning:** Let's Encrypt rate-limits certificate issuance. While no certificate is issued (for example because issuance is rate-limited), the ingress serves an untrusted fallback certificate. Services that call the platform through the public URL then fail with `PKIX path building failed`; in-cluster callers are unaffected.
{% endhint %}

## Sample Configuration

A call to a platform API through Kong, run on the VM with a token from `08-token.sh`:

```bash
curl -H "Authorization: Bearer <token>" -H "X-Tenant-ID: <TENANT-CODE>" \
     -H "Host: <domain>" http://<kong-proxy-cluster-ip>:8000/individual/v3/individuals
```

<table><thead><tr><th width="237.66796875">Header</th><th>Value</th></tr></thead><tbody><tr><td><code>Authorization</code></td><td><code>Bearer</code> and the token printed by <code>08-token.sh</code>.</td></tr><tr><td><code>X-Tenant-ID</code></td><td>The tenant code, for example <code>DEMOTENANT</code>.</td></tr><tr><td><code>Host</code></td><td>Your domain (<code>&#x3C;domain></code>).</td></tr></tbody></table>

## Upgrades & Redeployment

#### Deploy a new image tag

```bash
./06-deploy.sh <digit3-path> <shape> <new-tag>
```

Phase 06 regenerates the shape, checks that the local secrets match the cluster, syncs with the new `DIGIT_TAG` and re-programs Kong. Before you run it, check the points below.

<table><thead><tr><th width="253.1796875">Consideration</th><th>What to do</th></tr></thead><tbody><tr><td>Secrets drift</td><td>Run from the checkout the VM was installed from. Phase 06 stops with "secrets mismatch — nothing deployed" otherwise. Use <code>ALLOW_SECRET_CHANGES=1</code> only for an intended rotation.</td></tr><tr><td>Tenant schema migrations</td><td>See below. Required whenever the new tag adds migrations.</td></tr><tr><td>Flyway checksum mismatch</td><td>See below.</td></tr><tr><td>LnP overlay</td><td>Re-apply the LnP Kong routes after phase 06 if your overlay checkout does not do it; see Deploy License &#x26; Permits.</td></tr><tr><td>Rollout stuck on a full node</td><td>See Troubleshooting.</td></tr><tr><td>Changed <code>egov-service-host</code> keys</td><td>Rollout-restart the consumers; the values are read at pod start.</td></tr></tbody></table>

#### Migrate existing tenant schemas

Each service's init container migrates only the **public** schema. Existing tenant schemas are migrated only when a tenant-created event arrives, so migrations added in a new tag do not reach tenants that already exist. The symptom is tenant calls failing with `BadSqlGrammarException` or `column ... does not exist` while public calls work.

For every existing tenant, call the internal migration endpoint. It is deliberately not routed through Kong and is reachable only in the cluster. Its path depends on the shape:

**Bundle shapes**

One call per bundle and tenant migrates every bundled member service, in manifest order. Run it from inside the bundle pod:

```bash
kubectl exec -n egov deploy/<bundle> -- \
  curl -s -X POST http://localhost:8080/internal/migrate \
  -H 'X-Tenant-ID: <TENANT-CODE>'
```

For `domain-bundles`, repeat for each of the four bundles.

**Per-service**

One call per service that has new migrations and per tenant. The endpoint is under the service's context path. Run it from inside the service pod:

```bash
kubectl exec -n egov deploy/<service> -- \
  curl -s -X POST http://localhost:8080/<service>/internal/migrate \
  -H 'X-Tenant-ID: <TENANT-CODE>' -H 'Content-Type: application/json' \
  -d '{"tenantId":"<TENANT-CODE>"}'
```

The examples assume `curl` is available in the container. If it is not, call the same path from the VM against the pod's Service ClusterIP.

{% hint style="info" %}
**Note:** There is not yet a single platform-level upgrade step that migrates every tenant. Script these calls over your tenant list as part of each upgrade.
{% endhint %}

#### Flyway checksum mismatches

If a service's init container fails Flyway validation with a **checksum mismatch** on a migration your database applied earlier, the migration file shipped in the image was edited after you applied it. On a database that was migrated before such an edit, update the `checksum` column for the affected version in each `<schema>.<service>_schema` history table to the new Flyway checksum (this is what `flyway repair` does). Fresh databases are unaffected.

The init container's error names the version and both checksums (`Applied to database` and `Resolved locally`). Set the stored value to the `Resolved locally` one, for example:

```bash
kubectl exec -n egov postgresql-lts-0 -- psql -U postgres -c \
  "UPDATE <schema>.<service>_schema SET checksum = <resolved-locally-checksum> WHERE version = '<version>';"
```

{% hint style="info" %}
**Note:** Known affected migrations: Workflow versions `V20250909143100`, `V20250909143300`, `V20250909143400`, `V20250909143600` and `V20250909143700`, and Registry versions `V20251030002` to `V20251030005`.
{% endhint %}

#### Switch shapes

Shapes are mutually exclusive. Uninstall the old shape's releases first, then deploy the new one:

```bash
helm uninstall dev-bundle -n egov                         # example: leaving single-container
./06-deploy.sh <digit3-path> per-service <tag>
```

All shapes share the default `postgres` database, with tenants separated by schema, so data remains in place. See Deployment Shapes.

### Next steps

Configure the platform for your tenants: Configure, starting with Tenant Onboarding.
