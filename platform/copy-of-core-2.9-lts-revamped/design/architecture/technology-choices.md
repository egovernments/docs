# Technology Choices

## Overview

This page lists the technologies that make up a DIGIT 3.0 installation today, and the technology patterns and candidate technologies that the platform's design principles recommend. It is for architects evaluating DIGIT and engineers choosing tools for services built on it.

DIGIT 3.0's choices follow three rules drawn from its design principles:

* **Open source and open standards.** Every component in the stock installation is open source, and application programming interfaces (APIs) are described with OpenAPI.
* **Proven, widely operated components.** Identity, gateway, messaging, storage and secrets are delegated to established projects (Keycloak, Kong, Kafka, PostgreSQL, Vault) rather than re-implemented.
* **No vendor lock-in.** The installation runs on any Kubernetes cluster, uses S3-compatible storage and needs no cloud-specific key management.

### The stack that ships today

#### Platform services

<table><thead><tr><th width="227.51953125">Area</th><th>Technology</th></tr></thead><tbody><tr><td>Language and runtime</td><td>Java 25</td></tr><tr><td>Framework</td><td>Spring Boot 4</td></tr><tr><td>Build</td><td>Maven</td></tr><tr><td>Shared platform libraries</td><td><code>tracer</code>, for Hypertext Transfer Protocol (HTTP), pub/sub and observability conventions; <code>tenant-migration</code>, for schema-per-tenant routing and migrations; <code>digit-client</code>, a client library for platform APIs</td></tr><tr><td>Database migrations</td><td>Flyway, run by init containers and by the <code>tenant-migration</code> library</td></tr><tr><td>API style</td><td>Representational State Transfer (REST) over JavaScript Object Notation (JSON), specified with OpenAPI 3; canonical envelope APIs (<code>requestMetadata</code> and <code>data</code>) alongside header-based APIs</td></tr><tr><td>Health and metrics</td><td>Spring Boot Actuator health, metrics and Prometheus endpoints</td></tr><tr><td>Tracing</td><td>OpenTelemetry, with export to a collector where one is configured</td></tr></tbody></table>

#### Runtime and infrastructure

<table><thead><tr><th width="207.65625">Component</th><th width="258.109375">Technology</th><th>Role</th></tr></thead><tbody><tr><td>Container orchestration</td><td>Kubernetes (single-node k3s is the tested reference)</td><td>Runs all services and backbone components</td></tr><tr><td>Packaging and deployment</td><td>Helm charts and helmfile</td><td>One chart per service or bundle; one helmfile per deployment shape</td></tr><tr><td>Ingress</td><td>ingress-nginx</td><td>HTTP(S) entry point and Transport Layer Security (TLS) termination</td></tr><tr><td>Certificates</td><td>cert-manager</td><td>Automatic TLS certificates, for example from Let's Encrypt</td></tr><tr><td>API gateway</td><td>Kong, with DIGIT's custom Lua plugins (<code>dynamic-jwt</code>, <code>token-revocation</code>, <code>header-enrichment</code>, <code>keycloak-rbac</code>, <code>metadata-enrichment</code>)</td><td>Routing, token verification, authorisation and request enrichment</td></tr><tr><td>Identity and authorisation</td><td>Keycloak</td><td>OAuth 2.0 / OpenID Connect, one realm per tenant, Authorization Services for API permissions</td></tr><tr><td>Relational database</td><td>PostgreSQL, with PostGIS for boundary geometry</td><td>Transactional data, schema per tenant</td></tr><tr><td>Messaging</td><td>Apache Kafka (KRaft mode)</td><td>Asynchronous events</td></tr><tr><td>Cache</td><td>Redis</td><td>Caching and the gateway's token revocation list</td></tr><tr><td>Object storage</td><td>MinIO (S3-compatible)</td><td>Documents and generated files</td></tr><tr><td>Secrets and cryptography</td><td>HashiCorp Vault (Transit engine, AppRole authentication)</td><td>personally identifiable information (PII) field encryption and signing, with per-tenant keys</td></tr><tr><td>Deployment secrets</td><td>SOPS with age</td><td>Encrypted, per-environment credential files</td></tr><tr><td>Images</td><td>Docker images published to Docker Hub (<code>egovio/*</code>)</td><td>One application image and one database-migration image per service or bundle</td></tr></tbody></table>

#### Deployment shapes

The same Java services can be composed into bundles by a manifest-driven generator, so the stack above runs as one Java Virtual Machine (JVM), four domain bundles or one pod per service. See Deployment Shapes.

#### Front ends

The platform's planned first-party applications (Console, Studio, Citizen, Workbench and Dashboard) are specified for Flutter. The License & Permits reference implementation uses React, TypeScript and Vite for its portals. Front ends are independent of the backend stack: any client that can perform OpenID Connect sign-in and call REST APIs can be used.

### Technology patterns by principle

The design principles each translate into technology patterns and a set of open source candidates. The tables below summarise them. Items marked as shipping are part of the stock installation; the rest are recommended options for deployments and services that need them.

