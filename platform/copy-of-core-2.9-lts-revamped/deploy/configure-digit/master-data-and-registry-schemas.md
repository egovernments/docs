---
description: >-
  Store a tenant's reference and master data in the Registry service or in MDMS
  v2, defining JSON schemas and loading records with the DIGIT CLI or the API.
---

# Master Data & Registry Schemas

## Overview

This page explains the two places DIGIT 3.0 keeps schema-validated master data, the Registry service and Master Data Management Service (MDMS) v2, and how to load schemas and records into each. It is for implementers configuring a tenant's reference data.

Master data is the reference data that services and portals look up, such as licence registers, bank accounts, menus and option lists. Both stores hold JSON records validated against a JSON Schema, scoped to a tenant. They differ in purpose and in whether a stock installation runs them.

<table><thead><tr><th width="192.4375"></th><th>Registry</th><th>MDMS v2</th></tr></thead><tbody><tr><td><strong>Purpose</strong></td><td>Versioned registries of entities: institutions, bank accounts, licence registers. Each record gets a generated <code>registryId</code> and keeps its history.</td><td>Reference configuration consumed by user interfaces (UIs) and services: themes, menus and UI actions, option lists.</td></tr><tr><td><strong>Deployed by the installer</strong></td><td>Yes, in every deployment shape.</td><td><strong>No.</strong> Kong programs the <code>/mdms-v2</code> route, but in the <code>single-container</code>, <code>domain-bundles</code> and <code>per-service</code> shapes nothing answers behind it. The License &#x26; Permits overlay deploys an <code>mdms-v2</code> image.</td></tr><tr><td><strong>Search</strong></td><td>Exact filters and JSON containment, by <code>registryId</code>, with history.</td><td>By schema code and unique identifier, plus field filters on <code>data</code>.</td></tr><tr><td><strong>Optional extras</strong></td><td>Signature verification through Vault; asynchronous persistence.</td><td>None documented.</td></tr></tbody></table>

#### Choosing a store

<table><thead><tr><th width="533.59375">If you need to…</th><th>Use</th></tr></thead><tbody><tr><td>Register entities that other records refer to by a stable identifier (ID), and keep their revision history</td><td>Registry</td></tr><tr><td>Look up a record and prove it has not been tampered with (signature verification)</td><td>Registry</td></tr><tr><td>Hold UI configuration (themes, menus, UI actions) for an application that reads MDMS</td><td>MDMS v2</td></tr><tr><td>Run on a stock installation with no extra services</td><td>Registry</td></tr><tr><td>Port DIGIT 2.x-style master data such as <code>RAINMAKER_PGR_ServiceDefs</code></td><td>MDMS v2</td></tr></tbody></table>

## Data Tables

#### Registry schema

<table><thead><tr><th width="147.5546875">Field</th><th width="114.21875">Required</th><th>Notes</th></tr></thead><tbody><tr><td><code>schemaCode</code></td><td>Yes</td><td>Identifies the schema in data paths: <code>/registry/v3/{schemaCode}/data</code>.</td></tr><tr><td><code>definition</code></td><td>Yes</td><td>A JSON Schema object.</td></tr><tr><td><code>x-unique</code></td><td>No</td><td>List of field groups that must be unique together, for example <code>[["licenseNumber"]]</code>.</td></tr><tr><td><code>x-indexes</code></td><td>No</td><td>Indexes to create: <code>name</code>, <code>fieldPath</code>, <code>method</code> (for example <code>btree</code>, <code>gin</code>).</td></tr><tr><td><code>x-ref-schema</code></td><td>No</td><td>Cross-schema references: <code>fieldPath</code>, <code>schemaCode</code>, <code>refField</code>, <code>registry</code>.</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** The `x-*` blocks are **siblings of `definition`**, at the top level of the request. Nested inside `definition` they are silently ignored.
{% endhint %}

Updating a schema creates a new version.

#### Registry record

