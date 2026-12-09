---
description: >-
  Model a tenant's administrative geography as a boundary hierarchy, boundary
  entities and parent-child relationships, using the DIGIT CLI or the Boundary
  API.
---

# Boundary

## Overview

This page explains how to load the geography a tenant works with (for example city, zone and ward) into the Boundary service. It is for implementers who configure a tenant after onboarding.

The Boundary service stores tenant-scoped administrative, revenue or service-delivery areas, so that other services can locate applications, staff and assets in the tenant's geography. Configure it with the DIGIT command-line interface (CLI) or the Boundary application programming interface (API). Three record types work together:

<table><thead><tr><th width="160.50390625">Record</th><th width="352.58984375">What it is</th><th>Example</th></tr></thead><tbody><tr><td><strong>Hierarchy definition</strong></td><td>A named list of levels (<code>boundaryType</code>) and the level each one sits under (<code>parentBoundaryType</code>).</td><td><code>ADMIN</code>: CITY → ZONE → WARD</td></tr><tr><td><strong>Boundary entity</strong></td><td>One area, identified by a <code>code</code>, with optional GeoJSON <code>geometry</code> and <code>additionalAttributes</code>.</td><td><code>WARD-001</code> with a polygon</td></tr><tr><td><strong>Relationship</strong></td><td>Places an existing boundary at a level of a hierarchy and links it to its parent.</td><td><code>WARD-001</code> is a <code>WARD</code> under <code>ZONE-01</code> in <code>ADMIN</code></td></tr></tbody></table>

A boundary entity exists once per tenant; the same code can be placed in more than one hierarchy through separate relationships. Other services reference boundaries by code: employee jurisdictions name boundary codes, types and hierarchies, and business services such as License & Permits validate a submitted boundary code against the configured hierarchy.

Geometry is stored twice: the raw GeoJSON in a `geometry` column and a derived PostGIS `geom` column (World Geodetic System 1984 (WGS84) coordinates, with a generalised search tree (GiST) index). Passing a `latitude` and `longitude` to a search runs a point-in-polygon query, which lets a user interface (UI) resolve a map click to a boundary.

{% hint style="info" %}
**Note:** Other digit3 branches also carry a **boundary-management** utility (`src/utilities/boundary-management`) for bulk upload of boundaries from spreadsheets. The DIGIT-DevOps installer does not deploy it; the steps on this page use the Boundary service directly.
{% endhint %}

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

* The tenant must already exist. See Tenant Onboarding and Mint an access token for `TOKEN`.
* To use the CLI, install and configure it as described in DIGIT CLI.
* Calls through Kong send `X-Tenant-ID`. You do not send `X-User-ID`: Kong's `header-enrichment` plugin injects the user identity from the JSON Web Token (JWT).
* The database must be PostGIS-capable. The installer's PostgreSQL image (`postgis/postgis`) is. If you run your own PostgreSQL, the boundary migration runs `CREATE EXTENSION IF NOT EXISTS postgis`, so either install the extension beforehand or give the migration user the privilege to create it.

## Use Cases

* Load a tenant's administrative geography, such as city, zone and ward.
* Model a second hierarchy (for example, revenue or service delivery) over the same boundary codes.
* Give employees jurisdictions by boundary code, type and hierarchy.
* Validate the boundary code submitted with an application, as License & Permits does.
* Resolve a map point to the boundary that contains it.

## Steps

Each step validates against the one before it, so load data in this order. Each step shows the CLI command and the equivalent API call. The CLI ships `examples/boundary-hierarchy.yaml` and `examples/boundaries.yaml` as templates; the steps use the `ADMIN` hierarchy (CITY → ZONE → WARD) from Sample Configuration.

#### 1. Log in with the CLI

Skip this step if you use only the API.

Log in to the tenant first:

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.
{% endhint %}

#### 2. Define the hierarchy

Create the hierarchy definition (for example CITY → ZONE → WARD).

**With the CLI:** save the hierarchy sample as `admin-hierarchy.yaml`, then run:

```bash
digit create-boundary-hierarchy --file admin-hierarchy.yaml
digit search-boundary-hierarchy --hierarchy-type ADMIN
```

**With the API:**

