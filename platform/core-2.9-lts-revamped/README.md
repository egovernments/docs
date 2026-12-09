---
description: >-
  Open-source digital infrastructure designed to build scalable public service
  delivery solutions
---

# Introducing DIGIT

**DIGIT** (Digital Infrastructure for Governance and Inclusive Transformation) is a modular, multi-tenant microservices platform. Government agencies use it to deploy citizen-facing services without rebuilding shared infrastructure from scratch. It provides reusable, interoperable building blocks that enable citizen apps, field applications, and admin systems to work together on a shared, trusted infrastructure. It is open source (MIT licence), built on a fully open-source technology stack, and in active deployment in more than 1,000 cities.

DIGIT is designed for scale and multi-tenancy, allowing multiple government departments and agencies to digitise services quickly without building systems from scratch. Developers can use common APIs, services, and configurations to build and deliver reliable, large-scale governance solutions faster.

## Key Capabilities

<table><thead><tr><th width="234.765625">Capability</th><th>What it means for you</th></tr></thead><tbody><tr><td>Auth &#x26; Access Control</td><td>Citizen and employee login, OTP, JWT, and configurable RBAC roles — all handled by shared services. You wire to them; you do not build them.</td></tr><tr><td>Configurable Workflows</td><td>Define multi-step approval chains (verify → approve → issue) in configuration, not code. Each tenant can maintain its own workflow variant independently.</td></tr><tr><td>Async Persistence &#x26; Audit</td><td>Kafka-driven async writes, PII encryption at rest, and a cryptographically signed audit trail are all built into the Persister service.</td></tr><tr><td>Billing &#x26; Payments</td><td>Demand generation, multi-provider payment gateway abstraction, and both online and offline collection registry are available out of the box.</td></tr><tr><td>Analytics Ready</td><td>Every transaction emits events to ElasticSearch with PII stripped. A pre-built DSS dashboard is included. No separate analytics setup required.</td></tr><tr><td>Multi-tenant &#x26; Multi-language</td><td>Run multiple agencies on one deployment. Each configures its own master data, boundaries, workflows, and language support independently.</td></tr><tr><td>Multi-channel UI</td><td>React web, Flutter mobile, and WhatsApp chatbot all consume the same APIs. Build once for web; mobile and chatbot adapters are already available.</td></tr><tr><td>Open, No Vendor Lock-in</td><td>MIT licensed. Built on Kubernetes, Kafka, PostgreSQL, ElasticSearch, Spring Boot, and React. You own the deployment and the data.</td></tr></tbody></table>

## Get Started

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Quickstart</strong></td><td>Get started in 5 minutes</td><td><a href="deploy/quick-install-digit.md">quick-install-digit.md</a></td></tr><tr><td><strong>Build on DIGIT</strong></td><td>Start building services on DIGIT</td><td><a href="https://app.gitbook.com/s/051YseixNq69PlJkCdKt/build">Build</a></td></tr><tr><td><strong>Deploy</strong></td><td>Learn how to install and deploy the DIGIT platform</td><td><a href="deploy/installation-guide/digit-deployment/full-deployment/deploy-digit.md">deploy-digit.md</a></td></tr><tr><td><strong>Deep DIVE</strong></td><td>Explore DIGIT architecture and platform concepts</td><td><a href="https://app.gitbook.com/s/051YseixNq69PlJkCdKt/deep-dive">Deep Dive</a></td></tr></tbody></table>

***
