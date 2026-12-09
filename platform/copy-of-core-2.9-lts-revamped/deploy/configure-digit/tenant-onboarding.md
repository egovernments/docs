---
description: >-
  Create a tenant with the account service, understand everything it provisions
  automatically, and mint the access token used for the rest of the
  configuration.
---

# Tenant Onboarding

## Overview

This page explains how to onboard a tenant on DIGIT 3.0 through the account service: what a tenant is, what one create call provisions across Keycloak, the database and the platform services, and how to run it with the installer, the application programming interface (API) or the DIGIT command-line interface (CLI). It also shows how to mint the access token that every other configuration page uses.

A **tenant** is an isolated workspace on a shared DIGIT 3.0 installation: a city, an agency, a department or a customer. The account service owns the tenant lifecycle. Creating a tenant is a single call to `POST /account/v3/tenants`, and that call does most of the platform configuration a tenant needs:

* creates the tenant record,
* imports a complete Keycloak **realm** for the tenant, including its first administrator,
* publishes the event that makes every tenant-aware service create and migrate the tenant's **database schema**,
* seeds the tenant's **one-time password (OTP) configuration** for login and registration.

What remains after onboarding is configuration specific to your use case, described in the other pages of this section.

#### Key concepts

<table><thead><tr><th width="199.203125">Concept</th><th>Description</th></tr></thead><tbody><tr><td>Tenant name</td><td>The display name you supply, for example <code>My Tenant</code>.</td></tr><tr><td>Tenant code</td><td>Derived from the name: surrounding whitespace removed, interior spaces removed, upper-cased. <code>My Tenant</code> becomes <code>MYTENANT</code>. The code may contain only <code>A-Z</code>, <code>0-9</code>, <code>-</code> and <code>_</code>; a name that derives anything else is rejected. You cannot choose the code independently of the name.</td></tr><tr><td>Realm</td><td>The tenant's Keycloak realm. Its name is the tenant code.</td></tr><tr><td>Tenant schema</td><td>A PostgreSQL schema named after the tenant code, created in each tenant-aware service's database. Requests carrying <code>X-Tenant-ID: &#x3C;code></code> are served from it.</td></tr><tr><td>Tenant administrator</td><td>The first user in the realm. The admin email is the sign-in username and must be unique across tenants.</td></tr><tr><td>Tenant configuration</td><td>Key/value entries stored per tenant by the account service, for example branding settings read by a front end. See Tenant configuration entries.</td></tr></tbody></table>

{% hint style="info" %}
**Note:** Because the code is derived from the name and upper-cased, a lower-case tenant such as `default` cannot be created through the account API. A schema for such a tenant can only be provisioned with the `/internal/migrate` endpoint described in Recover a missed schema event.
{% endhint %}

## Pre-requisites

* DIGIT 3.0 is installed, and Keycloak is ready. See Setup.
* Kafka (or Redis, if that is the configured pub/sub backend) is running: the schema fan-out depends on the `account-migration` event.
* Decide on personally identifiable information (PII) encryption before onboarding a tenant that will hold real personal data. See PII Encryption (Vault).
* Choose the tenant name, the administrator's email, an E.164 phone number (optional) and a password of 8 to 256 characters.

## Use Cases

* Give a city, agency, department or customer its own isolated workspace on a shared installation.
* Create the tenant's Keycloak realm, first administrator and database schemas in one call.
* Let prospective tenants register themselves with an email OTP.
* Mint the access token used on every other configuration page.
* Deactivate, reactivate or delete a tenant.

## Steps

#### 1. Onboard a tenant

Choose one of the first three methods below; all three call the same endpoint. On the standard DIGIT 3.0 installation, use the installer or the API: the CLI method calls a path that is not routed there (see the warning in DIGIT CLI).

**Installer (07-seed.sh)**

The installer's seed phase creates a tenant and the runtime lookups a fresh environment needs. Run it from `deploy-as-code/helm/charts/digit3/scripts` in the [DIGIT-DevOps repository](https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3):

```bash
./07-seed.sh "<tenant-name>" <admin-email> [phone-E164] [--verify]
```

