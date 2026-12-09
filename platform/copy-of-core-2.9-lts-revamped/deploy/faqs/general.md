---
description: >-
  Common questions about what DIGIT 3.0 is and how it differs from earlier
  versions
---

# General

Answers to the questions most often asked by teams evaluating or adopting DIGIT 3.0.

<details>

<summary>What is DIGIT 3.0?</summary>

DIGIT 3.0 is an open-source platform for building and running digital public services. It provides a catalogue of shared, multi-tenant services: identity, registries, workflow, identifier (ID) generation, localisation, documents, billing and payments, notifications and one-time password (OTP). Products such as License & Permits are built on top of it. Refer [Platform Approach](../../introducing-digit-3.0/approach-and-concept.md) for details.

</details>

<details>

<summary>Is DIGIT 3.0 an upgrade of DIGIT 2.9 LTS?</summary>

No. DIGIT 3.0 is a new generation of the platform and is **not backwards compatible** with DIGIT 2.9 Long-Term Support (LTS). Authentication moved to Keycloak with JSON Web Token (JWT) and OpenID Connect (OIDC), application programming interfaces (APIs) follow Representational State Transfer (REST) Level 2 with metadata in headers; sub-tenants were removed; configuration is API-driven rather than file-based; and several services were retired: Persister, Indexer, User-OTP, PDF, and the separate email and Short Message Service (SMS) services. There is no in-place upgrade. See the migration notes in the Release Notes.

</details>

<details>

<summary>Which services make up the platform?</summary>

The catalogue covers Account, Boundary, Individual, Employee, Registry, Workflow, ID Generation, Localisation, File Store, Billing, Apportion, Payment Gateway, Notification, Template Config, OTP and URL Shortener, behind the Kong API gateway with Keycloak for identity. Master Data Management Service (MDMS) v2 and Notify are documented too, but the stock installation does not deploy them. See [Services](../../design/services/).

</details>

<details>

<summary>What is a tenant, and how isolated are tenants from each other?</summary>

A tenant is an organisation served by the platform, such as a city, a department or a government. Each tenant has its own Keycloak realm and its own database schema in each service that stores tenant data, and all requests carry the tenant in the `X-Tenant-ID` header. DIGIT 3.0 uses a flat tenant model with hard data isolation. See [Multi-Tenancy](../../design/architecture/multi-tenancy.md).

</details>

<details>

<summary>Do I have to run a microservice per service?</summary>

No. The same services can be deployed in three **deployment shapes**: a single container (all services in one Java Virtual Machine, or JVM, with the smallest footprint), four domain bundles, or one pod per service. You can also define your own grouping. The APIs are identical in every shape. See [Deployment Shapes](../../design/architecture/deployment-shapes.md).

</details>

<details>

<summary>What infrastructure does DIGIT 3.0 depend on?</summary>

PostgreSQL, Redis, Kafka, Keycloak, MinIO (object storage compatible with Amazon Simple Storage Service, or S3), HashiCorp Vault, the Kong API gateway, and ingress-nginx with cert-manager. The installer deploys all of them on Kubernetes (by default, k3s on a single virtual machine, or VM). Vault can be skipped for non-production installs, in which case personally identifiable information (PII) is stored unencrypted. See [Prerequisites](../setup-digit/pre-requisites.md).

</details>

<details>

<summary>How is configuration managed? Is there still a configuration repository?</summary>

There is no configuration repository. Every service exposes tenant-scoped configuration APIs. Tenant onboarding through the Account service provisions most of the baseline, and the DIGIT CLI or the APIs handle the rest (workflows, ID templates, notification templates, schemas, document categories and so on). See [Configure](../configure-digit/).

</details>

<details>

<summary>Where do I find the API contracts?</summary>

Every service is specified in OpenAPI, published in the [digit-specs](https://github.com/digitnxt/digit-specs) repository and summarised in API Specifications. You can download each file and open it in Swagger Editor, Redocly or Postman.

</details>

<details>

<summary>What is License &#x26; Permits and why is it in this documentation?</summary>

License & Permits (LnP) is the reference implementation: a complete product (backend, four user interfaces and supporting services) built on DIGIT 3.0. It shows how a real public service uses the platform for identity, workflow, billing, payments, documents, notifications and configuration. See [Reference Architecture](../../design/reference-architecture/).

</details>

<details>

<summary>How do I build my own service on DIGIT 3.0?</summary>

Follow the pattern in [Building Your Own Service](../../design/reference-architecture/build-your-own-service.md), then work through [Develop a Service on DIGIT](../customise-digit/build-a-service-on-digit.md). The client libraries handle authentication, headers and tracing for you.

</details>

<details>

<summary>How is DIGIT 3.0 tested?</summary>

A Karate end-to-end suite exercises the platform APIs, including security checks at the gateway and cross-service flows such as employee onboarding and the workflow lifecycle. See Test Suite.

</details>

<details>

<summary>How often is DIGIT 3.0 released?</summary>

Nightly builds carry fixes for teams that need them early. Monthly patch releases (`3.0.x`) are regression-tested and recommended for production. Breaking changes are made only in major versions. See Release Notes.

</details>

<details>

<summary>Is DIGIT 3.0 open source? How can I contribute?</summary>

Yes. The platform, deployment charts, specifications and tools are on GitHub. See Contributing and the Code of Conduct.

</details>
