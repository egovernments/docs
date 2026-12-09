# Boundary

## Overview

The Boundary service models the administrative, revenue or service-delivery areas a tenant operates in, such as city, zone and ward, and the hierarchy that links them. This page is for architects and implementers who design boundary data or integrate services that resolve locations.

{% hint style="info" %}
**Full reference:** [Boundary service README](https://github.com/digitnxt/digit3/blob/master/src/services/boundary/README.md) ·&#x20;

**Application programming interface (API) specification:** [Boundary](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/boundary.md)
{% endhint %}

Boundary provides reusable boundary master data for cities, states and agencies. It keeps three kinds of records:

* **Boundary entities**: a code with optional GeoJSON geometry and additional attributes.
* **Hierarchy definitions**: a named `hierarchyType` (for example `ADMIN`) and its ordered levels, such as `CITY` → `ZONE` → `WARD`.
* **Relationships**: an entity placed at a level of a hierarchy and linked to its parent.

Other services use this data. For example, the Employee service validates employee jurisdictions against Boundary relationships.

### Key capabilities

* Batch creation and update of boundary entities, with GeoJSON validation (Point, LineString, Polygon, MultiPoint, MultiLineString, MultiPolygon, GeometryCollection; polygon rings must be closed).
* Hierarchy definitions validated for unique levels, exactly one root and no self-parenting. `hierarchyType` is unique per tenant.
* Parent-child relationships validated against the hierarchy order and stored as materialised paths, so `includeParents` and `includeChildren` searches return trees.
* PostGIS geo search: find boundaries or relationships whose geometry contains a latitude/longitude point.
* Redis or in-memory cache.
* Lifecycle events for boundaries, hierarchies and relationships.
* Canonical APIs.

## Architecture

<table><thead><tr><th width="134.14453125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL <strong>with the PostGIS extension</strong>. Geometry is stored twice: the raw GeoJSON in a <code>jsonb</code> column and a native <code>geom</code> column (<code>GEOMETRY(Geometry, 4326)</code>) with a GiST index.</td></tr><tr><td>Cache</td><td>Redis by default. The stock deployment shapes all run the in-memory cache: the bundle manifests pin <code>in-memory</code> and the per-service chart sets <code>CACHE_TYPE=inmemory</code>.</td></tr><tr><td>Events</td><td><code>create-boundary-entity</code>, <code>update-boundary-entity</code>, <code>create-boundary-hierarchy</code>, <code>update-boundary-hierarchy</code>, <code>create-boundary-relationship</code>, <code>update-boundary-relationship</code> (defaults; the per-service chart renames the two entity topics to <code>boundary-create-boundary</code> and <code>boundary-update-boundary</code>)</td></tr></tbody></table>

Order matters when you load data, because each step validates against the one before it:

**1. Define the hierarchy**

`POST /boundary/v3/hierarchy`, for example CITY → ZONE → WARD.

**2. Create the boundary entities**

`POST /boundary/v3/boundaries`, with optional geometry.

**3. Link the boundaries top-down**

`POST /boundary/v3/relationship`, starting from the root level. A parent relationship must exist before its children.

## API Specifications

#### API Contract Link

* API specification: [Boundary](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/boundary.md)
* Service reference: [Boundary service README](https://github.com/digitnxt/digit3/blob/master/src/services/boundary/README.md)

#### APIs

All 3.0 routes require `X-Tenant-ID`. Writes also require `X-User-ID`.

<table><thead><tr><th width="116.7734375">Method</th><th width="286.62890625">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/boundary/v3/boundaries</code></td><td>Create boundaries (batch)</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/boundaries</code></td><td>Search boundaries by <code>codes</code> or by a <code>latitude</code> + <code>longitude</code> point</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/boundaries/{id}</code></td><td>Update a boundary</td></tr><tr><td><code>POST</code></td><td><code>/boundary/v3/hierarchy</code></td><td>Create a hierarchy definition</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/hierarchy</code></td><td>Search hierarchy definitions (<code>hierarchyType</code> required)</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/hierarchy/{id}</code></td><td>Update a hierarchy definition (<code>hierarchyType</code> cannot change)</td></tr><tr><td><code>POST</code></td><td><code>/boundary/v3/relationship</code></td><td>Create a boundary relationship</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/relationship</code></td><td>Search relationships (filters, tree options, geo point)</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/relationship/{id}</code></td><td>Update a relationship (re-parent within the hierarchy)</td></tr></tbody></table>

Canonical twins are served under `/boundary/v3/canonical/...`.

{% hint style="info" %}
**Warning:** The geo migration adds the `geom` column without backfilling it. Rows created before that migration keep `geom = NULL` and never match a geo search until you update them through the API.
{% endhint %}

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/boundary/src/main/resources/db/migration` create these tables:

* `boundary_v1`
* `boundary_hierarchy_v1`
* `boundary_relationship_v1`

## Configuration

<table><thead><tr><th width="152.84765625">Property</th><th width="190.64453125">Environment variable</th><th width="149.13671875">Default</th><th>Description</th></tr></thead><tbody><tr><td><code>server.servlet.context-path</code></td><td><code>SERVER_CONTEXT_PATH</code></td><td><code>/boundary</code></td><td>Service context path</td></tr><tr><td><code>server.port</code></td><td><code>HTTP_PORT</code></td><td><code>8081</code></td><td>Hypertext Transfer Protocol (HTTP) port when the service runs standalone. Employee uses the same default, so change one of them if you run both on one host.</td></tr><tr><td><code>boundary.api.canonical-prefix</code></td><td><code>CANONICAL_API_PREFIX</code></td><td><code>canonical</code></td><td>Canonical route prefix</td></tr><tr><td><code>boundary.cache.type</code></td><td><code>CACHE_TYPE</code></td><td><code>redis</code></td><td>Cache backend: <code>redis</code>, or any other value for in-memory</td></tr><tr><td><code>boundary.cache.redis.address</code></td><td><code>CACHE_REDIS_ADDR</code></td><td><code>localhost:6379</code></td><td>Redis cache address</td></tr><tr><td><code>boundary.pubsub.enabled</code></td><td><code>PUBSUB_ENABLED</code></td><td><code>true</code></td><td>Publish lifecycle events</td></tr><tr><td><code>boundary.pubsub.type</code></td><td><code>PUBSUB_TYPE</code></td><td><code>kafka</code></td><td>Kafka or Redis</td></tr><tr><td><code>digit.tenant-migration.enabled</code></td><td><code>TENANT_MIGRATION_ENABLED</code></td><td><code>false</code></td><td>Schema-per-tenant separation (the charts set <code>true</code>)</td></tr></tbody></table>

### Dependencies

<table><thead><tr><th width="142.59765625">Direction</th><th width="182.14453125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL with PostGIS</td><td>Required. The migration runs <code>CREATE EXTENSION IF NOT EXISTS postgis</code>. If the migration user lacks that privilege, create the extension yourself first.</td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Optional, for the cache</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning consumes <code>account-migration</code> on the same backend Account publishes to (<code>PUBSUB_TYPE</code>).</td></tr><tr><td>Downstream</td><td>Employee</td><td>Validates jurisdictions against relationships</td></tr></tbody></table>

### Deployment Notes

* Boundary belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container. Both bundles override `boundary.cache.type` to `in-memory`.
* Boundary is listed last in the bundle manifests because tenant-migration registrations run in manifest order and fail fast. Its PostGIS migration fails on a database without the extension.
* An init container applies the public-schema migrations; the service does not run them at startup. Tenant schemas are created from the `account-migration` event. To migrate a tenant by hand, call `POST /boundary/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Boundary configuration](../../deploy/configure-digit/boundary.md)
* [Employee](employee.md)
* [Multi-Tenancy](../architecture/multi-tenancy.md)
* [Data Architecture](../architecture/data-architecture.md)
