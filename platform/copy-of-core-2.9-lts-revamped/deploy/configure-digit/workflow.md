---
description: >-
  Define workflow processes, states, actions and escalations for a tenant, and
  move entities through them, using the DIGIT CLI or the Workflow API.
---

# Workflow

## Overview

This page explains how to define the state machine a business application follows (for example, a licence application from submission to approval) and how to verify it. It is for implementers who configure business services on DIGIT 3.0.

The Workflow service stores versioned **process definitions** per tenant and validates every transition at runtime. Configure it with the DIGIT command-line interface (CLI) or the Workflow application programming interface (API).

<table><thead><tr><th width="160.74609375">Concept</th><th>Meaning</th></tr></thead><tbody><tr><td><strong>Process</strong></td><td>A workflow, identified by a <code>code</code> (the process code your service passes on every transition). Carries an optional overall service-level agreement (SLA), <code>sla</code>, and a <code>slotPercentage</code> for near-SLA counts.</td></tr><tr><td><strong>State</strong></td><td>A stage in the process. Each state has a <code>type</code>: <code>INITIAL</code>, <code>INTERMEDIATE</code>, <code>DECISION</code>, <code>TERMINAL_SUCCESS</code> or <code>TERMINAL_FAILURE</code>.</td></tr><tr><td><strong>Action</strong></td><td>A move from one state to <code>nextState</code>. Lists the <code>roles</code> allowed to take it; <code>assigneeCheck</code> restricts it to the entity's assignees.</td></tr><tr><td><strong>Version</strong></td><td>A definition is stored under its <code>version</code> (<code>v1</code> when you omit it). To add a version, create the definition again with the same <code>code</code> and a new <code>version</code>. A transition can name a version or use the latest (most recently created) one.</td></tr><tr><td><strong>Escalation</strong></td><td>A rule per state that takes an <code>escalationAction</code> once the state or process SLA (in minutes) has elapsed. Auto-escalation runs on demand.</td></tr><tr><td><strong>Parallel and join states</strong></td><td>A state can fan out into several branch states and a later state can wait for them to finish (<code>isParallel</code>, <code>branchStates</code>, <code>isJoin</code>). The definition body does not carry these; set them per state afterwards with the state endpoint or the CLI's <code>--parallel</code>, <code>--branch-state</code> and <code>--join</code> flags.</td></tr><tr><td><strong>Transition</strong></td><td>One step of one entity (<code>entityId</code>) through a process. History is kept and searchable.</td></tr></tbody></table>

Your business service owns the entity; Workflow owns its state. User transitions (`POST /workflow/v3/transition`) check the caller's roles and assignment; system transitions (`POST /workflow/v3/system/transition`) skip token and role checks and are meant for internal automation.

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

* See Mint an access token for `TOKEN`, and DIGIT CLI to install the CLI.
* Calls through Kong send `X-Tenant-ID`. You do not send `X-User-ID`: Kong's `header-enrichment` plugin injects the user identity from the JSON Web Token (JWT).
* Every role named in an action must exist as a realm role in the tenant. See Users, Roles & Access.

## Use Cases

* Model the approval path of a business application, such as a licence application from submission to approval.
* Restrict each action to the realm roles allowed to take it, and optionally to the entity's assignees.
* Set state and process SLAs, and escalate entities that breach them.
* Fan out into parallel branch states and join them again.
* Move entities through the process from a business service and report inbox, status and SLA counts.

## Steps

#### 1. Log in with the CLI

Skip this step if you use only the API.

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.
{% endhint %}

#### 2. Create the process definition

**With the CLI:** the CLI reads a YAML file with a `workflow.process` block and a `workflow.states` list, and sends it as the flat body described in the Data model. See Sample Configuration for `examples/workflow.yaml`.

```bash
digit create-workflow --file examples/workflow.yaml
digit search-workflow --code PGR67
digit update-workflow --code PGR67 --file examples/workflow.yaml
```

