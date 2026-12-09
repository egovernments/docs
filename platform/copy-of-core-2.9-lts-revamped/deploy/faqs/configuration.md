---
description: >-
  Questions about onboarding tenants and configuring DIGIT 3.0 with the account
  service, the CLI and the APIs
---

# Configuration

Answers to common questions about configuring DIGIT 3.0 after installation. For the step-by-step procedures, see [Configure.](../configure-digit/)

### Tenants

<details>

<summary>What does creating a tenant set up?</summary>

A single `POST /account/v3/tenants` call does the following:

* Creates the tenant record.
* Imports a complete Keycloak realm (clients, roles, authorisation policies and the first administrator).
* Seeds the tenant's one-time password (OTP) configuration.
* Publishes the events that make every tenant-aware service create and migrate the tenant's database schema.

What remains is configuration specific to your use case. See [Tenant Onboarding](../configure-digit/tenant-onboarding.md).

</details>

<details>

<summary>Can I choose the tenant code?</summary>

No. The code is derived from the name: whitespace is removed, and the result is uppercased, so `My Tenant` becomes `MYTENANT`. Only `A-Z`, `0-9`, `-` and `_` are allowed. Choose the name with the code you want in mind. See [Key concepts](../../deep-dive/deployment-key-concepts/).

</details>

<details>

<summary>Calls for a new tenant fail with schema or relation errors.</summary>

Each tenant-aware service creates the tenant's schema when it consumes the `account-migration` event that the Account service publishes on tenant creation. If a service missed the event, for example because it was down, provision the schema with that service's `/internal/migrate` endpoint. See Recover a missed schema event.

</details>

<details>

<summary>Is re-running the installer's seed step safe?</summary>

Yes. If the tenant already exists, the seed step reports that and continues with the remaining runtime seeds.

</details>

***

### Tools and access

<details>

<summary>Should I use the DIGIT CLI or the APIs?</summary>

Use the command-line interface (CLI) where a command exists: tenants, users and roles, identifier (ID) templates, document categories, boundaries, registry schemas and data, workflows, individuals, employees, notification templates and Master Data Management Service (MDMS). Localisation, billing, payment gateway and OTP configuration do not have CLI commands, so use their application programming interfaces (APIs). Every configuration page shows both routes. See [DIGIT CLI.](../configure-digit/digit-cli.md)

</details>

<details>

<summary>The CLI's account or individual commands fail against my installation.</summary>

The CLI targets the `/accounts/v3` and `/individuals/v3` paths. The standard DIGIT 3.0 installation serves `/account/v3` and `/individual/v3`. Use the account and individual APIs directly, or route the plural paths at the gateway. Also pass `--username` to `digit login`. See Branch and deployment compatibility.

</details>

<details>

<summary>The gateway rejects my CLI token with <code>401 "Token rejected by Keycloak"</code>.</summary>

On installer-built environments, the gateway accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). Mint a token with `08-token.sh` and pass it to the CLI with `--jwt-token`. See Using a gateway token directly.

</details>

<details>

<summary>A user gets <code>403</code> on an API they should be able to call.</summary>

Access is decided by Keycloak Authorisation Services policies, enforced at the gateway. Check three things:

1. The user holds the expected realm role.
2. The token carries that role.
3. The resource's permission includes a policy for that role.

Grant API access by assigning the matching fine-grained role (for example `execute:workflow`), or by adding a policy for your role to the relevant permission. Authorisation decisions are cached at the gateway for up to five minutes. See [Users, Roles & Access.](../configure-digit/users-roles-and-access.md)

</details>

***

### Platform services

<details>

<summary>Which ID templates must exist before services work?</summary>

Several services mint IDs from fixed template codes: `individual`, `registryId`, `BillNumber`, `ReceiptNumber`, `TransactionNumber`, `TxnID` and `EmployeeCode`. The installer seeds five of them. `TransactionNumber` (for cash payments without a transaction number) and `EmployeeCode` (for employees created without a code) must be created by you. See Templates the platform services expect.

</details>

<details>

<summary>My workflow definition is rejected as invalid input.</summary>

The Workflow service takes a flat definition whose states and actions reference each other by **code**, with roles on each action. Nested exports that reference states by ID are rejected. See [Workflow](../configure-digit/workflow.md).

</details>

<details>

<summary>I updated a notification template but the old text is still sent.</summary>

Updating a template creates a new version, while callers such as OTP request a specific version (`v1`). To change the text that OTP sends, delete every version of the template and create it again, then check the result with the preview endpoint. See [Notifications & Templates](../configure-digit/notifications-and-templates.md).

</details>

<details>

<summary>OTP login fails with <code>Notification.Unavailable</code>.</summary>

Either the template for that OTP purpose is missing, or no working Short Message Service (SMS) or email provider is configured. Create the template (for example `sms-otp-login`, plus `sms-otp-generic` where a product uses the generic purpose) and configure a provider. See [Notifications & Templates](../configure-digit/notifications-and-templates.md).

</details>

<details>

<summary>A demand or calculation fails with an unknown tax head.</summary>

Every tax head referenced by a demand or by a product's fee rules must be configured in Billing for that business service. Create the business service and its tax heads first. See [Billing & Payments](../configure-digit/billing-and-payments.md).

</details>

<details>

<summary>How do I enable online payments?</summary>

Configure the Payment Gateway service with your provider's credentials through its Kubernetes secret (for Stripe, the `stripe-secret-key` key of the `egov-pg-service` secret). Use a test-mode key outside production. Billing then records the payment. A payment-created event that License & Permits consumes to advance its workflow is available only with the License & Permits (LnP) overlay; Billing in the standard DIGIT 3.0 installation does not publish it. See [Billing & Payments](../configure-digit/billing-and-payments.md).

</details>

<details>

<summary>Is MDMS available on a standard installation?</summary>

No. The stock deployment shapes do not deploy MDMS v2. Use the Registry service for tenant-defined schemas and records. MDMS v2 is deployed by products that need it, such as the License & Permits overlay. See [Master Data & Registry Schemas](../configure-digit/master-data-and-registry-schemas.md).

</details>

<details>

<summary>How do I confirm that personal data is encrypted?</summary>

With Vault enabled, the Individual service encrypts personally identifiable information (PII) fields through Vault's transit engine and stores hashes for search. The installer's seed step verifies this when you run it with `--verify`. To check it yourself, follow [PII Encryption (Vault).](../configure-digit/personal-identifier-information-pii-encryption-vault.md)

</details>

<details>

<summary>How does a real product configure all of this?</summary>

License & Permits configures the platform through a single onboarding call that provisions its master data and seeds the platform services. Per certificate type, it then adds ID templates, a workflow, fee rules with their tax heads, and menus. Use it as a template for your own product. See [Worked Example: License & Permits](../configure-digit/worked-example-license-and-permits.md).

</details>