```bash
curl -s -X POST "$DIGIT_URL/boundary/v3/hierarchy" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "hierarchy": {
      "hierarchyType": "ADMIN",
      "boundaryHierarchy": [
        { "boundaryType": "CITY", "parentBoundaryType": null,   "active": true },
        { "boundaryType": "ZONE", "parentBoundaryType": "CITY", "active": true },
        { "boundaryType": "WARD", "parentBoundaryType": "ZONE", "active": true }
      ]
    }
  }'
```

#### 3. Create the boundary entities

Create every boundary with its code and, optionally, its geometry.

**With the CLI:** save the boundaries sample as `admin-boundaries.yaml`, then run:

```bash
digit create-boundaries --file admin-boundaries.yaml
digit search-boundaries --code WARD-001
```

**With the API (batch):**

```bash
curl -s -X POST "$DIGIT_URL/boundary/v3/boundaries" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "boundary": [
      { "code": "CITY-01", "additionalAttributes": { "name": "City 01" } },
      { "code": "ZONE-01", "additionalAttributes": { "name": "Zone 01" } },
      {
        "code": "WARD-001",
        "geometry": {
          "type": "Polygon",
          "coordinates": [[[77.59, 12.97], [77.60, 12.97], [77.60, 12.98], [77.59, 12.98], [77.59, 12.97]]]
        },
        "additionalAttributes": { "name": "Ward 001" }
      }
    ]
  }'
```

The service takes the tenant from the `X-Tenant-ID` header; a `tenantId` in the body is overwritten.

#### 4. Link the relationships, root first

Create relationships top-down. A parent relationship must exist before any of its children.

**With the CLI:** `create-boundary-relationships` creates one relationship per call from flags:

<table><thead><tr><th width="238.1953125">Flag</th><th width="125.78515625">Required</th><th>Meaning</th></tr></thead><tbody><tr><td><code>--code</code></td><td>Yes</td><td>Boundary code</td></tr><tr><td><code>--hierarchy-type</code></td><td>Yes</td><td>Hierarchy type</td></tr><tr><td><code>--boundary-type</code></td><td>Yes</td><td>Level of this boundary</td></tr><tr><td><code>--parent</code></td><td>No</td><td>Parent boundary code (omit for the root)</td></tr></tbody></table>

Create them root first:

```bash
digit create-boundary-relationships --code CITY-01 --hierarchy-type ADMIN --boundary-type CITY
digit create-boundary-relationships --code ZONE-01 --hierarchy-type ADMIN --boundary-type ZONE --parent CITY-01
digit create-boundary-relationships --code WARD-001 --hierarchy-type ADMIN --boundary-type WARD --parent ZONE-01
```

**With the API:**

```bash
rel() {   # rel <code> <boundaryType> [parent]
  curl -s -X POST "$DIGIT_URL/boundary/v3/relationship" \
    -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
    -H "Content-Type: application/json" \
    -d '{ "relationship": { "code": "'"$1"'", "hierarchyType": "ADMIN", "boundaryType": "'"$2"'", "parent": "'"${3:-}"'" } }'
}
rel CITY-01  CITY
rel ZONE-01  ZONE CITY-01
rel WARD-001 WARD ZONE-01
```

## Sample Configuration

`admin-hierarchy.yaml`:

```yaml
boundaryHierarchy:
  hierarchyType: "ADMIN"
  boundaryHierarchy:
    - boundaryType: "CITY"
      parentBoundaryType: null
      active: true
    - boundaryType: "ZONE"
      parentBoundaryType: "CITY"
      active: true
    - boundaryType: "WARD"
      parentBoundaryType: "ZONE"
      active: true
```

`admin-boundaries.yaml`:

```yaml
boundary:
  - code: "CITY-01"
    additionalAttributes: { name: "City 01" }
  - code: "ZONE-01"
    additionalAttributes: { name: "Zone 01" }
  - code: "WARD-001"
    geometry:
      type: "Polygon"
      coordinates:
        - - [77.59, 12.97]
          - [77.60, 12.97]
          - [77.60, 12.98]
          - [77.59, 12.98]
          - [77.59, 12.97]
    additionalAttributes: { name: "Ward 001" }
```

The request bodies in steps 2 to 4 are the same data in the API format.

## Data Model

#### Hierarchy definition

