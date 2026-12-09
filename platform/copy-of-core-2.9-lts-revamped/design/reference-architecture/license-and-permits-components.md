# License & Permits Components

## Overview

This page goes through the License & Permits (LnP) components one by one: responsibilities, interfaces and dependencies. It is a reference for developers working on LnP and for architects who want to see how responsibilities are split between a domain service and the platform.

| Component                                | Kind                    | Runtime boundary     | Owns                                                                                                 |
| ---------------------------------------- | ----------------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| License backend                          | LnP service             | `/license`           | Certificate types, categories, drafts, applications, lifecycle, onboarding, access setup, dashboards |
| Admin portal                             | LnP user interface (UI) | `/license/admin`     | Configuration journeys                                                                               |
| Citizen portal                           | LnP UI                  | `/license/citizen`   | Application journeys                                                                                 |
| Employee portal                          | LnP UI                  | `/license/employee`  | Processing journeys                                                                                  |
| Validator portal                         | LnP UI                  | `/license/validator` | Offline credential checks                                                                            |
| Schema Registry                          | LnP utility             | `/schema`            | Versioned form, checklist and UI schemas                                                             |
| Calculator                               | LnP utility             | `/calculator`        | Fee rules, estimates, fee confirmation                                                               |
| Portable Document Format (PDF) service   | LnP core capability     | `/pdf-v3`            | Document templates and rendering                                                                     |
| Credential service                       | LnP core capability     | `/credential`        | Credential types and signed credentials                                                              |
| walt.id issuer                           | Third-party             | Internal             | Issuer keys and JSON Web Token (JWT) signing                                                         |
| Master Data Management Service (MDMS) v2 | DIGIT service           | `/mdms-v2`           | Themes, access data, UI actions                                                                      |

All other dependencies are DIGIT 3.0 platform services used through their public application programming interfaces (APIs): Account, Individual, Employee, one-time password (OTP), Boundary, Registry, ID Generation, Localisation, Workflow, File Store, Billing and Payment Gateway. See Platform Integration for the full API list.

## Details

### License backend (license-certificate)

**Responsibilities.** The License backend (`certificate-service`) is the single authority for the licensing domain. It manages the certificate-type catalogue and its versioned configuration, categories, drafts and applications; validates every submission; orchestrates workflow, fees, documents and credentials; onboards tenants and provisions employees; and provisions access (menus and UI actions) and dashboards.

**Interfaces.**

<table><thead><tr><th width="173.265625">Area</th><th>Endpoints (under /license)</th></tr></thead><tbody><tr><td>Certificate types</td><td><code>POST, GET /certificate-types</code>; <code>GET, PUT, DELETE /certificate-types/{code}</code>; <code>GET /certificate-types/{code}/deployment-history</code></td></tr><tr><td>Categories</td><td><code>POST, GET /certificate-types/{code}/categories</code>; <code>POST .../categories/bulk</code>; <code>GET, PUT, DELETE .../categories/{categoryPath}</code></td></tr><tr><td>Drafts</td><td><code>POST, GET /certificate-types/{code}/drafts</code>; <code>GET, PUT, DELETE /drafts/{draftId}</code></td></tr><tr><td>Applications</td><td><code>POST /certificate-types/{code}/certificates</code> (apply); <code>GET /certificate-types/{code}/certificates/{id}</code>; <code>POST /certificate-types/{code}/certificates/{id}</code> (workflow action); <code>PUT .../{id}</code>; search endpoints; <code>GET .../certificates/citizen</code>; <code>GET /certificates/documents</code></td></tr><tr><td>Verification</td><td><code>POST /certificates/{referenceId}/_verify</code> (submission OTP)</td></tr><tr><td>Lifecycle</td><td><code>POST .../{id}/suspend</code>, <code>.../reinstate</code>, <code>.../revoke</code></td></tr><tr><td>Recovery</td><td><code>POST .../{id}/_regenerate-documents</code>; <code>POST .../{id}/_retry-payment-setup</code></td></tr><tr><td>Onboarding</td><td><code>POST /onboarding/_onboard-tenant</code>; <code>POST /tenant/_inflate</code></td></tr><tr><td>Staff</td><td><code>POST /tenants/{tenantId}/_provision-employees</code></td></tr><tr><td>Access control</td><td><code>POST /access-control/_provision-scopes-and-resources</code>, <code>_provision-roles-and-policies</code>, <code>_provision-permissions</code>, <code>_provision-ui-actions</code></td></tr><tr><td>Dashboards</td><td><code>POST /certificate-types/{code}/dashboard/_provision</code>; <code>POST .../_reprovision-dashboards</code></td></tr><tr><td>Health</td><td><code>GET /actuator/health</code></td></tr></tbody></table>

**Events.** Consumes `billing-create-payment` (`PAYMENT_CREATE`); publishes `certificate-lifecycle-events`.

**Validation integrations.** Before any workflow side effect, the backend validates the application against its pinned schema, verifies the geography, and checks party records:

<figure><img src="../../.gitbook/assets/image (817).png" alt=""><figcaption></figcaption></figure>

**Platform dependencies.** One outbound adapter per destination:

<table><thead><tr><th width="249.83984375">Adapter</th><th width="173.47265625">Destination</th><th>Used for</th></tr></thead><tbody><tr><td><code>SchemaRegistryClient</code></td><td>Schema Registry</td><td>Read, pin and register form and checklist schemas; tags and UI configuration</td></tr><tr><td><code>CalculationRuleClient</code></td><td>Calculator</td><td>Provision rules; confirm fees when the application reaches the payment state</td></tr><tr><td><code>PdfServiceClient</code></td><td>PDF</td><td>Template management and synchronous document generation</td></tr><tr><td><code>VcServiceClient</code></td><td>Credential</td><td>Credential type configuration, issuance and lifecycle</td></tr><tr><td><code>WorkflowDefinitionClient</code></td><td>Workflow</td><td>Process definitions, transitions, system transitions, bootstrap</td></tr><tr><td><code>BoundaryRelationshipClient</code></td><td>Boundary</td><td>Hierarchy and relationships for geography validation</td></tr><tr><td><code>InstitutionRegistryClient</code></td><td>Registry</td><td>Institution schemas and records; existence checks; onboarding</td></tr><tr><td><code>IndividualServiceClient</code></td><td>Individual</td><td>Party existence and ownership; employee provisioning</td></tr><tr><td><code>IdgenBootstrapClient</code></td><td>ID Generation</td><td>identifier (ID) templates; application, certificate, bill, transaction and receipt numbers</td></tr><tr><td><code>BillingBootstrapClient</code></td><td>Billing</td><td>Business service and tax-head definitions; master reads</td></tr><tr><td><code>FileStoreClient</code></td><td>File Store</td><td>Document categories; document uniform resource locator (URL) construction</td></tr><tr><td><code>AccountServiceClient</code></td><td>Account (and Keycloak)</td><td>Existing-tenant lookup and tenant config writes</td></tr><tr><td><code>KeycloakAdminClient</code></td><td>Keycloak</td><td>Employee users and roles; realm and permission provisioning</td></tr><tr><td><code>KeycloakPermissionClient</code></td><td>Keycloak</td><td>Resource and scope permission checks for dashboards</td></tr><tr><td><code>MdmsClient</code></td><td>MDMS v2</td><td>Tenant theme, schema and data; access and menu setup</td></tr><tr><td><code>LocalisationClient</code></td><td>Localization</td><td>Messages and tenant localisation setup; schema and PDF labels</td></tr><tr><td><code>OtpServiceClient</code></td><td>OTP</td><td>Generate, resend and verify submission OTPs; tenant OTP configuration</td></tr><tr><td><code>EmployeeServiceClient</code></td><td>Employee</td><td>Employee creation and jurisdiction assignment</td></tr><tr><td><code>SiblingSchemaInflateClient</code></td><td>Schema Registry, Calculator, PDF, Credential</td><td>Tenant schema inflation during onboarding</td></tr><tr><td><code>MetabaseClient</code></td><td>Metabase (optional)</td><td>Dashboard and collection provisioning</td></tr></tbody></table>

**State.** PostgreSQL (schema per tenant) for types, categories, drafts, applications, document references and lifecycle state; Redis cache-aside for types and categories.

### Admin portal

**Responsibilities.** Tenant and workspace setup; the certificate-type catalogue; form, checklist and UI layout design; workflow definitions; fee rules, business services and tax heads; PDF templates; credential types; employee and access management; deployments.

**Interfaces and dependencies.** Calls the License backend for types, categories, catalogue and deployments, and calls owning services directly for their configuration:

<table><thead><tr><th width="295.5">Destination</th><th>Purpose</th></tr></thead><tbody><tr><td>Schema Registry, Workflow, PDF</td><td>Write definitions and preview</td></tr><tr><td>Calculator, Billing, Credential</td><td>Fees, business services, tax heads, credential types</td></tr><tr><td>Boundary, File Store, Account, MDMS, Localization, Keycloak</td><td>Setup, tenant presentation and access</td></tr><tr><td>Employee</td><td>Direct employee create and onboard calls (separate from the backend's provisioning saga)</td></tr></tbody></table>

### Citizen portal

**Responsibilities.** Discover certificate types; complete a schema-driven application wizard; record applicant, holder and documents; save drafts; complete submission OTP; initiate and track payment; track applications and download issued documents.

**Interfaces and dependencies.**

<table><thead><tr><th width="286.45703125">Destination</th><th>Purpose</th></tr></thead><tbody><tr><td>License backend, Schema Registry</td><td>Types and forms; apply, search, lifecycle and drafts</td></tr><tr><td>Billing, Calculator, Payment Gateway</td><td>Fee estimates, active bill and online payment</td></tr><tr><td>Individual, Registry</td><td>Applicant, holder and institution records</td></tr><tr><td>Boundary</td><td>Geography selection</td></tr><tr><td>File Store</td><td>Document upload and download</td></tr><tr><td>OTP</td><td>Optional phone verification on the form</td></tr><tr><td>Workflow</td><td>Process-definition and transition-history reads</td></tr><tr><td>Account, MDMS, Localization</td><td>Tenant settings, theme and translations</td></tr><tr><td>Keycloak</td><td>Sign-in and token refresh</td></tr></tbody></table>

### Employee portal

**Responsibilities.** Inbox; application and inspection review; workflow actions; assisted applications on a citizen's behalf; counter payment recording; embedded dashboards.

**Interfaces and dependencies.**

<table><thead><tr><th width="291.94921875">Destination</th><th>Purpose</th></tr></thead><tbody><tr><td>License backend</td><td>Inbox, application detail and action submission</td></tr><tr><td>Schema Registry, Workflow, Billing, Calculator</td><td>Checklist schemas, transition reads, payment and fee estimates</td></tr><tr><td>Individual, Registry, Employee, Boundary, File Store, OTP</td><td>Parties, staff lookup, jurisdictions, documents and OTP</td></tr><tr><td>Keycloak User-Managed Access, MDMS</td><td>Permission tokens and menu and action gating</td></tr><tr><td>Metabase (optional)</td><td>Embedded dashboard, using a signed URL from the License backend</td></tr></tbody></table>

Workflow actions always go through the License backend; the employee portal calls Workflow directly only for reads.

### Validator portal

**Responsibilities.** Verify an issued credential without a server call: read a quick response (QR) code or pasted JWT, extract the `did:jwk` public key, verify the Ed25519 signature with the browser's Web Crypto API, and check the validity dates.

**Dependencies.** Account, MDMS, Localisation, and File Store for tenant branding only.

{% hint style="info" %}
**Warning:** Offline validation proves signature integrity and time validity. It does not check current suspension or revocation status or establish that the issuer is authorised. The Credential service has an online verification endpoint for those checks; the validator does not call it.
{% endhint %}

### Schema Registry

**Responsibilities.** Stores versioned JavaScript Object Notation (JSON) schemas, UI layouts, checklist definitions, tags and channel configuration. Admin writes definitions; citizen and employee portals read them to render forms; the backend fetches the **pinned** version used by an application and validates the submission against it.

**Interfaces.** `/schema` API, including public read-only routes for a type's form configuration and checklist schema; `POST .../_inflate` for tenant schema creation.

**Dependencies.** PostgreSQL (schema per tenant), Redis cache. No outbound business-service calls.

### Calculator

**Responsibilities.** Stores fee rules and attribute paths; supplies estimates; confirms fees when an application reaches its payment state; validates tax-head configuration; creates demands and generates bills.

**Interfaces.** `/calculator/calculation/v3`, including a public read-only rules route and a per-module confirm endpoint; `POST .../_inflate`.

**Dependencies.** Billing (bill lookup, demand create, bill generate, tax-head read and provisioning); PostgreSQL.

### PDF service (pdf-v3)

**Responsibilities.** Manages document templates and generates documents: renders configured HyperText Markup Language (HTML) (Handlebars) with Playwright, applies Localisation labels and optional credential QR data, and uploads the output to File Store. On upload failure, it keeps a local troubleshooting copy and returns an error.

**Interfaces.** `/pdf-v3` Representational State Transfer (REST) API (template management and generation, plus a public template read route); Kafka input `egov.pdf.generation.request` with outputs `egov.pdf.generation.complete` and `egov.pdf.generation.request.dlq`; `POST .../_inflate`.

**Dependencies.** File Store (multipart upload), Localisation; PostgreSQL for template metadata; Redis template cache.

### Credential service (vc)

**Responsibilities.** Owns credential types, issuer and holder records, signed JWT credentials and credential lifecycle state (issue, suspend, revoke, reinstate). Credentials are addressed by tenant, certificate type code and application number.

**Interfaces.** `/credential` REST API; Kafka input `digit.credential.issue.request` with output `digit.credential.issued` (the JWT is excluded from the event); `POST .../_inflate`.

**Dependencies.** walt.id issuer for issuer onboarding and signing; Localisation; PostgreSQL.

<figure><img src="../../.gitbook/assets/image (818).png" alt=""><figcaption></figcaption></figure>

### walt.id issuer

**Responsibilities.** The concrete signing provider: onboards issuers (`/onboard/issuer`) and signs credential JWTs (`/raw/jwt/sign`). The Credential service passes the Vault Transit endpoint and AppRole configuration; keys are created and used inside Vault.

**Dependencies.** HashiCorp Vault Transit.

### MDMS v2

**Responsibilities.** Holds tenant theme data and the access data (`access.UIActions`, `access.PermissionActions`) that drive portal menus. When a certificate type is created, the backend derives and writes menu entries for it (module, reports, inbox, search and apply).

**Dependencies.** PostgreSQL; Redis cache for search responses.

### Persistence, caching and analytics

<figure><img src="../../.gitbook/assets/image (819).png" alt=""><figcaption></figcaption></figure>

Each LnP service owns its repositories, tables and Flyway history, and selects the tenant schema per request. The backend refreshes tenant reporting tables (`dash_*`) and, where Metabase is deployed, provisions dashboards and returns signed embed URLs to permitted viewers.

## Related Pages

* License & Permits: Solution Architecture
* License & Permits: Platform Integration
