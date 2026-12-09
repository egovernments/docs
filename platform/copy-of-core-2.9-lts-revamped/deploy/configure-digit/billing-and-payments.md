---
description: >-
  Configure business services, tax heads and payment gateways (including Stripe
  in test mode) so that DIGIT 3.0 can raise bills and collect payments.
---

# Billing & Payments

## Overview

This page explains how to configure the Billing, Apportion and Payment Gateway (pg-service) services for a tenant. It is for implementers who set up fees, bills and online payment.

Billing lets a tenant raise bills for the services it charges for and collect payments against them, online or offline. It is configured once per service you charge for, then driven at runtime by your domain service:

* A **business service** describes something you charge for (for example, a licence type): collection mode, allowed payment modes, bill expiry and partial-payment rules.
* **Tax heads** are the line items of that business service (fee, penalty, rebate), each with a unique `order`.
* At runtime, **demands** record what a consumer owes, a **bill** is generated from billable demands, and a **payment** settles the bill. The Apportion service distributes each payment across the bill's tax heads.
* **pg-service** handles online payment: it creates a gateway transaction, verifies the result with the gateway server-to-server, and registers the payment in Billing.

You configure business services, tax heads, the required identifier (ID) templates and the gateway credentials. Demands, bills and payments are created by your domain service.

> **Note:** There are no DIGIT command-line interface (CLI) commands for Billing or pg-service. Use the application programming interface (API) calls on this page.

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

To obtain a token, see Mint an access token. For CLI setup, see DIGIT CLI.

Through Kong, you send `X-Tenant-ID` but not `X-User-ID`: the `header-enrichment` plugin injects the caller's identity from the JSON Web Token (JWT).

## Use Cases

* Charge a fee for a service, such as a licence type, with its own collection mode, payment modes and bill expiry.
* Split a fee into line items (fee, penalty, rebate, arrear) and apportion each payment across them in a fixed order.
* Accept counter payments (cash, cheque, demand draft) recorded by employees.
* Accept online payments through a payment gateway such as Stripe.
* Carry outstanding amounts forward as arrears when a new demand is raised.

## Steps

#### 1. Create the ID templates

Create `BillNumber`, `ReceiptNumber`, `TransactionNumber` and `TxnID` for the tenant if they do not exist. See ID Generation.

#### 2. Create the business service

```bash
curl -s -X POST "$DIGIT_URL/billing/v3/business-services" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '[{
    "code": "PT",
    "name": "Property Tax",
    "collectionMode": "BOTH",
    "allowedPaymentModes": ["CASH", "ONLINE", "CHEQUE"],
    "billExpiryDays": 30,
    "partialPaymentAllowed": true,
    "minPayableAmount": "10.50",
    "currency": "INR",
    "effectiveFrom": 1735669800000,
    "effectiveTo": 1767205800000,
    "isActive": true
  }]'
```

#### 3. Create the tax heads

Include `<BSCODE>_ARREAR` while arrear roll-forward is on.

```bash
curl -s -X POST "$DIGIT_URL/billing/v3/tax-heads" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '[
    { "code": "PT_TAX", "name": "Property Tax Base", "businessServiceCode": "PT",
      "category": "TAX", "order": 1, "effectiveFrom": 1735669800000, "isActive": true },
    { "code": "PT_ARREAR", "name": "Property Tax Arrear", "businessServiceCode": "PT",
      "category": "TAX", "order": 2, "effectiveFrom": 1735669800000, "isActive": true }
  ]'
```

A duplicate `order` within the business service returns `409 DUPLICATE_ORDER`; an unknown or inactive business service returns `422 INVALID_BUSINESS_SERVICE`.

#### 4. Get a Stripe test-mode key

