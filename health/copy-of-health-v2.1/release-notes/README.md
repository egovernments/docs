---
icon: burst-new
---

# Release Notes

{% hint style="info" %}
## Release Date: 14 Dec 2026
{% endhint %}

## Release Summary

HCM v2.2 hardens the platform for security, improves campaign setup for administrators working in multiple languages, and extends the campaign template and data model for new field scenarios. This release adds a new feature where campaigns now include outside household delivery. It covers Health Campaign Services and DIGIT Works (attendance, muster-roll, expense, health-expense-calculator and the shared build changes).

#### At a glance

* **Upgrade path:** From HCM v2.1 (Health Campaign Services, 6 Aug 2026) and DIGIT Works v2.1 (11 Sep 2026). Released from `master` at tag v2.2.
* **New services:** Inbox service (`core-services/inbox`, Java 17); central DIGIT-DevOps Code Build with Trivy gate and Publish Library workflow
* **Major feature:** Localised, locale-safe campaign Excel setup, with Outside Household places and Transit posts created from the campaign template

#### What you need to do

* [Migration guide](migration-guide.md)
* **Rebuild all images.** All service, DB migration and Node images must be rebuilt because base images changed. The Java 17 user id is unchanged (65532), but the new image is Ubuntu-based and includes a shell, so review any security policy written for the distroless image. Java 8 images run as root.
* **Set `hierarchyType` on PGR complaints.** Complaint create and update now reject a missing or blank `hierarchyType` (`INVALID_HIERARCHY_TYPE`). This is a breaking change.
* **Check `eg_service` before deploying.** The service-request migration fails if `eg_service` has rows with a NULL `id`.
* **Add `OUTSIDEHOUSEHOLD` to `deliveryMethods` in MDMS** (`HCM-PROJECT-TYPES.projectTypes`) for each campaign type that needs it (e.g. POLIO) before deploying. Remove the unused settings `excel.ingestion.outside.household.campaign.types` (excel-ingestion) and `CAMPAIGN_DELIVERY_CONDITION_TYPES` (project-factory) if they are set.
* **Rebuild against the new library versions:** `health-services-models` 1.0.38-SNAPSHOT, `health-services-common` 1.1.10-SNAPSHOT (on `services-common` 2.9.1-SNAPSHOT) and `works-services-common` 1.2.0-SNAPSHOT.
* **Rebuild the DIGIT Works images.** Rebuild the Java 17 service images and the DB migration images of attendance, muster-roll, expense and health-expense-calculator.
* **Set up the build pipeline** if you use the new workflows: repository secrets `BUILD_APP_CLIENT_ID` and `BUILD_APP_PRIVATE_KEY`; variables `TRIVY_SCAN_BRANCHES`, `BUILD_RUNNER`, `DELIVERY_MODE`, `KARGO_STAGES`, `PROMOTION_SOURCE_BRANCH` and `LIBRARY_PUBLISH_BRANCHES`. Each library release needs a new version number, because Nexus does not accept the same version twice.

## Highlights

With this release, a health programme can:

* **Operate with a tighter security baseline.** Security fixes across Health Campaign Services and DIGIT Works; generated campaign passwords are now 12 characters and crypto-random.
* **Work in the user's own language.** Fixed-choice dropdowns in the campaign Excel show localised values, and a file generated in one locale can be uploaded after the user switches locale (templates generated in v2.2 or later).
* **Create Outside Household places and Transit posts from the campaign template.** Bus stations, schools and transit posts no longer need to be added by hand. Permanent sites, including those added from the mobile app, are offered again (as Inactive) in the next campaign in the same boundary.
* **Clone campaigns more reliably.** A cloned campaign gets the source campaign's app configuration in the same order and keeps its screen text.
* **Plan vaccination and settlement scenarios more accurately.** A new task status, `VACCINATED_ELSEWHERE`, and a new user action, `NEW_SETTLEMENT`.
* **Pay workers correctly when attendance is corrected.** A worker whose attendance is set to zero and later restored is paid again at their saved rate, not 0.
* **Review bills where nobody attended.** The bill Excel shows wage columns even when every worker had 0 days, so reviewers can restore days and amounts.
* **Trust the amounts on a bill.** Invalid, missing or out-of-range worker rates, and worker totals with no payable line items are rejected instead of saved silently.
* **Search faster.** A project search over about 1M projects drops from 1.6 s to 0.08 ms per query.
* **Build and publish from one place.** A central DIGIT-DevOps Code Build with a Trivy security gate sits next to the existing build pipeline.

## New Services

| Component                                        | What it does                                                                                                                                                                                           | How it's switched on                                                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inbox service (`core-services/inbox`)            | New inbox service added to the repository                                                                                                                                                              | Ships with the repository; builds on Java 17                                                                                                               |
| Central Code Build and Trivy gate (DIGIT-DevOps) | Builds with options from `build/build-config.yml`; on branches in `TRIVY_SCAN_BRANCHES` (default `master`) blocks on critical Trivy findings and publishes results to a per-service security dashboard | Needs the repository secrets and variables listed under "What you need to do"; GitHub Pages must be enabled; the existing Build Pipeline remains available |
| Publish Library workflow (DIGIT-DevOps)          | Publishes `works-services-common` to Nexus through the reusable DIGIT-DevOps engine                                                                                                                    | Needs the same secrets and variables; each release needs a new version number                                                                              |

