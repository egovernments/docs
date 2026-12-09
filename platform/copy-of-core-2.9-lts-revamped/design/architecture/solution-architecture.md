---
description: >-
  The logical architecture of DIGIT 3.0, how a request travels from a client
  through Kong and Keycloak to a tenant's data, and when services talk
  synchronously or through Kafka.
---

# Solution Architecture

## Overview

This page describes the logical architecture of DIGIT 3.0: the components, how they connect, and the path a request takes through them. It is for architects and developers who are designing a deployment or building a service on the platform.

DIGIT 3.0 places every platform and domain service behind a single application programming interface (API) gateway. Clients authenticate against a per-tenant Keycloak realm, call the gateway with a bearer token, and the gateway verifies the token, derives the tenant and user, authorises the call and forwards it to the owning service. Services keep their data in PostgreSQL (one schema per tenant), exchange events through Kafka, and use Redis, MinIO and Vault for caching, object storage and cryptography.

<figure><img src="../../.gitbook/assets/design-architecture-solution-architecture-1.png" alt=""><figcaption></figcaption></figure>

For a more detailed diagram that names every core service and shows a domain application (License & Permits) on top, see Architecture at a glance.

## Components

### Channels and clients

Citizens, employees and administrators reach DIGIT through web portals and API clients. A portal authenticates the user against the tenant's Keycloak realm using OpenID Connect and then calls APIs with the resulting bearer token. The DIGIT command-line interface (CLI) and other automation use the same gateway and token model.

### Edge: Ingress & API gateway

