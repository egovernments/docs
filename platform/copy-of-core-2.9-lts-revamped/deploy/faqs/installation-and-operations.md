---
description: >-
  Questions about sizing, installing, securing, upgrading and operating DIGIT
  3.0
---

# Installation & Operations

Answers to common questions about installing and running DIGIT 3.0 environments. For symptom-by-symptom fixes, see [Troubleshooting](../setup-digit/troubleshooting.md).

### Planning

<details>

<summary>What hardware do I need?</summary>

One Ubuntu 22.04 virtual machine (VM) with at least 8 virtual central processing units (vCPUs), 16 GB of random-access memory, or RAM (32 GB recommended), and a 100 GB disk. The service memory depends on the shape you choose: about 0.5 GB for `single-container`, about 1.3 GB for `domain-bundles` and about 5 GB for `per-service`. The backbone (PostgreSQL, Kafka, Keycloak, Vault and others) is the same in every shape. See [Prerequisites](../setup-digit/pre-requisites.md).

</details>

<details>

<summary>Which deployment shape should I choose?</summary>

Start with `single-container`. It runs all the services in one Java Virtual Machine (JVM) and has the smallest footprint. Choose `domain-bundles` when you want to scale the identity, notification, billing and admin groups independently, and `per-service` when you need classic microservice isolation and have the capacity for it. Because every shape exposes the same application programming interfaces (APIs), you can change shape later. See [Deployment Shapes](../../design/architecture/deployment-shapes.md).

</details>

<details>

<summary>Can I run more than one shape on the same cluster?</summary>

No. All shapes publish the same ingress paths, so deploy exactly one at a time. To switch, uninstall the old shape's releases and deploy the new one. The data stays in place because every shape uses the same database, with tenants separated by schema. See [Post-Installation Checks](../setup-digit/post-installation-checks.md).

</details>

<details>

<summary>Can I group the services my own way?</summary>

Yes. Write a `<name>.package.yaml` manifest that assigns services to bundles and passes its path to `install.sh --shape`. The installer generates the helmfile, the bundle charts and the service-host map from it. See [Custom Bundling](../setup-digit/custom-bundling.md).

</details>

<details>

<summary>Do I need a Kubernetes cluster already?</summary>

No. Phase 01 installs k3s on the VM and opens a Secure Shell (SSH) tunnel to its API, so you never expose port 6443. All you provide is the VM, a Domain Name System (DNS) name and an SSH key.

</details>

<details>

<summary>Which ports must be open?</summary>

Only port 22 to install. Open ports 80 and 443 when you want public access with Let's Encrypt certificates. Never expose the Kubernetes API, which is reached through the SSH tunnel. See [Prerequisites](../setup-digit/pre-requisites.md).

</details>

***

### Installing

<details>

<summary>Is it safe to re-run the installer?</summary>

Yes. Every phase is idempotent. If a phase fails, the installer stops and prints the exact command to resume. Re-running `install.sh` skips the work that is already done, or you can run the failed phase script on its own. See [Quick Install](../setup-digit/quick-install.md).

</details>

<details>

<summary>Can I run the installation unattended, for example in CI?</summary>

Yes, for example, in continuous integration (CI). Pass every flag (`--key`, `--domain`, `--shape`, `--tag`, `--digit3`, `--tenant`, `--email`). In non-interactive use, a missing flag causes an error instead of a prompt that would hang.

</details>

<details>

<summary>Which image tag should I install?</summary>

Use a published `modulith-<sha>` tag. The installer checks before starting that every image the shape needs exists on Docker Hub at that tag. If you built the images yourself, pass `--local-images`. See [Build Images from Source](../customise-digit/build-images-from-source.md).

</details>

<details>

<summary>The installation fails with <code>429 Too Many Requests</code> while pulling images.</summary>

Anonymous Docker Hub pulls are limited to 100 per hour per Internet Protocol (IP) address, and a `per-service` installation pulls 42 images. Provide any Docker Hub account with a **read-only** access token, preferably in `~/.config/digit3/dockerhub.env`. See [Prerequisites.](../setup-digit/pre-requisites.md)

</details>

<details>

<summary>kubectl reports <code>TLS handshake timeout</code> or <code>connection refused 127.0.0.1:16443</code> in the middle of a run.</summary>

The SSH tunnel to the cluster dropped. Re-run `./01-cluster.sh <key> <domain>` to restore it, then continue from the failed phase.

</details>

<details>

<summary>Can I install without Vault?</summary>

Yes, with `--skip-vault`, but personally identifiable information (PII) is then stored **unencrypted**. Before you install, set `VAULT_ENABLED` to `'false'` under `byMember.individual` in `environments/bundle-defaults.yaml` (bundled shapes), or `vault-enabled` to `"false"` on the `otp` and `individual` charts (`per-service`). Do this only for development or evaluation environments. See [PII Encryption (Vault)](../configure-digit/personal-identifier-information-pii-encryption-vault.md).

</details>

