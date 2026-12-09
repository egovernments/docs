---
description: >-
  Define the ID generation templates that number applications, bills, receipts,
  transactions, people and employees in a tenant, using the DIGIT CLI or the ID
  Generation API
---

# ID Generation

## Overview

This page explains how identifier (ID) generation templates work, which templates the platform services expect in every tenant, and how to create and test them. It is for implementers configuring a tenant.

The ID Generation service (idgen) gives applications, bills, receipts, people and employees readable, predictable numbers. Configure it with the DIGIT command-line interface (CLI) or the ID Generation application programming interface (API). The service turns a **template** into human-readable identifiers such as `INV/2026-05-18/00001/BLR`. A template is registered once per tenant under a `templateCode`; callers then ask for IDs by code and pass any variables the pattern needs. Sequences are backed by PostgreSQL, so generation is safe under concurrent load.

Several platform services call idgen themselves and fail when their template is missing, so creating the expected templates is part of tenant setup.

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

* See Mint an access token for `TOKEN`, and DIGIT CLI to install the CLI.
* Calls through Kong send `X-Tenant-ID`. You do not send `X-User-ID`: Kong's `header-enrichment` plugin injects the user identity from the JSON Web Token (JWT).

## Use Cases

* Create the templates that platform services such as Individual, Registry, Billing, Payment Gateway and Employee need in every tenant.
* Replace the seeded formats with your own numbering before go-live.
* Number your own business entities, for example, invoices per city with a daily sequence.
* Generate IDs one at a time or in bulk (up to 1000 per call).

## Steps

#### 1. Log in with the CLI

Skip this step if you use only the API.

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

> **Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.

#### 2. Create the templates the platform services expect

Check which templates the tenant already has; see Templates the platform services expect. Create the two templates `07-seed.sh` does not seed:

```bash
digit create-idgen-template --template-code EmployeeCode --template "EMP-{SEQ}" --padding-length 5
digit create-idgen-template --template-code TransactionNumber \
  --template "TXN-{DATE:yyyymmdd}-{SEQ}-{RAND}"
```

#### 3. Create your own templates

A template with a variable and a daily sequence:

```bash
digit create-idgen-template --template-code INV-BLR \
  --template "INV/{DATE:yyyy-mm-dd}/{SEQ}/{city}" \
  --scope DAILY --start 1 --padding-length 5 --padding-char 0 \
  --random-length 4 --random-charset "A-Z0-9"
```

The same template with the API:

```bash
curl -s -X POST "$DIGIT_URL/idgen/v3/template" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "templateCode": "INV-BLR",
    "config": {
      "template": "INV/{DATE:yyyy-mm-dd}/{SEQ}/{city}",
      "sequence": { "scope": "DAILY", "start": 1, "padding": { "length": 5, "char": "0" } },
      "random": { "length": 4, "charset": "A-Z0-9" }
    }
  }'
```

#### 4. Generate test IDs

```bash
digit generate-id --template-code INV-BLR --variable city=BLR
```

With the API:

```bash
# Generate one
curl -s -X POST "$DIGIT_URL/idgen/v3/generate" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{ "templateCode": "INV-BLR", "variables": { "city": "BLR" } }'
# → { "templateCode": "INV-BLR", "version": "v1", "id": "INV/2026-05-18/00001/BLR" }

# Generate in bulk (1–1000, all-or-nothing)
curl -s -X POST "$DIGIT_URL/idgen/v3/generate/bulk" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{ "templateCode": "INV-BLR", "count": 100, "variables": { "city": "BLR" } }'
```

## Sample Configuration

A template with a variable, a daily sequence and a random part:

```json
{
  "templateCode": "INV-BLR",
  "config": {
    "template": "INV/{DATE:yyyy-mm-dd}/{SEQ}/{city}",
    "sequence": { "scope": "DAILY", "start": 1, "padding": { "length": 5, "char": "0" } },
    "random": { "length": 4, "charset": "A-Z0-9" }
  }
}
```

The `07-seed.sh` template shape is in Templates that the platform services expect.

## Data Model

The fields of a template, shown in the Sample Configuration:

