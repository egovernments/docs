# Continuous Integration

## Overview

This page describes the sample GitHub Actions workflow that ships with the end-to-end suite: what it does, how to adopt it in your repository, how it gates a build, and which artefacts it publishes. It is for engineers who maintain continuous integration (CI) for DIGIT 3.0 or a fork of it.

{% hint style="info" %}
**Note:** The workflow is at `e2e-tests/ci/github-actions-e2e.yml` in the [`e2e-tests/`](https://github.com/digitnxt/digit3/tree/master/e2e-tests) folder. It is a **sample**, not an active workflow: it runs only after you copy it into `.github/workflows/`.
{% endhint %}

### What the workflow does

<div align="left"><figure><img src="../../.gitbook/assets/test-continuous-integration-1.png" alt="" width="275"><figcaption></figcaption></figure></div>

<table><thead><tr><th width="170.9375">Setting</th><th>Value</th></tr></thead><tbody><tr><td>Triggers</td><td><code>workflow_dispatch</code> (manual) and a nightly <code>schedule</code> (<code>0 2 * * *</code>)</td></tr><tr><td>Runner</td><td><code>ubuntu-latest</code> (standard hosted runners provide 16 GB of random-access memory (RAM) and 4 virtual central processing units (vCPUs); see <a href="https://docs.github.com/en/actions/reference/runners/github-hosted-runners">GitHub-hosted runners</a>)</td></tr><tr><td>Timeout</td><td>60 minutes per job</td></tr><tr><td>Matrix</td><td><code>schema_separation: ["true", "false"]</code>, with <code>fail-fast: false</code>, so both schema modes always run</td></tr><tr><td>Java</td><td>Temurin 21 via <code>actions/setup-java</code>, with Maven caching</td></tr></tbody></table>

## Steps

<table><thead><tr><th width="236.45703125">Step</th><th>What it runs</th></tr></thead><tbody><tr><td>Write stack credentials</td><td>Writes <code>e2e-tests/env/.env.e2e</code> from repository secrets and the matrix's <code>SCHEMA_SEPARATION</code>, and pins <code>POSTGRES_IMAGE=postgis/postgis:15-3.4</code></td></tr><tr><td>Start the stack</td><td><code>e2e-tests/env/stack.sh up -d --build</code>, then <code>python3 e2e-tests/env/health.py 600</code> (waits up to ten minutes)</td></tr><tr><td>Run suite (gate)</td><td><code>e2e-tests/run.sh -Dkarate.options="--tags ~@bug --tags ~@external"</code></td></tr><tr><td>Run known-bug scenarios</td><td><code>e2e-tests/run.sh -Dkarate.options="--tags @bug" -Dkarate.output.dir=target/karate-reports-bugs</code>, with <code>continue-on-error: true</code></td></tr><tr><td>Publish reports</td><td>Uploads the report folders and log as an artifact (always)</td></tr><tr><td>Stack logs on failure</td><td><code>e2e-tests/env/stack.sh logs --no-color > stack.log</code>, uploaded as an artifact (only on failure)</td></tr><tr><td>Tear down</td><td><code>e2e-tests/env/stack.sh down -v</code> (always)</td></tr></tbody></table>

## Gating

The gate step excludes two tags:

* `@bug`: scenarios that assert the correct behaviour for known, reproduced platform defects. They fail until the defect is fixed, so they are excluded from the gate and run separately for information.
* `@external`: scenarios that need real third-party credentials (Stripe).

The job therefore fails only on **new regressions**. Because the gate passes explicit `--tags`, it replaces the runners' default tag filter. The gate does not exclude `@security`. These scenarios need the Kong routes and plugins applied with the `security` profile (see Running the Suite). Either add that step to your workflow, or add `--tags ~@security` to the gate.

The known-bug run is informational: `continue-on-error: true` means its result never fails the job. Use its report to see when a defect has been fixed.

### Artefacts

<table><thead><tr><th width="200.0234375">Artifact</th><th width="381.87890625">Contents</th><th>When</th></tr></thead><tbody><tr><td><code>karate-reports-schema-&#x3C;mode></code> (mode is <code>true</code> or <code>false</code>)</td><td><code>e2e-tests/target/karate-reports</code> (gate run), <code>e2e-tests/target/karate-reports-bugs</code> (known-bug run), <code>e2e-tests/target/surefire-reports</code>, <code>e2e-tests/target/karate.log</code></td><td>Always</td></tr><tr><td><code>stack-logs-&#x3C;mode></code></td><td><code>stack.log</code>: logs from every container in the stack</td><td>Only when the job fails</td></tr></tbody></table>

Open `karate-summary.html` in a report folder for the readable summary. The Cucumber JavaScript Object Notation (JSON) and JUnit Extensible Markup Language (XML) files next to it can feed test-report integrations. Tokens and secrets are masked in the Karate reports and `karate.log`; `stack.log` contains raw container logs and is not masked by the suite.

## Adopting The Workflow

### 1. Copy the workflow

```bash
mkdir -p .github/workflows
cp e2e-tests/ci/github-actions-e2e.yml .github/workflows/e2e.yml
```

### 2. Create the repository secrets

Create these secrets in your repository settings. They are throwaway values for the CI stack only; do not reuse credentials from any real environment.

| Secret                        | Written to                                         |
| ----------------------------- | -------------------------------------------------- |
| `E2E_KEYCLOAK_ADMIN_PASSWORD` | `KEYCLOAK_ADMIN_PASSWORD`                          |
| `E2E_REALM_CLIENT_SECRET_KEY` | `REALM_CLIENT_SECRET_KEY` (at least 32 characters) |
| `E2E_MINIO_PASSWORD`          | `MINIO_ROOT_PASSWORD`                              |
| `E2E_VAULT_TOKEN`             | `VAULT_DEV_ROOT_TOKEN`                             |
| `E2E_HMAC_SECRET`             | `OTP_HMAC_SECRET`, `INDIVIDUAL_HMAC_SECRET`        |
| `E2E_PG_MERCHANT_SECRET`      | `PG_MERCHANT_SECRET` (use 32 hex characters)       |

The workflow sets `KEYCLOAK_ADMIN_USER=admin` and `MINIO_ROOT_USER=e2e-minio` directly.

### 3. Adjust triggers and scope

* Add `push` or `pull_request` triggers if you want the suite on every change; the sample runs only manually and nightly.
* To run Stripe tests, add a `STRIPE_SECRET_KEY` secret, write it to `.env.e2e`, and drop `--tags ~@external` from the gate.
* `stack.sh` defaults `BUILDX_BUILDER` to `desktop-linux` (the Docker Desktop builder). On a Linux runner without Docker Desktop, set `BUILDX_BUILDER` in the job's `env` to a builder that exists on the runner.
* To test other service images, set `<SERVICE>_IMAGE` and `<SERVICE>_DB_IMAGE` in the generated `.env.e2e`. Most services are pulled as pinned images; workflow is built from source until you set `WORKFLOW_IMAGE` and `WORKFLOW_DB_IMAGE` to a published image.

### 4. Run it once manually

Trigger the workflow from the Actions tab (`workflow_dispatch`) and confirm that both matrix jobs pass the gate and publish their artefacts.

{% hint style="info" %}
**Warning:** The stack needs about 5.2 GB of memory for the services and infrastructure. Standard hosted runners are sufficient; if you use self-hosted runners, give them at least 8 GB for Docker.
{% endhint %}

### Using another CI system

The workflow is a thin layer over three scripts, so it ports to any CI system that can run Docker, Python 3 and a Java Development Kit (JDK) 17 or 21 with Maven:

1. Write `e2e-tests/env/.env.e2e` from your secret store.
2. Start the stack and wait for it to become healthy: `e2e-tests/env/stack.sh up -d --build` and `python3 e2e-tests/env/health.py 600`.
3. Run the gate: `e2e-tests/run.sh -Dkarate.options="--tags ~@bug --tags ~@external"`.
4. Archive `e2e-tests/target/karate-reports`, `e2e-tests/target/surefire-reports` and `e2e-tests/target/karate.log`.
5. Tear down the stack: `e2e-tests/env/stack.sh down -v`.
