# Build Your Own Service

## Overview

This page generalises the License & Permits (LnP) implementation into a pattern you can apply to a new public service, such as registrations, inspections or grievances. It covers what to reuse from the platform and what to build, how to onboard tenants, route application programming interface (API) calls through Kong, isolate tenant data and use events, and ends with a design checklist. It is for architects and developers starting a new domain service on DIGIT 3.0.

## Pre-requisites

* A running DIGIT 3.0 installation with the platform services your domain needs. See Quick Install.
* A tenant created through the platform Account service. Your service onboards an existing tenant; it never creates one.
* Familiarity with the License & Permits: Platform Integration reference implementation.

## Use Cases

* Design a new public-service application, such as registrations, inspections or grievances.
* Decide what to reuse from the platform and what to build in a domain service.
* Check a service design against the design checklist before building it.

#### The pattern

<figure><img src="../../.gitbook/assets/image (816).png" alt=""><figcaption></figcaption></figure>

Every domain service on DIGIT 3.0 has the same shape:

<table><thead><tr><th width="235.17578125">Part</th><th>Responsibility</th></tr></thead><tbody><tr><td><strong>Domain user interface (UI)</strong></td><td>Presents the user journey. Renders forms from stored definitions. Authenticates users with Keycloak. Calls the domain backend for every business action.</td></tr><tr><td><strong>Domain backend</strong></td><td>Owns the business operation: authorises it, validates the data, applies domain rules and coordinates workflow, fees, documents and credentials. Owns the application data.</td></tr><tr><td><strong>Selected platform services</strong></td><td>Supply the supporting capabilities the domain needs. Only the services the domain's operations require are connected.</td></tr><tr><td><strong>Backbone</strong></td><td>Kafka for events, Keycloak for identity, Vault for keys and signing, Redis for caching, plus observability.</td></tr></tbody></table>

The main business path is **domain UI → domain backend → selected platform APIs**. The browser may call platform APIs directly for configuration, reference data, payment initiation and read views where permissions allow, but these calls never replace backend validation of a business action.

{% hint style="info" %}
**Note:** Following the pattern does not mean the LnP backend supports a new domain without changes. Configuration alone is enough only where LnP's application model already fits your use case: configurable certificate types, each with a form, workflow, fees, a Portable Document Format (PDF) document and a credential. Otherwise, build your own domain backend using the same pattern.
{% endhint %}

#### Reuse versus build

| Capability                        | Reuse from DIGIT 3.0                                                                   | Build in your service                                              |
| --------------------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Tenants, users and sign-in        | Account, Keycloak realms, one-time password (OTP)                                      | Nothing; use the tenant's realm                                    |
| Authentication and API protection | Kong with `dynamic-jwt`, `header-enrichment` and, where applicable, `keycloak-rbac`    | Ownership and business-rule authorisation                          |
| People, institutions, staff       | Individual, Registry, Employee                                                         | References to their identifiers and role snapshots on your records |
| Geography                         | Boundary                                                                               | Validation that the selected boundary fits your rules              |
| Process state                     | Workflow                                                                               | The orchestration of side effects around transitions               |
| Identifiers                       | ID Generation                                                                          | Idempotent handling so retries do not create duplicate records     |
| Reference data and menus          | Master Data Management Service (MDMS) v2                                               | Your domain's master data entries                                  |
| Translations                      | Localization                                                                           | Your message keys                                                  |
| Documents                         | File Store                                                                             | Document categories and references on your records                 |
| Fees and payment                  | Billing, Payment Gateway, Apportion (and Calculator, from LnP, if rule-based fees fit) | Fee rules and the reaction to the payment event                    |
| Notifications                     | Notification, Template Config                                                          | The decision when to notify and with what data                     |
| Forms                             | Schema Registry (from LnP), or your own definitions                                    | Authoritative validation against a pinned schema version           |
| Certificates and credentials      | PDF and Credential services (from LnP)                                                 | When issuance is allowed and how failures are recovered            |
| Domain data and lifecycle         | Not provided                                                                           | **Your backend owns this**                                         |

