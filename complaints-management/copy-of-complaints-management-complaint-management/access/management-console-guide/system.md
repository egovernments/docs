# System

## Overview

The System section groups the technical screens that keep CMS running: roles, workflow definitions and history, master data schemas, geographic boundaries and analytics. They are usually maintained by system administrators or implementation teams.

<table><thead><tr><th width="189.87890625">Item</th><th>What it does</th></tr></thead><tbody><tr><td>Access Roles</td><td>Every role and what it is. Admins can now create and edit roles</td></tr><tr><td>Workflows</td><td>How a complaint moves through its lifecycle, who can act at each step, and a notifications check. View-only</td></tr><tr><td>Processes</td><td>History of every workflow action taken on real complaints. View-only</td></tr><tr><td>MDMS Schemas</td><td>The structure behind each type of master data. View-only</td></tr><tr><td>Boundaries</td><td>The actual areas (wards, localities) with a map. You can now create boundaries here</td></tr><tr><td>Analytics Providers</td><td>Where the citizen and employee apps send usage analytics. Off by default</td></tr></tbody></table>

## Steps

### Access Roles

<div align="left"><img src="../../.gitbook/assets/Access Roles" alt="Access Roles" height="310" width="600"></div>

1. Open Access Roles to see every role (GRO, CSR, PGR\_LME, etc.) with its Name and Description.
2. Click a row for the full details.
3. Use it before interpreting role codes you meet in Workflows, Employees or Users.

Example: You see DGRO as a permitted role on a workflow action. Search DGRO here and find it is the "Department GRO", the department grievance routing officer.

Admins with master-data rights can create a role or edit its name and description. A new role does nothing until it is used in a workflow and given to employees.

### Workflows

See exactly how a complaint moves from filing to resolution: its states, the actions at each step, who may trigger them and which notifications fire.

<div align="left"><img src="../../.gitbook/assets/Business Services (workflows). The demo workspace lists none; on a full account you will see PGR here" alt="Business Services (workflows). The demo workspace lists none; on a full account you will see PGR here" height="310" width="600"></div>

Business Services (workflows). The demo workspace lists none; on a full account you will see PGR here

1. Open Workflows and click the business service (e.g. PGR).
2. Check the Details panel for its default SLA.
3. Scroll to the State Machine: for each state, whether it's a start or end state, every action, where it leads and which roles may take it.
4. Under Notification Configuration, click Validate notifications to check for actions with no notification, or rules pointing at missing templates or roles. Click Show details for specifics.

This screen is view-only. It shows "Not configured" when the account has no notification events.

### Processes

The audit trail of every workflow action that actually happened. Where Workflows defines the rules, Processes shows what occurred. Columns: Business ID (click to open the complaint), Action, State, Created. Open a row to see the comment, assignees and audit details. View-only.

### MDMS Schemas

<div align="left"><img src="../../.gitbook/assets/MDMS Schemas" alt="MDMS Schemas" height="310" width="600"></div>

<table><thead><tr><th width="198.05859375">Column</th><th>Description</th></tr></thead><tbody><tr><td>Code</td><td>Unique identifier for the schema</td></tr><tr><td>Tenant</td><td>The tenant the schema belongs to</td></tr><tr><td>Description</td><td>Description of the schema</td></tr><tr><td>Active</td><td>Whether the schema is active</td></tr></tbody></table>

Open a schema to see its definition. View-only.

### Boundaries

This screen shows the actual geographic areas configured, not just the hierarchy levels: for example Bomet (County) under 'ke', then BOMET CENTRAL as a SubCounty, and so on. A Boundary map at the top draws the areas that have map shapes; use Hide map to collapse it.

<div align="left"><img src="../../.gitbook/assets/Boundaries, with the boundary map" alt="Boundaries, with the boundary map" height="310" width="600"></div>

#### Add a boundary

New. You can now create boundaries here:

1. Click Create and enter the boundary Code.
2. Choose the Hierarchy and the Boundary Type (one of that hierarchy's levels).
3. Choose the Parent Boundary it sits in (not needed for the top level).
4. Click Create.

A boundary's code and type can't be changed after it is created.

### Analytics Providers

Choose where the citizen app, employee app and console send usage analytics, such as page views and front-end errors. Nothing is sent until a destination is switched on. The top of the screen states exactly what the apps will run.

<img src="../../.gitbook/assets/Analytics Providers no destinations, so analytics is off" alt="Analytics Providers: no destinations, so analytics is off" height="310" width="600">

Analytics Providers: no destinations, so analytics is off

#### Add a destination

1. Click Add destination.
2. Enter a Code and choose the Provider: Matomo, GA4, PostHog, Sentry or Custom.
3. Fill in that provider's details, e.g. Matomo site ID and script URL, GA4 measurement ID, PostHog project key or Sentry DSN.
4. Under behaviour, choose which surfaces it applies to (citizen, employee, console), the sample rate, and options such as tracking tagged clicks or reporting front-end errors.
5. Save, then click Switch on when you're ready.

Cloud destinations (GA4, PostHog, Sentry, Custom) can only be switched on after you tick the data-residency acknowledgement, because data leaves your servers. Script addresses must be on your operator's allowlist. Only SUPERUSER or MDMS\_ADMIN can see this menu item and save; settings inherited from the state are copied, never deleted, when you edit them.
