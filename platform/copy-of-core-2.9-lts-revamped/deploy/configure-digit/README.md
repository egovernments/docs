---
description: >-
  How DIGIT 3.0 is configured after installation, the order to configure it in,
  and where each piece of configuration lives.
---

# Configure DIGIT

## Overview

This section takes an installed DIGIT 3.0 platform to a tenant that is ready to run a business service. It is written for implementation teams and platform administrators who onboard tenants and load the configuration a service needs: identity, geography, master data, workflows, identifiers, messages, fees and documents.

All configuration in DIGIT 3.0 is **tenant-scoped**. A tenant is identified by a tenant code (for example `MYTENANT`), and that code is used everywhere at once:

<table><thead><tr><th width="250.94140625">Where</th><th>What the tenant code names</th></tr></thead><tbody><tr><td>Account service</td><td>The tenant record (<code>code</code>, derived from the tenant name, upper case)</td></tr><tr><td>Keycloak</td><td>The tenant's realm, holding its users, roles, clients and authorisation policies</td></tr><tr><td>PostgreSQL</td><td>One schema per tenant in every service that has schema separation enabled</td></tr><tr><td>Every application programming interface (API) call</td><td>The <code>X-Tenant-ID</code> header (or <code>requestMetadata.tenantId</code> on canonical routes)</td></tr></tbody></table>

Configuration is done in two layers:

1. **The account service does most of it, automatically.** One call that creates a tenant provisions its Keycloak realm (clients, roles, authorisation resources and policies, the first administrator), publishes the event that makes every tenant-aware service create the tenant's database schema, and seeds the tenant's one-time password (OTP) configuration. See Tenant Onboarding.
2. **The rest is service configuration you load yourself**, preferably with the DIGIT command-line interface (CLI) and otherwise through the service APIs behind the API gateway (Kong). This is the configuration that is specific to your use case: identifier (ID) formats, boundaries, master data, workflows, document categories, messages, fees and notification templates.

The installer's seed script (`07-seed.sh`) performs the first layer and a minimal part of the second (OTP configuration, five ID generation templates and the login OTP short message service (SMS) template), so a freshly installed environment already has one working tenant.

{% hint style="info" %}
**Note:** For a complete, real-world example of this model, see Worked Example: License & Permits. License & Permits (LnP) onboards its tenants with the account service and then provisions the rest of its configuration through the platform APIs.
{% endhint %}

## Details

### Recommended order of configuration

{% hint style="info" %}
**Note:** Configure in this order. Most services validate against configuration owned by another service, so loading out of order fails with validation errors rather than silently. For example, an employee's jurisdiction must name an existing boundary, an employee code and an individual ID come from ID generation templates, a workflow action's roles must exist in the tenant's realm, a file upload's `module` must match a document category, and a bill number needs a `BillNumber` template.

Decide on personally identifiable information (PII) encryption **before** you onboard tenants that will hold real data. Vault is on by default in the installer.
{% endhint %}

<table><thead><tr><th width="73.07421875">#</th><th width="154.0703125">Configure</th><th width="346.05078125">Why it comes here</th><th>Page</th></tr></thead><tbody><tr><td>0</td><td>PII encryption (Vault)</td><td>A deployment-level decision that applies to every tenant's personal data</td><td><a href="personal-identifier-information-pii-encryption-vault.md">PII Encryption (Vault)</a></td></tr><tr><td>1</td><td>Tenant</td><td>Creates the realm and schemas everything else lives in</td><td><a href="tenant-onboarding.md">Tenant Onboarding</a></td></tr><tr><td>2</td><td>CLI and access token</td><td>Needed for every step that follows</td><td><a href="digit-cli.md">DIGIT CLI</a></td></tr><tr><td>3</td><td>ID generation templates</td><td>Individuals, employees, registry records, bills, receipts and payment transactions all draw IDs from them</td><td><a href="id-generation.md">ID Generation</a></td></tr><tr><td>4</td><td>OTP configuration, notification templates and providers</td><td>Login and verification codes cannot be delivered without them</td><td><a href="notifications-and-templates.md">Notifications &#x26; Templates</a></td></tr><tr><td>5</td><td>Roles</td><td>Workflow actions and permissions refer to realm roles</td><td><a href="users-roles-and-access.md">Users, Roles &#x26; Access</a></td></tr><tr><td>6</td><td>Boundaries</td><td>Employee jurisdictions and applications refer to boundary codes</td><td><a href="boundary.md">Boundary</a></td></tr><tr><td>7</td><td>Master data and registry schemas</td><td>Reference data that forms, rules and user interfaces (UIs) read</td><td><a href="master-data-and-registry-schemas.md">Master Data &#x26; Registry Schemas</a></td></tr><tr><td>8</td><td>Document categories</td><td>Uploads are validated against them</td><td><a href="filestore.md">File Store</a></td></tr><tr><td>9</td><td>Localisation messages</td><td>UI labels and generated content</td><td><a href="localisation.md">Localisation</a></td></tr><tr><td>10</td><td>Workflows</td><td>Process definitions for each business service</td><td><a href="workflow.md">Workflow</a></td></tr><tr><td>11</td><td>Business services, tax heads and payment gateways</td><td>Fees, bills and online payment</td><td><a href="billing-and-payments.md">Billing &#x26; Payments</a></td></tr><tr><td>12</td><td>Employees</td><td>Need roles, boundaries and ID templates to exist</td><td><a href="users-roles-and-access.md">Users, Roles &#x26; Access</a></td></tr></tbody></table>