<table><thead><tr><th width="249.3359375">Field</th><th>Notes</th></tr></thead><tbody><tr><td><code>templateCode</code></td><td>2–64 characters. Unique per tenant.</td></tr><tr><td><code>config.template</code></td><td>2–256 characters of static text and tokens (below).</td></tr><tr><td><code>config.sequence</code></td><td>Controls <code>{SEQ}</code>. Optional.</td></tr><tr><td><code>config.random</code></td><td>Controls <code>{RAND}</code>. Optional.</td></tr></tbody></table>

#### Tokens

| Token            | Example             | Output       | Notes                                                                                                  |
| ---------------- | ------------------- | ------------ | ------------------------------------------------------------------------------------------------------ |
| `{DATE:format}`  | `{DATE:yyyy-mm-dd}` | `2026-05-18` | Current date in the service's time zone (`idgen.timezone`, default Coordinated Universal Time, `UTC`). |
| `{SEQ}`          | `{SEQ}`             | `00001`      | Next sequence value, optionally padded.                                                                |
| `{RAND}`         | `{RAND}`            | `K3TX`       | Random characters from the configured charset.                                                         |
| `{variableName}` | `{city}`            | `BLR`        | Taken from the request's `variables`. Generation fails with `422` if no value is supplied.             |

`{SEQ}`, `{RAND}` and the `DATE:` prefix are case-insensitive; **variable names are case-sensitive**. Any token other than SEQ, RAND or DATE is treated as a variable.

Supported date keywords (case-insensitive; `mm` is always month):

```
yyyymmdd  ddmmyyyy  mmddyyyy  yymmdd  ddmmyy  mmddyy
yyyy-mm-dd  dd-mm-yyyy  mm-dd-yyyy  yy-mm-dd  dd-mm-yy
yyyy/mm/dd  dd/mm/yyyy  mm/dd/yyyy  yy/mm/dd  dd/mm/yy
yyyy.mm.dd  dd.mm.yyyy  mm.dd.yyyy  yy.mm.dd  dd.mm.yy
mmyyyy  mm-yyyy  mm/yyyy  mm.yyyy  yyyy-mm  yyyy/mm  yyyy.mm
yyyy  yy
```

#### Sequence

<table><thead><tr><th width="149.421875">Property</th><th width="177.24609375">Default</th><th>Notes</th></tr></thead><tbody><tr><td><code>scope</code></td><td><code>GLOBAL</code></td><td>When the counter resets: <code>GLOBAL</code> (never), <code>DAILY</code>, <code>MONTHLY</code>, <code>YEARLY</code>. Upper case; the value is case-sensitive. <code>DAILY</code>, <code>MONTHLY</code> and <code>YEARLY</code> windows follow <code>idgen.timezone</code>.</td></tr><tr><td><code>start</code></td><td><code>1</code></td><td>Integer ≥ 1. First value, and the value after each reset. For <code>GLOBAL</code> it cannot be changed by an update; for scoped templates a new start applies from the next window.</td></tr><tr><td><code>padding.length</code></td><td><code>4</code> when <code>padding</code> is present</td><td>1–10. Must be at least the digit count of <code>start</code>.</td></tr><tr><td><code>padding.char</code></td><td><code>"0"</code></td><td>One alphanumeric character.</td></tr></tbody></table>

Omit `padding` entirely to disable padding: the server stores it as `null` and `{SEQ}` renders as a plain number.

#### Random

<table><thead><tr><th width="136.421875">Property</th><th width="129.25390625">Default</th><th>Notes</th></tr></thead><tbody><tr><td><code>length</code></td><td><code>2</code></td><td>1–10.</td></tr><tr><td><code>charset</code></td><td><code>"A-Z0-9"</code></td><td>Same-class ranges (<code>A-Z</code>, <code>a-z</code>, <code>0-9</code>) and single alphanumerics.</td></tr></tbody></table>

Defaults are applied by the server and stored with the template.

#### Versions

* `POST /idgen/v3/template` creates `v1` and the template's PostgreSQL sequence.
* `PUT /idgen/v3/template` creates `v{n+1}`; it never modifies or drops the sequence.
* Generation uses the latest version.
* `DELETE /idgen/v3/template?templateCode=&version=` deletes one version. Deleting the **last** remaining version also drops the sequence and its counters.