<table><thead><tr><th width="157.16796875">Field</th><th>Notes</th></tr></thead><tbody><tr><td><code>id</code></td><td>Row universally unique identifier (UUID).</td></tr><tr><td><code>registryId</code></td><td>Generated through the ID Generation service from the template configured on the registry (<code>IDGEN_TEMPLATE_ID</code>, which the installer sets to <code>registryId</code>). See ID Generation.</td></tr><tr><td><code>version</code></td><td>Required on update.</td></tr><tr><td><code>data</code></td><td>The record, validated against the schema.</td></tr></tbody></table>

Deletes are soft deletes.

#### MDMS v2 schema and record

<table><thead><tr><th width="198.26953125">Object</th><th>Fields</th></tr></thead><tbody><tr><td><code>SchemaDefinition</code></td><td><code>code</code>, <code>description</code>, <code>definition</code> (JSON Schema; may carry <code>x-unique</code> and <code>x-ref-schema</code>), <code>isActive</code></td></tr><tr><td><code>Mdms</code></td><td><code>schemaCode</code>, <code>uniqueIdentifier</code>, <code>data</code>, <code>isActive</code>. The create and update requests carry an array of these under <code>Mdms</code>.</td></tr></tbody></table>

#### Permissions

<table><thead><tr><th width="373.4765625">Role</th><th>Covers</th></tr></thead><tbody><tr><td><code>view:registry-schema</code></td><td><code>GET /registry/v3/schema</code>, <code>GET /registry/v3/schema/{code}</code>, <code>POST /registry/v3/schema/{code}/_isExist</code></td></tr><tr><td><code>manage:registry-schema</code></td><td><code>POST</code>, <code>PUT</code>, <code>DELETE</code> on registry schemas</td></tr><tr><td><code>view:registry-record</code></td><td>Registry data reads, <code>_exists</code>, <code>_registry</code>, <code>_verify</code>, <code>_search</code></td></tr><tr><td><code>create:registry-record</code> / <code>update:registry-record</code> / <code>delete:registry-record</code></td><td>Registry data writes</td></tr><tr><td><code>view:mdms</code></td><td><code>GET /mdms-v2/v1/schema</code>, <code>GET /mdms-v2/v2</code>, <code>GET /mdms-v2/v3/mdms</code></td></tr><tr><td><code>manage:mdms</code></td><td><code>POST /mdms-v2/v1/schema</code>, <code>POST /mdms-v2/v2</code>, <code>PUT /mdms-v2/v2</code></td></tr><tr><td><code>EMPLOYEE</code>, <code>CITIZEN</code></td><td>Registry data create and <code>_search</code>; MDMS <code>GET /mdms-v2/v2</code></td></tr><tr><td><code>SUPERUSER</code></td><td>Every permission</td></tr></tbody></table>

See Users, Roles & Access.

## Steps

Before you begin, set these variables:

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

* See Mint an access token for `TOKEN`. To install the DIGIT command-line interface (CLI), see DIGIT CLI.
* Calls through Kong send `X-Tenant-ID`. You do not send `X-User-ID`: Kong's `header-enrichment` plugin injects the user identity from the JSON Web Token (JWT).
* For Registry records with a generated `registryId`, the `registryId` ID generation template must exist in the tenant. `07-seed.sh` creates it.
* For MDMS, confirm an MDMS v2 service is deployed behind `/mdms-v2` first.

To use the CLI, log in to the tenant:

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.
{% endhint %}

### Define Data&#x20;

Define a schema for each kind of master data before you load any records.

**1. Define a Registry schema**

`examples/registry-schema.yaml`:

```yaml
schemaCode: "license-registry"
definition:
  $schema: "https://json-schema.org/draft/2020-12/schema"
  type: "object"
  additionalProperties: false
  properties:
    licenseNumber:
      type: "string"
    holderName:
      type: "string"
    issueDate:
      type: "string"
      format: "date"
    expiryDate:
      type: "string"
      format: "date"
    status:
      type: "string"
      enum: ["ACTIVE", "SUSPENDED", "REVOKED"]
  required: ["licenseNumber", "holderName", "issueDate", "status"]

# Siblings of "definition", not part of it.
x-indexes:
  - name: "idx_license_status"
    fieldPath: "status"
    method: "btree"
  - fieldPath: "holderName"
    method: "gin"

x-unique:
  - ["licenseNumber"]
```

