# Health Frontend Release Notes

## Release Summary

HCM-v2.2 is a Campaign Manager feature release. Its centrepiece is **Group Vaccination** — the ability to run a single campaign round through more than one delivery strategy — House To House alongside Outside Household, which covers Transit Post and Communal Living Facility sessions — rather than one house-to-house round. Alongside it, App Configuration gains a substantial set of field-type, panel and preview capabilities, POLIO campaign cloning carries delivery rules forward, a campaign started from a **campaign template** takes its rounds, deliveries and delivery rules from it, and an accessibility pass covers the campaign and App Configuration screens.

Unlike v2.1, this release involves **no platform migration and no new deployable variant**. Other modules receive only small fixes.

<table><thead><tr><th width="274.62890625">Module</th><th>Nature of change</th></tr></thead><tbody><tr><td>Campaign Manager</td><td>New feature: Group Vaccination delivery strategies; campaign templates that configure the campaign; major App Configuration enhancements; POLIO cloning; accessibility pass</td></tr><tr><td>Health Payments</td><td>One bug fix (boundary session storage)</td></tr><tr><td>Health HRMS</td><td>One bug fix (deactivate popup field alignment); searchable dropdowns</td></tr><tr><td>Complaint Management (CMS)</td><td>Searchable dropdowns</td></tr><tr><td>Health DSS</td><td>Two bug fixes (percentage bar chart corner; localisation module list)</td></tr></tbody></table>

### What's in This Release — At a Glance

**New features:**

* Group Vaccination — one campaign round delivered through multiple delivery strategies
* Delivery Setup step, with per-strategy tabs in Delivery Rules
* Multi-select dropdown field type in App Configuration
* Date-of-birth composite field (date _or_ age) in the App Configuration preview
* Popup configuration separated from button configuration
* Group fields with an enable/disable toggle
* POLIO campaign cloning that carries delivery rules forward
* Campaign templates that configure the campaign — rounds, deliveries and delivery rules come from the template

**Changed behaviour:**

* Campaign templates are read from `HCM-ADMIN-CONSOLE.campaignTemplates` (was `campaignTypeTemplates`)
* Delivery strategies are written on **every** campaign save, not only the delivery step
* `groupAsSingleElement` treats a container as one element in App Configuration page properties
* Number inputs no longer silently clamp a typed value — they show an error and block save
* Create Campaign is disabled (not merely toast-blocked) while copied cycle dates fall outside the new campaign's dates

**No changes to:**

* Deployment topology — no new Docker variant, no new nginx routes
* API surface — no new endpoints in this release

## Highlights

With this release, a health programme can:

* **Operate with a tighter security baseline.** Security fixes across Health Campaign Services, DIGIT core and DIGIT Works; generated campaign passwords are now 12 characters long and crypto-random.
* **Work in the user's own language.** Fixed-choice dropdowns in the campaign Excel show localised values, and a file generated in one locale can be uploaded after the user switches locale (templates generated in v2.2 or later).
* **Create Outside Household places and Transit posts from the campaign template.** No more adding bus stations, schools and transit posts by hand. Permanent sites, including those added from the mobile app, are offered again (as Inactive) in the next campaign in the same boundary.
* **Clone campaigns more reliably.** A cloned campaign gets the source campaign's app configuration in the same order and keeps its screen text.
* **Plan vaccination and settlement scenarios more accurately.** A new task status, `VACCINATED_ELSEWHERE`, and a new user action, `NEW_SETTLEMENT`.
* **Pay workers correctly when attendance is corrected.** A worker whose attendance is set to zero and later restored is paid again at their saved rate, not 0.
* **Review bills where nobody attended.** The bill Excel shows wage columns even when every worker had 0 days.
* **Trust the amounts on a bill.** Invalid, missing or out-of-range worker rates, and totals with no payable line items are rejected instead of saved silently.
* **Search faster.** A project search over about 1M projects drops from 1.6 s to 0.08 ms per query.
* **Build and publish from one place.** A central DIGIT-DevOps Code Build with a Trivy security gate sits next to the existing build pipeline.

## Campaign Manager

Campaign Manager provides the full campaign lifecycle — creating a campaign, configuring the mobile app, uploading boundary data, managing cycles and delivery rules, and setting up attendance registers.

In HCM v2.2 it gains **Group Vaccination**: the ability to deliver one campaign round through several delivery strategies, each with its own app configuration, delivery rules and resources. It also gains **campaign templates** that set up the campaign: a campaign started from a template takes its rounds, deliveries and delivery rules from that template.

Detailed Release Notes: [Campaign Manager Release Notes](campaign-manager-release-notes.md)

## Health Payments

### Bug Fixes

##### Boundary selection written to session storage during render

**Before:** `BoundaryDropdown` called `Digit.SessionStorage.set("paymentInbox", selected)` directly in the component body, writing on every render. The stored object also included the full `children` array of the selected boundary.

**After:** The write moved into a `useEffect` keyed on the selection, and the `children` array is stripped before storing. This removes a side effect during render and keeps the stored payload small.

Full detail: [Health Payments v2.2 release notes](health-payments-ui-release-notes.md)