{% hint style="info" %}
**Warning:** In the standard DIGIT 3.0 installation, `update-workflow` (`PUT /workflow/v3/process/definition/{processCode}`) validates the whole file but applies only the process-level fields (`name`, `description`, `version`, `sla`, `slotPercentage`, `additionalDetails`) to the latest version. It does not change states or actions. Use the state and action commands in step 3 to change them, or create the definition again under a new `version`.
{% endhint %}

**With the API:**

```bash
curl -s -X POST "$DIGIT_URL/workflow/v3/process/definition" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "BUSINESS_LICENSE",
    "name": "Business License",
    "states": [
      { "code": "INIT", "name": "Init", "type": "INITIAL",
        "actions": [ { "code": "SUBMIT", "label": "Submit", "nextState": "PENDING_VERIFICATION", "roles": ["CITIZEN"] } ] },
      { "code": "PENDING_VERIFICATION", "name": "Pending Verification", "type": "INTERMEDIATE",
        "actions": [
          { "code": "APPROVE", "label": "Approve", "nextState": "APPROVED", "roles": ["approver"] },
          { "code": "REJECT",  "label": "Reject",  "nextState": "REJECTED", "roles": ["approver"] }
        ] },
      { "code": "APPROVED", "name": "Approved", "type": "TERMINAL_SUCCESS", "actions": [] },
      { "code": "REJECTED", "name": "Rejected", "type": "TERMINAL_FAILURE", "actions": [] }
    ]
  }'
```

#### 3. Edit states, actions and escalations

| Command                                                    | Required flags                                                          | Purpose                                                                                                                                             |
| ---------------------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create-workflow-state`, `update-workflow-state`           | `--process-code`, `--code`                                              | Add or update a state: `--name`, `--type` (default `INTERMEDIATE`), `--description`, `--sla`, `--parallel`, `--branch-state` (repeatable), `--join` |
| `search-workflow-state`                                    | `--process-code`                                                        | List states, or fetch one with `--code`                                                                                                             |
| `delete-workflow-state`                                    | `--process-code`, `--code`                                              | Delete a state                                                                                                                                      |
| `create-workflow-action`, `update-workflow-action`         | `--process-code`, `--state-code`, `--code` (create also `--next-state`) | Add or update an action: `--label`, `--next-state`, `--role` (repeatable), `--assignee-check`                                                       |
| `search-workflow-action`                                   | `--process-code`, `--state-code`                                        | List actions, or fetch one with `--code`                                                                                                            |
| `delete-workflow-action`                                   | `--process-code`, `--state-code`, `--code`                              | Delete an action                                                                                                                                    |
| `create-workflow-escalation`, `update-workflow-escalation` | `--process-code`, `--state-code`                                        | `--escalation-action`, `--state-sla-minutes`, `--process-sla-minutes`                                                                               |
| `search-workflow-escalation`                               | `--process-code`                                                        | Optional `--state-code`                                                                                                                             |
| `delete-workflow-escalation`                               | `--process-code`, `--state-code`                                        | Delete a rule                                                                                                                                       |
| `run-workflow-auto-escalation`                             | `--process-code`                                                        | Apply the escalation rules now                                                                                                                      |
| `search-workflow-auto-escalations`                         | None                                                                    | List entities escalated automatically; optional `--process-code`, `--page`, `--size`                                                                |
| `delete-workflow`                                          | `--code`                                                                | Delete a definition                                                                                                                                 |

```bash
digit create-workflow-escalation --process-code PGR67 --state-code PENDINGATLME \
  --escalation-action REASSIGN --state-sla-minutes 720
```

#### 4. Test the process with transitions

```bash
# Start an entity in the INITIAL state
digit transition-workflow --process-code PGR67 --entity-id APP-0001 --init

# Take an action
digit transition-workflow --process-code PGR67 --entity-id APP-0001 \
  --action APPLY --comment "Submitted"