## Steps

#### 1. Model the domain

Start with the domain's actors, data, permissions and lifecycle. Decide which entities your service owns and which it references in platform registries (for example: applicants in Individual, institutions in Registry, locations in Boundary).

#### 2. Define the UI-to-backend contract

Design the business API your UI calls. Keep business actions (apply, act, approve, issue) on your backend. Decide explicitly which reads and configuration calls may go from the browser straight to platform services.

#### 3. Configure, then code

Define forms and pinned schema versions, workflow states and transitions, boundary hierarchy and level, fee rules, identifier (ID) formats, and document and credential templates as configuration in the owning services. Write code only for the rules configuration cannot express.

#### 4. Connect only what you need

Add a client adapter per platform service your operations require. For example, an inspection service might use Workflow, Boundary and File Store, and need Billing, Payment Gateway and credentials only if the inspection process involves fees or certificates.

#### 5. Design for failure

Define failure recovery, retry and idempotency behaviour, transaction boundaries, tenant isolation and routing before you build. A local rollback never undoes a remote Workflow transition, a Billing demand or a published event.

#### 6. Add a tenant onboarding endpoint

Tenant creation belongs to the platform; your service only **onboards an existing tenant**. LnP's `POST /license/onboarding/_onboard-tenant` shows the pattern:

<figure><img src="../../.gitbook/assets/design-reference-architecture-building-your-own-service-2.png" alt=""><figcaption></figcaption></figure>

* **Require and forward the caller's token.** Onboarding runs as the tenant administrator; do not mint tokens in the backend for it.
* **Never create the tenant.** Fail if the account does not exist.
* **Make it idempotent and re-runnable.** Every step should tolerate already-existing configuration.
* **Report per-step outcomes.** Abort only on failures that make the rest meaningless (missing tenant, schema creation); record the rest so an operator can repair and re-run.
* **Keep staff provisioning separate.** Provision employees through their own endpoint, with compensation of newly created identities on failure, as LnP's `_provision-employees` does.

#### 7. Configure Kong routing

* **One prefix per service.** Publish your service under its own path prefix, which is also its context path. Kong routes keep the path (`strip_path` off).
* **Authenticate every route.** Attach at least `dynamic-jwt` and `header-enrichment` so your service receives a verified `X-Tenant-ID` and `X-User-ID`. Attach `keycloak-rbac` and declare your endpoints as resources in the realm if you want role-based authorisation at the gateway.
* **Make public routes narrow.** If something must be readable before sign-in (form definitions, fee rules), add anchored, `GET`-only regex routes for exactly those uniform resource locators (URLs), as LnP does, and keep everything else on the authenticated route.
* **Never route operational endpoints.** Keep `/internal/...` endpoints such as tenant migration reachable only inside the cluster.

See API Gateway (Kong) for route and plugin configuration.

#### 8. Use schema-per-tenant storage

Use the platform's `tenant-migration` library so your service behaves like every platform service:

| Do                                                                                                                         | Why                                                                                                                                          |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Add the `tenant-migration` dependency and set `enabled`, `schema-table` (`<service>_schema`) and a pinned `consumer-group` | Your schema is created for every tenant from the `account-migration` event, and the consumer group does not change if the service is renamed |
| Ship migrations as Flyway `V*.sql` files and migrate `public` from an init container                                       | `public` is migrated at deploy time; tenant schemas at runtime                                                                               |
| Disable in-process Flyway                                                                                                  | The init container and the library own migrations                                                                                            |
| Never write `public.` in Structured Query Language (SQL)                                                                   | It bypasses the tenant's `search_path`                                                                                                       |
| Bind the tenant explicitly in async work, schedulers and consumers                                                         | No request filter runs there                                                                                                                 |
| Forward `X-Tenant-ID` on calls to other services                                                                           | The callee needs it to select its schema                                                                                                     |
| Keep network calls outside database transactions                                                                           | A transaction pins a pooled connection for its whole duration                                                                                |

Plan for upgrades: new migrations reach existing tenant schemas only through `POST /internal/migrate` per tenant.

