# ID Generation

## Overview

The ID Generation service (`idgen`) produces unique, human-readable identifiers such as bill numbers, receipt numbers and application numbers. Each identifier is built from a registered template. This page is for architects and implementers who define numbering schemes for a tenant.

{% hint style="info" %}
**Full reference:** [ID Generation service README](https://github.com/digitnxt/digit3/blob/master/src/services/idgen/README.md) ·&#x20;

**Application programming interface (API) specification:** [ID Generation](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/idgen.md)
{% endhint %}

You register a template once. At runtime, a caller sends only the template code and any input variables, and ID Generation returns the next ID. Templates are immutable and versioned: an update creates a new version and keeps the history. Sequences are backed by PostgreSQL, so generation is safe under concurrent load.

A template such as:

```json
{
  "templateCode": "INV-BLR",
  "config": {
    "template": "INV/{DATE:yyyy-mm-dd}/{SEQ}/{city}-{RAND}",
    "sequence": { "scope": "DAILY", "start": 1, "padding": { "length": 5, "char": "0" } },
    "random": { "length": 4, "charset": "A-Z0-9" }
  }
}
```

called with a generate request that supplies the `city` variable:

```json
{ "templateCode": "INV-BLR", "variables": { "city": "BLR" } }
```

generates IDs such as `INV/2026-05-18/00001/BLR-7K2Q`. `{RAND}` is filled from the `random` settings. A template variable that the request does not supply fails generation with `422`.

### Key Capabilities

* Template registration and immutable versioning (create `v1`; each update creates `v{n+1}`; deletes remove one version at a time).
*   Tokens:

    <table><thead><tr><th width="204.71875">Token</th><th>Output</th></tr></thead><tbody><tr><td><code>{DATE:format}</code></td><td>The current date in one of 30 supported formats, for example <code>yyyymmdd</code> or <code>dd-mm-yyyy</code></td></tr><tr><td><code>{SEQ}</code></td><td>The next sequence value, optionally padded</td></tr><tr><td><code>{RAND}</code></td><td>A random string from a configured charset</td></tr><tr><td><code>{variableName}</code></td><td>A value from the request's <code>variables</code> map</td></tr></tbody></table>
* Sequence scopes `GLOBAL`, `DAILY`, `MONTHLY` and `YEARLY`, with a configurable start value and padding.
* Single generation and bulk generation of up to 1000 IDs per request from one contiguous sequence block.
* Optional template lifecycle events.
* OpenTelemetry tracing and the Prometheus counter `ids_generated_total`.
* Canonical twins of every route.

## Architecture

<table><thead><tr><th width="149.05859375">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 with <code>JdbcClient</code> and no object-relational mapping, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL. Tables: <code>idgen_templates</code> (one row per version), <code>idgen_sequence_resets</code> (scoped counters) and <code>idgen_sequence_lookup</code>. Each template also has its own PostgreSQL sequence, <code>seq_v1_&#x3C;sha1></code>.</td></tr><tr><td>Allocation</td><td><code>GLOBAL</code>: <code>nextval()</code> on the template's sequence. Scoped: one atomic upsert on the counter row for the current window.</td></tr><tr><td>Events</td><td><code>idgen-create-template</code>, <code>idgen-update-template</code>, <code>idgen-delete-template</code> (off by default)</td></tr></tbody></table>

A database error during allocation fails the request immediately with `422`; the service does not retry. The tenant-migration filter wraps each request in a transaction, so callers must retry the whole request.

## API Specifications

### API Contract Link

* API specification: [ID Generation](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/idgen.md)
* Service reference: [ID Generation service README](https://github.com/digitnxt/digit3/blob/master/src/services/idgen/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Template writes also require `X-User-ID`.

<table><thead><tr><th width="150.9921875">Method</th><th width="245.4609375">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/idgen/v3/template</code></td><td>Create a template (<code>v1</code>) and its sequence</td></tr><tr><td><code>PUT</code></td><td><code>/idgen/v3/template</code></td><td>Create a new template version</td></tr><tr><td><code>GET</code></td><td><code>/idgen/v3/template</code></td><td>Search templates by <code>ids</code>, <code>templateCode</code> and <code>version</code></td></tr><tr><td><code>DELETE</code></td><td><code>/idgen/v3/template?templateCode=&#x26;version=</code></td><td>Delete one version. Deleting the last version also drops its sequence.</td></tr><tr><td><code>POST</code></td><td><code>/idgen/v3/generate</code></td><td>Generate one ID</td></tr><tr><td><code>POST</code></td><td><code>/idgen/v3/generate/bulk</code></td><td>Generate up to 1000 IDs</td></tr><tr><td><code>GET</code></td><td><code>/idgen/actuator/health</code></td><td>Health check</td></tr></tbody></table>

Canonical twins are served under `/idgen/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/idgen/src/main/resources/db/migration` create these tables:

* `idgen_templates`
* `idgen_sequence_resets`
* `idgen_sequence_lookup`

## Configuration

<table><thead><tr><th width="217.4375">Property</th><th width="142.48046875">Default</th><th>Description</th></tr></thead><tbody><tr><td><code>server.servlet.context-path</code></td><td><code>/idgen</code></td><td>Service context path</td></tr><tr><td><code>server.port</code></td><td><code>8100</code></td><td>Hypertext Transfer Protocol (HTTP) port when the service runs standalone</td></tr><tr><td><code>spring.flyway.enabled</code></td><td><code>false</code></td><td>Boot-time migration is off. The init container owns <code>public</code>; tenant-migration owns tenant schemas.</td></tr><tr><td><code>digit.tenant-migration.enabled</code></td><td><code>false</code></td><td>Schema-per-tenant separation (<code>TENANT_MIGRATION_ENABLED</code>; the charts set it to <code>true</code>). The request filter is active either way and requires <code>X-Tenant-ID</code>.</td></tr><tr><td><code>digit.tenant-migration.schema-table</code></td><td><code>idgen_schema</code></td><td>Flyway history table. It must equal the init container's table.</td></tr><tr><td><code>idgen.canonical-path</code></td><td><code>canonical</code></td><td>Path segment of the canonical routes</td></tr><tr><td><code>idgen.timezone</code></td><td><code>UTC</code></td><td>Time zone for <code>{DATE:*}</code> rendering and sequence scope keys</td></tr><tr><td><code>idgen.events.enabled</code></td><td><code>false</code></td><td>Template lifecycle events</td></tr><tr><td><code>tracer.pubsub.type</code></td><td><code>kafka</code></td><td><code>kafka</code> or <code>redis</code></td></tr></tbody></table>

Every property can also be set as an environment variable through relaxed binding, for example `IDGEN_TIMEZONE` or `IDGEN_EVENTS_ENABLED`.

### Dependencies

<table><thead><tr><th width="157.41796875">Direction</th><th width="221">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>Billing, Payment Gateway, Employee, Individual, Registry</td><td>Bill, receipt and transaction numbers, employee codes, individual IDs and registry IDs</td></tr></tbody></table>

### Deployment Notes

* ID Generation belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container. It has the most callers of any service, so in the domain-bundles shape the identity and billing bundles reach it at `admin-bundle`.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /idgen/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* Callers expect specific template codes per tenant. Billing uses `BillNumber`, `ReceiptNumber` and `TransactionNumber`, Payment Gateway uses `TxnID`, Employee uses `EmployeeCode`, Individual uses `individual` and Registry uses `registryId`. Create the templates you need when you onboard a tenant.

## Related Pages

* [ID Generation configuration](../../deploy/configure-digit/id-generation.md)
* [Billing](billing.md) · [Employee](employee.md) · [Registry](registry.md)
