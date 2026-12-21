---
description: >-
  The architectural and platform-level enhancements in DIGIT 3.0, what changed
  from DIGIT 2.9, and how DIGIT 3.0 is built, deployed and tested
---

# Platform Enhancements

## Overview

This page outlines the key architectural and platform-level enhancements in DIGIT 3.0 compared with DIGIT 2.9. The improvements focus on security, scalability, interoperability, portability and developer productivity, while reducing operational complexity and vendor lock-in. It is for platform owners, architects and implementation partners planning a move from DIGIT 2.9, and for anyone who wants a summary of how DIGIT 3.0 differs.

## Core Design Philosophy

DIGIT 3.0 is built around:

* Open standards and an open-source-first approach
* Loose coupling with pragmatic boundaries (building blocks)
* Security by design
* Cloud-agnostic portability
* Operational observability
* Performance-driven engineering
* Building block architecture

## Architectural Principles

### Building Block Architecture

The platform follows a building block approach, where each service:

* is independently deployable
* exposes its own configuration application programming interfaces (APIs)
* operates without tight runtime dependency on other services.

Benefits:

* Improved modularity
* Easier reuse across domains
* Faster independent evolution of services

Services can also be combined into **bundles** that run several services in one Java Virtual Machine (JVM) without changing their code or APIs. See [Deployment Shapes](../design/architecture/deployment-shapes.md).

### Pragmatic Microservices Approach

DIGIT 3.0 avoids taking the microservices philosophy to extremes. Related functionality is grouped logically to reduce unnecessary network overhead.

For example, billing and payments are grouped instead of being split into multiple services. In DIGIT 2.9, demands and bills lived in billing-service and payments in collection-services. In DIGIT 3.0, the **billing** service holds demands, bills and payments. Payment gateway integrations stay in **pg-service**, and apportioning of payments across tax heads is in **apportion**.

Benefits:

* Reduced inter-service network calls
* Lower latency
* Improved system performance
* Simplified service orchestration

### High-Performance Runtime

All DIGIT 3.0 core services are implemented in **Java 25 on Spring Boot 4.0**. In DIGIT 2.9, services ran on Java 17 and Spring Boot 3.x, and some older services ran on Java 8. Earlier DIGIT 3.0 releases had core services written in Go. Release 3.0.3 moved them to Java 25 and Spring Boot 4.0.

Rationale:

* High concurrency support, including virtual threads in the shared HTTP client
* A mature ecosystem of libraries, tooling and skills across implementation partners
* One language and one shared library (tracer) across all services
* Services can be bundled into a single JVM, which cuts memory sharply

Outcomes:

* Better throughput under load
* Efficient resource utilisation
* Improved scalability

### Cost Efficiency

Measured results for DIGIT 3.0:

* **Memory:** all 16 core services run in one bundle in about **532 MB** of memory after start-up. The same 16 services as separate JVMs take about 5,044 MB.
* **Throughput:** each service sustained **426 to 2,505 requests per second** through the API gateway on an 8-vCPU machine. Ten services passed at 1,500 concurrent virtual users. See the [Performance Testing Report](../deploy/test-suite/performance-test-report.md).

Additional benefits:

* Reduced baseline infrastructure cost
* Fewer instances needed to handle the same load
* Small deployments can run the whole platform as one or a few processes

Impact:

* Improved cost efficiency
* Better suitability for resource-constrained environments
* Optimised infrastructure utilisation

## Key Enhancements

### Codebase Optimisation

* Reduced the platform codebase significantly by adopting open-source solutions wherever feasible
* Eliminated redundant custom implementations
* Improved maintainability and faster upgrades

DIGIT 2.9 services replaced by open-source components:

| DIGIT 2.9 service                              | Replaced in DIGIT 3.0 by                                                 |
| ---------------------------------------------- | ------------------------------------------------------------------------ |
| gateway, internal-gateway-scg                  | Kong API gateway                                                         |
| egov-user (authentication), egov-accesscontrol | Keycloak (one realm per tenant, authorisation policies)                  |
| egov-enc-service                               | HashiCorp Vault (Transit engine)                                         |
| egov-persister, egov-indexer                   | Direct writes to each service's own PostgreSQL tables, plus Kafka events |
| audit-service                                  | cdc-audit (change data capture with Debezium, signed with Vault)         |

### Authentication & Interoperability

* Implemented OpenID Connect (OIDC) support through Keycloak
* Each tenant gets its own Keycloak realm, with its own users, roles, clients and authorisation policies
* Enables:
  * seamless single sign-on (SSO)
  * interoperability with external identity providers
* Decouples authentication from platform-specific implementations

In DIGIT 2.9, the gateway called egov-user and egov-accesscontrol on every request. In DIGIT 3.0, the gateway validates the Keycloak token and checks the caller's roles against Keycloak authorisation policies. See [Security & Identity](../design/architecture/security-and-identity.md).

### API Gateway Modernisation

* Migrated to the Kong API gateway (built on OpenResty)
* Benefits:
  * Rich plugin marketplace
  * Rapid enablement of cross-cutting features:
    * rate limiting
    * authentication
    * logging
    * security policies
* Reduces the need for custom middleware development

DIGIT 3.0 adds five custom Kong plugins:

<table><thead><tr><th width="202.09375">Plugin</th><th>Purpose</th></tr></thead><tbody><tr><td><code>dynamic-jwt</code></td><td>Validates the JSON Web Token (JWT) against the issuing tenant realm's keys</td></tr><tr><td><code>keycloak-rbac</code></td><td>Checks each request's path and method against Keycloak authorisation policies</td></tr><tr><td><code>header-enrichment</code></td><td>Sets <code>X-Tenant-ID</code>, <code>X-User-ID</code> and related headers from the verified token</td></tr><tr><td><code>metadata-enrichment</code></td><td>Adds request metadata for the canonical APIs</td></tr><tr><td><code>token-revocation</code></td><td>Rejects tokens from sessions that have logged out</td></tr></tbody></table>

See [API Gateway (Kong)](../design/services/kong-api-gateway.md).

### Secrets & Encryption Management

* Integrated HashiCorp Vault for secure key management
* Addresses a previous security gap:
  * **Earlier:** encryption keys were stored alongside data in the same database (egov-enc-service)
  * **Risk:** full data compromise if the database is breached
* **Now:**
  * strong separation of data and encryption keys
  * centralised key management, with one key per tenant

Personal data such as mobile numbers and identity numbers is encrypted through Vault's Transit engine. A keyed hash (blind index) allows exact-match search without decrypting. Vault also signs audit records. See [PII Encryption (Vault)](../deploy/configure-digit/personal-identifier-information-pii-encryption-vault.md).

### File Storage Portability

* Migrated to MinIO for object storage. The file store uses the MinIO client, which works with self-hosted MinIO and with any S3-compatible store.
* Benefits:
  * Eliminates dependency on a specific cloud provider's storage service
  * Ensures cloud-agnostic portability
  * Supports hybrid and on-premises deployments
* New in the file store: pre-signed upload and download URLs, and document categories that set allowed formats and size limits per document type.

### Messaging & Queue Infrastructure

* The queue system is optional and pluggable
* Supported options:
  * Redis Streams (lightweight use cases)
  * Kafka (high-throughput event streaming)
* The shared tracer library chooses between them with one setting (`tracer.pubsub.type`), with retries and dead-lettering built in
* Enables flexibility based on deployment scale and complexity

After a record is created or updated, each service publishes an event, using a separate topic for create and for update events. Topic names are configurable.

### Database Scalability

* Introduced PgBouncer for connection pooling
* Benefits:
  * Improved database performance
  * Better handling of high concurrency
  * Increased system stability

All schema changes go through Flyway migrations. Each service ships a separate migration image alongside its application image.

### Observability & Monitoring

