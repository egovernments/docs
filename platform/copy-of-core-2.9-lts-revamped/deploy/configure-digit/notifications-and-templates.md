---
description: >-
  Configure notification templates, email and SMS providers, and per-tenant OTP
  policy so that DIGIT 3.0 can deliver one-time passwords and messages.
---

# Notifications & Templates

## Overview

This page explains how to configure email and short message service (SMS) delivery in DIGIT 3.0: notification templates, the Simple Mail Transfer Protocol (SMTP) and SMS providers behind them, and the one-time password (OTP) policy each tenant needs. It is for implementers and operators setting up sign-in OTPs and outbound messages.

Notifications let DIGIT 3.0 send sign-in codes and other messages to citizens and employees by email and SMS. Two services collaborate to deliver a message:

<table><thead><tr><th width="137.51953125">Service</th><th width="395.65234375">Owns</th><th>Scope</th></tr></thead><tbody><tr><td><strong>Notification</strong></td><td>Templates (text per channel, versioned) and the SMTP and SMS providers that send them</td><td>Templates per tenant; providers per deployment</td></tr><tr><td><strong>OTP</strong></td><td>OTP policy per purpose: length, lifetime, cooldown and attempt limits (<code>otp_config</code>)</td><td>Per tenant, per purpose</td></tr></tbody></table>

When a user needs a one-time password (for example, at Keycloak sign-in or registration), the OTP service generates the code using the tenant's `otp_config` for that purpose, then asks the Notification service to render and send a template that carries the code.

{% hint style="info" %}
**Note:** The standard DIGIT 3.0 installation deploys the **`notification`** service, and this page describes it. Other digit3 branches also carry a newer **`notify`** service with plug-in providers and different template codes (for example `otp-login`). If you run the `notify` service, follow its README instead.
{% endhint %}

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

To obtain a token, see Mint an access token. For setup of the DIGIT command-line interface (CLI), see DIGIT CLI.

Through Kong, you send `X-Tenant-ID` but not `X-User-ID`: the `header-enrichment` plugin injects the caller's identity from the JSON Web Token (JWT).

## Use Cases

* Deliver sign-in and registration OTPs by SMS or email.
* Send transactional messages, such as application updates, from a business service.
* Set OTP length, lifetime, cooldown and attempt limits per tenant and purpose.
* Connect the deployment's SMTP server and SMS gateway.

## Steps

#### 1. Set the provider credentials

`02-secrets.sh` writes **placeholders** for the email and SMS provider credentials (see Sample Configuration), so a fresh installation cannot deliver email or SMS until you replace them. Edit the encrypted secrets file:

```bash
cd deploy-as-code/helm
sops environments/azure-k3s-secrets.<domain>.yaml
```

Set `cluster-configs.secrets.egov-notification-mail.mailsenderusername` / `mailsenderpassword` and `cluster-configs.secrets.egov-notification-sms.username` / `password`. Never commit plaintext values.

#### 2. Re-sync the secrets into the cluster

Re-sync `cluster-configs` through the helmfile of the shape you installed:

```bash
cd deploy-as-code/helm/charts/digit3
./deploy.sh -f <shape>-helmfile.yaml -l name=cluster-configs sync
```

#### 3. Restart the pods that read them

Environment variables from a secret are injected only at pod start. Restart the deployment that hosts `notification` (and `account`, which reads the same mail secret):

```bash
kubectl rollout restart deployment/<notification-or-bundle> -n egov
```

#### 4. Log in with the CLI

Skip this step if you use only the application programming interface (API). The CLI can create, search and delete notification templates. It has no commands for template update, preview or send, or for OTP configuration; use the API for those.

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.
{% endhint %}

#### 5. Create the OTP templates

Create the templates the OTP service requests; see Templates the OTP service requests.

**With the CLI:** The CLI requires `--version` when you use flags, but the service assigns versions itself (`v1` on create). The CLI also requires `--subject` for SMS templates.

```bash
digit create-notification-template \
  --template-id sms-otp-generic \
  --type SMS \
  --version v1 \
  --subject "OTP" \
  --content 'Your OTP is {{ .otp }}. Valid 5 minutes.'
```

Use `--content-file <path>` instead of `--content` for long bodies, and `--html` for HTML email.

To create a template from a file, use the sample:

```bash
digit create-notification-template --file examples/notification-template.yaml
```

To create one from the built-in default, which uses the template configuration compiled into the CLI with your template identifier (ID):

```bash
digit create-notification-template --default --template-id my-custom-template
```

Search and delete templates with:

```bash
digit search-notification-template --template-id sms-otp-generic
digit delete-notification-template --template-id sms-otp-generic --version v1
```

**With the API:**

