---
description: >-
  How DIGIT 3.0 is structured, from citizen-facing channels down to the shared
  backbone, and where to read about each architectural concern.
---

# Architecture

## Overview

This section describes the architecture of the DIGIT 3.0 platform. It is written for solution architects, platform engineers and service developers who need to understand how the platform is layered, how requests flow through it, and which design decisions shape it.

DIGIT 3.0 is an open-source platform for public service delivery. Architecturally, it is a set of independent, multi-tenant platform services (identity, registries, workflow, billing, documents, notifications and so on) that domain applications compose to deliver a citizen journey from discovery to fulfilment. Governments share the infrastructure and common services, while each tenant keeps its own identity realm, configuration and data.

Three ideas run through the whole architecture:

* **Shared infrastructure, separate tenants.** Every tenant gets its own Keycloak realm and its own PostgreSQL schema in each service. See Multi-Tenancy.
* **Configuration first.** Forms, workflows, master data, identifier (ID) formats, templates and fees are configured through application programming interfaces (APIs) rather than coded. Domain services add only the business logic the platform does not provide.
* **One codebase, several deployment shapes.** The same service source runs as one Java Virtual Machine (JVM), four domain bundles or one pod per service. External uniform resource locators (URLs) are identical in every shape. See Deployment Shapes.

### Architecture at a glance

The diagram shows the whole platform on one page: how requests from portals and clients reach the gateway, how a domain application uses the core services, and which backbone and external providers those services rely on. License & Permits (LnP) is drawn as the example of a domain application running on DIGIT 3.0.

<div align="left"><figure><img src="../../.gitbook/assets/design-architecture-readme-2.png" alt=""><figcaption></figcaption></figure></div>

<table><thead><tr><th width="173.546875">Part</th><th>What it does</th></tr></thead><tbody><tr><td>Channels and clients</td><td>Portals (React single-page applications) and API clients. Users log in to their tenant's Keycloak realm and send the token to the gateway with every call.</td></tr><tr><td>Edge and identity</td><td>ingress-nginx ends TLS. Kong validates the JSON Web Token (JWT), checks the revocation list in Redis, sets the <code>X-Tenant-ID</code> and <code>X-User-ID</code> headers and asks Keycloak whether the caller's role may use the route.</td></tr><tr><td>Domain services</td><td>Your own services. LnP has a backend (<code>license-certificate</code>) and four supporting services (Schema Registry, Calculator, PDF, Credential). Domain services hold only their business logic and call the core services for everything else.</td></tr><tr><td>Core services</td><td>The DIGIT 3.0 platform services, grouped as in the domain-bundles shape. The same services can also run as one container or one pod each (see Deployment Shapes).</td></tr><tr><td>Backbone</td><td>PostgreSQL with a schema per tenant in each service; Kafka for events (for example <code>account-migration</code> when a tenant is created and <code>billing-create-payment</code> when a bill is paid); Redis for caches; MinIO or S3 for files; Vault for signing keys and personally identifiable information (PII) encryption.</td></tr><tr><td>External providers</td><td>Payment gateways used by Payment Gateway (<code>pg-service</code>), SMS and email providers used by Notify and Notification, and optional observability tools fed by the tracer library.</td></tr></tbody></table>

To build a service like LnP, see [Building Your Own Service](../reference-architecture/build-your-own-service.md) and the [License & Permits solution architecture](../reference-architecture/license-and-permits-solution-architecture.md).

### Layered view

The platform is organised into three service-delivery layers between consumers (citizens, residents, businesses) and providers (government agencies, departments and other providers). Underneath sits the runtime that every layer shares.

<div align="left"><figure><img src="../../.gitbook/assets/design-architecture-readme-1.png" alt=""><figcaption></figcaption></figure></div>

<table><thead><tr><th width="149.1484375">Layer</th><th width="261.55859375">Purpose</th><th>Examples in DIGIT 3.0</th></tr></thead><tbody><tr><td>Consumer layer</td><td>A unified service experience for citizens across channels</td><td>Citizen portals, front-line worker apps, document and credential wallets</td></tr><tr><td>Shared infrastructure layer</td><td>Reusable capabilities and authoritative registries shared by all services</td><td>Account, Individual, Boundary, Registry, Master Data Management Service (MDMS), ID Generation, Billing, Payment Gateway, File Store, Notification, one-time password (OTP)</td></tr><tr><td>Provider layer</td><td>Tools for agencies to design, deliver and monitor services</td><td>Workflow, Employee, service configuration, provider workbench and dashboards</td></tr><tr><td>Runtime</td><td>The infrastructure every service relies on</td><td>Kong, Keycloak, PostgreSQL, Kafka, Redis, MinIO, HashiCorp Vault, ingress-nginx, cert-manager</td></tr></tbody></table>

The [Solution Architecture](solution-architecture.md) page breaks these layers down into concrete components and shows how a request moves through them.

{% hint style="info" %}
**Note:** The layered view describes the target service-delivery architecture. Some provider-layer capabilities, such as a low-code service design studio and artificial intelligence (AI) assistants, are part of the platform vision and are not yet shipped as installable components. The pages in this section call out which parts are implemented today.
{% endhint %}

### In this section

<table><thead><tr><th width="217.453125">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="solution-architecture.md">Solution Architecture</a></td><td>Logical architecture, request lifecycle through Kong and Keycloak, and synchronous versus event-driven interactions.</td></tr><tr><td><a href="deployment-shapes.md">Deployment Shapes</a></td><td>Single-container, domain-bundles and per-service deployments of the same source.</td></tr><tr><td><a href="multi-tenancy.md">Multi-Tenancy</a></td><td>Tenants, realms, schema-per-tenant isolation and the actors who administer them.</td></tr><tr><td><a href="security-and-identity.md">Security &#x26; Identity</a></td><td>Authentication, authorisation, personally identifiable information (PII) encryption with Vault, National Institute of Standards and Technology (NIST) mapping and shared responsibility.</td></tr><tr><td><a href="data-architecture.md">Data Architecture</a></td><td>Registries, schema-per-tenant storage, Flyway migrations and signed audit trails.</td></tr><tr><td><a href="technology-choices.md">Technology Choices</a></td><td>The technology stack that ships today and the patterns it was chosen to implement.</td></tr><tr><td>Design Principles</td><td>The eleven principles that guide every architectural decision.</td></tr></tbody></table>

For a worked example of a domain application built on these foundations, see [Reference Architecture](../reference-architecture/).