### The configuration journey

#### 1. Onboard the tenant

Create the tenant through the account service, directly or with `07-seed.sh` (or with `digit create-account` where the `/accounts` path is routed). Wait until every tenant-aware service has created the tenant's schema. See Tenant Onboarding.

#### 2. Get an identity to configure with

Install the DIGIT CLI, log in to the tenant, or mint a gateway token with `08-token.sh` for API calls. See Mint an access token.

#### 3. Load the platform lookups

Create the ID generation templates the platform services expect, the OTP configuration for each purpose you use, and the notification templates and providers. See ID Generation and Notifications & Templates.

#### 4. Model your organisation

Create realm roles, boundary hierarchies and boundaries, master data and registry schemas, document categories and localisation messages. See Users, Roles & Access, Boundary, Master Data & Registry Schemas, File Store and Localisation.

#### 5. Configure each business service

Define the workflow, the billing business service and tax heads, and the payment gateway for every service you offer. See Workflow and Billing & Payments.

#### 6. Onboard staff

Create employees with their login, person record, roles and jurisdictions. See Users, Roles & Access.

### Calling the APIs

Every configuration API in this section is reached through the API gateway (Kong) with a bearer token for the tenant and the `X-Tenant-ID` header. The examples in each page use these variables:

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

Through the gateway, you do not send `X-User-ID`: Kong's `header-enrichment` plugin derives the caller's identity from the token. Only calls made directly to a service inside the cluster, bypassing Kong, need `X-User-ID`.

{% hint style="info" %}
**Note:** Path prefixes differ between builds. The standard DIGIT 3.0 installation serves the account and individual services at `/account` and `/individual`. Other digit3 branches, and the DIGIT CLI, use `/accounts` and `/individuals`. Every other service uses the same prefix in every build. The pages in this section show the paths of the standard installation and call out where the CLI differs.
{% endhint %}

### In this section

<table><thead><tr><th width="206.97265625">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="tenant-onboarding.md">Tenant Onboarding</a></td><td>Create a tenant and everything the account service provisions with it.</td></tr><tr><td><a href="digit-cli.md">DIGIT CLI</a></td><td>Install the CLI, sign in, and the full command reference.</td></tr><tr><td><a href="users-roles-and-access.md">Users, Roles &#x26; Access</a></td><td>Realms, roles, authorisation policies, the gateway, individuals and employees.</td></tr><tr><td><a href="boundary.md">Boundary</a></td><td>Boundary hierarchies, boundaries and relationships.</td></tr><tr><td><a href="master-data-and-registry-schemas.md">Master Data &#x26; Registry Schemas</a></td><td>Registry schemas and records, and Master Data Management Service (MDMS) v2 master data.</td></tr><tr><td><a href="workflow.md">Workflow</a></td><td>Process definitions, states, actions, escalations and transitions.</td></tr><tr><td><a href="id-generation.md">ID Generation</a></td><td>ID templates, sequences and the templates the platform expects.</td></tr><tr><td><a href="localisation.md">Localisation</a></td><td>Translated messages for portals and generated content.</td></tr><tr><td><a href="notifications-and-templates.md">Notifications &#x26; Templates</a></td><td>Email and SMS templates, providers and OTP configuration.</td></tr><tr><td><a href="billing-and-payments.md">Billing &#x26; Payments</a></td><td>Business services, tax heads, apportionment and payment gateways.</td></tr><tr><td><a href="filestore.md">File Store</a></td><td>Document categories and object storage.</td></tr><tr><td><a href="personal-identifier-information-pii-encryption-vault.md">PII Encryption (Vault)</a></td><td>Encrypt personal data at rest with Vault Transit.</td></tr><tr><td><a href="worked-example-license-and-permits.md">Worked Example: License &#x26; Permits</a></td><td>How LnP configures the platform for its use case.</td></tr></tbody></table>
