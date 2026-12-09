---
description: >-
  Understand, enable or disable, and verify Vault Transit encryption of personal
  data (PII) in DIGIT 3.0.
---

# Personal Identifier Information (PII) Encryption (Vault)

## Overview

This page explains how DIGIT 3.0 protects personal data at rest with HashiCorp Vault's Transit engine, how the installer sets it up, how to switch it on or off, and how to prove it works. It is for operators and security reviewers.

Services that hold personally identifiable information (PII) encrypt selected fields through Vault **Transit** before writing them to PostgreSQL. Vault holds the keys; the database stores only ciphertext. Encryption protects personal data at rest if the database or its backups are exposed.

<table><thead><tr><th width="179.18359375">Service</th><th>What is protected</th></tr></thead><tbody><tr><td>Individual</td><td><code>mobileNumber</code>, <code>altContactNumber</code> and AADHAAR <code>identifierId</code> values are stored as <code>vault:v1:…</code> ciphertext. The mobile number is also stored as a keyed hash-based message authentication code (HMAC) hash (<code>hashedmobilenumber</code>), a blind index that mobile search and the uniqueness check match on.</td></tr><tr><td>One-time password (OTP)</td><td>The OTP destination (phone number or email address) is stored as Transit ciphertext. Lookups match on a keyed HMAC hash of the destination (<code>destination_hash</code>).</td></tr><tr><td>Registry</td><td>Optional: signs audit-log entries for data records with a per-tenant Transit key (<code>registry-&#x3C;tenant></code>) when <code>VAULT_ADDRESS</code> and <code>VAULT_TOKEN</code> are set. The installer's registry chart does not set them, so audit signing is off in a default installation. <code>VAULT_REQUIRED=true</code> makes Registry refuse to start without them.</td></tr></tbody></table>

Key facts:

* **One Transit key per tenant**, named after the tenant code and created automatically on the first encryption for that tenant.
* Reads decrypt back to plaintext, so the application programming interface (API) responses carry the original values.
* With Vault **disabled**, encryption is skipped, and values are stored in plaintext, but Individual still stores the HMAC hash of the mobile number for search, and OTP still stores the destination hash.
* Vault is **on by default** in the installer.

## Pre-requisites

* A DIGIT 3.0 installation made with the DIGIT-DevOps installer scripts (`deploy-as-code/helm/charts/digit3/scripts`).
* `kubectl` access to the cluster, and `sops` with the age key that decrypts the encrypted secrets file.
* For the API checks in Verify, `DIGIT_URL`, `TENANT` and `TOKEN` set as described in Tenant Onboarding.

## Use Cases

* Keep citizens' mobile numbers, identity numbers and OTP destinations encrypted at rest.
* Search individuals by mobile number without storing the number in plaintext.
* Switch encryption off for a development environment that has no Vault.
* Show security reviewers that stored personal data is ciphertext.

## Steps

#### 1. Decide whether to encrypt

Decide **before** you load production data. DIGIT 3.0 provides no procedure for converting rows already written in plaintext to ciphertext (or back) when you change the setting later, so treat the choice as fixed per environment.

#### 2. Set up Vault

`04-vault.sh` is idempotent and does the following:

1. Deploys Vault (release and namespace both `vault`).
2. Initialises it with a single Shamir key share (1-of-1), writing the unseal key and root token straight into the encrypted secrets file, never to disk.
3. Unseals it.
4. Enables the `transit` secrets engine and `approle` authentication.
5. Writes the `digit-transit` policy: `transit/encrypt/*`, `transit/decrypt/*`, `transit/sign/*`, `transit/verify/*`, `transit/keys/*` and `auth/token/renew-self`.
6. Creates the AppRole `digit-services` with a 720-hour token time to live (TTL) and a 2160-hour maximum.
7. Checks that the AppRole credentials stored in the secrets file can log in to **this** Vault, re-mints them if not, and re-renders the `vault-approle` secret.

```bash
cd deploy-as-code/helm/charts/digit3/scripts
./04-vault.sh
```

{% hint style="info" %}
**Warning:** Vault seals itself on every pod restart. While it is sealed, PII encrypt and decrypt calls fail (the services stay up). Re-run `04-vault.sh` after any Vault restart; it detects the initialised state and only unseals.
{% endhint %}

{% hint style="info" %}
**Warning:** The unseal key and root token live only in the encrypted secrets file. Back up that file and your age key. Losing them means losing access to every encrypted field. See Post-Installation Checks.
{% endhint %}

#### 3. Set the encryption flag

**Per-service shape**

Set `vault-enabled` to `"true"` or `"false"` on the `otp` and `individual` charts in your environment values, then redeploy.

**Bundle shapes**

Set `VAULT_ENABLED` on every bundle that holds Individual or OTP. The installer drives this from `byMember.individual` in `environments/bundle-defaults.yaml`; in the stock shapes OTP runs in the same bundle as Individual, so it picks up the same setting. Redeploy the bundle.

If Vault is enabled but not deployed or not reachable, OTP and Individual (or the bundle Java virtual machine (JVM) holding them) crash-loop in `VaultAuth`. Either deploy Vault with `04-vault.sh` or set the flags to `"false"`.

## Sample Configuration

The settings below control encryption in Individual and OTP.

| Property                                                     | Environment variable                             | Description                                                                                                                              |
| ------------------------------------------------------------ | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `individual.vault.enabled`                                   | `VAULT_ENABLED`                                  | Encrypt personal data with Vault Transit (default `false` in the service; `true` in the installer)                                       |
| `individual.vault.address`                                   | `VAULT_HOST`                                     | Vault address                                                                                                                            |
| `individual.vault.role-id`                                   | `VAULT_ROLE_ID`                                  | AppRole role identifier (ID), supplied through a secret                                                                                  |
| `individual.vault.secret-id`                                 | `VAULT_SECRET_ID`                                | AppRole secret ID, supplied through a secret                                                                                             |
| `individual.hmac-secret`                                     | `HMAC_SECRET`                                    | Key for the mobile-number blind index. **Required when Vault is enabled**; the service refuses to start without it.                      |
| `otp.vault.enabled`                                          | `VAULT_ENABLED`                                  | Same switch for OTP                                                                                                                      |
| `otp.vault.host`, `otp.vault.role-id`, `otp.vault.secret-id` | `VAULT_HOST`, `VAULT_ROLE_ID`, `VAULT_SECRET_ID` | Same connection settings for OTP                                                                                                         |
| `otp.hmac-secret`                                            | `HMAC_SECRET`                                    | Key for the OTP destination and OTP-code hashes (service default `change-me-secret`; the installer supplies the generated `hmac-secret`) |

In the installer, the charts read `vault-approle` and `hmac-secret` from Kubernetes secrets rendered by `cluster-configs` from the encrypted secrets file.

### Verify

#### With the seed script

`07-seed.sh` with `--verify` creates a test individual and proves the pipeline end to end:

```bash
./07-seed.sh "<tenant-name>" <admin-email> --verify
```

<table><thead><tr><th width="327.62109375">Check</th><th>Pass condition</th></tr></thead><tbody><tr><td>API returns plaintext mobile</td><td>The create response carries the mobile number as sent</td></tr><tr><td>Database stores <code>vault:v1</code> ciphertext and HMAC</td><td>The stored <code>mobilenumber</code> starts with <code>vault:v1:</code> and neither column contains the plaintext</td></tr><tr><td>Per-tenant Transit key exists in Vault</td><td><code>transit/keys</code> lists the tenant code</td></tr></tbody></table>

#### Manually

```bash
# Transit keys: expect one per tenant that has stored PII.
# The root token is piped from the secrets file, as the installer's vault_exec helper does,
# so it never appears in argv or on screen. Run from deploy-as-code/helm. The installer uses
# environments/azure-k3s-secrets.<domain>.yaml when it exists, otherwise environments/azure-k3s-secrets.yaml.
sops -d --extract '["vault-operator"]["root-token"]' environments/azure-k3s-secrets.<domain>.yaml | \
  kubectl exec -i -n vault vault-0 -- sh -c 'read -r T; VAULT_TOKEN="$T" vault list transit/keys'

# Stored values for one individual
kubectl exec -n egov postgresql-lts-0 -- psql -U postgres -tAc \
  "SELECT mobilenumber, hashedmobilenumber FROM \"<TENANT-CODE>\".individual_v3 LIMIT 1"
```

Then read the same individual through the API and confirm the response shows the plaintext number:

```bash
curl -s "$DIGIT_URL/individual/v3/individuals/<id>" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

Here `DIGIT_URL`, `TENANT` and `TOKEN` are set as described in Tenant Onboarding.

### Common pitfalls

| Symptom                                                                                                          | Cause                                                                                   | Fix                                                                                                                     |
| ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| OTP, Individual or the bundle crash-loop in `VaultAuth`                                                          | Vault enabled but not deployed or sealed                                                | Run `04-vault.sh`, or set `vault-enabled` / `VAULT_ENABLED` to `"false"`                                                |
| After a Vault pod restart, Individual calls return `500` and OTP generate returns `503` `Encryption.Unavailable` | Vault is sealed again                                                                   | Re-run `04-vault.sh`                                                                                                    |
| OTP crash-loops on AppRole login `400`                                                                           | AppRole credentials in the secrets file were minted by a different Vault instance       | Re-run `04-vault.sh` (it re-mints and re-renders the secret), then `kubectl rollout restart` the affected deployments   |
| Vault login `500` "failed to determine alias name"                                                               | The AppRole login sent an empty role ID: the environment override did not reach the pod | Check the deployment for an empty `VAULT_ROLE_ID` and fix the values                                                    |
| Individual refuses to start: `HMAC_SECRET is required when Vault is enabled`                                     | Empty `hmac-secret`                                                                     | Set `cluster-configs.secrets.hmac-secret.hmac-secret` (02-secrets.sh generates one), re-sync `cluster-configs`, restart |
| `07-seed.sh --verify` reports the database check failed                                                          | Encryption is off for Individual                                                        | Enable Vault on Individual and redeploy                                                                                 |

## Related Pages

* Security & Identity
* Individual
* Post-Installation Checks
* Installer scripts: [DIGIT-DevOps `digit3`](https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3). Service READMEs: [individual](https://github.com/digitnxt/digit3/blob/master/src/services/individual/README.md), [otp](https://github.com/digitnxt/digit3/blob/master/src/services/otp/README.md).