For Stripe in test mode: pg-service reads the Stripe secret key only from the environment (`STRIPE_SECRET_KEY`). In the installer chart, that variable comes from the Kubernetes secret `egov-pg-service`, key `stripe-secret-key`, which is rendered from the encrypted secrets file. `02-secrets.sh` writes the placeholder `sk_test_placeholder`. The reference is optional, so pg-service starts without a real key, and Stripe fails only at checkout. The chart also sets `STRIPE_CURRENCY=inr`.

In the Stripe Dashboard, under **Developers > API keys** in test mode, copy the **secret key** (`sk_test_…`). The publishable key is not needed for the hosted-checkout flow.

#### 5. Store the key in the encrypted secrets file

```bash
cd deploy-as-code/helm
sops environments/azure-k3s-secrets.<domain>.yaml
# set cluster-configs.secrets.egov-pg-service.stripe-secret-key: sk_test_<your-test-key>
```

`<domain>` is the domain you installed with; `02-secrets.sh` created this file.

Never commit a plaintext key.

#### 6. Re-sync and restart

Run from `deploy-as-code/helm/charts/digit3`:

```bash
./deploy.sh -f <shape>-helmfile.yaml -l name=cluster-configs sync
kubectl rollout restart deployment/<deployment> -n egov
```

`<shape>` is `single-container`, `domain-bundles` or `per-service`. `<deployment>` is the one that runs pg-service: `dev-bundle` (single-container), `billing-bundle` (domain-bundles) or `pg-service` (per-service).

## Sample Configuration

The request bodies in step 2 and step 3 are complete samples of a business service and its tax heads.

The Stripe key sits at this path in the encrypted secrets file (`deploy-as-code/helm/environments/azure-k3s-secrets.<domain>.yaml`), shown here as it appears when you open the file with `sops`:

```yaml
cluster-configs:
  secrets:
    egov-pg-service:
      stripe-secret-key: sk_test_<your-test-key>
```

## Data Model

#### Business service

<table><thead><tr><th width="195.1796875">Field</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code></td><td>Business service code, for example <code>PT</code>: an uppercase letter followed by 1 to 31 uppercase letters, digits or underscores. Used as <code>BSCODE</code> in bill numbers and tax-head conventions.</td></tr><tr><td><code>name</code></td><td>Display name.</td></tr><tr><td><code>collectionMode</code></td><td><code>ONLINE</code>, <code>OFFLINE</code>, <code>COUNTER</code>, <code>FIELD</code> or <code>BOTH</code> (default <code>BOTH</code>).</td></tr><tr><td><code>allowedPaymentModes</code></td><td>Payment modes accepted for this service (see below).</td></tr><tr><td><code>billExpiryDays</code></td><td>Required, <code>0</code> to <code>1095</code>. A demand-level value overrides it; <code>0</code> means the bill never expires.</td></tr><tr><td><code>partialPaymentAllowed</code></td><td>Whether part-payment is accepted.</td></tr><tr><td><code>minPayableAmount</code></td><td>Minimum amount per payment, as a quoted decimal string.</td></tr><tr><td><code>currency</code></td><td>Three-letter uppercase currency code, for example <code>INR</code>.</td></tr><tr><td><code>effectiveFrom</code>, <code>effectiveTo</code></td><td>Validity window, epoch milliseconds. <code>effectiveFrom</code> is required; <code>effectiveTo</code>, if set, must be later.</td></tr><tr><td><code>isActive</code></td><td>Active flag.</td></tr></tbody></table>

#### Tax head

<table><thead><tr><th width="215.5703125">Field</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code></td><td>Tax head code.</td></tr><tr><td><code>name</code></td><td>Display name.</td></tr><tr><td><code>businessServiceCode</code></td><td>Owning business service; must exist and be active.</td></tr><tr><td><code>category</code></td><td><code>TAX</code>, <code>CESS</code>, <code>PENALTY</code>, <code>INTEREST</code>, <code>REBATE</code>, <code>ROUNDING</code>, <code>ARREAR</code> or <code>OTHER</code> (default <code>OTHER</code>).</td></tr><tr><td><code>order</code></td><td>Apportion order, <code>1</code> or higher; unique per business service.</td></tr><tr><td><code>effectiveFrom</code>, <code>effectiveTo</code></td><td>Epoch milliseconds. <code>effectiveFrom</code> is required; <code>effectiveTo</code> is optional.</td></tr><tr><td><code>isActive</code></td><td>Active flag.</td></tr></tbody></table>