* Unified monitoring across:
  * logs (structured JSON)
  * metrics (Prometheus, tagged by tenant)
  * distributed traces (OpenTelemetry)
* Outcomes:
  * Faster incident detection and resolution
  * Reduced mean time to resolution (MTTR)
  * Improved operational visibility

The shared tracer library provides correlation IDs, metrics and trace export for every service. The local stack includes Prometheus, Loki and Promtail configuration.

### Tenant Simplification Model

* Removed the sub-tenant architecture. DIGIT 2.9 used a state and city hierarchy (for example `pb.amritsar`). DIGIT 3.0 uses flat tenant codes (for example `MYTENANT`).
* Enforced hard data isolation per tenant:
  * each tenant has its own Keycloak realm
  * each tenant has its own PostgreSQL schema in tenant-aware services, created automatically when the tenant is created
  * every read and write is filtered by the `X-Tenant-ID` header
* Benefits:
  * Stronger data security
  * Simplified multi-tenancy
  * Easier compliance handling

See [Multi-Tenancy](../design/architecture/multi-tenancy.md).

### API Standardisation & Simplification

* APIs redesigned to be REST-compliant
* Achieved Level 2 of the Richardson Maturity Model
* Granular APIs are provided for finer control
* Improvements:
  * proper use of HTTP methods (GET, POST, PUT, DELETE, PATCH)
  * resource-oriented design
  * better developer experience

<table><thead><tr><th width="169.00390625">Area</th><th width="283.51171875">DIGIT 2.9</th><th>DIGIT 3.0</th></tr></thead><tbody><tr><td>Route shape</td><td><code>/&#x3C;service>/v1/_create</code>, <code>/_search</code>, <code>/_update</code>, nearly all POST</td><td><code>/&#x3C;service>/v3/&#x3C;resource></code> with GET, POST, PUT, PATCH and DELETE</td></tr><tr><td>Request context</td><td><code>RequestInfo</code> object in the request body</td><td><code>X-Tenant-ID</code> and <code>X-User-ID</code> headers, set by the gateway</td></tr><tr><td>Response</td><td><code>ResponseInfo</code> wrapper in the body</td><td>The resource itself</td></tr><tr><td>Errors</td><td><code>ErrorRes</code> envelope with <code>ResponseInfo</code> and <code>Errors</code></td><td>A plain array of <code>{code, message, description, params}</code></td></tr><tr><td>Pagination</td><td><code>pageSize</code> and <code>pageNumber</code></td><td><code>limit</code> and <code>offset</code></td></tr><tr><td>Service-to-service</td><td>Same as external</td><td>Also a <code>/v3/canonical/...</code> variant of most APIs, which carries the tenant and user in a <code>requestMetadata</code> body</td></tr></tbody></table>

### Extensibility via Hooks

* Introduced hooks and a pluggable architecture
* Allows:
  * injection of custom logic without modifying core services
  * easier extension of platform capabilities
* Examples:
  * the registry calls configured webhooks and callbacks when records change, and accepts validation plugins
  * the notify service loads delivery providers (SMS, email, WhatsApp, push) as plugins

### Generic Registry Framework

* Built a schema-driven generic registry
* Capabilities:
  * automatic API generation for read and write operations
  * eliminates the need for custom query builders
* Benefits:
  * faster development cycles
  * reduced boilerplate code
  * consistent data access patterns

A product team defines a JSON Schema, and the registry creates its storage and exposes create, search, update, delete and verify APIs for it. See [Registry](../design/services/registry.md).

### Configuration Management

GitHub-based configuration removed

* All platform configuration is exposed through APIs
* Enables:
  * dynamic configuration updates
  * centralised configuration control
  * reduced reliance on static configuration files

In DIGIT 2.9, master data, persister and indexer configuration was read from GitHub repositories. In DIGIT 3.0, the following are managed through APIs and stored per tenant:

* master data schemas and records (MDMS v2)
* workflow process definitions, states and actions
* ID generation templates
* localisation messages
* notification templates and provider settings
* billing business services and tax heads
* registry schemas
* OTP and URL shortener settings

### Standardised Headers

* Introduced standardised headers for:
  * authentication tokens (`Authorization: Bearer <token>`)
  * tenant and user context (`X-Tenant-ID`, `X-User-ID`)
  * rate limiting
  * request tracing (`X-Correlation-ID`, `X-Request-ID`)
* Ensures:
  * consistency across services
  * easier debugging and integration

### Performance Optimisation (caching)

* Implemented caching for non-transactional data, using Redis
* Cached data includes boundaries, localisation messages, master data and short URLs
* Cache entries are evicted on every create, update and delete
* Outcomes:
  * faster search and query responses
  * reduced database load
  * improved user experience

## Service Changes&#x20;

| DIGIT 2.9 service                             | DIGIT 3.0 service               | Main change                                                                                                                                    |
| --------------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| egov-user                                     | Keycloak + account + individual | Login and identity in Keycloak; account creates tenants and handles registration; individual holds person records with encrypted personal data |
| egov-accesscontrol                            | Keycloak authorisation policies | Policy-based access control, enforced at the gateway                                                                                           |
| egov-location, boundary-service               | boundary                        | Tenant-scoped boundary hierarchies with geographic (PostGIS) search                                                                            |
| egov-mdms-service                             | mdms-v2                         | Schema-driven master data stored in the database and managed through APIs                                                                      |
| egov-workflow-v2                              | workflow                        | Versioned process definitions with states and actions as separate resources, parallel and join states, and escalation configuration            |
| billing-service, collection-services          | billing + apportion             | Demands, bills and payments in one service; business services and tax heads managed through APIs                                               |
| egov-pg-service                               | pg-service                      | Payment gateway integrations, including Stripe                                                                                                 |
| egov-idgen                                    | idgen                           | Stored, versioned ID templates per tenant                                                                                                      |
| egov-localization                             | localization                    | REST APIs with cache management                                                                                                                |
| egov-filestore                                | filestore                       | Pre-signed URLs and document categories                                                                                                        |
| egov-otp, user-otp                            | otp                             | One service with hashed OTPs, rate limits and per-tenant settings                                                                              |
| egov-notification-sms, egov-notification-mail | notification + notify           | notification sends template-based SMS and email; notify delivers through pluggable providers                                                   |
| egov-url-shortening                           | url-shortener                   | Per-tenant configuration                                                                                                                       |
| egov-hrms                                     | employee                        | Each employee is linked to a Keycloak user and an individual record; jurisdictions are checked against boundaries                              |
| audit-service                                 | cdc-audit                       | Tamper-evident audit trail from database change data capture                                                                                   |

{% hint style="info" %}
**New in DIGIT 3.0:** account, individual, registry, notify, apportion, template-config and cdc-audit. For what each service does, see [Services](../design/services/).
{% endhint %}

## Build, Deployment & Testing

### Build

<table><thead><tr><th width="179.265625">Area</th><th>DIGIT 2.9</th><th>DIGIT 3.0</th></tr></thead><tbody><tr><td>Runtime</td><td>Java 17, Spring Boot 3.x</td><td>Java 25, Spring Boot 4.0</td></tr><tr><td>Container images</td><td>One application image per service</td><td>One application image and one database migration (Flyway) image per service, plus bundle images</td></tr><tr><td>Build pipeline</td><td>Jenkins, from a build configuration file</td><td>Jenkins and GitHub Actions, from <code>build/build-config.yml</code></td></tr><tr><td>Quality gates</td><td>None in the repository</td><td>A licence check on every service's dependencies, and commit message linting</td></tr></tbody></table>

To build a service image yourself, see [Build from Source](../deploy/customise-digit/build-images-from-source.md).

### Deployment

DIGIT 3.0 can be deployed in several shapes from the same service code:

<table><thead><tr><th width="207.36328125">Shape</th><th>What runs</th><th>Suited to</th></tr></thead><tbody><tr><td>One service per process</td><td>16 separate services</td><td>Large deployments that scale each service independently</td></tr><tr><td>Domain bundles</td><td>Identity, notification, billing and admin bundles, with notify on its own</td><td>Medium deployments</td></tr><tr><td>Single bundle</td><td>All core services in one process (about 532 MB of memory)</td><td>Development, pilots and small deployments</td></tr></tbody></table>

Calls between services stay HTTP calls in every shape, so moving between shapes needs no code change. See [Deployment Shapes](../design/architecture/deployment-shapes.md) and [Custom Bundling](../deploy/setup-digit/custom-bundling.md).

Supporting infrastructure: PostgreSQL with PgBouncer, Redis, Kafka (optional), Keycloak, Kong, Vault and MinIO. A local Docker Compose stack is provided for development. Kubernetes deployments are generated from the DIGIT-DevOps repository. See [Setup](../deploy/setup-digit/).

Tenant onboarding is automated. Creating a tenant creates its Keycloak realm and triggers every tenant-aware service to create the tenant's database schema. See [Tenant Onboarding](../deploy/configure-digit/tenant-onboarding.md).

### Testing

<table><thead><tr><th width="197.62890625">Test type</th><th>DIGIT 3.0</th></tr></thead><tbody><tr><td>End-to-end API tests</td><td>Karate suite of about 1,232 test cases across all services, run against a fresh tenant each time, in about 7 minutes. See <a href="../deploy/test-suite/run-test-suite.md">Running the Suite</a>.</td></tr><tr><td>Load tests</td><td>k6 tests per service through the API gateway. See the <a href="../deploy/test-suite/performance-test-report.md">Performance Testing Report.</a></td></tr><tr><td>Unit tests</td><td>JUnit tests in each service</td></tr></tbody></table>

DIGIT 2.9 relied on unit tests in each service and had no end-to-end or load test suite in the core repository.

{% hint style="info" %}
### Upgrade from DIGIT 2.9

DIGIT 3.0 APIs are not compatible with DIGIT 2.9 clients. An upgrade involves:

1. **Tenants:** create each tenant through the account service. Map DIGIT 2.9 city tenants to tenants or to boundaries.
2. **Users and roles:** move users into Keycloak and person data into individual. Recreate role-to-action mappings as Keycloak authorisation policies.
3. **Clients:** remove `RequestInfo` from request bodies, send a bearer token through the gateway, use GET for searches, and read errors as a plain array.
4. **Configuration:** load master data, workflows, ID templates, localisation messages, notification templates and billing configuration through the DIGIT 3.0 APIs or the [DIGIT CLI](../deploy/configure-digit/digit-cli.md).
5. **Persister and indexer configuration:** move this logic into service code. Each service writes its own tables and publishes events.
6. **Personal data:** re-encrypt it with Vault.
{% endhint %}

## Impact Summary&#x20;

<table><thead><tr><th width="199.48828125">Area</th><th>Improvement</th></tr></thead><tbody><tr><td>Performance</td><td>Java 25 services, caching, reduced network calls</td></tr><tr><td>Security</td><td>Vault integration, tenant isolation, policy-based access control</td></tr><tr><td>Scalability</td><td>PgBouncer, pluggable queues</td></tr><tr><td>Portability</td><td>MinIO, open-source adoption</td></tr><tr><td>Developer experience</td><td>REST APIs, hooks, generic registry, client library, CLI</td></tr><tr><td>Observability</td><td>Unified monitoring</td></tr><tr><td>Interoperability</td><td>OpenID Connect</td></tr><tr><td>Architecture</td><td>Building block design, pragmatic microservices</td></tr><tr><td>Deployment</td><td>Bundles from one process to one per service; automated tenant onboarding</td></tr><tr><td>Quality</td><td>End-to-end and load test suites</td></tr></tbody></table>
