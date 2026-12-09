# License & Permits Solution Architecture

## Overview

This page describes the architecture of the License & Permits (LnP) reference implementation: how it is layered on DIGIT 3.0, what is deployed, and what each part owns. It is for architects and developers studying LnP as a model for their own service.

LnP is organised in four layers. The domain layer (portals and the License backend) sits on top of the core capabilities LnP uses, two platform utilities (Schema Registry and Calculator), and the backbone.

<figure><img src="../../.gitbook/assets/image (833).png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="167.4375">Layer</th><th width="301.46875">Contents</th><th>Notes</th></tr></thead><tbody><tr><td>Domain implementation</td><td>License user interface (UI) (admin, citizen, employee and validator portals); License backend (<code>certificate-service</code>, exposed at <code>/license</code>)</td><td>Owns the user journeys, application data, business validation and lifecycle</td></tr><tr><td>Core capabilities used by LnP</td><td>Workflow, Boundary, Billing, Payment Gateway, File Store, Account, Master Data Management Service (MDMS), Localization, ID Generation, Individual, Registry, Employee, one-time password (OTP), Portable Document Format (PDF), Credential, Notify</td><td>PDF (<code>pdf-v3</code>) and Credential (<code>vc</code>) are classified as core capabilities even though their implementations live in the LnP repository. This is not the platform's list of 16 installed services (see Solution Architecture): it adds MDMS, PDF, Credential and Notify, and omits services LnP does not call</td></tr><tr><td>Platform utilities</td><td>Schema Registry, Calculator</td><td>Form and checklist definitions; fee rules and bill creation</td></tr><tr><td>Backbone</td><td>Kafka, Keycloak, walt.id issuer, Vault Transit, Redis, observability (Prometheus, Grafana, Jaeger, Loki; not installed by the DIGIT-DevOps installer or the LnP overlay)</td><td>walt.id is the concrete signing adapter for credentials; its signing keys are in Vault Transit</td></tr></tbody></table>

The UI submits business operations to the License backend. The backend owns validation and lifecycle decisions and calls selected core services and utilities through dedicated client adapters. The UI also calls some services directly: Schema Registry for form configuration, Billing, Calculator and Payment Gateway for fees and payment, and Account, MDMS and Localisation for tenant presentation.

{% hint style="info" %}
**Note:** LnP comprises five services that it implements itself: the License backend, Schema Registry, Calculator, PDF and the Credential service, which issues verifiable credentials (VCs). Every other component is a platform service or third-party dependency that LnP integrates with.
{% endhint %}

## Application Model

Licences, permits, certificates, registrations and no-objection certificates are all **certificate types**. The `certificateTypeCode` selects, per type:

* the form and checklist (pinned schema versions in Schema Registry),
* the category tree,
* the geography (boundary hierarchy and level),
* the workflow (a process definition in Workflow),
* the fee rules (Calculator and Billing),
* the PDF template, and
* the credential type.

Each application keeps references to its type and pinned schema version and to its workflow instance. Because every type uses the same application and lifecycle implementation, adding a new licence or permit is configuration.

## Deployment View

On a DIGIT 3.0 cluster, LnP is installed as an additive Helm overlay of **eleven releases** on top of whichever deployment shape is running (single-container, domain-bundles or per-service). The overlay never modifies the platform's own releases.

<figure><img src="../../.gitbook/assets/design-reference-architecture-lnp-solution-architecture-2.png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="260.84765625">Release</th><th>Role</th></tr></thead><tbody><tr><td><code>license-certificate</code></td><td>The License backend (<code>/license</code>). Business tables per tenant; migration history in <code>public.license_certificate_schema</code>.</td></tr><tr><td><code>license-admin</code>, <code>license-citizen</code>, <code>license-employee</code>, <code>license-validator</code></td><td>The four portals, served by nginx at <code>/license/admin</code>, <code>/license/citizen</code>, <code>/license/employee</code> and <code>/license/validator</code>. API calls go to the in-cluster Kong.</td></tr><tr><td><code>schema-registry</code></td><td>Form, checklist and UI schemas (<code>/schema</code>)</td></tr><tr><td><code>calculator</code></td><td>Fee rules, estimates and bill creation (<code>/calculator</code>)</td></tr><tr><td><code>pdf-v3</code></td><td>PDF template management and rendering (<code>/pdf-v3</code>)</td></tr><tr><td><code>vc</code></td><td>Verifiable credentials (<code>/credential</code>)</td></tr><tr><td><code>walt</code></td><td>walt.id issuer API, the signing provider used by <code>vc</code></td></tr><tr><td><code>mdms-v2</code></td><td>Master data for themes and UI actions</td></tr></tbody></table>

