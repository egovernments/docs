---
description: >-
  The per-tenant Keycloak realm, its roles and authorisation policies, how the
  API gateway enforces them, and how to create users, individuals and employees.
---

# Users, Roles & Access

## Overview

This page describes how identity and access work for a DIGIT 3.0 tenant and how to configure them: the Keycloak realm the account service creates, its roles and authorisation policies, the application programming interface (API) gateway (Kong) plugins that enforce them, and the records that represent people (Keycloak users, individuals and employees).

<div align="left"><figure><img src="../../.gitbook/assets/deploy-configure-users-roles-and-access-1.svg" alt=""><figcaption><p>Figure 1. Policy-based access control through Keycloak and Kong.</p></figcaption></figure></div>

Access control decides which users can call which DIGIT 3.0 APIs. It is **policy-based** and lives in Keycloak, one realm per tenant:

<table><thead><tr><th width="147.40234375">Layer</th><th>Responsibility</th></tr></thead><tbody><tr><td>Keycloak realm</td><td>Users, realm roles, clients, and the authorisation model (resources, policies, permissions) on the <code>auth-server</code> client.</td></tr><tr><td>Kong</td><td>Verifies every token, asks Keycloak whether the token's roles permit the requested method and path, revokes tokens on logout, and passes the tenant and user identity to the service as headers.</td></tr><tr><td>Services</td><td>Trust the gateway's headers for tenant and user, apply business validation, and in some cases (workflow transitions, employee onboarding) read roles from the forwarded token.</td></tr></tbody></table>

Three different records describe people, and they are linked by identifiers rather than merged:

<table><thead><tr><th width="142.47265625">Record</th><th width="171.5234375">Owner</th><th>Holds</th></tr></thead><tbody><tr><td>Keycloak user</td><td>Keycloak (tenant realm)</td><td>Credentials, realm roles, attributes such as <code>mobileNumber</code>. Its identifier (ID) is the user ID carried in tokens.</td></tr><tr><td>Individual</td><td>Individual service</td><td>The person profile: names, contact details, addresses, identifiers, documents. Personal data is encrypted when Vault is enabled.</td></tr><tr><td>Employee</td><td>Employee service</td><td>Employment data (code, department, designation, type, status) and jurisdictions, linked to a Keycloak user ID and an individual ID.</td></tr></tbody></table>

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

See Mint an access token, and DIGIT CLI to install the DIGIT command-line interface (CLI). Through Kong, you send `X-Tenant-ID`; you do not send `X-User-ID`, which `header-enrichment` derives from the token.

User and role management uses the Keycloak admin API, so it needs a token with realm management rights: the tenant administrator has `realm-admin`, and the DIGIT CLI falls back to its platform identity when no tenant session exists.

## Use Cases

* Create business roles, such as approvers or inspectors, and give them the API access they need.
* Create and maintain users in the tenant's realm.
* Set the tenant's validation rules for individuals and create person records.
* Onboard employees with their login, person record and jurisdictions in one call.
* Check that the gateway allows exactly the calls you intended.

## Steps

#### 1. Manage roles

**CLI**

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"

digit create-role --role-name APPROVER --description "Approves applications"
digit search-role                                   # all realm roles
digit assign-role --role-name APPROVER --username <user>
digit assign-role --role-name execute:workflow --username <user>
digit search-role --username <user>                  # roles held by one user
digit delete-role --role-name APPROVER --tenant "$TENANT" --confirm
```

**Keycloak admin API**

The CLI calls Keycloak's admin representational state transfer (REST) API under `/keycloak/admin/realms/<realm>`, which is routed through Kong without plugins. With a realm administrator's token:

```bash
# create a realm role
curl -s -X POST "$DIGIT_URL/keycloak/admin/realms/$TENANT/roles" \
  -H "Authorisation: Bearer <realm-admin-token>" -H "Content-Type: application/json" \
  -d '{"name": "APPROVER", "description": "Approves applications"}'

