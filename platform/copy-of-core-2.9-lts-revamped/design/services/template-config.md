# Template Config

## Overview

The Template Config service holds per-tenant template configurations and exposes a render endpoint. The endpoint turns a raw payload into structured, enriched data, ready for a notification template. This page is for architects and implementers who build notification content that needs data from other services.

{% hint style="info" %}
**Full reference:** [Template Config README](https://github.com/digitnxt/digit3/blob/master/src/utilities/template-config/README.md) (source under `src/utilities/template-config`) ·&#x20;

**Application programming interface (API) specification:** no page is published in this documentation.
{% endhint %}

A template configuration has two parts:

* **`fieldMapping`**: JSONPath expressions that extract values from the incoming payload.
* **`apiMapping`**: Hypertext Transfer Protocol (HTTP) `GET` lookups. Each lookup builds its uniform resource locator (URL) from the payload and maps values from the response with JSONPath.

When the Notification service renders a template with `enrich: true`, it first calls `POST /template-config/v3/render` and substitutes the template with the returned `data`.

```json
{
  "templateId": "user-profile",
  "fieldMapping": { "userName": "$.user.name", "userEmail": "$.user.email" },
  "apiMapping": [
    {
      "method": "GET",
      "endpoint": {
        "base": "https://api.example.com",
        "path": "/users/{{userId}}",
        "pathParams": { "userId": "$.user.id" }
      },
      "responseMapping": { "userStatus": "$.status" }
    }
  ]
}
```

### Key Capabilities

* Create, update, search and delete template configurations.
* Append-only versioning: updates create new versions, and earlier versions remain queryable.
* JSONPath field extraction. Missing paths are skipped; an explicit JavaScript Object Notation (JSON) `null` is included.
* Parallel HTTP `GET` enrichment, one virtual thread per mapping. All failures are collected into one `422` response.
* Validation of mappings: JSONPaths must start with `$`, `base` must be an absolute URL, and every `{{placeholder}}` needs a `pathParams` entry.
* Optional lifecycle events.
* Canonical twins of every route.

## Architecture

<table><thead><tr><th width="117.84765625">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 (virtual threads, <code>JdbcClient</code>), <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code>, Jayway <code>json-path</code></td></tr><tr><td>Data store</td><td>PostgreSQL, table <code>template_config</code>, unique on <code>(tenantid, templateid, version)</code></td></tr><tr><td>Events</td><td><code>template-config-create-template-config</code>, <code>template-config-update-template-config</code>, <code>template-config-delete-template-config</code> (off by default)</td></tr><tr><td>Outbound</td><td>Enrichment calls to the configured APIs, with <code>X-Tenant-ID</code> forwarded</td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: No page is published in this documentation.
* Service reference: [Template Config README](https://github.com/digitnxt/digit3/blob/master/src/utilities/template-config/README.md)

### APIs

The 3.0 routes require `X-Tenant-ID`. `X-User-ID` is recorded as the creator or modifier on writes.

<table><thead><tr><th width="122.796875">Method</th><th width="276.0625">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/template-config/v3/config</code></td><td>Create a configuration (<code>v1</code>)</td></tr><tr><td><code>PUT</code></td><td><code>/template-config/v3/config</code></td><td>Append a new version</td></tr><tr><td><code>GET</code></td><td><code>/template-config/v3/config</code></td><td>Search by <code>templateId</code>, <code>version</code> or <code>ids</code></td></tr><tr><td><code>DELETE</code></td><td><code>/template-config/v3/config?templateId=&#x26;version=</code></td><td>Delete one version</td></tr><tr><td><code>POST</code></td><td><code>/template-config/v3/render</code></td><td>Apply the mappings to a payload and return the enriched <code>data</code></td></tr></tbody></table>

Canonical twins are served under `/template-config/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/utilities/template-config/src/main/resources/db/migration` create these tables:

* `template_config`

## Configuration

| Property                              | Environment variable             | Default                  | Description                                                                                           |
| ------------------------------------- | -------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`         | `SERVER_SERVLET_CONTEXT_PATH`    | `/template-config`       | Service context path                                                                                  |
| `server.port`                         | `SERVER_PORT`                    | `8092`                   | HTTP port when the service runs standalone                                                            |
| `template-config.canonical-path`      | `TEMPLATE_CONFIG_CANONICAL_PATH` | `canonical`              | Path segment of the canonical routes                                                                  |
| `spring.flyway.enabled`               | `SPRING_FLYWAY_ENABLED`          | `false`                  | Boot-time migration is off; the init container migrates `public`                                      |
| `digit.tenant-migration.enabled`      | `TENANT_MIGRATION_ENABLED`       | `false`                  | Schema-per-tenant separation. The request filter, which requires `X-Tenant-ID`, is active either way. |
| `digit.tenant-migration.schema-table` | `TENANT_MIGRATION_SCHEMA_TABLE`  | `template_config_schema` | Flyway history table. It must equal the init container's table.                                       |
| `template-config.events.enabled`      | `TEMPLATE_CONFIG_EVENTS_ENABLED` | `false`                  | Publish lifecycle events                                                                              |
| `tracer.pubsub.type`                  | `TRACER_PUBSUB_TYPE`             | `kafka`                  | `kafka` or `redis`                                                                                    |
| `tracer.http.readTimeoutMs`           | Not mapped                       | `30000`                  | Read timeout for enrichment calls (milliseconds)                                                      |

`application.properties` sets most of these as literal values. Override them with the environment variables shown, which use Spring relaxed binding, as the Helm chart does.

### Dependencies

<table><thead><tr><th width="151.3828125">Direction</th><th width="265.58203125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL 14+</td><td>Required</td></tr><tr><td>External</td><td>Representational State Transfer (REST) APIs referenced in <code>apiMapping</code></td><td>Enrichment at render time</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>Notification</td><td>Calls the render endpoint</td></tr></tbody></table>

### Deployment Notes

* Template Config belongs to the **notification** domain: `notification-bundle` in domain-bundles, `dev-bundle` in single-container. Inside both bundles, Notification reaches it over loopback.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /template-config/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Notifications & Templates configuration](../../deploy/configure-digit/notifications-and-templates.md)
* [Notification](notification.md)
