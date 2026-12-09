# Account

## Overview

The Account service manages tenants and their configuration. It provisions a Keycloak realm for each tenant, runs OTP-backed self-registration flows and announces each new tenant to the rest of the platform. This page is for architects and operators who onboard tenants or need to know how tenant creation works across services.

{% hint style="info" %}
**Full reference:** [Account service README](https://github.com/digitnxt/digit3/blob/master/src/services/account/README.md) ·&#x20;

**Application programming interface (API) specification:** [Account (Tenant)](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/account.md)
{% endhint %}

Account is where every tenant starts. Creating a tenant here does three things:

* Creates the tenant record.
* Provisions the tenant's Keycloak realm and clients. Kong's authorisation resources come from this realm.
* Publishes a tenant migration event on `account-migration`. Every service that keeps per-tenant schemas consumes the event and creates and migrates the tenant's schema.

The service also stores tenant configuration and supports citizen self-registration with one-time password (OTP) verification.

### Key capabilities

* Create, search, update and delete tenants.
* Create, search and update tenant configuration.
* Self-registration flow: start, verify OTP and resend OTP.
* Keycloak realm and client automation, including token lifespans for new realms.
* Optional platform-operator authorisation for tenant create, update and delete, using a token from the platform realm.
* Tenant lifecycle and tenant migration events.
* Canonical APIs that use `requestMetadata`, `ResponseMetadata` and `data`.
* Actuator health, metrics and Prometheus endpoints.

## Architecture

<table><thead><tr><th width="156.70703125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code></td></tr><tr><td>Data store</td><td>PostgreSQL, <code>public</code> schema only. Account's data is the platform tenant registry, so the service has no tenant-schema migration of its own.</td></tr><tr><td>Cache</td><td>Redis holds pending self-registrations. The service connects at startup and fails to boot if Redis is unreachable.</td></tr><tr><td>Identity</td><td>Keycloak Admin APIs for realm, client and user operations</td></tr><tr><td>Events</td><td><code>account-create-tenant</code>, <code>account-update-tenant</code>, <code>account-delete-tenant</code>, <code>account-create-tenant-config</code>, <code>account-update-tenant-config</code>, and the tenant migration topic <code>account-migration</code></td></tr></tbody></table>

### API Specifications

#### API Contract Link

* API specification: [Account (Tenant)](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/account.md)
* Service reference: [Account service README](https://github.com/digitnxt/digit3/blob/master/src/services/account/README.md)

#### APIs

The 3.0 routes take `X-Tenant-ID` on tenant-scoped endpoints, `X-User-ID` on writes, and an optional `X-Request-ID`.

<table><thead><tr><th width="129.38671875">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/account/v3/tenants</code></td><td>Create a tenant</td></tr><tr><td><code>GET</code></td><td><code>/account/v3/tenants</code></td><td>Search tenants</td></tr><tr><td><code>PUT</code></td><td><code>/account/v3/tenants/{id}</code></td><td>Update a tenant</td></tr><tr><td><code>DELETE</code></td><td><code>/account/v3/tenants/{id}</code></td><td>Delete a tenant</td></tr><tr><td><code>POST</code></td><td><code>/account/v3/tenants/registrations</code></td><td>Start tenant registration</td></tr><tr><td><code>POST</code></td><td><code>/account/v3/tenants/registrations/verify</code></td><td>Verify the registration OTP</td></tr><tr><td><code>POST</code></td><td><code>/account/v3/tenants/registrations/resend</code></td><td>Resend the registration OTP</td></tr><tr><td><code>POST</code></td><td><code>/account/v3/config</code></td><td>Create tenant configuration</td></tr><tr><td><code>GET</code></td><td><code>/account/v3/config</code></td><td>Search tenant configuration</td></tr><tr><td><code>PUT</code></td><td><code>/account/v3/config/{id}</code></td><td>Update tenant configuration</td></tr></tbody></table>

Canonical twins are served under `/account/v3/canonical/...`.

{% hint style="info" %}
**Warning:** In the standard DIGIT 3.0 installation, the context path and the Kong route are `/account`. The published API specification uses `/accounts/v3` as the base path. Use `/account/v3` against an installed platform.
{% endhint %}

### Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/account/src/main/resources/db/migration` create these tables:

* `tenant_v1`
* `tenant_config_v1`

### Web Sequence Diagrams

<figure><img src="../../.gitbook/assets/design-services-account-1.png" alt=""><figcaption></figcaption></figure>

## Configuration

| Property                                           | Environment variable          | Default                          | Description                                                                                                                                                                                  |
| -------------------------------------------------- | ----------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`                      | `CONTEXT_PATH`                | `/account`                       | Service context path                                                                                                                                                                         |
| `server.port`                                      | `SERVER_PORT`                 | `8094`                           | Hypertext Transfer Protocol (HTTP) port when the service runs standalone. Master Data Management Service (MDMS) v2 uses the same default, so change one of them if you run both on one host. |
| `account.server.canonical-api-prefix`              | `CANONICAL_API_PREFIX`        | `canonical`                      | Canonical route prefix                                                                                                                                                                       |
| `account.keycloak.base-url`                        | `KEYCLOAK_BASE_URL`           | `http://keycloak:8080/keycloak`  | Keycloak base uniform resource locator (URL), including its context path                                                                                                                     |
| `account.keycloak.public-base-url`                 | `KEYCLOAK_PUBLIC_BASE_URL`    | Placeholder; **always set it**   | Browser-reachable Keycloak URL, used in emailed links and to derive the expected token issuer                                                                                                |
| `account.keycloak.admin-user`                      | `KEYCLOAK_ADMIN_USER`         | `admin`                          | Keycloak admin user. Supply the password (`KEYCLOAK_ADMIN_PASS`) through a secret.                                                                                                           |
| `account.keycloak.tokens.access-token-lifespan`    | `ACCESS_TOKEN_LIFESPAN`       | `14400`                          | Access-token lifespan (seconds) for new realms                                                                                                                                               |
| `account.keycloak.tokens.sso-session-max-lifespan` | `SSO_SESSION_MAX_LIFESPAN`    | `36000`                          | Single sign-on (SSO) session maximum lifespan (seconds) for new realms                                                                                                                       |
| `account.otp.base-url`                             | `OTP_BASE_URL`                | `http://localhost:8107/`         | OTP service base URL. The default does not match OTP's standalone port (`8110`), so set it when you run the two standalone. The bundles set it themselves.                                   |
| `account.otp.bootstrap-purposes`                   | `OTP_BOOTSTRAP_PURPOSES`      | `login,registration`             | OTP purposes seeded when a tenant is created                                                                                                                                                 |
| `account.notification.base-url`                    | `NOTIFICATION_BASE_URL`       | `http://notification-java:8080/` | Notification service base URL                                                                                                                                                                |
| `account.notification.enabled`                     | `NOTIFICATION_ENABLED`        | `true`                           | Email the generated tenant-admin password                                                                                                                                                    |
| `account.auth.enabled`                             | `PLATFORM_AUTH_ENABLED`       | `true`                           | Require a platform-realm token for tenant create, update and delete                                                                                                                          |
| `account.auth.platform-realm`                      | `PLATFORM_AUTH_REALM`         | `master`                         | Realm that issues platform-operator tokens                                                                                                                                                   |
| `account.auth.required-role`                       | `PLATFORM_AUTH_REQUIRED_ROLE` | `SUPERADMIN`                     | Role the platform-operator token must carry                                                                                                                                                  |
| `account.signup.enabled`                           | `SIGNUP_ENABLED`              | `true`                           | Enable the self-registration endpoints                                                                                                                                                       |
| `account.pubsub.enabled`                           | `PUBSUB_ENABLED`              | `true`                           | Publish lifecycle events                                                                                                                                                                     |
| `account.pubsub.topics.migration-topic`            | `PUBSUB_TOPIC_MIGRATION`      | `account-migration`              | Tenant migration topic                                                                                                                                                                       |

{% hint style="info" %}
**Warning:** Kong's `token-revocation` plugin keeps revocation entries for `ssoSessionMaxLifespan + accessTokenLifespan`. If you raise either Keycloak lifespan, raise the plugin's `revocation_ttl` to match. See [API Gateway (Kong)](kong-api-gateway.md).
{% endhint %}

### Dependencies

<table><thead><tr><th width="161.08203125">Direction</th><th width="168.40234375">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Keycloak</td><td>Required for realm and user operations</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Required, for pending self-registrations</td></tr><tr><td>Upstream</td><td>OTP</td><td>Required for registration verification</td></tr><tr><td>Upstream</td><td>Notification</td><td>Optional, to email the tenant-admin password</td></tr><tr><td>Infrastructure</td><td>Kafka (default) or Redis Streams</td><td>Carries lifecycle events and <code>account-migration</code>. Tenant schema provisioning depends on it, so Account and the consuming services must use the same backend (<code>PUBSUB_TYPE</code>).</td></tr><tr><td>Downstream</td><td>Every service with tenant schemas</td><td>Consumes <code>account-migration</code></td></tr></tbody></table>

## Deployment Notes

* Account belongs to the **identity** domain: it runs in `identity-bundle` in the domain-bundles shape and in `dev-bundle` in the single-container shape. In the domain-bundles shape, its OTP calls stay on loopback, and its Notification calls go to `notification-bundle`.
* The bundle manifest marks Account as a public-only service (`publicSchemaTable: account_schema`). The init container migrates its tables in `public`, and the service has no `/internal/migrate` registration.
* Kong exposes `/account` **without** authentication plugins, so you can create a tenant before any realm exists. Writes to `/account/v3/config` (`POST`, `PUT`) go through the full plugin chain. Reads (`GET`) are left open so that a tenant's login screen can load its configuration, so keep secrets out of tenant configuration.
* Because the gateway does not protect tenant creation, the service protects it itself when `PLATFORM_AUTH_ENABLED=true`. The DIGIT-DevOps charts set `PLATFORM_AUTH_ENABLED=false` and `SIGNUP_ENABLED=true`, which leaves tenant create, update and delete reachable without a token. For an internet-facing installation, enable platform authorisation and decide whether self-registration should stay on: `registrations/verify` creates a tenant through the same code path and is not covered by the platform check.
* The charts set `KEYCLOAK_PUBLIC_BASE_URL`, `CLIENT_REDIRECT_URL` and `FIRST_LOGIN_URLS` from your domain.

## Related Pages

* [Tenant Onboarding](../../deploy/configure-digit/tenant-onboarding.md)
* [Users, Roles & Access](../../deploy/configure-digit/users-roles-and-access.md)
* [Multi-Tenancy](../architecture/multi-tenancy.md)
* [Security & Identity](../architecture/security-and-identity.md)
* [OTP](otp.md) ; [Notification](notification.md) ; [API Gateway (Kong)](kong-api-gateway.md)