## Health HRMS

### Bug Fixes

##### Deactivate employee popup — fields not aligned vertically

**Before:** Four fields in the deactivate popup passed `alignFieldPairVerically` — a misspelling the component never matched — so the vertical alignment silently never applied.

**After:** Corrected to `alignFieldPairVertically`. The comment, effective date, document upload and remarks fields now align as intended.

##### Searchable dropdowns

`isSearchable` was added explicitly in module source — it is not inherited automatically from the `digit-ui-components` upgrade. In HRMS it covers the Employee Type, Department and Designation dropdowns on the create employee screen (`src/components/config/createEmployeeConfig.js`) and the boundary dropdown (`src/components/pageComponents/SelectEmployeeBoundary.js`).

Full detail: [Health HRMS v2.2 release notes](health-hrms-release-notes.md)

### Complaint Management (CMS)

#### What Changed

##### Searchable complaint type and boundary dropdowns

`isSearchable` was added explicitly in CMS source — in `src/configs/CreateComplaintConfig.js` for the complaint type dropdown, and in `src/components/BoundaryComponentWithCard.js` for the boundary dropdown. Both now accept typed text and filter their options as you type.

No other source changes in this module.

Full detail: [CMS v2.2 release notes](complaint-management-ui-release-notes.md)

## Health DSS

### Bug Fixes

##### Percentage bar charts — rounded corner drawn on the wrong segment

**Before:** The horizontal bar chart located the last non-zero segment with `Number.isInteger`. In percentage mode the plotted values are one-decimal floats, which that test rejects, so no segment was recorded, and the rounded corner was drawn on the **bottom** segment instead of the top.

**After:** The test now accepts any numeric value. The corner is drawn on the correct segment in both count and percentage modes. Count mode was never affected.

##### Localisation request included a module that is no longer used

**Before:** The dashboard requested four localisation modules at load, one of which was `rainmaker-hcm-dss`.

**After:** `rainmaker-hcm-dss` has been removed, leaving `hcm-campaignmanager`, `hcm-dss` and `hcm-boundary-{hierarchyType}`.

{% hint style="info" %}
**Check before upgrading:** any dashboard label served only from `rainmaker-hcm-dss` will no longer resolve. Confirm dashboard labels exist under `hcm-dss`.
{% endhint %}

Full detail: [Health DSS v2.2 release notes](health-dss-release-notes.md)

### Versions

| Package                     | Previous | This release |
| --------------------------- | -------- | ------------ |
| `digit-ui-components`       | dev-66   | **dev-85**   |
| `digit-ui-module-core`      | —        | dev-47       |
| `digit-ui-module-workbench` | —        | dev-30       |
| `digit-ui-react-components` | —        | dev-23       |
| `digit-ui-svg-components`   | —        | dev-14       |
| `digit-ui-libraries`        | —        | dev-17       |
| `digit-ui-health-css`       | 1.0.55   | **1.0.71**   |
| `digit-ui-components-css`   | dev-13   | dev-16       |

Module package versions are unchanged (`campaign-manager` 1.0.0, `health-payments` 1.0.0, `health-hrms` 1.0.0, `health-dss` 1.0.0, `pgr` 0.0.2).

### Testing Checklist

* [x] POLIO campaign with all strategies: Delivery Setup, per-strategy tabs, summary
* [x] Campaign type **without** `deliveryMethods` — cycle screens unchanged
* [x] Campaign type **with** `deliveryMethods` set to multi-round — cycle screens shown, Mobile App card not locked, no strategies written to `cycleData`
* [x] Save from each wizard step; `deliveryMethods` survives in `cycleData`
* [x] Delivery end date earlier than the start date is rejected on validate
* [x] Boundaries: swap one, add one, deselect one of two — at root and child level, and on a campaign with frozen boundaries
* [x] Clone POLIO: rules copied, popup, info card, Create disabled until dates fixed
* [x] Clone non-POLIO: rules not copied, no info card
* [x] Change the campaign type on a saved POLIO draft — the strategies are not carried onto the new type
* [x] Remove a strategy from MDMS, then open a draft that had saved it — no Delivery Rules tab for it
* [x] Upload a sheet that fails validation on the backend record — the error is shown and the screen recovers
* [x] App Config: multi-select, popup config, group toggle, timer limits, number errors, DOB
* [x] Field label in Malayalam or Bengali survives saving — joiner not stripped
* [x] Template list loads from `campaignTemplates`, searches by name and pages correctly
* [x] Template card: `1 Round | N days` for one round, `N Rounds | N days in total` for several, Proven in and Reaches shown
* [x] New campaign from a multi-round template: round type set, Cycle Configuration shows the template's cycles and deliveries, Delivery Rules starts from the template's rules (per round where rounds differ)
* [x] Save, leave and reopen that campaign from campaign details — the template is still applied (`additionalDetails.templateId` kept)
* [x] New campaign **without** a template — cycle and delivery screens unchanged
* [x] App Configuration with a missing `AppFlowConfig` — error screen; Try again recovers
* [x] Accessibility pass on campaign and App Configuration screens
* [x] Regression: microplan upload, payments, dashboard
