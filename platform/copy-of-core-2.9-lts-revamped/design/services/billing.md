# Billing

## Overview

The Billing service handles money owed to and collected by a tenant. It manages billable business services and their tax heads, demands, bill generation (single and bulk) and payments. This page is for architects and developers who integrate fee collection into a domain service.

{% hint style="info" %}
**Full reference:** [Billing service README](https://github.com/digitnxt/digit3/blob/master/src/services/billing/README.md) ·&#x20;

**Application programming interface (API) specification:** [Billing & Payment](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/billing-payment.md)
{% endhint %}

Billing is organised around five resources:

<table><thead><tr><th width="195.66015625">Resource</th><th>What it is</th></tr></thead><tbody><tr><td><strong>Business service</strong></td><td>A billable service (for example property tax), with allowed payment modes, partial-payment rules and bill expiry</td></tr><tr><td><strong>Tax head</strong></td><td>A fee or tax component of a business service, with a unique per-service <code>order</code></td></tr><tr><td><strong>Demand</strong></td><td>A liability for a consumer over a period, made up of line items against tax heads</td></tr><tr><td><strong>Bill</strong></td><td>Generated from a consumer's billable demands; carries a bill number from ID Generation</td></tr><tr><td><strong>Payment</strong></td><td>Collected against one or more bills; apportioned across tax heads by the Apportion service; carries a receipt number</td></tr></tbody></table>

Money values are exact decimals throughout, serialised as quoted strings (for example `"totalAmount": "400"`). Every mutation is recorded in an audit trail of Secure Hash Algorithm 256 (SHA-256) row-hashed snapshots.

### Key capabilities

* Business service and tax head management, with effective-date windows.
* Demand lifecycle: bulk create and update, patch, freeze and cancel. A PostgreSQL exclusion constraint enforces unique demand periods.
* Optional arrear roll-forward: the outstanding amount of the previous open demand is carried into a `<BSCODE>_ARREAR` line item.
* Bill generation from billable demands, with expiry resolved in priority order (demand, then business service; `0` means never).
* Asynchronous bulk bill generation as keyset-batched jobs over publish/subscribe, with a dead-letter queue and per-consumer retry.
* Payment processing: instrument validation by payment mode, duplicate-payment detection, receipt numbers, apportionment and over-collection guards. All of it runs in one transaction.
* A dry-run payment validation endpoint for pre-flight checks.
* Canonical twins of all 27 routes.

## Architecture

<table><thead><tr><th width="153.26953125">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 (virtual threads, <code>JdbcClient</code>), <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL 14+</td></tr><tr><td>Messaging</td><td>Kafka or Redis Streams, used for the bulk-bill pipeline. Topics <code>bulk-bill-generator</code> and <code>bulk-bill-generator-dlq</code>, consumer group <code>billing-service</code>.</td></tr></tbody></table>

Lifecycles:

* **Demand**: `DRAFT` → `ACTIVE` → `FROZEN` (on billing) → `PARTIALLY_PAID` → `PAID`. A demand can also become `ROLL_FORWARDED` (arrears) or `CANCELLED`.
* **Bill**: `ACTIVE` → `PARTIALLY_PAID` → `PAID`. A bill can also be `CANCELLED`, or `EXPIRED` once its `billExpiryAt` has passed.

## API Specifications

### API Contract Link

* API specification: [Billing & Payment](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/billing-payment.md)
* Service reference: [Billing service README](https://github.com/digitnxt/digit3/blob/master/src/services/billing/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Every write (non-`GET`) also requires `X-User-ID`.

<table><thead><tr><th width="184.11328125">Method</th><th width="236.609375">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/billing/v3/business-services</code></td><td>Create business services (batch, all-or-nothing)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/business-services</code></td><td>Search business services</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>PATCH</code>, <code>DELETE</code></td><td><code>/billing/v3/business-services/{code}</code></td><td>Get, replace, patch or delete a business service</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/tax-heads</code></td><td>Create tax heads (batch)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/tax-heads</code></td><td>Search tax heads</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>PATCH</code>, <code>DELETE</code></td><td><code>/billing/v3/tax-heads/{code}</code></td><td>Get, replace, patch or delete a tax head</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/demands</code></td><td>Create demands (bulk)</td></tr><tr><td><code>PUT</code></td><td><code>/billing/v3/demands</code></td><td>Update demands (bulk, full replace)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/demands</code></td><td>Search demands</td></tr><tr><td><code>GET</code>, <code>PATCH</code></td><td><code>/billing/v3/demands/{id}</code></td><td>Get or patch a demand</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/demands/{id}/freeze</code></td><td>Freeze a demand</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/demands/{id}/cancel</code></td><td>Cancel a demand</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/bills/generate</code></td><td>Generate a bill for a consumer</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/bills</code></td><td>Search bills</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/bills/cancel</code></td><td>Cancel bills</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/bills/bulk-generate</code></td><td>Generate bills in bulk (asynchronous)</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/payments</code></td><td>Create a payment</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/payments/validate</code></td><td>Validate a payment (dry run)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/payments</code></td><td>Search payments</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/payments/{id}</code></td><td>Get a payment</td></tr></tbody></table>

Canonical twins are served under `/billing/v3/canonical/...`. Bulk demand writes can return `201`/`200`, `207` (partial success, with `success` and `failures`) or `400`/`422`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/billing/src/main/resources/db/migration` create these tables:

* `business_services`
* `business_services_audit`
* `tax_heads`
* `tax_heads_audit`
* `demands`
* `line_items`
* `demands_audit`
* `line_items_audit`
* `bills`
* `bill_details`
* `bill_account_details`
* `bills_audit`
* `bill_details_audit`
* `bill_account_details_audit`
* `payments`
* `payment_details`
* `payments_audit`
* `payment_details_audit`

### DB Schema Diagram

The diagram shows the foreign keys declared in the migrations.

<figure><img src="../../.gitbook/assets/design-services-billing-2.png" alt=""><figcaption></figcaption></figure>

## Configuration

<table><thead><tr><th width="216.1953125">Property</th><th width="178.0390625">Default</th><th>Description</th></tr></thead><tbody><tr><td><code>server.servlet.context-path</code></td><td><code>/billing</code></td><td>Service context path</td></tr><tr><td><code>server.port</code></td><td><code>8080</code></td><td>Hypertext Transfer Protocol (HTTP) port</td></tr><tr><td><code>billing.canonical-path</code></td><td><code>canonical</code></td><td>Path segment of the canonical routes</td></tr><tr><td><code>digit.tenant-migration.enabled</code></td><td><code>false</code></td><td>Schema-per-tenant separation (<code>TENANT_MIGRATION_ENABLED</code>; the charts set it to <code>true</code>). The request filter is active either way.</td></tr><tr><td><code>digit.tenant-migration.schema-table</code></td><td><code>billing_schema</code></td><td>Flyway history table. It must equal the init container's table.</td></tr><tr><td><code>billing.demand-enable-arrears</code></td><td><code>true</code></td><td>Roll arrears forward on demand create</td></tr><tr><td><code>billing.max-instrument-date-age-days</code></td><td><code>90</code></td><td>Maximum cheque or demand draft (DD) age</td></tr><tr><td><code>billing.bulk-bill-consumer-batch-size</code></td><td><code>10</code></td><td>Consumers per bulk-bill job</td></tr><tr><td><code>billing.idgen.host</code></td><td><code>http://localhost:8100</code></td><td>ID Generation base uniform resource locator (URL)</td></tr><tr><td><code>billing.idgen.bill-number-template</code></td><td><code>BillNumber</code></td><td>ID Generation template for bill numbers</td></tr><tr><td><code>billing.idgen.receipt-number-template</code></td><td><code>ReceiptNumber</code></td><td>ID Generation template for receipt numbers</td></tr><tr><td><code>billing.idgen.transaction-number-template</code></td><td><code>TransactionNumber</code></td><td>ID Generation template for cash transaction numbers</td></tr><tr><td><code>billing.apportion.host</code></td><td><code>http://localhost:8280</code></td><td>Apportion base URL</td></tr><tr><td><code>billing.apportion.bill-path</code></td><td><code>/apportion/v3/bills</code></td><td>Apportion path</td></tr><tr><td><code>billing.topics.bulk-bill-generation</code></td><td><code>bulk-bill-generator</code></td><td>Bulk-bill job topic</td></tr><tr><td><code>billing.topics.bulk-bill-generation-dlq</code></td><td><code>bulk-bill-generator-dlq</code></td><td>Bulk-bill dead-letter topic</td></tr><tr><td><code>tracer.pubsub.type</code></td><td><code>kafka</code></td><td><code>kafka</code> or <code>redis</code></td></tr></tbody></table>

Every property can also be set as an environment variable through relaxed binding, for example `BILLING_DEMAND_ENABLE_ARREARS`.

{% hint style="info" %}
**Warning:** With `digit.tenant-migration.enabled=true`, Billing must use the same publish/subscribe backend (Kafka or Redis Streams) as Account, which publishes `account-migration` through the `org.digit:tracer` client. The bundles set `tracer.pubsub.type` for every service from one `PUBSUB_TYPE` value. If Billing and Account use different backends, no tenant schema is provisioned.
{% endhint %}

### Dependencies

<table><thead><tr><th width="163.66015625">Direction</th><th width="219.359375">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL 14+</td><td>Required</td></tr><tr><td>Upstream</td><td>ID Generation</td><td>Bill, receipt and transaction numbers</td></tr><tr><td>Upstream</td><td>Apportion</td><td>Payment distribution across tax heads</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis Streams</td><td>Required for the bulk-bill pipeline. Tenant provisioning uses <code>account-migration</code>.</td></tr><tr><td>Downstream</td><td>Apportion</td><td>Tax-head lookup</td></tr><tr><td>Downstream</td><td>Payment Gateway</td><td>Payment validation and creation</td></tr></tbody></table>

### Deployment Notes

* Billing belongs to the **billing** domain: `billing-bundle` in domain-bundles, `dev-bundle` in single-container. Inside `billing-bundle`, Billing and Apportion call each other over loopback, and ID Generation calls go to `admin-bundle`.
* An init container applies the public-schema migrations; boot-time Flyway is off. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /billing/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* Create the ID Generation templates (`BillNumber`, `ReceiptNumber`, `TransactionNumber`) and, if you use arrears, an active `<BSCODE>_ARREAR` tax head for each business service.

## Related Pages

* [Billing & Payments configuration](../../deploy/configure-digit/billing-and-payments.md)
* [Apportion](apportion.md) · [Payment Gateway](payment-gateway.md) · [ID Generation](id-generation.md)
