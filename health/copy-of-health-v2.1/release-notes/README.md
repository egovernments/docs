---
icon: burst-new
---

# Release Notes

{% hint style="info" %}
## Release Date: 18 Nov 2026
{% endhint %}

## Release Summary

HCM v2.2 hardens the platform for security, improves campaign setup for administrators working in multiple languages, and extends the campaign template and data model for new field scenarios. It covers Health Campaign Services, the DIGIT core services and DIGIT Works.

DIGIT Works v2.2 additionally allows a health programme to:

* **Pay workers correctly when attendance is corrected.** A worker whose attendance is set to zero and later restored is paid again at their saved rate, not 0.
* **Review bills where nobody attended.** The bill Excel now shows wage columns even when every worker had 0 days, so reviewers can restore days and amounts.
* **Trust the amounts on a bill.** On a bill-detail update, invalid, missing or out-of-range worker rates, and a worker total with no payable line items behind it, are rejected instead of being saved silently.
* **Build and publish from one place.** A central DIGIT-DevOps Code Build with a Trivy security gate is added next to the existing build pipeline. The shared library publishes through a dedicated Publish Library workflow.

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

### New Services

<table><thead><tr><th width="167.11328125">Component</th><th>What it does</th><th>How it's switched on</th></tr></thead><tbody><tr><td>Inbox service (<code>core-services/inbox</code>)</td><td>New inbox service added to the repository</td><td>Ships with the repository; builds on Java 17</td></tr><tr><td>Central Code Build and Trivy gate (DIGIT-DevOps)</td><td>Builds with options from <code>build/build-config.yml</code>; on <code>TRIVY_SCAN_BRANCHES</code> (default <code>master</code>) blocks on critical Trivy findings and publishes results to a per-service security dashboard (GitHub Pages must be enabled)</td><td>Needs the repository secrets and variables listed under "What you need to do"; the existing Build Pipeline remains available</td></tr><tr><td>Publish Library workflow (DIGIT-DevOps)</td><td>Publishes <code>works-services-common</code> to Nexus through the reusable DIGIT-DevOps engine</td><td>Needs the same secrets and variables; each release needs a new version number</td></tr></tbody></table>

## New Features

#### For campaign administrators

* **Localised dropdowns in the campaign Excel.** Fixed-choice dropdown values (facility status and type, user roles, employment type, Active/Inactive) are shown in the user's locale. Values fall back to English until the localisation keys `<COLUMN_KEY>_<VALUE>` are seeded for that locale.
* **Locale-safe campaign uploads.** The locale is stored in the generated Excel file, so a file generated in one locale can be uploaded after the user switches locale. Files generated before v2.2 still use the locale of the upload request.
* **Outside Household places and Transit posts in the campaign template.** Outside Household and Transit entries are created from the `HCM_ADMIN_CONSOLE_OUTSIDE_HOUSEHOLD_LIST` sheet of the unified campaign template when the campaign is created or edited. Permanent sites are offered again, as Inactive, in the next campaign that covers the same boundaries.
* **Outside Household campaign types set in MDMS.** A campaign type offers Outside Household when its `HCM-PROJECT-TYPES.projectTypes` record lists `OUTSIDEHOUSEHOLD` in `deliveryMethods`, the same list the console uses for delivery strategies. The sheet also needs at least one active `HCM.OUTSIDE_HOUSEHOLD_TYPES` record.
* **Campaign clone copies the app configuration in order.** Editor pages and flow lists are copied oldest first, and the template adds any module the clone still lacks. A row that MDMS still refuses after retries is logged and skipped.
* **Cloned campaigns keep their screen text.** If the template step fails (for example on an MDMS error), the source campaign's localisation is still copied.
* **Stronger campaign user passwords.** Generated passwords are now 12-character, crypto-random and free of look-alike characters (0/O, 1/l/I), replacing the predictable `aXyz@123` pattern.
* **HRMS bulk create reports errors per row.** Employee create returns row-level errors instead of failing the whole batch.
* **Input rules tightened.** Mobile numbers must be 8 to 11 digits. Facility, site and boundary names can no longer contain special characters.

