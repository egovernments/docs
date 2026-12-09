---
description: >-
  Load, update and verify the translated labels and messages that DIGIT 3.0
  portals and services display, per tenant, module and locale.
---

# Localisation

## Overview

This page explains how to load and maintain localised messages for a tenant through the Localisation service. It is for implementers who configure portal labels, error messages and generated-document text.

The Localisation service lets portals and services show labels, error messages and generated-document text in each tenant's languages. It stores tenant-scoped messages. Each message is a translated string identified by a **code** within a **module** for one **locale**. Portals and services read messages by module and locale.

* Messages are scoped by the `X-Tenant-ID` header, so every tenant keeps its own set.
* Searches by module and locale without `limit` are served from a Redis cache (24-hour time to live (TTL)). Create, update, upsert and delete invalidate the affected tenant, module and locale cache keys after the write commits. Searches by `codes` and paginated searches always read the database.
* A dedicated endpoint reports, per module, which codes exist in one locale but not in another.

{% hint style="info" %}
**Note:** There is no DIGIT command-line interface (CLI) command for localisation. Use the application programming interface (API) calls on this page.
{% endhint %}

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

To obtain a token, see Mint an access token. For CLI setup, see DIGIT CLI.

Through Kong, you send `X-Tenant-ID` but not `X-User-ID`: the `header-enrichment` plugin injects the caller's identity from the JSON Web Token (JWT).

## Use Cases

* Load the labels and messages of each portal for a tenant.
* Add a language by loading the same codes for another locale.
* Change wording without redeploying by updating or upserting messages.
* Find codes that are translated in one locale but missing in another.

## Steps

#### 1. Upsert messages

Use the upsert endpoint for repeatable loads. It creates codes that do not exist and updates those that do.

```bash
curl -s -X PUT "$DIGIT_URL/localization/v3/messages/upsert" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [
      { "code": "COMMON_SUBMIT", "message": "Submit", "module": "rainmaker-common", "locale": "en_IN" },
      { "code": "COMMON_CANCEL", "message": "Cancel", "module": "rainmaker-common", "locale": "en_IN" }
    ]
  }'
```

`POST /localization/v3/messages` takes the same body and only creates: codes that already exist for the same tenant, module and locale are skipped, and the call fails with `409 Localization.Conflict` if every code already exists.

#### 2. Add other locales

Repeat the call with the same codes and module and a different `locale` value.

#### 3. Check for gaps

```bash
curl -s -X POST "$DIGIT_URL/localization/v3/messages/missing?module=rainmaker-common" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{ "locales": ["en_IN", "hi_IN"] }'
```

The response maps each module to locales and the codes missing in that locale. A code counts as missing when it exists in the module for another locale. A locale with no messages at all in the module is not reported.

