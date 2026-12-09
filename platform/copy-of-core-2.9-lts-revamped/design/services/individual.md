# Individual

## Overview

The Individual service is the platform's register of people. It stores profile, contact, address, identifier and document data for each person, scoped to a tenant. This page is for architects and developers who store citizen or employee personal data, or who need to know how that data is protected.

{% hint style="info" %}
**Full reference:** [Individual service README](https://github.com/digitnxt/digit3/blob/master/src/services/individual/README.md) ·&#x20;

**Application programming interface (API) specification:** [Individual](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/individual.md)
{% endhint %}

Individual is a reusable person registry for DIGIT services. Other services refer to people by their individual identifier (ID) instead of keeping their own copies of personal data. The Employee service, for example, links each employee to an individual.

The service also holds per-tenant **individual configuration**: validation patterns and uniqueness rules that apply when records are created or updated.

### Key capabilities

* Create, search, get, update and delete individuals, plus an existence check.
* Upsert and search individual configuration per tenant.
* `individualId` generation through the ID Generation service (configurable template code).
* Optional encryption of personal data with HashiCorp Vault, with a hash-based message authentication code (HMAC) hash of the mobile number for search and uniqueness checks.
* Lifecycle events when publishing is enabled.
* Schema-per-tenant support.
* Canonical APIs and actuator health and Prometheus endpoints.

## Architecture

<table><thead><tr><th width="165.61328125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL</td></tr><tr><td>Security</td><td>Optional Vault integration (AppRole) and an HMAC secret for sensitive fields</td></tr><tr><td>Events</td><td><code>individual-create-individual</code>, <code>individual-update-individual</code>, <code>individual-delete-individual</code>, <code>individual-upsert-config</code></td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-services-individual-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

### API Contract Link

* API specification: [Individual](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/individual.md)
* Service reference: [Individual service README](https://github.com/digitnxt/digit3/blob/master/src/services/individual/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Writes also require `X-User-ID`.

<table><thead><tr><th width="119.19140625">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/individual/v3/individuals</code></td><td>Create an individual</td></tr><tr><td><code>GET</code></td><td><code>/individual/v3/individuals</code></td><td>Search individuals</td></tr><tr><td><code>GET</code></td><td><code>/individual/v3/individuals/exists</code></td><td>Check whether an individual exists</td></tr><tr><td><code>GET</code></td><td><code>/individual/v3/individuals/{id}</code></td><td>Get an individual by ID</td></tr><tr><td><code>PUT</code></td><td><code>/individual/v3/individuals/{id}</code></td><td>Update an individual</td></tr><tr><td><code>DELETE</code></td><td><code>/individual/v3/individuals/{id}</code></td><td>Delete an individual</td></tr><tr><td><code>POST</code></td><td><code>/individual/v3/configs</code></td><td>Upsert individual configuration</td></tr><tr><td><code>GET</code></td><td><code>/individual/v3/configs</code></td><td>Search individual configuration</td></tr></tbody></table>

Canonical twins are served under `/individual/v3/canonical/...`.

{% hint style="info" %}
**Warning:** In the standard DIGIT 3.0 installation, the context path and the Kong route are `/individual`. The service README and the published API specification show `/individuals/v3` as the base path. Use `/individual/v3` against an installed platform.
{% endhint %}

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/individual/src/main/resources/db/migration` create these tables:

* `individual_v3`
* `individual_address_v3`
* `individual_identifier_v3`
* `individual_document_v3`
* `individual_config_v3`

## Configuration

| Property                                 | Environment variable                | Default                  | Description                                                |
| ---------------------------------------- | ----------------------------------- | ------------------------ | ---------------------------------------------------------- |
| `server.servlet.context-path`            | `SERVER_CONTEXT_PATH`               | `/individual`            | Service context path                                       |
| `server.port`                            | `SERVER_PORT`                       | `8080`                   | Hypertext Transfer Protocol (HTTP) port                    |
| `individual.server.canonical-api-prefix` | `CANONICAL_API_PREFIX`              | `canonical`              | Canonical route prefix                                     |
| `individual.idgen.enabled`               | `IDGEN_ENABLED`                     | `true`                   | Generate `individualId` through ID Generation              |
| `individual.idgen.host`                  | `IDGEN_HOST`                        | `http://localhost:8100/` | ID Generation base uniform resource locator (URL)          |
| `individual.idgen.format`                | `IDGEN_INDIVIDUAL_ID_FORMAT`        | `individual`             | ID Generation template code                                |
| `individual.vault.enabled`               | `VAULT_ENABLED`                     | `false`                  | Encrypt personal data with Vault                           |
| `individual.vault.address`               | `VAULT_HOST`                        | `http://localhost:8202`  | Vault address                                              |
| `individual.vault.role-id` / `secret-id` | `VAULT_ROLE_ID` / `VAULT_SECRET_ID` | empty                    | Vault AppRole credentials. Supply them through a secret.   |
| `individual.hmac-secret`                 | `HMAC_SECRET`                       | empty                    | HMAC key for sensitive fields. Supply it through a secret. |
| `individual.pubsub.enabled`              | `PUBSUB_ENABLED`                    | `false`                  | Publish lifecycle events                                   |
| `digit.tenant-migration.enabled`         | `TENANT_MIGRATION_ENABLED`          | `false`                  | Schema-per-tenant separation                               |

### Dependencies

<table><thead><tr><th width="166.61328125">Direction</th><th width="188.5078125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>ID Generation</td><td>Optional but recommended, for <code>individualId</code></td></tr><tr><td>Infrastructure</td><td>Vault</td><td>Optional, for encryption of personal data</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>Employee</td><td>Optional validation of, and lookups on, individuals</td></tr></tbody></table>

### Deployment Notes

* Individual belongs to the **identity** domain: `identity-bundle` in domain-bundles, `dev-bundle` in single-container. In the domain-bundles shape, its ID Generation calls go to `admin-bundle`.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /individual/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* The DIGIT-DevOps chart enables lifecycle events and tenant migration, reads `HMAC_SECRET` from a secret, and sets `VAULT_ENABLED` from the chart value `vault-enabled` (default `"false"`).
* To encrypt personal data at rest, enable Vault and set the HMAC secret. See PII Encryption (Vault).

## Related Pages

* [PII Encryption (Vault)](../../deploy/configure-digit/personal-identifier-information-pii-encryption-vault.md)
* [Users, Roles & Access](../../deploy/configure-digit/users-roles-and-access.md)
* [Employee](employee.md) · [ID Generation](id-generation.md)
* [Security & Identity](../architecture/security-and-identity.md)
