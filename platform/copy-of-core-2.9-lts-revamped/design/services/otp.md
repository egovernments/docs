# OTP

## Overview

The OTP service generates, resends, verifies and invalidates one-time passwords (OTPs). Authentication, registration and other service workflows use it. Delivery of the code goes through the Notification service. This page is for architects and operators who configure login and registration flows.

{% hint style="info" %}
**Full reference:** [OTP service README](https://github.com/digitnxt/digit3/blob/master/src/services/otp/README.md) ·&#x20;

**Application programming interface (API) specification:** [OTP](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/otp.md)
{% endhint %}

OTP provides reusable OTP generation and verification across DIGIT services. Each tenant has OTP configuration that sets length, character set, lifetime, resend and attempt limits. The service enforces those limits, stores OTPs as hash-based message authentication code (HMAC) hashes rather than in clear text, and hands the code to the Notification service for delivery.

The Account service seeds the `login` and `registration` OTP purposes when it creates a tenant (`account.otp.bootstrap-purposes`). Keycloak's email and short message service (SMS) OTP login also calls this service.

### Key Capabilities

* Configurable OTP length, character set and lifetime.
* Resend delay and resend count limits, and a maximum number of verification attempts.
* A single-active-OTP mode and a resend-same-code mode.
* Rate limiting by destination and by Internet Protocol (IP).
* Optional asynchronous notification dispatch.
* Tenant-scoped configuration APIs, keyed by tenant and purpose.
* Optional Vault integration.
* Lifecycle events: `otp-generate-otp`, `otp-resend-otp`, `otp-verify-otp`, `otp-invalidate-otp`.
* Canonical APIs.

## Architecture

<table><thead><tr><th width="163.7578125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL; OTPs are stored as HMAC hashes</td></tr><tr><td>Cache</td><td>Redis, optional, for rate limiting</td></tr><tr><td>Delivery</td><td>Notification service (<code>NOTIFY_BASE_URL</code>), asynchronous by default (<code>NOTIFY_ASYNC=true</code>)</td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [OTP](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/otp.md)
* Service reference: [OTP service README](https://github.com/digitnxt/digit3/blob/master/src/services/otp/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Write and configuration endpoints also take `X-User-ID`.

<table><thead><tr><th width="139.1640625">Method</th><th width="228.78125">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/otp/v3/generate</code></td><td>Generate an OTP</td></tr><tr><td><code>POST</code></td><td><code>/otp/v3/verify</code></td><td>Verify an OTP</td></tr><tr><td><code>POST</code></td><td><code>/otp/v3/resend</code></td><td>Resend an OTP</td></tr><tr><td><code>POST</code></td><td><code>/otp/v3/invalidate</code></td><td>Invalidate an OTP</td></tr><tr><td><code>POST</code></td><td><code>/otp/v3/config</code></td><td>Create OTP configuration</td></tr><tr><td><code>GET</code></td><td><code>/otp/v3/config</code></td><td>Get OTP configuration</td></tr><tr><td><code>PUT</code></td><td><code>/otp/v3/config</code></td><td>Update OTP configuration</td></tr><tr><td><code>DELETE</code></td><td><code>/otp/v3/config</code></td><td>Delete OTP configuration</td></tr></tbody></table>

Canonical twins are served under `/otp/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/otp/src/main/resources/db/migration` create these tables:

* `otp_records`
* `otp_audit`
* `otp_config`

### Web Sequence Diagrams

<figure><img src="../../.gitbook/assets/design-services-otp-1.png" alt=""><figcaption></figcaption></figure>

## Configuration

| Property                                    | Environment variable         | Default                 | Description                                                              |
| ------------------------------------------- | ---------------------------- | ----------------------- | ------------------------------------------------------------------------ |
| `server.servlet.context-path`               | `SERVER_CONTEXT_PATH`        | `/otp`                  | Service context path                                                     |
| `server.port`                               | `HTTP_PORT`                  | `8110`                  | Hypertext Transfer Protocol (HTTP) port when the service runs standalone |
| `otp.api.canonical-prefix`                  | `CANONICAL_API_PREFIX`       | `canonical`             | Canonical route prefix                                                   |
| `otp.default-otp-length`                    | `OTP_LENGTH`                 | `6`                     | Default OTP length                                                       |
| `otp.default-otp-charset`                   | `OTP_CHARSET`                | `digits`                | Default character set                                                    |
| `otp.default-otp-lifetime-seconds`          | `OTP_LIFETIME_SECONDS`       | `300`                   | Validity period (seconds)                                                |
| `otp.resend-delay-seconds`                  | `RESEND_DELAY_SECONDS`       | `30`                    | Minimum wait before a resend                                             |
| `otp.max-resend-count`                      | `MAX_RESEND_COUNT`           | `3`                     | Maximum resends                                                          |
| `otp.max-verify-attempts`                   | `MAX_VERIFY_ATTEMPTS`        | `5`                     | Maximum verification attempts                                            |
| `otp.enable-rate-limit`                     | `ENABLE_RATE_LIMIT`          | `true`                  | Rate limiting                                                            |
| `otp.max-generate-per-destination-per-hour` | `MAX_GENERATE_PER_DEST_HOUR` | `5`                     | Generations per destination per hour                                     |
| `otp.hmac-secret`                           | `HMAC_SECRET`                | Placeholder             | Key for hashing stored OTPs. Always supply it through a secret.          |
| `otp.notification-base-url`                 | `NOTIFY_BASE_URL`            | `http://localhost:8091` | Notification service base uniform resource locator (URL)                 |
| `otp.notify-async`                          | `NOTIFY_ASYNC`               | `true`                  | Dispatch notifications asynchronously                                    |
| `otp.vault.enabled`                         | `VAULT_ENABLED`              | `false`                 | Vault integration                                                        |
| `otp.pubsub.enabled`                        | `PUBSUB_ENABLED`             | `false`                 | Publish lifecycle events                                                 |
| `digit.tenant-migration.enabled`            | `TENANT_MIGRATION_ENABLED`   | `false`                 | Schema-per-tenant separation                                             |

{% hint style="info" %}
**Warning:** The DIGIT-DevOps OTP chart sets `NOTIFY_ASYNC=false`, so OTP generation waits for Notification and the mail or SMS provider. A slow provider can exceed Keycloak's HTTP client timeout and make a login fail even though the code arrives later. The Keycloak chart sets `HTTP_CLIENT_REQUEST_TIMEOUT_MS=14000` for this reason. If you change either value, keep the Keycloak timeout longer than a provider sends. See [Troubleshooting](../../deploy/setup-digit/troubleshooting.md).
{% endhint %}

### Dependencies

<table><thead><tr><th width="159.01171875">Direction</th><th width="188.796875">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>Notification</td><td>Delivers OTPs</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Optional</td></tr><tr><td>Infrastructure</td><td>Vault</td><td>Optional</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>Account, Keycloak</td><td>Registration and login flows</td></tr></tbody></table>

### Deployment Notes

* OTP belongs to the **identity** domain: `identity-bundle` in domain-bundles, `dev-bundle` in single-container. Account reaches it over loopback inside the bundle. In domain-bundles, OTP reaches Notification at `notification-bundle`.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /otp/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* The DIGIT-DevOps OTP chart enables tenant migration and lifecycle events (`TENANT_MIGRATION_ENABLED=true`, `PUBSUB_ENABLED=true`) and reads `HMAC_SECRET` from the `hmac-secret` secret. It also relaxes the limits for testing: `ENABLE_RATE_LIMIT=false`, `MAX_RESEND_COUNT=300` and `MAX_VERIFY_ATTEMPTS=500`. Tighten these values for production.

## Related Pages

* [Users, Roles & Access](../../deploy/configure-digit/users-roles-and-access.md)
* [Notifications & Templates configuration](../../deploy/configure-digit/notifications-and-templates.md)
* [Account](account.md) · [Notification](notification.md)
* [Security & Identity](../architecture/security-and-identity.md)
