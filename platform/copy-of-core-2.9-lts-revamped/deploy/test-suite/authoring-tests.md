# Authoring Tests

## Overview

This page describes the pattern every test in the DIGIT 3.0 end-to-end suite follows, so that new tests stay consistent, isolated and reliable. It is for contributors adding coverage for a new endpoint, a new service or a bug fix.

{% hint style="info" %}
**Note:** The suite lives in the [`e2e-tests/`](https://github.com/digitnxt/digit3/tree/master/e2e-tests) folder. Its reference implementation is `src/test/resources/services/idgen/`, together with `services/account/`. Paths below are relative to `e2e-tests/`.
{% endhint %}

## Details

```bash
export JAVA_HOME=<path-to-JDK-17-or-21>

# run one folder (one classpath path per run; a second path is ignored)
e2e-tests/run.sh -q -Dkarate.options="classpath:services/<dir>"

# or run by tag
e2e-tests/run.sh -q -Dkarate.options="--tags @billing"
```

* **Reuse your tenants while iterating.** `E2E_RUN_ID=<RUN-ID> e2e-tests/run.sh …` reuses the tenants and realms from an earlier run with the same identifier (ID). Setup then takes about 20 seconds instead of about 30, and no new Keycloak realms are created. Data persists between your runs, so keep codes unique per scenario.
* **Isolate your reports** when others run suites from the same checkout: add `-Dkarate.output.dir=<your-dir>`.
* **Results:** `target/karate-reports/*.karate-json.txt` (`scenarioResults[].failed` and `.error`) and the full Hypertext Transfer Protocol (HTTP) log in `target/karate.log`.
* **Shared stacks:** do not run `stack.sh down` or `down -v`, and do not recreate PostgreSQL or Keycloak, while other suites are running against the same stack. Use `stack.sh ps`, `logs <service>` and `restart <service>` instead.

### Service Suite Structure&#x20;

Each service has one directory:

```
services/<dir>/
  <dir>.js                  request builders (self-contained JS functions)
  <area>-positive.feature   @<tag> @positive, including one @smoke scenario per service
  <area>-negative.feature   @<tag> @negative; Scenario Outline with Examples for validation rules
```

<table><thead><tr><th width="185.73828125">Element</th><th>Convention</th></tr></thead><tbody><tr><td>Service tag</td><td><code>@&#x3C;tag></code> is one of <code>account</code>, <code>apportion</code>, <code>billing</code>, <code>boundary</code>, <code>employee</code>, <code>filestore</code>, <code>idgen</code>, <code>individual</code>, <code>localization</code>, <code>notify</code>, <code>otp</code>, <code>pgservice</code>, <code>registry</code>, <code>templateconfig</code>, <code>urlshortener</code>, <code>workflow</code>. Karate tags must not contain <code>-</code>.</td></tr><tr><td>Type tag</td><td><code>@positive</code> or <code>@negative</code> on every scenario; <code>@smoke</code> on one happy path per service.</td></tr><tr><td>Other tags</td><td><code>@bug</code> (correct expectation for a known defect; add a comment that identifies the defect), <code>@slow</code> (longer than 30 seconds), <code>@async</code> (polls for eventual effects), <code>@external</code> (needs real third-party credentials).</td></tr><tr><td>Request builders</td><td>A <code>&#x3C;dir>.js</code> file that returns an object of functions building minimal valid payloads, with optional overrides.</td></tr><tr><td>Validation rules</td><td>A Scenario Outline with an Examples row per rule, asserting the exact status and error code.</td></tr></tbody></table>

If a service needs new configuration before it can be tested, add a setup step under `setup/` and wire it into `setup/context.feature` in dependency order.

### Every feature starts the same way

```gherkin
Background:
  * def ctx = karate.callSingle('classpath:setup/context.feature').ctx
  * def h = utils.headers(ctx.tenant.code, 'e2e-<svc>')
```

`karate.callSingle` runs setup the first time any feature needs it and caches the result for the rest of the Java Virtual Machine (JVM), so a feature can run on its own and the full suite still performs setup exactly once. `utils.headers` returns the standard DIGIT header set for direct service calls: `X-Tenant-ID`, `X-User-ID` and a unique `X-Request-ID`.

#### The shared context (`ctx`)

<table><thead><tr><th width="239.8203125">Field</th><th>Content</th></tr></thead><tbody><tr><td><code>tenant</code></td><td><code>{ id, code, name, adminEmail, adminPassword, adminUserId }</code>: the configured run tenant</td></tr><tr><td><code>bareTenant</code></td><td>A tenant with schemas only and no configuration. Use it for "prerequisite missing" negative tests.</td></tr><tr><td><code>users.employee</code></td><td><code>{ username, password, userId }</code>: an EMPLOYEE-only user in the tenant realm</td></tr><tr><td><code>idgenTemplates</code></td><td><code>BillNumber</code>, <code>ReceiptNumber</code>, <code>TransactionNumber</code>, <code>TxnID</code>, <code>registryId</code>, <code>individual</code>, <code>EmployeeCode</code></td></tr><tr><td><code>otpConfigs</code></td><td><code>[{ purpose, id }]</code> for login, registration and transaction</td></tr><tr><td><code>boundary</code></td><td><code>{ hierarchyType, hierarchyId, city, ward, insideWard: { latitude, longitude }, insideCityOnly }</code></td></tr><tr><td><code>filestore</code></td><td><code>{ module, docCode }</code> (active; pdf, png and txt; 1 KB to 5 MB). A <code>billing</code> category also exists.</td></tr><tr><td><code>registry</code></td><td><code>{ vaultKey, bankAccount: { id, accountNumber } }</code>, plus the schema <code>bank-account</code></td></tr><tr><td><code>billing</code></td><td><code>{ businessService, taxHeads: { rebate, tax, arrear } }</code>. The business service allows CASH and ONLINE.</td></tr><tr><td><code>workflow</code></td><td><code>{ processCode, processId, version }</code>, built from <code>data/workflow/process-definition.json</code></td></tr><tr><td><code>urlShortener.configId</code>, <code>templateConfig.templateId</code>, <code>notify</code></td><td>IDs of the configuration created by setup; <code>notify</code> is <code>{ mappingId, templateCode }</code></td></tr></tbody></table>

The platform tenant `default` also has notify and otp seed data that setup creates if missing (for example, a Short Message Service (SMS) mapping to the SMSCountry provider and the `otp-login`, `otp-transaction`, `otp-password-reset`, `otp-generic` and `account-tenant-temp-password` configs).

#### Values available in every feature

<table><thead><tr><th width="323.8359375">Value</th><th>Content</th></tr></thead><tbody><tr><td><code>urls.&#x3C;svc></code></td><td>Base uniform resource locator (URL) including the context path, for example <code>urls.idgen</code></td></tr><tr><td><code>hosts.&#x3C;svc></code></td><td>The bare host, for endpoints outside a service's context path</td></tr><tr><td><code>urls.mocks</code>, <code>urls.mailpit</code>, <code>urls.keycloak</code>, <code>urls.vault</code>, <code>urls.objectstore</code></td><td>Test infrastructure endpoints as seen by the runner</td></tr><tr><td><code>runId</code></td><td>The current run ID</td></tr><tr><td><code>secrets.*</code></td><td>Bootstrap credentials read from the environment</td></tr><tr><td><code>schemaSeparation</code></td><td><code>true</code> when the stack runs schema-per-tenant</td></tr></tbody></table>

### Shared Helpers

#### `common/utils.js`

<table><thead><tr><th width="284">Helper</th><th>Purpose</th></tr></thead><tbody><tr><td><code>uid(n)</code></td><td>Random hex string of length <code>n</code> (default 8)</td></tr><tr><td><code>code(prefix)</code>, <code>name(prefix)</code></td><td>Run-scoped unique identifiers: <code>code</code> is upper case (<code>[A-Z0-9_]</code>), <code>name</code> is lower-case alphanumeric</td></tr><tr><td><code>email()</code></td><td>Unique address on the <code>digit.test</code> domain</td></tr><tr><td><code>mobile()</code></td><td>Unique E.164 mobile number (<code>+919…</code>). One-time password (OTP) rate limits are per destination per hour, so every scenario gets its own number.</td></tr><tr><td><code>headers(tenant, user, extra)</code></td><td><code>X-Tenant-ID</code>, <code>X-User-ID</code>, <code>X-Request-ID</code>, plus any extra headers</td></tr><tr><td><code>poll(fn, timeoutMs, intervalMs)</code></td><td>Bounded polling for eventual effects; returns the last value</td></tr><tr><td><code>jwtClaims(token)</code></td><td>Decodes a JSON Web Token (JWT) payload (no verification) so you can assert claims</td></tr><tr><td><code>http(method, url, headers, body)</code></td><td>Plain HTTP call for use inside JavaScript functions</td></tr></tbody></table>

#### `common/auth.feature` and `common/keycloak.feature`

Both are helper features tagged `@ignore`: other features call them, and they never run on their own.

<table><thead><tr><th width="302.3125">Call</th><th>Returns</th></tr></thead><tbody><tr><td><code>call read('classpath:common/auth.feature@password') { realm, username, password }</code> (optionally <code>clientId</code>, <code>clientSecret</code>)</td><td><code>{ token, claims }</code> from a password grant on that realm</td></tr><tr><td><code>call read('classpath:common/auth.feature@platform')</code></td><td>A master-realm token with SUPERADMIN, for account tenant create, update and delete</td></tr><tr><td><code>call read('classpath:common/auth.feature@master-admin')</code></td><td>An admin token for the Keycloak admin Representational State Transfer (REST) application programming interface (API)</td></tr><tr><td><code>common/keycloak.feature</code> scenarios</td><td>Keycloak admin checks, such as reading a realm to verify account's realm lifecycle, or creating a master user without SUPERADMIN for authorisation tests</td></tr></tbody></table>

Tokens are not cached across features; minting a tenant-realm token is fast.

#### `common/run-id.js`

Generates the run ID once per JVM: a base-36 timestamp plus three random characters, upper case and alphanumeric, because the tenant code doubles as the Keycloak realm name. `-Drun.id` or `E2E_RUN_ID` fixes it.

#### Test Doubles

<table><thead><tr><th width="210.17578125">Double</th><th>How to use it</th></tr></thead><tbody><tr><td>Mock server (<code>urls.mocks</code>)</td><td><code>GET /__mock/requests?path=/smscountry/notify</code> (SMS sent by notify) returns the captured requests as <code>{ path, method, headers, params, body }</code>; read the OTP from the message text. <code>GET /enrich/users/{id}</code> is the target of template-config's API mapping. Axis and Paytm stubs return per-transaction outcomes registered by the test.</td></tr></tbody></table>

## Assertion Rules

* **Shape with matchers, business values exactly.** Use schema matchers (`#uuid`, `#string`, `#regex …`, `##null`, `#[1]`) for structure, and exact values for anything with business meaning.
* **Read back after every write.** Follow each write with a GET that confirms the stored state.
* **Negative tests assert the exact status and error code**, plus the message where it is stable. Unless a service documents otherwise, errors use the platform's bare-array error contract, described by `common/schemas/errors/tracer-error.json` (`code`, `message`, optional `description` and `params`).
* **Check downstream side effects.** When a call reaches another service, assert the effect in that service (for example, a pg-service callback leaves the billing bill PAID).
* **No fixed sleeps.** Use `retry until` (default 30 attempts at one-second intervals) or `utils.poll` with a bound.
* **`@bug` rule.** Assert the correct HTTP semantics (5xx for infrastructure or downstream failures, 404 for missing, 409 for conflicts, 403 for scope), tag the scenario `@bug`, and keep the assertion even though it fails. Only tag a scenario `@bug` after you have reproduced the defect against the stack and ruled out a test mistake.
* **Unique data per scenario.** Generate codes, names and mobile numbers with `utils`. Never depend on data created by another scenario.

## Data Isolation & Cleanup

* All test data is namespaced by the run ID and lives inside the run's tenant, so runs never collide.
* The only shared data is the Keycloak `SUPERADMIN` role, the `e2e-platform` client and the `default` tenant's notify and otp seed. Setup creates each of these if missing and leaves it alone if present.
* Delete APIs are used where they exist, for example `services/account/cleanup.feature` deletes a throwaway tenant (best effort, accepting 200 or 404). Some records (boundaries, billing demands, bills and payments, pg-service transactions and workflow instances) have no delete API and are left behind in the per-run tenant.
* Use the bare tenant for "prerequisite missing" tests and do not add configuration to it; other tests rely on it staying empty.

## Known Pitfalls

<details>

<summary>Karate and JavaScript pitfalls</summary>

1. **`@setup` is reserved by Karate.** Scenarios that carry it are silently skipped. The suite uses `@bootstrap`.
2. **Always use `* def x = call read(...)`.** A bare `* call read(...) {args}` shares scope and leaks the called feature's variables into yours.
3. **JavaScript functions returned from `karate.call` or `read('*.js')` are rehydrated per feature**, so closures over outer variables are lost. Keep functions self-contained and resolve Java types inside each one with `Java.type(...)`.
4. **A `RegExp` stored with `def` becomes `{}`.** Keep the pattern as a string and build the `RegExp` inside the function that uses it.
5. **`karate.http(url).headers(obj)` fails.** Use `utils.http(method, url, headers, body)`.
6. **Karate's JavaScript engine is single-threaded.** For concurrency tests use `Java.type('org.digit.e2e.Concurrent').send(method, url, headersMap, bodyString, n, threads)`. Build the body string by concatenation; `JSON.stringify` on Karate objects can drop fields.
7. **A regular expression over multi-line messages needs `(?s)`.**
8. **To remove a header whose name contains a dash**, use `* eval delete h['X-Tenant-ID']`, not `remove`.
9. **`'#(...)'` embedded expressions only work in Karate JSON literals** (`def`, `request` and `call` arguments). Inside a JavaScript object passed to a function they are sent as literal text; build the value in JavaScript instead, for example `{ Authorization: 'Bearer ' + token }`.
10. **Large numbers in `.js` builders**, such as epoch milliseconds, can break Karate's conversion (an `AssertionError`, or a value serialised as `1.7356698E12`). Round-trip with `karate.fromString(JSON.stringify(x))`, or pass the number in from the feature.
11. **Do not match on a function call's result directly** (`match fn(...)[0].x` fails). `def` the result first.

</details>

## Worked Example

The idgen suite is the reference. Its request builder, `services/idgen/idgen.js`, returns self-contained functions that build minimal valid payloads:

```javascript
function fn() {
  var b = {};
  // Minimal template: GLOBAL scope, start 1, no padding. Overrides are shallow-merged into config.
  b.template = function (templateCode, template, config) {
    var cfg = { template: template === undefined || template === null ? 'T-{SEQ}' : template };
    if (config) { for (var k in config) cfg[k] = config[k]; }
    return { templateCode: templateCode, config: cfg };
  };
  b.generate = function (templateCode, variables) {
    var body = { templateCode: templateCode };
    if (variables) body.variables = variables;
    return body;
  };
  return b;
}
```

A positive feature creates its own template with a unique code, calls the API, and asserts exact business values, including the sequence increment on a second call:

```gherkin
@idgen @positive
Feature: idgen — IDs are generated from templates, uniquely and in order

  Background:
    * def ctx = karate.callSingle('classpath:setup/context.feature').ctx
    * def idgen = call read('classpath:services/idgen/idgen.js')
    * def h = utils.headers(ctx.tenant.code, 'e2e-idgen')
    * def code = utils.code('G')
    * def createTemplate =
      """
      function(template, config) {
        var r = utils.http('post', urls.idgen + '/v3/template', h, idgen.template(code, template, config));
        if (r.status != 201) karate.fail('template create -> ' + r.status + ' ' + r.body);
      }
      """

  @smoke
  Scenario: A GLOBAL sequence increments by one per call
    * createTemplate('T-{SEQ}')
    Given url urls.idgen
    And path 'v3', 'generate'
    And headers h
    And request idgen.generate(code)
    When method post
    Then status 200
    And match response == { templateCode: '#(code)', version: 'v1', id: 'T-1' }
    Given url urls.idgen
    And path 'v3', 'generate'
    And headers h
    And request idgen.generate(code)
    When method post
    Then status 200
    And match response.id == 'T-2'
```

A negative feature asserts the exact status and the full error body, and uses the bare tenant for a "prerequisite missing" case:

```gherkin
  Scenario: Reject generation for a template code the tenant does not have
    Given url urls.idgen
    And path 'v3', 'generate'
    And headers h
    And request idgen.generate(code)
    When method post
    Then status 404
    And match response == [ { code: 'NOT_FOUND', message: 'template not found' } ]

  Scenario: Consumers' templates are missing in an unconfigured tenant (prerequisite not met)
    Given url urls.idgen
    And path 'v3', 'generate'
    And headers utils.headers(ctx.bareTenant.code, 'e2e-idgen')
    And request idgen.generate('BillNumber', { BSCODE: 'X' })
    When method post
    Then status 404
    And match response[0].code == 'NOT_FOUND'
```

## New Suite Checklist&#x20;

* [x] Create `services/<dir>/` with `<dir>.js`, `<area>-positive.feature` and `<area>-negative.feature`.
* [x] Tag every feature or scenario with the service tag and `@positive` or `@negative`; mark one happy path `@smoke`.
* [x] Start every feature with `karate.callSingle('classpath:setup/context.feature').ctx`.
* [x] Use unique data per scenario and read back after every write.
* [x] Assert exact status and error codes in negative tests; use Scenario Outlines for validation rules.
* [x] Assert downstream side effects in the other service.
* [x] Use `retry until` or `utils.poll`, never fixed sleeps.
* [x] Add new prerequisites as a setup step wired into `setup/context.feature` in dependency order.
* [x] Run with `--tags ~@bug` and confirm the new scenarios pass, or are tagged `@bug` with a reproduced defect.
