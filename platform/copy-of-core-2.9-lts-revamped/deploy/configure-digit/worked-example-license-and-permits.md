---
description: >-
  How the License & Permits reference implementation configures DIGIT 3.0 for
  its use case, as a pattern you can copy for your own service.
---

# Worked Example: License & Permits

## Overview

This page shows how License & Permits (LnP), the DIGIT 3.0 reference implementation, configures the platform: how it onboards a tenant, what it provisions in each platform service, and what each licence or permit type needs on top. Use it as a concrete pattern when you plan the configuration for your own business service.

LnP follows the platform's integration pattern: a **domain user interface (UI)** calls a **domain backend** (`certificate-service`, served at `/license`), which validates and orchestrates business operations and calls only the platform services it needs. Licences, permits, certificates, registrations and no-objection certificates (NOCs) are all modelled as configurable **certificate types**; a type's code selects its form, category tree, geography, workflow, fee rules, PDF template and credential type.

LnP adds its own services (the license backend, Schema Registry, Calculator, PDF and verifiable credential (VC) services) and the platform's Master Data Management Service (MDMS) v2, on top of the standard DIGIT 3.0 services. Its architecture is described in Reference Architecture; its deployment as an overlay on an installed platform is described in Deploy License & Permits. The source is the [license-certificate repository](https://github.com/digitnxt/license-certificate).

The configuration happens in four layers:

## Pre-requisites

* DIGIT 3.0 is installed, and the LnP overlay is deployed. See Deploy License & Permits.
* `DIGIT_URL` points at the gateway, and `TOKEN` holds the tenant administrator's token. See Mint an access token.

## Use Cases

* Onboard a tenant into LnP and provision every platform service it needs.
* Provision officers with their roles and jurisdictions in batches.
* Add a licence or permit type with its workflow, fees, numbering, menus and notifications.
* Plan the configuration of your own business service by following the same pattern.

## Steps

#### 1. Create the tenant with the account service

LnP does not create tenants itself. The account, its Keycloak realm and the first administrator must exist before LnP onboarding runs, exactly as described in Tenant Onboarding.

The overlay's phase script (`09-lnp.sh`, available only with the LnP overlay) creates a **master tenant** with the installer's seed script:

```bash
./07-seed.sh "BASETENANT" <admin-email>
```

The tenant name and code are both `BASETENANT`, because the LnP UIs look the tenant up by name and LnP's master catalogue expects a schema of that name. The administrator password is printed once, as with any `07-seed.sh` run. Store it securely; re-running the overlay requires it.

Everything `07-seed.sh` seeds is therefore in place: one-time password (OTP) configuration for `login` and `registration`, identifier (ID) generation templates `individual`, `registryId`, `BillNumber`, `ReceiptNumber` and `TxnID`, and the `sms-otp-login` notification template.

#### 2. Onboard the tenant into LnP

With the tenant administrator's token, call the LnP onboarding endpoint. It provisions everything an LnP tenant needs across the platform, using that token for every downstream call.

```bash
curl -s -X POST "$DIGIT_URL/license/onboarding/_onboard-tenant" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: BASETENANT" \
  -H "Content-Type: application/json" \
  -d '{"selectedTheme": "teal", "languages": ["en_IN"], "selectedLanguage": "en_IN"}'
```

Every body field is optional; an empty body onboards with the defaults listed in Sample Configuration.

The response is `{"tenantId": "...", "steps": {...}}`, with one outcome per step. **Read the `steps` map rather than the HTTP status**: only a missing account (`account-tenant`) or a failure to create the tenant schema or run the backend's own migrations (`certificate-inflate`) aborts the call; the other steps report `CREATED`, `UPDATED`, `ALREADY_EXISTS` or `FAILED: <reason>` and onboarding continues. Most steps are create-or-update, so a re-run repairs failed steps.

**What onboarding provisions in each platform service**

