---
description: Config & infra changelog for Complaint Management v2.12
---

# Changelog

## 1. New & Changed Master Data (MDMS)

New master data (MDMS v2) resides in `utilities/default-data-handler` and gets automatically loaded on fresh installs, unless stated otherwise below. Some changes are marked **BREAKING** — this means existing tenant details will not be updated automatically. This data has to be updated manually.

#### 1.1 Complaint Hierarchy (RAINMAKER-PGR)

{% hint style="info" %}
**⚠️ BREAKING — `ServiceDefs` is removed.** Complaint categories used to live in a single master called `RAINMAKER-PGR.ServiceDefs`. That's gone now, replaced by two new masters that work together:

* **`RAINMAKER-PGR.ComplaintHierarchyDefinition`** (NEW) — declares ordered, tenant-configurable classification levels (`hierarchyType`, `levels[]` with `levelCode/order/parentLevel/isFreeText/isLeafServiceCode/label`). Default shipped data: a 2-level `PGR` hierarchy (`CATEGORY` → `SUB_TYPE`).
* **`RAINMAKER-PGR.ComplaintHierarchy`** (NEW) — single adjacency-list master holding both interior category nodes and leaf sub-types (`hierarchyType, levelCode, code, parentCode, path, name, order, active`; leaves add `department, departments[], slaHours, keywords`). A leaf's `code` **is** the `serviceCode` stored on a complaint, so already-filed complaints stay compatible as long as the same codes are reused.
{% endhint %}

**What this means for existing tenant data:** the existing `ServiceDefs` rows have to be manually converted into these two new masters. There are no automatic conversion scripts included in the repo.

* **`RAINMAKER-PGR.ComplaintExtendedAttributeSchema`** (NEW) — per-`schemaRef` JSON-Schema fragments for extended/confidential complaint fields (e.g. `IgeComplaintExtendedAttributes`), with `x-security` attribute lists.
* **`RAINMAKER-PGR.ComplaintRelatedToMap`** (NEW) — lookup driving which extended-attribute schema applies to a complaint (`IGE`, `IGSAE` codes).
* **`RAINMAKER-PGR.ComplaintTemplateType`** (NEW) — joins `caseRelatedTo` → `schemaRef` + allowed document types + allowed viewer roles (e.g. `CONFIDENTIAL_COMPLAINT_VIEWER`).
* **`RAINMAKER-PGR.EscalationConfig`** (NEW) — per-tenant auto-escalation SLA config (`maxDepth`, `defaultSlaByLevel[]`, optional per-serviceCode overrides). Without a record, pgr-services falls back to a hardcoded 5-day SLA. Shipped default: `maxDepth:3`, SLAs `[1h, 4h, 24h]`.
* **`RAINMAKER-PGR.MapConfig`** (NEW schema, no default data) — per-tenant map tiles/center/zoom/geocode-bbox config. Opt-in; UI falls back to globalConfigs/built-in defaults if no record exists.
* **`RAINMAKER-PGR.InboxVisibilityConfig`** (NEW schema, no default data) — feature flag + config for the employee inbox "My/All" tabs (Visibility V1). Missing record = legacy inbox behaviour; safe by default.

#### 1.2 Notifications (RAINMAKER-PGR)

* **`RAINMAKER-PGR.NotificationRouting` / `.NotificationTemplate` / `.NotificationProviderTemplate`** (all NEW, auto-seeded via default-data-handler) — MDMS-driven replacement for the old hardcoded `PGR_<ROLE>_<ACTION>_<STATUS>_SMS_MESSAGE` localisation-key messaging. Routing declares which audience is notified on which workflow transition over which channel (SMS/WhatsApp/Email); templates carry the `{placeholder}` message body rendered by pgr-services itself (`NotificationService.resolveProviderTemplate(...)`); provider-templates map a rendered WhatsApp message to a Twilio Content SID via `MDMSUtils.getNotificationProviderTemplates(tenantId)`. Old localisation keys are left in place, so nothing breaks — but the new routing table takes precedence once `pgr.notification.config.driven=true` is set (see Section 2.3).

{% hint style="info" %}
**PRODUCTION FOOTGUN — Content SIDs are Twilio-account- and Meta-approval-bound.** The seeded `NotificationProviderTemplate` Content SIDs (`HX…`) belong to the reference/demo Twilio account and are dead on any other account. Any adopting tenant must **author and get Meta approval for their own WhatsApp Content templates** on their own Twilio account, then persist **their** SIDs into `RAINMAKER-PGR.NotificationProviderTemplate` — via the Configurator's **Sync WhatsApp templates** UI (`configurator/src/resources/notification-providers/SyncTwilioTemplatesDialog.tsx`) or `local-setup/scripts/persist-provider-templates.py`. This is the single most common reason WhatsApp delivery silently no-ops after an upgrade — it deserves more attention than "supply Twilio creds."
{% endhint %}

