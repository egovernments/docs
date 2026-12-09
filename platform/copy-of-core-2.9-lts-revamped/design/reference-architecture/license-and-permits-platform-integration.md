# License & Permits Platform Integration

## Overview

This page is the integration contract between License & Permits (LnP) and DIGIT 3.0: the platform application programming interfaces (APIs) it calls, the gateway routes and plugins it relies on, the Keycloak permissions it needs, the events it consumes and produces, and the tenant configuration it provisions. It is for platform operators deploying LnP and for developers who want a precise model of how a domain service integrates with the platform.

LnP integrates with DIGIT 3.0 at five points:

<table><thead><tr><th width="197.30078125">Integration point</th><th>Summary</th></tr></thead><tbody><tr><td>Platform APIs</td><td>Platform services are called over Representational State Transfer (REST) by the License backend through dedicated client adapters and by the portals through the gateway.</td></tr><tr><td>API gateway (Kong)</td><td>LnP services are published as Kong routes with JSON Web Token (JWT) verification and header enrichment; a few read-only metadata routes are public.</td></tr><tr><td>Keycloak</td><td>Portals sign in to the tenant's realm; the backend provisions employees, roles and permissions in the realm.</td></tr><tr><td>Kafka</td><td>LnP consumes Billing's payment events and publishes lifecycle events.</td></tr><tr><td>Tenant configuration</td><td>Onboarding writes LnP's master data and settings into the platform services.</td></tr></tbody></table>

## Platform Services & APIs