#### Permissions

<table><thead><tr><th width="243.33203125">Role</th><th>Covers</th></tr></thead><tbody><tr><td><code>manage:id-template</code></td><td><code>POST</code>, <code>GET</code>, <code>PUT</code>, <code>DELETE</code> on <code>/idgen/v3/template</code></td></tr><tr><td><code>generate:id</code></td><td><code>POST /idgen/v3/generate</code>, <code>POST /idgen/v3/generate/bulk</code></td></tr><tr><td><code>SUPERUSER</code></td><td>Every permission</td></tr></tbody></table>

See Users, Roles & Access.

***

### Templates the platform services expect

These template codes are read by platform services. Each must exist in every tenant that uses the service. The **Variables passed** column lists the variables the calling service supplies; your pattern can use any of them, and must not use any other variable.

| Template code       | Used by                                               | When                                                   | Variables passed                              | Seeded by 07-seed.sh? |
| ------------------- | ----------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------- | --------------------- |
| `individual`        | Individual (`IDGEN_INDIVIDUAL_ID_FORMAT`)             | Every individual create, to mint `individualId`        | `ORG` (tenant code)                           | Yes                   |
| `registryId`        | Registry (`IDGEN_TEMPLATE_ID`)                        | Registry record create, to mint `registryId`           | `ORG` (`IDGEN_ORG_VALUE`, default `REGISTRY`) | Yes                   |
| `BillNumber`        | Billing (`BILLING_IDGEN_BILL_NUMBER_TEMPLATE`)        | Bill generation                                        | `BSCODE` (business service code)              | Yes                   |
| `ReceiptNumber`     | Billing (`BILLING_IDGEN_RECEIPT_NUMBER_TEMPLATE`)     | Payment receipts                                       | `BSCODE` (business service code)              | Yes                   |
| `TransactionNumber` | Billing (`BILLING_IDGEN_TRANSACTION_NUMBER_TEMPLATE`) | `CASH` payments submitted without a transaction number | `TENANTID`                                    | **No**                |
| `TxnID`             | Payment Gateway (`IDGEN_TXN_ID_TEMPLATE_CODE`)        | Transaction create, before the gateway is called       | `TENANTID`                                    | Yes                   |
| `EmployeeCode`      | Employee (`IDGEN_NAME`)                               | Employee create or onboard without a `code`            | None                                          | **No**                |

The installer's `07-seed.sh` seeds only the tenant it creates. It creates its five templates with one shape, the first three characters of the code followed by the year and a six-digit global sequence:

```json
{
  "templateCode": "<code>",
  "config": {
    "template": "<first 3 characters of code>-{DATE:yyyy}-{SEQ}",
    "sequence": { "scope": "GLOBAL", "start": 1, "padding": { "length": 6, "char": "0" } }
  }
}
```

For example, `individual` produces `ind-2026-000001`. Replace these with your own formats before go-live if you need different numbering; an update creates a new version of the template.

{% hint style="info" %}
**Note:** License & Permits' `_onboard-tenant` operation registers its own versions of `BillNumber`, `TransactionNumber`, `ReceiptNumber`, `individual` and `TxnID`, and every License & Permits (LnP) certificate type names two more templates of its own (application number and certificate number). See Worked Example: License & Permits.
{% endhint %}

### Command reference

| Command                 | Key flags                                                                                                                                     | Purpose                                    |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `create-idgen-template` | `--template-code`, `--template` (required); `--scope`, `--start`, `--padding-length`, `--padding-char`, `--random-length`, `--random-charset` | Create `v1`                                |
| `update-idgen-template` | Same as create                                                                                                                                | Create a new version                       |
| `search-idgen-template` | `--template-code`, `--version`, `--id`, `--limit`, `--offset`                                                                                 | List templates (latest version by default) |
| `delete-idgen-template` | `--template-code`, `--version` (required)                                                                                                     | Delete one version                         |
| `generate-id`           | `--template-code` (required), `--variable key=value` (repeatable)                                                                             | Generate one ID                            |
| `generate-id-bulk`      | `--template-code`, `--count` 1–1000 (required), `--variable`                                                                                  | Generate several IDs                       |

