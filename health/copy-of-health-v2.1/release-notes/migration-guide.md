---
description: Steps to migrate from HCM v2.1 to v2.2
---

# Migration Guide

## HCM Upgrade Guide

{% stepper %}
{% step %}
### Latest Health Campaign Configurations

* Open the health-campaign-config repository.
* Check out the DEMO branch.
* latest HCM-v2.2 release configs changes\
  🔗 [HCM v2.2 Config Changes](https://github.com/egovernments/health-campaign-config/tree/DEMO)
{% endstep %}

{% step %}
### Latest DevOps Changes

* Go to the health-campaign-devops repository.
* Check out the release-github-actions branch.
* latest HCM-v2.1 release devops changes

🔗[HCM-v2.2 release devops changes](https://github.com/egovernments/health-campaign-devops/tree/release-githubactions-azure)
{% endstep %}

{% step %}
### Update Seed Data & Localisation

* **Seed Data Update**
  * Use the updated seed data dump provided here:\
    🔗[ Seed Data File](../deploy/installation/setup-project-data.md#load-project-data)
  * Import this dump into the environment. This will **replace/upgrade the existing seed data** with the updated version needed for HCM v2.1.
  * No manual picking of changes from the document is required.
* **Localization Update**
  * The reference document lists the updated translations/localization changes:\
    🔗 [Reference Document](../deploy/installation/setup-project-data.md#load-localisation)
  * Use the finalized localization files (JSON/CSV) that are shared along with the migration package. These files should be applied directly to update the localization.
{% endstep %}

{% step %}
### Latest Project Builds

all the latest build for HCM-v2.0 release&#x20;

🔗 [HCM-v2.2 latest builds](https://github.com/egovernments/health-campaign-devops/blob/release-githubactions-azure/config-as-code/product-release-charts/Health/dependancy_chart-health-demo-v2.2.yaml)
{% endstep %}
{% endstepper %}

## APK Upgrade Guide

Below are the steps to upgrade from v2.1 → v2.2.

{% stepper %}
{% step %}
### Upgrade app version

The app version has been bumped: version: 2.1.  →   version: 2.2
{% endstep %}

{% step %}
### How to Apply These Updates

#### Step 1 — Update dependencies

Run:

```
flutter pub upgrade
```

{% hint style="info" %}
👉 This updates all packages to the latest versions that match your [pubspec.yam](https://github.com/egovernments/health-campaign-field-worker-app/blob/master/apps/health_campaign_field_worker_app/pubspec.yaml)l.
{% endhint %}

#### Step 2 — Clean project (to avoid old cached versions)

```
flutter clean

flutter pub get
```

#### Step 3 — Verify updates

Run:

```
flutter pub outdated
```
{% endstep %}

{% step %}
### Upgrade Steps

#### Step 1 — MDMS configurations <a href="#step-1-mdms-configurations" id="step-1-mdms-configurations"></a>

* Publish `OUTSIDEHOUSEHOLD.<campaign>` and `MISSEDPLACE` in `HCM-ADMIN-CONSOLE.FormConfig` for each Polio-style campaign.
* Add the allowed roles to `HCM.ROLES_FOR_MISSED_PLACES`.
* On DEMO, apply `base_updated.json`: the transit post and outside household place name patterns become allow-lists (§4.5).

#### Step 2 — Seed data & localization <a href="#step-2-seed-data-localization" id="step-2-seed-data-localization"></a>

* Import `hcm-outsidehousehold-<campaign>`, `hcm-missedplace-<campaign>` and `hcm-missedplace` for each locale.
* Make sure registering users have beneficiary ID allocations in beneficiary-idgen.

#### Step 3 — Packages <a href="#step-3-packages" id="step-3-packages"></a>

Point apps at the pub.dev versions in §9, taken together (§4.6). The HCM app resolves them from the repo through `pubspec_overrides.yaml`.

### &#x20;Package Reference <a href="#id-8-package-reference" id="id-8-package-reference"></a>

All eight packages are live on pub.dev. Each package's CHANGELOG carries the full list.

<table><thead><tr><th width="199.90234375">Package</th><th width="93.7421875">Version</th><th>Main changes for 2.2</th></tr></thead><tbody><tr><td><code>digit_data_model</code></td><td>1.5.2</td><td>Sites stored as facilities; <strong>local DB schema 12 → 13</strong> (new facility and project-facility columns, migrated on app update); new-settlement boundary handling; boundary order by level</td></tr><tr><td><code>digit_crud_bloc</code></td><td>0.1.2</td><td>Nearby search fix (radius in degrees); <code>withinOrUnlocated</code> filter; nearest-first <code>__distance</code> sort</td></tr><tr><td><code>digit_data_converter</code></td><td>0.0.5</td><td><code>__default:</code> directive for fallback values</td></tr><tr><td><code>digit_forms_engine</code></td><td>0.1.3</td><td>Location capture popup and GPS warm-up; <code>notIn</code> unique-name validation; summary-page fixes</td></tr><tr><td><code>digit_flow_builder</code></td><td>0.2.3</td><td>Outside household widgets and configs, delivery-method scoping, new-settlement names; 0.2.3 adds the popup and transformer fixes</td></tr><tr><td><code>digit_ui_components</code></td><td>0.3.3</td><td><code>NaturePeople</code> icon for the outside household place card</td></tr><tr><td><code>survey_form</code></td><td>1.0.6</td><td>New settlement shows its own name</td></tr><tr><td><code>transit_post</code></td><td>1.0.3</td><td>User-action search applies action, project and boundary filters</td></tr></tbody></table>

`digit_flow_builder` 0.2.3 requires `digit_data_model` ^1.5.2 and the other new versions; apps on the old versions must update together.

Two packages changed after these versions were published on 6 Nov: `digit_forms_engine` (header tag, location capture text) and `digit_flow_builder` (no-result illustration size). Publish new versions of both before the release build, or those changes stay only in the in-repo build.

### MDMS & Config Reference <a href="#id-9-mdms-config-reference" id="id-9-mdms-config-reference"></a>

The app reads these features from MDMS, so each environment needs its config before workers use them.

* **Outside household:** the project's `OUTSIDEHOUSEHOLD` FormConfig (transit and CLF flows); the `hcm-outsidehousehold-<project>` localisation module.
* **New settlements:** the missed-place FormConfig, and `HCM.ROLES_FOR_MISSED_PLACES` listing the roles that may add one.
* **Beneficiary IDs:** RC-05 (hide **Skip** when no IDs) and RC-14 (edit mode) need MDMS config. Release the 2.2 app first: older builds crash when a popup button is hidden.
* **Name patterns:** the transit post and outside household place name fields on DEMO used `^(?!\+)[^!@#$%^*;<>?|\\~{}\[\]"=\r\n\t]+$`, which wiped the name on the first keystroke. Use the allow-list pattern `^(?![+])[a-zA-Z0-9 ,.'()/&_:+-]+$` instead (`base_updated.json`). QA, UAT and DEV were not affected.
* **Pattern rule for config authors:** the app's input filter mishandles negated character classes (`[^…]`). Write `pattern` validations as allow-lists.
* **Missed-place localisation:** the base module is now `hcm-missedplace` (was `hcm-base-missedplace-polio`), alongside `hcm-missedplace-<campaign>`.
* **Home card labels:** upload `<code>_<PROJECTTYPE>` for every home card a project shows, for example `HOME_POLIO_REGISTRATION_LABEL_POLIO`, `HOME_OUTSIDE_HOUSEHOLD_VACCINATION_LABEL_POLIO` and `HOME_SYNC_DATA_LABEL_POLIO`, in the same module as the base code (§4.7).
* **Login:** upload `USERNAME_PLACEHOLDER` and `USERNAME_PLACEHOLDER_IS_REQUIRED` (§4.8).
{% endstep %}
{% endstepper %}