Create it with the CLI:

```bash
digit create-registry-schema --file examples/registry-schema.yaml
```

Or with the application programming interface (API):

```bash
curl -s -X POST "$DIGIT_URL/registry/v3/schema" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "schemaCode": "license-registry",
    "definition": {
      "type": "object",
      "properties": {
        "licenseNumber": { "type": "string" },
        "status": { "type": "string", "enum": ["ACTIVE", "SUSPENDED", "REVOKED"] }
      },
      "required": ["licenseNumber", "status"]
    },
    "x-unique": [["licenseNumber"]]
  }'
```

**2. Define an MDMS v2 schema**

The data file and the search commands below use the schema code `RAINMAKER_PGR_ServiceDefs`. The CLI's shipped `examples/mdms-schema.yaml` does not create that code: it defines an unrelated schema with code `a.baa` (description "ChargeSlabs"). Create the matching schema first, either with `digit create-mdms-schema --default` (the schema compiled into the CLI) or from a file with the same content, for example `pgr-service-defs-schema.yaml`:

```yaml
schema:
  code: "RAINMAKER_PGR_ServiceDefs"
  description: "Schema for PGR Service Definitions"
  isActive: true
  definition:
    $schema: "http://json-schema.org/draft-07/schema#"
    type: "object"
    properties:
      serviceCode:
        type: "string"
      name:
        type: "string"
      keywords:
        type: "string"
      department:
        type: "string"
      slaHours:
        type: "number"
      order:
        type: "number"
      active:
        type: "boolean"
      menuPath:
        type: "string"
    required: ["serviceCode", "name", "department", "slaHours", "active"]
    x-unique: ["serviceCode"]
    x-ref-schema: []
```

Create it with the CLI:

```bash
digit create-mdms-schema --file pgr-service-defs-schema.yaml
```

Or with the API:

```bash
curl -s -X POST "$DIGIT_URL/mdms-v2/v1/schema" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "SchemaDefinition": {
      "code": "RAINMAKER_PGR_ServiceDefs",
      "description": "Complaint types",
      "definition": { "type": "object", "properties": { "serviceCode": { "type": "string" } } },
      "isActive": true
    }
  }'
```

`create-mdms-schema --default` and `create-mdms-data --default` use a configuration compiled into the CLI; the default schema code is `RAINMAKER_PGR_ServiceDefs` (override with `--code` and `--schema-code` respectively).

### Fill Data

**1. Create Registry records**

`examples/registry-data.yaml`:

```yaml
schemaCode: "license-registry"
data:
  licenseNumber: "DL-001"
  holderName: "Jane Citizen"
  issueDate: "2024-01-10"
  expiryDate: "2029-01-09"
  status: "ACTIVE"
```

```bash
digit create-registry-data   --schema-code license-registry --file examples/registry-data.yaml
```

With the API:

```bash
curl -s -X POST "$DIGIT_URL/registry/v3/license-registry/data" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{ "schemaCode": "license-registry", "data": { "licenseNumber": "DL-001", "status": "ACTIVE" } }'
```

**2. Create MDMS v2 records**

`examples/mdms-data.yaml` (one record shown):

```yaml
mdms:
  - schemaCode: "RAINMAKER_PGR_ServiceDefs"
    uniqueIdentifier: "WATER_SUPPLY"
    data:
      serviceCode: "WATER_SUPPLY"
      name: "Water Supply Issue"
      keywords: "water, supply, shortage, quality"
      department: "Water Department"
      slaHours: 72
      order: 1
      active: true
      menuPath: "Complaints.Water"
    isActive: true
```

```bash
digit create-mdms-data   --file examples/mdms-data.yaml
```

With the API:

```bash
curl -s -X POST "$DIGIT_URL/mdms-v2/v2" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "Mdms": [
      {
        "schemaCode": "RAINMAKER_PGR_ServiceDefs",
        "uniqueIdentifier": "WATER_SUPPLY",
        "data": { "serviceCode": "WATER_SUPPLY", "name": "Water Supply Issue" },
        "isActive": true
      }
    ]
  }'
```

