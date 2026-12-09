# Services

## Overview

This section describes each platform service in DIGIT 3.0: what it does, the application programming interfaces (APIs) it exposes, how it is configured and what it depends on. It is written for architects and developers who build on the platform or operate an installation. Each page is a condensed reference that links to the service's full README in the [`digitnxt/digit3`](https://github.com/digitnxt/digit3) repository and, where one is published, to its API specification.

## Service Catalogue

The platform core is a **catalogue of 16 Java services** (Java 25, Spring Boot 4) that every deployment shape installs. The bundle manifests in `src/bundles/` declare this catalogue, and every manifest must carry the same catalogue (the bundle generator warns when they drift). Around the catalogue sit three components that are not bundled:

* **API gateway (Kong)**: the single entry point. It authenticates and authorises requests and routes them to the right upstream.
* **Notify**: a pluggable, provider-based notification service. It is excluded from bundling by design and always runs as its own process. The deployment shapes do not install it; they deliver one-time passwords (OTPs) and messages through the Notification service.
* **MDMS v2**: the master data service. It is not part of the catalogue. Kong still programs a `/mdms-v2` route, but in the standard deployment shapes requests to it fail unless Master Data Management Service (MDMS) v2 is deployed. Applications that need it, such as License & Permits (LnP), deploy it separately.

Every catalogue service follows the same conventions:

* **Context path**: each service serves under `/<service-name>`, and versioned routes sit under `/<service-name>/v3/...`. Kong uses the same path, and so do the bundles, so external uniform resource locators (URLs) are identical in every deployment shape.
* **Request metadata**: the standard ("3.0") routes take the tenant and user from `X-Tenant-ID`, `X-User-ID` and `X-Request-ID` headers. Each route also has a **canonical** twin under `/v3/canonical/...` that carries the same metadata in a `requestMetadata` object in the request body. Use the canonical routes from callers that cannot set custom headers.
* **Multi-tenancy**: services that hold tenant data use the `org.digit:tenant-migration` library. When the Account service creates a tenant, it publishes an event on the `account-migration` topic, and each service creates a schema for that tenant and migrates it. See Multi-Tenancy.
* **Platform library**: `org.digit:tracer` provides correlation identifiers (IDs), the shared error format, publish/subscribe over Kafka or Redis Streams, and OpenTelemetry tracing and metrics.

#### Service Reference Table

| Service                                         | Domain group     | Purpose                                                                                                                       | Base path                                                             | API spec                                 |
| ----------------------------------------------- | ---------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------- |
| [Account](account.md)                           | identity         | Tenant lifecycle, tenant configuration, Keycloak realm provisioning                                                           | `/account/v3`                                                         | Account (Tenant)                         |
| [Individual](individual.md)                     | identity         | Person records with addresses, identifiers and documents                                                                      | `/individual/v3`                                                      | Individual                               |
| [Employee](employee.md)                         | identity         | Employee records, onboarding and boundary jurisdictions                                                                       | `/employee/v3`                                                        | Employee                                 |
| [OTP](otp.md)                                   | identity         | One-time password generation and verification                                                                                 | `/otp/v3`                                                             | OTP                                      |
| [Notification](notification.md)                 | notification     | Versioned email and short message service (SMS) templates; sends over Simple Mail Transfer Protocol (SMTP) and an SMS gateway | `/notification/v3`                                                    | Notification                             |
| [Template Config](template-config.md)           | notification     | Enriches payloads through JSONPath mappings and API lookups before rendering                                                  | `/template-config/v3`                                                 | Not published                            |
| [URL Shortener](url-shortener.md)               | notification     | Short keys with `307` redirects and optional validity windows                                                                 | `/url-shortener/v3`                                                   | URL Shortener                            |
| [Billing](billing.md)                           | billing          | Business services, tax heads, demands, bills and payments                                                                     | `/billing/v3`                                                         | Billing & Payment                        |
| [Apportion](apportion.md)                       | billing          | Distributes a collected amount across a bill's tax heads                                                                      | `/apportion/v3`                                                       | Not published (uses Billing models)      |
| [Payment Gateway](payment-gateway.md)           | billing          | Initiates and reconciles payment-gateway transactions                                                                         | `/pg-service`                                                         | Not published                            |
| [ID Generation](id-generation.md)               | admin            | Template-based, human-readable ID generation                                                                                  | `/idgen/v3`                                                           | ID Generation                            |
| [Localisation](localisation.md)                 | admin            | Tenant-scoped localised messages with Redis caching                                                                           | `/localization/v3`                                                    | Localisation                             |
| [Workflow](workflow.md)                         | admin            | Versioned process definitions, transitions, service level agreement (SLA) and escalation                                      | `/workflow/v3`                                                        | Workflow                                 |
| [Registry](registry.md)                         | admin            | Tenant-defined schemas and versioned JavaScript Object Notation (JSON) records                                                | `/registry/v3`                                                        | Registry                                 |
| [File Store](filestore.md)                      | admin            | File upload and download, pre-signed URLs, document categories                                                                | `/filestore/v3`                                                       | File Store                               |
| [Boundary](boundary.md)                         | admin            | Administrative boundaries, hierarchies and PostGIS geo search                                                                 | `/boundary/v3`                                                        | Boundary                                 |
| [Notify](notify.md)                             | Not bundled      | Provider-plugin notification dispatch (SMS, email, WhatsApp, push)                                                            | `/notify/v3` (not deployed by any DIGIT 3.0 shape; Kong has no route) | Notify (does not match the served paths) |
| [MDMS v2](master-data-management-service-v2.md) | Not in catalogue | Schema-validated master data                                                                                                  | `/mdms-v2`                                                            | MDMS                                     |
| [API Gateway (Kong)](kong-api-gateway.md)       | Gateway          | Routing, JSON Web Token (JWT) validation, Keycloak authorisation, header enrichment                                           | All of the above                                                      | Not applicable                           |

