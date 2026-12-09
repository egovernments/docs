# Payment Gateway

## Overview

The Payment Gateway service (`pg-service`) sits between DIGIT modules and external payment gateways. It starts online payment transactions, processes gateway callbacks, re-verifies their status server-to-server, and records successful payments in Billing. This page is for architects and developers who add online payments to a service.

{% hint style="info" %}
**Full reference:** [Payment Gateway service README](https://github.com/digitnxt/digit3/blob/master/src/services/pg-service/README.md) ·&#x20;

**Application programming interface (API) specification:** none is published. The README specifies the 3.0 and canonical routes.
{% endhint %}

A module creates a transaction. The service validates it with Billing, builds the gateway redirect and returns the redirect uniform resource identifier (URI) to the citizen's browser. When the gateway calls back, the service **does not trust the callback for success**: it fetches the status from the gateway server-to-server. A transaction succeeds only if the amount the gateway reports equals the original amount; on success, the payment is registered in Billing. Scheduled jobs reconcile transactions that remain pending.

The service is based on the DIGIT 2.x payment gateway service; the README lists the changes.

### Key Capabilities

* Transaction initiation with a gateway redirect URI, after a pre-flight Billing validation.
* Callback processing with server-to-server status verification.
* Amount-mismatch protection: a mismatch marks the transaction `FAILURE` and registers no payment.
* Zero-amount transactions skip the gateway and register the payment immediately.
* Transaction search with pagination (default 5, maximum 100).
* Active-gateway discovery.
* Five gateway integrations, each switched on by its own property: AXIS, PAYTM, PHONEPE, PAYU and STRIPE.
* Clustered Quartz reconciliation jobs: early (every 15 minutes by default) and daily.
* Optional outbound events on create and update.
* Canonical twins of every route.

## Architecture

<table><thead><tr><th width="138.1484375">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code>, Quartz with a clustered Java Database Connectivity store</td></tr><tr><td>Data store</td><td>PostgreSQL. Business tables, plus Quartz tables with the prefix <code>eg_pg_qrtz_</code> in <code>public</code> only.</td></tr><tr><td>Events</td><td><code>create-pg-txn</code>, <code>update-pg-txn</code> (off by default)</td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: None is published. The README specifies the 3.0 and canonical routes.
* Service reference: [Payment Gateway service README](https://github.com/digitnxt/digit3/blob/master/src/services/pg-service/README.md)

### APIs

The 3.0 routes take `X-Tenant-ID` on create, search and update (and on every route once schema separation is on), and `X-User-ID` on create and update. The version follows the resource in the path.

<table><thead><tr><th width="117.921875">Method</th><th width="291.80078125">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/pg-service/transaction/v3/_create</code></td><td>Create a transaction and return the gateway redirect URI</td></tr><tr><td><code>GET</code></td><td><code>/pg-service/transaction/v3/_search</code></td><td>Search transactions</td></tr><tr><td><code>PUT</code></td><td><code>/pg-service/transaction/v3/_update</code></td><td>Process a gateway callback (gateway parameters as query parameters)</td></tr><tr><td><code>GET</code></td><td><code>/pg-service/gateway/v3/_search</code></td><td>List active gateways</td></tr><tr><td><code>POST</code></td><td><code>/pg-service/internal/migrate</code></td><td>Provision or migrate one tenant schema</td></tr><tr><td><code>GET</code></td><td><code>/pg-service/actuator/health</code></td><td>Health check</td></tr></tbody></table>

Canonical twins insert `canonical` after the version, for example `/pg-service/transaction/v3/canonical/_create`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/pg-service/src/main/resources/db/migration` and `src/services/pg-service/src/main/resources/db/quartz` create these tables:

* `eg_pg_transactions`
* `eg_pg_transactions_dump`
* `eg_pg_qrtz_job_details`
* `eg_pg_qrtz_triggers`
* `eg_pg_qrtz_simple_triggers`
* `eg_pg_qrtz_cron_triggers`
* `eg_pg_qrtz_simprop_triggers`
* `eg_pg_qrtz_blob_triggers`
* `eg_pg_qrtz_calendars`
* `eg_pg_qrtz_paused_trigger_grps`
* `eg_pg_qrtz_fired_triggers`
* `eg_pg_qrtz_scheduler_state`
* `eg_pg_qrtz_locks`

### DB Schema Diagram

The diagram shows the foreign keys declared in the migrations.

<figure><img src="../../.gitbook/assets/design-services-pg-service-1.png" alt=""><figcaption></figcaption></figure>

### Web Sequence Diagrams

<figure><img src="../../.gitbook/assets/design-services-pg-service-2.png" alt=""><figcaption></figcaption></figure>

## Configuration

<table><thead><tr><th width="217.546875">Property</th><th width="195.42578125">Default</th><th>Description</th></tr></thead><tbody><tr><td><code>server.servlet.context-path</code></td><td><code>/pg-service</code></td><td>Service context path</td></tr><tr><td><code>server.port</code></td><td><code>9000</code></td><td>Hypertext Transfer Protocol (HTTP) port when the service runs standalone</td></tr><tr><td><code>spring.flyway.enabled</code></td><td><code>false</code></td><td>Boot-time migration is off. The init container migrates <code>public</code>; tenant-migration migrates tenant schemas. For a local run against an empty database, set <code>SPRING_FLYWAY_ENABLED=true</code>.</td></tr><tr><td><code>spring.flyway.locations</code></td><td><code>classpath:/db/migration,classpath:/db/quartz</code></td><td>Business tables and Quartz tables</td></tr><tr><td><code>digit.tenant-migration.enabled</code></td><td><code>false</code></td><td>Schema-per-tenant separation (<code>TENANT_MIGRATION_ENABLED</code>; the charts set it to <code>true</code>)</td></tr><tr><td><code>digit.tenant-migration.flyway-locations</code></td><td><code>classpath:/db/migration</code></td><td>Business tables only; never the Quartz tables</td></tr><tr><td><code>pg.earlyReconcileJobRunInterval.mins</code></td><td><code>15</code></td><td>Early-reconciliation interval</td></tr><tr><td><code>billing.host</code></td><td><code>http://localhost:8080/</code></td><td>Billing base uniform resource locator (URL)</td></tr><tr><td><code>idgen.host</code></td><td><code>http://localhost:8100/</code></td><td>ID Generation base URL</td></tr><tr><td><code>idgen.txn.id.template.code</code></td><td><code>TxnID</code></td><td>ID Generation template for transaction identifiers (IDs)</td></tr><tr><td><code>registry.host</code></td><td><code>http://localhost:8085/</code></td><td>Registry base URL (AXIS only). The default does not match Registry's standalone port (<code>8080</code>), so set it when you run the two standalone. The bundles set it themselves.</td></tr><tr><td><code>registry.bank.account.schema</code></td><td><code>bank-account</code></td><td>Registry schema for tenant bank accounts</td></tr><tr><td><code>message.broker.enabled</code></td><td><code>false</code></td><td>Outbound events</td></tr><tr><td><code>&#x3C;gateway>.active</code></td><td>AXIS, PAYU and STRIPE <code>true</code>; PAYTM and PHONEPE <code>false</code></td><td>Enables each gateway. Merchant credentials ship blank.</td></tr></tbody></table>

Every property can also be set as an environment variable through relaxed binding, for example `PG_EARLYRECONCILEJOBRUNINTERVAL_MINS` or `PAYU_ACTIVE`.

{% hint style="info" %}
**Warning:** Supply gateway credentials only through environment variables or secrets. The Stripe secret key is environment-only (`STRIPE_SECRET_KEY`). A gateway that is active but has no credentials fails on first use, not at startup.
{% endhint %}

### Dependencies

<table><thead><tr><th width="160.30078125">Direction</th><th width="238.17578125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>Billing</td><td>Payment validation and creation, required at request time</td></tr><tr><td>Upstream</td><td>ID Generation</td><td>Transaction IDs</td></tr><tr><td>Upstream</td><td>Registry</td><td>Bank-account lookup (AXIS only)</td></tr><tr><td>External</td><td>AXIS, PAYTM, PHONEPE, PAYU, STRIPE</td><td>Payment gateways</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis Streams</td><td>Optional outbound events; also the tenant-migration consumer, on the same backend as Account (<code>tracer.pubsub.type</code>)</td></tr></tbody></table>

### Deployment Notes

* Payment Gateway belongs to the **billing** domain: `billing-bundle` in domain-bundles, `dev-bundle` in single-container. In domain-bundles, its Billing calls stay on loopback, while ID Generation and Registry calls go to `admin-bundle`.
* The bundle manifests declare `publicMigrationDirs: [migration, quartz]`, so the init container migrates both the business tables and the Quartz tables in `public`. Tenant schemas receive only the business tables.
* Quartz runs clustered, so each reconciliation trigger fires once per cluster, not once per pod. With schema separation on, the jobs iterate over every schema that contains `eg_pg_transactions`.
* To add a gateway, implement the `Gateway` interface as a Spring bean; it is discovered automatically. See the README's "Adding a new gateway" section.

## Related Pages

* [Billing & Payments configuration](../../deploy/configure-digit/billing-and-payments.md)
* [Billing](billing.md) · [Registry](registry.md) · [ID Generation](id-generation.md)