**3. Search the records**

Registry, with the CLI:

```bash
digit search-registry-data  --schema-code license-registry --filter status=ACTIVE
digit get-registry-data     --schema-code license-registry --registry-id <registryId> --history
digit check-registry-field  --schema-code license-registry --field licenseNumber --value DL-001
digit verify-registry-data  --schema-code license-registry --id <uuid>
```

Registry, with the API (exact filters and JSON containment):

```bash
curl -s -X POST "$DIGIT_URL/registry/v3/license-registry/data/_search" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{ "filters": { "status": "ACTIVE" }, "limit": 20, "offset": 0 }'
```

MDMS v2, with the CLI:

```bash
digit search-mdms-schema --code RAINMAKER_PGR_ServiceDefs
digit search-mdms-data   --code RAINMAKER_PGR_ServiceDefs --unique-identifiers WATER_SUPPLY,ROAD_REPAIR
```

MDMS v2, with the API:

```bash
curl -s "$DIGIT_URL/mdms-v2/v1/schema?code=RAINMAKER_PGR_ServiceDefs" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
curl -s "$DIGIT_URL/mdms-v2/v2?schemaCode=RAINMAKER_PGR_ServiceDefs&uniqueIdentifiers=WATER_SUPPLY" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

`GET /mdms-v2/v2` reserves `schemaCode`, `uniqueIdentifiers`, `ids`, `isActive`, `offset` and `limit`. Every other query parameter filters on the record's `data`:

<table><thead><tr><th width="231.6015625">Filter</th><th>Matches</th></tr></thead><tbody><tr><td><code>name=Item 5</code></td><td>Field equals the value (exact, case-sensitive)</td></tr><tr><td><code>address.city=Delhi</code></td><td>Nested field, dot-separated</td></tr><tr><td><code>tags=VIEW</code></td><td>Any element of an array equals the value</td></tr><tr><td><code>price=5</code>, <code>flag=true</code></td><td>Numbers and booleans by typed value as well as string</td></tr><tr><td><code>name=regex:^Item 1</code></td><td>Case-insensitive regular expression (only with the <code>regex:</code> prefix)</td></tr></tbody></table>

Filters combine with AND. The response is `{"mdms": [...], "totalCount": n, "offset": 0, "limit": 100}`; the default limit is 100 and the maximum is 1000. Check that the MDMS v2 image you deploy supports this filter syntax.

### Checklist

#### Common Checklist

* The tenant exists, and your token carries the `manage:` role for the store you write to (see Data Tables).
* The schema exists before you load its records.
* Every record validates against its schema.
* Records are searchable after loading (see Verify).

#### Entity Specific Checklist

**Registry**

* `x-unique`, `x-indexes` and `x-ref-schema` sit at the top level of the request, beside `definition`.
* The `registryId` ID generation template exists in the tenant.
* Each record returned by search carries a `registryId`.

**MDMS v2**

* An MDMS v2 service is deployed behind `/mdms-v2`.
* The schema code in the data file matches a schema you created, not the CLI's shipped `examples/mdms-schema.yaml` (code `a.baa`).
* Each record has a `uniqueIdentifier`.

### Command reference

#### Registry

| Command                                                                                   | Purpose                                                                 |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `create-registry-schema --file`                                                           | Create a schema; the schema code is read from the file                  |
| `update-registry-schema --schema-code --file`                                             | Update a schema; creates a new version                                  |
| `delete-registry-schema --schema-code`                                                    | Delete a schema                                                         |
| `search-registry-schema [--schema-code] [--version]`                                      | List schemas, or fetch one                                              |
| `create-registry-data --schema-code (--file \| --data)`                                   | Create a record                                                         |
| `update-registry-data --schema-code --id --version (--file \| --data)`                    | Replace a record                                                        |
| `delete-registry-data --schema-code --id`                                                 | Delete a record                                                         |
| `get-registry-data --schema-code (--id \| --registry-id [--history])`                     | Fetch a record or its revisions                                         |
| `search-registry-data --schema-code [--filter k=v] [--contains k=v] [--limit] [--offset]` | Search                                                                  |
| `check-registry-data --schema-code --id`                                                  | Check that a record exists                                              |
| `check-registry-field --schema-code [--field] --value`                                    | Check whether a field value exists (`--field` defaults to `registryId`) |
| `verify-registry-data --schema-code (--id \| --registry-id)`                              | Verify a record's stored signature                                      |

### Endpoint reference

#### Registry

<table><thead><tr><th width="175.140625">Method</th><th>Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/registry/v3/schema</code></td><td>Create schema</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/schema</code></td><td>List schemas</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/registry/v3/schema/{schemaCode}</code></td><td>Get, update (new version), delete schema</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/schema/{schemaCode}/_isExist</code></td><td>Check whether a field value exists</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/{schemaCode}/data</code></td><td>Create record</td></tr><tr><td><code>GET</code> / <code>PUT</code></td><td><code>/registry/v3/{schemaCode}/data?id={id}</code></td><td>Get, update record</td></tr><tr><td><code>DELETE</code></td><td><code>/registry/v3/{schemaCode}/data/{id}</code></td><td>Delete record</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_exists?id={id}</code></td><td>Row existence</td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_registry?registryId={id}&#x26;history=false|true</code></td><td>Latest record, or history, by <code>registryId</code></td></tr><tr><td><code>GET</code></td><td><code>/registry/v3/{schemaCode}/data/_verify?id={id}</code> or <code>?registryId={registryId}</code></td><td>Verify the stored signature</td></tr><tr><td><code>POST</code></td><td><code>/registry/v3/{schemaCode}/data/_search</code></td><td>Search (body: <code>filters</code>, <code>contains</code>, <code>limit</code>, <code>offset</code>; <code>limit</code> and <code>offset</code> are also accepted as query parameters)</td></tr></tbody></table>

The default search limit is 100, and the maximum is 1000 (`SEARCH_DEFAULT_LIMIT`, `SEARCH_MAX_LIMIT`).

### Verify

```bash
digit search-registry-schema --schema-code license-registry
digit search-registry-data --schema-code license-registry --filter licenseNumber=DL-001
digit search-mdms-data --code RAINMAKER_PGR_ServiceDefs
```

A Registry record returned by search carries a `registryId`. If it is missing, check the `registryId` ID generation template (see ID Generation).

### Common pitfalls

| Symptom                                                                                                                                              | Cause                                                                                                                                                               | Fix                                                                                                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Uniqueness or indexes not enforced on a Registry schema                                                                                              | `x-unique` / `x-indexes` were nested inside `definition`.                                                                                                           | Move them to the top level of the request, beside `definition`.                                             |
| Registry create fails on ID generation                                                                                                               | The `registryId` template does not exist for the tenant.                                                                                                            | Run `07-seed.sh` or create the template. See ID Generation.                                                 |
| Every `/mdms-v2` call fails on a stock installation                                                                                                  | MDMS v2 is not part of the standard DIGIT 3.0 installation.                                                                                                         | Deploy MDMS v2 (the License & Permits (LnP) overlay does), or use Registry.                                 |
| New MDMS records (menus, themes, actions) do not appear in searches for up to an hour, although a lookup by one `uniqueIdentifiers` value finds them | The `mdms-v2` image deployed by the LnP overlay caches search responses in Redis for one hour and its create path does not invalidate the cache (only update does). | Wait for the time to live (TTL) to pass, or clear the `mdms:*` and `inverse:*` keys in Redis after seeding. |
| `SCHEMA_DEFINITION_NOT_FOUND_ERR` writing MDMS data                                                                                                  | The record's schema has not been created yet.                                                                                                                       | Create the schema first, then the data.                                                                     |

## Related Pages

* Registry
* MDMS v2
* Worked Example: License & Permits
* Sources: [Registry README](https://github.com/digitnxt/digit3/blob/master/src/services/registry/README.md), [MDMS v2 README](https://github.com/digitnxt/digit3/blob/master/src/services/mdms-v2/README.md). The standard DIGIT 3.0 installation does not include MDMS v2.