* **`TemplateBinding` / `ProviderDetail`** (MDMS-v2 schemas under `local-setup/db/notif-mdms-seed/`, with a `seed.sh` seeding script) — **legacy/vestigial as of v2.12-beta.** `novu-bridge` no longer resolves notifications through `digit-config-service`/these masters (that `ConfigServiceClient`/`triggerWithProviderConfig` resolution path was removed alongside #1059); the only remaining reference is a code comment in `DispatchPipelineService.testTrigger()`: _"contentSid/contentVariables are accepted for backwards-compatible request shape but no longer used (PGR owns rendering)."_ Do not use `seed.sh` to configure production WhatsApp delivery — it seeds masters the delivery path doesn't read. See the callout above for the actual mechanism.
* **`dss.DashboardConfig` / `dss.DashboardPack` / `dss.KpiDefinition`** (NEW schemas, same `notif-mdms-seed` area — unrelated to notifications, just co-located) — back the new dashboard/KPI-metrics feature. See Section 1.3 for the access-control/scoping behaviour these gate, and Section 2.5 for the v2 analytics API surface they configure.

#### 1.3 Access Control / RBAC

* **New role: `CMS_SCREENING_OFFICER`** — screens complaints and routes them to the correct department, with a corresponding block of role-actions (+259 lines).
* **`DataSecurity.SecurityPolicy`** (MODIFIED) — new PII-visibility grants (`PLAIN`, first+second level) for roles `EMPLOYEE, GRO, PGR_LME, DGRO, CSR, SUPERUSER, PGR_VIEWER, MDMS_ADMIN` on fields including `name, mobileNumber, emailId, pan, aadhaarNumber, correspondenceAddress, permanentAddress`.

{% hint style="info" %}
**ACTION NEEDED —** default-data-handler loads are typically create-only; an already-live tenant will not automatically receive the new role/roleactions/security-policy rows — re-seed or apply manually.
{% endhint %}

* **Dashboard analytics are now jurisdiction- and department-scoped, fail-closed** (`PrincipalScopeResolver`, live behind the `dss.*` schemas in [Section 1.2](changelog.md#id-1.2-notifications-rainmaker-pgr)). Analytics rows are filtered by `boundary_path` prefix plus the employee's department, both resolved from HRMS. `dss.DashboardConfig.departmentScoping` can disable the department axis tenant-wide; certain roles are exempted via a `TENANT_WIDE_ROLES` list.

{% hint style="info" %}
**BREAKING —** because the resolver fails closed (unresolvable department → a deny-all sentinel, not "show everything"), **any HRMS employee record with no department set will see structurally empty dashboards** after upgrade, even if that employee previously saw dashboard data. Audit HRMS department assignments before/soon after upgrading if the dashboard is in active use.
{% endhint %}

#### 1.4 Mobile & Postal Validation

{% hint style="info" %}
**BREAKING —** `common-masters.UserValidation` is removed, replaced by `common-masters.MobileNumberValidation` — a different shape, not just a rename:

* Old: `{ fieldType, rules: {pattern, minLength, maxLength, allowedStartingCharacters, errorMessage}, attributes: {prefix} }`, unique on `fieldType`.
* New: `{ countryCode, mobileNumberRegex, default }`, unique on `countryCode` (per the MDMS-v2 schema definition); each record also carries the generic MDMS-v2 `isActive` flag. _(Post-beta: the earlier optional `emailRegex`/`nameRegex` fields were split out of this master into the new `common-masters.FormValidations` master —_ [_see Section 5.1_](changelog.md#id-5.1-new-mdms-master-common-masters.formvalidations)_.)_
{% endhint %}

* **Requires an `egov-user` image bump**: the old image had India's mobile-number rule hardcoded in Java; it needs to be on a build that reads `mobileNumberRegex` from this MDMS master instead, or the new per-tenant regex is simply ignored. _(Post-beta update:)_ Compose (`local-setup/docker-compose.egov-digit.yaml`) now pins **`egovio/egov-user:2.12-87e13fe`** — the 2.12 core-services merge, which carries the MDMS mobile-validation support plus the tenant-aware encryption fix (Digit-Core#1044) and the `SafeHtmlValidator` regression fix that otherwise blocks citizen registration (CCRS#771). The Ansible template (`digit.env.j2`, `EGOV_USER_IMAGE`) still defaults to the older `registry.preview.egov.theflywheel.in/egovio/egov-user:1044-preview` preview pin, which carries the same three fixes. Use one of those two rather than picking a tag yourself; **avoid the plain `egovio/egov-user:master-e22c7c5` Docker Hub tag** — it lacks all three.
* Only one record ships by default, pinned to a single calling code and national-number regex (`+254`, `^0?[17][0-9]{8}$`) — and, notably, it ships with **`default: false`**. No record has `default: true` out of the box, for any tenant.
* Real consumers: `egov-user` (backend validation) and the PGR frontend `useMobileValidation` hook, which genuinely falls back silently (to the first active record, or a hardcoded `+91`/10-digit pattern if MDMS and globalConfigs are both absent) — so an unconfigured tenant on a different numbering format risks silently validating against the wrong pattern rather than failing loudly.
* `novu-bridge` is **not** a real-path consumer of this master despite an MDMS-lookup method (`MdmsServiceClient`, filtering for `default: true` with an `.orElseThrow(MDMS_MOBILE_VALIDATION_NOT_FOUND)` and no fallback to the first record) existing in its codebase — that lookup is only reachable from `DispatchPipelineService.testTrigger()` (a pass-through test/debug endpoint, called with `tenantId=null`), not from the real complaint-notification `dispatch()` path. On real WhatsApp delivery, `novu-bridge` never queries this master — it just prepends `whatsapp:+` to whatever number pgr-services already produced from the complaint's `service.citizen.countryCode` (see `NotificationService.buildMobileWithCountryCode()`). The `MDMS_MOBILE_VALIDATION_NOT_FOUND` failure mode is real but confined to that test endpoint.
* Postal-code validation follows the equivalent pattern via `core_postal_configs.postalCodePattern` in globalConfigs (see Section 3.1) — not an MDMS master.

#### 1.5 Workflow

* **`Workflow.BusinessServiceMasterConfig`** — added a `PGR` businessService entry (`active:true, isStatelevel:true`) alongside the pre-existing `Incident` entry. Required for the new escalation/notification-routing features, which key off `businessService`.

#### 1.6 Localisation

* New keys in `rainmaker-pgr` (en\_IN + default): `CS_COMPLAINT_DETAILS_PIN_LOCATION`, `PGR_INBOX_TAB_MY`, `PGR_INBOX_TAB_ALL`.
* New keys in `rainmaker-common` (en\_IN + hi\_IN): `MOBILE_VALIDATION_DIGITS`, `MOBILE_VALIDATION_AT_LEAST`, `MOBILE_VALIDATION_STARTING_WITH`, `MOBILE_VALIDATION_OR`.
* **New `pt_PT` locale pack for the dashboard** — `digit-mcp/src/tools/dashboard-l10n-seed.ts` defines `DASHBOARD_L10N_MESSAGES_PT_PT` (hundreds of entries) and registers it in `DASHBOARD_L10N_PACKS` alongside `en_IN`. This is scoped to the dashboard's own MCP-driven seed pipeline, distinct from the `utilities/default-data-handler` / `rainmaker-*` localisation modules covered above — no `pt_PT` pack exists in that separate MDMS-localization path as of this scope.

#### 1.7 Reference data snapshots (not live seed paths)

* `ansible/nairobi-mdms/` (NEW directory) — a real tenant's MDMS export used as a worked example/migration runbook (`v2.11-user-service-upgrade.md`), not a second live-seeding mechanism. Its `ServiceDefs.json` is still in the _old_ pre-hierarchy shape — following it verbatim still requires the ComplaintHierarchy migration above.
* `configurator/src/resources/mdms-schemas/` (NEW) — admin-console UI for browsing MDMS-v2 schemas; a tooling addition, not new master data.

## 2. New & Changed Service - Level Configuration

#### 2.1 New backend services/components

| Component                     | Purpose                                                                                                                           | Key config / env                                                                                           | Gate                                                                  |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| novu-bridge-endpoint          | Novu's Code-First "Bridge" — renders SMS/email workflow templates for self-hosted Novu                                            | `NOVU_SECRET_KEY`, `STRICT_AUTH`, `PORT`                                                                   | Compose profile `notifications`                                       |
| novu-dashboard                | Rebases the upstream Novu dashboard image to serve under `/novu`                                                                  | `NOVU_DASHBOARD_VERSION`, `NOVU_BASE_PATH`, `VITE_API_HOSTNAME`, `VITE_WEBSOCKET_HOSTNAME`                 | Compose profile `notifications`, ansible `build_novu_dashboard`       |
| xstate-chatbot                | Node.js WhatsApp complaint chatbot (XState-based) + a dev-only dialog-authoring app                                               | `ENABLE_SANDBOX_MODE` (multi-tenant sandbox), legacy Twilio/Kaleyra/ValueFirst creds                       | Not wired into local-setup compose/ansible — k8s Helm + CI build only |
| otp-publisher                 | Replaces the Kong mock OTP responder with a real generator → Redis → Kafka (`OTP.SEND`) pipeline consumed by novu-bridge → Twilio | `PORT`, `REDIS_URL`, `KAFKA_BROKERS`, `EVENT_TOPIC`, `OTP_TTL_SECONDS`, `STATIC_OTP` (dev/CI escape hatch) | Compose profile `notifications`                                       |
| turbopass (search-api + data) | NestJS geo/place autocomplete (Trie-based fuzzy search over OSM data) for Configurator Phase 2                                    | `enable_turbopass` (ansible, default false), `turbopass_port` (default 13301)                              | Ansible-only, off by default                                          |

{% hint style="info" %}
**BREAKING if enabled —** otp-publisher replaces the previous Kong mock OTP path entirely; operators relying on the old mock behaviour for non-prod parity need `STATIC_OTP` set.
{% endhint %}

#### 2.2 novu-bridge — reworked (pre-existing service, 28 commits since v2.11)

* **Removed**: `novu.bridge.max.retries`, `novu.bridge.config.host`/`.resolve.path`/`.search.path` (routing moved to MDMS-driven config in pgr-services), `UserServiceClient`, `ResolvedProviderResponse`, `ResolvedTemplateResponse`.
* **Changed default (potentially BREAKING)**: `novu.bridge.channel` default flipped from `WHATSAPP` to `SMS`.
* **New**: `novu.bridge.proxy.auth.enabled`, `.user.details.path`, `.proxy.allowed.roles` (DIGIT-token proxy-auth gate); `novu.bridge.workflow.id.{sms,whatsapp,email}`; `novu.bridge.identify.cache.ttl.ms`; `novu.bridge.channels.enabled` (default `SMS,EMAIL` — **WhatsApp is off by default**, WhatsApp events persist as `SKIPPED/NB_NO_PROVIDER` until enabled); `novu.bridge.http.connect.timeout.ms`/`.read.timeout.ms`.
* `NOVU_BRIDGE_LOG_LEVEL` (default INFO) replaces DEBUG-by-default logging that risked exposing PII; a new `PiiMask` utility masks `providerResponse` in `/logs`.
* New DB migration `V20260701000000__extend_dispatch_unique_key.sql` widens the dispatch-log idempotency key and adds a `transaction_id` column — flagged **out-of-order**, requires `spring.flyway.out-of-order=true` (already set).

#### 2.3 pgr-services — new `application.properties` keys

* **Changed default (potentially BREAKING)**: `egov.boundary.host` was `http://localhost:8081`, now `http://boundary-service.egov:8080/` (in-cluster service name).
* **Notifications** (default OFF): `pgr.notification.config.driven=false`, `.default.locale`, `.rolepool.page.size`, `.rolepool.max.pages`, `.mdms.cache.ttl.ms`.
* **Analytics cache**: `pgr.analytics.config-cache-ttl-ms=300000`.
* **Escalation scheduler** (default **ON**: `pgr.escalation.enabled=true`): `.interval.ms`, `.batch.size`, `.default.sla.ms`, `.max.depth`, `.kafka.topic=pgr-escalation-events` — requires this Kafka topic to exist after upgrade.
* **Dashboard MV refresh** (default **ON**): `pgr.dashboard.refresh.enabled=true`, `.interval.ms` — depends on the new materialised views (Section 2.4).
* **Encryption integration** (mandatory, no flag): `egov.enc.host=http://egov-enc-service:1234`, `.encrypt.endpoint`, `.decrypt.endpoint` — pgr-services now calls an `egov-enc-service` for PII encryption; requires that service to be deployed and reachable.
* **Visibility V1 / inbox scoping** (default OFF: `pgr.visibility.enabled=false`, env override `PGR_VISIBILITY_ENABLED`): `.hrms.employee.save.topic`, `.update.topic`, `.reportee.depth.default`, `.unassigned.states`, `.rebuild.cron`, `.rebuild.batch.size`, `.team.fanout.max` — also needs the per-tenant `RAINMAKER-PGR.InboxVisibilityConfig` MDMS record.

#### 2.4 Flyway database migrations — new files

<table><thead><tr><th>Migration</th><th width="184.34375">Service</th><th>What it does</th></tr></thead><tbody><tr><td><code>V20260422000000__create_dashboard_mvs.sql</code></td><td>pgr-services</td><td>Creates dashboard KPI materialized views</td></tr><tr><td><code>V20260608000000__create_v2_grain_mvs.sql</code></td><td>pgr-services</td><td>Creates <code>complaint_events</code> + <code>complaint_facts</code> MVs and <code>complaint_open_state_daily</code> table</td></tr><tr><td><code>V20260609000000__add_assignment_routing_flags_to_facts.sql</code></td><td>pgr-services</td><td>Recreates <code>complaint_facts</code> adding <code>has_been_assigned</code>/<code>is_reassigned</code> flags</td></tr><tr><td><code>V20260621000000__add_extended_attributes.sql</code></td><td>pgr-services</td><td>Adds <code>extended_attributes JSONB</code> + 2 expression indexes to <code>eg_pgr_service_v2</code></td></tr><tr><td><code>V20260623120000__open_complaint_age_buckets.sql</code></td><td>pgr-services</td><td>Recreates <code>complaint_facts</code> with aligned aging-bucket labels</td></tr><tr><td><code>V20260629000000__grain_scope_columns.sql</code></td><td>pgr-services</td><td>Adds <code>department_code</code>/<code>account_id</code> scope columns to grains (CASCADE recreate)</td></tr><tr><td><code>V20260708000000__sla_and_hierarchy_grains.sql</code></td><td>pgr-services</td><td>Fixes <code>sla_target_ms</code> sourcing (was NULL for all city tenants) + adds arbitrary-depth hierarchy grains</td></tr><tr><td><code>V20260715000000__create_hrms_projection.sql</code></td><td>pgr-services</td><td>Creates <code>eg_pgr_hrms_projection</code> (local HRMS reporting-hierarchy cache for the visibility resolver)</td></tr><tr><td><code>V20260716000000__hier_path_null_on_dotted_node_codes.sql</code></td><td>pgr-services</td><td>Data-hygiene fix for legacy flat-imported hierarchy codes polluting rollup buckets</td></tr><tr><td><code>V20260717000000__hier_path_null_on_dotted_parent_codes.sql</code></td><td>pgr-services</td><td>Same class of fix, parent-code side</td></tr><tr><td><code>V20260731000000__repoint_grain_mvs_to_complainthierarchy.sql</code></td><td>pgr-services</td><td><em>(Post-beta)</em> Repoints the analytics grain MVs from the removed <code>ServiceDefs</code> master to <code>ComplaintHierarchy</code> (#1494)</td></tr><tr><td><code>V20260701000000__extend_dispatch_unique_key.sql</code></td><td>novu-bridge</td><td>Widens dispatch-log idempotency key, adds <code>transaction_id</code> (out-of-order migration)</td></tr><tr><td><code>V20260505000000__chat.sql</code></td><td>xstate-chatbot</td><td>New service, new DB — creates <code>eg_chat_state_v2</code></td></tr></tbody></table>

The pgr-services migrations depend on each other's shape (several `DROP MATERIALIZED VIEW ... CASCADE` + recreate) and must run in order — standard Flyway behaviour, no special flag needed except for the novu-bridge one noted above.

#### 2.5 New REST endpoints (pgr-services)

* `POST /v2/request/inbox/_search` and `POST /v2/request/inbox/_count` — visibility-scoped inbox search, gated by `pgr.visibility.enabled`. (`RequestsApiController` is class-annotated `@RequestMapping("/v2")`; both handler methods only add the `/request/inbox/...` suffix.)
* `GET /v2/dashboard` — restored/new dashboard endpoint backed by the new materialised views.
* `AnalyticsController` (class-annotated `@RequestMapping("/v2/analytics")`) exposes the v2 KPI API surface, all token-required and subject to the jurisdiction/department scoping in Section 1.3: `POST /v2/analytics/_query` (single + batch), `POST /v2/analytics/_schema`, `POST /v2/analytics/packs` (best-match `DashboardPack`), `POST /v2/analytics/catalog/_search`. Operators wiring Kong routes/whitelists need all of these, not just `/v2/dashboard`.

***

## 3. DevOps / Deployment Infrastructure

{% hint style="info" %}
**HEADLINE —** the entire Ansible-driven deployment system is net-new since v2.11. At v2.11, `local-setup/ansible/` was 2 files and only installed Docker + pulled images. It is now a 33-file, \~3,700-line, per-tenant `host_vars`-driven deployment model with runbooks. This is the single largest change for a migration guide to cover.
{% endhint %}

#### 3.1 Ansible host\_vars & globalConfigs (new files)

* **Tenant taxonomy** (was a single flat tenant before): `state_root`, `state_tenant_id`, `boot_tenant`, `tenant_id`, `ui_state_tenant_id`.
* **Country-specific validation** (no longer hardcoded to a single fixed country/format): `core_mobile_configs` (countryCode + regex), `core_postal_configs` (postalCodePattern) — surfaced to the frontend as globalConfigs keys `CORE_MOBILE_CONFIGS` / `CORE_POSTAL_CONFIGS`. Absent → legacy 5-digit postal default.
* `pgr_pincode_allowlist` — optional postal-code serviceability allowlist; unset accepts any code (must not be set to `[]`).
* `login_tenant_allowlist`, `employee_module_denylist` — new access-control lists (globalConfigs `LOGIN_TENANT_ALLOWLIST` / `EMPLOYEE_MODULE_DENYLIST`).
* `pgr_boundary_highest_level` / `pgr_boundary_lowest_level` / `boundary_type` / `hierarchy_type` — country-specific boundary taxonomy.
* `dashboard_metrics_enabled` (ansible var, default `true`) → globalConfigs `DASHBOARD_METRICS_ENABLED` — off-switch for the client-side dashboard render-lag instrumentation (#1268/#1110). See Section 3.3 for the Kong ingest routes this feature depends on.

#### 3.2 Opt-in feature flags (default off)

<table><thead><tr><th width="285.26953125">Flag</th><th>Enables</th></tr></thead><tbody><tr><td><code>enable_digit_ui_v2</code></td><td>New Vite/React19 citizen SPA at <code>/citizen/</code></td></tr><tr><td><code>enable_search_stack</code></td><td>Elasticsearch + egov-indexer + inbox-v2 (~3GB RAM)</td></tr><tr><td><code>enable_mcp</code></td><td>digit-mcp (default true in the example host_vars; <em>post-beta</em> the playbook defaults to the public <code>ghcr.io/subhashini-egov/digit-mcp</code> pin so off-VPC hosts work — <code>build_mcp: true</code> builds from the vendored tree, and serving the <code>/v1/*</code> REST shim through nginx additionally needs <code>nginx_features.mcp: true</code>)</td></tr><tr><td><code>enable_turbopass</code> / <code>enable_overpass</code></td><td>OSM location autocomplete / self-hosted boundary-polygon service</td></tr><tr><td><code>enable_novu</code> / <code>build_novu_dashboard</code> / <code>build_novu_bridge</code> / <code>pgr_notification_config_driven</code></td><td>Novu + Twilio WhatsApp notification stack</td></tr><tr><td><code>enable_otp_services</code></td><td>Real OTP stack; Kong mocks OTP with a fixed value otherwise</td></tr><tr><td><code>enable_integration_tests[_runner]</code></td><td>Test dashboards + a run-button daemon</td></tr></tbody></table>

#### 3.3 Docker Compose — new services by profile

{% hint style="info" %}
**ALWAYS-ON, no profile gate —** `otel-collector`, `tempo`, `grafana`, `prometheus`, `loki`, `promtail` (full observability stack), plus `openbao`, `audit-service`, `db-migrations`, `hrms-prereq-gate`, `user-seed`, `default-data-handler`. Every deploy on the new compose base gets these unconditionally, consuming extra RAM/CPU/disk and ports (Loki 13100, Prometheus 19090, Tempo 13200, OTel-collector 14317/14318/13133, OpenBao 18200) regardless of whether any opt-in feature is used.

Also new (unless `dashboard_metrics_enabled` is set to `false`): two **public-facing** Kong ingest routes, `/otel/v1/metrics` and `/otel/v1/logs` (`local-setup/kong/kong.yml`), whitelisted as auth-optional so the browser can ship client-side render-lag metrics directly to `otel-collector`. These are in scope for the `gateway-whitelist-parity.yml` CI gate ([Section 3.5](changelog.md#id-3.5-ci-cd-new-workflows)).
{% endhint %}

<table><thead><tr><th width="269.90625">Profile</th><th>Services</th></tr></thead><tbody><tr><td>search (<code>enable_search_stack</code>)</td><td>elasticsearch, egov-indexer, inbox</td></tr><tr><td>otp (<code>enable_otp_services</code>)</td><td>egov-otp, user-otp, egov-notification-sms</td></tr><tr><td>mcp (<code>enable_mcp</code>)</td><td>mcp-postgres, digit-mcp</td></tr><tr><td>notifications (<code>enable_novu</code>)</td><td>novu-mongo, novu-api, novu-worker, novu-ws, novu-dashboard, novu-bridge-endpoint, digit-config-service, digit-user-preferences-service, novu-bridge, otp-publisher</td></tr></tbody></table>

#### 3.4 Kubernetes / Helm (devops/deploy-as-code)

Pre-existing at v2.11 — not new. Only 13 files changed (91 insertions / 30 deletions): small values.yaml alignment fixes (egov-hrms, egov-user, mdms-v2, user-otp, boundary-service, configmaps, pgr-services, digit-ui, default-data-handler) plus gateway-whitelist parity fixes closing Compose/K8s dual-deploy gaps. No new charts. Low migration risk.

#### 3.5 CI/CD — new workflows

* `digit-mcp-ci.yml` — build/test gate for digit-mcp.
* `flyway-dump-alignment.yml` — checks each service's `SPRING_FLYWAY_TABLE` matches the history-table name baked into `full-dump.sql`, preventing Flyway from re-running migrations and crashing with `42P07`.
* `frontend-lockfile-drift.yml` — guards `frontend/micro-ui/web/yarn.lock` against drift.
* `gateway-whitelist-parity.yml` — enforces Kong's auth-optional whitelist matches the K8S gateway's whitelist.
* `gatus-coverage.yml` — enforces every Compose/k3s service has a Gatus health check and both tiers' catalogues match.
* `local-setup/ansible/.ansible-lint`, `.yamllint`, `requirements.yml` — new lint/collection config (Ansible had none at v2.11).

#### 3.6 New operational scripts (local-setup/scripts/)

* `preflight.py` — rules-as-code gate on `host_vars/<tenant>.yml`, each rule citing a real past incident.
* `hot-deploy.sh` — push local code changes into an already-deployed stack without a full redeploy.
* `enable-notifications.sh` — 9-step resumable installer to flip on config-driven PGR notifications on a running deployment.
* `drive-test-complaint.py` — end-to-end proof that the WhatsApp/Novu pipeline works.
* `seed-notifications.py`, `seed-provider-templates.py`, `persist-provider-templates.py`, `seed-test-account-preferences.py` — MDMS/config seeding helpers.
* `ci-gatus-check.sh`, `ci-localization-check.sh`, `ci-notification-routing.py` — CI assertion helpers.

#### 3.7 Auth infrastructure — OpenBao

{% hint style="info" %}
**ALWAYS-ON, critical —** OpenBao (secrets backend) is unconditional, not opt-in. Initializes with `secret_shares:1, secret_threshold:1` (single Shamir key, no split-key safety) and auto-unseals every run. The root token + unseal key are persisted **unencrypted** at `/opt/digit/.openbao/init.json` (mode 0600) on the target host — losing this file means losing every secret in that tenant's OpenBao, with no recovery path.
{% endhint %}

***

## 4. Summary — Opt-in vs. Always-on

| Item                                                              | Status                            | Flag                                             |
| ----------------------------------------------------------------- | --------------------------------- | ------------------------------------------------ |
| Ansible host\_vars deploy model                                   | New, replaces v2.11 flow          | n/a — structural                                 |
| Observability stack (OTel/Tempo/Loki/Prometheus/Grafana/Promtail) | Always-on                         | none                                             |
| OpenBao secrets backend                                           | Always-on                         | none                                             |
| audit-service, db-migrations, hrms-prereq-gate, user-seed         | Always-on                         | none                                             |
| PGR escalation scheduler                                          | Default enabled (flag-controlled) | `pgr.escalation.enabled` (default true)          |
| PGR dashboard MV refresh                                          | Default enabled (flag-controlled) | `pgr.dashboard.refresh.enabled` (default true)   |
| egov-enc-service dependency                                       | Always-on, mandatory              | none — hard dependency                           |
| Elasticsearch / indexer / inbox-v2                                | Opt-in                            | `enable_search_stack`                            |
| Real OTP stack                                                    | Opt-in                            | `enable_otp_services`                            |
| digit-mcp                                                         | Opt-in (default true in example)  | `enable_mcp`                                     |
| Novu / Twilio WhatsApp notifications                              | Opt-in                            | `enable_novu`                                    |
| PGR config-driven notifications                                   | Opt-in                            | `pgr.notification.config.driven` (default false) |
| digit-ui-v2 citizen SPA                                           | Opt-in                            | `enable_digit_ui_v2`                             |
| Turbopass / self-hosted Overpass                                  | Opt-in                            | `enable_turbopass` / `enable_overpass`           |
| PGR Visibility V1 (inbox scoping)                                 | Opt-in                            | `pgr.visibility.enabled` (default false)         |

## 5. Post-Beta Delta

Everything config-relevant that landed after the beta cutoff. Sections 1–4 above have already been corrected in places where an item below superseded them.

#### 5.1 New MDMS master: `common-masters.FormValidations`

* One row per `fieldType` (`postalCode`, `name`, `email`) with a `regex`, unique on `fieldType` (CCSD-1989/1990). Splits the non-mobile rules out of `MobileNumberValidation` (which now carries only `countryCode`/`mobileNumberRegex`/`default`).
* **MDMS-first precedence**: the `postalCode` row is the primary per-tenant rule and outranks the host\_vars `core_postal_configs` pattern (globalConfigs `CORE_POSTAL_CONFIGS`), in DIGIT Studio and all three PGR create-complaint surfaces (employee, legacy citizen, citizen v2). host\_vars remains the fallback for tenants without the row.
* default-data-handler seeds a default 5-digit `postalCode` row at tenant creation; `full-dump.sql` also seeds the default rows. **Existing tenants (created pre-v2.12) must seed the rows manually** — DDH seeding is create-only.
* host\_vars shape change: `core_postal_configs` lost `postalCodeLength` and `postalCodeErrorMessage` — `postalCodePattern` is now the only knob (CCRS#722); the localised error message is derived from the pattern (`rainmaker-pgr` key `CS_COMPLAINT_POSTALCODE_INVALID_ERROR_LEN`). Delete the two removed keys from any tenant host\_vars.

#### 5.2 Complaint reopen window now driven by `REOPENSLA` (#925, #1252)

* `RAINMAKER-PGR.UIConstants.REOPENSLA` (ms; **shipped default 259200000 = 72 hours**) is the single source of truth for the complaint reopen window — previously a hardcoded 1-hour default won on every tenant because the MDMS lookup was commented out. Applies to the citizen timeline and the employee/CSR action bar alike.
* The deadline is **enforced server-side** by `pgr-services` `validateReOpen()`, reading the same `REOPENSLA` master and anchored to the persisted record rather than the request body — so a direct API caller can no longer forge a fresh `lastModifiedTime` to reopen past the window.
* `pgr.complain.idle.time` / `PGR_COMPLAIN_IDLE_TIME` is now a **fallback backstop only**, used when MDMS has no usable `REOPENSLA` (unseeded tenant or MDMS outage). **Deployments that set `time-before-closing-complaint` must unset it** — it pinned one deployment-wide window server-side while the UI kept honouring `REOPENSLA`, so the UI offered REOPEN and the API then rejected it. The shipped `env.yaml` no longer sets it.
* **Existing tenants keep their current value.** The 72-hour default applies to tenants seeded or bootstrapped after this release; tenants already carrying 432000000 (5 days) stay there until an operator edits `REOPENSLA` in the configurator.

#### 5.3 Signed audit logging for PGR + workflow (always-on)

* Persister mappings for `save-pgr-request`/`update-pgr-request` (module `CMS`) and workflow transitions/business-services (module `Workflow`) now carry `isAuditEnabled` with object/tenant/transaction JSON paths; all audit-enabled queryMap basePaths are `$.`-prefixed (audit-service requires it).
* audit-service now mounts the local persister configs (`EGOV_PERSIST_YML_REPO_PATH`) — it decides _what_ to audit by parsing them; previously it fell back to baked-in GitHub URLs and audited nothing locally. The no-op `PERSIST_AUDIT_LOGS_KAFKA_TOPIC` env was replaced by `PERSISTER_AUDIT_KAFKA_TOPIC=audit-create` (the property the app actually binds).
* Chain: persister → `process-audit-records` → audit-service → `audit-create` → `eg_audit_logs`.

#### 5.4 Core service image pins (Compose + Helm kept consistent)

* egov-user, egov-enc-service, egov-workflow-v2, egov-localization bumped to **`egovio/*:2.12-87e13fe`** (the 2.12 core-services merge); egov-user and egov-enc-service move off their preview pins. egov-hrms bumped to `hrms-boundary-dd641a6`.
* **boundary-service intentionally held back** on `maven-jdk21-9f83afb`: the newer build changes `/boundary-relationships/_search` from query-param-bound criteria to a body-only request, which NPEs against the currently-deployed UI.
* egov-enc-service: embedded Flyway disabled (`V20260…` handled by the central db-migrations flow); enc now waits for db-migrations before starting.

#### 5.5 Deployment/Infrastructure

* **Docker log rotation** (Ansible → daemon.json): `docker_log_max_size` (default `100m`), `docker_log_total_size` (default `1g`, the invariant per-container cap; file count derived), optional `docker_log_max_file` escape hatch. Deploy fails fast if max-size exceeds the total. Hand-run `docker compose` outside Ansible gets **no** rotation (#1365 docs warning).
* **Postgres `/dev/shm` sized from the pgbouncer pool** (#1365) — prevents shared-memory exhaustion under parallel query load.
* **node-exporter** added to the monitoring compose for host metrics, with `rslave` root mount; exempt from the Gatus coverage guard; Prometheus config reloaded after `up -d` (#1335).
* **Novu browser-facing URLs overridable** (#1435): `novu_public_base_url` (scheme+host) for split-vhost TLS setups, with per-URL escape hatches `novu_api_public_url` / `novu_ws_public_url` / `novu_api_root_url` / `novu_front_base_url` and `novu_node_env`. Default remains derived from the tenant `domain`.
* **Ansible hardening**: shell tasks pinned to `/bin/bash` with `pipefail` (via `ansible.cfg`); daemon.json generated-file validation merges instead of clobbering.

#### 5.6 Dashboard

* **`local-setup/scripts/enable-dashboard.sh`** (new, \~1,200 lines) — installer form of the "enable the supervisor dashboard" runbook (#631): registers the three `dss` schemas, seeds the 39-KPI catalogue + 1 pack with roles remapped to the deployment's real roles, seeds `dss.DashboardConfig`, grants the sidebar action, seeds the 315-message `rainmaker-dashboard` localisation pack per locale, flushes the OAuth token store, and verifies end-to-end.
* Dashboard catalogue now bootstraps **from the repo, not a source tenant**; canonical `dss` schemas registered ahead of the source copy; corruption detection ignores already-deactivated rows.
* **Auth module** (#1466): cohesive dashboard auth with silent token refresh, ported to the deployed esbuild dashboard; explicitly non-destructive 401 contract so auth-server failures aren't treated as token rejection, and the co-hosted digit-ui session is never broken.
* Broken header search box removed (#1474); "Powered by DIGIT" footer added (#1453).

#### 5.7 Analytics

* Grain MVs repointed from `ServiceDefs` to `ComplaintHierarchy` via `V20260731000000__repoint_grain_mvs_to_complainthierarchy.sql` (#1494) — required now that ServiceDefs is removed; department sentinels normalised.
* "Complaints created today" pinned to the **calendar day** instead of a rolling 24h window (#1462, #1483).

#### 5.8 Fixes with config relevance

* Configurator mints the enc-service key for wizard-created tenants **and** the duplicate-tenant path — previously new tenants could end up without an encryption key.
* default-data-handler references PGR workflow states **by name, not per-tenant UUID**; `boundary.additionaldetails` seeded as `'{}'` not NULL.
* pgr-services: EMAIL notification bodies HTML-escape user values; complaint labels resolve from `COMPLAINT_HIERARCHY` localisation with legacy-key fallback (including the legacy notification path); map pins resolve at the configured boundary level; the citizen boundary cascade is scoped to the filing tenant.
* novu-bridge: `/dispatch` diagnostics gated behind `ProxyAuthFilter`; `MdmsServiceClient` cache-miss resolved outside the map lock; digit-config-service serialises JSONB criteria filters with Jackson.