# Inspect history and counts
digit search-workflow-transitions --process-code PGR67 --entity-id APP-0001 --history
digit count-workflow-transitions --process-code PGR67 --count-type status
```

`transition-workflow` also accepts `--current-state` (assert the state before acting), `--assignee` (repeatable), `--assigner`, `--version`, `--role` (used only when the token carries no roles) and `--system` (move without user or role checks). `count-workflow-transitions --count-type` accepts `total`, `status`, `inbox`, `escalated`, `slaBreached`, `nearSla` or `actionTaken`.

## Sample Configuration

`examples/workflow.yaml` (abbreviated):

```yaml
workflow:
  process:
    name: "Application Processing Workflow"
    code: "PGR67"
    description: "A complete workflow for application processing"
    version: "1.0"
    sla: 86400
  states:
    - code: "INIT"
      name: "Init"
      type: "INITIAL"
      sla: 86400
      actions:
        - code: "APPLY"
          label: "Apply"
          nextState: "PENDINGFORASSIGNMENT"
    - code: "PENDINGFORASSIGNMENT"
      name: "Pending For Assignment"
      type: "INTERMEDIATE"
      sla: 43200
      actions:
        - code: "ASSIGN"
          label: "Assign"
          nextState: "PENDINGATLME"
        - code: "REJECT"
          label: "Reject"
          nextState: "REJECTED"
    # … PENDINGATLME, PENDINGFORREASSIGNMENT, REJECTED, RESOLVED
    - code: "CLOSEDAFTERREJECTION"
      name: "Closed After Rejection"
      type: "TERMINAL_FAILURE"
      sla: 0
      actions: []
    - code: "CLOSEDAFTERRESOLUTION"
      name: "Closed After Resolution"
      type: "TERMINAL_SUCCESS"
      sla: 0
      actions: []
```

{% hint style="info" %}
**Note:** The shipped example's `sla` values are in milliseconds, so `86400` is 86.4 seconds and `43200` is 43.2 seconds. For one day and 12 hours, use `86400000` and `43200000`.
{% endhint %}

The example names no `roles`. Add them to each action you want to restrict, for example:

```yaml
      actions:
        - code: "ASSIGN"
          label: "Assign"
          nextState: "PENDINGATLME"
          roles: ["EMPLOYEE"]
          assigneeCheck: false
