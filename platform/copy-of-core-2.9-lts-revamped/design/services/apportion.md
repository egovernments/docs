# Apportion

## Overview

The Apportion service splits a collected amount across the tax heads of a bill, in the order the tax heads prescribe. For example, it turns "the citizen paid 1000" into "900 against the tax, 200 against the penalty, −100 against the rebate". It is an internal service of the billing domain. This page is for architects who need to understand how payments settle.

{% hint style="info" %}
**Full reference:** [Apportion service README](https://github.com/digitnxt/digit3/blob/master/src/services/apportion/README.md) ·&#x20;

**Application programming interface (API) specification:** none is published.&#x20;

The README specifies the routes, and [Billing & Payment](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/billing-payment.md) provides the wire models.
{% endhint %}

Billing calls Apportion during payment processing. Apportion:

* distributes each bill's `totalCollectedAmount` across its `billAccountDetails`;
* writes back `adjustedAmount` for each line and `amountPaid` for each bill detail;
* validates demand batches against Billing's active tax heads;
* records an append-only audit row before and after every operation.

Billing's payment flow is the only caller.

#### Key capabilities

* Apportionment oldest `periodFrom` first. Within a period, the cheapest line goes first, so negative heads (rebates, exemptions) apply first and increase the amount to distribute.
* Configurable ordering mode (`apportion.value-order`), compatible with the legacy service.
* Validation of demand batches against Billing's active tax heads.
* Duplicate tax-head guard within one bill detail or demand.
* Optional advance and overpayment credit (`apportion.enable-advance`).
* Append-only request and response audit rows, written inside the request transaction.
* Canonical twins of both routes.

## Architecture

<table><thead><tr><th width="166.88671875">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4 (<code>JdbcClient</code>), <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL. Four append-only audit tables: <code>eg_appr_bills_request</code>, <code>eg_appr_bills_response</code>, <code>eg_appr_demand_request</code>, <code>eg_appr_demand_response</code>.</td></tr><tr><td>Upstream call</td><td>Billing <code>/billing/v3/tax-heads</code>, required at request time</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-services-apportion-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

#### API Contract Link

* API specification: None is published. The README specifies the routes, and [Billing & Payment](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/billing-payment.md) provides the wire models.
* Service reference: [Apportion service README](https://github.com/digitnxt/digit3/blob/master/src/services/apportion/README.md)

#### APIs

The 3.0 routes take bare JavaScript Object Notation (JSON) arrays of Billing `Bill` or `Demand` objects and require `X-Tenant-ID` and `X-User-ID`.

<table><thead><tr><th width="128.5234375">Method</th><th width="276.1484375">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/apportion/v3/bills</code></td><td>Apportion each bill's collected amount across its account details</td></tr><tr><td><code>POST</code></td><td><code>/apportion/v3/demands</code></td><td>Validate demand line items against active tax heads, and settle zero-net batches</td></tr><tr><td><code>POST</code></td><td><code>/apportion/v3/canonical/bills</code></td><td>Canonical twin of the bills route</td></tr><tr><td><code>POST</code></td><td><code>/apportion/v3/canonical/demands</code></td><td>Canonical twin of the demands route</td></tr><tr><td><code>POST</code></td><td><code>/apportion/internal/migrate</code></td><td>Provision or migrate one tenant schema</td></tr><tr><td><code>GET</code></td><td><code>/apportion/actuator/health</code></td><td>Health check</td></tr></tbody></table>

### Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/apportion/src/main/resources/db/migration/main` create these tables:

* `eg_appr_bills_request`
* `eg_appr_bills_response`
* `eg_appr_demand_request`
* `eg_appr_demand_response`

## Configuration

<table><thead><tr><th width="258.5703125">Property</th><th width="166.71484375">Default</th><th>Description</th></tr></thead><tbody><tr><td><code>server.servlet.context-path</code></td><td><code>/apportion</code></td><td>Service context path</td></tr><tr><td><code>server.port</code></td><td><code>8280</code></td><td>Hypertext Transfer Protocol (HTTP) port when the service runs standalone</td></tr><tr><td><code>apportion.canonical-path</code></td><td><code>canonical</code></td><td>Path segment of the canonical routes</td></tr><tr><td><code>apportion.value-order</code></td><td><code>true</code></td><td><code>true</code> uses the tax-head <code>order</code> only as a tie-break for equal amounts and skips the ordering validation (legacy behaviour). <code>false</code> requires <code>order</code> and rejects a positive head ordered before a negative one.</td></tr><tr><td><code>apportion.enable-advance</code></td><td><code>false</code></td><td>Advance and overpayment credit</td></tr><tr><td><code>apportion.billing.host</code></td><td><code>http://localhost:8080</code></td><td>Billing base uniform resource locator (URL)</td></tr><tr><td><code>apportion.billing.tax-heads-path</code></td><td><code>/billing/v3/tax-heads</code></td><td>Tax-head search path</td></tr><tr><td><code>digit.tenant-migration.enabled</code></td><td><code>false</code></td><td>Schema-per-tenant separation (<code>TENANT_MIGRATION_ENABLED</code>; the charts set it to <code>true</code>). The request filter is active either way.</td></tr><tr><td><code>digit.tenant-migration.schema-table</code></td><td><code>apportion_schema</code></td><td>Flyway history table</td></tr></tbody></table>

Every property can also be set as an environment variable through relaxed binding, for example `APPORTION_ENABLE_ADVANCE`.

{% hint style="info" %}
**Warning:** Keep `apportion.enable-advance` **off** until Billing's payment module can absorb the advance row. Billing's over-collection guards reject any amount left over after apportionment with a `500` error.
{% endhint %}

### Dependencies

<table><thead><tr><th width="165.3046875">Direction</th><th width="196.89453125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>Billing</td><td>Tax-head lookup, required</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis Streams</td><td>Required only by the tenant-migration <code>account-migration</code> consumer, on the same backend as Account (<code>tracer.pubsub.type</code>)</td></tr><tr><td>Downstream</td><td>Billing</td><td>Calls Apportion during payment processing</td></tr></tbody></table>

### Deployment Notes

* Apportion belongs to the **billing** domain: `billing-bundle` in domain-bundles, `dev-bundle` in single-container. Inside the bundle, Billing and Apportion reach each other over loopback.
* An init container applies the public-schema migrations; boot-time Flyway is off. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /apportion/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Billing & Payments configuration](../../deploy/configure-digit/billing-and-payments.md)
* [Billing](billing.md) ; [Payment Gateway](payment-gateway.md)