```bash
curl -s -X POST "$DIGIT_URL/notification/v3/template" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{"templateId": "sms-otp-generic", "type": "SMS",
       "content": "Your OTP is {{ .otp }}. Valid 5 minutes."}'

curl -s -X POST "$DIGIT_URL/notification/v3/template" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{"templateId": "email-otp-login", "type": "EMAIL", "subject": "Your sign-in code",
       "content": "Your OTP is {{ .otp }}. Valid 5 minutes.", "isHTML": false}'
```

A template that already exists for the tenant returns `CONFLICT`.

{% hint style="info" %}
**Warning:** In India, SMS text must be registered on the Distributed Ledger Technology (DLT) platform. Indian operators deliver an SMS only if its text matches a template registered against the sender under the Telecom Regulatory Authority of India (TRAI) DLT rules, character for character, including blank lines and the entity footer. A mismatch produces no error anywhere: the gateway accepts the message, `notification` reports it as sent, and the operator silently drops it. Register the text first, then make the template content identical, for example:

```
Dear Citizen, Your Login OTP is {{ .otp }}

<YOUR-REGISTERED-ENTITY>
```

Email has no equivalent constraint.
{% endhint %}

#### 6. Preview the rendered text

```bash
curl -s -X POST "$DIGIT_URL/notification/v3/template/preview" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{"templateId": "sms-otp-generic", "version": "v1", "payload": {"otp": "123456"}}'
```

The response carries `renderedSubject` and `renderedContent`.

#### 7. Configure OTP policy

```bash
curl -s -X POST "$DIGIT_URL/otp/v3/config" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{"purpose": "phone-verify", "ttlSeconds": 600, "cooldownSeconds": 60}'
```

Omitted fields take the defaults in OTP configuration.

#### 8. Send a test message

```bash
curl -s -X POST "$DIGIT_URL/notification/v3/sms/send" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{"templateId": "sms-otp-generic", "version": "v1",
       "mobileNumbers": ["+91XXXXXXXXXX"], "payload": {"otp": "123456"}, "category": "OTP"}'
```

A successful call returns `{templateId, version, status: "SENT"}`.

## Sample Configuration

The `notification` service runs one email provider (SMTP) and one SMS provider (an SMSCountry-compatible HTTP gateway). The installer charts wire them as follows:

<table><thead><tr><th width="323.640625">Setting</th><th>Source in the installer</th></tr></thead><tbody><tr><td><code>SMTP_HOST</code>, <code>SMTP_PORT</code></td><td>Chart values (<code>smtp.gmail.com</code>, <code>587</code>)</td></tr><tr><td><code>SMTP_USERNAME</code>, <code>SMTP_FROM_ADDRESS</code></td><td>Secret <code>egov-notification-mail</code>, key <code>mailsenderusername</code></td></tr><tr><td><code>SMTP_PASSWORD</code></td><td>Secret <code>egov-notification-mail</code>, key <code>mailsenderpassword</code></td></tr><tr><td><code>SMS_PROVIDER_URL</code></td><td>Chart value (SMSCountry bulk endpoint)</td></tr><tr><td><code>SMS_PROVIDER_USERNAME</code>, <code>SMS_PROVIDER_PASSWORD</code></td><td>Secret <code>egov-notification-sms</code>, keys <code>username</code> and <code>password</code></td></tr></tbody></table>

`examples/notification-template.yaml` ships with the CLI:

```yaml
template-id: "email-notification-template"
version: "1.0.0"
type: "EMAIL"
subject: "Welcome to DIGIT Services"
content: |
  <html>
  <body>
    <h1>Welcome to DIGIT Services!</h1>
    <p>Dear {{name}},</p>
  </body>
  </html>
html: true
```

{% hint style="info" %}
**Note:** The example file uses `{{name}}`, which renders as `<no value>`. The service renders only placeholders with a leading dot; use `{{ .name }}`.
{% endhint %}

## Data Model

#### Notification template

<table><thead><tr><th width="137.640625">Field</th><th>Description</th></tr></thead><tbody><tr><td><code>templateId</code></td><td>Template code, 1 to 128 characters.</td></tr><tr><td><code>type</code></td><td><code>EMAIL</code> or <code>SMS</code>. An <code>EMAIL</code> template cannot be sent as SMS, and the reverse.</td></tr><tr><td><code>subject</code></td><td>Email subject, up to 998 characters.</td></tr><tr><td><code>content</code></td><td>Body, up to 100 KiB. Placeholders use Go-template syntax: <code>{{ .field }}</code> or nested <code>{{ .a.b }}</code>.</td></tr><tr><td><code>isHTML</code></td><td>When <code>true</code>, substituted values are HTML-escaped and a plain-text alternative is derived.</td></tr></tbody></table>

