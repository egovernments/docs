# License & Permits Key Flows

## Overview

This page walks through the main License & Permits (LnP) flows with their sequence and integration diagrams. It is for developers and architects who need to understand exactly which components take part in each step and where the transaction and recovery boundaries are.

In the sequence diagrams, solid arrows are requests or events and dashed arrows are responses. Conditional steps are noted in the shaded bands.

## Requirement

The LnP flows need the following in place:

* A tenant created through the platform Account service. LnP onboards an existing tenant; it does not create accounts itself.
* Tenant onboarding, an operator task that precedes any citizen use.
* Service types, forms, workflows, fees, and document and credential templates, configured before citizens apply.
* A real payment-provider configuration for the tenant.
* The LnP overlay, for Billing to publish the `PAYMENT_CREATE` event that advances the workflow after payment.

## Objectives

* Show which components take part in each step of each flow.
* Show where the transaction and recovery boundaries are.
* Show which service owns each piece of configuration and data.

## Design & Configuration

### 1. Tenant onboarding

Onboarding prepares a tenant for licensing. It is an operator task that precedes any citizen use, and it has two parts: identity and schemas, then platform configuration.

**Identity prerequisite and schemas**

<figure><img src="../../.gitbook/assets/image (820).png" alt=""><figcaption></figcaption></figure>

**1. Create the tenant on the platform**

The operator creates the tenant through the platform Account service. This creates the tenant record, its Keycloak realm and the first administrator. LnP does not create accounts itself.

**2. Authenticate as the tenant administrator**

The operator signs in to the tenant's realm and obtains a bearer token.

**3. Call the onboarding endpoint**

`POST /license/onboarding/_onboard-tenant` with the bearer token. The backend forwards the caller's token downstream.

**4. Validate and prepare identity**

The backend looks up the existing tenant in Account, writes LnP's account configuration keys, and configures realm flows, clients and roles in Keycloak.

**5. Create schemas**

The backend ensures the tenant's PostgreSQL schema exists, then runs five migration tasks concurrently: its own migrations in-process, and `_inflate` calls to Schema Registry, Calculator, Portable Document Format (PDF) and Credential.

A missing account, a failure to create the tenant schema, or a failure of the backend's own migrations aborts the run. Realm, config and sibling failures are reported as per-step outcomes. Completed remote writes are not rolled back.

**Platform configuration and readiness**

<figure><img src="../../.gitbook/assets/image (821).png" alt=""><figcaption></figcaption></figure>