Money fields are **quoted decimal strings** (`"10.50"`), never binary floating-point. Payment amounts must be **whole numbers**.

#### Conventional tax heads

<table><thead><tr><th width="190.3828125">Tax head</th><th>When it is required</th></tr></thead><tbody><tr><td><code>&#x3C;BSCODE>_ARREAR</code></td><td>Arrear roll-forward is on by default (<code>billing.demand-enable-arrears=true</code>). When a new demand is created while the consumer has an open demand with an outstanding amount, Billing adds an arrear line using this tax head; the demand fails if it does not exist and is not active.</td></tr><tr><td><code>&#x3C;BSCODE>_ADVANCE</code></td><td>Only when the Apportion service's advance/overpayment mode is on (<code>apportion.enable-advance</code>, off by default). Leave it off: Billing does not support the advance row.</td></tr></tbody></table>

#### Payment modes

<table><thead><tr><th width="300.234375">Modes</th><th>Required instrument data</th></tr></thead><tbody><tr><td><code>CASH</code></td><td>None; a transaction number is generated when absent</td></tr><tr><td><code>CHEQUE</code>, <code>DD</code></td><td>Instrument number and date (not in the future, not after the transaction date, at most 90 days old by default)</td></tr><tr><td><code>OFFLINE_NEFT</code>, <code>OFFLINE_RTGS</code>, <code>POSTAL_ORDER</code></td><td>Instrument number and date (not in the future)</td></tr><tr><td><code>ONLINE</code>, <code>UPI</code>, <code>CARD</code>, <code>NETBANKING</code>, <code>WALLET</code>, <code>ONLINE_NEFT</code>, <code>ONLINE_RTGS</code></td><td>Transaction number and instrument number</td></tr></tbody></table>

#### Required ID generation templates

Billing and pg-service mint numbers through ID generation, so these templates must exist for the tenant. `07-seed.sh` creates `BillNumber`, `ReceiptNumber` and `TxnID` for the tenant it seeds; create them yourself for any other tenant.

<table><thead><tr><th width="206.95703125">Template code</th><th width="294.6796875">Used by</th><th>Notes</th></tr></thead><tbody><tr><td><code>BillNumber</code></td><td>Billing, bill generation</td><td>Called with the variable <code>BSCODE</code></td></tr><tr><td><code>ReceiptNumber</code></td><td>Billing, payment</td><td></td></tr><tr><td><code>TransactionNumber</code></td><td>Billing, <code>CASH</code> payments without a transaction number</td><td>Not seeded by <code>07-seed.sh</code></td></tr><tr><td><code>TxnID</code></td><td>pg-service, gateway transaction ID</td><td></td></tr></tbody></table>

See ID Generation to create them.

#### Payment gateways

<table><thead><tr><th width="210.14453125">Gateway</th><th>Notes</th></tr></thead><tbody><tr><td><code>STRIPE</code></td><td>Stripe Checkout (hosted page). The only gateway the installer chart enables (<code>stripe: true</code>).</td></tr><tr><td><code>AXIS</code></td><td>Off in the chart (<code>axis: false</code>). Reads the tenant's bank account from the Registry schema <code>bank-account</code> (property <code>registry.bank.account.schema</code>). License &#x26; Permits (LnP) onboarding registers the schema as <code>bankAccount</code>, so on an LnP tenant the two codes do not match by default.</td></tr><tr><td><code>PAYU</code>, <code>PAYTM</code>, <code>PHONEPE</code></td><td>Off in the chart (<code>payu</code>, <code>paytm</code>, <code>phonepe</code> set to <code>false</code>).</td></tr></tbody></table>

