# Complaint Management

## Overview

This section covers everything related to how complaints are categorised, actually filed, and displayed in the tenant's configured language(s). It has four sub-sections: Complaint Hierarchies, Complaint Types, Complaints, and Localisation.

<table><thead><tr><th width="188.5390625">Item</th><th>What it does</th></tr></thead><tbody><tr><td><a href="complaint-management.md#complaint-hierarchies">Complaint Hierarchies</a></td><td><p>Manages the multi-level category structure under which complaint types are organised — e.g. Authority Type → Main Category → Sector → Sub-Type. </p><p>This is the same hierarchy structure configured via Onboarding Phase 3 (Step 3.3)</p></td></tr><tr><td><a href="complaint-management.md#complaint-types">Complaint Types</a></td><td>The individual, lowest-level complaint categories a citizen actually selects when filing a complaint (e.g. "Garbage not collected," "Streetlight not working") — each one sits at the bottom of a branch in the Complaint Hierarchy above, and is tied to a responsible department and an SLA (resolution time in hours).</td></tr><tr><td><a href="complaint-management.md#complaints">Complaints</a></td><td>The actual complaint registry - every complaint filed on the tenant, whether submitted by a citizen through the Citizen Portal or logged on their behalf by a CSR-role employee.</td></tr><tr><td><a href="complaint-management.md#localisation">Localisation</a></td><td>Every translated UI string shown across the citizen and employee apps for this tenant - labels, form fields, error messages is shown and configured here.</td></tr></tbody></table>

## Manage Complaint

### Complaint Hierarchies

This page defines how your complaint catalogue is organised, meaning how many levels of category sit above an individual complaint type, and what each level is called.

When you open this section, first you see a high-level overview of the Complaint hierarchy configured, which includes  the following:&#x20;

<table><thead><tr><th width="148.8359375">Item</th><th>Description</th></tr></thead><tbody><tr><td>Hierarchy Type</td><td>Unique identifier for the defined hierarchy<br>Eg: PGR</td></tr><tr><td>Levels</td><td>The number of levels in the hierarchy</td></tr><tr><td>Total Nodes</td><td>Example:2600</td></tr><tr><td>Leaf complaint types</td><td><p>Lowest level of entries in the complaint hierarchy.<br>This named category is what citizens use to mark their complaints against (Complaint sub-type)</p><p>Eg: 819</p></td></tr></tbody></table>

<div align="left"><img src="../../.gitbook/assets/unknown (154).png" alt="" height="339" width="624"></div>

### Complaint Types

This section maps the different complaint types and sub-types to the Department accountable for resolution of that complaint, the SLA window and the status of the complaint type itself (whether it is still active/valid or not).

<div align="left"><img src="../../.gitbook/assets/unknown (155).png" alt="" height="335" width="624"></div>

### Complaints

The record of every complaint filed in this tenant. Where the other pages configure the system, this one shows what the system has produced.

Use it to look up a specific complaint, to check what is happening across a department or ward, and to audit whether the configuration you set up is working in practice.

### Localisation

This sub-section allows you to set up support for multiple languages.

<table><thead><tr><th width="122.99609375">Column</th><th>What it shows</th></tr></thead><tbody><tr><td>Code</td><td>The primary identifier the system looks up whenever it needs to display a label.</td></tr><tr><td>Module</td><td>Which part of the system the code belongs to, such as rainmaker-common or rainmaker-pgr.</td></tr><tr><td>English (en_IN)</td><td><p>The message in that language. Example: English, Français, Português.</p><p>One column per language. This is the mapping created to have the same text in English, Hindi, Portuguese, etc.</p></td></tr><tr><td>Default</td><td>The fallback text used when a user's language has no entry for that code.</td></tr></tbody></table>

<div align="left"><img src="../../.gitbook/assets/unknown (156).png" alt="" height="341" width="624"></div>

To create a new string for localisation, click on **Create**.&#x20;

<div align="left"><img src="../../.gitbook/assets/unknown (157).png" alt="" height="395" width="624"></div>

And set up the code (the unique key) for the string that you want translated, the Message itself, which is what the string is, the module it is a part of and the Locale, which is the current language that you have entered the message in. After clicking **Create**, this entry will be created in the **Localisation Messages** table.

Now, search for your newly created localisation code, go to the language you want to add a translation for and click on **Edit**. Enter the translated text and click on the appropriate button to confirm or cancel.&#x20;

<div align="left"><img src="../../.gitbook/assets/unknown (158).png" alt="" height="220" width="506"></div>
