# Complaint Management

## Overview

This section covers how complaints are categorised, filed, escalated and displayed in your languages. It has five items:

<table><thead><tr><th width="200.45703125">Item</th><th>What it does</th></tr></thead><tbody><tr><td>Complaint Hierarchies</td><td>The multi-level category structure complaint categories sit under, e.g. Complaint Type → Sub-Type</td></tr><tr><td>Complaint Categories</td><td>The lowest-level categories a citizen picks when filing (e.g. "Pothole detected"), each tied to a department and an SLA. Formerly "Complaint Types"</td></tr><tr><td>Complaints</td><td>Every complaint filed on the account; you can also file and update complaints here</td></tr><tr><td>CMS Escalation Policy</td><td>When and how far overdue complaints are automatically escalated</td></tr><tr><td>Localisation</td><td>Every translated label shown in the citizen and employee apps</td></tr></tbody></table>

### Complaint Hierarchies

This defines how your complaint catalogue is organised: how many levels of category sit above an individual complaint category, and what each level is called.

<div align="left"><img src="../../.gitbook/assets/Complaint Hierarchies" alt="Complaint Hierarchies" height="310" width="600"></div>

<table><thead><tr><th width="220.09765625">Item</th><th>Description</th></tr></thead><tbody><tr><td>Hierarchy Type</td><td>Identifier for the hierarchy, e.g. CMS. One per tenant</td></tr><tr><td>Levels</td><td>The levels from top to bottom, with the leaf marked, e.g. COMPLAINT_TYPE → SUB_TYPE (leaf)</td></tr><tr><td>Total nodes (on opening)</td><td>Number of entries across all levels</td></tr><tr><td>Complaint subcategories (on opening)</td><td>Number of leaf entries: the categories citizens actually file against</td></tr></tbody></table>

Open the hierarchy to see the Full Hierarchy tree. To create one, add the levels with their parents and tick is leaf on exactly one level. Older accounts still on the two-level complaint-type list will see Migrate from 2-level: it's one-way, so read its checklist first.

### Complaint Categories

Each row maps a complaint category/type to the department accountable for resolving it, the SLA in hours and its status.

<div align="left"><img src="../../.gitbook/assets/Complaint Categories" alt="Complaint Categories" height="310" width="600"></div>

## Steps

#### Add a complaint category

1. Go to Complaint Management → Complaint Categories and click Create.
2. Optionally enter the Parent (group code) it sits under, e.g. ProblemOnTheRoad.
3. Choose the Department responsible, e.g. Roads.
4. Enter the SLA (hours): 1 to 8760, e.g. 72 for three days.
5. Enter the Complaint Subcategory, the name citizens see, e.g. Pothole detected. The Service Code fills in from it.
6. Click Create. The category is active straight away, and its display name is added to Localisation for each of your languages.

<div align="left"><img src="../../.gitbook/assets/Create Complaint Category" alt="Create Complaint Category" height="310" width="600"></div>

#### Create Complaint Category

You can change a category's name and SLA directly in the list. Open it and click Edit to change the parent, department or keywords, or to switch it off with Active. The Service Code can't be changed. The details page also shows Recent Complaints in that category.

### Record Complaints

The record of every complaint filed on this account. Use it to look up a complaint, check what's happening across a department, or confirm your configuration works in practice.

<div align="left"><img src="../../.gitbook/assets/Complaints, with Status and Department filters" alt="Complaints, with Status and Department filters" height="310" width="600"></div>

Filter by Status, Department, date range or Request ID. Columns: Request ID, Subcategory, Department, Description, Status, Citizen, Locality, Created. Open a complaint to see its Workflow Timeline.

#### File a complaint for a citizen

1. Click Create ("File Complaint").
2. Pick the Complaint Category, enter a Description (at least 10 characters) and choose the Locality. Landmark and Pincode are optional.
3. Enter the citizen's Mobile number (required) and, optionally, name and email.
4. Click Create.

#### Move a complaint along

Open the complaint and click Edit ("Update Complaint"). Choose a workflow Action, add an assignee for Assign or Reassign, a rating where asked, and a comment. The citizen's details are locked.

### CMS Escalation Policy

This screen decides when an overdue complaint is escalated automatically, and how many times. Escalation hands the complaint to the current assignee's manager (their Reporting To in Employees). A background check runs every 5 minutes.

<div align="left"><img src="../../.gitbook/assets/Escalation Parameters &#x26; Default Ladder" alt="Escalation Parameters &#x26; Default Ladder" height="310" width="600"></div>

<table><thead><tr><th width="196.66796875">Setting</th><th width="395.765625">What it does</th><th>Default</th></tr></thead><tbody><tr><td>Maximum Escalation Levels</td><td>How many times can a complaint move up the reporting line (0-5)? 0 turns escalation off</td><td>3</td></tr><tr><td>Automatic Escalation States</td><td>Which workflow states are checked for overdue complaints. Each needs an ESCALATE action in the workflow</td><td>PENDINGATLME</td></tr><tr><td>Level - Auto</td><td>Whether this level escalates automatically</td><td>On</td></tr><tr><td>Level - Cumulative SLA %</td><td>When the level fires, as a share of the category's SLA, counted from when the complaint was filed. Must increase level by level, up to 200%</td><td>80%, 120%, 200%</td></tr><tr><td>Level - Absolute Fallback</td><td>A fixed time used when a category has no SLA</td><td>1h, 4h, 1d</td></tr></tbody></table>

Example: for a category with a 10-hour SLA and the default ladder, level 1 fires 8 hours after filing, level 2 at 12 hours and level 3 at 20 hours. Reopening a complaint restarts the clock; reassigning it doesn't. Escalating manually uses up one level straight away.

<div align="left"><img src="../../.gitbook/assets/Complaint-type Catalogue &#x26; Custom Overrides" alt="Complaint-type Catalogue &#x26; Custom Overrides" height="310" width="600"></div>

#### Change the policy

1. Adjust the levels and ladder at the top. Use Remove level to drop the last level.
2. To give some categories different timings, find them in Complaint-type Catalogue & Custom Overrides and click Set (or select several and apply a ladder to all). The Source column shows Default or Override.
3. Click Save policy, review the list of changes, then click Confirm and save.

Only MDMS\_ADMIN or SUPERUSER can save; others see the policy read-only. An invalid override blocks the save until fixed. A city can have its own policy that overrides the state's.

### Localisation

This section holds every label in every language your account supports, and lets you add or correct translations.

<div align="left"><img src="../../.gitbook/assets/Localization Messages" alt="Localisation Messages" height="310" width="600"></div>

<table><thead><tr><th width="225.62890625">Column</th><th>What it shows</th></tr></thead><tbody><tr><td>Code</td><td>The key the system looks up whenever it displays a label</td></tr><tr><td>Module</td><td>Which part of the system does the code belong to, e.g. rainmaker-common, rainmaker-pgr. Filter by module</td></tr><tr><td>One column per language</td><td>The text in that language, e.g. English (en_IN). Edit a cell directly in the list. Missing translations show "— missing —"</td></tr></tbody></table>

### Add a label

1. Click Create.
2. Enter the Code (the unique key), the Message, the Module it belongs to and the Locale (language) you are writing in.
3. Click Create.
4. To translate it, find the code in the list and edit the cell in the other language's column.

<div align="left"><img src="../../.gitbook/assets/Create Localization Message" alt="Create Localisation Message" height="310" width="600"></div>

#### Create Localisation Message

For many labels at once, use Export to download them (columns: code, module, locale, message), edit, and Bulk import. Imported values overwrite existing ones. Changes clear the server cache automatically, but users may need to refresh their browser.