| Step                                                                                                           | Platform service     | What is provisioned                                                                                                                                                        | On failure     |
| -------------------------------------------------------------------------------------------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| `account-tenant`                                                                                               | Account              | Looks up the existing tenant and writes the tenant reference manifest (theme, languages, localisation module names, theme schema code) to the tenant's configuration store | Aborts (`502`) |
| `keycloak-login-config`                                                                                        | Account              | Login settings in the configuration store                                                                                                                                  | Reported       |
| `keycloak-realm-config`                                                                                        | Keycloak             | Login theme, authentication flows, the employee, citizen and admin clients, default-role composites                                                                        | Reported       |
| `certificate-inflate`                                                                                          | LnP backend          | Ensures the tenant schema exists and runs the backend's own migrations                                                                                                     | Aborts (`502`) |
| `vc-inflate`, `schema-registry-inflate`, `pdf-inflate`, `calculator-inflate`                                   | LnP sibling services | Each service's tenant schema, through its `_inflate` endpoint, run concurrently                                                                                            | Reported       |
| `mdms-theme-schema`, `mdms-theme-data`                                                                         | MDMS v2              | The theme schema and the five bundled themes                                                                                                                               | Reported       |
| `localisation`                                                                                                 | Localization         | Message packs for the admin, citizen, employee and validator portals, in tenant-prefixed modules                                                                           | Reported       |
| `vc-tenant`                                                                                                    | VC                   | Credential issuer configuration for the tenant                                                                                                                             | Reported       |
| `individual-config`                                                                                            | Individual           | Mobile number validation                                                                                                                                                   | Reported       |
| `institution-registry`, `institution-registry-data`                                                            | Registry             | Schemas `institution`, `institution-type`, `institution-subtype` and the type and subtype records (needs the `registryId` ID template)                                     | Reported       |
| `payment-gateway-registry`                                                                                     | Registry             | The `bankAccount` schema (camelCase; see the note below the table)                                                                                                         | Reported       |
| `default-document-category`, `master-document-categories`                                                      | File store           | A default personal-upload category and the union of every bundled certificate type's document catalogue                                                                    | Reported       |
| `idgen-bill-number`, `idgen-transaction-number`, `idgen-receipt-number`, `idgen-individual-id`, `idgen-txn-id` | ID generation        | `BillNumber`, `TransactionNumber`, `ReceiptNumber`, `individual` and `TxnID` templates                                                                                     | Reported       |
| `otp-config`                                                                                                   | OTP                  | `login`, `registration` and `phone-verify`, create-if-absent so the account service's own `login` and `registration` rows are not overwritten                              | Reported       |
| `employees`                                                                                                    | (none)               | Not run here; points to the employee provisioning endpoint                                                                                                                 |                |

{% hint style="info" %}
**Note:** LnP onboarding registers the Registry schema `bankAccount`, but DIGIT 3.0's Payment Gateway service looks up bank accounts in the schema named by `registry.bank.account.schema`, which defaults to `bank-account`. Only the `AXIS` gateway reads the bank account, and it is off by default. If you turn on `AXIS` for an LnP tenant, make the two codes match. See Billing & Payments.
{% endhint %}

The ID templates and OTP configuration that onboarding registers are listed in Sample Configuration.

{% hint style="info" %}
**Note:** Onboarding a tenant does not make its services ready. Licence and permit types, forms, geography, workflows, fees and document or credential templates are configured separately, and only enabled, configured types should be offered to citizens.
{% endhint %}

#### 3. Provision employees

Employees are provisioned by a separate, repeatable endpoint, because staff join and change over time:

```bash
curl -s -X POST "$DIGIT_URL/license/tenants/BASETENANT/_provision-employees" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: BASETENANT" \
  -H "Content-Type: application/json" -d @employees.json
```

For each employee, independently, the backend:

1. Resolves the baseline `EMPLOYEE` realm role and every requested role in Keycloak; an unknown role fails that employee before any user is created.
2. Creates or finds the Keycloak user by email and assigns the roles. The caller chooses whether the username is the email or the mobile number; both are mandatory.
3. Creates or finds the individual by Keycloak user ID first and then by mobile number.
4. Creates or updates the employee record with both identifiers, then assigns optional jurisdictions.

Each employee is reported as `CREATED`, `UPDATED` or `FAILED`, and one failure does not stop the batch. On a failure, the backend deletes only what it created in that run (the new individual, then the new Keycloak user). Duplicate emails or mobile numbers within one batch fail validation before anything is provisioned.

LnP's realm already carries the officer roles its workflows use: `document_verifier`, `field_inspector`, `approver` and `counter_employee`. See Users, Roles & Access.

#### 4. Configure each certificate type

The **certificate type code** is the key that joins a type's configuration across services:

| Concept                                  | Where it lives                                         | Key                                                           |
| ---------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| Workflow process                         | Workflow service                                       | Process `code` = certificate type code                        |
| Fee rules                                | Calculator                                             | Module = certificate type code                                |
| Billing business service                 | Billing                                                | Business service `code` = certificate type code               |
| Application and certificate numbers      | ID generation                                          | Template codes stored in the type's `idFormatConfig`          |
| Menus and actions in the employee portal | MDMS `access.UIActions` and `access.PermissionActions` | `LC_<CODE>_MODULE`, `_REPORTS`, `_INBOX`, `_SEARCH`, `_APPLY` |
| Application form and checklists          | Schema Registry                                        | Pinned schema versions per type                               |
| Required documents                       | File store document categories                         | Category codes in the type's document catalogue               |
| Issued document                          | PDF service                                            | Template per type                                             |
| Verifiable credential                    | VC service                                             | Credential type per type                                      |

Configuration is driven from the LnP admin portal: it writes forms and checklists to Schema Registry, process definitions to Workflow, templates to PDF, fee rules to Calculator, business services and tax heads to Billing, and credential types to VC. The backend can also copy a type's configuration from the master tenant.

**ID generation**

Each type names two ID templates in `idFormatConfig`: `applicationIdTemplateCode` and `certificateIdTemplateCode` (with `sameCertificateNoAsApplicationNo` to reuse the application number). When a type is created through the LnP admin application programming interface (API), the backend registers both templates with ID generation itself, using the admin's patterns or, when none are given, `<CODE>-APP-{SEQ}` and `<CODE>-CERT-{SEQ}`.

{% hint style="info" %}
**Warning:** A type that reaches the database any other way (for example by Structured Query Language (SQL) import) has no templates registered. Applications then fail with `idgen rejected … template '<template-code>'`. Create both templates for every such type. See ID Generation.
{% endhint %}

**Workflow**

The workflow's process code is the certificate type code. In the standard DIGIT 3.0 installation, the workflow service takes a **flat** process definition with state **codes**: `code`, `name`, … and `states[{code, name, type, actions[{code, label, nextState, roles}]}]`. Definitions exported from other environments in the nested `{process, states}` shape with state IDs are rejected with `Invalid input data` and must be transformed first. See Workflow.

LnP's backend submits officer actions; when an application lands in the configured payment state, the backend asks Calculator to confirm fees, and Calculator creates the demand and generates the bill in Billing. If that fails, the application sits in `PAYMENT_SETUP_PENDING` until `POST /license/certificate-types/{code}/certificates/{id}/_retry-payment-setup` succeeds.

**Fees and tax heads**

**1. Create the billing business service**

Its code must equal the certificate type code, and it must be active. See Billing & Payments.

**2. Author the calculator rules**

When rules are saved, Calculator creates a billing tax head for every billable component that does not yet have one, allocating free `order` values. It refuses with `BusinessService.NotFound` if the business service does not exist or is inactive.

**3. Check every referenced tax head exists**

Rules imported without going through Calculator do not create tax heads. A missing one surfaces at payment setup as `Billing.Rejected … UNKNOWN_TAX_HEAD`.

Online payment uses the payment gateway service (Stripe in test mode in the reference deployment). Billing images that include the payment-created event publish `PAYMENT_CREATE` on topic `billing-create-payment` with the receipt's file store ID; the LnP backend consumes it, runs the payment workflow action itself and attaches the receipt. Billing images with this event are available only with the LnP overlay. With the Billing images of the standard DIGIT 3.0 installation, trigger the payment action manually after payment.

**Menus and UI actions**

The employee portal decides what to show from MDMS records in `access.UIActions` and `access.PermissionActions`. When a type is created through the admin API, the backend derives and writes its five menu entries (`LC_<CODE>_MODULE`, `LC_<CODE>_REPORTS`, `LC_<CODE>_INBOX`, `LC_<CODE>_SEARCH`, `LC_<CODE>_APPLY`) plus the shared `LC_ROOT_MODULE` and `LC_HOME` if missing. A type imported another way gets no menu and is invisible in the employee portal even though it works.

The `access.*` MDMS schemas must exist before menu records are written; otherwise the write fails with `SCHEMA_DEFINITION_NOT_FOUND_ERR`. See Master Data & Registry Schemas.

**Notification templates**