To turn on a gateway other than Stripe, add its merchant credentials to the `egov-pg-service` secret and set its toggle to `true` in the pg-service chart values. Only active gateways are returned by `GET /pg-service/gateway/v3/_search`. Stripe is the exception for credentials: its key is optional, so pg-service starts without it, and Stripe fails only when a checkout is started (`STRIPE_KEY_MISSING`).

### Endpoints

<table><thead><tr><th width="176.3359375">Method</th><th width="278.0625">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/billing/v3/business-services</code></td><td>Create business services (array, all-or-nothing)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/business-services?code=&#x26;isActive=&#x26;effectiveOn=&#x26;limit=&#x26;offset=</code></td><td>Search</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>PATCH</code> / <code>DELETE</code></td><td><code>/billing/v3/business-services/{code}</code></td><td>Read, replace, partially update, delete (<code>409 DEPENDENCY_EXISTS</code> while tax heads reference it)</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/tax-heads</code></td><td>Create tax heads (array)</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/tax-heads?code=&#x26;category=&#x26;businessServiceCode=&#x26;isActive=&#x26;limit=&#x26;offset=</code></td><td>Search</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>PATCH</code> / <code>DELETE</code></td><td><code>/billing/v3/tax-heads/{code}</code></td><td>Read, replace, partially update, delete (<code>409 DEPENDENCY_EXISTS</code> while demand line items reference it)</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/bills/generate</code></td><td>Generate a bill for a consumer</td></tr><tr><td><code>GET</code></td><td><code>/billing/v3/bills</code></td><td>Search bills</td></tr><tr><td><code>POST</code></td><td><code>/billing/v3/payments/validate</code></td><td>Dry-run a payment</td></tr><tr><td><code>POST</code></td><td><code>/pg-service/transaction/v3/_create</code></td><td>Start a gateway transaction</td></tr><tr><td><code>PUT</code></td><td><code>/pg-service/transaction/v3/_update?&#x3C;gateway params></code></td><td>Confirm a transaction after the gateway callback</td></tr><tr><td><code>GET</code></td><td><code>/pg-service/transaction/v3/_search</code></td><td>Search transactions</td></tr><tr><td><code>GET</code></td><td><code>/pg-service/gateway/v3/_search</code></td><td>List active gateways</td></tr></tbody></table>

#### Permissions

In the tenant realm's `realm_config.json`: `view:billing-master` and `manage:billing-master` cover business services and tax heads; `view:demand`, `create:demand`, `update:demand`, `cancel:demand` cover demands; `view:bill`, `create:bill`, `cancel:bill` cover bills; `view:payment`, `create:payment` cover payments; `view:pg-transaction`, `create:pg-transaction`, `update:pg-transaction` cover pg-service. `CITIZEN` can create, update and search gateway transactions and list gateways; `EMPLOYEE` can create payments (for example, counter cash payments). `SUPERUSER` passes every permission.

### Payment flow

1. The user interface (UI) calls `POST /pg-service/transaction/v3/_create` with a `Transaction` object carrying `gateway: "STRIPE"`, the `billId` of an **ACTIVE** bill, `consumerCode`, `txnAmount`, `taxAndPayments[]` (`billId`, `amountPaid`), `productInfo`, `callbackUrl` and `user` (`name`, `mobileNumber`, `tenantId`). `txnAmount` must equal the sum of `taxAndPayments[].amountPaid`. pg-service validates the payment with Billing first, then returns a redirect uniform resource locator (URL) to Stripe Checkout. The Checkout session expires after 30 minutes.
2. The citizen pays on Stripe's page (test card `4242 4242 4242 4242`) and Stripe redirects the browser to the callback URL. pg-service appends the transaction ID as `eg_pg_txnid`.
3. The callback page calls `PUT /pg-service/transaction/v3/_update?eg_pg_txnid=<txnId>`. pg-service queries Stripe server-to-server; the callback is never trusted for success.
4. On success with a matching amount, pg-service registers the payment in Billing. Billing images that include the payment-created event (available only with the LnP overlay) then publish `PAYMENT_CREATE` on topic `billing-create-payment`, which License & Permits consumes to advance its workflow.