# list realm roles
curl -s "$DIGIT_URL/keycloak/admin/realms/$TENANT/roles" -H "Authorization: Bearer <realm-admin-token>"
```

Assigning a role posts the role representation to `/keycloak/admin/realms/<realm>/users/<user-id>/role-mappings/realm`.

#### 2. Grant API access to a role

A new role has no API permissions. You have two options:

* **Assign fine-grained roles to users** alongside your business role, for example `execute:workflow` for officers who act on applications. This needs no change to the authorisation model.
* **Add your role to the relevant policies** in the Keycloak admin console (**Clients → auth-server → Authorisation**). Changes apply to that one realm only.

{% hint style="info" %}
**Note:** To change the realm that **future** tenants receive, supply a modified template: the account service reads `realm_config.json` from the path in `KEYCLOAK_REALM_CONFIG_PATH` when set, and from its bundled copy otherwise. Existing realms are not changed.
{% endhint %}

#### 3. Manage users

```bash
digit create-user --username <username> --email <email> \
  --first-name Asha --last-name Rao --password '<initial-password>' --temporary
digit assign-role --role-name EMPLOYEE --username <username>
digit search-user --username <username>
digit update-user --username <username> --enabled=false
digit reset-password --username <username> --password '<new-password>' --temporary
digit delete-user --username <username> --tenant "$TENANT" --confirm
```

<table><thead><tr><th width="228.375">Task</th><th>Notes</th></tr></thead><tbody><tr><td>Force a password change</td><td><code>--temporary</code> on <code>create-user</code> or <code>reset-password</code>, or <code>--require-action UPDATE_PASSWORD</code>.</td></tr><tr><td>Email a set-password link</td><td><code>digit send-password-reset --username &#x3C;username></code> uses Keycloak's execute-actions email, which requires a Simple Mail Transfer Protocol (SMTP) server on the realm. Realms created by the account service in the standard DIGIT 3.0 installation have none configured.</td></tr><tr><td>Citizens</td><td>Citizens normally register themselves through the realm's citizen flows. For portals that identify citizens by mobile number (such as License &#x26; Permits (LnP)), create test citizens with the mobile number as the username and a <code>mobileNumber</code> attribute.</td></tr></tbody></table>

#### 4. Configure individuals

The individual service stores person records for citizens, applicants and staff. Its per-tenant configuration validates every record:

<table><thead><tr><th width="182.9453125">Field</th><th>Purpose</th></tr></thead><tbody><tr><td><code>mobileRegex</code></td><td>Pattern every mobile number must match</td></tr><tr><td><code>nameRegex</code></td><td>Pattern every name must match</td></tr><tr><td><code>uniquenessCriteria</code></td><td>Fields that must not repeat across individuals, for example <code>mobileNumber</code></td></tr></tbody></table>

{% hint style="info" %}
**Note:** The standard DIGIT 3.0 installation serves the individual service at `/individual/v3`. The CLI's individual commands use `/individuals/v3`, the path used on other digit3 branches. See DIGIT CLI.
{% endhint %}

```bash
# tenant validation rules (upsert)
curl -s -X POST "$DIGIT_URL/individual/v3/configs" \
  -H "Authorisation: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" -H "Content-Type: application/json" \
  -d '{"mobileRegex": "^[6-9][0-9]{9}$", "uniquenessCriteria": ["mobileNumber"]}'

# create an individual
curl -s -X POST "$DIGIT_URL/individual/v3/individuals" \
  -H "Authorisation: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" -H "Content-Type: application/json" \
  -d '{"givenName": "Asha", "familyName": "Rao", "mobileNumber": "9876543210", "gender": "FEMALE"}'