Rendering rules:

* A missing key renders as `<no value>`.
* Malformed `{{ }}` delimiters fail to render with `UNPROCESSABLE`.
* Templates are **append-only**: `POST` creates version `v1`; `PUT` appends version latest + 1 and never changes an existing row; `DELETE` removes exactly one version.

#### Templates the OTP service requests

In the standard DIGIT 3.0 installation, the OTP service picks the template by purpose and channel:

| Purpose                                           | SMS template          | Email template          |
| ------------------------------------------------- | --------------------- | ----------------------- |
| `login`                                           | `sms-otp-login`       | `email-otp-login`       |
| `transaction`                                     | `sms-otp-transaction` | `email-otp-transaction` |
| `forgot-password`, `phone-verify`, `registration` | `sms-otp-generic`     | `email-otp-generic`     |

Templates such as `sms-otp-mfa`, `sms-otp-password-reset` and their email equivalents are not used, because the OTP service accepts only the five purposes above.

The OTP service:

* always requests version **`v1`** of the template;
* passes the code in the payload under the key `otp`, so the template uses `{{ .otp }}`;
* when the template is not found for the tenant, retries once under the tenant **`global`**.

{% hint style="info" %}
**Note:** The `global` fallback only helps if a `global` tenant schema exists in the notification service and holds the templates. Because tenant codes created through the account service are uppercase, a lowercase `global` (or `default`) schema can only be provisioned with `POST /internal/migrate` (see Tenant Onboarding). Without it, the fallback fails, and the notification log shows Structured Query Language (SQL) errors for the missing schema. The simplest reliable setup is to create the templates in each tenant.
{% endhint %}

{% hint style="info" %}
**Warning:** `07-seed.sh` seeds only `sms-otp-login`. Any flow whose purpose maps to the generic template (for example, the License & Permits OTP flows) also needs **`sms-otp-generic`**. Email OTPs need the `email-otp-*` templates.
{% endhint %}

#### Account temporary-password email

When a tenant is created **without** a password, the account service generates one and emails it using the template `account-tenant-temp-password` under the platform tenant `default` (`NOTIFICATION_PLATFORM_TENANT`). Tenants created with a password, as `07-seed.sh` does, never use this template.

#### OTP configuration

<table><thead><tr><th width="209.23828125">Field</th><th width="354.66796875">Allowed values</th><th>Default</th></tr></thead><tbody><tr><td><code>purpose</code></td><td><code>login</code>, <code>transaction</code>, <code>forgot-password</code>, <code>phone-verify</code>, <code>registration</code></td><td>required</td></tr><tr><td><code>otpLength</code></td><td><code>4</code>, <code>6</code> or <code>8</code></td><td><code>6</code></td></tr><tr><td><code>ttlSeconds</code></td><td>60 to 3600</td><td><code>300</code></td></tr><tr><td><code>cooldownSeconds</code></td><td>15 to 600, and less than <code>ttlSeconds</code></td><td><code>120</code></td></tr><tr><td><code>maxAttempts</code></td><td>1 to 10</td><td><code>3</code></td></tr><tr><td><code>lockoutSeconds</code></td><td>60 to 86400</td><td><code>3600</code></td></tr><tr><td><code>maxGeneratesPerHour</code></td><td>1 to 20</td><td><code>5</code></td></tr><tr><td><code>maxResendsPerHour</code></td><td>1 to 10, and not more than <code>maxGeneratesPerHour</code></td><td><code>5</code></td></tr><tr><td><code>isActive</code></td><td><code>true</code> or <code>false</code></td><td><code>true</code></td></tr></tbody></table>

OTP configuration has no fallback: every tenant needs a row for every purpose it uses. The `login` and `registration` rows are seeded when the tenant is onboarded. Create rows through the API so the defaults and range checks apply.

#### Endpoints