The script:

1. Finds the service that hosts the account, identifier (ID) generation, individual, notification and OTP APIs for the deployed shape.
2. Waits for Keycloak's admin API to be available.
3. Generates a 16-character administrator password and calls `POST /account/v3/tenants` with it. The password is printed **once**; store it immediately.
4. If the tenant already exists (looked up by email), reports the existing code and leaves the password unchanged.
5. Waits until all 15 tenant-migrating services have created their Flyway history table in the tenant's schema.
6. Seeds OTP configuration for `login` and `registration`.
7. Creates ID generation templates `individual`, `registryId`, `BillNumber`, `ReceiptNumber` and `TxnID`.
8. Creates the `sms-otp-login` notification template.
9. With `--verify`, creates a test individual and proves that personal data is stored encrypted. See PII Encryption (Vault).

When the phone number is omitted, the script uses a placeholder number.

**API**

Tenant creation is reachable through Kong on the `account-route`, which deliberately carries no authentication plugins: the tenant's realm, which would authorise the call, does not exist yet.

```bash
curl -s -X POST "$DIGIT_URL/account/v3/tenants" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "My Tenant",
        "email": "<admin-email>",
        "phone": "+254700000000",
        "password": "<choose-a-password>",
        "city": "Nairobi",
        "country": "Kenya"
      }'
# → 201 {"id":"…","code":"MYTENANT","name":"My Tenant","isActive":true,"passwordGenerated":false,…}
```

The account service records the caller from the optional `X-Client-Id` header (`-H "X-Client-Id: <actor>"`); without it, the audit actor defaults to `admin`.

{% hint style="info" %}
**Note:** The account service can require a platform-operator token for `POST /v3/tenants`, `PUT /v3/tenants/*` and `DELETE /v3/tenants/*`: a token from the platform realm (`PLATFORM_AUTH_REALM`, default `master`) carrying the role in `PLATFORM_AUTH_REQUIRED_ROLE` (default `SUPERADMIN`). The service default is **enabled**; the installer's account chart sets `PLATFORM_AUTH_ENABLED: "false"`. When it is enabled, send `-H "Authorization: Bearer <platform-token>"`. Self-registration (below) still creates tenants without a platform token while `SIGNUP_ENABLED` is `true`.
{% endhint %}

**DIGIT CLI**

The CLI creates tenants with its **platform identity** (a user in the `master` realm), configured once with `digit config set`. See DIGIT CLI.

```bash
digit create-account --name "My Tenant" --email <admin-email> \
  --phone +254700000000 --password '<choose-a-password>' \
  --city Nairobi --country Kenya
```

Omit `--password` to have one generated and emailed. `--attribute key=value` (repeatable) sets `additionalAttributes`.

{% hint style="info" %}
**Warning:** The CLI addresses the account service at `/accounts/v3`. The standard DIGIT 3.0 installation serves it at `/account/v3`, so on those environments use the API method, or an environment where the plural path is routed (the License & Permits (LnP) overlay adds alias routes for it).
{% endhint %}

**Self-registration**

When `SIGNUP_ENABLED` is `true` (the default), a prospective tenant can register itself with an email OTP instead of an operator creating it:

<table><thead><tr><th width="137.83984375">Step</th><th width="204.0078125">Endpoint</th><th>Body</th></tr></thead><tbody><tr><td>1. Start</td><td><code>POST /account/v3/tenants/registrations</code></td><td>The same fields as tenant creation, except <code>country</code>. The service checks the derived code is free (<code>409</code> if not), sends an OTP with purpose <code>registration</code> to the email and returns <code>200</code> with <code>referenceId</code>, <code>expiresIn</code>, <code>cooldownSeconds</code>.</td></tr><tr><td>2. Verify</td><td><code>POST /account/v3/tenants/registrations/verify</code></td><td><code>{"referenceId": "…", "otp": "…", "purpose": "registration"}</code>. On success the tenant is created exactly as by <code>POST /account/v3/tenants</code> and <code>201</code> is returned.</td></tr><tr><td>Resend</td><td><code>POST /account/v3/tenants/registrations/resend</code></td><td><code>{"referenceId": "…"}</code></td></tr></tbody></table>