# search by mobile number
curl -s -H "Authorisation: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  "$DIGIT_URL/individual/v3/individuals?mobileNumber=9876543210"
```

On environments where the plural path is served, the CLI equivalents are `digit create-individual-config --mobile-regex … --uniqueness-criterion mobileNumber` and `digit create-individual --given-name Asha --family-name Rao --mobile-number 9876543210 --gender FEMALE`.

<table><thead><tr><th width="225.9609375">Dependency</th><th>Why</th></tr></thead><tbody><tr><td>ID generation template <code>individual</code></td><td>The individual ID is generated from it (<code>IDGEN_INDIVIDUAL_ID_FORMAT</code>). Seeded by <code>07-seed.sh</code>.</td></tr><tr><td>Vault and <code>HMAC_SECRET</code></td><td>With Vault enabled, <code>mobileNumber</code>, <code>altContactNumber</code> and Aadhaar identifier IDs are stored encrypted, and mobile search uses a keyed hash. See PII Encryption (Vault).</td></tr></tbody></table>

#### 5. Onboard employees

An employee is three linked records: a Keycloak user (the login), an individual (the person) and an employee record (employment data and jurisdictions). The onboarding endpoint creates all three in one call.

**Pre-requisites**

<table><thead><tr><th width="273.375">Requirement</th><th>Why</th></tr></thead><tbody><tr><td>ID generation templates <code>EmployeeCode</code> and <code>individual</code></td><td>The employee code and the individual ID come from them. <code>07-seed.sh</code> seeds <code>individual</code> but <strong>not</strong> <code>EmployeeCode</code>.</td></tr><tr><td>Realm roles named in the request</td><td>Must already exist; the caller can grant only roles its own token may grant.</td></tr><tr><td>Boundaries named in jurisdictions</td><td>The employee service validates jurisdictions against the boundary service. See Boundary.</td></tr><tr><td>A bearer token with user-management rights</td><td>Onboarding creates a Keycloak user with the caller's token; a tenant administrator's token works.</td></tr></tbody></table>

```bash
digit create-idgen-template --template-code EmployeeCode --template "EMP-{SEQ}" --padding-length 5
```

**Onboard with the CLI**

Save the sample as `employee-onboard.yaml`, then run:

```bash
digit onboard-employee --file employee-onboard.yaml
```

The mobile number becomes the login username and cannot be changed afterwards. Do not set `userId` or `individualId`; the server fills them in.

**Onboard with the API**

Onboarding goes through the employee-onboarding service. For a few employees, one call creates them and waits for the outcome:

```bash
curl -s -X POST "$DIGIT_URL/employee-onboarding/v3/jobs?wait=25" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" -H "X-User-ID: $USER_ID" \
  -H "Idempotency-Key: <unique-per-batch>" -H "Content-Type: application/json" \
  -d '{
        "autoStart": true, "skipInvalidRows": true,
        "rows": [{"username": "aisha.khan", "mobileNumber": "9812345678", "email": "aisha@example.org",
                  "givenName": "Aisha", "password": "<initial-password>", "roles": ["EMPLOYEE"],
                  "employeeType": "PERMANENT", "department": "FINANCE", "designation": "ACCOUNTS_OFFICER"}]
      }'