<table><thead><tr><th>Field</th><th width="123.359375">Required</th><th>Notes</th></tr></thead><tbody><tr><td><code>hierarchyType</code></td><td>Yes</td><td>Unique per tenant. Not updatable.</td></tr><tr><td><code>boundaryHierarchy[]</code></td><td>Yes</td><td>At least one level.</td></tr><tr><td><code>boundaryHierarchy[].boundaryType</code></td><td>Yes</td><td>Unique within the hierarchy.</td></tr><tr><td><code>boundaryHierarchy[].parentBoundaryType</code></td><td>Yes</td><td>Must name another <code>boundaryType</code> in the same list, or <code>null</code> for the single root level. A level cannot be its own parent.</td></tr><tr><td><code>boundaryHierarchy[].active</code></td><td>No</td><td>Boolean.</td></tr></tbody></table>

#### Boundary entity

<table><thead><tr><th width="201.6875">Field</th><th width="114.3671875">Required</th><th>Notes</th></tr></thead><tbody><tr><td><code>code</code></td><td>Yes</td><td>Boundary code, referenced by relationships, jurisdictions and applications.</td></tr><tr><td><code>geometry</code></td><td>No</td><td>GeoJSON: <code>Point</code>, <code>LineString</code>, <code>Polygon</code>, <code>MultiPoint</code>, <code>MultiLineString</code>, <code>MultiPolygon</code> or <code>GeometryCollection</code>. Polygon rings must be closed. Validated when present.</td></tr><tr><td><code>additionalAttributes</code></td><td>No</td><td>Free-form object, for example <code>{"name": "Ward 001"}</code>.</td></tr></tbody></table>

#### Relationship

<table><thead><tr><th width="181.91015625">Field</th><th width="105.83203125">Required</th><th>Notes</th></tr></thead><tbody><tr><td><code>code</code></td><td>Yes</td><td>Must already exist as a boundary entity.</td></tr><tr><td><code>hierarchyType</code></td><td>Yes</td><td>Must exist as a hierarchy definition.</td></tr><tr><td><code>boundaryType</code></td><td>Yes</td><td>Must be a level in that hierarchy.</td></tr><tr><td><code>parent</code></td><td>No</td><td>Parent relationship code. The parent relationship must exist and its <code>boundaryType</code> must be the direct parent of this level. Root-level types cannot have a parent.</td></tr></tbody></table>

The combination of tenant, `code` and `hierarchyType` is unique. Ancestor paths are stored as materialised paths and kept consistent when a subtree is re-parented.

#### Permissions

The tenant realm's authorisation rules (created by the account service from `realm_config.json`) grant boundary access as follows:

<table><thead><tr><th width="215.3359375">Role</th><th>Covers</th></tr></thead><tbody><tr><td><code>view:boundary</code></td><td><code>GET /boundary/v3/boundaries</code>, <code>GET /boundary/v3/hierarchy</code>, <code>GET /boundary/v3/relationship</code></td></tr><tr><td><code>manage:boundary</code></td><td><code>POST</code> and <code>PUT</code> on boundaries, hierarchy and relationship</td></tr><tr><td><code>EMPLOYEE</code>, <code>CITIZEN</code></td><td>The three <code>GET</code> endpoints</td></tr><tr><td><code>SUPERUSER</code></td><td>Every permission, including the above</td></tr></tbody></table>

See Users, Roles & Access.

### Update and search

<table><thead><tr><th width="327.9296875">Command</th><th>Use</th></tr></thead><tbody><tr><td><code>update-boundary --id &#x3C;uuid> --file &#x3C;yaml-or-json></code></td><td>Replace a boundary</td></tr><tr><td><code>update-boundary-hierarchy --id &#x3C;uuid> --file &#x3C;yaml-or-json></code></td><td>Replace a hierarchy (its <code>hierarchyType</code> is kept)</td></tr><tr><td><code>update-boundary-relationship --id &#x3C;uuid> --file &#x3C;yaml-or-json></code></td><td>Replace a relationship (re-parent)</td></tr><tr><td><code>search-boundaries --code &#x3C;c> [--code &#x3C;c> ...]</code> or <code>--latitude &#x3C;lat> --longitude &#x3C;lon></code></td><td>Find boundaries by code or by point</td></tr><tr><td><code>search-boundary-relationships --hierarchy-type &#x3C;h> [--boundary-type] [--parent] [--include-children] [--include-parents]</code></td><td>Browse the tree</td></tr></tbody></table>