```

The action's `roles` are checked by the Workflow service. The caller also needs `execute:workflow` (or `SUPERUSER`) to reach `POST /workflow/v3/transition` through the gateway; see Permissions.

## Data Model

A definition is created in one call as a **flat** body. States are referenced by their **codes**.

<table><thead><tr><th width="266.4140625">Field</th><th width="107.5390625">Required</th><th>Notes</th></tr></thead><tbody><tr><td><code>code</code></td><td>Yes</td><td>Process code. At most 128 characters.</td></tr><tr><td><code>name</code></td><td>Yes</td><td>At most 128 characters.</td></tr><tr><td><code>description</code></td><td>No</td><td>At most 512 characters.</td></tr><tr><td><code>version</code></td><td>No</td><td>At most 32 characters.</td></tr><tr><td><code>sla</code></td><td>No</td><td>Process SLA, in milliseconds.</td></tr><tr><td><code>slotPercentage</code></td><td>No</td><td>1–99. Used for near-SLA counts.</td></tr><tr><td><code>additionalDetails</code></td><td>No</td><td>Free-form object.</td></tr><tr><td><code>states[]</code></td><td>Yes</td><td>At least one.</td></tr><tr><td><code>states[].code</code></td><td>Yes</td><td>Unique within the definition. At most 64 characters.</td></tr><tr><td><code>states[].name</code></td><td>Yes</td><td>At most 128 characters.</td></tr><tr><td><code>states[].type</code></td><td>Yes</td><td><code>INITIAL</code>, <code>INTERMEDIATE</code>, <code>DECISION</code>, <code>TERMINAL_SUCCESS</code> or <code>TERMINAL_FAILURE</code>. Exactly one state must be <code>INITIAL</code>.</td></tr><tr><td><code>states[].description</code>, <code>sla</code>, <code>additionalDetails</code></td><td>No</td><td>A state's <code>sla</code> is in milliseconds.</td></tr><tr><td><code>states[].actions[].code</code></td><td>Yes</td><td>Unique within its state.</td></tr><tr><td><code>states[].actions[].nextState</code></td><td>Yes</td><td>Code of a state in the same definition.</td></tr><tr><td><code>states[].actions[].label</code></td><td>No</td><td>At most 128 characters.</td></tr><tr><td><code>states[].actions[].roles</code></td><td>No</td><td>Realm roles allowed to take the action; the caller needs any one of them. If omitted or empty, the service does not restrict the action by role (the gateway still requires <code>execute:workflow</code> or <code>SUPERUSER</code> for the transition call). See Users, Roles &#x26; Access.</td></tr><tr><td><code>states[].actions[].assigneeCheck</code></td><td>No</td><td>Boolean.</td></tr><tr><td><code>states[].actions[].additionalDetails</code></td><td>No</td><td>Free-form object.</td></tr></tbody></table>

The service validates the whole definition (exactly one `INITIAL` state, unique codes, every `nextState` defined) before it creates anything, so a structurally invalid definition is rejected without partial writes.

{% hint style="info" %}
**Warning:** Use the flat format with state codes. A nested `{"process": {...}, "states": [{"state": {...}, "actions": [...]}]}` body, such as a definition exported from another environment, and DIGIT 2.x `businessService` payloads are rejected with `Invalid input data`. Transform them into the flat shape above before loading.
{% endhint %}

{% hint style="info" %}
**Note:** Process and state `sla` values are in milliseconds: the service subtracts elapsed milliseconds from them on each transition. Escalation rules use minutes (`stateSlaMinutes`, `processSlaMinutes`).
{% endhint %}

#### Permissions

<table><thead><tr><th width="187.25">Role</th><th>Covers</th></tr></thead><tbody><tr><td><code>view:workflow</code></td><td>Read access to processes, definitions, states, actions, escalations, transitions and auto-escalation search</td></tr><tr><td><code>manage:workflow</code></td><td>Create, update and delete processes, definitions, states, actions and escalations</td></tr><tr><td><code>execute:workflow</code></td><td><code>POST /workflow/v3/transition</code>, <code>POST /workflow/v3/system/transition</code>, <code>POST /workflow/v3/auto/{code}/_escalate</code></td></tr><tr><td><code>EMPLOYEE</code>, <code>CITIZEN</code></td><td><code>GET /workflow/v3/process/definition/{code}</code> and <code>GET /workflow/v3/transition</code>; <code>EMPLOYEE</code> also <code>GET /workflow/v3/transition/count</code></td></tr><tr><td><code>SUPERUSER</code></td><td>Every permission</td></tr></tbody></table>

{% hint style="info" %}
**Note:** `EMPLOYEE` or `CITIZEN` alone cannot call `POST /workflow/v3/transition` through the gateway. A caller needs `SUPERUSER` or `execute:workflow`. Business services such as License & Permits submit transitions from their own backend for this reason.
{% endhint %}

### Endpoint reference

<table><thead><tr><th width="167.42578125">Method</th><th width="264.56640625">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/workflow/v3/process/definition</code></td><td>Create a full definition</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/process/definition</code></td><td>List definitions (<code>processCode</code>, <code>version</code> filters; <code>version</code> needs <code>processCode</code>)</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/workflow/v3/process/definition/{processCode}</code></td><td>Get (optional <code>version</code>), update process-level fields of the latest version, delete</td></tr><tr><td><code>POST</code> / <code>GET</code></td><td><code>/workflow/v3/process</code></td><td>Create, list process configuration</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/workflow/v3/process/code/{processCode}</code></td><td>Process configuration by code</td></tr><tr><td><code>POST</code> / <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/state</code></td><td>Create, list states</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}</code></td><td>One state</td></tr><tr><td><code>POST</code> / <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}/action</code></td><td>Create, list actions</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/state/{stateCode}/action/{actionCode}</code></td><td>One action</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/transition</code></td><td>User transition (role and assignee checked)</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/system/transition</code></td><td>System transition (no token or role checks)</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/transition</code></td><td>Search instances, optionally with history</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/transition/count</code></td><td>Counts by <code>countType</code> (<code>total</code>, <code>status</code>, <code>inbox</code>, <code>escalated</code>, <code>slaBreached</code>, <code>nearSla</code>, <code>actionTaken</code>). <code>slaBreached</code> and <code>nearSla</code> need <code>processCode</code> and take <code>slaType</code> (<code>state</code>, <code>process</code> or <code>both</code>, the default)</td></tr><tr><td><code>POST</code> / <code>GET</code></td><td><code>/workflow/v3/process/{processCode}/escalation</code></td><td>Create, list escalation rules</td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/workflow/v3/process/{processCode}/escalation/{stateCode}</code></td><td>One escalation rule</td></tr><tr><td><code>POST</code></td><td><code>/workflow/v3/auto/{processCode}/_escalate</code></td><td>Run auto-escalation</td></tr><tr><td><code>GET</code></td><td><code>/workflow/v3/auto/_search</code></td><td>Search escalated entities</td></tr></tbody></table>

Canonical transition routes are under `/workflow/v3/canonical/...`; the default realm grants them to `SUPERUSER` only. The full contract is in the Workflow API specification.

### Verify

```bash
curl -s "$DIGIT_URL/workflow/v3/process/definition/BUSINESS_LICENSE" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

