---
description: >-
  How DIGIT 3.0 groups its 16 services into containers, the three stock
  deployment shapes, custom groupings, and how routing stays identical across
  all of them.
---

# Deployment Shapes

## Overview

This page explains the deployment shapes in which DIGIT 3.0 can run: what a modulith bundle is, how the three stock shapes and custom groupings differ, and how to choose between them. It is for architects and platform engineers planning an installation.

DIGIT 3.0 has no fixed deployment shape. The same, unchanged service source can run as 16 independent microservices, as a single Java Virtual Machine (JVM), or as any grouping in between. **Which services share a JVM is declared in one manifest per shape** (`src/bundles/<name>.package.yaml` in the [digit3 repository](https://github.com/digitnxt/digit3)), and every layer is derived from it: the bundle Java Archives (JARs), their Docker images, the Helm charts, and the application programming interface (API) gateway (Kong) routing.

Three shapes are provided out of the box:

| Shape              | Containers       | Service memory      | Manifest                                    | Helmfile                           |
| ------------------ | ---------------- | ------------------- | ------------------------------------------- | ---------------------------------- |
| `single-container` | 1 (`dev-bundle`) | about 0.5 GB        | `dev-bundle.package.yaml`                   | `single-container-helmfile.yaml`   |
| `domain-bundles`   | 4                | about 1.3 GB        | `domain-split.package.yaml`                 | `domain-bundles-helmfile.yaml`     |
| `per-service`      | 16               | about 5 GB          | none (per-service charts are used directly) | `per-service-helmfile.yaml`        |
| custom             | your choice      | depends on grouping | `<name>.package.yaml`                       | `<name>-helmfile.yaml` (generated) |

All shapes sit on the same backbone and the same database, and expose identical external uniform resource locators (URLs). Deploy exactly **one** shape at a time: shapes publish the same ingress paths and Kong prefixes.

### What a modulith bundle is

A **bundle** is a generated Spring Boot application that compiles a chosen set of DIGIT 3.0 services into **one process**. It is not Spring Modulith and not a Maven multi-module reactor; it is a generated aggregate module that depends on each service's plain JAR.

Three principles drive the design:

1. **Services are sealed inputs.** No service source changes to join a bundle. The generator (`src/bundles/generate_bundle.py`) owns every composition concern: paths, properties, migrations and conflicts.
2. **Composition is declarative.** A service catalogue plus one composition manifest per shape is the single source of truth. Generated output is never edited by hand; only tests are hand-written.
3. **External behaviour is identical.** Every service keeps its exact standalone URL (`/billing/v3/...`, `/idgen/v3/...`). A caller, or Kong, cannot tell which shape is serving.

#### How a bundle works

<table><thead><tr><th width="166.66015625">Concern</th><th>How the bundle handles it</th></tr></thead><tbody><tr><td>One application context</td><td>A generated main class component-scans every member's root package and uses fully qualified bean names, so identically named classes across different services do not collide.</td></tr><tr><td>One context path per service</td><td>The servlet context path is blank; each service's controllers are mounted under its standalone path (<code>/idgen</code>, <code>/billing</code>, ...) at the handler-mapping layer. Services that match literal paths in filters read their base path from a property the generator sets.</td></tr><tr><td>Configuration</td><td>Each service's <code>application.properties</code> is imported verbatim, then the manifest's shape-wide <code>bundleDefaults:</code> and the bundle's own <code>overrides:</code> are applied. The generator reports any property on which two services disagree without an override.</td></tr><tr><td>Calls between services</td><td>Remain Hypertext Transfer Protocol (HTTP). Calls between members of the same bundle go over loopback (<code>localhost:8080</code>); calls to another bundle go to its cluster Domain Name System (DNS) name. Pointing a host back at a Kubernetes Service is all it takes to make a call remote again.</td></tr><tr><td>Shared resources</td><td>One Tomcat, one port, one database connection pool, one Kafka client set and one Redis client, instead of one per service.</td></tr><tr><td>Database migrations</td><td>Each service's Structured Query Language (SQL) is copied into a bundle-private tree. A combined init-container image (<code>&#x3C;bundle>-db</code>) runs one Flyway migration per service against the public schema, each with its own history table. Inside the JAR, the same tree serves tenant-schema migrations.</td></tr><tr><td>Images</td><td>Two images per bundle, always tagged as a pair: the app image (<code>egovio/&#x3C;bundle></code>) and the migration image (<code>egovio/&#x3C;bundle>-db</code>), both built from the same source tree so that code and schema cannot disagree.</td></tr></tbody></table>

In measurements of proportional set size (taken on 03/09/2026 with Java Development Kit 25, with the services idle after start-up), 16 standalone JVMs use about 5,044 MB, while the 16-service bundle uses about 532 MB, roughly one tenth of the memory. The savings come from Spring, Tomcat, the just-in-time (JIT) code cache, garbage-collection overhead and connection pools being paid for once instead of sixteen times.

The `notify` service is deliberately not bundled. It requires JVM preview features and shares no platform libraries. The stock shapes do not install it; if you run Notify, run it as its own process.

## Stock Shapes

#### `single-container`

All 16 services run in one JVM, the `dev-bundle`. This is the smallest footprint and the recommended starting point.

<figure><img src="../../.gitbook/assets/design-architecture-deployment-shapes-1.png" alt=""><figcaption></figcaption></figure>

#### `domain-bundles`

Four JVMs along building-block lines. You can scale and restart each bundle independently.

<table><thead><tr><th width="272.73828125">Bundle</th><th>Services</th></tr></thead><tbody><tr><td><code>identity-bundle</code></td><td>otp, individual, employee, account</td></tr><tr><td><code>notification-bundle</code></td><td>template-config, notification, url-shortener</td></tr><tr><td><code>billing-bundle</code></td><td>billing, apportion, pg-service</td></tr><tr><td><code>admin-bundle</code></td><td>idgen, localization, workflow, registry, filestore, boundary</td></tr></tbody></table>

Every bundle consumes tenant-created events under its own consumer group and migrates only its own services' tables; a tenant is complete only when all four have done so.

<figure><img src="../../.gitbook/assets/design-architecture-deployment-shapes-2.png" alt=""><figcaption></figcaption></figure>

#### `per-service`

Each service runs in its own pod, with its own chart and migration init container. This is the classic microservices layout and needs the most memory.

<figure><img src="../../.gitbook/assets/design-architecture-deployment-shapes-3.png" alt=""><figcaption></figcaption></figure>

### Custom groupings

The stock shapes are three points on a spectrum. **Any partition of the catalogue is valid**: write a manifest with your own `bundles:` list, and the generators produce the bundle modules, images, charts, helmfile and Kong routing. Rules:

* A service is in at most one bundle.
* A service in no bundle runs standalone from its per-service chart.
* `boundary` is kept last in whichever bundle includes it, because `include:` order is migration order and its PostGIS migration fails fast on a database without the extension.

Moving a service between bundles, peeling one out to run standalone, or re-absorbing it are all manifest edits followed by regeneration and redeployment. See [Custom Bundling](../../deploy/setup-digit/custom-bundling.md).

### How routing stays the same in every shape

Three mechanisms keep every shape externally identical.

<table><thead><tr><th width="168.0234375">Mechanism</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Ingress paths</strong></td><td>Every chart (per-service or bundle) publishes its context paths through ingress-nginx, and every path points at Kong's proxy (<code>kong-kong-proxy:8000</code>). A bundle's chart carries all of its members' paths. This is why two shapes cannot run side by side: they publish the same paths.</td></tr><tr><td><strong>Kong upstreams</strong></td><td>Kong's bootstrap script (<code>src/services/kong/setup.py</code>) reads the same manifest and points each service's upstream at the Service that hosts it: <code>http://&#x3C;bundle>.egov.svc.cluster.local:8080</code> for a bundled service, or the per-service DNS name otherwise. Routes and plugins never change between shapes, so the Kong image is never rebuilt.</td></tr><tr><td><strong><code>egov-service-host</code> map</strong></td><td>A ConfigMap that tells each service where to find the others. It is generated from the manifest into <code>environments/generated/&#x3C;shape>-service-hosts.yaml</code>: every bundled service's key points at its bundle (for example, <code>idgen: http://admin-bundle.egov.svc.cluster.local:8080/</code>), and a standalone service keeps its own name.</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-architecture-deployment-shapes-4.png" alt=""><figcaption></figcaption></figure>

Because Kafka consumers, internal calls and routing all follow the manifest, switching shape is a redeployment, not a data migration. Every shape uses the same default `postgres` database with tenants separated by schema, so data remains in place when you switch.

## Backbone Components

The backbone is identical in every shape. It is deployed once, before any shape. Keycloak and Kong are the exception: they are part of each shape's Helmfile, so they are deployed with the shape rather than with the backbone.

<table><thead><tr><th width="176.1796875">Component</th><th width="157.6953125">Namespace</th><th>Role</th></tr></thead><tbody><tr><td><code>cluster-configs</code></td><td><code>egov</code> and others</td><td>Namespaces, the <code>egov-config</code> and <code>egov-service-host</code> ConfigMaps, and every Secret rendered from the encrypted secrets file. Deployed first.</td></tr><tr><td>cert-manager</td><td><code>cert-manager</code></td><td>Transport Layer Security (TLS) certificates from Let's Encrypt (staging and production ClusterIssuers, HTTP-01 challenge).</td></tr><tr><td>ingress-nginx</td><td><code>backbone</code></td><td>Ingress controller; receives the node's Internet Protocol (IP) on ports 80 and 443.</td></tr><tr><td>PostgreSQL (<code>postgresql-lts</code>)</td><td><code>egov</code></td><td>The shared database. Tenants are separated by schema.</td></tr><tr><td>Redis</td><td><code>backbone</code></td><td>Caching.</td></tr><tr><td>Kafka (KRaft, single controller)</td><td><code>backbone</code></td><td>Events, including the tenant-created event that drives tenant-schema migrations.</td></tr><tr><td>MinIO</td><td><code>backbone</code></td><td>S3-compatible object storage for File Store.</td></tr><tr><td>HashiCorp Vault</td><td><code>vault</code></td><td>Transit encryption for personally identifiable information (PII), with a per-tenant key. Enabled by default; the installer can skip it (<code>--skip-vault</code>).</td></tr><tr><td>Keycloak</td><td><code>keycloak</code></td><td>Identity provider; one realm per tenant. Deployed with each shape.</td></tr><tr><td>Kong (<code>gateway-kong</code>)</td><td><code>egov</code></td><td>API gateway; authorises every request against Keycloak. Deployed with each shape.</td></tr></tbody></table>

See Solution Architecture, Security & Identity and API Gateway (Kong).

### Choosing a shape

| Consideration         | single-container                         | domain-bundles            | per-service             |
| --------------------- | ---------------------------------------- | ------------------------- | ----------------------- |
| Memory footprint      | Lowest                                   | Low                       | Highest                 |
| Containers to operate | 1                                        | 4                         | 16                      |
| Independent scaling   | None: scale the whole platform           | Per domain group          | Per service             |
| Failure isolation     | One JVM: a crash affects every service   | Per domain group          | Per service             |
| Independent releases  | One image for everything                 | Per bundle                | Per service             |
| Start-up              | One init container migrates all services | Four init containers      | Sixteen init containers |
| Local image build     | Supported (`05-build.sh`)                | Supported (`05-build.sh`) | Published images only   |

<table><thead><tr><th width="172.20703125">Choose</th><th>When</th></tr></thead><tbody><tr><td><code>single-container</code></td><td>Development, demos, evaluations and small deployments; whenever memory is the main constraint.</td></tr><tr><td><code>domain-bundles</code></td><td>You need to scale or restart identity, notification, billing and administration workloads separately, at a fraction of the per-service footprint.</td></tr><tr><td><code>per-service</code></td><td>You need per-service scaling, isolation or release cadence, and have the memory for it.</td></tr><tr><td>Custom</td><td>Your scaling or release boundaries do not match any stock shape, for example peeling one heavily loaded service out of a bundle.</td></tr></tbody></table>

To install a shape, see [Setup](../../deploy/setup-digit/).