{% hint style="info" %}
**Note:** The base paths above are the gateway paths in the standard DIGIT 3.0 installation. Parts of the published API specifications use `/individuals/v3` and `/accounts/v3`. The service pages call out these differences where they matter.
{% endhint %}

## Domain Grouping

The **domain-bundles** deployment shape runs the 16 catalogue services as four Spring Boot processes, one per domain. The grouping comes from the manifest `src/bundles/domain-split.package.yaml`:

<table><thead><tr><th width="219.11328125">Bundle</th><th>Services</th></tr></thead><tbody><tr><td><code>identity-bundle</code></td><td><code>otp</code>, <code>individual</code>, <code>employee</code>, <code>account</code></td></tr><tr><td><code>notification-bundle</code></td><td><code>template-config</code>, <code>notification</code>, <code>url-shortener</code></td></tr><tr><td><code>billing-bundle</code></td><td><code>billing</code>, <code>apportion</code>, <code>pg-service</code></td></tr><tr><td><code>admin-bundle</code></td><td><code>idgen</code>, <code>localization</code>, <code>workflow</code>, <code>registry</code>, <code>filestore</code>, <code>boundary</code></td></tr></tbody></table>

The **single-container** shape uses `src/bundles/dev-bundle.package.yaml`, which places all 16 services in a single `dev-bundle` process. The **per-service** shape runs each service as its own deployment.

In every shape:

* Calls between services stay over Hypertext Transfer Protocol (HTTP). Inside a bundle, they go over loopback, and between bundles they use the other bundle's cluster address. The manifest overrides each service's host properties to match.
* Each service keeps its standalone context path inside a bundle, so URLs do not change between shapes.
* A service can be moved out of a bundle by removing its `include:` line and regenerating the bundle.
* A few bundle-level pins change behaviour: `admin-bundle` and `dev-bundle` set `boundary.cache.type=in-memory` and `filestore.s3.source=local` (the installer's bundle values switch File Store back to MinIO with `FILESTORE_S3_SOURCE=s3`), and `dev-bundle` raises the shared HTTP client read timeout to 30 seconds (`tracer.http.readTimeoutMs=30000`).

See [Deployment Shapes](../architecture/deployment-shapes.md) and [Custom Bundling](../../deploy/setup-digit/custom-bundling.md).

## Service Dependencies

<figure><img src="../../.gitbook/assets/design-services-readme-1.png" alt=""><figcaption></figcaption></figure>

The diagram shows the synchronous HTTP calls between services, as declared in each service's configuration, and the tenant-provisioning event. Kong routes external traffic to every service and validates tokens against Keycloak. For readability, the diagram omits those edges.

Every service that uses tenant schemas consumes the `account-migration` topic. Workflow, Localisation, Boundary, File Store, ID Generation and URL Shortener make no synchronous calls to other platform services.

#### Browse Service Details

<table><thead><tr><th width="177.11328125">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="account.md">Account</a></td><td>Tenants, tenant configuration and Keycloak realm provisioning.</td></tr><tr><td><a href="boundary.md">Boundary</a></td><td>Boundary entities, hierarchies, relationships and geo search.</td></tr><tr><td><a href="individual.md">Individual</a></td><td>Person records, with optional Vault encryption of personal data.</td></tr><tr><td><a href="employee.md">Employee</a></td><td>Employee records, onboarding and jurisdictions.</td></tr><tr><td><a href="registry.md">Registry</a></td><td>Tenant-defined schemas and binary JSON (JSONB) data with history and signing.</td></tr><tr><td><a href="master-data-management-service-v2.md">MDMS v2</a></td><td>Master data service, deployed outside the catalogue.</td></tr><tr><td><a href="workflow.md">Workflow</a></td><td>Process definitions, transitions, SLA counts and escalation.</td></tr><tr><td><a href="id-generation.md">ID Generation</a></td><td>Template-driven IDs with dates, sequences and random segments.</td></tr><tr><td><a href="localisation.md">Localisation</a></td><td>Localised message store with cache invalidation.</td></tr><tr><td><a href="filestore.md">File Store</a></td><td>File storage on S3-compatible or local storage.</td></tr><tr><td><a href="billing.md">Billing</a></td><td>Demands, bills and payments.</td></tr><tr><td><a href="apportion.md">Apportion</a></td><td>Payment distribution across tax heads.</td></tr><tr><td><a href="payment-gateway.md">Payment Gateway</a></td><td>Gateway transactions, callbacks and reconciliation.</td></tr><tr><td><a href="notification.md">Notification</a></td><td>Email and SMS templates and delivery.</td></tr><tr><td><a href="template-config.md">Template Config</a></td><td>Payload enrichment for notification rendering.</td></tr><tr><td><a href="notify.md">Notify</a></td><td>Pluggable multi-channel notification dispatch.</td></tr><tr><td><a href="otp.md">OTP</a></td><td>One-time passwords for login and registration.</td></tr><tr><td><a href="url-shortener.md">URL Shortener</a></td><td>Short URLs and redirects.</td></tr><tr><td><a href="kong-api-gateway.md">API Gateway (Kong)</a></td><td>Routes, plugins and API whitelisting.</td></tr></tbody></table>
