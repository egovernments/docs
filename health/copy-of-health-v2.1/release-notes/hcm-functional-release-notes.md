# HCM Functional Release Notes

## Release Summary

Polio campaigns do not reach every child at home. Many children are vaccinated where they gather or pass through: at bus stations, border crossings and checkpoints, and at schools, markets and health posts. This release lets a polio campaign run vaccination at these locations end to end, from Console setup through to the field worker app, in line with the WHO standards that polio campaigns follow.

Campaign Managers can now choose Outside Household as a delivery strategy alongside House To House, configure the new Outside Household module for the mobile app, and load transit posts and outside household places through the microplan. In the field, vaccinators can search for an existing site, create a new one on the spot with its GPS location, and add a settlement that is missing from the boundary list, so newly found settlements are included in the campaign.

This release also adds campaign templates to the Console: 17 ready-made campaign setups across 6 campaign types, each based on a campaign that has run in the field. Campaign Managers can start from one instead of setting up a campaign from scratch.

### At a glance

<table><thead><tr><th width="169.9609375">Upgrade path</th><th>TO BE DONE</th></tr></thead><tbody><tr><td>New services</td><td>TO BE DONE</td></tr><tr><td>Major feature</td><td>Outside Household as a delivery strategy for polio campaigns, adding new settlements via APK. Campaign templates: 17 ready-made setups across 6 campaign types.</td></tr></tbody></table>

### What you need to do

Campaign Manager: select Outside Household in the delivery strategy, configure the Outside Household module, and fill in the Outside Household sheet of the microplan.

Field users: update to the latest APK and allow location access. No other setup is needed.

Campaign Manager (templates): to start from a template, select Create Campaign, then Start with a campaign template.

## Highlights

Vaccinate outside households at transit posts and outside household places.

Plan sites in advance through the microplan.

Create outside households in the field with GPS location.

Add missed villages found in the field and vaccinate there in the same visit.

Start from a template: 17 campaign templates across SMC, ITN, NTD, immunisation, co-delivery.

## New Features

#### 1. Outside Household as a delivery strategy

Under How are you planning to vaccinate?, Campaign Managers can choose House To House, Outside Household, or both.

Outside Household vaccinates children at designated places or transit posts, without visiting each household.

Each strategy has its own delivery conditions, such as age 0–59 months with nOPV2.

Impact: One campaign can combine door-to-door and outside-household vaccination.

<div align="left"><img src="../.gitbook/assets/Figure 1 Choosing the delivery strategy..png" alt="Figure 1: Choosing the delivery strategy." height="247" width="576"></div>

#### 2. Outside Household module via Mobile app modules

A new Outside Household module is available under Configure mobile app.

Field workers first choose Transit Post or Outside Household Place. Either can be switched off.

Each has a Search, Setup, Overview and vaccination flow, with editable headings and elements.

Impact: Countries can turn on outside household vaccination without a custom build.

<div align="left"><img src="../.gitbook/assets/Figure 2 Mobile app modules, including Outside Household..png" alt="Figure 2: Mobile app modules, including Outside Household." height="263" width="576"></div>

<div align="left"><img src="../.gitbook/assets/Figure 3 Configuring the Outside Household module..png" alt="Figure 3: Configuring the Outside Household module." height="260" width="576"></div>

#### 3. Vaccination sites in the microplan

The microplan template has a new Outside Household sheet listing every site against its boundary.

Each site has a Site Type, Category (such as School, Market or Bus station), Site Name and Site Status (Permanent or Temporary).

New user roles: Transit Post Vaccinator and Community Creator.

Permanent sites carry over to the next campaign’s microplan, so they don’t need to be re-entered. Temporary sites apply only to the current campaign.

Impact: All planned sites are on field devices from day one.

<div align="left"><img src="../.gitbook/assets/Figure 4 The Outside Household sheet in the microplan template..png" alt="Figure 4: The Outside Household sheet in the microplan template." height="132" width="576"></div>

#### 4. Finding and creating sites in the field

The app has a new Outside Household Vaccination module for vaccinating at a transit post or outside a household place.

Search sites, or filter by Proximity search, Type and Area.

If a site is missing, select Create Transit Post or Create Outside HH Place. Its GPS location is captured automatically.

Each site’s Overview shows today’s vaccinated children, split by female and male.

Impact: Every vaccination is linked to a named site with a GPS location.

<div align="left"><img src="../.gitbook/assets/Figure 5 Choosing a location type and searching for a transit post..png" alt="Figure 5: Choosing a location type and searching for a transit post." height="336" width="480"></div>

<div align="left"><img src="../.gitbook/assets/Figure 6 Filtering, creating a transit post, and its overview..png" alt="Figure 6: Filtering, creating a transit post, and its overview." height="336" width="480"></div>

<div align="left"><img src="../.gitbook/assets/Figure 7 Vaccinating at an outside household place..png" alt="Figure 7: Vaccinating at an outside household place." height="300" width="576"></div>

#### 5. Add Missed Village

Field workers can add a village missing from the boundary list via Add Missed Village.

The form captures the village name, type (Urban, Rural or Slum), how safe it is to visit, how to reach it, and the GPS location.

You can select the new village immediately, and create sites under it.

Impact: Settlements missed in microplanning join the campaign as soon as they are found.

<div align="left"><img src="../.gitbook/assets/Figure 8 Adding a missed village..png" alt="Figure 8: Adding a missed village." height="336" width="480"></div>

#### 6. Campaign templates in the Console

Campaign Managers can now start a campaign from a ready-made template instead of setting it up from scratch. 17 templates span 6 campaign types, each based on a campaign that has run in the field.

Under Create Campaign, select Start with a campaign template.

Search templates by name, or filter by Campaign Type and Disease.

Each template card shows what it is built for, its Duration and who it Reaches, for example, Children 3–59 months.

Select Use Template to start the campaign with the template’s setup, then change anything that differs for your campaign.&#x20;

<table><thead><tr><th width="196.5390625">Campaign type</th><th>Templates</th></tr></thead><tbody><tr><td>SMC (2)</td><td>DOT 1, DOT N</td></tr><tr><td>ITN (3)</td><td>Door to door, Fixed post, Door to door + fixed post</td></tr><tr><td>NTD (4)</td><td>Azithromycin, Schistosomiasis, Lymphatic filariasis, Zero dose</td></tr><tr><td>Immunisation (3)</td><td>Polio, Measles-Rubella, Measles-Rubella + Vitamin A</td></tr><tr><td>Co-delivery (4)</td><td>SMC + Vitamin A, SMC + Routine Immunisation, SMC + ORS and Zinc, Polio + Measles + River Blindness</td></tr><tr><td>Spray (1)</td><td>Indoor Residual Spraying</td></tr></tbody></table>

Impact: Campaigns start from a setup that has already worked in the field, so there is less to configure.

<div align="left"><img src="../.gitbook/assets/Figure 9 Campaign templates in the Console..png" alt="Figure 9: Campaign templates in the Console." height="460" width="576"></div>

### Changed

| Function                | Old version                     | This release                               |
| ----------------------- | ------------------------------- | ------------------------------------------ |
| Polio delivery strategy | House to house only             | House To House, Outside Household, or both |
| Microplan template      | No outside household sites      | New Outside Household sheet                |
| Sites in the field      | Not supported                   | Search, filter or create, with GPS         |
| Missing villages        | Could not be added in the field | Add Missed Village from the app            |