Confirm that every state and action is listed with the roles you expect, then run one entity end to end with `digit transition-workflow` (see step 4) and check its history with `digit search-workflow-transitions --history`.

### Common pitfalls

| Symptom                                                                               | Cause                                                                                                                                                                   | Fix                                                                                      |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Invalid input data` on `POST /process/definition`                                    | The body uses the nested `{process, states:[{state, actions}]}` shape or a DIGIT 2.x `businessService` payload, so the top-level `code` and `name` are missing.         | Send the flat body with state codes.                                                     |
| `exactly one state must have type INITIAL`                                            | Zero or several `INITIAL` states.                                                                                                                                       | Mark exactly one state `INITIAL`.                                                        |
| `duplicate state code …` or `duplicate action code … in state …`                      | Codes repeat in their scope.                                                                                                                                            | Make state codes unique per definition and action codes unique per state.                |
| `action … references unknown nextState …` or `action code and nextState are required` | `nextState` names a state that is not in the definition (for example a state identifier (ID) from an export instead of a state code), or `code`/`nextState` is missing. | Use state codes and define the target state in the same body.                            |
| Changed states or actions do not appear after `update-workflow`                       | `PUT /process/definition/{processCode}` applies only process-level fields in the standard DIGIT 3.0 installation.                                                       | Edit states and actions with their own commands or endpoints, or create a new `version`. |
| Gateway denies `POST /workflow/v3/transition` (`RBAC.AccessDenied`)                   | The caller has only `EMPLOYEE` or `CITIZEN`.                                                                                                                            | Grant `execute:workflow`, or submit transitions from your backend.                       |
| Transition refused although the user can sign in                                      | The action's `roles` do not include any of the user's realm roles, or `assigneeCheck` is on and the user is not an assignee.                                            | Align action roles with realm roles. See Users, Roles & Access.                          |
| Business service cannot find its workflow                                             | The process code your service sends differs from the definition `code`. In License & Permits, the process code is the certificate type code.                            | Use the same code in both places. See Worked Example: License & Permits.                 |

## Related Pages

* Workflow
* Users, Roles & Access
* Worked Example: License & Permits
* Source: [Workflow service README](https://github.com/digitnxt/digit3/blob/master/src/services/workflow/README.md). The flat definition format described here is the one used by the standard DIGIT 3.0 installation.