### Endpoint reference

<table><thead><tr><th width="121.68359375">Method</th><th width="188.15234375">Path</th><th>Purpose</th><th>Responses</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/idgen/v3/template</code></td><td>Create <code>v1</code></td><td><code>201</code>, <code>400</code>, <code>409</code> (code exists; use <code>PUT</code>), <code>422</code></td></tr><tr><td><code>PUT</code></td><td><code>/idgen/v3/template</code></td><td>New version, same body</td><td><code>200</code>, <code>400</code> (including a <code>GLOBAL</code> start change), <code>404</code>, <code>409</code> (concurrent update; retry)</td></tr><tr><td><code>GET</code></td><td><code>/idgen/v3/template</code></td><td>Search by <code>ids</code> (comma-separated universally unique identifiers (UUIDs)), <code>templateCode</code> + <code>version</code> (for example <code>v2</code>), <code>templateCode</code> (latest), or all latest (<code>limit</code> 1–100, default 25; <code>offset</code>)</td><td><code>200</code> (empty list when nothing matches)</td></tr><tr><td><code>DELETE</code></td><td><code>/idgen/v3/template?templateCode=&#x26;version=</code></td><td>Delete one version</td><td><code>200</code>, <code>404</code></td></tr><tr><td><code>POST</code></td><td><code>/idgen/v3/generate</code></td><td>One ID</td><td><code>200</code>, <code>404</code>, <code>422</code></td></tr><tr><td><code>POST</code></td><td><code>/idgen/v3/generate/bulk</code></td><td>1–1000 IDs</td><td><code>200</code>, <code>404</code>, <code>422</code></td></tr></tbody></table>

Every route also has a header-free canonical twin under `/idgen/v3/canonical/...`. The full contract is in the ID Generation API specification.

### Verify

```bash
digit search-idgen-template --template-code EmployeeCode
digit generate-id --template-code EmployeeCode
```

Check that every template in Templates that the platform services expect exists for each tenant:

```bash
for t in individual registryId BillNumber ReceiptNumber TransactionNumber TxnID EmployeeCode; do
  curl -s "$DIGIT_URL/idgen/v3/template?templateCode=$t" \
    -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"; echo
done
```

An empty list (`[]`) means the template is missing.

### Common pitfalls

| Symptom                                                                                                  | Cause                                                                                                                                                                                                                                             | Fix                                                                                                                            |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Individual, registry, billing, payment or employee create fails with an idgen `404` / template not found | The service's template is missing in this tenant.                                                                                                                                                                                                 | Create it (see Templates the platform services expect). `TransactionNumber` and `EmployeeCode` are not seeded by `07-seed.sh`. |
| `422 UNPROCESSABLE` on generate                                                                          | A `{variable}` in the pattern had no value, or the variable name's case differs.                                                                                                                                                                  | Pass every variable with `--variable key=value` or in `variables`, matching case exactly.                                      |
| `409 CONFLICT` on create                                                                                 | The code already exists.                                                                                                                                                                                                                          | Use update (`PUT`) to create a new version.                                                                                    |
| `400 INVALID_REQUEST` on update                                                                          | The update changes `start` on a `GLOBAL` template, or the padding length is shorter than the start's digits.                                                                                                                                      | Keep the start; or create a template under a new code.                                                                         |
| Template code rejected                                                                                   | Code shorter than 2 or longer than 64 characters.                                                                                                                                                                                                 | Use 2–64 characters.                                                                                                           |
| LnP application submission fails: `idgen rejected … template '<code>'`                                   | The certificate type names application and certificate templates (`idFormatConfig.applicationIdTemplateCode`, `certificateIdTemplateCode`) that do not exist; this happens when a type is imported rather than created through the LnP admin API. | Create both templates for the type. See Worked Example: License & Permits.                                                     |

## Related Pages

* ID Generation
* Tenant Onboarding
* Source: [ID Generation service README](https://github.com/digitnxt/digit3/blob/master/src/services/idgen/README.md). The standard DIGIT 3.0 installation can differ from the README; this page describes the installed behaviour.
