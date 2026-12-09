# Notification

## Overview

The Notification service stores notification templates per tenant and delivers rendered messages by **email** over Simple Mail Transfer Protocol (SMTP) and by **short message service (SMS)** through a Hypertext Transfer Protocol (HTTP) gateway. Callers send synchronously over Representational State Transfer (REST), or asynchronously over publish/subscribe topics. In the DIGIT 3.0 deployment shapes, this is the service that delivers one-time passwords (OTPs) and platform messages. This page is for architects and implementers who configure messaging for a tenant.

{% hint style="info" %}
**Full reference:** [Notification service README](https://github.com/digitnxt/digit3/blob/master/src/services/notification/README.md) ·&#x20;

**Application programming interface (API) specification:** [Notification](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/notification.md)
{% endhint %}

Notification renders templates in the Go-template style (`{{ .field }}`). Before rendering, it can enrich the payload through the Template Config service, then deliver through the configured email or SMS provider. Templates use append-only versioning: an update inserts a new version and never changes an existing row.

### Key Capabilities

* Versioned templates: create inserts `v1`, update appends `latest + 1`, and delete removes one explicit version.
* Go-template-compatible rendering: nested fields are supported, missing keys render as `<no value>`, and HyperText Markup Language (HTML) templates escape substituted values.
* Template preview (render without sending).
* Optional payload enrichment through Template Config (`enrich: true`).
* Email over SMTP with STARTTLS: plain text, HTML with an automatic plain-text alternative, and attachments fetched from File Store.
* SMS through an HTTP gateway, one call per recipient.
* A type guard: an EMAIL template cannot be sent as SMS, and an SMS template cannot be sent as email.
* Synchronous REST and asynchronous publish/subscribe ingestion through the same code path.
* Lifecycle events on template changes and every send.
* Graceful degradation: without a broker, publishing and consuming become no-ops.
* Business metrics `notifications_sent_total`, `notifications_failed_total` and `templates_processed_total`.

## Architecture

<table><thead><tr><th width="165.828125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 with web, Java Database Connectivity and mail support, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL, single table <code>notification_template</code>, unique on <code>(tenantid, templateid, version)</code></td></tr><tr><td>Providers</td><td>One email provider (<code>GmailProvider</code>, SMTP) and one SMS provider (<code>SMSCountryProvider</code>, form-encoded HTTP POST), wired in <code>ProvidersConfig</code></td></tr><tr><td>Inbound topics</td><td><code>notification-email</code>, <code>notification-sms</code> (asynchronous send requests)</td></tr><tr><td>Outbound topics</td><td><code>notification-create-template</code>, <code>notification-update-template</code>, <code>notification-delete-template</code>, <code>notification-send-email</code>, <code>notification-send-sms</code></td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-services-notification-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

### API Contract Link

* API specification: [Notification](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/notification.md)
* Service reference: [Notification service README](https://github.com/digitnxt/digit3/blob/master/src/services/notification/README.md)

### APIs

`X-Tenant-ID` is required on every route once schema separation is on. Template create, update and delete also require `X-User-ID`.

<table><thead><tr><th width="112.30859375">Method</th><th width="326.1484375">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/notification/v3/template</code></td><td>Create a template (<code>v1</code>)</td></tr><tr><td><code>PUT</code></td><td><code>/notification/v3/template</code></td><td>Append a new template version</td></tr><tr><td><code>GET</code></td><td><code>/notification/v3/template</code></td><td>Search templates</td></tr><tr><td><code>DELETE</code></td><td><code>/notification/v3/template?templateId=&#x26;version=</code></td><td>Delete one version</td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/template/preview</code></td><td>Render a template without sending</td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/email/send</code></td><td>Send an email (1–50 recipients, up to 5 attachments)</td></tr><tr><td><code>POST</code></td><td><code>/notification/v3/sms/send</code></td><td>Send an SMS (1–10 E.164 numbers)</td></tr><tr><td><code>POST</code></td><td><code>/notification/internal/migrate</code></td><td>Provision or migrate one tenant schema</td></tr><tr><td><code>GET</code></td><td><code>/notification/actuator/health</code></td><td>Health check</td></tr></tbody></table>

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/notification/src/main/resources/db/migration` create these tables:

* `notification_template`

## Configuration

| Property                                          | Environment variable                              | Default                      | Description                                                                                                                                                                                                                                      |
| ------------------------------------------------- | ------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `server.servlet.context-path`                     | `SERVER_CONTEXT_PATH`                             | `/notification`              | Service context path                                                                                                                                                                                                                             |
| `server.port`                                     | `HTTP_PORT`                                       | `8091`                       | HTTP port when the service runs standalone                                                                                                                                                                                                       |
| `digit.tenant-migration.enabled`                  | `SCHEMA_SEPARATION_MODE`                          | `false`                      | Per-tenant schema separation: tenant-schema request routing and the `account-migration` consumer. Standalone, the service reads `SCHEMA_SEPARATION_MODE`; in the bundles the property is set from `TENANT_MIGRATION_ENABLED`.                    |
| `digit.tenant-migration.topic`                    | `SCHEMA_SEPARATION_TOPIC`                         | `account-migration`          | Tenant-provisioning topic                                                                                                                                                                                                                        |
| `notification.template-config.host`               | `TEMPLATE_CONFIG_HOST`                            | `http://localhost:8080`      | Template Config base uniform resource locator (URL). The bundles set it to their own address. A standalone Template Config listens on `8092`, not `8080`, so set it when you run the two standalone.                                             |
| `notification.template-config.path`               | `TEMPLATE_CONFIG_PATH`                            | `/template-config/v3/render` | Enrichment path                                                                                                                                                                                                                                  |
| `notification.filestore.host`                     | `FILESTORE_HOST`                                  | `http://localhost:8080`      | File Store base URL. In the single-container bundle the default reaches the co-located File Store; domain-bundles points it at `admin-bundle`. A standalone File Store listens on `8106`, not `8080`, so set it when you run the two standalone. |
| `notification.smtp.host` / `port`                 | `SMTP_HOST` / `SMTP_PORT`                         | `smtp.gmail.com` / `587`     | SMTP server                                                                                                                                                                                                                                      |
| `notification.smtp.username` / `password`         | `SMTP_USERNAME` / `SMTP_PASSWORD`                 | Placeholder / blank          | SMTP credentials. Supply them through secrets.                                                                                                                                                                                                   |
| `notification.sms.provider-url`                   | `SMS_PROVIDER_URL`                                | SMSCountry bulk endpoint     | SMS gateway URL                                                                                                                                                                                                                                  |
| `notification.sms.provider-username` / `password` | `SMS_PROVIDER_USERNAME` / `SMS_PROVIDER_PASSWORD` | Placeholders                 | SMS gateway credentials. Supply them through secrets.                                                                                                                                                                                            |

{% hint style="info" %}
**Note:** Publishing and the asynchronous consumers use the `org.digit:tracer` publish/subscribe client. When the tracer's pub/sub type is not set, as in a standalone run with default properties, they become no-ops and no broker is needed. The bundles set it from `PUBSUB_TYPE` (default `kafka`) and enable tenant migration through `TENANT_MIGRATION_ENABLED`.
{% endhint %}

{% hint style="info" %}
**Note:** SMSCountry answers HTTP `200` even when the error is in the response body (for example, invalid credentials), and the provider checks only the status code. Wrong SMS credentials can therefore report success. Check gateway delivery separately.
{% endhint %}

### Dependencies

<table><thead><tr><th width="165.8515625">Direction</th><th width="234.27734375">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>Template Config</td><td>Only when a request sets <code>enrich: true</code></td></tr><tr><td>Upstream</td><td>File Store</td><td>Only for email attachments</td></tr><tr><td>External</td><td>SMTP server, SMS gateway</td><td>At send time</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional: asynchronous consumers and outbound events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>OTP, Account</td><td>OTP delivery and registration or first-login emails</td></tr></tbody></table>

### Deployment Notes

* Notification belongs to the **notification** domain: `notification-bundle` in domain-bundles, `dev-bundle` in single-container. In domain-bundles, its Template Config calls stay on loopback, and its File Store calls go to `admin-bundle`.
* An init container (the `-db` image) applies the public-schema migrations; nothing migrates at service start. Tenant schemas are created from `account-migration`, or on demand through `POST /notification/internal/migrate` (standalone) or `POST /internal/migrate` (bundle).
* To add an email or SMS provider, implement `EmailProvider` or `SMSProvider` and register it in `ProvidersConfig`. Only one provider of each kind is active at a time.

## Related Pages

* [Notifications & Templates configuration](../../deploy/configure-digit/notifications-and-templates.md)
* [Template Config](template-config.md) · [OTP](otp.md) · [Notify](notify.md)
