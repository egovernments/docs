# Employee

## Overview

The Employee service manages a tenant's employees: their records, onboarding, activation status and the boundaries each one is responsible for. This page is for architects and implementers who set up staff for a tenant or integrate with employee data.

{% hint style="info" %}
**Full reference:** [Employee service README](https://github.com/digitnxt/digit3/blob/master/src/services/employee/README.md) ·&#x20;

**Application programming interface (API) specification:** [Employee](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/employee.md)
{% endhint %}

Employee provides employee master data and jurisdiction management for DIGIT services. An employee record can link to a Keycloak user (`userId`) and to an individual (`individualId`). Jurisdictions assign the employee to boundaries from the Boundary service. Employee codes come from the ID Generation service.

### Key capabilities

* Create, search, get, update, patch and delete employees.
* One-call onboarding that creates the Keycloak user, the individual and the employee together. Onboarding always requires a bearer token, which the service forwards so that Keycloak enforces the caller's permissions.
* Deactivate and reactivate employees.
* Create, search, get and update jurisdictions for an employee.
* Employee code generation through ID Generation (template `EmployeeCode` by default).
* Jurisdiction validation and enrichment through Boundary.
* Optional validation against Individual and Keycloak.
* Lifecycle events for employees and jurisdictions.
* Schema-per-tenant support and canonical APIs.

## Architecture

<table><thead><tr><th width="130.796875">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL</td></tr><tr><td>Events</td><td><code>employee-create-employee</code>, <code>employee-update-employee</code>, <code>employee-delete-employee</code>, <code>employee-create-jurisdiction</code>, <code>employee-update-jurisdiction</code></td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-services-employee-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

### API Contract Link

* API specification: [Employee](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/employee.md)
* Service reference: [Employee service README](https://github.com/digitnxt/digit3/blob/master/src/services/employee/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Writes also require `X-User-ID`.

<table><thead><tr><th width="123.8828125">Method</th><th width="371.52734375">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/employee/v3/employees</code></td><td>Create employees</td></tr><tr><td><code>GET</code></td><td><code>/employee/v3/employees</code></td><td>Search employees</td></tr><tr><td><code>GET</code></td><td><code>/employee/v3/employees/{id}</code></td><td>Get an employee by identifier (ID)</td></tr><tr><td><code>PUT</code></td><td><code>/employee/v3/employees/{id}</code></td><td>Update an employee</td></tr><tr><td><code>PATCH</code></td><td><code>/employee/v3/employees/{id}</code></td><td>Patch an employee</td></tr><tr><td><code>DELETE</code></td><td><code>/employee/v3/employees/{id}</code></td><td>Delete an employee</td></tr><tr><td><code>POST</code></td><td><code>/employee/v3/employees/{id}/deactivate</code></td><td>Deactivate an employee</td></tr><tr><td><code>POST</code></td><td><code>/employee/v3/employees/{id}/reactivate</code></td><td>Reactivate an employee</td></tr><tr><td><code>POST</code></td><td><code>/employee/v3/employees/{employeeId}/jurisdictions</code></td><td>Create a jurisdiction</td></tr><tr><td><code>GET</code></td><td><code>/employee/v3/employees/{employeeId}/jurisdictions</code></td><td>Search jurisdictions</td></tr><tr><td><code>GET</code></td><td><code>/employee/v3/employees/{employeeId}/jurisdictions/{jurisdictionId}</code></td><td>Get a jurisdiction</td></tr><tr><td><code>PUT</code></td><td><code>/employee/v3/employees/{employeeId}/jurisdictions/{jurisdictionId}</code></td><td>Update a jurisdiction</td></tr></tbody></table>

Canonical twins are served under `/employee/v3/canonical/...`.

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/employee/src/main/resources/db/migration` create these tables:

* `employee_v3`
* `employee_jurisdiction_v3`

### DB Schema Diagram

The diagram shows the foreign keys declared in the migrations.

<figure><img src="../../.gitbook/assets/design-services-employee-2.png" alt=""><figcaption></figcaption></figure>

## Configuration

| Property                         | Environment variable              | Default                  | Description                                                                                                                                                       |
| -------------------------------- | --------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`    | `SERVER_CONTEXT_PATH`             | `/employee`              | Service context path                                                                                                                                              |
| `server.port`                    | `SERVER_PORT`                     | `8081`                   | Hypertext Transfer Protocol (HTTP) port when the service runs standalone. Boundary uses the same default port, so change one of them if you run both on one host. |
| `employee.idgen.enabled`         | `IDGEN_ENABLED`                   | `true`                   | Generate employee codes through ID Generation                                                                                                                     |
| `employee.idgen.host`            | `IDGEN_HOST`                      | `http://localhost:8100/` | ID Generation base uniform resource locator (URL)                                                                                                                 |
| `employee.idgen.idgen-name`      | `IDGEN_NAME`                      | `EmployeeCode`           | ID Generation template code                                                                                                                                       |
| `employee.boundary.enabled`      | `BOUNDARY_ENABLED`                | `true`                   | Validate jurisdictions through Boundary                                                                                                                           |
| `employee.boundary.base-url`     | `BOUNDARY_HOST`                   | `http://localhost:8095/` | Boundary base URL                                                                                                                                                 |
| `employee.individual.enabled`    | `INDIVIDUAL_ENABLED`              | `false`                  | Validate individuals                                                                                                                                              |
| `employee.individual.host`       | `INDIVIDUAL_HOST`                 | `http://localhost:8086/` | Individual base URL                                                                                                                                               |
| `employee.keycloak.enabled`      | `KEYCLOAK_ENABLED`                | `false`                  | Validate Keycloak users                                                                                                                                           |
| `employee.keycloak.client-id`    | `KEYCLOAK_EMPLOYEE_IAM_CLIENT_ID` | empty                    | Service account for read-only realm lookups. Supply its secret through a secret store.                                                                            |
| `employee.pubsub.enabled`        | `PUBSUB_ENABLED`                  | `false`                  | Publish lifecycle events                                                                                                                                          |
| `digit.tenant-migration.enabled` | `TENANT_MIGRATION_ENABLED`        | `false`                  | Schema-per-tenant separation                                                                                                                                      |

### Dependencies

<table><thead><tr><th width="143.828125">Direction</th><th width="163.828125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Upstream</td><td>ID Generation</td><td>Optional but recommended, for employee codes</td></tr><tr><td>Upstream</td><td>Boundary</td><td>Optional but recommended, for jurisdiction validation</td></tr><tr><td>Upstream</td><td>Individual</td><td>Optional</td></tr><tr><td>Infrastructure</td><td>Keycloak</td><td>Optional, for user validation and lookups</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning uses <code>account-migration</code>.</td></tr></tbody></table>

### Deployment Notes

* Employee belongs to the **identity** domain: `identity-bundle` in domain-bundles, `dev-bundle` in single-container. In the domain-bundles shape, its ID Generation and Boundary calls go to `admin-bundle`.
* The DIGIT-DevOps charts turn on the Individual and Keycloak integrations (`INDIVIDUAL_ENABLED=true`, `KEYCLOAK_ENABLED=true`) and use the `employee-iam-client` service account, whose secret Account stamps into each new tenant realm.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /employee/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.
* Each tenant needs an ID Generation template for employee codes, unless callers always send `code`.
* In the bundle shapes, set `INDIVIDUAL_HOST=http://localhost:8080/` on the bundle that runs Employee. The bundle manifests do not override `employee.individual.host`; without this setting, Employee calls the standalone default `localhost:8086` and onboarding fails with `DOWNSTREAM_ERROR: failed to validate individual ID`.

## Related Pages

* [Users, Roles & Access](../../deploy/configure-digit/users-roles-and-access.md)
* [Boundary configuration](../../deploy/configure-digit/boundary.md)
* [ID Generation configuration](../../deploy/configure-digit/id-generation.md)
* [Boundary](boundary.md) · [Individual](individual.md) · [ID Generation](id-generation.md)