After the schema tasks, onboarding registers in turn: Master Data Management Service (MDMS) theme schema and data; portal translations in Localisation; the tenant in the Credential service; Individual validation configuration; institution schemas, the registry identifier (ID) template and institution-type seed records in Registry; the `bankAccount` registry schema and seed record used by payment configuration (the platform's Payment Gateway service looks up `bank-account` by default, so the codes must be aligned before the `AXIS` gateway is used); File Store document categories; ID Generation numbering templates; and one-time password (OTP) configuration.

The response contains the tenant ID and a per-step outcome map. **Inspect every outcome**: a Hypertext Transfer Protocol (HTTP) success does not prove every step succeeded. Repair failed steps and re-run.

{% hint style="info" %}
**Note:** Onboarding does not provision employees, and it does not make every licence type ready. Service types, forms, workflows, fees and document and credential templates are configured separately before citizens apply. A real payment-provider configuration must also be supplied for the tenant.
{% endhint %}

<figure><img src="../../.gitbook/assets/image (822).png" alt=""><figcaption></figcaption></figure>

### 2. Employee provisioning

Employee administration runs whenever staff join or change. An authorised tenant administrator calls `POST /license/tenants/{tenantId}/_provision-employees` with identity attributes, requested realm roles, employment data and optional jurisdictions.

<figure><img src="../../.gitbook/assets/image (823).png" alt=""><figcaption></figcaption></figure>

* Duplicate email or mobile values within one batch fail validation before anything is created.
* Each employee is processed independently: resolve the `EMPLOYEE` role plus requested roles (an unknown role fails that employee before any user is created); create or find the Keycloak user by email; assign roles; create or find the Individual (by Keycloak user ID, then mobile); create or update the Employee; assign optional jurisdictions.
* The caller chooses email or mobile number as the Keycloak username; both are mandatory.
* On a downstream failure, the backend compensates only what it created in this run, in reverse order (new Individual, then new Keycloak user). Pre-existing users and people are kept.
* The response reports `CREATED`, `UPDATED` or `FAILED` per employee. A jurisdiction failure is non-fatal.

Provisioning a staff record does not grant every business action: access combines the Keycloak identity and roles with service authorisation and the workflow actions allowed for each application.

### 3. Admin configuration

Configuration is driven from the admin portal. Each browser client calls the service that owns that configuration directly, through the gateway, without a License backend hop.

<figure><img src="../../.gitbook/assets/image (824).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (825).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="465.75390625">Configuration</th><th>Owning service</th></tr></thead><tbody><tr><td>Form, checklist and channel user interface (UI) schemas</td><td>Schema Registry</td></tr><tr><td>Process definition, states and actions</td><td>Workflow</td></tr><tr><td>Document templates and previews</td><td>PDF</td></tr><tr><td>Fee calculation rules</td><td>Calculator</td></tr><tr><td>Business services and tax heads</td><td>Billing</td></tr><tr><td>Credential types</td><td>Credential</td></tr><tr><td>Type catalogue, categories, deployments</td><td>License backend</td></tr></tbody></table>

Calculator decides fee line items; Billing owns demands, bills and payments. The same type code links configuration across services, but a shared identifier does not imply that every service talks to every other. When a type is created, the backend can also copy master-tenant configuration through its own clients and provision the type's portal menus in MDMS.

### 4. Citizen end-to-end journey

The citizen journey runs in nine stages. Each type's configured workflow determines the actual order of payment and review; the illustrated path places payment before approval. Submission OTP, fees, corrections and signed credentials are conditional.

<figure><img src="../../.gitbook/assets/image (826).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="209.42578125">Stage</th><th>What happens</th></tr></thead><tbody><tr><td>1. Authentication and profile</td><td>The portal signs the citizen in through Keycloak; loads tenant settings (Account), theme (MDMS) and translations (Localisation); resolves or creates the citizen's Individual record.</td></tr><tr><td>2. Service selection and parties</td><td>The portal lists active types from the backend and loads the type's JavaScript Object Notation (JSON) Schema and UI layout from the Schema Registry. Applicants and personal holders are Individual records; institutions are Registry records referencing a representative Individual.</td></tr><tr><td>3. Geography, evidence and drafts</td><td>The portal reads the boundary hierarchy, uploads documents to File Store against the type's document categories, and can save drafts in the backend.</td></tr><tr><td>4. Submission and verification</td><td>The backend validates ownership, parties, geography, documents and the pinned schema (see section 5), takes an application number from ID Generation, and either sets <code>PENDING_VERIFICATION</code> and sends a submission OTP or starts the workflow.</td></tr><tr><td>5. Workflow and bill</td><td>The backend starts the workflow and stores the application. Reaching the payment state triggers fee confirmation and bill creation (see section 6).</td></tr><tr><td>6. Payment</td><td>The citizen pays online; a Kafka payment event from Billing advances the workflow, where Billing publishes that event (see section 7).</td></tr><tr><td>7. Staff review and corrections</td><td>Employees review the application and evidence, optionally against a configured checklist, and submit actions through the backend. A send-back lets the citizen upload corrections and submit <code>RESUBMIT</code>.</td></tr><tr><td>8. Issuance</td><td>At the success state the backend allocates the certificate number, issues the credential and generates the PDF (see sections 8 and 9).</td></tr><tr><td>9. Tracking and validation</td><td>The citizen tracks status and history, downloads the PDF by its File Store ID, and anyone can validate the credential offline.</td></tr></tbody></table>

{% hint style="info" %}
**Note:** The form-level phone check (stage 2) and the application-level submission OTP (stage 4) are different controls. Only the backend's submission OTP gates the workflow; a phone check in the browser does not satisfy it.
{% endhint %}

#### 5. Backend validation

<figure><img src="../../.gitbook/assets/image (827).png" alt=""><figcaption></figcaption></figure>

Before any workflow side effect, the backend:

1. resolves the caller's own Individual identity (ownership guard);
2. checks applicant and personal-holder identifiers in Individual, and institution holders in Registry;
3. verifies the selected boundary code and level through Boundary, and **rebuilds the ancestor path server-side** instead of trusting a submitted path;
4. checks document categories and that the referenced files exist in File Store;
5. validates the submitted data against the **pinned** schema version from Schema Registry; and
6. stores role snapshots of the verified parties with the application.

Browser validation and backend validation complement each other; the browser form is never the enforcement boundary.

#### 6. Workflow and fees

<figure><img src="../../.gitbook/assets/image (828).png" alt=""><figcaption></figcaption></figure>

* The backend's workflow orchestrator reads definitions and executes transitions in Workflow. Officer actions are submitted to the backend, never directly to Workflow; portals call Workflow directly only for reads (definitions, history, counts).
* When an application lands in the configured payment state, a payment confirmation hook calls Calculator's confirm endpoint. Calculator creates the demand and generates the bill in Billing.
* If confirmation fails, the application is left in `PAYMENT_SETUP_PENDING`. `POST .../_retry-payment-setup` resumes it once the cause (for example, a missing tax head in Billing) is fixed.
* A later local or remote failure does not roll back a committed Workflow transition.

#### 7. Payment and the PAYMENT\_CREATE event

Payment completion reaches LnP asynchronously. The browser handles the payment journey; the workflow advances only when Billing publishes the payment event.

<figure><img src="../../.gitbook/assets/design-reference-architecture-lnp-key-flows-10.png" alt=""><figcaption></figcaption></figure>

How the License backend handles the event:

<table><thead><tr><th width="150.28125">Step</th><th>Behaviour</th></tr></thead><tbody><tr><td>Subscription</td><td>Consumes <code>billing-create-payment</code> (the topic name is configurable); the payload is a <code>PAYMENT_CREATE</code> envelope with the payment under <code>data</code>.</td></tr><tr><td>Matching</td><td>Looks up the application by each payment detail's bill <code>consumerCode</code>. If more than one application matches, the <code>businessServiceCode</code> breaks the tie; an unresolvable ambiguity is a hard failure.</td></tr><tr><td>Transition</td><td>Runs <code>PAY_LICENSE_FEE</code> through Workflow's system transition endpoint, which needs no user token, with <code>currentState=PENDING_PAYMENT</code> as a compare-and-swap precondition.</td></tr><tr><td>Duplicates</td><td>A <code>409 CONFLICT</code> caused by the workflow-state precondition means the transition was already applied (for example a redelivered event) and is treated as success. Any other conflict propagates as a failure.</td></tr><tr><td>Receipt</td><td>Stores Billing's receipt PDF as a <code>PAYMENT_RECEIPT</code> document on the application. This step is non-fatal: the fee is already recorded.</td></tr><tr><td>Failure</td><td>Any other error is retried by the messaging library with exponential backoff (three retries), then dead-lettered to <code>error-details-indexer-topic</code>.</td></tr><tr><td>Payment status</td><td><code>DEPOSITED</code>, <code>RECONCILED</code> and <code>NEW</code> (used for cash recorded at the counter) drive the transition. <code>CANCELLED</code> and <code>DISHONOURED</code> are logged and do not transition the workflow. A payment whose <code>consumerCode</code> matches no application is skipped.</td></tr></tbody></table>

The same event drives the workflow when a counter employee records a cash payment in the employee portal. On success, the application moves from pending payment to pending issuance.

{% hint style="info" %}
**Note:** Billing publishes `PAYMENT_CREATE` on `billing-create-payment`, with the receipt `fileStoreId`, only with the LnP overlay; Billing in the standard DIGIT 3.0 installation does not publish it. Where the event is not published, submit the `PAY_LICENSE_FEE` transition manually after payment.
{% endhint %}

#### 8. Credential issuance

<figure><img src="../../.gitbook/assets/image (829).png" alt=""><figcaption></figcaption></figure>

At the configured success state, the backend stamps the certificate number and validity and calls the Credential service over Representational State Transfer (REST). The Credential service onboards the issuer if needed and has walt.id signs the JSON Web Token (JWT) with keys held in Vault Transit. The Credential service stores the JWT in its own data, addressed by tenant, type code and application number.

<table><thead><tr><th width="271.0390625">Outcome</th><th>Effect</th></tr></thead><tbody><tr><td>Credential issued</td><td>PDF generation continues with the credential's quick response (QR) code data.</td></tr><tr><td>Credential service answers <code>404</code></td><td>Interpreted as <code>NOT_EXPECTED</code>: the type issues no credential, and the PDF is generated without one.</td></tr><tr><td>Expected credential fails</td><td>PDF generation is skipped and the application is left in <code>ISSUED_DOCUMENT_PENDING</code>.</td></tr></tbody></table>

Suspend, revoke, and reinstate always call the Credential service; their errors propagate and roll back the local status change.

#### 9. PDF generation and offline validation

<figure><img src="../../.gitbook/assets/image (830).png" alt=""><figcaption></figcaption></figure>

* The backend calls the PDF service synchronously. PDF renders the stored template with Handlebars and Playwright, includes the credential QR data when present, reads labels from Localisation, and uploads the bytes to File Store, returning the File Store reference. The backend stores that reference on the application.
* The application becomes `APPROVED` only when the document and any expected credential are ready. Otherwise, it stays in `ISSUED_DOCUMENT_PENDING` recoverable with `POST .../_regenerate-documents`.
* The validator portal reads the credential from a QR code or pasted JWT, extracts the `did:jwk` key, verifies the Ed25519 signature with Web Crypto and checks the validity dates, all in the browser. It does not check revocation or issuer authorisation.

### Outcomes

* Tenant onboarding returns the tenant identifier and a per-step outcome map. Repair failed steps and re-run.
* Employee provisioning reports `CREATED`, `UPDATED` or `FAILED` for each employee.
* An application becomes `APPROVED` only when its document and any expected credential are ready.
* Failed steps leave the application in a recovery state with a retry endpoint: `PAYMENT_SETUP_PENDING` with `_retry-payment-setup`, and `ISSUED_DOCUMENT_PENDING` with `_regenerate-documents`.
* Anyone can validate an issued credential offline in the validator portal.

### Additional Details

#### Event integration

<figure><img src="../../.gitbook/assets/image (831).png" alt=""><figcaption></figcaption></figure>

| Topic                                                             | Producer           | Consumer           | Notes                                                                                    |
| ----------------------------------------------------------------- | ------------------ | ------------------ | ---------------------------------------------------------------------------------------- |
| `billing-create-payment`                                          | Billing            | License backend    | `PAYMENT_CREATE`; drives `PAY_LICENSE_FEE`                                               |
| `certificate-lifecycle-events`                                    | License backend    | External consumers | Lifecycle notifications; best-effort, published before the local commit                  |
| `digit.credential.issue.request`                                  | Any producer       | Credential service | Asynchronous issuance; tenant taken from message context, no bearer token                |
| `digit.credential.issued`                                         | Credential service | Any consumer       | Confirmed-delivery publish; the JWT is excluded; a replay can carry a null credential ID |
| `egov.pdf.generation.request`                                     | Any producer       | PDF service        | Asynchronous generation; tenant, token and locale carried in `requestMetadata`           |
| `egov.pdf.generation.complete`, `egov.pdf.generation.request.dlq` | PDF service        | Any consumer       | Completion or dead-letter; publish failures are logged                                   |
| `error-details-indexer-topic`                                     | Messaging library  | Error pipeline     | Dead-letter sink after consumer retries                                                  |

The License backend issues credentials and PDFs over REST; it does not publish to the credential or PDF request topics. The credential and PDF event contracts carry tenant and authentication context differently and are not interchangeable.

#### UI composition

<figure><img src="../../.gitbook/assets/image (832).png" alt=""><figcaption></figcaption></figure>

The four portals share providers, the schema-driven application wizard and UI primitives through workspace packages, while each keeps its own Redux store, routing and authentication. Forms are rendered from the JSON Schema and UI layout in Schema Registry and validated in the browser before submission; the backend then validates authoritatively against the same pinned schema. See [Solution Architecture](../architecture/solution-architecture.md) for the package breakdown.

## Related Pages

* License & Permits: Platform Integration
* Worked Example: License & Permits