## New Features

**1. Localised dropdowns in the campaign Excel.** Fixed-choice values (facility status and type, user roles, employment type, Active/Inactive) appear in the user's locale. Values fall back to English until the localisation keys `<COLUMN_KEY>_<VALUE>` are seeded for that locale.

**2. Locale-safe campaign uploads.** The locale is stored in the generated Excel file, so a file generated in one locale can be uploaded after the user switches locale. Files generated before v2.2 still use the locale of the upload request.

**3. Outside Household places and Transit posts in the campaign template.** Entries are created from the `HCM_ADMIN_CONSOLE_OUTSIDE_HOUSEHOLD_LIST` sheet of the unified campaign template when a campaign is created or edited. A campaign type offers Outside Household when its `HCM-PROJECT-TYPES.projectTypes` record lists `OUTSIDEHOUSEHOLD` in `deliveryMethods` (the same list the console uses for delivery strategies), and at least one active `HCM.OUTSIDE_HOUSEHOLD_TYPES` record exists. Broad facility and project-facility searches no longer return Outside Household sites.

**4. Campaign clone copies app configuration in order.** Editor pages and flow lists are copied oldest first, and the template adds any module the clone still lacks. A row that MDMS still refuses after retries is logged and skipped. If the template step fails (for example on an MDMS error), the source campaign's localisation is still copied.

**5. Vaccinated elsewhere and new settlements.** New Task status `VACCINATED_ELSEWHERE` and new User Action enum `NEW_SETTLEMENT`.

**6. Attendance register sync.** `project-factory` and `excel-ingestion` keep attendance registers and attendees in step. This adds a migration on campaign data (`isDeleted` column and index), three new `KAFKA_ATTENDANCE_*` topics and `ATTENDANCE_*` settings.

**7. Reliable worker payments (DIGIT Works).** The calculator stores each worker's rate on the bill (`rateBreakup`), so setting attendance to zero no longer overwrites it; bills created before this release take their rates from MDMS instead of showing 0. The bill Excel builds per-day wage columns from the bill's own rate snapshot, prefilled with each worker's saved rate (one-time and per-period heads keep the old rule, so they cannot be paid twice). An amount corrected through a whole-bill update is no longer reverted on the next Excel round trip. Clients that update `billDetail.additionalDetails` must keep `rateBreakup`, `attendance`, `noOfDaysWorked` and `individualId`.

**8. Central build, Trivy gate and library publishing.** Services can build through the DIGIT-DevOps Code Build. On branches listed in `TRIVY_SCAN_BRANCHES` the build blocks on critical Trivy findings. A promotion guard can limit which branch opens pull requests into `master` once `PROMOTION_SOURCE_BRANCH` is set.

**What does the release offer different stakeholders?**

* **For campaign administrators:** localised Excel dropdowns, locale-safe uploads, Outside Household and Transit from the template, reliable cloning, stronger passwords, row-level HRMS bulk-create errors, and tighter input rules
* **For payment administrators and reviewers:** correct pay after attendance changes, reviewable zero-attendance bills, clearer errors in the bill Excel, and safer approvals
* **For integrators:** the breaking `hierarchyType` change, campaign search returning boundaries only for a single campaign or with `includeBoundaries`, new expense error codes, new library versions, and the optional settings listed under Changed

## Changes

