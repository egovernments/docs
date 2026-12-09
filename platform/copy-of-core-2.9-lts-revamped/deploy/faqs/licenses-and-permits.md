---
description: >-
  Questions and known issues when deploying and running the License & Permits
  reference implementation
---

# Licenses & Permits

Questions about deploying, onboarding and operating the License & Permits (LnP) reference implementation on DIGIT 3.0. For the deployment procedure, see Deploy License & Permits. For the design, see [Reference Architecture](../../design/reference-architecture/).

### Deployment

<details>

<summary>Which deployment shape does License &#x26; Permits need?</summary>

Any shape. LnP is an additive Helm overlay that sits on top of whichever shape you installed (single-container, domain-bundles, per-service or a custom grouping). It never modifies the platform's own releases. It finds platform services through the shape's generated service-host map, so the same overlay works everywhere.

</details>

<details>

<summary>Why are notify, Metabase and OpenTelemetry export not part of the overlay?</summary>

* **notify**: every deployment shape already sends one-time passwords (OTPs) through the Notification service.
* **Metabase**: it only serves dashboards. Dashboard refresh is disabled, so creating a certificate type from a template logs a "dashboard failed" warning but **the type is saved**. A `502 … building its dashboard failed` response on that call is therefore expected.
* **OpenTelemetry export**: no collector is deployed by default.

</details>

<details>

<summary>The license-certificate pod reports <code>CreateContainerConfigError: secret "license-certificate" not found</code>.</summary>

The secrets step did not run, or the `cluster-configs` release was not re-synced afterwards. Re-sync it through your shape's helmfile, then re-run the overlay script:

```bash
./deploy.sh -f <shape>-helmfile.yaml -l name=cluster-configs sync
```

</details>

<details>

<summary>schema-registry or vc is stuck in <code>Init:CrashLoopBackOff</code> with <code>relation "schema_definition" does not exist</code>.</summary>

The LnP database-migration images run Flyway with `baselineOnMigrate` against the shared `public` schema. On a DIGIT database that schema is never empty, so without an explicit baseline version Flyway baselines at version 1 and skips the initial table-creation script. The overlay sets `FLYWAY_BASELINE_VERSION=0` on the init containers to prevent this.

If a cluster has already hit the problem:

1. Scale the affected deployment to zero first: `kubectl scale deploy <svc> -n egov --replicas=0`. A crash-looping pod re-baselines as soon as the history table disappears.
2. Drop the baseline-only Flyway history tables (`schema_registry_schema`, `vc_schema`, `calculator_schema`, `pdf_v3_schema`).
3. Scale back to one replica and re-run the overlay script.

</details>

<details>

<summary>LnP pods stay <code>Pending</code> with <code>Insufficient cpu</code> although the VM is almost idle.</summary>

Kubernetes schedules on central processing unit (CPU) **requests**, not on actual usage. On a node with fewer virtual CPUs (vCPUs) than the recommended 8, such as a 4-vCPU test virtual machine (VM), the domain-bundles shape and PostgreSQL already reserve most of the CPU. The overlay therefore requests small amounts (20m per user interface (UI), 50m per backend) and leaves memory and limits unchanged. If a rollout still cannot schedule, see the CPU-headroom entry in [Troubleshooting](../setup-digit/troubleshooting.md).

</details>

<details>

<summary>After re-running the platform deploy, LnP calls return Kong <code>404 no Route matched</code>.</summary>

LnP adds its own Kong routes, including alias routes for `/individuals` and `/accounts`. Reprogramming Kong during a platform deploy can remove them. Re-run the Kong step of the overlay script (step 4 of `09-lnp.sh`, which replays `lnp/kong-routes.json`) after every platform deploy, unless your version of the deploy phase re-applies the LnP routes itself. A related symptom is the citizen app showing `LPMS_CIT_UNABLE_TO_LOAD_TENANT … (404)`.

</details>

<details>

<summary>Calls fail with <code>PKIX path building failed</code> when license-certificate calls the platform.</summary>

This happens when the license certificate calls the platform through the public Uniform Resource Locator (URL), and the certificate served by the VM cannot be validated. The overlay points the service's platform, Keycloak and Individual hosts to the **in-cluster** Kong and Keycloak. Keep that configuration.