{% hint style="info" %}
**Warning:** The missing-message report is computed from an in-memory index that each service instance builds at startup. With schema separation enabled (the installer's default), the startup load reads only the public schema, so after a restart the report covers only messages written since that instance started. Use it as a quick check and confirm with a search.
{% endhint %}

## Sample Configuration

The request body in step 1 is a sample message set: each message carries its `code`, `message`, `module` and `locale`. For another locale, repeat the codes with the translated text, for example:

```json
{
  "messages": [
    { "code": "COMMON_SUBMIT", "message": "<Hindi text for Submit>", "module": "rainmaker-common", "locale": "hi_IN" }
  ]
}
```

## Data Model

<table><thead><tr><th width="137.703125">Field</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code></td><td>Message key the user interface (UI) or service looks up, for example <code>COMMON_SUBMIT</code>.</td></tr><tr><td><code>message</code></td><td>Translated text.</td></tr><tr><td><code>module</code></td><td>Group of messages loaded together, for example <code>rainmaker-common</code>.</td></tr><tr><td><code>locale</code></td><td>Locale of the text, for example <code>en_IN</code>.</td></tr></tbody></table>

The tenant is taken from the `X-Tenant-ID` header, not from the body. Each message also has a server-generated `uuid`, returned in every response; update and delete identify messages by `uuid`.

#### Endpoints

<table><thead><tr><th width="120.171875">Method</th><th width="276.4921875">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/localization/v3/messages</code></td><td>Create messages</td></tr><tr><td><code>GET</code></td><td><code>/localization/v3/messages</code></td><td>Search by <code>module</code> and <code>locale</code> (optional <code>limit</code>; <code>offset</code> applies only with <code>limit</code>), or by <code>codes</code> (repeatable) and optional <code>locale</code></td></tr><tr><td><code>PUT</code></td><td><code>/localization/v3/messages</code></td><td>Update message text by <code>uuid</code> (body <code>{"messages": [{"uuid": "...", "message": "..."}]}</code>)</td></tr><tr><td><code>PUT</code></td><td><code>/localization/v3/messages/upsert</code></td><td>Create or update messages</td></tr><tr><td><code>DELETE</code></td><td><code>/localization/v3/messages?uuid=&#x3C;uuid></code></td><td>Delete messages (<code>uuid</code> or repeatable <code>uuids</code>); also clears the tenant's whole cache</td></tr><tr><td><code>POST</code></td><td><code>/localization/v3/messages/missing</code></td><td>Find missing messages for locales (body <code>{"locales": [...]}</code>, optional <code>module</code> query)</td></tr><tr><td><code>DELETE</code></td><td><code>/localization/v3/cache</code></td><td>Clear the cache (optional <code>module</code> and <code>locale</code> query)</td></tr></tbody></table>

#### Permissions

The tenant realm's `realm_config.json` maps these endpoints to fine-grained roles: `view:localization` covers `GET /localization/v3/messages`, and `manage:localization` covers every write, the missing-message endpoint and the cache endpoint. Users with the `EMPLOYEE` or `CITIZEN` role can read messages. `SUPERUSER` grants every permission. See Users, Roles & Access.

### Verify

```bash
curl -s "$DIGIT_URL/localization/v3/messages?module=rainmaker-common&locale=en_IN" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

To fetch specific codes, pass one or more `codes` parameters, for example `?locale=en_IN&codes=COMMON_SUBMIT&codes=COMMON_CANCEL`. A `codes` search ignores `module` and matches the codes in every module of the tenant.

If a client still shows old text after a write made outside the API (for example, directly in the database), clear the cache:

```bash
curl -s -X DELETE "$DIGIT_URL/localization/v3/cache?module=rainmaker-common&locale=en_IN" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

### How License & Permits uses localisation

The License & Permits onboarding call (`_onboard-tenant`) upserts its bundled per-portal message packs (admin, citizen, employee, validator) for each requested language into tenant-prefixed modules named `<tenant>.<portal>.portal`, and records the module names in the tenant's account configuration so the portals can find them. See Worked Example: License & Permits.

### Common pitfalls

| Symptom                                                    | Cause                                                                           | Fix                                                                                       |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| UI shows message codes instead of text                     | Messages loaded under a different tenant, module or locale than the UI requests | Search with the exact `module` and `locale` the UI uses, and send the right `X-Tenant-ID` |
| `403` on a write                                           | Token lacks `manage:localization` (or `SUPERUSER`)                              | Assign the role in the tenant realm; see Users, Roles & Access                            |
| `400 MISSING_HEADER` or `400 Localization.MissingTenantId` | `X-Tenant-ID` not sent                                                          | Add the header                                                                            |
| Old text after a change made outside the API               | Cached search result (kept up to 24 hours)                                      | Call `DELETE /localization/v3/cache`                                                      |
| `400 Localization.InvalidRequest` on update                | Update items identify messages by `uuid`, not by `code`                         | Search first to get each message's `uuid`, or use the upsert endpoint                     |

## Related Pages

* Localisation (service design)
* Localisation API specification
* Service README: [localisation](https://github.com/digitnxt/digit3/blob/master/src/services/localization/README.md).