Releases start in dependency order: `walt`, then `vc`, then `license-certificate`, then the portals. Platform service hosts are resolved from the deployment shape's generated service-host map, so LnP reaches, for example, ID Generation at the `idgen` service, the single-container bundle or the admin bundle, as the shape dictates.

**Deliberately not included:** `notify` (the platform shapes already send OTPs through Notification), Metabase dashboards (optional; creating a certificate type without Metabase logs a dashboard warning and still saves the type), and OpenTelemetry export (enable it where a collector exists).

For installation steps, see Deploy License & Permits.

## UI Applications

The License UI is four independently built single-page applications (React, TypeScript and Vite) in one npm workspace. Each is served as static assets by nginx.

<table><thead><tr><th width="143.51953125">Portal</th><th>Main responsibilities</th></tr></thead><tbody><tr><td>Admin</td><td>Tenant and workspace configuration; certificate-type catalogue; forms and checklists; workflow, fee, PDF and credential definitions; employee and access management; deployments</td></tr><tr><td>Citizen</td><td>Discover types; schema-driven application wizard; applicant, holder and documents; drafts; OTP completion; payment initiation and status; application tracking</td></tr><tr><td>Employee</td><td>Inbox; application and inspection review; workflow actions; assisted applications; payment recording; embedded dashboards</td></tr><tr><td>Validator</td><td>Read a credential from a quick response (QR) code or pasted text; parse the JSON Web Token (JWT); verify the signature and validity window offline; tenant branding and localisation</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/image (834).png" alt=""><figcaption></figcaption></figure>

Shared packages provide common behaviour without coupling the portals' routing, authentication and API stores:

<table><thead><tr><th width="188.15625">Package</th><th>Responsibility</th></tr></thead><tbody><tr><td><code>@lpms/shared</code></td><td>Typed API factories, data transfer objects (DTOs), schema rendering, the application wizard, drafts, validation and payment helpers</td></tr><tr><td><code>@lpms/config</code></td><td>Service paths; Vite base, proxy and build settings; TypeScript and lint configuration</td></tr><tr><td><code>@lpms/digit</code></td><td>DIGIT providers (router, i18next, query client), globals, styling and access-control integration</td></tr><tr><td><code>@lpms/localization</code></td><td>Shared localisation support</td></tr><tr><td><code>@lpms/ui</code></td><td>Shells, navigation, cards, tables and visual primitives (used by the employee portal)</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/image (835).png" alt=""><figcaption></figcaption></figure>

The principal business API clients use **same-origin root service paths** (for example `/license/...`, `/billing/...`). In production this requires an outer gateway or ingress that serves those root paths, which on DIGIT 3.0 is Kong. Tenant context comes from the uniform resource locator (URL), runtime configuration and the token; requests carry the bearer token and tenant and user identifiers where configured.

## Backend: License Certificate

The License backend (`certificate-service`) is a Java 25, Spring Boot service exposed at `/license`. It owns:

* the certificate-type catalogue and its versioned configuration, and categories,
* drafts and applications, and their state and lifecycle orchestration,
* tenant onboarding and employee provisioning,
* access setup (menus and UI actions), and
* dashboards and reporting tables.

Its code is organised by responsibility:

<table><thead><tr><th width="209.46875">Package</th><th>Responsibility</th></tr></thead><tbody><tr><td>controllers and services</td><td>Hypertext Transfer Protocol (HTTP) contracts; lifecycle, versioning and provisioning decisions</td></tr><tr><td><code>helper/</code></td><td>Orchestration of schema, party, geography, workflow, payment, PDF and credential steps</td></tr><tr><td><code>client/</code></td><td>Outbound adapters, one per platform or sibling service</td></tr><tr><td><code>repository/</code>, <code>entity/</code>, <code>dto/</code>, <code>mapper/</code></td><td>Persistence separated from wire formats</td></tr><tr><td><code>tenant/</code></td><td>Routing each request to the tenant's schema</td></tr><tr><td><code>cache/</code></td><td>Redis cache-aside with explicit degradation handling for types and categories</td></tr><tr><td><code>pubsub/</code></td><td>Payment-event consumption and lifecycle publishing</td></tr><tr><td><code>dashboard/</code>, <code>metabase/</code></td><td>Reporting-table refreshes and dashboard provisioning</td></tr></tbody></table>