The OTP must be deliverable, so the `registration` OTP configuration and an email template must exist in the platform tenant (`OTP_PLATFORM_TENANT`, default `default`). See Notifications & Templates.

#### 2. Wait for the schema fan-out

The create call returns before the tenant's schemas exist. Each tenant-aware service consumes the `account-migration` event independently, and a service whose tables do not exist yet answers with an opaque `500`.

> **Warning:** A schema existing is not the same as onboarding being complete. The first consumer creates the schema within a second while others are still migrating. Wait until every tenant-migrating service has written its Flyway history table (named `<service>_schema`) into the tenant's schema before seeding any service configuration.

On an installer-built environment, from a machine with cluster access:

```bash
TENANT=MYTENANT
until [ "$(kubectl exec -n egov postgresql-lts-0 -- psql -U postgres -tAc \
  "SELECT count(*) FROM pg_tables WHERE schemaname='$TENANT' AND tablename LIKE '%_schema'" | tr -d ' ')" = 15 ]; do
  sleep 5
done
```

**Recover a missed schema event**

If the event was lost (the account service logs an error naming the migration topic), or a tenant predates a service, migrate the tenant directly. The endpoint is deliberately **not routed through Kong**; call it inside the cluster:

```bash
# standalone service: under its context path
curl -s -X POST http://individual.egov:8080/individual/internal/migrate -H "X-Tenant-ID: MYTENANT"
# bundle (single-container or domain-bundles shape): one endpoint at the root migrates every member
curl -s -X POST http://<bundle>.egov:8080/internal/migrate -H "X-Tenant-ID: MYTENANT"
```

<table><thead><tr><th width="117.70703125">Response</th><th>Meaning</th></tr></thead><tbody><tr><td><code>200</code></td><td>Migrated. Re-running an already-migrated tenant is a safe no-op.</td></tr><tr><td><code>400</code></td><td>Missing <code>X-Tenant-ID</code>, or a value unusable as a schema name (codes are capped at 63 bytes).</td></tr><tr><td><code>409</code></td><td><code>TENANT_MIGRATION_DISABLED</code>: schema separation is off for that service.</td></tr><tr><td><code>500</code></td><td>The migration failed; see the service log lines prefixed <code>[tenant-migration]</code>.</td></tr></tbody></table>

The same call applies new migrations to existing tenants after an upgrade: init containers migrate only the `public` schema, and existing tenant schemas are migrated only when a tenant event arrives.

#### 3. Mint an access token

Every other page in this section calls the platform APIs through Kong with a bearer token. Kong's `keycloak-rbac` plugin authorises each request against Keycloak, so a usable token must satisfy three conditions:

<table><thead><tr><th width="453.19921875">Requirement</th><th>If missed</th></tr></thead><tbody><tr><td>Issued through Keycloak's <strong>in-cluster</strong> uniform resource locator (URL) (<code>http://keycloak.keycloak.svc.cluster.local:8080/keycloak</code>), the issuer the plugin itself uses</td><td><code>401 "Token rejected by Keycloak"</code></td></tr><tr><td>Issued to the confidential <strong><code>auth-server</code></strong> client of the tenant's realm</td><td><code>403 "No roles found in token"</code> (for example, <code>admin-cli</code> tokens carry no realm roles)</td></tr><tr><td>Issued for a user with realm roles that pass the policies, such as the tenant administrator (<code>SUPERUSER</code>, <code>ADMIN</code>)</td><td><code>403</code> from the authorisation decision</td></tr></tbody></table>

The installer's `08-token.sh` handles all three. It reads the Keycloak administrator from the environment's SOPS-encrypted secrets file (under `deploy-as-code/helm/environments/`), looks up the realm's `auth-server` client secret, and performs a password grant for the user:

```bash
cd deploy-as-code/helm/charts/digit3/scripts
./08-token.sh MYTENANT <admin-email>          # password prompted silently
export TOKEN=<printed token>
```

