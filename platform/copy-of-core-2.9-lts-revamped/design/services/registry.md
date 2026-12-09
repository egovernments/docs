# Registry

## Overview

The Registry service is a configurable registry framework. A tenant defines a schema and then stores, searches and versions JavaScript Object Notation (JSON) records against it, without building a separate service for each registry type. This page is for architects and developers who model domain registries, such as institutions or bank accounts, on the platform.

{% hint style="info" %}
**Full reference:** [Registry service README](https://github.com/digitnxt/digit3/blob/master/src/services/registry/README.md) ·&#x20;

**Application programming interface (API) specification:** [Registry](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/registry.md)
{% endhint %}

Registry stores tenant-scoped schemas and JSON data. Each record is stored as binary JSON (JSONB) with a generated top-level registry identifier (ID), and the service keeps a history of each record's versions under that ID. Records can optionally be signed with Vault transit keys and verified later.

Other platform services use Registry for their own reference data. For example, the Payment Gateway service looks up a tenant's bank account in the `bank-account` registry schema.

### Key Capabilities

* Create, list, get, update and delete schemas per tenant.
* Schema metadata for uniqueness (`xUnique`) and indexes (`xIndexes`).
* Field-value existence checks.
* Create, get, update, verify and soft-delete data records.
* Search with exact filters and JSON containment.
* Latest record or full history by `registryId`.
* Optional asynchronous persistence through Kafka or Redis.
* Optional Vault signing and signature verification.
* Schema-per-tenant support and canonical APIs.

## Architecture

<table><thead><tr><th width="168.58984375">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code>, Flyway</td></tr><tr><td>Data store</td><td>PostgreSQL JSONB</td></tr><tr><td>IDs</td><td><code>registryId</code> generated through ID Generation (template <code>registryId</code> by default)</td></tr><tr><td>Signing</td><td>Optional Vault transit engine (mount <code>transit</code>, key prefix <code>registry-</code>)</td></tr><tr><td>Asynchronous writes</td><td>Optional. Data writes are queued on <code>registry.persistence</code> instead of being written inline.</td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [Registry](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/registry.md)
* Service reference: [Registry service README](https://github.com/digitnxt/digit3/blob/master/src/services/registry/README.md)

### APIs

All 3.0 routes, reads included, require both `X-Tenant-ID` and `X-User-ID`; `X-Request-ID` is optional.

<table><thead><tr><th width="116.11328125">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/registry/v3/schema</code></td><td>Create a schema</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/schema</code></td><td>List schemas</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/schema/{schemaCode}</code></td><td>Get a schema</td></tr><tr><td><code>PUT</code></td><td><code>/registry/v3/schema/{schemaCode}</code></td><td>Update a schema</td></tr><tr><td><code>DELETE</code></td><td><code>/registry/v3/schema/{schemaCode}</code></td><td>Delete a schema</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/schema/{schemaCode}/_isExist</code></td><td>Check whether a field value exists</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/{schemaCode}/data</code></td><td>Create data</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data?id={id}</code></td><td>Get data by row ID</td></tr><tr><td><code>PUT</code></td><td><code>/registry/v3/{schemaCode}/data?id={id}</code></td><td>Update data</td></tr><tr><td><code>DELETE</code></td><td><code>/registry/v3/{schemaCode}/data/{id}</code></td><td>Delete data (soft delete)</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_exists?id={id}</code></td><td>Check whether a data row exists</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_registry?registryId={registryId}&#x26;history=false</code></td><td>Latest data by registry ID</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_registry?registryId={registryId}&#x26;history=true</code></td><td>History by registry ID</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_verify?id={id}</code></td><td>Verify a data signature (by <code>id</code> or <code>registryId</code>)</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/{schemaCode}/data/_search</code></td><td>Search data with <code>filters</code> and <code>contains</code></td></tr></tbody></table>

Canonical twins are served under `/registry/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/registry/src/main/resources/db/migration` create these tables:

* `schemas`
* `registry_data`
* `registry_data_histories`
* `audit_logs`
* `idgen_templates`
* `idgen_sequence_resets`
* `idgen_sequence_lookup`

## Configuration

| Property                               | Environment variable        | Default                       | Description                                                                                                                                                                                                      |
| -------------------------------------- | --------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`          | `SERVER_CONTEXT_PATH`       | `/registry`                   | Service context path                                                                                                                                                                                             |
| `server.port`                          | `PORT`                      | `8080`                        | Hypertext Transfer Protocol (HTTP) port                                                                                                                                                                          |
| `registry.server.canonical-api-prefix` | `CANONICAL_API_PREFIX`      | `canonical`                   | Canonical route prefix                                                                                                                                                                                           |
| `registry.search.default-limit`        | `SEARCH_DEFAULT_LIMIT`      | `100`                         | Default search limit                                                                                                                                                                                             |
| `registry.search.max-limit`            | `SEARCH_MAX_LIMIT`          | `1000`                        | Maximum search limit                                                                                                                                                                                             |
| `registry.async-persistence.enabled`   | `ASYNC_PERSISTENCE_ENABLED` | `false`                       | Queue data writes instead of writing inline                                                                                                                                                                      |
| `registry.idgen.base-url`              | `IDGEN_BASE_URL`            | `http://localhost:8080/idgen` | ID Generation base uniform resource locator (URL). The bundles set it to a loopback URL on the bundle port. A standalone ID Generation listens on `8100`, not `8080`, so set it when you run the two standalone. |
| `registry.idgen.template-id`           | `IDGEN_TEMPLATE_ID`         | `registryId`                  | ID Generation template for registry IDs                                                                                                                                                                          |
| `registry.vault.required`              | `VAULT_REQUIRED`            | `false`                       | Require Vault signing                                                                                                                                                                                            |
| `digit.tenant-migration.enabled`       | `SCHEMA_SEPARATION_MODE`    | `true`                        | Schema-per-tenant separation. Standalone, the service reads `SCHEMA_SEPARATION_MODE`; in the bundles the property is set from `TENANT_MIGRATION_ENABLED` (default `false`).                                      |

### Dependencies

<table><thead><tr><th width="153.62109375">Direction</th><th width="163.06640625">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>ID Generation</td><td>Optional but recommended, for <code>registryId</code></td></tr><tr><td>Infrastructure</td><td>Vault</td><td>Optional, for signing and verification</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for asynchronous persistence. Tenant provisioning consumes <code>account-migration</code> on the same backend Account publishes to (<code>PUBSUB_TYPE</code>).</td></tr><tr><td>Downstream</td><td>Payment Gateway</td><td>Bank-account lookup (AXIS gateway only)</td></tr></tbody></table>

### Deployment Notes

* Registry belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container. Inside both bundles, its ID Generation calls go over loopback (`http://localhost:<port>/idgen`).
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /registry/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* Unlike most services, Registry enables schema separation by default (`SCHEMA_SEPARATION_MODE=true`).

## Related Pages

* [Master Data & Registry Schemas](../../deploy/configure-digit/master-data-and-registry-schemas.md)
* [ID Generation](id-generation.md) · [Payment Gateway](payment-gateway.md) · [MDMS v2](master-data-management-service-v2.md)
* [Data Architecture](../architecture/data-architecture.md)