<details>

<summary>Where do I find the tenant administrator's password?</summary>

Phase 07 prints it **once** when it creates the tenant. Email delivery is not configured by default, so this is the only way it is delivered. Store it in a password manager straight away.

</details>

***

### Security and secrets

<details>

<summary>Where are the platform's secrets kept?</summary>

Phase 02 generates fresh random credentials and stores them in an environment secrets file encrypted with SOPS and an age key. Phase 04 adds Vault's unseal key and credentials to the same file. The cluster's Kubernetes Secrets are rendered from it.

</details>

<details>

<summary>What must I back up?</summary>

Above all, `~/.config/sops/age/keys.txt`. It is the **only** key to the encrypted secrets file, including Vault's unseal key. Without it you cannot redeploy, unseal Vault after a restart, or recover any credential. Also keep the encrypted secrets file and `scripts/.env`. See [Post-Installation Checks](../setup-digit/post-installation-checks.md).

</details>

<details>

<summary>How do I get an API token for testing?</summary>

Run `./08-token.sh <TENANT-CODE> <email>` from the scripts directory. It returns a token issued by the tenant's realm, which you send as `Authorization: Bearer <token>` together with `X-Tenant-ID: <TENANT-CODE>`. See [Post-Installation Checks](../setup-digit/post-installation-checks.md).

</details>

<details>

<summary>Should I enable a fixed or default OTP?</summary>

Not in production. A default one-time password (OTP) is accepted for **any** user at verification; it is a master code, not a fallback for failed sends. Keep it for local development or demonstrations only, and never set it in an internet-facing environment.

</details>

***

### Operating and upgrading

<details>

<summary>How do I upgrade to a new image tag?</summary>

Run phase 06 again with the new tag from the same DIGIT-DevOps checkout you installed from. Then migrate the existing tenant schemas if the new tag adds database migrations. See Upgrades and redeployment.

</details>

<details>

<summary>After an upgrade, tenant calls fail with <code>column … does not exist</code> while public calls work.</summary>

Service init containers migrate only the `public` schema. Existing tenant schemas are migrated only when a tenant-created event arrives. Call the internal migration endpoint for each existing tenant: once per bundle in the bundle shapes, or once per service in the per-service shape. See Migrate existing tenant schemas.

</details>

<details>

<summary>A redeploy fails Flyway validation with a checksum mismatch.</summary>

A migration file shipped in the image was changed after your database applied it. Update the stored checksum for that version, as `flyway repair` would. Fresh databases are unaffected. See Flyway checksum mismatches.

</details>

<details>

<summary>A rollout never finishes: <code>exceeded its progress deadline</code>, with old and new pods both present.</summary>

Single-replica deployments roll out with `maxUnavailable: 0`, so the new pod must be scheduled before the old one stops. On a node with no spare CPU **requests**, the new pod cannot be scheduled. As a one-time unblock, delete the deployment's old ReplicaSet and keep the new one. See [Troubleshooting](../setup-digit/troubleshooting.md).

</details>

<details>

<summary>A sync fails with <code>UPGRADE FAILED: conflict … with "kubectl-set"</code>.</summary>

A manual `kubectl set env` or `kubectl set image` owns those fields, and Helm's server-side apply will not take them over. Remove the manual change (`kubectl set env … NAME-`), sync again, and make permanent changes through the Helm values instead.

</details>

<details>

<summary>With a real email provider, admin login fails with "Invalid username or password" even though the OTP email arrives.</summary>

The OTP sign-in flow sends the message synchronously. If the provider takes longer than Keycloak's Hypertext Transfer Protocol (HTTP) client timeout, Keycloak gives up first. Keep Keycloak's `HTTP_CLIENT_REQUEST_TIMEOUT_MS` above the provider's send time and below the OTP service's own notification timeout. The default charts set 14000 ms.

</details>

<details>

<summary>SMS messages are "sent" according to the logs but never reach the phone (India).</summary>

Under India's Distributed Ledger Technology (DLT) regulations, operators deliver only the registered template text. Make the Short Message Service (SMS) templates match your approved DLT template exactly. Updating a template creates a new version, while OTP requests version `v1`, so to change the wording, delete every version and create it again. See [Notifications & Templates](../configure-digit/notifications-and-templates.md).

</details>

<details>

<summary>How do I change the domain after installation?</summary>

The installation scripts provide no domain-change procedure. Phase 01 records the domain in `scripts/.env`; `deploy.sh` passes it to every release as `global.domain` (ingress hosts, Keycloak client redirect uniform resource identifiers (URIs), service uniform resource locators (URLs)), and the per-environment secrets file is named after it (`environments/azure-k3s-secrets.<domain>.yaml`). A realm created under the old domain keeps the old redirect URIs, so update its admin, citizen and employee clients (`redirectUris`, `webOrigins`, `post.logout.redirect.uris`). A mismatch shows up at login as Keycloak's "Invalid parameter: redirect\_uri".

</details>