<table><thead><tr><th width="168.72265625">Template</th><th>Used for</th></tr></thead><tbody><tr><td><code>sms-otp-login</code></td><td>Login OTPs (seeded by <code>07-seed.sh</code>)</td></tr><tr><td><code>sms-otp-generic</code></td><td>Every OTP purpose without a dedicated template, including <code>registration</code>, <code>phone-verify</code> and the purpose LnP uses when an application is submitted. <strong>Not</strong> seeded by <code>07-seed.sh</code>; create it.</td></tr></tbody></table>

For delivery in India, both templates must carry the text registered with the short message service (SMS) operator under the Distributed Ledger Technology (DLT) rules, character for character. Because the OTP service always requests version `v1`, changing a template means deleting every version and creating it again. See Notifications & Templates.

LnP publishes application lifecycle events to Kafka (`certificate-lifecycle-events`). LnP does not send these events to citizens as notifications at transition time.

## Sample Configuration

The `_onboard-tenant` request body in step 2 is a sample. Every body field is optional; an empty body onboards with these defaults:

| Field              | Default                                               | Purpose                                                                                       |
| ------------------ | ----------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `account`          | Organisation name = tenant code                       | Tenant metadata written to the account service's configuration store                          |
| `selectedTheme`    | `teal`                                                | One of five bundled MDMS themes                                                               |
| `languages`        | Every bundled locale                                  | Locales whose portal message packs are loaded into Localization                               |
| `selectedLanguage` | First of `languages`                                  | Must be one of `languages`                                                                    |
| `vc`               | `{"provider": "WALT", "algorithm": "EdDSA"}`          | Verifiable credential tenant configuration                                                    |
| `mobileRegex`      | Bundled pattern (Indian 10-digit with optional `+91`) | Registered as the individual service's mobile validation and mirrored to tenant configuration |

The ID templates LnP bundles:

| Template code       | Pattern                                        | Sequence and random settings                                              |
| ------------------- | ---------------------------------------------- | ------------------------------------------------------------------------- |
| `BillNumber`        | `BILL-{DATE:yyyyMMdd}-{SEQ}`                   | Service defaults                                                          |
| `TransactionNumber` | `TXN-{DATE:yyyyMMdd}-{SEQ}-{RAND}`             | Service defaults                                                          |
| `ReceiptNumber`     | `RCPT-{DATE:yyyyMMdd}-{SEQ}`                   | Service defaults                                                          |
| `individual`        | `IND-{DATE:yyyyMMdd}-{SEQ}`                    | Service defaults                                                          |
| `TxnID`             | `{TENANTID}-PG-{DATE:yyyy-mm-dd}-{SEQ}-{RAND}` | `DAILY` scope, start 1, padding 4 with `0`; random length 2 from `A-Z0-9` |

The OTP configuration it bundles:

| Purpose        | Length | Time to live (TTL), s | Cooldown (s) | Max attempts | Lockout (s) | Generates per hour | Resends per hour |
| -------------- | ------ | --------------------- | ------------ | ------------ | ----------- | ------------------ | ---------------- |
| `login`        | 6      | 300                   | 30           | 5            | 900         | 5                  | 3                |
| `registration` | 6      | 300                   | 30           | 5            | 900         | 5                  | 3                |
| `phone-verify` | 6      | 600                   | 60           | 5            | 900         | 5                  | 3                |

### Access policies

LnP's citizen and employee portals read five resources that the stock realm template does not grant to `CITIZEN` and `EMPLOYEE`. LnP's deployment widens these permissions to the citizen and employee policies through a modified account service realm template, available only with the LnP overlay (see Deploy License & Permits). The registry permission is widened to `CITIZEN` only:

| Permission                                       | Resource                                   |
| ------------------------------------------------ | ------------------------------------------ |
| `billing-v3-bills-get`                           | `GET /billing/v3/bills`                    |
| `billing-v3-business-services-code-get`          | `GET /billing/v3/business-services/{code}` |
| `filestore-v3-document-categories-get`           | `GET /filestore/v3/document-categories`    |
| `filestore-v3-canonical-document-categories-get` | The canonical form of the same             |
| `registry-v3-code-data-registry-get`             | `GET /registry/v3/{code}/data/_registry`   |

The change belongs in the account service's realm template so every new tenant receives it; for an existing realm, add the policies in Keycloak. See Users, Roles & Access.

#### Gateway routes