#### 9. Integrate through events

* **Consume platform events instead of polling.** React to Billing's `PAYMENT_CREATE` on `billing-create-payment` to continue your process after payment, as LnP does. This event is available only with the LnP overlay; Billing in the standard DIGIT 3.0 installation does not publish it, so there the continuation after payment must be triggered another way (for example, a manual `PAY_LICENSE_FEE` transition in LnP).
* **Make consumers idempotent.** Expect redelivery. Use a precondition (for example Workflow's expected current state) so a duplicate becomes a harmless conflict.
* **Use system endpoints from consumers.** A consumer has no user token to forward; call endpoints designed for system transitions rather than user-authenticated ones.
* **Let failures reach the messaging library.** Throwing from a consumer triggers retries and then dead-lettering; do not swallow errors you cannot handle.
* **Be explicit about publish guarantees.** If an event must not be lost or must follow a commit, implement an outbox or after-commit publication. LnP documents its lifecycle events as best-effort.
* **Model recovery states.** Give long-running steps explicit pending states and retry endpoints (LnP uses `PAYMENT_SETUP_PENDING` with `_retry-payment-setup` and `ISSUED_DOCUMENT_PENDING` with `_regenerate-documents`).

## Sample Configuration

The Template Config utility shows the `tenant-migration` properties a service sets. Use your own service name in the schema table and consumer group:

```properties
digit.tenant-migration.enabled=${TENANT_MIGRATION_ENABLED:false}
digit.tenant-migration.schema-table=${TENANT_MIGRATION_SCHEMA_TABLE:template_config_schema}
digit.tenant-migration.consumer-group=${TENANT_MIGRATION_CONSUMER_GROUP:template-config}
```

The `schema-table` value must match the table that the database migration init container uses. A wrong value creates a second history table and re-runs every migration.

### Design checklist

<details>

<summary>Domain and contract</summary>

* [ ] Actors, owned data, referenced registries, permissions and lifecycle are documented.
* [ ] Every business action goes through the domain backend; browser-direct platform calls are listed and limited to reads, configuration and payment initiation.
* [ ] Forms are stored as versioned definitions, and the backend validates against the pinned version.
* [ ] Geography is validated server-side, including the ancestor path.
* [ ] Party identifiers (applicants, holders, institutions) are verified against Individual and Registry, and ownership is checked.

</details>

<details>

<summary>Platform integration</summary>

* [ ] Only required platform services are connected, each through one client adapter.
* [ ] Workflow definitions, ID formats, document categories, localisation keys, MDMS data and fee configuration are created by configuration.
* [ ] The service has a Kong route under its own prefix with token verification and header enrichment; public routes are anchored and `GET`-only.
* [ ] Required Keycloak roles, resources and permissions are defined in the realm.

</details>

<details>

<summary>Tenancy and data</summary>

* [ ] The `tenant-migration` library is enabled with a pinned schema table and consumer group.
* [ ] An init container migrates `public`; there is no in-process Flyway and no hard-coded `public.` in SQL.
* [ ] Async work binds the tenant; outbound calls forward `X-Tenant-ID`.
* [ ] An idempotent onboarding endpoint provisions per-tenant configuration and reports per-step outcomes.
* [ ] An upgrade procedure migrates existing tenant schemas.

</details>

<details>

<summary>Reliability and security</summary>

* [ ] Event consumers are idempotent and use system endpoints.
* [ ] Publish guarantees are explicit (outbox or documented best-effort).
* [ ] Long-running steps have recovery states and retry endpoints.
* [ ] Identifier allocation and retries cannot create duplicate business records.
* [ ] Personally identifiable information (PII) is held in platform registries (encrypted by Vault) rather than copied into the domain store.
* [ ] Development defaults (credentials, OTP bypass) are replaced in production configuration.

</details>

## Related Pages

* Develop a Service on DIGIT: build and run a service against the platform.
* Client Libraries: typed clients for platform APIs with header propagation.
* License & Permits: Platform Integration: a complete, working integration.
