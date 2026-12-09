---
description: >-
  How DIGIT 3.0 isolates tenants with a Keycloak realm and a PostgreSQL schema
  each, how a tenant is created, and who administers what.
---

# Multi-Tenancy

## Overview

DIGIT 3.0 is multi-tenant: one installation serves many organisations (departments, cities, agencies) while keeping their identities, configuration and data apart. This page explains the tenancy model, how a tenant is created, and the administrative roles involved. It is for architects planning a shared deployment and developers building tenant-aware services.

A **tenant** is an organisation that delivers services on the platform. Each tenant has:

<table><thead><tr><th width="159.6015625">Isolation boundary</th><th>Implementation</th></tr></thead><tbody><tr><td>Identity</td><td>Its own Keycloak realm. The realm name is the tenant code. Users, roles, clients and authorisation policies are per realm.</td></tr><tr><td>Data</td><td>Its own PostgreSQL schema in every tenant-aware service, named after the tenant code.</td></tr><tr><td>Configuration</td><td>Tenant-scoped master data, workflows, identifier (ID) formats, localisation messages, templates, registry schemas and billing configuration, all stored in the tenant's schemas.</td></tr><tr><td>Request context</td><td>The <code>X-Tenant-ID</code> header, set by the application programming interface (API) gateway from the verified token.</td></tr></tbody></table>

Tenant codes are uppercase and derived from the tenant name when the tenant is created (for example, `My Tenant` becomes `MYTENANT`). Because the code is used as a schema name, it is limited to 63 bytes.

### Schema-per-tenant isolation

All services share one PostgreSQL database. Each tenant-aware service keeps its tables in:

* the **`public` schema**, for platform-level data and the service's own migration history, and
* one **schema per tenant**, holding that tenant's business data.

<figure><img src="../../.gitbook/assets/design-architecture-multi-tenancy-1.png" alt=""><figcaption></figcaption></figure>

The shared `tenant-migration` library provides this behaviour to every service:

* A **tenant filter** reads `X-Tenant-ID` and binds it to the request thread.
* A **tenant-aware DataSource** sets the PostgreSQL `search_path` to the tenant's schema each time a connection leaves the pool. Service code and Structured Query Language (SQL) never pass the tenant explicitly.
* The library opens no transactions of its own, so `@Transactional` semantics are unchanged.

{% hint style="info" %}
**Warning:** Work done off the request thread (asynchronous tasks, schedulers, event consumers) has no tenant bound and would hit `public`. Services must bind the tenant explicitly for such work. Calling another service does not carry the tenant either: forward the `X-Tenant-ID` header.
{% endhint %}

## Tenant creation

A tenant is created with one call to the Account service. The call creates the tenant record, provisions its Keycloak realm and first administrator, and publishes an event that every tenant-aware service turns into the tenant's schema.

<figure><img src="../../.gitbook/assets/design-architecture-multi-tenancy-2.png" alt=""><figcaption></figcaption></figure>

Key properties of this flow:

* **The realm carries authorisation.** The resources and permissions that the gateway's `keycloak-rbac` plugin evaluates are imported into the realm when the tenant is created, so there is no separate rule registry to seed.
* **Schema creation is asynchronous.** The tenant is usable only once every tenant-aware service has consumed the event. In the stock installation, that is all sixteen catalogue services (Account included), each recording its migrations in its own history table (`<service>_schema`) inside the tenant schema.
* **Late-joining services backfill.** A service that subscribes with a new consumer group replays the topic from the oldest retained event, so it creates schemas for existing tenants as far back as Kafka retention reaches.
* **Direct migration is available.** `POST /internal/migrate` with `X-Tenant-ID` migrates one tenant in one service (or in every member of a bundle) without an event. It is idempotent and is never exposed through the gateway.

For the operational procedure, see Tenant Onboarding.

{% hint style="info" %}
**Note:** Deploy-time init containers migrate only the `public` schema. When a new release adds migrations, existing tenant schemas are not migrated automatically: run `POST /internal/migrate` for each existing tenant in each affected service (or once per bundle in a bundled shape).
{% endhint %}

## Administrative Roles

The multi-tenancy model defines three administrative actors with nested scopes:

<table><thead><tr><th width="149.88671875">Actor</th><th width="189.3125">Created by</th><th>Scope</th></tr></thead><tbody><tr><td>Platform administrator</td><td>Initial installation</td><td>Adds other platform administrators; approves service provider registrations; manages platform-level shared services, reference data and shared registries.</td></tr><tr><td>Service provider administrator</td><td>Approval by a platform administrator</td><td>Manages employees; configures provider-level shared services, reference data and registries; can set up the tenant's own authentication provider (for example Google or a custom Keycloak).</td></tr><tr><td>Service administrator</td><td>Assignment by a service provider administrator, per service</td><td>Configures service-level shared services, reference data, registries and individual service definitions.</td></tr></tbody></table>

In the current implementation, the administrator created together with a tenant receives the `SUPERUSER` and `ADMIN` realm roles in that tenant's realm.

### Configured and custom services

DIGIT separates what business users can configure from what developers extend.

<table><thead><tr><th width="168.48828125">Type</th><th width="217.83203125">What it is</th><th>Typical contents</th></tr></thead><tbody><tr><td>Configured service</td><td>A service defined entirely through platform configuration</td><td>Forms (UI schemas and layouts), validation rules, service charges, required documents, reference data, workflows, notifications, Portable Document Format (PDF) output formats, certificates, extensions</td></tr><tr><td>Custom service</td><td>An external implementation integrated with the platform</td><td>Domain logic and APIs, using platform services for identity, data, workflow, billing and documents</td></tr></tbody></table>

Registries follow the same split: **configured registries** are defined by a JavaScript Object Notation (JSON) schema with validation rules, access controls, indexes and constraints in the Registry service; **custom registries** are external services or APIs.

The extensibility model supports custom logic at every level: validator extensions, data connectors, webhooks and callbacks, custom workflow handlers and pluggable authentication providers.

## Related Pages

* Solution Architecture
* Data Architecture
* Account service
* Users, Roles & Access
