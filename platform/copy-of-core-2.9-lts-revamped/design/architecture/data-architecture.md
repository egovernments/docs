---
description: >-
  Where DIGIT 3.0 keeps data, how registries are designed, how tenant schemas
  and Flyway migrations work, and how changes are audited.
---

# Data Architecture

## Overview

This page describes how DIGIT 3.0 stores and governs data: the data stores, the registry model, schema-per-tenant storage, database migrations and audit. It is for architects and developers designing data models or operating upgrades.

<table><thead><tr><th width="150.9921875">Store</th><th width="240.31640625">Technology</th><th>Holds</th></tr></thead><tbody><tr><td>Transactional database</td><td>PostgreSQL (one database, one schema per tenant)</td><td>Every service's business data and configuration</td></tr><tr><td>Object storage</td><td>MinIO (S3-compatible)</td><td>Uploaded documents and generated files, managed by File Store</td></tr><tr><td>Cache</td><td>Redis</td><td>Cached configuration and lookups, the gateway's token revocation list</td></tr><tr><td>Event log</td><td>Kafka</td><td>Events between services, such as tenant creation</td></tr><tr><td>Key store</td><td>HashiCorp Vault</td><td>Per-tenant encryption and signing keys (keys never leave Vault)</td></tr></tbody></table>

**Each service owns its data.** A service's tables are created and migrated by that service, and other services reach that data only through its application programming interface (API). Records refer to data in other services by identifier (ID) rather than by copying it, for example, an Individual ID, a boundary code or a File Store ID.

## Registries

Registries are the authoritative sources of truth for entities that many services depend on: people, businesses, locations, properties, licences, employees and so on.

#### What a registry must provide

<table><thead><tr><th width="164.609375">Characteristic</th><th>Meaning</th></tr></thead><tbody><tr><td>Authoritative</td><td>The registry is the final word on a record; data is validated before it is saved.</td></tr><tr><td>CRUD</td><td>Create, read, update and delete (CRUD) operations, with safeguards against accidental deletion.</td></tr><tr><td>Search and query</td><td>Filtered search over record attributes.</td></tr><tr><td>Unique identity</td><td>A human-meaningful <strong>business ID</strong> (for example <code>PROP-2025-101</code>) and a system-generated <strong>universally unique identifier (UUID)</strong>.</td></tr><tr><td>Traceability</td><td>Who changed what, when, with before and after values, in a tamper-resistant log.</td></tr><tr><td>Interoperability</td><td>Standard formats and APIs, plus events or webhooks that notify other systems of changes.</td></tr><tr><td>Scalability</td><td>Performance maintained as data and traffic grow.</td></tr><tr><td>Existence check</td><td>Confirm a record exists, returning yes or no, without exposing its contents.</td></tr><tr><td>Verified retrieval (eKYC)</td><td>Consent-based retrieval of verified, signed data under role- or attribute-based access control.</td></tr></tbody></table>

#### How DIGIT 3.0 implements registries

The registry architecture weighs two approaches:

| Approach                                 | Strengths                                                             | Weaknesses                                                 | Best for                                     |
| ---------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------- | -------------------------------------------- |
| A dedicated service per registry         | Clear domain boundaries, independent scaling, rich validation         | More codebases and infrastructure; duplicated common logic | Complex, business-critical domains           |
| A common, schema-driven registry service | New registries by configuration; shared auditing, security and search | Weaker domain encapsulation; complex validation is harder  | Simple registries with little business logic |

DIGIT 3.0 uses both, with shared platform libraries for cross-cutting concerns:

* **Dedicated services** for core entities with significant rules: Individual (people, with encrypted personally identifiable information), Employee, Boundary (geography and hierarchies) and Account (tenants).
* **The Registry service** for configurable registries. A tenant defines a registry with a JavaScript Object Notation (JSON) schema, including `xUnique` and `xIndexes` metadata. Records are stored as binary JSON (JSONB) with a generated registry ID, versioned, and searchable by exact filters and JSON containment. The service can return a record's history and verify a stored record's signature, and supports existence checks.
* **Master Data Management Service (MDMS) v2** for master and reference data (controlled values, themes, user interface actions and similar configuration). MDMS v2 is not part of the stock deployment shapes; deployments that need it, such as License & Permits, install it alongside the platform.
* **ID Generation** for human-readable business identifiers from configurable formats and sequences.

### Schema-per-tenant storage

All services share one PostgreSQL database, and tenants are separated by schema:

* `public` holds platform-level data and each service's migration history for `public`.
* Each tenant has a schema named after its tenant code, created by every tenant-aware service when the tenant is onboarded.
* At runtime, the shared `tenant-migration` library points each pooled connection at the tenant's schema (via `search_path`) based on the request's `X-Tenant-ID`.

Because data is separated by schema rather than by database, the same database serves every deployment shape, and switching shapes moves no data. See Multi-Tenancy for the full model.

{% hint style="info" %}
**Warning:** Structured Query Language (SQL) that names `public.` explicitly bypasses `search_path` and reads the `public` schema for every tenant. Service code must not hard-code the schema.
{% endhint %}

### Database Migrations

Every service versions its schema with Flyway migrations (`src/main/resources/db/migration/V*.sql`). The same migrations are applied by two consumers:

<figure><img src="../../.gitbook/assets/design-architecture-data-architecture-1.png" alt=""><figcaption></figcaption></figure>

| Consumer                                      | When                                           | Target            | Trigger                                                                       |
| --------------------------------------------- | ---------------------------------------------- | ----------------- | ----------------------------------------------------------------------------- |
| Init container (`<service>-db` image, Flyway) | Before the service starts, on every deployment | `public`          | Kubernetes init container                                                     |
| `tenant-migration` library                    | At runtime                                     | One tenant schema | The `account-migration` event, or `POST /internal/migrate` with `X-Tenant-ID` |

Design rules:

* **One history table per service.** Each service records its migrations in its own table, `<service>_schema`, in every schema it migrates. Services that share migration file names therefore never collide.
* **No service migrates at boot.** In-process Flyway is disabled; `public` belongs to the init container and tenant schemas to the tenant-migration consumer.
* **Bundles keep migrations separate.** In bundled deployment shapes, each member's migrations are copied into a bundle-private tree (`db/sql/<service>/migration`). The bundle's init image runs one Flyway pass per member, in manifest order, against its own history table. Boundary is kept last because its PostGIS migration fails on a database without the extension, and running last lets every other member's migrations land first.
* **Migration directories are explicit.** A bundle runs only the migration directories each member declares (by default `migration`), so a seed or test-data directory can never run in a production schema by accident.

{% hint style="info" %}
**Note:** Upgrades migrate `public` automatically, but existing tenant schemas are migrated only when a tenant-created event arrives. After deploying a release with new migrations, run `POST /internal/migrate` for each existing tenant (per service, or once per bundle). Shipped migration files must never be edited; an edited file fails Flyway checksum validation on databases that already applied it.
{% endhint %}

### Documents and files

Files are stored in S3-compatible object storage (MinIO in the stock installation) behind the File Store service. Business records hold a File Store ID, not file contents. Document categories define allowed types and sizes per tenant. Generated outputs, such as receipts and certificates, are uploaded to File Store in the same way and referenced by ID.

### Events

Services publish facts to Kafka through the shared `tracer` library, which can also run on Redis Streams. Examples:

| Topic                    | Producer                                                                                                                              | Consumers                                      | Purpose                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------- |
| `account-migration`      | account                                                                                                                               | Every tenant-aware service                     | Create the new tenant's schema                  |
| `billing-create-payment` | billing (available only with the License & Permits (LnP) overlay; Billing in the standard DIGIT 3.0 installation does not publish it) | Domain services, for example License & Permits | React to a completed payment (`PAYMENT_CREATE`) |

A consumer group seen for the first time replays the topic from the oldest retained event, which is how a newly added service backfills existing tenants. Retention therefore bounds how far back a backfill can reach.

### Audit and change data capture

Auditability is provided at three levels:

1. **Audit fields.** Services record the acting user (from the gateway's `X-User-ID`, derived from the verified token) and timestamps on writes.
2. **Record history.** The Registry service keeps versioned records and returns history by registry ID.
3. **Signed change log.** The `cdc-audit` utility reads change-data-capture events, from the Debezium embedded engine or from Kafka, and:
   * identifies the tenant from the event's source schema,
   * signs each event with that tenant's Vault Transit key,
   * includes the previous event's signature in each event's hash, forming a per-tenant hash chain, and
   * stores the result through a pluggable storage interface (rolling local JSON Lines files per tenant by default).

Any tampering with a stored event breaks the chain from that point on.

## Data Principles

The data architecture follows the Single Source of Truth principle: authoritative registries and master data, schema validation at the boundary, event-driven propagation of changes, and data lineage and governance. Event sourcing and Command Query Responsibility Segregation (CQRS) are recognised patterns in the platform's design guidance for domains that need them; they are not imposed on every service.

## Related Pages

* Multi-Tenancy
* Master Data & Registry Schemas
* Security & Identity
