# URL Shortener

## Overview

The URL Shortener service turns long uniform resource locators (URLs) into compact, tenant-scoped base62 keys and resolves them with a Hypertext Transfer Protocol (HTTP) `307` redirect. It is typically used for links in short message service (SMS) and email notifications. This page is for architects and developers who generate short links.

{% hint style="info" %}
**Full reference:** [URL Shortener service README](https://github.com/digitnxt/digit3/blob/master/src/services/url-shortener/README.md) ·&#x20;

**Application programming interface (API) specification:** [URL Shortener](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/url-shortener.md)
{% endhint %}

Each tenant has a shortening configuration: the short-key length and the number of times to retry key generation on a collision. A short URL can carry a validity window (`validFrom` and `validTill`, in epoch milliseconds). Requests outside the window are rejected. Permanent URLs, those without a window, are cached so that redirects are fast.

### Key Capabilities

* Per-tenant configuration: short-key length from 4 to 12, and generation retries from 1 to 20.
* Base62 key generation, retried on collision up to the tenant's retry limit.
* `307 Temporary Redirect` to the original URL, which is returned verbatim.
* Optional validity windows, with `URL_EXPIRED` and `URL_NOT_YET_ACTIVE` errors.
* A redirect cache: either Redis, which is distributed and applies a time to live (TTL), or an in-memory, process-local cache.
* Optional configuration and short-URL lifecycle events.
* Canonical twins, including a header-free redirect route.

## Architecture

<table><thead><tr><th width="136.3515625">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 (virtual threads, <code>JdbcClient</code>), <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL: <code>url_config</code> (per-tenant configuration) and <code>url_shortener</code> (key to URL, validity window, audit)</td></tr><tr><td>Cache</td><td>Redis by default; in-memory as an alternative. Only permanent URLs are cached.</td></tr><tr><td>Events</td><td><code>url-shortener-create-short-url</code>, <code>url-shortener-create-url-config</code>, <code>url-shortener-update-url-config</code>, <code>url-shortener-delete-url-config</code> (off by default)</td></tr></tbody></table>

The short URL returned to the caller is `url-shortener.host-name` followed by the context path and the key, for example `https://my-digit.example.org/url-shortener/9Zza`.

## API Specifications

### API Contract Link

* API specification: [URL Shortener](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/url-shortener.md)
* Service reference: [URL Shortener service README](https://github.com/digitnxt/digit3/blob/master/src/services/url-shortener/README.md)

### APIs

All 3.0 routes, including the `GET /url-shortener/{key}` redirect, require `X-Tenant-ID`. Writes (`POST`, `PUT`, `DELETE`) also require `X-User-ID`. Only the canonical routes are header-free. Through Kong, the `/url-shortener` route carries the full plugin chain, so redirects also need a bearer token unless you add a whitelist route.

<table><thead><tr><th width="114.51953125">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/url-shortener/v3/config</code></td><td>Create the tenant configuration (<code>409</code> if one exists)</td></tr><tr><td><code>PUT</code></td><td><code>/url-shortener/v3/config</code></td><td>Update the tenant configuration</td></tr><tr><td><code>GET</code></td><td><code>/url-shortener/v3/config</code></td><td>Get the tenant configuration</td></tr><tr><td><code>DELETE</code></td><td><code>/url-shortener/v3/config</code></td><td>Delete the tenant configuration</td></tr><tr><td><code>POST</code></td><td><code>/url-shortener/v3/short-url</code></td><td>Shorten a URL</td></tr><tr><td><code>GET</code></td><td><code>/url-shortener/{key}</code></td><td>Redirect (<code>307</code>) to the original URL</td></tr><tr><td><code>GET</code></td><td><code>/url-shortener/canonical/{tenantId}/{key}</code></td><td>Header-free redirect (<code>307</code>); the tenant is taken from the path</td></tr></tbody></table>

Canonical twins of the configuration and shorten routes are served under `/url-shortener/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/url-shortener/src/main/resources/db/migration` create these tables:

* `url_config`
* `url_shortener`

## Configuration

| Property                              | Environment variable            | Default                 | Description                                                                                                            |
| ------------------------------------- | ------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`         | `SERVER_SERVLET_CONTEXT_PATH`   | `/url-shortener`        | Service context path; also part of every short URL                                                                     |
| `server.port`                         | `SERVER_PORT`                   | `8098`                  | HTTP port when the service runs standalone                                                                             |
| `url-shortener.host-name`             | `URL_SHORTENER_HOST_NAME`       | `http://localhost:8098` | Prefix of every short URL. It must be an absolute http(s) URL and is validated at startup.                             |
| `url-shortener.canonical-path`        | `URL_SHORTENER_CANONICAL_PATH`  | `canonical`             | Path segment of the canonical routes                                                                                   |
| `url-shortener.cache.enabled`         | `URL_SHORTENER_CACHE_ENABLED`   | `true`                  | Redirect cache                                                                                                         |
| `url-shortener.cache.type`            | `URL_SHORTENER_CACHE_TYPE`      | `redis`                 | `redis` or `inmemory`                                                                                                  |
| `url-shortener.cache.ttl`             | `URL_SHORTENER_CACHE_TTL`       | `24h`                   | Redis entry TTL; `0` means no expiry                                                                                   |
| `url-shortener.events.enabled`        | `URL_SHORTENER_EVENTS_ENABLED`  | `false`                 | Lifecycle events                                                                                                       |
| `digit.tenant-migration.enabled`      | `TENANT_MIGRATION_ENABLED`      | `false`                 | Schema-per-tenant separation. The request filter, which requires `X-Tenant-ID`, is active either way.                  |
| `digit.tenant-migration.schema-table` | `TENANT_MIGRATION_SCHEMA_TABLE` | `url_shortener_schema`  | Flyway history table                                                                                                   |
| `tracer.pubsub.type`                  | `TRACER_PUBSUB_TYPE`            | `kafka`                 | `kafka` or `redis`. Must match Account's backend, because tenant provisioning (`account-migration`) is published there |

`application.properties` sets most of these as literal values. Override them with the environment variables shown, which use Spring relaxed binding, as the Helm chart does.

### Dependencies

<table><thead><tr><th width="161.39453125">Direction</th><th width="295.75390625">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Optional, for the redirect cache</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis Streams</td><td>Optional events; the <code>account-migration</code> consumer, on the same backend as Account</td></tr><tr><td>Downstream</td><td>Notification and domain services</td><td>Short links in messages</td></tr></tbody></table>

URL Shortener makes no synchronous calls to other platform services.

### Deployment Notes

* URL Shortener belongs to the **notification** domain: `notification-bundle` in domain-bundles, `dev-bundle` in single-container.
* Set `URL_SHORTENER_HOST_NAME` to your public domain so that short links resolve through the API gateway. The installer sets it to `https://<your-domain>`. Without it, a bundle falls back to the manifest default, the bundle's own loopback address, which is not reachable from outside the cluster.
* Kong names this service `urlshortener` (without the hyphen); the route path is `/url-shortener`.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /url-shortener/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Notifications & Templates configuration](../../deploy/configure-digit/notifications-and-templates.md)
* [Notification](notification.md) · [API Gateway (Kong)](kong-api-gateway.md)