## Supporting Services

<table><thead><tr><th width="133.76953125">Service</th><th width="121.26953125">API</th><th width="347.72265625">Responsibility</th><th>State</th></tr></thead><tbody><tr><td>Schema Registry</td><td><code>/schema</code></td><td>Stores versioned JavaScript Object Notation (JSON) schemas, UI layouts, checklist definitions, tags and channel configuration. UIs read definitions to render forms; the backend retrieves pinned versions for authoritative validation. It stores definitions, not application, person or institution records.</td><td>PostgreSQL, Redis cache</td></tr><tr><td>Calculator</td><td><code>/calculator/calculation/v3</code></td><td>Stores rules and attribute paths; supplies estimates, confirms fees, validates tax-head configuration, and creates demands and bills in Billing.</td><td>PostgreSQL</td></tr><tr><td>PDF</td><td><code>/pdf-v3</code></td><td>Template management and document generation. Renders configured HyperText Markup Language (HTML) with Playwright, applies Localization, uploads output to File Store. Representational State Transfer (REST) and Kafka interfaces.</td><td>PostgreSQL, Redis template cache</td></tr><tr><td>Credential (VC)</td><td><code>/credential</code></td><td>Credential types, issuer and holder records, signed JWT credentials and their lifecycle (issue, suspend, revoke, reinstate). Delegates signing to walt.id with Vault Transit behind it. REST and Kafka interfaces.</td><td>PostgreSQL</td></tr><tr><td>walt.id issuer</td><td>Internal</td><td>Issuer onboarding and JWT signing (<code>/onboard/issuer</code>, <code>/raw/jwt/sign</code>), with keys in Vault Transit</td><td>External</td></tr><tr><td>MDMS v2</td><td><code>/mdms-v2</code></td><td>Tenant themes, access data, UI actions and permission actions used by the portals</td><td>PostgreSQL, Redis</td></tr></tbody></table>

All five LnP services keep their data in PostgreSQL with a **schema per tenant**: a tenant filter resolves the schema, and Hibernate switches the connection schema, and each service has its own Flyway history. Logical ownership is per service even when services share one physical database.

## Security & Operational Boundaries

* **Authentication** uses Keycloak; portals propagate the bearer token and context headers. Gateway authorisation is a deployment responsibility, and the backend still validates ownership and schema.
* **Onboarding** requires and forwards the caller's bearer token. Header propagation on a request thread does not reach background work: the Kafka payment handler uses a dedicated system transition path in Workflow.
* **Development defaults are not production settings.** Local development configuration includes development credentials and an OTP bypass. Production deployments must configure authentication, OTP verification and service endpoints for their environment.

<details>

<summary><strong>Transaction and delivery boundaries to be aware of</strong></summary>

LnP spans many services, so no single database transaction covers an application step. The implementation documents these boundaries explicitly:

* **Lifecycle notifications are best-effort.** Certificate lifecycle events are published inside the service transaction after the repository save, with no outbox. A publishing failure is logged, and the notification can be lost; a consumer can see an event before the local commit completes.
* **Remote effects are not rolled back.** Local database rollback cannot undo a committed Workflow transition, a Billing demand or a Kafka publication. Recovery states such as `PAYMENT_SETUP_PENDING` and `ISSUED_DOCUMENT_PENDING` exist for this reason, with explicit retry endpoints.
* **Event streams differ.** The VC asynchronous issuance path lets publish errors reach the messaging library's retry handling and excludes the JWT from the completion event; the PDF asynchronous path publishes completion or dead-letter events without synchronous broker acknowledgement.
* **Optional issuance does not make lifecycle calls optional.** A credential that was not expected (`NOT_EXPECTED`) allows a PDF without a credential, but later suspend, revoke and reinstate calls still go to VC, and their failure blocks the local status change.

</details>

## Related Pages

* [License & Permits: Components](license-and-permits-components.md)
* [License & Permits: Key Flows](license-and-permits-key-flows.md)
* [License & Permits: Platform Integration](license-and-permits-platform-integration.md)