<table><thead><tr><th width="147.28515625">Principle</th><th>Technology patterns</th><th>Candidate technologies</th></tr></thead><tbody><tr><td>Secure and privacy-protective</td><td>Centralised identity and access management (IAM); service-specific scopes; decentralised credential issuance; centralised vault; centralised logging; credential status registry; API gateway plus service mesh</td><td>Keycloak (shipping), Kong (shipping), HashiCorp Vault (shipping); OID4VC, decentralised identifier (DID) and verifiable credential (VC); StatusList2021; Elasticsearch, Logstash and Kibana (ELK) or Loki; Istio or Linkerd</td></tr><tr><td>Single source of truth</td><td>Master data management; event-driven architecture; event sourcing; Command Query Responsibility Segregation (CQRS); data lineage; data governance</td><td>PostgreSQL (shipping), Kafka (shipping); JSON Schema, Avro or Protocol Buffers; OpenLineage, Apache Atlas, DataHub, OpenMetadata; Apache NiFi</td></tr><tr><td>Reliable and cost-effective</td><td>Fault tolerance; circuit breakers; observability; autoscaling; load shedding; health checks</td><td>Resilience4j; Prometheus and Grafana; OpenTelemetry, Jaeger; Kubernetes and Kubernetes Event-driven Autoscaling (KEDA); Envoy or NGINX</td></tr><tr><td>Scalable and performant</td><td>Asynchronous processing; message queues; load balancing; caching; circuit breaker and bulkhead; autoscaling</td><td>Kafka and Redis (shipping); NGINX, HAProxy or Traefik; Kubernetes; JMeter or Gatling for load testing</td></tr><tr><td>User-centred and inclusive</td><td>Multi-modal interfaces; Web Content Accessibility Guidelines (WCAG) 2.1 accessibility; localisation and internationalisation; progressive enhancement</td><td>Localization service (shipping); i18next; axe-core and WAVE; Web Speech API</td></tr><tr><td>Observable and transparent</td><td>Business metrics instrumentation; citizen feedback loops; outcome-based reporting</td><td>Grafana, Metabase, Apache Superset</td></tr><tr><td>Interoperable</td><td>REST APIs; OpenAPI definitions; GraphQL; gRPC with Protocol Buffers; schema registry; API gateway</td><td>OpenAPI 3 (shipping), Kong (shipping); gRPC; Apicurio or Confluent Schema Registry</td></tr><tr><td>Open source</td><td>Distributed governance; public continuous integration and continuous delivery (CI/CD); InnerSource; modular architecture</td><td>GitHub and GitHub Actions</td></tr><tr><td>Modular and evolvable</td><td>Microservices; API gateway for routing and versioning; event-driven architecture; plugin architecture; strangler pattern</td><td>Docker and Kubernetes (shipping), Kong (shipping); manifest-driven bundling (shipping)</td></tr><tr><td>Configuration-first and extensible</td><td>Declarative configuration; low-code tools; plugin architecture; templates</td><td>Workflow, Registry and template configuration APIs (shipping); Master Data Management Service (MDMS) v2 (installed alongside where needed); DIGIT command-line interface (CLI) (shipping)</td></tr><tr><td>Intelligent</td><td>Conversational and voice interfaces; multi-modal user interfaces (UIs); real-time monitoring and alerting; data fusion and analytics</td><td>Bhashini and other speech toolkits; QGIS; Apache NiFi; Metabase</td></tr></tbody></table>

<details>

<summary>Reference technology architecture (target state)</summary>

The platform's reference technology architecture organises these patterns into layers. It describes the target state that the shipping stack is converging on, not a list of installed components.

| Layer              | Target technologies                                                                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Foundation         | Kubernetes and Docker; microservices with an optional service mesh; Kafka for events; public CI/CD; strangler pattern for legacy migration                                           |
| Security framework | OAuth 2.0 and OpenID Connect (OIDC) with Keycloak; service-specific scopes; OID4VC, DID and VC with StatusList2021; HashiCorp Vault; API gateway with web application firewall (WAF) |
| Data layer         | PostgreSQL (and a document store where needed); master data management; CQRS and event sourcing where appropriate; Redis; data lineage tooling                                       |
| Integration        | REST and OpenAPI; gRPC where performance requires; schema registry; Kafka for streams                                                                                                |
| Resilience         | Circuit breakers and bulkheads; autoscaling; load balancing and load shedding; health checks; asynchronous processing                                                                |
| Observability      | Prometheus and Grafana; centralised logging (ELK or Loki); OpenTelemetry tracing with Jaeger or Zipkin; alerting; audit logging; outcome dashboards                                  |
| User experience    | Accessible front ends (WCAG 2.1); multilingual support; multi-modal and conversational interfaces                                                                                    |
| Extensibility      | Declarative configuration; plugins; low-code options; templates                                                                                                                      |
| Development        | Version control with InnerSource practices; automated testing at every level; performance testing                                                                                    |

</details>

## Related Pages

* Design Principles
* Solution Architecture
* Prerequisites
