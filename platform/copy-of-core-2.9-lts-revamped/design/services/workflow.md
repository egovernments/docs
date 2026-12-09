# Workflow

## Overview

The Workflow service stores process definitions (states, actions and who can take them) and validates every transition of a business entity through that process at runtime. This page is for architects and developers who design approval flows or integrate a domain service with Workflow.

{% hint style="info" %}
**Full reference:** [Workflow service README](https://github.com/digitnxt/digit3/blob/master/src/services/workflow/README.md) ·&#x20;

**Application programming interface (API) specification:** [Workflow](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/workflow.md)
{% endhint %}

Workflow provides configurable process orchestration for DIGIT services. A domain service, such as a License & Permits (LnP) application, defines a process once and then asks Workflow to move each entity through it. Workflow:

* checks the caller's roles and assignment against the action;
* records the transition and the new state;
* returns the next available actions;
* reports counts for inboxes, statuses and service level agreement (SLA) breaches.

#### Key Capabilities

* Process definition versioning: create `v1`, update to a new version, and transition against an explicit version or the latest.
* State types `INITIAL`, `INTERMEDIATE`, `TERMINAL_SUCCESS` and `TERMINAL_FAILURE`, with `slotPercentage` for near-SLA calculations.
* `additionalDetails` on processes, states, actions and transitions.
* Role- and assignee-guarded user transitions, and a token-free system transition API for internal automation.
* `nextActions`, `nextActionDetails` and `transitionHistory` in transition search responses.
* Count API: `inbox`, `status`, `slaBreached` (with `slaType=stateSla` or `processSla`) and `action`.
* Escalation configuration and auto-escalation APIs.
* Events after successful writes, and canonical APIs.

## Architecture

<table><thead><tr><th width="183.2421875">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Data store</td><td>PostgreSQL</td></tr><tr><td>Events</td><td><code>workflow-create-/update-/delete-process</code>, <code>-state</code>, <code>-action</code> and <code>-escalation-config</code> topics, plus <code>workflow-transition</code></td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [Workflow](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/workflow.md)
* Service reference: [Workflow service README](https://github.com/digitnxt/digit3/blob/master/src/services/workflow/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Writes and employee-scoped counts take `X-User-ID`. Role-guarded transition and search paths need an `Authorization` bearer token that carries the caller's roles.

<table><thead><tr><th width="187.5234375">Method</th><th width="304.82421875">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/workflow/v3/process/definition</code></td><td>Create a full process definition</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/process/definition</code></td><td>List process definitions</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/process/definition/{processCode}</code></td><td>Get a process definition by code and version</td></tr><tr><td><code>PUT</code></td><td><code>/workflow/v3/process/definition/{processCode}</code></td><td>Update a definition (creates a new version)</td></tr><tr><td><code>DELETE</code></td><td><code>/workflow/v3/process/definition/{processCode}</code></td><td>Delete a process definition</td></tr><tr><td><code>POST</code>, <code>GET</code></td><td><code>/workflow/v3/process</code></td><td>Create or list process configuration</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>DELETE</code></td><td><code>/workflow/v3/process/code/{processCode}</code></td><td>Get, update or delete process configuration</td></tr><tr><td><code>POST</code>, <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/state</code></td><td>Create or list states</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}</code></td><td>Get, update or delete a state</td></tr><tr><td><code>POST</code>, <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}/action</code></td><td>Create or list actions</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}/action/{actionCode}</code></td><td>Get, update or delete an action</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/transition</code></td><td>Execute a user transition with validation</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/system/transition</code></td><td>Execute an internal system transition without token or role checks</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/transition</code></td><td>Search process instances, optionally with history</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/transition/count</code></td><td>Count items by <code>countType</code></td></tr><tr><td><code>POST</code>, <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/escalation</code></td><td>Create or list escalation configuration</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/escalation/{stateCode}</code></td><td>Get, update or delete escalation configuration</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/auto/{processCode}/_escalate</code></td><td>Run auto-escalation</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/auto/_search</code></td><td>Search escalated applications</td></tr></tbody></table>

Canonical transition APIs are served under `/workflow/v3/canonical/...`.

{% hint style="info" %}
**Warning:** The Workflow service itself performs no token or role validation on `POST /workflow/v3/system/transition`. It is meant for internal automated transitions. Through Kong, the `/workflow` route still applies the gateway's JSON Web Token (JWT) and Keycloak authorisation plugins.
{% endhint %}

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/workflow/src/main/resources/db/migration` create these tables:

* `processes`
* `states`
* `actions`
* `process_instances`
* `parallel_executions`
* `escalation_configs`

### DB Schema Diagram

The diagram shows the foreign keys declared in the migrations.

<figure><img src="../../.gitbook/assets/design-services-workflow-1.png" alt=""><figcaption></figcaption></figure>

### Web Sequence Diagrams

<figure><img src="../../.gitbook/assets/design-services-workflow-2.png" alt=""><figcaption></figcaption></figure>

## Configuration

| Property                               | Environment variable     | Default     | Description                                                                                                                                                                       |
| -------------------------------------- | ------------------------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `server.servlet.context-path`          | `CONTEXT_PATH`           | `/workflow` | Service context path                                                                                                                                                              |
| `server.port`                          | `HTTP_PORT`              | `8113`      | Hypertext Transfer Protocol (HTTP) port when the service runs standalone                                                                                                          |
| `workflow.server.canonical-api-prefix` | `CANONICAL_API_PREFIX`   | `canonical` | Canonical route prefix                                                                                                                                                            |
| `workflow.inbox-assigned-only`         | `WF_INBOX_ASSIGNEDONLY`  | `false`     | Restrict inbox results to explicitly assigned instances                                                                                                                           |
| `workflow.pubsub.enabled`              | `PUBSUB_ENABLED`         | `true`      | Publish events                                                                                                                                                                    |
| `workflow.pubsub.type`                 | `PUBSUB_TYPE`            | `kafka`     | Kafka or Redis                                                                                                                                                                    |
| `digit.tenant-migration.enabled`       | `SCHEMA_SEPARATION_MODE` | `false`     | Schema-per-tenant separation (the charts set `true`). Standalone, the service reads `SCHEMA_SEPARATION_MODE`; in the bundles the property is set from `TENANT_MIGRATION_ENABLED`. |

### Dependencies

<table><thead><tr><th width="149.765625">Direction</th><th>Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning consumes <code>account-migration</code> on the same backend Account publishes to (<code>PUBSUB_TYPE</code>).</td></tr><tr><td>Downstream</td><td>Domain services (for example LnP)</td><td>Drive transitions and read inbox counts</td></tr></tbody></table>

Workflow makes no synchronous calls to other platform services.

### Deployment Notes

* Workflow belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /workflow/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [Workflow configuration](../../deploy/configure-digit/workflow.md)
* [Worked Example: License & Permits](../../deploy/configure-digit/worked-example-license-and-permits.md)
* [License & Permits: Key Flows](../reference-architecture/license-and-permits-key-flows.md)