# → 200 {"job": {...}, "rows": [...]} once done; 202 if still running (poll GET /employee-onboarding/v3/jobs/{id})
```

See the employee-onboarding README for file uploads, corrections and every job state.

**Maintain employees**

<table><thead><tr><th width="173.40625">Task</th><th>CLI</th><th>API</th></tr></thead><tbody><tr><td>Search</td><td><code>digit search-employee --department FINANCE --active true</code></td><td><code>GET /employee/v3/employees?departments=FINANCE&#x26;isActive=true</code></td></tr><tr><td>Search by role</td><td><code>digit search-employee --role APPROVER</code></td><td><code>GET /employee/v3/employees?role=APPROVER</code> (needs a bearer token)</td></tr><tr><td>Change fields</td><td><code>digit patch-employee --id &#x3C;uuid> --version &#x3C;n> --designation &#x3C;value></code></td><td><code>PATCH /employee/v3/employees/{id}</code></td></tr><tr><td>Deactivate or reactivate</td><td><code>digit deactivate-employee --id &#x3C;uuid></code></td><td><code>POST /employee/v3/employees/{id}/deactivate</code> or <code>/reactivate</code></td></tr><tr><td>Add a jurisdiction</td><td><code>digit create-employee-jurisdiction --employee-id &#x3C;uuid> --hierarchy-type &#x3C;type> --boundary-type &#x3C;type> --boundary-code &#x3C;code></code></td><td><code>POST /employee/v3/employees/{employeeId}/jurisdictions</code></td></tr><tr><td>Link existing records</td><td><code>digit create-employee --user-id &#x3C;keycloak-id> --individual-id &#x3C;id> …</code></td><td><code>POST /employee/v3/employees</code></td></tr></tbody></table>

## Sample Configuration

`employee-onboard.yaml`:

```yaml
user:
  mobileNumber: "9812345678"      # required, becomes the username
  password: "<initial-password>"  # required
  email: aisha@example.org
  firstName: Aisha
  lastName: Khan
  roles: ["EMPLOYEE"]
individual:                       # passed through to the individual service as-is
  givenName: Aisha
  gender: FEMALE
  mobileNumber: "9812345678"
employee:
  employeeType: PERMANENT
  department: FINANCE
  designation: ACCOUNTS_OFFICER
  jurisdictions:
    - boundaryRelation:
        - code: WARD-001          # from the ADMIN example in Boundary
          boundaryType: WARD
          hierarchyType: ADMIN