<table><thead><tr><th width="277.22265625">Outcome reported by Stripe</th><th width="172.984375">Transaction</th><th>Bill</th></tr></thead><tbody><tr><td>Succeeded, amount matches</td><td><code>SUCCESS</code></td><td>Payment registered, demand settled</td></tr><tr><td>Succeeded, amount mismatch</td><td><code>FAILURE</code></td><td>No payment registered</td></tr><tr><td>Failed, cancelled or expired</td><td><code>FAILURE</code></td><td>Bill freed for a fresh payment</td></tr></tbody></table>

Two reconciliation jobs pick up transactions left `PENDING` (for example, the citizen closed the tab): an early job every 15 minutes, and a scheduled job at 00:00 and 12:00 in the time zone of the pg-service Java virtual machine (JVM) (the cron trigger sets no explicit zone). While a transaction for a bill is `PENDING`, a new transaction for the same bill is rejected with `TXN_ABRUPTLY_DISCARDED`.

### Verify

```bash
# configuration
curl -s "$DIGIT_URL/billing/v3/business-services/PT" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
curl -s "$DIGIT_URL/billing/v3/tax-heads?businessServiceCode=PT" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"

# active gateways (expect STRIPE once configured)
curl -s "$DIGIT_URL/pg-service/gateway/v3/_search" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

For an end-to-end check, create a demand from your domain service (or `POST /billing/v3/demands`), generate a bill with `POST /billing/v3/bills/generate`, and dry-run a payment with `POST /billing/v3/payments/validate`.

### How License & Permits uses billing

In License & Permits, the certificate type code is also the Calculator module and the Billing business service code. When an admin saves calculator rules, the Calculator creates any missing tax heads in Billing, but only if the business service already exists and is active; otherwise, it rejects the rules with `BusinessService.NotFound`. Create the business service first. See Worked Example: License & Permits.

### Common pitfalls

| Symptom                                                        | Cause                                                            | Fix                                                       |
| -------------------------------------------------------------- | ---------------------------------------------------------------- | --------------------------------------------------------- |
| Bill generation fails with `GENERATION_FAILED`                 | `BillNumber` template missing for the tenant                     | Create it; see ID Generation                              |
| Payment fails while generating receipt or transaction numbers  | `ReceiptNumber` or `TransactionNumber` template missing          | Create the templates                                      |
| Online payment fails before reaching the gateway               | `TxnID` template missing                                         | Create it                                                 |
| Demand creation fails on a second demand for the same consumer | `<BSCODE>_ARREAR` tax head missing while arrears are on          | Create the arrear tax head                                |
| `UNKNOWN_TAX_HEAD` when a demand is created                    | Tax head not defined for the business service                    | Create the tax head before raising demands                |
| Stripe checkout fails                                          | Placeholder or missing `stripe-secret-key`, or pod not restarted | Store a test-mode key, re-sync `cluster-configs`, restart |
| `DELETE` of a business service returns `409 DEPENDENCY_EXISTS` | Tax heads still reference it                                     | Delete or deactivate the tax heads first                  |
| Payment rejected for a decimal amount                          | Payment amounts must be whole numbers                            | Round the amount in the caller                            |

## Related Pages

* Billing
* Payment Gateway
* Billing & Payment
* Service READMEs: [billing](https://github.com/digitnxt/digit3/blob/master/src/services/billing/README.md), [apportion](https://github.com/digitnxt/digit3/blob/master/src/services/apportion/README.md), [pg-service](https://github.com/digitnxt/digit3/blob/master/src/services/pg-service/README.md).
