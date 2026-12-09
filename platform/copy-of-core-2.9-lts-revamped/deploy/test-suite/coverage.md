# Coverage

## Overview

This page summarises what the end-to-end suite tests for each DIGIT 3.0 service, the cross-service flows and gateway security checks it runs, and the areas that are not yet covered. Use it to judge what a green run tells you, and where to add tests.

{% hint style="info" %}
**Note:** The suite lives in the [`e2e-tests/`](https://github.com/digitnxt/digit3/tree/master/e2e-tests) folder. The detailed, generated matrix is in `e2e-tests/docs/coverage.md` and `e2e-tests/docs/test-plan.md`; the result of a full run is in `e2e-tests/docs/sample-report.md`.
{% endhint %}

### Scope

<table><thead><tr><th width="477.546875">In scope</th><th>Not in scope</th></tr></thead><tbody><tr><td>The <code>/v3</code> header-based routes of the 17 services in the end-to-end (e2e) stack (the 16 catalogue services plus notify)</td><td>The <code>/v3/canonical/*</code> routes</td></tr><tr><td>Cross-service flows (<code>flows/</code>, <code>@flow</code>)</td><td>cdc-audit</td></tr><tr><td>The application programming interface (API) gateway (Kong) JSON Web Token (JWT) and role-based access control (RBAC) chain (<code>@security</code>)</td><td>Provider integrations that cannot be mocked (see Not yet covered)</td></tr></tbody></table>

## Scenario Types

Each endpoint is tested against the applicable scenario types:

| Type                 | What it checks                                                                                 |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Happy path           | Response shape via schema matchers, exact business values, and a read-back of the stored state |
| Validation           | One Scenario Outline row per validation rule, asserting exact status and error code            |
| Headers              | Missing or blank `X-Tenant-ID` or `X-User-ID`                                                  |
| Authorisation        | 401 and 403, where the service or gateway enforces them                                        |
| Prerequisite missing | Required configuration absent, tested against the unconfigured "bare" tenant                   |
| Duplicate / conflict | Duplicate creates and conflicting updates                                                      |
| Not found            | Unknown identifiers                                                                            |
| State                | Invalid state transitions                                                                      |
| Boundary values      | Minimum and maximum lengths, counts and ranges                                                 |
| Idempotency          | Repeated calls and replays                                                                     |
| Downstream effect    | The side effect verified in another service or store                                           |
| Tenant schema        | Behaviour when a tenant's schema is not provisioned (schema-per-tenant mode)                   |

### Coverage By Service

"Scenarios" counts each scenario once, including each Scenario Outline once. "Test cases" counts each Outline row separately, as executed in a full ordered run. Including setup, the flows and the security suite, a full run executes 1,156 test cases.

| Service         | Tag               | Scenarios | Test cases | Main areas covered                                                                                                                                                                                                                                       |
| --------------- | ----------------- | --------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Account         | `@account`        | 25        | 47         | Tenant create, search, update (activate and deactivate, with Keycloak realm checks) and delete; platform-token and SUPERADMIN gate; tenant configuration create, read, update and delete (CRUD) and conflicts                                            |
| Apportion       | `@apportion`      | 22        | 29         | Apportioning bills and demands across tax heads in order; validation; missing tax heads                                                                                                                                                                  |
| Billing         | `@billing`        | 100       | 162        | Business services and tax heads; demands (create, update, patch, freeze, cancel); bill generation, search and cancellation, including bulk generation; payments (validate, create, search) with apportioned amounts and bill and demand status read back |
| Boundary        | `@boundary`       | 55        | 93         | Boundaries (create, search, update, geo search); hierarchies and relationships                                                                                                                                                                           |
| Employee        | `@employee`       | 31        | 57         | Employee CRUD, jurisdictions, deactivate and reactivate                                                                                                                                                                                                  |
| File store      | `@filestore`      | 50        | 79         | Document categories; multipart upload; upload uniform resource locator (URL), upload to object storage and confirm; download URLs; search and delete                                                                                                     |
| ID generation   | `@idgen`          | 32        | 53         | Template grammar, versions, search and delete; single and bulk generation; sequence, padding, random and date-scoped behaviour                                                                                                                           |
| Individual      | `@individual`     | 31        | 62         | Individual configuration; individual CRUD with identifiers (IDs) from idgen, soft delete, search filters and paging, existence checks, tenant scoping                                                                                                    |
| Localisation    | `@localization`   | 29        | 43         | Message CRUD, upsert, missing-message lookup and cache behaviour                                                                                                                                                                                         |
| Notify          | `@notify`         | 33        | 48         | Providers, provider mappings and notification configs; per-channel dispatch by SMS to the mock; payload bindings; locale fallback; disabled channels                                                                                                     |
| OTP             | `@otp`            | 49        | 103        | One-time password (OTP) configuration CRUD; generate, deliver by SMS (through notify to the mock), verify, resend, invalidate; attempt limits and rate limits                                                                                            |
| Payment gateway | `@pgservice`      | 24        | 43         | Gateway search; transaction create and callback update for Axis and Paytm against the mock, settling billing payments; failure and replay handling                                                                                                       |
| Registry        | `@registry`       | 50        | 72         | Schema CRUD and versions; data CRUD, search and history; ID generation of `registryId`; Vault-signed audit and `_verify`; schema webhook callbacks; tenant isolation                                                                                     |
| Template config | `@templateconfig` | 23        | 37         | Template configuration CRUD and rendering with an API mapping to the mock                                                                                                                                                                                |
| URL shortener   | `@urlshortener`   | 22        | 36         | Configuration, short URL creation and redirect                                                                                                                                                                                                           |
| Workflow        | `@workflow`       | 65        | 123        | Process definitions and granular process, state, action and escalation CRUD; transitions with role and assignee checks; system transitions; transition search, count and inbox; service level agreement (SLA) escalation (`@slow`)                       |

Setup itself is one `@bootstrap` scenario that configures every service in dependency order and provisions the run tenant's schema in every service through `POST <context>/internal/migrate`.

### Cross-service Flows

One dedicated flow feature runs under `flows/` (`@flow`, 12 scenarios and about 50 test cases):

<table><thead><tr><th width="204.8671875">Flow</th><th>What it verifies</th></tr></thead><tbody><tr><td>Workflow lifecycle (<code>flows/workflow-lifecycle.feature</code>)</td><td>An application moves DRAFT to REVIEW to DECIDE to APPROVED or REJECTED with full transition history; send-back and resubmission; actions offered per role; every invalid action per state; role and assignee enforcement; stale-state and replay rejection; two concurrent decisions where exactly one wins; the system transition driving the whole lifecycle</td></tr></tbody></table>

Several other cross-service paths are verified inside the service suites:

<table><thead><tr><th width="420.5390625">Path</th><th>Where</th></tr></thead><tbody><tr><td>Online payment: pg-service transaction, mock gateway callback, billing payment recorded, bill and demand PAID</td><td><code>services/pgservice/transaction-positive.feature</code></td></tr><tr><td>OTP delivery: otp to notify to the SMS mock, then verify</td><td><code>services/otp/otp-positive.feature</code></td></tr><tr><td>Registry IDs from idgen, Vault-signed audit, webhook callbacks</td><td><code>services/registry/integration.feature</code></td></tr><tr><td>Tenant lifecycle reflected in the Keycloak realm (deactivate, reactivate, delete)</td><td><code>services/account/tenants-positive.feature</code></td></tr></tbody></table>

### Gateway Security

The `@security` suite (`security/gateway-auth.feature`, 11 scenarios and about 18 test cases) runs through Kong with the production route and plugin chain applied by `kong-setup`:

| Check                                                                       | Expected result                                                                     |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| No token, malformed token, tampered signature, unsigned (`alg: none`) token | Rejected at the gateway                                                             |
| Valid tenant token                                                          | Reaches the service; the tenant comes from the token, not from a client-sent header |
| Token from one tenant used on another tenant's data                         | The other tenant's data is not reachable                                            |
| User without the required role on an admin write                            | Refused by the RBAC check                                                           |
| Logout                                                                      | Every token of the session is revoked                                               |
| Unprotected routes                                                          | Reachable without a token                                                           |
| Tenant configuration across tenants without a token                         | Not readable                                                                        |
| Public process-definition read                                              | Readable without a token, only by its exact GET path                                |

### Run Modes

The suite runs in two schema modes:

* **Schema-per-tenant** (`SCHEMA_SEPARATION=true`, the default). In the current stack, boundary and registry run on shared tables in this mode because their images do not support per-tenant schemas.
* **Shared tables** (`SCHEMA_SEPARATION=false`). The sample continuous integration (CI) workflow repeats the whole suite in this mode.

### Not Yet Covered

<table><thead><tr><th width="304.89453125">Area</th><th>Reason</th></tr></thead><tbody><tr><td><code>/v3/canonical/*</code> routes</td><td>Out of scope for this suite</td></tr><tr><td>cdc-audit</td><td>Out of scope for this suite; the stack keeps a <code>cdc</code> Compose profile</td></tr><tr><td>PayU, PhonePe, and Stripe without a key</td><td>Provider hosts or Hypertext Transfer Protocol Secure (HTTPS) settings are hard-coded, so they cannot be pointed at a mock. Stripe tests (<code>@external</code>) run only when <code>STRIPE_SECRET_KEY</code> is set.</td></tr><tr><td>Notify email (Gmail) and WhatsApp (Twilio) channels</td><td>Provider hosts are hard-coded</td></tr><tr><td>pg-service reconciliation jobs</td><td>They run on 15-minute and 12-hour schedules, which is impractical in a test run</td></tr><tr><td>Faults in dependencies (Keycloak, apportion or Redis unavailable; dead-letter paths)</td><td>Needs container fault injection, for example a Testcontainers or Toxiproxy harness</td></tr><tr><td>Vault personally identifiable information (PII) encryption in individual and otp</td><td>Needs Vault AppRole setup in the stack</td></tr><tr><td>Multi-instance cache divergence (localization)</td><td>The stack runs a single instance of each service</td></tr><tr><td>Registry asynchronous persistence mode</td><td>Needs a separate Compose override</td></tr><tr><td>Pub/sub event payloads and Redis cache internals</td><td>Not observable through the Hypertext Transfer Protocol (HTTP) APIs alone</td></tr><tr><td>Workflow parallel and join states</td><td>Not yet implemented in the suite</td></tr><tr><td>Races that cannot be reproduced over HTTP</td><td>For example concurrent document-category updates</td></tr><tr><td>Cases that need extra configuration on the bare tenant, or mutation of shared fixtures</td><td>Require a dedicated tenant</td></tr></tbody></table>
