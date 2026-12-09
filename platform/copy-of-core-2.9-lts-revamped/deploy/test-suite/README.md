# Test Suite

## Overview

This section describes the end-to-end application programming interface (API) test suite for DIGIT 3.0. It is for platform engineers, implementation partners and contributors who want to verify a DIGIT 3.0 build, add tests for a change, or gate a pipeline on regressions.

{% hint style="info" %}
**Note:** The suite lives in the [`e2e-tests/`](https://github.com/digitnxt/digit3/tree/master/e2e-tests) folder of the `digit3` repository. Paths on these pages are relative to the repository root. For the result of a full run, see the [sample run report](https://github.com/digitnxt/digit3/blob/master/e2e-tests/docs/sample-report.md).
{% endhint %}

{% hint style="info" %}
**Warning:** The suite runs against its own Docker Compose stack of **per-service images** built from the `digit3` service code, not against a standard DIGIT 3.0 installation. That stack includes 17 services: the 16 catalogue services plus **notify**, which is not part of the stock deployment shapes. It also uses the per-service context paths `/accounts` and `/individuals`, whereas the standard DIGIT 3.0 installation serves account at `/account` and individual at `/individual`. See Running against another environment.
{% endhint %}

## Test Strategy

#### Black-box, API-level, end to end

The suite treats DIGIT 3.0 as a black box. It brings up the deployed service images and the infrastructure they need, bootstraps a fresh tenant, and then exercises the platform only through its Hypertext Transfer Protocol (HTTP) APIs. It makes no assumptions about internal code. Each test asserts what a client can observe: status codes, error codes, response bodies, and the state you can read back afterwards, including side effects in other services.

The suite covers three layers:

<table><thead><tr><th width="161.15234375">Layer</th><th width="404.16796875">What is tested</th><th>Where</th></tr></thead><tbody><tr><td>Service APIs</td><td>The <code>/v3</code> header-based routes of the 17 services in the end-to-end (e2e) stack: happy paths, validation rules, missing headers, missing prerequisites, duplicates, not-found, invalid state transitions, boundary values, idempotency and downstream side effects</td><td><code>services/&#x3C;service>/</code></td></tr><tr><td>Cross-service flows</td><td>Multi-service journeys: the workflow lifecycle</td><td><code>flows/</code></td></tr><tr><td>Gateway security</td><td>The API gateway (Kong) plugin chain: JSON Web Token (JWT) validation, tenant header enrichment, role-based access control (RBAC) and session revocation</td><td><code>security/</code></td></tr></tbody></table>

#### Why Karate

[Karate](https://github.com/karatelabs/karate) (version 1.5.1 in the suite's `pom.xml`) fits API-level black-box testing:

* Tests are readable Gherkin feature files, so service owners can review them without reading Java.
* HTTP calls, JavaScript Object Notation (JSON) schema matchers (`#uuid`, `#string`, `#regex …`), polling (`retry until`) and data-driven Scenario Outlines are built in.
* The same features run on a single thread in a fixed order, or in parallel, from one Maven project.
* Karate includes a mock server, which the suite uses to stand in for Short Message Service (SMS) and payment-gateway providers.
* Reports come out as HyperText Markup Language (HTML), Cucumber JSON and JUnit Extensible Markup Language (XML), which continuous integration (CI) systems can consume directly.

#### Correct behaviour is the expectation

Every test asserts the **correct** HTTP semantics, not whatever the platform currently returns. Where a reproduced platform defect makes a correct assertion fail, the scenario is kept and tagged `@bug`. Excluding `@bug` (`--tags ~@bug`) therefore gives a gate that fails only on new regressions, while the `@bug` scenarios track known defects until they are fixed. See Interpreting results.

## Suite Architecture

<figure><img src="../../.gitbook/assets/test-readme-1.png" alt=""><figcaption></figcaption></figure>

### Building Blocks

<table><thead><tr><th width="131.3984375">Component</th><th width="238.48828125">Location under e2e-tests/</th><th>Role</th></tr></thead><tbody><tr><td>Runners</td><td><code>src/test/java/org/digit/e2e/E2ERunner.java</code>, <code>ParallelRunner.java</code></td><td><code>E2ERunner</code> runs setup, every service suite, the flows and the security suite in order on one thread. <code>ParallelRunner</code> runs the services, flows and security folders on a configurable number of threads.</td></tr><tr><td>Default tag filter</td><td><code>src/test/java/org/digit/e2e/Tags.java</code></td><td>Excludes <code>@ignore</code> always, <code>@external</code> when <code>STRIPE_SECRET_KEY</code> is not set, and <code>@security</code> unless the security suite is enabled.</td></tr><tr><td>Secret masking</td><td><code>src/test/java/org/digit/e2e/SecretMasker.java</code></td><td>Masks bearer tokens, Vault tokens, cookies, password-grant form fields and token responses in logs and reports.</td></tr><tr><td>Configuration</td><td><code>src/test/resources/karate-config.js</code></td><td>Selects the environment (<code>local</code> or <code>docker</code>), builds service uniform resource locators (URLs), reads secrets from the environment, sets timeouts and retry defaults.</td></tr><tr><td>Setup</td><td><code>src/test/resources/setup/</code></td><td>Bootstraps the platform in dependency order (<code>@bootstrap</code>) and exposes the result as a shared context.</td></tr><tr><td>Service suites</td><td><code>src/test/resources/services/&#x3C;service>/</code></td><td>One folder per service: a JavaScript request builder plus positive and negative feature files.</td></tr><tr><td>Flows</td><td><code>src/test/resources/flows/</code></td><td>Cross-service journeys tagged <code>@flow</code>.</td></tr><tr><td>Security</td><td><code>src/test/resources/security/gateway-auth.feature</code></td><td>Kong JWT and RBAC chain, tagged <code>@security</code>.</td></tr><tr><td>Shared helpers</td><td><code>src/test/resources/common/</code></td><td><code>auth.feature</code> (Keycloak tokens), <code>keycloak.feature</code> (Keycloak admin checks), <code>utils.js</code> (unique data, headers, polling), <code>run-id.js</code>, and the provider mock.</td></tr><tr><td>Stack</td><td><code>env/</code></td><td>Compose files, <code>stack.sh</code>, <code>health.py</code>, <code>.env.e2e.example</code> and the mock-server image.</td></tr><tr><td>CI sample</td><td><code>ci/github-actions-e2e.yml</code></td><td>A sample GitHub Actions workflow.</td></tr></tbody></table>

### Setup & Data Isolation

Each run generates a run identifier (ID). Setup then creates a tenant `E2E<runId>` with its own Keycloak realm, plus an unconfigured "bare" tenant `E2E<runId>X` that is used for "prerequisite missing" negative tests. Setup configures each service in dependency order: Keycloak SUPERADMIN bootstrap, platform seed, tenant schemas, users, ID generation templates, one-time password (OTP) configuration, boundary, file store, registry, billing, workflow, URL shortener, template config and notify.

Because every test works inside its own run's tenant and generates unique data per scenario, runs never collide and you can rerun the suite repeatedly on the same stack.

### Tags

<table><thead><tr><th width="213.39453125">Tag</th><th>Meaning</th></tr></thead><tbody><tr><td><code>@bootstrap</code></td><td>Platform setup (Karate reserves <code>@setup</code>)</td></tr><tr><td><code>@smoke</code></td><td>One happy path per service</td></tr><tr><td><code>@positive</code> / <code>@negative</code></td><td>Scenario type</td></tr><tr><td><code>@&#x3C;service></code></td><td><code>account</code>, <code>apportion</code>, <code>billing</code>, <code>boundary</code>, <code>employee</code>, <code>filestore</code>, <code>idgen</code>, <code>individual</code>, <code>localization</code>, <code>notify</code>, <code>otp</code>, <code>pgservice</code>, <code>registry</code>, <code>templateconfig</code>, <code>urlshortener</code>, <code>workflow</code></td></tr><tr><td><code>@flow</code></td><td>Cross-service flows</td></tr><tr><td><code>@bug</code></td><td>Known platform defect; asserts the correct behaviour</td></tr><tr><td><code>@async</code> / <code>@slow</code></td><td>Polls for eventual effects / takes longer than 30 seconds</td></tr><tr><td><code>@external</code></td><td>Needs real third-party credentials; runs only if <code>STRIPE_SECRET_KEY</code> is set</td></tr><tr><td><code>@security</code></td><td>Kong JWT and RBAC chain</td></tr></tbody></table>

## In this section

<table><thead><tr><th width="196.45703125">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="run-test-suite.md">Run the test suite</a></td><td>Bring up the e2e stack, configure credentials, run all or part of the suite and read the reports.</td></tr><tr><td><a href="authoring-tests.md">Authoring Tests</a></td><td>Conventions, shared helpers, assertions and known pitfalls for writing new tests.</td></tr><tr><td><a href="coverage.md">Coverage</a></td><td>What each service suite and flow covers, and what is not yet covered.</td></tr><tr><td><a href="continuous-integration.md">Continuous Integration</a></td><td>The sample GitHub Actions workflow, gating and published artifacts.</td></tr><tr><td><a href="performance-test-report.md">Performance Testing Report</a></td><td>Load test results for each service: throughput, response times, errors, resource usage and the issues found.</td></tr></tbody></table>
