# Master Data Management Service v2

## Overview

MDMS v2 (Master Data Management Service) stores schema definitions and schema-validated master data records. In DIGIT 3.0, it sits **outside** the platform service catalogue. This page explains where it fits, what its application programming interface (API) looks like and when you need to deploy it.

{% hint style="info" %}
**Full reference:** [MDMS v2 README](https://github.com/digitnxt/digit3/blob/master/src/services/mdms-v2/README.md) (the service is not part of the standard DIGIT 3.0 installation) ·&#x20;

**API specification:** [MDMS](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/mdms.md)
{% endhint %}

{% hint style="info" %}
**Note:** MDMS v2 is not part of the DIGIT 3.0 deployment shapes. The 16-service catalogue in the standard DIGIT 3.0 installation does not include it. Kong still programs a `/mdms-v2` route, but in the standard shapes requests to it fail unless MDMS v2 is deployed.

Use the Registry service for tenant-defined schemas and JavaScript Object Notation (JSON) records in a standard installation. The License & Permits (LnP) overlay deploys MDMS v2 separately (image `egovio/mdms-v2`) for its themes and UI-action master data.
{% endhint %}

MDMS v2 keeps two kinds of records:

* **Schema definitions**: JSON schemas that describe a master, registered per tenant.
* **Master data records**: data validated against a schema, identified by `schemaCode` and unique identifiers.

The source is in `src/services/mdms-v2` in the digit3 repository. Unlike the catalogue services, it is an earlier-generation Spring service (Java 17, Spring Boot 3.2), not a Java 25 / Spring Boot 4 catalogue member.

### Key Capabilities

* Create and search schema definitions.
* Create, update and search master data records.
* v2 search with typed filters on the record's `data` JSON:
  * dot-separated paths for nested fields;
  * element-wise matching inside arrays;
  * numbers and booleans compared by value;
  * case-insensitive regular expressions, used only when the value has the `regex:` prefix.
* Search results are ordered by creation time and paginated, with `totalCount`, `offset` and `limit` in the response. The default limit is 100 and the maximum 1000.
* Redis caching of search responses.

## Architecture

<table><thead><tr><th width="165.9375">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 17, Spring Boot 3.2 (package <code>org.egov.infra.mdms</code>)</td></tr><tr><td>Data store</td><td>PostgreSQL; Flyway runs at startup</td></tr><tr><td>Cache</td><td>Redis (<code>spring.redis.host=redis.backbone</code>, entry expiry <code>spring.redis.cache.expiration.hours=1</code>)</td></tr><tr><td>Required headers</td><td><code>X-Tenant-ID</code> and <code>X-Client-ID</code> on every request. MDMS is the only platform API that requires <code>X-Client-ID</code>, and Kong does not add it, so callers must send it.</td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [MDMS](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/mdms.md)
* Service reference: [MDMS v2 README](https://github.com/digitnxt/digit3/blob/master/src/services/mdms-v2/README.md)

### APIs

The paths below come from the service's controllers. The context path is `/mdms-v2`.

<table><thead><tr><th width="129.84375">Method</th><th width="202.20703125">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/mdms-v2/v1/schema</code></td><td>Create a schema definition</td></tr><tr><td><code>GET</code></td><td><code>/mdms-v2/v1/schema</code></td><td>Search schema definitions (<code>code</code>, <code>offset</code>, <code>limit</code>)</td></tr><tr><td><code>POST</code></td><td><code>/mdms-v2/v2</code></td><td>Create master data records</td></tr><tr><td><code>PUT</code></td><td><code>/mdms-v2/v2</code></td><td>Update master data records</td></tr><tr><td><code>GET</code></td><td><code>/mdms-v2/v2</code></td><td>Search master data (<code>schemaCode</code>, <code>uniqueIdentifiers</code>, <code>ids</code>, <code>isActive</code>, <code>offset</code>, <code>limit</code>, plus filters on <code>data</code>)</td></tr><tr><td><code>GET</code></td><td><code>/mdms-v2/v1/mdms</code></td><td>v1-style search by <code>moduleName</code>, <code>masterName</code> and <code>uniqueIdentifier</code></td></tr></tbody></table>

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/mdms-v2/src/main/resources/db/migration/main` create these tables:

* `eg_mdms_schema_definition`
* `eg_mdms_data`

## Configuration

| Property                              | Environment variable                  | Default                                 | Description                                                                                                                                                 |
| ------------------------------------- | ------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`         | `SERVER_SERVLET_CONTEXT_PATH`         | `/mdms-v2`                              | Service context path                                                                                                                                        |
| `server.port`                         | `SERVER_PORT`                         | `8094`                                  | Hypertext Transfer Protocol (HTTP) port when the service runs standalone. Account uses the same default, so change one of them if you run both on one host. |
| `spring.datasource.url`               | `SPRING_DATASOURCE_URL`               | `jdbc:postgresql://localhost:5432/mdms` | PostgreSQL Java Database Connectivity (JDBC) uniform resource locator (URL). Supply credentials through secrets.                                            |
| `spring.redis.host`                   | `SPRING_REDIS_HOST`                   | `redis.backbone`                        | Redis host for the search cache                                                                                                                             |
| `mdms.default.limit`                  | `MDMS_DEFAULT_LIMIT`                  | `100`                                   | Default search page size                                                                                                                                    |
| `mdms.max.limit`                      | `MDMS_MAX_LIMIT`                      | `1000`                                  | Maximum search page size                                                                                                                                    |
| `spring.redis.cache.expiration.hours` | `SPRING_REDIS_CACHE_EXPIRATION_HOURS` | `1`                                     | Search-cache entry lifetime                                                                                                                                 |

`application.properties` sets these as literal values; override them with the environment variables shown, which use Spring relaxed binding.

### Dependencies

<table><thead><tr><th width="168.203125">Direction</th><th>Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Search cache</td></tr><tr><td>Downstream</td><td>LnP (<code>license-certificate</code> and its user interfaces)</td><td>Themes, menus and UI-action master data</td></tr></tbody></table>

MDMS v2 makes no calls to other platform services, and neither produces nor consumes Kafka topics.

### Deployment Notes

* **Standard shapes**: not deployed, and the DevOps charts include no `mdms-v2` chart. Kong's setup still programs the `mdms-v2` service and `/mdms-v2` route, so requests to that path fail until you deploy MDMS v2.
* **LnP overlay**: the overlay's helmfile installs `mdms-v2` from `egovio/mdms-v2` and replays a `/mdms-v2` Kong route with the full plugin chain. See Deploy License & Permits.
* **Cache behaviour in the LnP image**: the image deployed by the LnP overlay caches search responses in Redis for up to an hour. Creating a record does not invalidate the cache; only updates do. Newly created records can be missing from searches until the cache entry expires. Lookups by a single unique identifier still find them. After seeding, wait for the entries to expire or clear the `mdms:*` and `inverse:*` keys in Redis.

## Related Pages

* [Master Data & Registry Schemas](../../deploy/configure-digit/master-data-and-registry-schemas.md)
* [Deploy License & Permits](../../deploy/configure-digit/worked-example-license-and-permits.md)
* [License & Permits: Platform Integration](../reference-architecture/license-and-permits-platform-integration.md)
* [Registry](registry.md)