</details>

***

### Onboarding and configuration

<details>

<summary>Why is the master tenant called <code>BASETENANT</code>?</summary>

LnP's master catalogue expects that schema, and the LnP user interfaces look up tenants by **name**. The overlay therefore seeds a tenant whose name and code are both `BASETENANT`.

</details>

<details>

<summary>How does LnP get its master data?</summary>

The overlay calls `POST /license/onboarding/_onboard-tenant` as the master tenant's administrator. LnP then provisions its own master data: certificate types, calculator rules, schemas, Portable Document Format (PDF) templates, Master Data Management Service (MDMS) theme and access data, localisation, identifier (ID) formats and the verifiable-credential tenant. It also seeds the platform services it depends on through their own seeding paths. The response includes a `steps` map showing the result of each step. See [Worked Example: License & Permits](../configure-digit/worked-example-license-and-permits.md).

</details>

<details>

<summary>Applying for a licence fails with <code>idgen rejected … template '&#x3C;TYPE>-app-basetenant'</code>.</summary>

Each certificate type names its own ID templates (`idFormatConfig.*TemplateCode`). Onboarding seeds only the billing and individual templates. Create `<TYPE>-app-basetenant` and `<TYPE>-cert-basetenant` for each certificate type. See [ID Generation](../configure-digit/id-generation.md).

</details>

<details>

<summary>After <code>ISSUE_LICENSE</code> the application stays in <code>PAYMENT_SETUP_PENDING</code> and the calculator reports <code>UNKNOWN_TAX_HEAD</code>.</summary>

Every tax head referenced by a certificate type's calculator rules must exist in Billing for that business service. Create the missing tax heads (see Billing & Payments), then resume the application with `_retry-payment-setup`.

</details>

<details>

<summary>Creating a workflow definition fails with <code>Invalid input data</code>.</summary>

The DIGIT 3.0 Workflow service takes a **flat** process definition (`code`, `name`, …, `states[{…, actions[{code, label, nextState, roles}]}]`) that references states by **code**. A nested `{process, states}` document that references states by ID is rejected. Convert the definition to the flat form. See [Workflow](../configure-digit/workflow.md).

</details>

<details>

<summary>A certificate type is listed by the API but hidden in the employee portal.</summary>

Menus for a certificate type (`LC_<CODE>_MODULE`, `_REPORTS`, `_INBOX`, `_SEARCH`, `_APPLY` in MDMS `access.UIActions` and `access.PermissionActions`) are provisioned when the type is **created through the application programming interface (API)**. A type imported directly into the database never gets them. Create the records for each type that lacks `LC_<CODE>_MODULE`. The overlay's master-data seeding script derives and writes them for you.

</details>

<details>

<summary>Employee-portal menus fail with <code>SCHEMA_DEFINITION_NOT_FOUND_ERR</code> on a fresh tenant.</summary>

The menu data was written before access control had created the MDMS `access.*` schemas. Seed the master data first and the menus afterwards; if menus were seeded too early, re-run the menu step.

</details>

<details>

<summary>Newly created MDMS records (menus, themes, actions) do not appear in searches for up to an hour.</summary>

The MDMS image deployed with the overlay caches search responses in Redis for one hour, and creating a record does not invalidate the cache (updating one does). Wait for the time-to-live (TTL) to expire, or clear the `mdms:*` and `inverse:*` keys in Redis after seeding.

</details>

<details>

<summary>Which Keycloak permissions does LnP need beyond the defaults?</summary>

LnP's citizen and employee flows read bills, business services, document categories and registry data. Five read permissions must therefore be granted to the CITIZEN and EMPLOYEE policies: `billing-v3-bills-get`, `billing-v3-business-services-code-get`, `filestore-v3-document-categories-get`, `filestore-v3-canonical-document-categories-get` and `registry-v3-code-data-registry-get` (the last one to CITIZEN only). The realm configuration of the standard DIGIT 3.0 installation does not grant them, so deploy the platform with `modulith-lnp-overlay-<sha>` image tags whose realm configuration includes them, or add them to existing realms. See Keycloak policy requirements and [Users, Roles & Access.](../configure-digit/users-roles-and-access.md)

</details>

***

### Citizens, employees and payments

<details>