<table><thead><tr><th width="178.484375">Component</th><th>Role</th></tr></thead><tbody><tr><td>ingress-nginx</td><td>Single entry point for Hypertext Transfer Protocol (HTTP) and HTTPS traffic. Terminates Transport Layer Security (TLS) and forwards traffic to the Kong proxy.</td></tr><tr><td>cert-manager</td><td>Issues and renews TLS certificates (for example from Let's Encrypt) for the ingress.</td></tr><tr><td>API gateway (Kong)</td><td>Routes each path prefix to the owning service and runs the DIGIT plugin chain: token verification, revocation check, header enrichment, Keycloak-based authorisation and request metadata enrichment. See API Gateway (Kong).</td></tr></tbody></table>

Kong routes keep the request path (`strip_path` is off), so every service serves under its own context path, for example `/billing/v3/...` or `/idgen/v3/...`. Because the path is the same in every deployment shape, neither callers nor Kong can tell which shape is serving a request.

### Platform Services

The installed platform ships sixteen core services. Each service owns its API and its tables.

<table><thead><tr><th width="170.69140625">Group</th><th width="228.09375">Services</th><th>Responsibility</th></tr></thead><tbody><tr><td>Identity and tenancy</td><td>Account, Individual, Employee, one-time password (OTP)</td><td>Tenant lifecycle and Keycloak realm provisioning, person records (PII encrypted with Vault), staff records, one-time passwords</td></tr><tr><td>Configuration and registries</td><td>Boundary, Registry, ID Generation, Localization, Workflow, File Store</td><td>Geography, configurable registries, identifiers, translations, process state machines, document storage</td></tr><tr><td>Billing and payments</td><td>Billing, Apportion, Payment Gateway</td><td>Demands, bills, payments and receipts; apportioning payments to tax heads; payment gateway integration</td></tr><tr><td>Notification</td><td>Notification, Template Config, URL Shortener</td><td>Templated email and short message service (SMS), template configuration, short links</td></tr></tbody></table>

{% hint style="info" %}
**Note:** The former access-control service is no longer deployed. Authorisation is performed by Keycloak itself, through the `keycloak-rbac` gateway plugin. Master Data Management Service (MDMS) v2 is not part of the stock deployment shapes; deployments that need it, such as License & Permits, install it alongside the platform. Notify is a separate service that is excluded from bundling and is not installed by the stock shapes.
{% endhint %}

### Domain Services

Domain services implement a specific public service, such as licences and permits. They sit behind the same gateway, own their business rules and application data, and call platform services over Representational State Transfer (REST) for everything the platform already provides. License & Permits is the reference implementation of this pattern.

### Backbone

<table><thead><tr><th width="160.88671875">Component</th><th>Used for</th></tr></thead><tbody><tr><td>Keycloak</td><td>Identity provider. One realm per tenant, holding users, roles, clients and the authorisation resources and permissions that the gateway evaluates.</td></tr><tr><td>PostgreSQL</td><td>Transactional store for every service. Tenants are separated by schema, not by database.</td></tr><tr><td>Kafka</td><td>Asynchronous events between services, for example tenant creation. Runs in KRaft mode.</td></tr><tr><td>Redis</td><td>Caching and transient state, including the gateway's token revocation list.</td></tr><tr><td>MinIO</td><td>S3-compatible object storage behind File Store.</td></tr><tr><td>HashiCorp Vault</td><td>Transit encryption for PII fields, with one key per tenant, and signing operations.</td></tr></tbody></table>

## Request Lifecycle

The sequence below shows an authenticated API call from a portal to a tenant-scoped service.

<figure><img src="../../.gitbook/assets/design-architecture-solution-architecture-2.png" alt=""><figcaption></figcaption></figure>

#### 1. Authenticate with Keycloak

The client signs the user in to the tenant's Keycloak realm and receives a JSON Web Token (JWT) access token. The realm name is the tenant code, so the token's issuer (`.../realms/<TENANT-CODE>`) identifies the tenant.

#### 2. Verify the token at the gateway

The `dynamic-jwt` plugin extracts the realm from the token's issuer, fetches that realm's signing keys (JSON Web Key Set, JWKS) from Keycloak's in-cluster uniform resource locator (URL), caches them, and verifies the signature. Requests without a valid token get `401`.

#### 3. Check revocation

The `token-revocation` plugin looks the token's session up in a Redis denylist. A `POST` to a path whose last segment is `logout` adds the session to the list. If Redis is unreachable, the plugin denies the request.

#### 4. Enrich headers and resolve the tenant

The `header-enrichment` plugin sets trusted headers on the upstream request:

<table><thead><tr><th width="257.4453125">Header</th><th>Source</th></tr></thead><tbody><tr><td><code>X-Tenant-ID</code></td><td>The token's <code>tenant</code> or <code>realm</code> claim, otherwise the realm in the issuer URL. Falls back to configured request headers, then the host's subdomain, then a configured default.</td></tr><tr><td><code>X-User-ID</code></td><td>The token's <code>sub</code> claim, which holds the Keycloak user identifier (ID). Services use it for audit fields.</td></tr><tr><td><code>X-Kong-Request-Id</code></td><td>Kong's request ID, for correlation.</td></tr><tr><td><code>X-Time-Stamp</code></td><td>Trusted server-side request time (epoch milliseconds).</td></tr><tr><td><code>X-JWT-*</code>, <code>X-JWT-realm-roles</code></td><td>Individual token claims and the user's realm roles.</td></tr></tbody></table>

Because the gateway derives these headers from a verified token, callers going through Kong do not need to send `X-User-ID` themselves.

#### 5. Authorise with Keycloak

The `keycloak-rbac` plugin asks Keycloak's Authorisation Services whether this token may perform `<method>` on `<path>`, using a User-Managed Access (UMA) ticket request against the tenant's realm. Keycloak matches the path against the resource uniform resource identifiers (URIs) (including `{id}` templates) defined in the realm. The answer is `allowed`, `denied` (`403`) or `unknown resource` (`404`). Decisions are cached per realm, role set, method and path.

#### 6. Enrich the request body (canonical APIs)

For canonical, envelope-style routes (paths containing `/v3/canonical/`), the `metadata-enrichment` plugin writes the same trusted context into the request's `requestMetadata` block. It runs after authorisation, so only authorised requests are rewritten.

#### 7. Serve from the tenant's schema

The service's tenant filter reads `X-Tenant-ID` and binds it to the request thread. Every database connection borrowed from the pool is pointed at that tenant's schema, so service code never passes the tenant to the persistence layer. When a service calls another service, it forwards `X-Tenant-ID` so the callee does the same.

#### Unauthenticated routes

A small number of routes carry no authentication plugins because they must work before a user can hold a token:

* `/account`, except `POST` and `PUT` on the account config endpoints, so a new tenant and its realm can be created.
* `/keycloak`, so clients can reach the login endpoints.
* `GET` on account config, so a tenant's login screen can load its branding.

Behind the plugin-free `/account` route the Account service applies its own check. Creating, updating and deleting a tenant (`POST /v3/tenants`, `PUT /v3/tenants/{id}` and `DELETE /v3/tenants/{id}`) require a token from the platform realm (`master`) that carries the `SUPERADMIN` role. Tenant search (`GET /v3/tenants`) and self-service registration (`/v3/tenants/registrations`, `/verify` and `/resend`) need no token. Because `/verify` creates a tenant, registration is a token-free way to create one while it is enabled; set `SIGNUP_ENABLED=false` to switch it off.

Any other endpoint can be made public by adding a dedicated, more specific route without the authentication plugins. This is described in API Gateway (Kong).

{% hint style="info" %}
**Warning:** Operational endpoints such as `POST /internal/migrate` are deliberately never routed through Kong. They are reachable only from inside the cluster.
{% endhint %}

### Synchronous and event-driven interactions

DIGIT services use REST for request/response work and Kafka for facts that other services react to in their own time.

<table><thead><tr><th width="141.0390625">Interaction style</th><th width="188.82421875">Used when</th><th>Examples</th></tr></thead><tbody><tr><td>Synchronous REST</td><td>The caller needs an answer to continue</td><td>Billing asks ID Generation for a bill number; a domain service validates an applicant through Individual or a boundary code through Boundary; Workflow transitions</td></tr><tr><td>Asynchronous events (Kafka)</td><td>Several services must react, or the producer must not wait</td><td>Account publishes a tenant-created event on <code>account-migration</code> and every tenant-aware service creates its schema; Billing publishes <code>PAYMENT_CREATE</code> on <code>billing-create-payment</code> and the owning domain service advances its workflow (available only with the License &#x26; Permits (LnP) overlay)</td></tr></tbody></table>

Services publish and subscribe through the shared `tracer` platform library, which abstracts the broker. The backend is set by configuration (`PUBSUB_TYPE`), so a service can run against Kafka or Redis Streams; every service in a deployment must use the same one. The library confirms delivery on publish and, on the consumer side, retries a failing message with exponential backoff (three retries by default) before dead-lettering it to the `error-details-indexer-topic`.

<figure><img src="../../.gitbook/assets/design-architecture-solution-architecture-3.png" alt=""><figcaption></figcaption></figure>

Design notes for event consumers:

* **Delivery is at-least-once.** Consumers must tolerate redelivery. For example, the License & Permits payment handler relies on Workflow rejecting a transition whose expected current state has already moved on, and treats that conflict as a benign duplicate.
* **Publishing is not atomic with a database commit.** Unless a service implements an outbox, an event can be lost if publishing fails, or observed before the producer's transaction commits. Design consumers and recovery paths accordingly.
* **There is no request thread.** A consumer has no inbound bearer token or headers to propagate. It must bind the tenant explicitly before touching the database and use endpoints that do not require a user token.

### Deployment Shapes

The same service source can be deployed in three stock shapes, chosen by one manifest per shape:

<table><thead><tr><th width="186.8671875">Shape</th><th width="100.86328125">Containers</th><th>Description</th></tr></thead><tbody><tr><td><code>single-container</code></td><td>1</td><td>All sixteen core services in one Java Virtual Machine (JVM). Lowest footprint; suited to development, evaluation and small deployments.</td></tr><tr><td><code>domain-bundles</code></td><td>4</td><td>Four JVMs along building-block lines: identity, notification, billing and admin.</td></tr><tr><td><code>per-service</code></td><td>16</td><td>Every service in its own pod. Independent scaling and release of each service.</td></tr></tbody></table>

In bundled shapes, inter-service calls stay HTTP over loopback, and every service keeps its standalone path, so moving a service out of a bundle is a configuration change, not a code change. All shapes use the same backbone and the same database, with tenants separated by schema, so switching shapes does not migrate data. For details, see Deployment Shapes.

## Reference Network Topology

For production on a cloud provider, the platform's infrastructure reference separates traffic into four zones:

<table><thead><tr><th width="226.19140625">Zone</th><th>Contents</th></tr></thead><tbody><tr><td>Public subnet</td><td>Cloud load balancer, web application firewall (WAF) or firewall, ingress controller (TLS termination), network address translation (NAT) gateway for egress</td></tr><tr><td>Private subnet</td><td>API gateway and the platform and domain services</td></tr><tr><td>Data and messaging subnet (private)</td><td>PostgreSQL, Kafka, Redis, shared file or object storage, and optionally a data pipeline into an analytical store</td></tr><tr><td>Shared services</td><td>Logging, metrics and tracing</td></tr></tbody></table>

Requests flow from the load balancer through the WAF and ingress to the API gateway and on to the services. Outbound traffic from services leaves through the NAT gateway under explicit egress rules. The reference also allows for a service mesh with mutual TLS between services; this is not part of the stock installation.

## Related Pages

* Multi-Tenancy
* Security & Identity
* Deployment Shapes
* License & Permits: Solution Architecture