```

The request bodies in Configure individuals and Onboard with the API are complete samples for the API.

### What the realm contains

The account service imports each tenant's realm from its `realm_config.json` template when the tenant is created. See Tenant Onboarding.

#### Clients

<table><thead><tr><th width="211.55859375">Client</th><th width="266.38671875">Type</th><th>Purpose</th></tr></thead><tbody><tr><td><code>auth-server</code></td><td>Confidential; service account; authorisation services enabled; direct access grants enabled</td><td>The resource server holding the authorisation model. Tokens used at the gateway are issued to this client. Its secret comes from <code>AUTH_SERVER_CLIENT_SECRET</code>.</td></tr><tr><td><code>employee-iam-client</code></td><td>Confidential; service account with <code>view-realm</code> and <code>view-users</code></td><td>Used by the employee service to look up users in the realm. Its secret comes from <code>EMPLOYEE_IAM_CLIENT_SECRET</code>.</td></tr><tr><td><code>employee</code>, <code>citizen</code></td><td>Public</td><td>Browser clients for the employee and citizen portals. Redirect uniform resource identifiers (URIs) come from <code>CLIENT_REDIRECT_URL</code>. The <code>citizen</code> client's browser flow is bound to the realm's <code>citizen mobile login</code> flow.</td></tr><tr><td><code>security-admin-console</code></td><td>Public</td><td>The realm's admin console. Bound to Keycloak's built-in <code>browser</code> flow (username and password), so a new administrator can sign in with the password they were given.</td></tr><tr><td><code>sandbox-ui-client</code></td><td>Public</td><td>Redirect URIs for a sandbox user interface (UI).</td></tr><tr><td><code>account</code>, <code>account-console</code>, <code>admin-cli</code>, <code>broker</code>, <code>realm-management</code></td><td>Keycloak standard clients</td><td></td></tr></tbody></table>

The realm's default browser flow (`Copy of browser`) asks for a username and then a one-time code delivered through the one-time password (OTP) service. That is why OTP configuration and notification templates must exist before users can sign in through a browser. See Notifications & Templates.

#### Realm roles

<table><thead><tr><th width="151.875">Group</th><th width="216.875">Roles</th><th>Notes</th></tr></thead><tbody><tr><td>Administrative</td><td><code>SUPERUSER</code>, <code>ADMIN</code></td><td>Given to the tenant administrator. <code>SUPERUSER</code> appears in every permission, so it can call every protected API. <code>ADMIN</code> has no policy of its own.</td></tr><tr><td>Base</td><td><code>EMPLOYEE</code>, <code>CITIZEN</code>, <code>USER</code></td><td><code>EMPLOYEE</code> and <code>CITIZEN</code> are granted a set of read and self-service permissions (below). <code>USER</code> has no policy of its own.</td></tr><tr><td>Domain</td><td><code>COMPLAINTS_ADMIN</code>, <code>RESOLVER</code>, <code>ASSIGNER</code>, <code>document_verifier</code>, <code>approver</code>, <code>field_inspector</code>, <code>counter_employee</code></td><td>Carry no API permissions of their own; use them in workflow actions.</td></tr><tr><td>Fine-grained permissions</td><td>60 roles named <code>&#x3C;verb>:&#x3C;resource></code></td><td>One per group of API operations. Assign them to grant exactly the API access a user needs.</td></tr><tr><td>Default</td><td><code>default-roles-&#x3C;tenant-code-lowercase></code></td><td>Composite of <code>offline_access</code>, <code>uma_authorization</code> and the <code>account</code> client's <code>view-profile</code> and <code>manage-account</code>.</td></tr></tbody></table>

The fine-grained roles by service:

<table><thead><tr><th width="197.96484375">Service</th><th>Roles</th></tr></thead><tbody><tr><td>Account</td><td><code>view:tenant</code>, <code>manage:tenant</code>, <code>signup:tenant</code>, <code>manage:account-config</code></td></tr><tr><td>Billing</td><td><code>view:bill</code>, <code>create:bill</code>, <code>cancel:bill</code>, <code>view:demand</code>, <code>create:demand</code>, <code>update:demand</code>, <code>cancel:demand</code>, <code>view:payment</code>, <code>create:payment</code>, <code>view:billing-master</code>, <code>manage:billing-master</code></td></tr><tr><td>Payment gateway</td><td><code>view:pg-transaction</code>, <code>create:pg-transaction</code>, <code>update:pg-transaction</code></td></tr><tr><td>Employee</td><td><code>view:employee</code>, <code>create:employee</code>, <code>update:employee</code>, <code>delete:employee</code>, <code>activate:employee</code></td></tr><tr><td>Individual</td><td><code>view:individual</code>, <code>create:individual</code>, <code>update:individual</code>, <code>delete:individual</code>, <code>manage:individual-config</code></td></tr><tr><td>File store</td><td><code>view:file</code>, <code>upload:file</code>, <code>delete:file</code>, <code>view:document-category</code>, <code>manage:document-category</code></td></tr><tr><td>Boundary</td><td><code>view:boundary</code>, <code>manage:boundary</code></td></tr><tr><td>Workflow</td><td><code>view:workflow</code>, <code>manage:workflow</code>, <code>execute:workflow</code></td></tr><tr><td>Registry</td><td><code>view:registry-record</code>, <code>create:registry-record</code>, <code>update:registry-record</code>, <code>delete:registry-record</code>, <code>view:registry-schema</code>, <code>manage:registry-schema</code></td></tr><tr><td>Localization</td><td><code>view:localization</code>, <code>manage:localization</code></td></tr><tr><td>Master Data Management Service (MDMS)</td><td><code>view:mdms</code>, <code>manage:mdms</code></td></tr><tr><td>Notification and OTP</td><td><code>send:notification</code>, <code>view:notification-template</code>, <code>manage:notification-template</code>, <code>use:otp</code>, <code>manage:otp-config</code></td></tr><tr><td>ID generation</td><td><code>generate:id</code>, <code>manage:id-template</code></td></tr><tr><td>Template config</td><td><code>render:template</code>, <code>manage:template</code></td></tr><tr><td>Uniform resource locator (URL) shortener</td><td><code>resolve:short-url</code>, <code>create:short-url</code>, <code>manage:url-shortener-config</code></td></tr></tbody></table>

Each role's description in Keycloak lists the exact methods and paths it covers.

#### Authorisation model

The `auth-server` client holds the authorisation model, in `ENFORCING` mode:

<table><thead><tr><th width="140.890625">Element</th><th width="376.1953125">What it is</th><th>Example</th></tr></thead><tbody><tr><td>Resource</td><td>An API path with the HTTP methods (scopes) it supports. Every platform route has one, for both the header-based and the canonical (<code>/v3/canonical/…</code>) form.</td><td><code>workflow-v3-transition</code>: URI <code>/workflow/v3/transition</code>, scopes <code>post</code>, <code>get</code></td></tr><tr><td>Role policy</td><td>Grants access if the token carries one realm role. There is one per role used in permissions.</td><td><code>execute-workflow-policy</code> grants on role <code>execute:workflow</code></td></tr><tr><td>Scope permission</td><td>Joins a resource and a scope to a list of policies, with decision strategy <code>AFFIRMATIVE</code> (any one policy is enough).</td><td><code>workflow-v3-transition-post-permission</code>: <code>SUPERUSER-policy</code> or <code>execute-workflow-policy</code></td></tr></tbody></table>

```json
{
  "name": "workflow-v3-transition-post-permission",
  "type": "scope",
  "decisionStrategy": "AFFIRMATIVE",
  "config": {
    "resources": "[\"workflow-v3-transition\"]",
    "scopes": "[\"post\"]",
    "applyPolicies": "[\"SUPERUSER-policy\", \"execute-workflow-policy\"]"
  }
}
```

What the base roles can do without any fine-grained role:

<table><thead><tr><th width="440.97265625">Capability</th><th width="180.48828125">EMPLOYEE</th><th>CITIZEN</th></tr></thead><tbody><tr><td>Read boundaries, hierarchies and relationships</td><td>Yes</td><td>Yes</td></tr><tr><td>Read localisation messages and MDMS data</td><td>Yes</td><td>Yes</td></tr><tr><td>Upload files, confirm uploads, read a file by ID and get download URLs, delete files (not file search on <code>GET /filestore/v3/files</code>, and not category reads on <code>/filestore/v3/document-categories</code>)</td><td>Yes</td><td>Yes</td></tr><tr><td>Create, search and update individuals</td><td>Yes (and read by ID)</td><td>Yes</td></tr><tr><td>Generate, verify, resend and invalidate OTPs</td><td>Yes</td><td>Yes</td></tr><tr><td>Create and search registry records</td><td>Yes</td><td>Yes</td></tr><tr><td>Read workflow definitions and search transitions</td><td>Yes (and transition counts)</td><td>Yes</td></tr><tr><td>Search employees</td><td>Yes</td><td>No</td></tr><tr><td>Record a payment (<code>POST /billing/v3/payments</code>)</td><td>Yes</td><td>No</td></tr><tr><td>Create, update and search payment-gateway transactions, list gateways</td><td>No</td><td>Yes</td></tr><tr><td>Execute a workflow transition (<code>POST /workflow/v3/transition</code>)</td><td>No: needs <code>execute:workflow</code></td><td>No: needs <code>execute:workflow</code></td></tr></tbody></table>

{% hint style="info" %}
**Note:** These defaults are the template in the standard DIGIT 3.0 installation. A deployment can widen them; for example, License & Permits needs `CITIZEN` and `EMPLOYEE` to read bills, a business service by code, document categories and registry records by registry ID. See Worked Example: License & Permits.
{% endhint %}

### How the gateway enforces access

`setup.py` In the digit3 repository ([Kong README](https://github.com/digitnxt/digit3/blob/modulith/src/services/kong/README.md)) programs one Kong route per service, keeping the request path (`strip_path=false`), with this plugin chain:

| Plugin                | What it does                                                                                                                       | Configuration set by setup.py                                                                 |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `dynamic-jwt`         | Verifies the token signature against Keycloak's JSON Web Key Set (JWKS) and checks expiry.                                         | `claims_to_verify: [exp]`, token from the `Authorization` header or a `jwt` query parameter.  |
| `keycloak-rbac`       | Asks Keycloak, through User-Managed Access (UMA), whether the token may call this method and path, using the `auth-server` client. | `client_id: auth-server`, decisions cached for 300 seconds per worker.                        |
| `header-enrichment`   | Sets the tenant and user identity headers for the upstream service from the token.                                                 | Tenant sources `X-JWT-tenant`, `X-JWT-organization`, `X-Tenant-ID`; default tenant `default`. |
| `metadata-enrichment` | Does the same inside the `requestMetadata` body of canonical (`/v3/canonical/`) routes.                                            | Bodies up to 1 MiB.                                                                           |
| `token-revocation`    | Revokes a token on `POST …/logout` and rejects revoked tokens on every request.                                                    | Revocation kept for 50400 seconds; fails closed if Redis is unreachable.                      |

Some routes deliberately carry no plugins: the account service's tenant routes (`/account`), Keycloak (`/keycloak`), and `GET` on tenant configuration (`/account/v3/config`), because they must work before a tenant realm exists or before a user signs in. `POST` and `PUT` on tenant configuration carry the full chain.

{% hint style="info" %}
**Note:** Authorisation decisions are cached for up to five minutes. After you grant or remove a role, a gateway worker may keep its previous decision until the cache entry expires.
{% endhint %}

To make one specific endpoint public, create a dedicated, more specific Kong route without the authentication plugins rather than removing them from the service route. The procedure is in the [Kong README](https://github.com/digitnxt/digit3/blob/master/src/services/kong/README.md#whitelisting-an-api).

### Verify

#### 1. The user holds the expected roles

```bash
digit search-role --username <username>
```

#### 2. The token carries them

Mint a token for the user with `08-token.sh <TENANT-CODE> <username>` and decode its payload; the realm roles are in `realm_access.roles`.

#### 3. The gateway allows exactly what you intended

Call one API the user should reach and one it should not. A permitted call reaches the service; a denied one is stopped by Kong with an `RBAC` error such as `RBAC.AccessDenied`.

### Common pitfalls

| Symptom                                                     | Cause                                                                                                                | Fix                                                                                                                             |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `401 "Token rejected by Keycloak"`                          | Token issued through the public Keycloak URL; the gateway checks against the in-cluster issuer.                      | Mint with `08-token.sh`.                                                                                                        |
| `403 "No roles found in token"`                             | Token issued to a client other than `auth-server`, such as `admin-cli`.                                              | Use the `auth-server` client.                                                                                                   |
| An employee cannot perform a workflow action                | `EMPLOYEE` alone cannot call `POST /workflow/v3/transition`, or the action's `roles` do not include the user's role. | Assign `execute:workflow` (or route actions through a domain backend that holds it) and check the action's roles. See Workflow. |
| A role change seems ignored                                 | `keycloak-rbac` caches decisions for up to 300 seconds.                                                              | Wait, or test with a new token after the cache expires.                                                                         |
| Employee onboarding fails with an ID generation `404`       | `EmployeeCode` or `individual` template missing.                                                                     | Create them. See ID Generation.                                                                                                 |
| Employee onboarding fails validating the user or individual | The employee service cannot reach Keycloak or the individual service at the configured host.                         | Check the employee service's `KEYCLOAK_BASE_URL` (in-cluster) and individual host settings for the deployed shape.              |
| Unknown role in onboarding                                  | Roles named in `user.roles` must exist in the realm.                                                                 | `digit create-role` first.                                                                                                      |

## Related Pages

* Security & Identity
* API Gateway (Kong)
* Employee
* Service references: [account](https://github.com/digitnxt/digit3/blob/master/src/services/account/README.md), [individual](https://github.com/digitnxt/digit3/blob/master/src/services/individual/README.md), [employee](https://github.com/digitnxt/digit3/blob/master/src/services/employee/README.md).