<table><thead><tr><th width="134.41015625">Method</th><th width="251.20703125">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/notification/v3/template</code></td><td>Create a template (version <code>v1</code>)</td></tr><tr><td><code>PUT</code></td><td><code>/notification/v3/template</code></td><td>Append a new version</td></tr><tr><td><code>GET</code></td><td><code>/notification/v3/template?templateId=&#x26;version=&#x26;type=&#x26;ids=&#x26;isHTML=&#x26;limit=&#x26;offset=</code></td><td>Search (<code>ids</code> is comma-separated; <code>version</code> needs <code>templateId</code> and accepts <code>v3</code> or <code>3</code>; <code>limit</code> 1 to 100)</td></tr><tr><td><code>DELETE</code></td><td><code>/notification/v3/template?templateId=&#x26;version=</code></td><td>Delete one version</td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/template/preview</code></td><td>Render without sending: <code>{templateId, version?, payload?, enrich?}</code></td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/email/send</code></td><td><code>{templateId, version?, emailIds, payload?, enrich?, attachments?}</code>: 1 to 50 addresses, up to 5 filestore attachments</td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/sms/send</code></td><td><code>{templateId, version?, mobileNumbers, payload?, enrich?, category?}</code>: 1 to 10 E.164 numbers; <code>category</code> is <code>OTP</code>, <code>TRANSACTION</code>, <code>PROMOTION</code>, <code>NOTIFICATION</code> or <code>OTHERS</code></td></tr><tr><td><code>POST</code></td><td><code>/otp/v3/config</code></td><td>Create OTP configuration for a purpose</td></tr><tr><td><code>GET</code></td><td><code>/otp/v3/config?purpose=</code></td><td>Read OTP configuration</td></tr><tr><td><code>PUT</code></td><td><code>/otp/v3/config?id=</code></td><td>Update OTP configuration</td></tr><tr><td><code>DELETE</code></td><td><code>/otp/v3/config?purpose=</code></td><td>Delete OTP configuration for a purpose</td></tr></tbody></table>

When `version` is omitted, preview and send use the latest version. With `enrich: true`, the payload is first passed through the Template Config service's render endpoint, and the rendered template uses the enriched result.

#### Permissions

In the tenant realm's `realm_config.json`: `view:notification-template` covers template search; `manage:notification-template` covers create, update, delete and preview; `send:notification` covers the email and SMS send endpoints; `use:otp` covers OTP generate, verify, resend and invalidate; `manage:otp-config` covers `/otp/v3/config`. `EMPLOYEE` and `CITIZEN` can call the OTP generate, verify, resend and invalidate endpoints. `SUPERUSER` passes every permission.

### Changing an OTP template

Because the OTP service always requests `v1`, a `PUT` (which creates `v2`) does not affect OTP messages. To change the text, delete every version and create the template again:

```bash
curl -s -X DELETE "$DIGIT_URL/notification/v3/template?templateId=sms-otp-login&version=v1" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
# repeat for each further version, then POST the new content
```

### Verify

```bash
# templates present for the tenant
curl -s "$DIGIT_URL/notification/v3/template?templateId=sms-otp-login" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"

# OTP configuration for a purpose
curl -s "$DIGIT_URL/otp/v3/config?purpose=login" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

Then trigger a real OTP (for example, sign in to the tenant's portal) and confirm the message arrives.

### Common pitfalls

| Symptom                                                                | Cause                                                                                                                                                                | Fix                                                                                                  |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| OTP request fails with a notification error                            | The OTP template is missing for the tenant and under `global` (for example, `sms-otp-generic` was never created)                                                     | Create the template the purpose maps to                                                              |
| OTP flow reports no configuration for the tenant and purpose           | Missing `otp_config` row; there is no fallback                                                                                                                       | `POST /otp/v3/config` with that purpose                                                              |
| OTP generation reports the purpose is disabled                         | `isActive` is `false`                                                                                                                                                | `PUT /otp/v3/config?id=…` with `isActive: true`                                                      |
| Template edited but OTP text unchanged                                 | `PUT` created `v2`; OTP always requests `v1`                                                                                                                         | Delete all versions and `POST` again                                                                 |
| SMS reported as sent but never arrives (India)                         | Text does not match the DLT-registered template                                                                                                                      | Make the template content identical to the registered text                                           |
| SMS reported as sent with wrong credentials                            | The SMSCountry provider checks only the HTTP status; the gateway returns `200` with the error in the body                                                            | Fix the credentials, re-sync `cluster-configs` and restart the pod                                   |
| Credentials updated but behaviour unchanged                            | Secret environment is read only at pod start                                                                                                                         | `kubectl rollout restart` the deployment                                                             |
| Email OTP arrives, but Keycloak sign-in fails as if the code timed out | The sign-in OTP call waits for the email send; an SMTP send (for example through Gmail) can take several seconds, longer than a 5000 ms Keycloak HTTP client timeout | Keep Keycloak's `HTTP_CLIENT_REQUEST_TIMEOUT_MS` above the send time (the keycloak chart sets 14000) |
| Tenant admin never receives a temporary password                       | Tenant created without a password and no `account-tenant-temp-password` template under tenant `default`, or SMTP placeholders                                        | Create tenants with an explicit password, or configure the template and SMTP                         |

## Related Pages

* Notification (service design)
* Notification API specification
* OTP
* Service READMEs: [notification](https://github.com/digitnxt/digit3/blob/master/src/services/notification/README.md), [otp](https://github.com/digitnxt/digit3/blob/master/src/services/otp/README.md). Installer charts: [DIGIT-DevOps `digit3`](https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3).
