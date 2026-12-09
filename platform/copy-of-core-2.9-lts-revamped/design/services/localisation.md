# Localisation

## Overview

The Localisation service stores and serves the localised messages that DIGIT applications display, keyed by tenant, module, locale and message code. This page is for architects and implementers who add languages or load message bundles for a tenant.

{% hint style="info" %}
**Full reference:** [Localisation service README](https://github.com/digitnxt/digit3/blob/master/src/services/localization/README.md) ·&#x20;

**Application programming interface (API) specification:** [Localisation](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/localization.md)
{% endhint %}

Localisation is the central message store for DIGIT user interfaces and services. Reads are served through a Redis cache for low latency. Each write invalidates the affected tenant, module and locale cache keys once the write commits, so clients do not keep reading stale messages.

A message is identified by `code`, `module` and `locale`:

```json
{
  "messages": [
    { "code": "COMMON_SUBMIT", "message": "Submit", "module": "rainmaker-common", "locale": "en_IN" }
  ]
}
```

### Key Capabilities

* Create, update, upsert, search and delete messages.
* Search by tenant, module, locale and message codes.
* Missing-message analysis across locales.
* Redis cache with wildcard invalidation for common search patterns, and a cache-bust endpoint.
* Optional message lifecycle events.
* Optional schema-per-tenant separation.
* Canonical APIs.

## Architecture

<table><thead><tr><th width="133.76171875">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL</td></tr><tr><td>Cache</td><td>Redis (recommended)</td></tr><tr><td>Events</td><td><code>localization-create-message</code>, <code>localization-update-message</code>, <code>localization-upsert-message</code>, <code>localization-delete-message</code></td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [Localisation](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/localization.md)
* Service reference: [Localisation service README](https://github.com/digitnxt/digit3/blob/master/src/services/localization/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Writes also require `X-User-ID`.

<table><thead><tr><th width="116.6171875">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/localization/v3/messages</code></td><td>Create messages</td></tr><tr><td><code>GET</code></td><td><code>/localization/v3/messages</code></td><td>Search messages by module, locale and codes</td></tr><tr><td><code>PUT</code></td><td><code>/localization/v3/messages</code></td><td>Update messages</td></tr><tr><td><code>PUT</code></td><td><code>/localization/v3/messages/upsert</code></td><td>Create or update messages</td></tr><tr><td><code>DELETE</code></td><td><code>/localization/v3/messages?uuid={uuid}</code></td><td>Delete a message</td></tr><tr><td><code>POST</code></td><td><code>/localization/v3/messages/missing</code></td><td>Find missing messages</td></tr><tr><td><code>DELETE</code></td><td><code>/localization/v3/cache</code></td><td>Clear the localisation cache</td></tr></tbody></table>

Canonical twins are served under `/localization/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/localization/src/main/resources/db/migration` create these tables:

* `localisation`

## Configuration

| Property                                   | Environment variable     | Default               | Description                                                                                                                                                                             |
| ------------------------------------------ | ------------------------ | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`              | `SERVER_CONTEXT_PATH`    | `/localization`       | Service context path                                                                                                                                                                    |
| `server.port`                              | `HTTP_PORT`              | `8088`                | Hypertext Transfer Protocol (HTTP) port when the service runs standalone                                                                                                                |
| `localization.server.canonical-api-prefix` | `CANONICAL_API_PREFIX`   | `canonical`           | Canonical route prefix                                                                                                                                                                  |
| `localization.grpc.enabled`                | `GRPC_ENABLED`           | `false`               | gRPC server toggle                                                                                                                                                                      |
| `localization.pubsub.enabled`              | `PUBSUB_ENABLED`         | `true`                | Publish events                                                                                                                                                                          |
| `localization.pubsub.type`                 | `PUBSUB_TYPE`            | `kafka`               | Kafka or Redis                                                                                                                                                                          |
| `digit.tenant-migration.enabled`           | `SCHEMA_SEPARATION_MODE` | `false`               | Schema-per-tenant separation (the chart sets it to `true`). Standalone, the service reads `SCHEMA_SEPARATION_MODE`; in the bundles the property is set from `TENANT_MIGRATION_ENABLED`. |
| `digit.tenant-migration.schema-table`      | `MIGRATION_SCHEMA_TABLE` | `localization_schema` | Flyway history table                                                                                                                                                                    |
| Redis cache address                        | `REDIS_ADDRESS`          | `localhost:6379`      | Redis host and port for the message cache (`REDIS_PASSWORD` and `REDIS_DB` are also read)                                                                                               |

### Dependencies

<table><thead><tr><th width="175.41796875">Direction</th><th width="267.46875">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Recommended, for the cache</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>User interfaces and domain services</td><td>Read messages</td></tr></tbody></table>

Localisation makes no synchronous calls to other platform services.

### Deployment Notes

* Localisation belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /localization/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Localisation configuration](../../deploy/configure-digit/localisation.md)
* [DIGIT CLI](../../deploy/configure-digit/digit-cli.md)