**2. Group Vaccination — more than one delivery strategy per round**

When setting up a Polio campaign, administrators now see a **Delivery Setup** step. Here they pick the delivery dates and tick the strategies the campaign will use: **House-to-House**, **Outside Household**, or both. The next step, Delivery Rules, shows a separate tab for each chosen strategy, each with its own conditions and resources.

When Outside Household is chosen, the microplan sheet automatically gains a fourth tab named **Outside Household**, where each row is one site.

{% hint style="info" %}
Delivery strategies apply to **single-round** campaigns only. Multi-round campaigns continue to use the existing cycle screens, unchanged.
{% endhint %}

**3. Outside Household in the field worker app**

Workers open one **Outside Household Vaccination** card on the home screen (it replaces the earlier separate cards). They:

1. Choose the village, then choose **Transit Post** or **Outside Household Place**.
2. Search the sites in that village and the area around it. Filters narrow by type and area, and a "nearby" search shows the closest sites first.
3. Pick an existing site, or create a new one by entering its name, type, area and GPS location.
4. Open the site and record vaccinations — each child is tagged to that site.

A new **location capture** screen shows how accurate the GPS reading is (Good / Fair / Low). A reading accurate to 5 metres or better saves on its own; after a short wait (30 seconds by default) the worker can save any reading, so no one gets stuck.

**4. Adding missing villages ("new settlements")**

Official boundary lists are not always complete. On the village selection screen, authorised workers can now tap **Add Missed Village** ("Didn't find your village?"), fill in a short form, and start working in the new settlement straight away.

* Only roles approved by the programme can see this option.
* The new settlement is filed under its parent area, so all reports still roll up correctly; only the displayed name is new.
* Settlements added on one phone appear on every other phone in the same campaign.

**5. Reliable beneficiary IDs**

Five fixes close the gaps that could give two people the same beneficiary ID:

* Every save re-checks the ID; an ID that is already used, or belongs to another worker, is swapped for a free one.
* A temporary device-generated ID is upgraded to a proper ID from the worker's pool.
* IDs used on the phone but not yet synced are no longer released if the worker downloads IDs again.
* Editing a person who never received a pool ID now assigns one.
* Two app crashes linked to the ID screens are fixed.

{% hint style="warning" %}
Because of these checks, the ID saved for a person can occasionally differ from the one shown on screen if the displayed ID had already been taken.
{% endhint %}

**6. Easier mobile app configuration in the Console**

Administrators who design the field app's screens get several new tools:

* A **multi-select dropdown** field, with its own icon.
* A **date of birth** field that accepts either an exact date or an age.
* Pop-up settings separated from button settings, and button labels that can be changed independently.
* **Group fields** that can be switched on or off as a whole — a switched-off group no longer blocks saving.
* A configurable **GPS timer** for the location pop-up.
* Number fields that show a clear error instead of silently changing the typed value.
* A cleaner preview: for example, the Transit Post overview screen shrank from 13 settings rows to 3.

**7. Accessibility**

The campaign and app configuration screens were reviewed against accessibility standards. Pages now have proper headings and landmarks for screen readers, and controls that previously needed a mouse can now be used with a keyboard.

**What does the release offer different stakeholders?**

**For field users and programme delivery**

* **Outside Household vaccination** — vaccinate at schools, markets, bus stations and border crossings from one home-screen card.
* **Create sites on the spot** — add a new site with its GPS location, even without network.
* **Add missing villages** — authorised workers can add a settlement that is not on the boundary list.
* **"Vaccinated elsewhere"** — record that a child was already vaccinated at another location.
* **No duplicate IDs** — each person keeps a unique beneficiary ID.
* **Correct attendance lists** — workers enrolled after a given date no longer appear on that date's attendance.