The token lasts for the realm's access token lifespan (`ACCESS_TOKEN_LIFESPAN`, 14400 seconds in the installer). The equivalent password grant, run from somewhere the cluster Domain Name System (DNS) name resolves:

```bash
curl -s -X POST \
  "http://keycloak.keycloak.svc.cluster.local:8080/keycloak/realms/MYTENANT/protocol/openid-connect/token" \
  --data-urlencode grant_type=password \
  --data-urlencode client_id=auth-server \
  --data-urlencode client_secret=<auth-server-client-secret> \
  --data-urlencode username=<admin-email> \
  --data-urlencode password=<admin-password>
```

The DIGIT CLI obtains tokens with `digit login`. See DIGIT CLI.

## Sample Configuration

The request body in the API is a complete sample of a tenant creation request. The fields it accepts:

<table><thead><tr><th width="183.01953125">Field</th><th width="149.67578125">Required</th><th>Rules</th></tr></thead><tbody><tr><td><code>name</code></td><td>Yes</td><td>Up to 256 characters. The tenant code is derived from it.</td></tr><tr><td><code>email</code></td><td>Yes</td><td>Valid email, up to 254 characters, unique. Becomes the administrator's username.</td></tr><tr><td><code>password</code></td><td>No</td><td>8 to 256 characters. Omit (or send blank) to have one generated, made temporary and emailed.</td></tr><tr><td><code>phone</code></td><td>No</td><td>E.164, for example <code>+254700000000</code>.</td></tr><tr><td><code>address</code></td><td>No</td><td>5 to 512 characters.</td></tr><tr><td><code>city</code>, <code>state</code></td><td>No</td><td>1 to 128 characters.</td></tr><tr><td><code>pincode</code></td><td>No</td><td>5 to 10 characters.</td></tr><tr><td><code>country</code></td><td>No</td><td>2 to 128 characters.</td></tr><tr><td><code>additionalAttributes</code></td><td>No</td><td>Map of up to 50 entries; keys match <code>[a-zA-Z0-9_.-]</code>, up to 128 characters; values up to 1024 characters.</td></tr></tbody></table>

The response (`201 Created`) returns `id` (a universally unique identifier (UUID)), `code`, `name`, `email`, the contact fields, `isActive`, `passwordGenerated`, `temporaryPasswordEmailed` (only when a password was generated), `firstLoginUrls` (only when a password was generated) and `auditDetail`.

### What onboarding provisions

| Area                     | What is provisioned                                                                                                                                                                                                                                                                                  | Notes                                                                                                                                                                                                      |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Account database         | Tenant row with code, name, contact details, `isActive=true`                                                                                                                                                                                                                                         | Unique on code and on email.                                                                                                                                                                               |
| Keycloak realm           | Realm named after the tenant code, imported from the account service's `realm_config.json` template                                                                                                                                                                                                  | See Users, Roles & Access for the full contents.                                                                                                                                                           |
| Realm clients            | `auth-server` (confidential, authorisation services enabled), `employee-iam-client` (confidential, service account), `employee` and `citizen` (public, redirect uniform resource identifiers (URIs) scoped by `CLIENT_REDIRECT_URL`), `sandbox-ui-client` (public), plus Keycloak's standard clients | The `security-admin-console` and `citizen` clients get their browser flows bound after import.                                                                                                             |
| Realm roles              | `SUPERUSER`, `ADMIN`, `EMPLOYEE`, `CITIZEN`, `USER`, a few domain roles (for example `approver`, `field_inspector`) and 60 fine-grained permission roles such as `manage:workflow`                                                                                                                   | Listed in Users, Roles & Access.                                                                                                                                                                           |
| Authorisation            | Resources for the platform API paths, role policies for `SUPERUSER`, `EMPLOYEE`, `CITIZEN` and each fine-grained permission role, and scope permissions joining them                                                                                                                                 | Kong's `keycloak-rbac` plugin evaluates these on every request. Nothing needs seeding in Kong.                                                                                                             |
| Tenant administrator     | User named by the admin email, with realm roles `SUPERUSER` and `ADMIN` and `realm-management` roles including `realm-admin`, `manage-users` and `manage-clients`                                                                                                                                    | The phone number is stored as the `mobileNumber` attribute.                                                                                                                                                |
| Token lifespans          | Access token, single sign-on (SSO) idle and maximum, offline idle and maximum, from account service properties                                                                                                                                                                                       | Applied to new realms only.                                                                                                                                                                                |
| Citizen token exchange   | A hidden `citizen` identity provider pointing at a `CITIZEN` realm, and a token-exchange policy for `auth-server`                                                                                                                                                                                    | Hidden from the login page.                                                                                                                                                                                |
| Tenant schemas           | One schema per tenant-aware service, created by the `tenant-migration` library when it consumes `account-migration`                                                                                                                                                                                  | The installer's shapes have 15 tenant-migrating services: every catalogue service except Account, which publishes the event. Each leaves a `<service>_schema` Flyway history table in the tenant's schema. |
| OTP configuration        | `otp_config` rows for the purposes in `OTP_BOOTSTRAP_PURPOSES` (default `login,registration`)                                                                                                                                                                                                        | Best effort: a failure is logged and can be fixed by repeating the OTP config call.                                                                                                                        |
| Temporary password email | Sent with notification template `account-tenant-temp-password` from the platform tenant `default`                                                                                                                                                                                                    | Only when no password was supplied. The generated password is stored nowhere else.                                                                                                                         |

