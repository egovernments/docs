# Run Test Suite

## Overview

This page explains how to start the end-to-end (e2e) stack, configure credentials, run the Karate suite and find its reports. It is for engineers running the suite on a workstation or a build agent.

{% hint style="info" %}
**Note:** The suite lives in the [`e2e-tests/`](https://github.com/digitnxt/digit3/tree/master/e2e-tests) folder. Run every command on this page from the root of a `digit3` checkout.
{% endhint %}

### Pre-requisites

<table><thead><tr><th width="146.47265625">Requirement</th><th>Detail</th></tr></thead><tbody><tr><td>Docker</td><td>Docker with <strong>8 GB of memory or more</strong> available. The stack uses about 5.2 GB: 17 services (the 16 catalogue services plus notify) capped at 256 MB each, plus infrastructure.</td></tr><tr><td>Java</td><td><strong>Java Development Kit (JDK) 17 or 21</strong>. If your default JDK is newer, set <code>JAVA_HOME</code> to a JDK 17 or 21 installation.</td></tr><tr><td>Maven</td><td><strong>Maven 3.9 or later</strong>, to run the tests from your machine.</td></tr><tr><td>Python 3</td><td>Used by <code>env/health.py</code> to wait for the services to report healthy.</td></tr><tr><td>Credentials file</td><td><code>e2e-tests/env/.env.e2e</code>, created from the example file (see Configuration).</td></tr></tbody></table>

## Steps

### Bring up the stack

The stack is defined in `e2e-tests/env/docker-compose.e2e.yml` (Compose project name `digit3-e2e`). `e2e-tests/env/stack.sh` is a thin wrapper around `docker compose` that passes the env file and the compose file for you; any other arguments are passed straight through to Compose.

#### 1. Create the credentials file

```bash
cp e2e-tests/env/.env.e2e.example e2e-tests/env/.env.e2e
```

Fill in the values (see Configuration). The file is git-ignored. `stack.sh` exits with an error if it is missing.

#### 2. Start the platform

```bash
e2e-tests/env/stack.sh up -d
```

The first run pulls the images. The workflow service is built from repository source on the first run (about five minutes, once).

#### 3. Wait until every service is healthy

```bash
e2e-tests/env/health.py
```

`health.py` polls each service's `/actuator/health` endpoint on its published host port and exits with `0` when all 17 services in the stack (the 16 catalogue services plus notify) report `UP`. It accepts an optional timeout in seconds (default 300) and an optional list of services, for example `e2e-tests/env/health.py 600 billing idgen`.

### About the stack

#### What the stack contains

<table><thead><tr><th width="200.20703125">Group</th><th>Components</th></tr></thead><tbody><tr><td>DIGIT 3.0 services</td><td>account, apportion, billing, boundary, employee, filestore, idgen, individual, localisation, notification, notify, otp, pg-service, registry, template-config, url-shortener, workflow; every service except notify and pg-service has a Flyway migration container</td></tr><tr><td>Infrastructure</td><td>PostgreSQL with PostGIS (one database per service), Kafka (pub/sub), Valkey (Redis-compatible, Compose service <code>redis</code>), Keycloak, OpenBao (Vault-compatible, Compose service <code>vault</code>), SeaweedFS as an object store compatible with Amazon Simple Storage Service, or S3 (Compose service <code>objectstore</code>, reachable on the network alias <code>minio</code>, port 9000)</td></tr><tr><td>Application programming interface (API) gateway</td><td>Kong, with the production route and plugin chain applied only under the <code>security</code> profile</td></tr><tr><td>Test doubles</td><td>A Karate mock server for the Short Message Service (SMS) provider SMSCountry and the payment gateways Axis and Paytm; Mailpit for Simple Mail Transfer Protocol (SMTP) email</td></tr><tr><td>Optional profiles</td><td><code>security</code> (<code>kong-setup</code>), <code>runner</code> (<code>karate-runner</code>, runs the suite inside the network), <code>cdc</code> (cdc-audit; out of scope for the suite)</td></tr></tbody></table>

All services listen on port 8080 inside the Compose network, under the context paths that the gateway routes to. For runs from your machine, each service is published on a host port in the `18xxx` range.

<details>

<summary>Published host ports</summary>

<table><thead><tr><th width="230.5625">Component</th><th>Host URL</th></tr></thead><tbody><tr><td>account</td><td><code>http://localhost:18094/accounts</code></td></tr><tr><td>apportion</td><td><code>http://localhost:18280/apportion</code></td></tr><tr><td>billing</td><td><code>http://localhost:18081/billing</code></td></tr><tr><td>boundary</td><td><code>http://localhost:18093/boundary</code></td></tr><tr><td>employee</td><td><code>http://localhost:18082/employee</code></td></tr><tr><td>filestore</td><td><code>http://localhost:18102/filestore</code></td></tr><tr><td>idgen</td><td><code>http://localhost:18100/idgen</code></td></tr><tr><td>individual</td><td><code>http://localhost:18105/individuals</code></td></tr><tr><td>localisation</td><td><code>http://localhost:18088/localization</code></td></tr><tr><td>notification</td><td><code>http://localhost:18091/notification</code></td></tr><tr><td>notify</td><td><code>http://localhost:18090/notify</code></td></tr><tr><td>otp</td><td><code>http://localhost:18110/otp</code></td></tr><tr><td>pg-service</td><td><code>http://localhost:18900/pg-service</code></td></tr><tr><td>registry</td><td><code>http://localhost:18104/registry</code></td></tr><tr><td>template-config</td><td><code>http://localhost:18092/template-config</code></td></tr><tr><td>url-shortener</td><td><code>http://localhost:18098/url-shortener</code></td></tr><tr><td>workflow</td><td><code>http://localhost:18085/workflow</code></td></tr><tr><td>Keycloak</td><td><code>http://localhost:18080/keycloak</code></td></tr><tr><td>Kong (proxy)</td><td><code>http://localhost:18000</code></td></tr><tr><td>Mock server</td><td><code>http://localhost:18989</code></td></tr><tr><td>Mailpit</td><td><code>http://localhost:18025</code></td></tr><tr><td>OpenBao (Vault API)</td><td><code>http://localhost:18200</code></td></tr><tr><td>Object store (S3)</td><td><code>http://localhost:9000</code></td></tr></tbody></table>

</details>

#### Service images and building from source

Services run from the deployed images pinned in `env/docker-compose.e2e.yml`. You can override any service image in `env/.env.e2e` and restart only that service:

```bash
# in e2e-tests/env/.env.e2e
BILLING_IMAGE=<registry>/billing:<new-tag>
```

```bash
e2e-tests/env/stack.sh up -d billing
```

The variables follow the pattern `<SERVICE>_IMAGE` and `<SERVICE>_DB_IMAGE` (for the migration image).

<table><thead><tr><th width="177.078125">Case</th><th>How</th></tr></thead><tbody><tr><td>Workflow</td><td>Built from repository source by default. To use a published image instead, set <code>WORKFLOW_IMAGE</code> and <code>WORKFLOW_DB_IMAGE</code>.</td></tr><tr><td>Any other service from source</td><td><code>e2e-tests/env/stack.sh -f e2e-tests/env/docker-compose.source.yml up -d --build &#x3C;service></code>. The override file builds the services and their migration images from the repository. Compose resolves the <code>-f</code> path from your current directory, so adjust it if you are not at the repository root.</td></tr><tr><td>Build the locally built images one at a time</td><td><code>e2e-tests/env/build-all.sh</code> builds each stack image that has a build definition (such as workflow and the mock server) sequentially and reports failures, which is safe on an 8 GB Docker virtual machine (VM).</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** `stack.sh` limits parallel builds (`COMPOSE_PARALLEL_LIMIT`, default `2`) and defaults `BUILDX_BUILDER` to `desktop-linux`, the Docker Desktop builder. If you build images on a machine without Docker Desktop, set `BUILDX_BUILDER` to a builder that exists on your machine.
{% endhint %}

#### Stopping the stack

```bash
e2e-tests/env/stack.sh down        # stop, keep data
e2e-tests/env/stack.sh down -v     # stop and wipe all data
```

Use `e2e-tests/env/stack.sh ps`, `logs <service>` and `restart <service>` for day-to-day operation. On a shared stack, do not run `down` or `down -v`, and do not recreate PostgreSQL or Keycloak.

### Configuration

#### The `.env.e2e` file

`run.sh` and `stack.sh` both load `e2e-tests/env/.env.e2e` (override the location with `E2E_ENV_FILE`). Every value is a local, throwaway credential for the test stack; never reuse secrets from a real environment.

<table><thead><tr><th width="250.4609375">Variable</th><th>Purpose</th></tr></thead><tbody><tr><td><code>SCHEMA_SEPARATION</code></td><td><code>true</code> (default): each service creates a schema per tenant, and setup calls <code>POST &#x3C;context>/internal/migrate</code>. <code>false</code>: shared tables filtered by tenant identifier (ID).</td></tr><tr><td><code>KEYCLOAK_ADMIN_USER</code>, <code>KEYCLOAK_ADMIN_PASSWORD</code></td><td>Keycloak master admin. Setup uses these to create the SUPERADMIN role and the <code>e2e-platform</code> client. <code>KEYCLOAK_ADMIN_PASSWORD</code> is required.</td></tr><tr><td><code>REALM_CLIENT_SECRET_KEY</code></td><td>Key each new tenant realm's <code>auth-server</code> and <code>employee-iam-client</code> secrets are derived from (at least 32 characters). Account, employee and the suite's sign-ins all use it.</td></tr><tr><td><code>MINIO_ROOT_USER</code>, <code>MINIO_ROOT_PASSWORD</code></td><td>Object store credentials. The names are kept from MinIO; SeaweedFS uses them as its S3 access key and secret key.</td></tr><tr><td><code>VAULT_DEV_ROOT_TOKEN</code></td><td>Development root token for OpenBao (name kept from Vault).</td></tr><tr><td><code>OTP_HMAC_SECRET</code>, <code>INDIVIDUAL_HMAC_SECRET</code></td><td>Hash-based message authentication code (HMAC) keys used by otp to hash one-time passwords (OTPs) and by individual to hash personally identifiable information (PII) for search.</td></tr><tr><td><code>PG_MERCHANT_SECRET</code></td><td>Used as the Axis secret (must be hex) and the Paytm Advanced Encryption Standard (AES) key (16, 24 or 32 characters). Use 32 hex characters.</td></tr><tr><td><code>STRIPE_SECRET_KEY</code></td><td>Leave empty to skip the <code>@external</code> Stripe tests.</td></tr><tr><td><code>POSTGRES_IMAGE</code>, <code>KEYCLOAK_IMAGE</code></td><td>Infrastructure image overrides. The default PostgreSQL image is a multi-arch PostGIS build.</td></tr><tr><td><code>CDC_CAPTURE_DB</code>, <code>CDC_JAVA_ARGS</code></td><td>Only for the optional <code>cdc</code> profile.</td></tr></tbody></table>

#### Schema mode

By default every service runs schema-per-tenant (`SCHEMA_SEPARATION=true`). In the current stack, boundary and registry are pinned to shared tables because their images do not work in per-tenant mode. Set `SCHEMA_SEPARATION=false` to run everything on shared tables. The sample continuous integration (CI) workflow runs the suite in both modes.

#### Karate environments

`src/test/resources/karate-config.js` reads secrets only from the environment (nothing is hard-coded) and selects service uniform resource locators (URLs) by `-Dkarate.env`:

| `-Dkarate.env`    | Where the tests run                                                                          | Service URLs                                         |
| ----------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `local` (default) | On your machine                                                                              | `http://localhost:18xxx/<context>` (published ports) |
| `docker`          | Inside the Compose network: `e2e-tests/env/stack.sh --profile runner run --rm karate-runner` | `http://<service>:8080/<context>`                    |

`karate-config.js` also sets a 10-second connect timeout, a 60-second read timeout and a default of 30 retries at one-second intervals for `retry until`.

{% hint style="info" %}
**Note:** The SeaweedFS object store answers on the network alias `minio`, so file store presigned URLs are signed for the host `minio:9000`. To follow them from your machine, add `127.0.0.1 minio` to `/etc/hosts`, or run in the `docker` environment.
{% endhint %}

### Run Tests

`e2e-tests/run.sh` loads `.env.e2e` into the environment and runs `mvn test` on the suite's `pom.xml`, passing through any arguments.

<table><thead><tr><th width="292.12890625">Goal</th><th>Command</th></tr></thead><tbody><tr><td>Full ordered run (<code>E2ERunner</code>: setup, services, flows, security on one thread)</td><td><code>e2e-tests/run.sh</code></td></tr><tr><td>Parallel run</td><td><code>e2e-tests/run.sh -Dtest=ParallelRunner -Dthreads=5</code></td></tr><tr><td>Smoke test: one happy path per service</td><td><code>e2e-tests/run.sh -Dkarate.options="--tags @smoke"</code></td></tr><tr><td>One service, by tag</td><td><code>e2e-tests/run.sh -Dkarate.options="--tags @billing"</code></td></tr><tr><td>One folder</td><td><code>e2e-tests/run.sh -Dkarate.options="classpath:services/idgen"</code></td></tr><tr><td>Regression gate: ignore known platform defects</td><td><code>e2e-tests/run.sh -Dkarate.options="--tags ~@bug"</code></td></tr></tbody></table>

{% hint style="info" %}
**Warning:** Pass only **one** classpath path per run in `karate.options`; a second path is ignored. A tag expression passed in `karate.options` replaces the runner's default tag filter entirely.
{% endhint %}

#### Default tag filter

When you do not pass `--tags`, both runners apply the filter in `Tags.java`:

* `@ignore` is always excluded (helper features such as `auth.feature` and `setup/context.feature` carry it).
* `@external` is excluded unless `STRIPE_SECRET_KEY` is set.
* `@security` is excluded unless you pass `-Dsecurity=true` (or set `E2E_SECURITY=true`).

#### Parallelism

`ParallelRunner` runs `services/`, `flows/` and `security/` on `-Dthreads` threads (default 5). Each feature obtains its prerequisites from `setup/context.feature` through `karate.callSingle`, so setup still runs exactly once per Java Virtual Machine (JVM). If several people run the suite at the same time from one checkout, give each run its own report folder with `-Dkarate.output.dir=<dir>` so they do not overwrite each other.

#### Reusing tenants while you iterate

Each run normally creates a new run ID, tenant and Keycloak realm, and setup takes about 30 seconds. To reuse an earlier run's tenants and realms, fix the run ID:

```bash
E2E_RUN_ID=DEV1 e2e-tests/run.sh -Dkarate.options="--tags @idgen"
```

Setup then takes about 20 seconds and creates no new realms, which saves Keycloak memory and central processing unit (CPU) time. Data persists across your runs, so keep test data unique per scenario. CI uses a fresh run ID. `-Drun.id=<id>` has the same effect.

#### Gateway security suite

The `@security` suite runs through Kong with the real plugin chain. Apply the gateway routes and plugins first, then enable the suite:

```bash
e2e-tests/env/stack.sh --profile security up kong-setup
e2e-tests/run.sh -Dsecurity=true -Dkarate.options="--tags @security"
```

`kong-setup` applies `src/services/kong/setup.py` from the repository to the stack's Kong instance.

### Reports

| Output                                                                                | Location (under e2e-tests/)                                                             |
| ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| HyperText Markup Language (HTML) summary                                              | `target/karate-reports/karate-summary.html`                                             |
| Per-feature results (machine-readable)                                                | `target/karate-reports/*.karate-json.txt` (see `scenarioResults[].failed` and `.error`) |
| Cucumber JavaScript Object Notation (JSON) and JUnit Extensible Markup Language (XML) | Alongside the HTML report in `target/karate-reports/`                                   |
| Surefire reports                                                                      | `target/surefire-reports/`                                                              |
| Full Hypertext Transfer Protocol (HTTP) log                                           | `target/karate.log`                                                                     |

Karate's HTTP logs and reports mask credentials. `SecretMasker` is registered as Karate's log modifier and replaces these values with `***`:

* the `Authorization`, `X-Vault-Token` and `Cookie` header values;
* `password`, `client_secret`, `refresh_token` and `passwd` form fields, in uniform resource identifiers (URIs) and bodies;
* `access_token`, `refresh_token`, `id_token`, `password`, `client_secret`, `secret` and `value` fields in JSON bodies.

### Interpret Results

<table><thead><tr><th width="215.125">Result</th><th>Meaning</th></tr></thead><tbody><tr><td>Scenario passes</td><td>The platform behaves correctly for that case.</td></tr><tr><td>A <code>@bug</code> scenario fails</td><td>Expected. The scenario asserts the correct behaviour for a known, reproduced platform defect, and keeps failing until the defect is fixed.</td></tr><tr><td>A <code>@bug</code> scenario passes</td><td>The platform now returns the correct behaviour for that case, which suggests the defect is fixed. Review the scenario and its tag.</td></tr><tr><td>Any other scenario fails</td><td>A new regression, an environment problem, or a test defect. Check <code>target/karate.log</code> and the stack logs (<code>e2e-tests/env/stack.sh logs &#x3C;service></code>).</td></tr></tbody></table>

For a pass/fail gate that fails only on new regressions, run with `--tags ~@bug`. A full ordered run executes 1,246 test cases (Scenario Outline rows counted individually) in under seven minutes on a single thread. See Coverage for the per-service figures.

### Running against another environment

The suite is designed for the Compose stack above, but it can also run against another stack, such as a shared development or quality assurance (QA) installation of DIGIT 3.0. Describe that stack in environment variables (for example in `env/.env.e2e`) and run with `-Dkarate.env=<name>`, where `<name>` is any name other than `local` or `docker`:

<table><thead><tr><th width="223.11328125">Variable</th><th>Purpose</th></tr></thead><tbody><tr><td><code>E2E_HOSTS_FILE</code></td><td>Path to a JSON file mapping each key of the built-in host maps in <code>karate-config.js</code> (<code>account</code>, <code>billing</code>, …, <code>keycloak</code>, <code>kong</code>, <code>mocks</code>, <code>vault</code>, <code>objectstore</code>) to a base URL the runner can reach</td></tr><tr><td><code>KEYCLOAK_ISSUER_BASE</code></td><td>Keycloak's frontend URL (<code>KC_HOSTNAME</code>), the issuer prefix of its tokens. Defaults to <code>http://keycloak:8080/keycloak</code></td></tr><tr><td><code>E2E_MOCKS_INTERNAL_URL</code></td><td>The mock server as the services reach it, used in webhook, API-mapping and payment-gateway URLs. Defaults to <code>http://mocks:8989</code></td></tr><tr><td><code>VAULT_DEV_ROOT_TOKEN</code></td><td>Optional. A token that can create <code>transit/keys/registry-*</code>; without it, setup skips the registry signing key and the Vault audit scenarios fail</td></tr></tbody></table>

For the result of a full run on such an environment, see `e2e-tests/docs/sample-report.md`.

Before you do, note what the suite assumes about its target:

* The service list and context paths match the e2e stack: 17 services including notify, with account at `/accounts` and individual at `/individuals`. The standard DIGIT 3.0 installation does not deploy notify and serves account at `/account` and individual at `/individual`, so adjust the URLs in `karate-config.js` and expect the notify scenarios (and the readiness check that requires notify) to need changes.
* Service URLs address each service directly by context path. Only the `@security` suite goes through Kong. The runner must therefore reach every service directly.
* Setup creates tenants and Keycloak realms on every run and needs the Keycloak master admin credentials.
* Some tests depend on the mock server: one-time password (OTP) delivery, payment callbacks, template-config API mappings and registry webhooks. That environment's services must send to the mocks as well, so run the mock server where they can reach it. It is `common/mocks/providers-mock.feature`, served by the Karate standalone Java Archive (JAR).

Use a disposable, non-production environment for this.

## Troubleshooting

<table><thead><tr><th width="269.56640625">Symptom</th><th>Cause and fix</th></tr></thead><tbody><tr><td><code>missing .../.env.e2e</code> from <code>stack.sh</code></td><td>Copy <code>env/.env.e2e.example</code> to <code>env/.env.e2e</code> and fill it in.</td></tr><tr><td><code>missing required environment variable KEYCLOAK_ADMIN_PASSWORD</code></td><td><code>karate-config.js</code> could not find it. Set it in <code>.env.e2e</code> and run through <code>run.sh</code>, which loads the file.</td></tr><tr><td><code>unknown karate.env</code></td><td>Only <code>local</code> and <code>docker</code> are defined. Add a host map in <code>karate-config.js</code> for other environments.</td></tr><tr><td>Builds fail or the Docker VM runs out of memory</td><td>Build fewer images at a time (<code>COMPOSE_PARALLEL_LIMIT</code>) or use <code>env/build-all.sh</code>. Give Docker at least 8 GB.</td></tr><tr><td>Presigned file store URLs fail from the host</td><td>Add <code>127.0.0.1 minio</code> to <code>/etc/hosts</code>, or use the <code>docker</code> environment.</td></tr><tr><td>Maven fails with a newer JDK</td><td>Set <code>JAVA_HOME</code> to JDK 17 or 21.</td></tr><tr><td><code>@security</code> scenarios do not run</td><td>Pass <code>-Dsecurity=true</code> and apply <code>kong-setup</code> first.</td></tr></tbody></table>