<summary>A citizen created through the API sees no profile and no "My Applications".</summary>

The citizen app treats the Keycloak username as the citizen's **mobile number**. Register citizens with the mobile number as their username, which is what UI self-registration does. Citizens created through the API also need a `mobileNumber` attribute.

</details>

<details>

<summary>Submitting a citizen application fails after the OTP with "That code is incorrect or has expired".</summary>

Check the license-certificate log for `category is required: certificate type '<TYPE>' has a category taxonomy configured`. The real error is a missing category, not the OTP. Either disable the category taxonomy for that certificate type, or make sure its application form collects a category and sends it as `category`. Submissions made through the API with `category` set are processed normally.

</details>

<details>

<summary>OTP verification fails with <code>otp.code: size must be between 0 and 20</code>.</summary>

The OTP bypass code in the `license-certificate` secret is longer than 20 characters. Replace it with a code of 20 characters or fewer (the overlay generates a 16-character code), then re-sync `cluster-configs`.

</details>

<details>

<summary>Applying returns 502 and the OTP service reports <code>Notification.Unavailable</code>.</summary>

Two causes are common:

1. **The `sms-otp-generic` template is missing.** Tenant seeding creates `sms-otp-login`, but LnP's OTP purpose uses the generic template. Create it. See Notifications & Templates.
2. **No real Short Message Service (SMS) provider is configured.** Configure one, or for testing point the provider URL at a sink that returns Hypertext Transfer Protocol (HTTP) 200.

</details>

<details>

<summary>A paid bill does not move the application to <code>PENDING_ISSUANCE</code>.</summary>

License-certificate advances the application when Billing publishes a `PAYMENT_CREATE` event on `billing-create-payment`: it runs the `PAY_LICENSE_FEE` transition and attaches the receipt PDF (identified by the event's file-store ID) to the application. This covers online payments and cash recorded at the counter.

This event is available only with the License & Permits (LnP) overlay; Billing in the standard DIGIT 3.0 installation does not publish it. With a Billing image that does not publish the event, trigger the `PAY_LICENSE_FEE` transition manually.

</details>

<details>

<summary>What is needed for citizen online payment with Stripe?</summary>

* Payment Gateway must read `STRIPE_SECRET_KEY` from its Kubernetes secret, populated with a Stripe **test-mode** key for non-production environments.
* The citizen must be a Keycloak user whose username is the mobile number, with the profile step completed.
* The application must be in _Pending Payment_.
* Billing must publish the `PAYMENT_CREATE` event (see the previous question); with the standard DIGIT 3.0 installation's Billing images, trigger `PAY_LICENSE_FEE` manually after payment.

The flow then runs: **Pay Now** → Stripe Checkout → callback → `PAYMENT_CREATE` event → `PAY_LICENSE_FEE` → _Pending Issuance_, with the receipt PDF attached to the application. See [Billing & Payments](../configure-digit/billing-and-payments.md).

</details>

***

### User interfaces

<details>

<summary>Officers and administrators cannot sign in to the LnP UIs on my domain.</summary>

The published UI images have a Keycloak URL compiled in. For sign-in to work on another domain, build the UI images for your domain and import them after each install, as described in [Deploy License & Permits](../configure-digit/worked-example-license-and-permits.md), step 7. A later overlay sync reverts the UIs to the published tags.

</details>

<details>

<summary>The employee portal console shows <code>Tenant bootstrap failed … Failed to fetch</code> on every page.</summary>

This is benign. The Keycloak login redirect aborts the tenant-configuration request, which is retried successfully afterwards (`net::ERR_ABORTED` followed by `200`).

</details>

<details>

<summary>The validator app console shows <code>GET /accounts/v3/v3/…</code> returning 400.</summary>

This is a known UI defect: the path prefix `/v3` is appended twice. Branding falls back to the defaults, and credential verification itself still works.

</details>

<details>

<summary>The admin studio Deployment page shows "Could not load boundary hierarchies from the server".</summary>

The page requests `GET /boundary/v3/hierarchy` without a `hierarchyType`, which the Boundary service rejects with `400 Missing hierarchyType query parameter`. The LnP tenant does not use a boundary hierarchy (`boundaryConfig.enabled=false` on every certificate type), so the message has no functional impact.

</details>