{% hint style="info" %}
**Warning:** Supply the administrator password yourself unless email delivery is fully configured. When you omit `password`, the account service generates one, marks it temporary and emails it once. If that email fails, the password cannot be recovered, and a Keycloak administrator must reset it. The installer's `07-seed.sh` always supplies a password for this reason.
{% endhint %}

### Verify tenant

#### 1. The tenant record exists

```bash
curl -s "$DIGIT_URL/account/v3/tenants?code=MYTENANT"
# → {"tenants":[{"code":"MYTENANT","isActive":true,…}],"totalCount":1,…}
```

`GET /account/v3/tenants` accepts `code`, `name` (case-insensitive substring), `email`, `isActive`, `page` and `size` (up to 100).

#### 2. The realm accepts a sign-in

Mint a token with `08-token.sh` as described in Mint an access token. A `NOCLIENT` failure means the realm, or its `auth-server` client, does not exist.

#### 3. A tenant-scoped API answers through Kong

```bash
curl -s -o /dev/null -w '%{http_code}\n' \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: MYTENANT" \
  "$DIGIT_URL/idgen/v3/template"
# → 200
```

Anonymous requests to any other service prefix get `401`. The `/account` and `/keycloak` routes carry no authentication plugins, so they do not.

#### 4. The OTP configuration exists

```bash
curl -s -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: MYTENANT" \
  "$DIGIT_URL/otp/v3/config?purpose=login"
```

### Manage the tenant lifecycle

| Operation              | API                                                                                                                          | CLI                                                    | Effect                                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Update contact details | `PUT /account/v3/tenants/{id}` with any of `phone`, `address`, `city`, `state`, `pincode`, `country`, `additionalAttributes` | `digit update-account`                                 | Omitted fields are left unchanged. `--attribute` replaces the whole `additionalAttributes` map.                                                                  |
| Deactivate             | `PUT /account/v3/tenants/{id}` with `{"isActive": false}`                                                                    | `digit deactivate-account --tenant MYTENANT --confirm` | Disables the Keycloak realm, so every sign-in for the tenant fails. The realm is changed before the database; if the database write fails the realm is restored. |
| Reactivate             | `PUT /account/v3/tenants/{id}` with `{"isActive": true}`                                                                     | `digit reactivate-account --tenant MYTENANT`           | Re-enables the realm.                                                                                                                                            |
| Delete                 | `DELETE /account/v3/tenants/{id}`                                                                                            | `digit delete-account --tenant MYTENANT --confirm`     | Deletes the tenant's configuration entries, the Keycloak realm and the tenant row, then publishes `account-delete-tenant`. Irreversible.                         |