**For campaign administrators**

* **Delivery Setup step** — choose House To House, Outside Household, or both for a Polio campaign.
* **Outside Household sheet in the microplan** — plan sites before the campaign, with an optional frontline worker name and phone number for each.
* **Sites carried forward** — permanent sites from earlier campaigns are pre-listed (as Inactive) so you only switch on the ones you need.
* **Clear upload checks** — errors are shown row by row. For example: a missing value, a category that does not match the site type, or a duplicate site.
* **Local-language dropdowns** in the microplan sheet, and campaign drafts that survive a language change.
* **Smoother campaign copying** for Polio campaigns.
* **Searchable dropdowns** in HRMS (employee type, department, designation, boundary) and Complaints (complaint type, boundary).

**For integrators**

* **No new APIs and no new services** — Group Vaccination uses the existing campaign data, and sites reuse the existing facility registry.
* **New status values** — a project task status `VACCINATED_ELSEWHERE` and a user action type `NEW_SETTLEMENT`.
* **Shared libraries upgraded** — `hcm-common-model` and `hcm-common-library`; services using them must be rebuilt.
* **App data change** — the field app's on-device database moves from version 12 to 13 automatically on first launch.

## New Services

No new services or database tables are added in this release. Outside Household sites are stored using the existing **facility registry**: a site is saved as a facility, and it is "Active" in a campaign when it is linked to that campaign's project. Sites are kept out of normal facility lists (warehouse, stock and referral screens) and only appear where site types are searched for.

<details>

<summary><strong>How to turn on features</strong></summary>

**1. Outside Household and Group Vaccination —&#x20;**_**needs configuration**_