| DIGIT 3.0 service                        | API used                                                                                | Called by                                                        | Used for                                                                                                                                                                                 |
| ---------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Account                                  | `/accounts/v3/tenants`, `/accounts/v3/config`                                           | Backend, all portals                                             | Existing-tenant lookup; LnP config keys; tenant settings and branding for portals                                                                                                        |
| Individual                               | `/individuals/v3/...`                                                                   | Backend, citizen and employee portals                            | Applicant, holder and representative records; ownership checks; identity for employees; Individual validation configuration                                                              |
| Employee                                 | `/employee/v3/employees`                                                                | Backend, admin portal                                            | Staff records and jurisdiction assignment                                                                                                                                                |
| one-time password (OTP)                  | OTP generate, resend and verify                                                         | Backend, citizen and employee portals                            | Submission OTP enforced by the backend; optional form phone check; tenant OTP configuration                                                                                              |
| Boundary                                 | `/boundary/v3/...` (hierarchies, relationships)                                         | Backend, citizen, employee and admin portals                     | Geography selection and server-side validation of boundary code, level and ancestor path                                                                                                 |
| Registry                                 | `/registry/v3/...`                                                                      | Backend, citizen and employee portals                            | Institution schemas and records; institution-type seed data; the `bankAccount` schema (Payment Gateway's default lookup schema is `bank-account`; see Worked Example: License & Permits) |
| Master Data Management Service (MDMS) v2 | `/mdms-v2/...`                                                                          | Backend, all portals                                             | Tenant theme; `access.UIActions` and `access.PermissionActions` for portal menus                                                                                                         |
| ID Generation                            | identifier (ID) templates and generation                                                | Backend                                                          | Application, certificate, bill, transaction and receipt numbers; registry ID template                                                                                                    |
| Localisation                             | Messages                                                                                | Backend, all portals, Portable Document Format (PDF), Credential | Portal translations; labels in schemas, PDFs and credentials                                                                                                                             |
| Workflow                                 | `/workflow/v3/process/definition`, transitions, system transitions                      | Backend (writes); portals (reads); admin portal (definitions)    | Process definitions; executing actions; payment-driven system transition; history and next actions                                                                                       |
| File Store                               | `/filestore/v3/files/upload`, document categories                                       | Portals, backend, PDF                                            | Evidence uploads; document categories; storage of issued PDFs and receipts                                                                                                               |
| Billing                                  | `/billing/v3/...`                                                                       | Calculator, backend, portals                                     | Business services and tax heads; demands and bills (created by Calculator); bill reads; payment events                                                                                   |
| Payment Gateway                          | `/pg-service/transaction/v3`                                                            | Citizen portal                                                   | Gateways, transaction initiation, callback update and status                                                                                                                             |
| Notification                             | Templates                                                                               | OTP (platform-side)                                              | Delivery of OTP messages through email or short message service (SMS) templates                                                                                                          |
| Keycloak                                 | OpenID Connect (OIDC), Admin API, Authorization Services with User-Managed Access (UMA) | Portals, backend                                                 | Sign-in and token refresh; employee users and realm roles; permission checks for dashboards and employee menus                                                                           |

{% hint style="info" %}
**Note:** LnP calls Account and Individual at the plural paths `/accounts/...` and `/individuals/...`. Where the platform serves those services at `/account` and `/individual`, the LnP Kong route set includes two alias routes that forward the plural paths to the singular ones.
{% endhint %}

Notify is classified as a core capability in the LnP architecture, but LnP does not send notifications on workflow transitions, so the LnP deployment does not install `notify`.

## Kong Routes & Plugins

LnP adds its own services to the gateway alongside the platform routes. Except for the two alias routes, paths are kept intact (`strip_path` off), as for every DIGIT service. In the standard DIGIT 3.0 installation, these routes are not part of the platform's Kong bootstrap; the LnP overlay replays them through `KONG_EXTRA_ROUTES` (see Deploy License & Permits).

<table><thead><tr><th width="195.19921875">Route prefix</th><th width="193.93359375">Upstream</th><th>Plugins</th></tr></thead><tbody><tr><td><code>/license</code></td><td><code>license-certificate</code></td><td><code>dynamic-jwt</code>, <code>header-enrichment</code></td></tr><tr><td><code>/schema</code></td><td><code>schema-registry</code></td><td><code>dynamic-jwt</code>, <code>header-enrichment</code></td></tr><tr><td><code>/calculator</code></td><td><code>calculator</code></td><td><code>dynamic-jwt</code>, <code>header-enrichment</code></td></tr><tr><td><code>/pdf-v3</code></td><td><code>pdf-v3</code></td><td><code>dynamic-jwt</code>, <code>header-enrichment</code></td></tr><tr><td><code>/credential</code></td><td><code>vc</code></td><td><code>dynamic-jwt</code>, <code>header-enrichment</code></td></tr><tr><td><code>/mdms-v2</code></td><td><code>mdms-v2</code></td><td>Full platform chain, including <code>keycloak-rbac</code></td></tr><tr><td><code>/individuals</code>, <code>/accounts</code></td><td>Individual, Account</td><td>Alias routes (path rewrite to the platform path)</td></tr></tbody></table>

On the LnP service routes, the gateway verifies the token and injects the trusted tenant and user headers. Keycloak role-based access control (RBAC) is not attached to these routes, so business authorisation (ownership of applications, the workflow actions a role may take) is enforced by the LnP backend.

#### Public read-only routes

A citizen-facing form must render before the citizen signs in, so the LnP route set defines anchored, `GET`-only regex routes without authentication for exactly the metadata a form needs. Regex routes are evaluated ahead of prefix routes, so they win for these uniform resource locators (URLs) only; every write stays on the authenticated route.

<table><thead><tr><th width="277.921875">Route</th><th>Path pattern</th></tr></thead><tbody><tr><td>Certificate types and categories</td><td><code>/license/certificate-types</code>, <code>/license/certificate-types/{code}</code>, <code>/license/certificate-types/{code}/categories</code></td></tr><tr><td>Workflow definition</td><td><code>/workflow/v3/process/definition/{code}</code></td></tr><tr><td>Form configuration</td><td><code>/schema/certificate/{code}.form/config</code></td></tr><tr><td>Checklist schema</td><td><code>/schema/certificate/{code}.checklist/schema</code></td></tr><tr><td>PDF template</td><td><code>/pdf-v3/{code}/template</code></td></tr><tr><td>Fee rules</td><td><code>/calculator/calculation/v3/{code}/rules</code></td></tr></tbody></table>

The tenant's account configuration (`GET /account/v3/config`, which LnP reaches as `/accounts/v3/config` through the alias route) is also public at the platform level so the login screen can load branding.

## Keycloak

#### Sign-in

The admin, citizen and employee portals sign in through the realm's `admin`, `citizen` and `employee` clients. The default realm configuration defines only `citizen` and `employee`; the `admin` client comes with the same realm-configuration change as the permissions below. The clients' redirect uniform resource identifiers (URIs), web origins, and post-logout redirect URIs must match the domain the portals are served from.

{% hint style="info" %}
**Warning:** The citizen portal treats the Keycloak `preferred_username` as the citizen's mobile number. Citizens must be registered with their mobile number as the username, which the portal's own registration does. Citizens created by other means need a mobile-number username and a `mobileNumber` attribute.
{% endhint %}

#### Permissions LnP needs

LnP's citizen and employee flows read a few platform endpoints that the default realm policies do not grant to citizens and employees. The realm's `CITIZEN` and `EMPLOYEE` policies must be widened to include these five read permissions. New realms get their policies from the Account service's realm configuration (`account/realm_config.json`). The default realm configuration does not grant these permissions to `CITIZEN` and `EMPLOYEE`; the realm configuration available with the License & Permits (LnP) overlay does. Deploy the platform with an Account image that includes this realm configuration, or add the permissions to existing realms:

| Permission                                       | Endpoint read                       |
| ------------------------------------------------ | ----------------------------------- |
| `billing-v3-bills-get`                           | Bills                               |
| `billing-v3-business-services-code-get`          | A business service by code          |
| `filestore-v3-document-categories-get`           | Document categories                 |
| `filestore-v3-canonical-document-categories-get` | Document categories (canonical API) |
| `registry-v3-code-data-registry-get`             | Registry data by registry ID        |

#### Provisioning LnP performs

* **Employees.** `_provision-employees` resolves the baseline `EMPLOYEE` realm role plus requested roles, creates or finds users and assigns roles through the Keycloak Admin API.
* **Access control.** The backend exposes bootstrap endpoints to provision scopes and resources, roles and policies, permissions, and user interface (UI) actions (`/license/access-control/_provision-*`).
* **Dashboards.** Access to embedded dashboards is checked with a Keycloak resource and scope permission (UMA).

## Events

<table><thead><tr><th width="124.16015625">Direction</th><th width="173.64453125">Topic</th><th width="206.70703125">Event</th><th>LnP handler or publisher</th></tr></thead><tbody><tr><td>Consumed</td><td><code>billing-create-payment</code></td><td><code>PAYMENT_CREATE</code> from Billing</td><td>Runs the <code>PAY_LICENSE_FEE</code> workflow transition and attaches the receipt. Requires a Billing image that publishes this event; see Key Flows.</td></tr><tr><td>Produced</td><td><code>certificate-lifecycle-events</code></td><td>Application lifecycle notifications</td><td>Published by the License backend after applications transition</td></tr><tr><td>Consumed</td><td><code>digit.credential.issue.request</code></td><td>Asynchronous credential issue request</td><td>Credential service</td></tr><tr><td>Produced</td><td><code>digit.credential.issued</code></td><td>Credential issued (without the JWT)</td><td>Credential service</td></tr><tr><td>Consumed</td><td><code>egov.pdf.generation.request</code></td><td>Asynchronous PDF request</td><td>PDF service</td></tr><tr><td>Produced</td><td><code>egov.pdf.generation.complete</code>, <code>egov.pdf.generation.request.dlq</code></td><td>PDF completion or dead letter</td><td>PDF service</td></tr></tbody></table>

The License backend and the Credential service use the platform `tracer` library for messaging, so failed consumption follows its retry and dead-letter behaviour (`error-details-indexer-topic`). The PDF service uses Spring Kafka directly and publishes its own dead-letter topic. The License backend does not produce to the credential or PDF request topics; it issues credentials and PDFs over REST.

## Tenant Configuration&#x20;

`POST /license/onboarding/_onboard-tenant` called with the tenant administrator's token, writes the following into the platform and LnP services:

<table><thead><tr><th width="174.15234375">Target</th><th>Configuration</th></tr></thead><tbody><tr><td>Account</td><td>LnP config keys in the tenant config store</td></tr><tr><td>Keycloak</td><td>Realm flows, clients and roles</td></tr><tr><td>PostgreSQL</td><td>The tenant schema for the License backend; <code>_inflate</code> in Schema Registry, Calculator, PDF and Credential</td></tr><tr><td>MDMS v2</td><td>Theme schema and data</td></tr><tr><td>Localization</td><td>Portal translations</td></tr><tr><td>Credential</td><td>The tenant's verifiable credential (VC) configuration</td></tr><tr><td>Individual</td><td>Validation configuration</td></tr><tr><td>Registry</td><td>Institution schemas, institution-type seed records, the <code>bankAccount</code> schema and seed record</td></tr><tr><td>ID Generation</td><td>The registry ID template and numbering templates</td></tr><tr><td>File Store</td><td>Document categories</td></tr><tr><td>OTP</td><td>Tenant OTP configuration</td></tr></tbody></table>

Configuration added later, per certificate type:

<table><thead><tr><th width="142.63671875">When</th><th width="227.16015625">Target</th><th>Configuration</th></tr></thead><tbody><tr><td>Type created in admin</td><td>MDMS v2</td><td>Portal menu entries for the type (<code>LC_&#x3C;CODE>_MODULE</code>, <code>_REPORTS</code>, <code>_INBOX</code>, <code>_SEARCH</code>, <code>_APPLY</code>) in <code>access.UIActions</code> and <code>access.PermissionActions</code></td></tr><tr><td>Type configured</td><td>Schema Registry, Workflow, PDF, Calculator, Billing, Credential</td><td>Form and checklist schemas, process definition, templates, fee rules, business service and tax heads, credential type</td></tr><tr><td>Type configured</td><td>ID Generation</td><td>The type's own application and certificate number templates, as named in the type's ID format configuration</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** Every tax head that a type's Calculator rules reference must exist in Billing for that business service. Otherwise, fee confirmation fails, and applications wait in `PAYMENT_SETUP_PENDING` until the tax heads exist and `_retry-payment-setup` is called.
{% endhint %}

For the step-by-step setup on a running cluster, see Deploy License & Permits and [Worked Example: License & Permits](../../deploy/configure-digit/worked-example-license-and-permits.md).