The CLI commands call `/accounts/v3`, so on a standard DIGIT 3.0 installation use the API unless the plural path is routed. When an `X-Tenant-ID` header is sent on the ID-addressed endpoints, it must name the tenant being addressed; otherwise, the service answers `403 FORBIDDEN`.

### Tenant configuration entries

The account service also stores per-tenant key/value configuration, typically read by front ends before a user signs in (LnP stores theme, language and login settings here).

| Field         | Rules                            |
| ------------- | -------------------------------- |
| `configKey`   | Required, up to 256 characters.  |
| `configValue` | Required, up to 2048 characters. |
| `description` | Optional, 1 to 512 characters.   |
| `isActive`    | Updatable.                       |

The owning tenant comes from the `X-Tenant-ID` header, not the body.

```bash
# create
curl -s -X POST "$DIGIT_URL/account/v3/config" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" -H "Content-Type: application/json" \
  -d '{"configKey": "selectedTheme", "configValue": "teal", "description": "Portal theme"}'

# search (no token needed)
curl -s -H "X-Tenant-ID: $TENANT" "$DIGIT_URL/account/v3/config?configKey=selectedTheme"

# update
curl -s -X PUT "$DIGIT_URL/account/v3/config/<config-id>" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" -H "Content-Type: application/json" \
  -d '{"configValue": "indigo"}'
```

CLI equivalents: `digit create-account-config --key --value [--description]`, `digit search-account-config [--key] [--active]`, `digit update-account-config --id [--key] [--value] [--description] [--active]`.

{% hint style="info" %}
**Warning:** Keep tenant configuration free of secrets. Writes (`POST`, `PUT`) go through Kong's full plugin chain, and the tenant is taken from the token. Reads (`GET`) are deliberately public, because a login screen must read them before anyone holds a token, and the tenant is taken from the caller's `X-Tenant-ID` header. Any client can read any tenant's configuration.
{% endhint %}

### Onboarding settings

These account service properties shape every tenant created afterwards. Set them as environment variables on the account service (or the bundle that hosts it).

| Environment variable                                                                                                                            | Default                                         | Purpose                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `KEYCLOAK_BASE_URL`                                                                                                                             | `http://keycloak:8080/keycloak`                 | Keycloak admin API used to import realms.                                                                                                                      |
| `KEYCLOAK_PUBLIC_BASE_URL`                                                                                                                      | placeholder                                     | Browser-reachable Keycloak, used in emailed links. Must be set per environment.                                                                                |
| `CLIENT_REDIRECT_URL`                                                                                                                           | placeholder                                     | Redirect URI pattern for the realm's `employee` and `citizen` clients; `{realm}` or `{tenantCode}` is replaced with the code. Web origins are derived from it. |
| `FIRST_LOGIN_URLS`                                                                                                                              | the realm's admin console                       | Comma-separated `label=url` entries placed in the temporary-password email; `{realm}`/`{tenantCode}` substituted.                                              |
| `ACCESS_TOKEN_LIFESPAN`, `SSO_SESSION_IDLE_TIMEOUT`, `SSO_SESSION_MAX_LIFESPAN`, `OFFLINE_SESSION_IDLE_TIMEOUT`, `OFFLINE_SESSION_MAX_LIFESPAN` | `14400`, `28800`, `36000`, `2592000`, `5184000` | Token and session lifespans stamped onto new realms, in seconds. Keep the SSO idle timeout above the access token lifespan.                                    |
| `AUTH_SERVER_CLIENT_SECRET`, `EMPLOYEE_IAM_CLIENT_SECRET`                                                                                       | `changeme`                                      | Secrets given to the realm's `auth-server` and `employee-iam-client` clients. Override per environment.                                                        |
| `CITIZEN_BROKER_CLIENT_ID`, `CITIZEN_BROKER_CLIENT_SECRET`                                                                                      | `citizen-broker`, built-in placeholder          | Credentials of the hidden `citizen` identity provider. Override the secret per environment; the installer reads it from the `citizen-broker-secret` Secret.    |
| `OTP_BOOTSTRAP_PURPOSES`                                                                                                                        | `login,registration`                            | OTP purposes seeded for each new tenant.                                                                                                                       |
| `NOTIFICATION_PLATFORM_TENANT`, `NOTIFICATION_TEMP_PASSWORD_TEMPLATE_ID`                                                                        | `default`, `account-tenant-temp-password`       | Where the temporary-password email template is looked up.                                                                                                      |
| `PLATFORM_AUTH_ENABLED`, `PLATFORM_AUTH_REALM`, `PLATFORM_AUTH_REQUIRED_ROLE`                                                                   | `true`, `master`, `SUPERADMIN`                  | Platform-operator authentication for tenant create, update and delete.                                                                                         |
| `SIGNUP_ENABLED`                                                                                                                                | `true`                                          | Enables self-registration.                                                                                                                                     |
| `PUBSUB_TOPIC_MIGRATION`                                                                                                                        | `account-migration`                             | Topic consumed by every tenant-aware service.                                                                                                                  |