* **Breaking:** CMS complaint create and update now require `hierarchyType` (`INVALID_HIERARCHY_TYPE`). A new column stores it, and complaint search can filter by it.
* Campaign search returns the boundaries list only when the search targets a single campaign or sets the new request flag `includeBoundaries`; other searches return `boundaryCount`
* Facility and project-facility search exclude Outside Household sites; both read Outside Household types from MDMS
* Mobile numbers must be 8 to 11 digits; facility, site and boundary names can no longer contain special characters
* Generated campaign user passwords are now 12-character, crypto-random and free of look-alike characters (0/O, 1/l/I), replacing the predictable `aXyz@123` pattern
* HRMS employee count API now reads `{"RequestInfo": {...}}`; a body that is the `RequestInfo` itself is still accepted
* `egov-survey-services` moves from Java 8 and Spring Boot 2.2.6 to Java 17 and Spring Boot 3.2.2
* Primary keys added to `eg_service` and `eg_service_attribute_value` (service-request), `household_member` (household) and `individual_address` (individual, composite key). In household and individual, the key is skipped with a warning if the table has NULL or duplicate ids.
* New indexes on `projectId` in `project_address`, `project_target` and `project_document`, and on `individual(mobileNumber)`, `individual(username)`, `project(projecthierarchy)` and `eg_service_attribute_value(referenceId)`
* `beneficiary-idgen` supports a central instance: the database schema and Kafka topic are resolved from `tenantId`, set by the new properties `is.environment.central.instance`, `state.level.tenantid.length` and `state.schema.index.position.tenantid`
* `beneficiary-idgen` bulk-create consumer polls fewer records per call (`kafka.consumer.bulk.create.max.poll.records`, default 10; `kafka.consumer.bulk.create.max.poll.interval.ms`, default 600000)
* New optional project-factory settings for campaign clone: `TRANSFORMED_FORM_CONFIG_NAME`, `APP_FLOW_CONFIG_NAME`, `APP_CONFIG_CLONE_SEARCH_PAGE_SIZE`, `APP_CONFIG_CLONE_CREATE_ATTEMPTS`, `APP_CONFIG_CLONE_CONFIRM_RETRIES` and `APP_CONFIG_CLONE_CONFIRM_POLL_INTERVAL_MS`
* Also new in project-factory: `CAMPAIGN_DETACH_STALE_RESOURCES_ON_CONFIG_CHANGE`, `CAMPAIGN_KEEP_DATA_ON_OUTSIDE_HOUSEHOLD_CHANGE`, the `OUTSIDE_HOUSEHOLD_*`, `CAMPAIGN_CLONE_*` and `EXCEL_INGESTION_UPLOAD_CHECK_*` groups, and `MAPPING_FAILURE_MESSAGE_MAX_ROWS`
* New in excel-ingestion: `excel.ingestion.clone.reuse.source.template` and `excel.ingestion.processed.file.keep.localized.enum.values`
* New expense error codes: `EG_EXPENSE_TEMPLATE_INVALID_RATE` (invalid rate in the bill Excel) and `EG_EXPENSE_AMOUNT_WITHOUT_LINE_ITEMS` (positive bill-detail total with no line items)
* An unsupported `sortBy` in muster-roll, measurement-registry, wms or mukta-ifix-adapter search falls back to sorting by created time instead of failing or reaching SQL
* Shared libraries upgraded: `health-services-models` 1.0.38-SNAPSHOT, `health-services-common` 1.1.10-SNAPSHOT, `services-common` 2.9.1-SNAPSHOT and `works-services-common` 1.2.0-SNAPSHOT (now on tracer 2.9.3-SNAPSHOT, which the services already used). Consuming services must rebuild.

#### Fixes

* Security fixes across Health Campaign Services and DIGIT Works
* An Excel template generated in one locale can now be uploaded after the user switches locale (templates generated in v2.2 or later)
* If the campaign clone template step fails, the source campaign's screen text is still copied
* HRMS bulk employee create returns row-level errors instead of failing the whole batch
* `beneficiary-idgen` dispatch no longer hands out more IDs than requested under concurrent load, and large (1M+) bulk requests are no longer redelivered
* Project searches no longer scan whole tables (e.g. from 1.6 s to 0.08 ms per query, measured with about 1M projects)
* Setting attendance to zero no longer overwrites a worker's saved rate, so restoring attendance pays the correct amount
* Zero-attendance bills now show wage columns, prefilled with each worker's saved rate
* An amount corrected through a whole-bill update is no longer reverted on the next Excel round trip
* A blank or text rate cell in the bill Excel is reported as a row error instead of being read as 0
* Rates are checked on every bill-detail update, including bills without a project type (MDMS rate limits still apply only when the bill has a project type), and a positive total with no line items is rejected
* A stored rate outside the current limits no longer locks a bill out of approval, because only rates the user changed are judged
* An empty line-item list sent by a `PAYMENT_EDITOR` or `PAYMENT_REVIEWER` no longer deletes saved rows
* The calculator no longer overwrites `additionalDetails`, which used to drop `attendance` and `individualId`
* `works-services-common` builds again; 1.2.0-SNAPSHOT restores the expense, contract and muster-roll models of 1.1.0 that had been broken by merge-conflict markers and by code copied in from health-expense-calculator

#### Known Issues

* None

## Related Documents

<table><thead><tr><th width="387.5703125">Technical Documents</th><th>Functional Documents</th></tr></thead><tbody><tr><td><a href="migration-guide.md">Migration Guide</a></td><td><a href="../access/public-health-product-suite/health-campaign-management-hcm/outside-household/">Outside Household User Manual</a></td></tr><tr><td><a href="service-build-updates.md">Service Build Updates</a></td><td><a href="../community/hcm-declarative-statements-and-faqs.md">HCM Declarative Statements &#x26; FAQs</a></td></tr><tr><td><a href="../design/architecture/low-level-design/registries/facility/outside-household-design.md">Outside Household Design </a></td><td><a href="hcm-functional-release-notes.md">Functional Release Notes</a></td></tr><tr><td><a href="health-frontend-release-notes.md">Health Frontend Release Notes</a></td><td></td></tr><tr><td><a href="health-hrms-release-notes.md">Health HRMS Release Notes</a></td><td></td></tr><tr><td><a href="complaint-management-ui-release-notes.md">Complaint Management UI Release Notes</a></td><td></td></tr><tr><td><a href="health-dss-release-notes.md">Health DSS Release Notes</a></td><td></td></tr><tr><td><a href="campaign-manager-release-notes.md">Campaign Manager Release Notes</a></td><td></td></tr><tr><td><a href="performance-and-benchmarking.md">Performance &#x26; benchmarking</a></td><td></td></tr></tbody></table>