<table><thead><tr><th width="127.73828125"></th><th></th></tr></thead><tbody><tr><td>Delivery strategies</td><td>Add <code>deliveryMethods</code> (House To House and Outside Household) to the Polio record in <code>HCM-PROJECT-TYPES.projectTypes</code>. The Console only shows the Delivery Setup step when these are set.</td></tr><tr><td>Round types</td><td>Add <code>roundTypes</code> to <strong>every</strong> project type record (Polio: <code>["SINGLE_ROUND"]</code>). Without it, the round choice screen shows two disabled options with no explanation.</td></tr><tr><td>Site types</td><td>Set site types, their categories and the default Permanent/Temporary status in <code>HCM.OUTSIDE_HOUSEHOLD_TYPES</code>.</td></tr><tr><td>Microplan sheet</td><td>Set the Outside Household sheet rules in <code>HCM-ADMIN-CONSOLE.schemas</code> (<code>outside-household-microplan-ingestion</code>), and add the sheet to <code>excelIngestionGenerate</code> and <code>excelIngestionProcess</code>.</td></tr><tr><td>App screens</td><td>Publish <code>HOUSEHOLDSTRATEGY.POLIO</code> and <code>OUTSIDEHOUSEHOLD.POLIO</code> app configurations (<code>HCM-ADMIN-CONSOLE.FormConfigTemplate</code> / <code>FormConfig</code>). Transit Post and Community Living Facility are two flows inside the Outside Household configuration, not separate strategies.</td></tr><tr><td>Permissions</td><td>In <code>ACCESSCONTROL-ROLEACTIONS</code>, allow field roles to add and update sites and their campaign links.</td></tr><tr><td>Translations</td><td>Upload labels for the sheet (<code>hcm-admin-schemas</code>), the app (<code>hcm-outsidehousehold-&#x3C;campaign></code>), and the console (<code>GV_*</code>, <code>CAMPAIGN_DELIVERY_METHOD_*</code>, <code>HCM_DELIVERY_SETUP_*</code>, <code>HCM_DELIVERY_DATES_*</code>, <code>HCM_CLONE_*</code>).</td></tr></tbody></table>

**2. New settlements —&#x20;**_**needs configuration**_

<table><thead><tr><th width="137.83984375"></th><th></th></tr></thead><tbody><tr><td>Who can add</td><td>List the allowed roles in <code>HCM.ROLES_FOR_MISSED_PLACES</code>.</td></tr><tr><td>Form</td><td>Publish the <code>MISSEDPLACE</code> form configuration.</td></tr><tr><td>Translations</td><td>Upload <code>hcm-missedplace</code> and <code>hcm-missedplace-&#x3C;campaign></code> (the base module was previously <code>hcm-base-missedplace-polio</code>).</td></tr></tbody></table>

**3. Beneficiary IDs —&#x20;**_**partly configuration**_

<table><thead><tr><th width="100.1640625"></th><th></th></tr></thead><tbody><tr><td>Pool</td><td>Set <code>HCM.BENEFICIARY_ID_CONFIG</code>, and make sure every registering user has an ID allocation. A user with no allocation receives 0 IDs while the app still reports success.</td></tr><tr><td>Optional</td><td>Hiding the <strong>Skip</strong> button when no IDs are left, and edit mode for IDs, are switched on through MDMS.</td></tr><tr><td>Order</td><td><strong>Release the v2.2 app first.</strong> Older app versions crash when a pop-up button is hidden.</td></tr></tbody></table>

**4. Field app update —&#x20;**_**action required**_

<table><thead><tr><th width="154.16015625"></th><th></th></tr></thead><tbody><tr><td>Before updating</td><td>Ask all workers to sync pending records.</td></tr><tr><td>Database</td><td>The on-device database migrates from version 12 to 13 on first launch.</td></tr><tr><td>Home screen labels</td><td>Each home card label now carries the campaign type, e.g. <code>HOME_SYNC_DATA_LABEL_POLIO</code>. Upload these before rollout — missing ones show as raw codes.</td></tr><tr><td>Login screen</td><td>Upload <code>USERNAME_PLACEHOLDER</code> and <code>USERNAME_PLACEHOLDER_IS_REQUIRED</code> (renamed from <code>USER_ID_PLACEHOLDER</code>).</td></tr><tr><td>Name fields</td><td>Write field validation patterns as "allowed characters" lists, not "forbidden characters" lists — the latter wipes the field on the first keystroke. The DEMO environment's site-name patterns were fixed accordingly.</td></tr><tr><td>IMMUNISATION campaigns</td><td>Campaign types containing <code>IMMUNISATION</code> now behave like Polio on the home screen.</td></tr><tr><td>Packages</td><td>Update all eight app packages together (see Changed).</td></tr></tbody></table>

**5. Console app configuration —&#x20;**_**needs configuration**_

<table><thead><tr><th width="126.08984375"></th><th></th></tr></thead><tbody><tr><td>Masters</td><td><code>HCM-ADMIN-CONSOLE.FieldPropertiesPanelConfig</code> (panel settings, number limits, GPS timer) and <code>HCM-ADMIN-CONSOLE.FieldTypeMappingConfig</code> (including the multi-select type).</td></tr></tbody></table>

**6. Dashboard translations —&#x20;**_**check before upgrading**_

<table><thead><tr><th width="111.2890625"></th><th></th></tr></thead><tbody><tr><td>Change</td><td>The dashboard no longer loads the <code>rainmaker-hcm-dss</code> translation module. Confirm all dashboard labels exist under <code>hcm-dss</code>.</td></tr></tbody></table>

</details>

#### Changed

* Field worker app released as **version 2.2.0**, with eight updated packages: `digit_data_model` 1.5.2, `digit_crud_bloc` 0.1.2, `digit_data_converter` 0.0.5, `digit_forms_engine` 0.1.3, `digit_flow_builder` 0.2.3, `digit_ui_components` 0.3.3, `survey_form` 1.0.6, `transit_post` 1.0.3
* Separate CLF and Transit Post home cards replaced by one **Outside Household Vaccination** card
* Delivery strategies are now saved on **every** campaign save, so a later step can no longer erase them
* Delivery strategies are cleared automatically if the campaign type is changed after a draft is saved
* Campaign type `IMMUNISATION` is now treated the same as Polio in the field app
* Primary field added to selected backend service tables
* Shared backend libraries `hcm-common-model` and `hcm-common-library` upgraded
* Web console component libraries upgraded (for example `digit-ui-components` dev-66 → dev-78, `digit-ui-health-css` 1.0.55 → 1.0.65)
* Platform-wide security fixes applied

#### Fixes

<table><thead><tr><th width="70.47265625">#</th><th width="177.76953125">Area</th><th>Fix</th></tr></thead><tbody><tr><td>1</td><td>Campaign drafts</td><td>Campaigns drafted while the user's language changes no longer fail</td></tr><tr><td>2</td><td>Microplan sheet</td><td>Dropdowns show values in the user's language; upload errors now show a readable message instead of a code</td></tr><tr><td>3</td><td>Beneficiary IDs</td><td>An already-used ID can no longer be given to a second person</td></tr><tr><td>4</td><td>Beneficiary IDs</td><td>IDs used on the phone but not yet synced stay reserved when IDs are downloaded again</td></tr><tr><td>5</td><td>Beneficiary IDs</td><td>Skipping the ID step no longer saves a temporary device ID</td></tr><tr><td>6</td><td>Attendance</td><td>Workers enrolled after the marking date no longer appear on that day's register</td></tr><tr><td>7</td><td>New settlements</td><td>Selecting a just-added settlement no longer crashes the next screen</td></tr><tr><td>8</td><td>Boundary selection</td><td>Swapping one boundary for another is now detected correctly; the level list is kept when the lowest level is unknown</td></tr><tr><td>9</td><td>Delivery setup</td><td>The delivery end date can no longer be set before the start date by typing it in</td></tr><tr><td>10</td><td>Multi-round campaigns</td><td>The Mobile App step is no longer locked waiting for a delivery step that multi-round campaigns never see</td></tr><tr><td>11</td><td>Resource card</td><td>Products show again for campaigns that do not use delivery strategies</td></tr><tr><td>12</td><td>Local languages</td><td>Labels typed in Malayalam, Sinhala or Bengali are no longer corrupted on save</td></tr><tr><td>13</td><td>Campaign copy</td><td>Create Campaign is disabled while copied dates are invalid, instead of failing after the click</td></tr><tr><td>14</td><td>Upload validation</td><td>The screen no longer freezes when the server reports a particular kind of upload error</td></tr><tr><td>15</td><td>Payments</td><td>Boundary selection is stored correctly and no longer saved on every screen refresh</td></tr><tr><td>16</td><td>HRMS</td><td>Fields in the deactivate-employee pop-up now line up correctly</td></tr><tr><td>17</td><td>Dashboard</td><td>Rounded bar corners now appear on the correct segment in percentage charts</td></tr><tr><td>18</td><td>Other</td><td>Mobile number prefix, update-dates, Polio download template and app-configuration caching fixes</td></tr></tbody></table>

## Related Documents

<table><thead><tr><th width="387.5703125">Technical Documents</th><th>Functional Documents</th></tr></thead><tbody><tr><td><a href="migration-guide.md">Migration Guide</a></td><td><a href="../access/public-health-product-suite/health-campaign-management-hcm/outside-household/">Outside Household User Manual</a></td></tr><tr><td><a href="service-build-updates.md">Service Build Updates</a></td><td><a href="../community/hcm-declarative-statements-and-faqs.md">HCM Declarative Statements &#x26; FAQs</a></td></tr><tr><td><a href="../design/architecture/low-level-design/registries/facility/outside-household-design.md">Outside Household Design </a></td><td></td></tr></tbody></table>