{% hint style="info" %}
**Note:** Realm lifespans and redirect URIs are written when the realm is created. Changing these properties does not alter realms that already exist; update those realms in Keycloak.
{% endhint %}

### Idempotency and re-runs

<table><thead><tr><th width="242.453125">Step</th><th>Behaviour on repeat</th></tr></thead><tbody><tr><td><code>POST /account/v3/tenants</code></td><td>Not idempotent. A second create with the same name (code) or email fails with a duplicate-record error. <code>07-seed.sh</code> detects this, looks the tenant up by email and continues without changing the password.</td></tr><tr><td>Realm import</td><td>Happens only on create. If the import fails, the tenant row is removed so the create can be retried.</td></tr><tr><td>Schema migration</td><td>Idempotent. <code>/internal/migrate</code> on an already-migrated tenant is a no-op.</td></tr><tr><td>OTP configuration</td><td>Create-if-absent: the account service and <code>07-seed.sh</code> both treat an existing purpose as already present and leave it unchanged.</td></tr><tr><td>ID templates and notification templates seeded by <code>07-seed.sh</code></td><td>Create; an existing template is reported as "already present" and left unchanged.</td></tr></tbody></table>

### Common pitfalls

| Symptom                                                                                 | Cause                                                                                  | Fix                                                                                                           |
| --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `400 VALIDATION_ERROR` on create naming the code                                        | The name derives a code with characters other than `A-Z0-9_-`.                         | Choose a name made of letters, digits, spaces, hyphens or underscores.                                        |
| Create fails with a Keycloak error and no tenant exists                                 | Keycloak was not ready (slowest component at boot) or the admin credentials are wrong. | Wait for the `keycloak` deployment to be available and retry; the row was rolled back.                        |
| A service returns `500` with "relation does not exist" for a new tenant                 | Its schema is not migrated yet, or the event was missed.                               | Wait for the fan-out; otherwise call `/internal/migrate` on that service.                                     |
| After an upgrade, tenant calls fail with `column … does not exist` while `public` works | New migrations reach existing tenant schemas only through `/internal/migrate`.         | Call `/internal/migrate` for each existing tenant on each service with new migrations.                        |
| Administrator cannot sign in; the temporary password never arrived                      | Password was generated and the email failed (`temporaryPasswordEmailed: false`).       | Reset the user's password in Keycloak, or with `digit reset-password`. Supply passwords explicitly in future. |
| Browser sign-in fails with `Invalid parameter: redirect_uri`                            | The realm was created with a `CLIENT_REDIRECT_URL` for another domain.                 | Fix the variable for new realms; update `redirectUris` and `webOrigins` on the existing realm's clients.      |
| `401 Token rejected by Keycloak` from Kong                                              | Token minted through the public Keycloak URL.                                          | Mint with `08-token.sh`.                                                                                      |
| `403 No roles found in token`                                                           | Token issued to `admin-cli` instead of `auth-server`.                                  | Use the `auth-server` client.                                                                                 |

### Related Pages

* Users, Roles & Access
* DIGIT CLI
* Multi-Tenancy
* The account service reference is in its [README](https://github.com/digitnxt/digit3/blob/master/src/services/account/README.md) and the Account (Tenant) API specification.