LnP adds its own Kong routes on top of the platform's: `/license`, `/calculator`, `/pdf-v3`, `/schema` and `/credential` with `dynamic-jwt` and `header-enrichment`, `/mdms-v2` with the full plugin chain, a few public regular-expression routes for specific configuration paths, and two alias routes that serve the plural `/accounts` and `/individuals` paths LnP calls on the singular `/account` and `/individual` routes of the standard DIGIT 3.0 installation. Re-run the LnP Kong step whenever the platform's Kong configuration is re-applied.

### A pattern you can copy

<table><thead><tr><th width="79.83203125">#</th><th>Configuration task</th><th>LnP's approach</th><th>Your service</th></tr></thead><tbody><tr><td>1</td><td>Create tenants</td><td>Account service (<code>07-seed.sh</code> or <code>POST /account/v3/tenants</code>)</td><td>Same</td></tr><tr><td>2</td><td>Platform configuration per tenant</td><td>One idempotent onboarding endpoint in the domain backend, reporting per-step outcomes</td><td>Script it (command-line interface (CLI) or API) or build an equivalent endpoint; make every step create-or-update</td></tr><tr><td>3</td><td>ID templates</td><td>Bundled list registered at onboarding; per-type templates at type creation</td><td>Register every template your service and the platform services draw from</td></tr><tr><td>4</td><td>OTP</td><td>Bundled per-purpose configuration, create-if-absent</td><td>Configure every purpose you use, plus SMS and email templates</td></tr><tr><td>5</td><td>Staff</td><td>Separate batch endpoint with per-employee results and compensation</td><td><code>onboard-employee</code> per person, or your own batch</td></tr><tr><td>6</td><td>Per-service configuration</td><td>Keyed by one code across workflow, calculator and billing</td><td>Use one code per business service across services</td></tr><tr><td>7</td><td>UI configuration</td><td>MDMS records derived from the type code</td><td>MDMS or registry records your UI reads</td></tr><tr><td>8</td><td>Access</td><td>Widen only the permissions the portals need</td><td>Add policies or fine-grained roles; avoid giving <code>SUPERUSER</code> to end users</td></tr></tbody></table>

### Common pitfalls

| Symptom                                                                             | Cause                                                                                                                                           | Fix                                                                             |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Onboarding returns `200` but the portals misbehave                                  | Non-fatal steps failed.                                                                                                                         | Read the `steps` map, fix the cause and re-run onboarding.                      |
| `/license/*` returns `401` through Kong                                             | Token not issued through the in-cluster Keycloak uniform resource locator (URL) or not by `auth-server`.                                        | Mint with `08-token.sh`.                                                        |
| Application apply fails with `idgen rejected … template`                            | The type's application or certificate template is missing.                                                                                      | Create both templates for the type.                                             |
| Application stuck in `PAYMENT_SETUP_PENDING`; calculator reports `UNKNOWN_TAX_HEAD` | A tax head referenced by the rules does not exist for the business service.                                                                     | Create it, then call `_retry-payment-setup`.                                    |
| Workflow import fails with `Invalid input data`                                     | Nested export shape or state IDs.                                                                                                               | Submit the flat definition with state codes.                                    |
| A type is listed by the API but missing from the employee portal                    | No `LC_<CODE>_*` menu records (type not created through the admin API).                                                                         | Write the menu records for the type.                                            |
| New MDMS records do not appear in searches for up to an hour                        | The MDMS v2 image used by the overlay caches searches in Redis and creates do not invalidate the cache.                                         | Wait for the cache to expire or clear its keys after seeding.                   |
| Apply returns `502` and OTP reports `Notification.Unavailable`                      | `sms-otp-generic` missing, or the SMS provider is a placeholder.                                                                                | Create the template; configure a real provider.                                 |
| SMS reports sent but never arrives (India)                                          | Template text does not match the DLT-registered text.                                                                                           | Use the registered text exactly.                                                |
| Admin studio cannot load boundary hierarchies                                       | The page calls `GET /boundary/v3/hierarchy` without `hierarchyType`, which the boundary service in the standard DIGIT 3.0 installation rejects. | Pass `hierarchyType`; LnP's bundled types have boundary configuration disabled. |
| Citizen sees no profile or applications                                             | The citizen portal treats the Keycloak username as the mobile number.                                                                           | Register citizens with the mobile number as username.                           |

## Related Pages

* Reference Architecture
* Deploy License & Permits
* License & Permits: Platform Integration
* License & Permits