The full flag list is in DIGIT CLI.

### Endpoint reference

<table><thead><tr><th width="122.15625">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/boundary/v3/hierarchy</code></td><td>Create hierarchy definition</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/hierarchy?hierarchyType=</code></td><td>Search hierarchy (<code>hierarchyType</code> required)</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/hierarchy/{id}</code></td><td>Update hierarchy</td></tr><tr><td><code>POST</code></td><td><code>/boundary/v3/boundaries</code></td><td>Create boundaries (batch)</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/boundaries</code></td><td>Search boundaries</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/boundaries/{id}</code></td><td>Update a boundary</td></tr><tr><td><code>POST</code></td><td><code>/boundary/v3/relationship</code></td><td>Create a relationship</td></tr><tr><td><code>GET</code></td><td><code>/boundary/v3/relationship</code></td><td>Search relationships</td></tr><tr><td><code>PUT</code></td><td><code>/boundary/v3/relationship/{id}</code></td><td>Update (re-parent) a relationship</td></tr></tbody></table>

Search parameters:

<table><thead><tr><th width="282.84375">Endpoint</th><th>Parameters</th></tr></thead><tbody><tr><td><code>GET /boundary/v3/boundaries</code></td><td><code>codes</code> (repeatable) <strong>or</strong> <code>latitude</code> + <code>longitude</code> (one of the two is required); <code>limit</code>, <code>offset</code></td></tr><tr><td><code>GET /boundary/v3/relationship</code></td><td><code>hierarchyType</code>, <code>boundaryType</code>, <code>codes</code> (repeatable), <code>parent</code>, <code>includeChildren</code>, <code>includeParents</code>, <code>latitude</code> + <code>longitude</code>, <code>limit</code>, <code>offset</code></td></tr></tbody></table>

With `includeChildren` or `includeParents` the relationship search returns a nested tree; otherwise, a flat list. Every operation also has a canonical twin under `/boundary/v3/canonical/...` that carries `RequestMetadata` in the body. The full contract is in the Boundary API specification.

### Verify

```bash
# The hierarchy exists
curl -s "$DIGIT_URL/boundary/v3/hierarchy?hierarchyType=ADMIN" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"

# The tree is complete, from the root down
curl -s "$DIGIT_URL/boundary/v3/relationship?hierarchyType=ADMIN&boundaryType=CITY&includeChildren=true" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"

# A point inside WARD-001 resolves to it
curl -s "$DIGIT_URL/boundary/v3/boundaries?latitude=12.975&longitude=77.595" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

Latitude must be between −90 and 90 and longitude between −180 and 180, and both must be passed together. A point outside every boundary returns an empty result.

### Common pitfalls

| Symptom                                                                     | Cause                                                                                                                                                           | Fix                                                                                                    |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `400 Missing hierarchyType query parameter` on `GET /boundary/v3/hierarchy` | The standard DIGIT 3.0 installation requires `hierarchyType` on hierarchy search.                                                                               | Pass `hierarchyType`.                                                                                  |
| Relationship create rejected                                                | The boundary code does not exist yet, the `boundaryType` is not a level of the hierarchy, or the parent relationship is missing or not the direct parent level. | Follow the setup order: hierarchy, then boundaries, then relationships from the root down.             |
| Hierarchy create rejected                                                   | No root level, more than one root, duplicate `boundaryType`, or a `parentBoundaryType` not in the list.                                                         | Keep exactly one level with `parentBoundaryType: null` and make every parent a level in the same list. |
| Geo search never matches some boundaries                                    | Rows created before the geo migration have `geom = NULL`; the migration does not backfill.                                                                      | Update those boundaries through the API (`PUT /boundary/v3/boundaries/{id}`) to populate `geom`.       |
| Polygon rejected                                                            | The ring is not closed.                                                                                                                                         | Repeat the first coordinate as the last.                                                               |
| Employee jurisdiction rejected                                              | The jurisdiction names a boundary code, type or hierarchy that does not exist in this tenant.                                                                   | Load the boundaries first. See Users, Roles & Access.                                                  |

## Related Pages

* Boundary
* Users, Roles & Access
* Source: [Boundary service README](https://github.com/digitnxt/digit3/blob/master/src/services/boundary/README.md). The standard DIGIT 3.0 installation can differ from the README; this page describes the installed behaviour.
