# People

## Overview

This section covers everyone connected to the system: who's an employee and what they do, how they report to each other, and who has a login.

<table><thead><tr><th width="149.25">Item</th><th>What it does</th></tr></thead><tbody><tr><td>Employees</td><td>Your staff/emplyee roster (HRMS): details, roles, assignments and jurisdictions</td></tr><tr><td>Org Chart</td><td>A read-only chart of who reports to whom, built from employees' assignments</td></tr><tr><td>Users</td><td>Login accounts: citizens and employees</td></tr></tbody></table>

#### Employees

<div align="left"><img src="../../.gitbook/assets/Employees (names and phone numbers blurred)" alt="Employees (names and phone numbers blurred)" height="310" width="600"></div>

<table><thead><tr><th width="203.28515625">Column</th><th>Description</th></tr></thead><tbody><tr><td>Employee Code</td><td>Unique ID for the employee</td></tr><tr><td>Name</td><td>Full name</td></tr><tr><td>Mobile</td><td>Registered mobile number</td></tr><tr><td>Status</td><td>Employment status (Employed, Inactive, Retired)</td></tr><tr><td>Department</td><td>Department of their current assignment</td></tr><tr><td>Designation</td><td>Job title of their current assignment</td></tr><tr><td>Active</td><td>Whether the record is currently active</td></tr></tbody></table>

## Steps

### Create an employee

Email is required because it is the employee's sign-in, and there is no password field. The employee receives an invitation and sets their own password.

<div align="left"><img src="../../.gitbook/assets/Create Employee tenant and employee info" alt="Create Employee: tenant and employee info" height="310" width="600"></div>

<table><thead><tr><th width="161.95703125">Field</th><th width="172.68359375">Mandatory</th><th>Notes</th></tr></thead><tbody><tr><td>Tenant</td><td>Mandatory (fixed)</td><td>Your workspace; employees are invited to it</td></tr><tr><td>Name</td><td>Mandatory</td><td>Full name</td></tr><tr><td>Employee Code</td><td>Mandatory</td><td>Fills in from the name; can't be changed later</td></tr><tr><td>Mobile Number</td><td>Mandatory</td><td>Must match your country's mobile number rule</td></tr><tr><td>Email</td><td>Mandatory</td><td>Their sign-in username. Can't be changed here later (use Account menu → Members)</td></tr><tr><td>Date of Birth</td><td>Optional</td><td>Must be in the past</td></tr><tr><td>Gender</td><td>Optional</td><td>Defaults to Male</td></tr><tr><td>Date of Appointment</td><td>Optional</td><td>If set, assignments can't start before it</td></tr><tr><td>Employee Status</td><td>Optional</td><td>Employed (default), Inactive, Retired</td></tr><tr><td>Employee Type</td><td>Optional</td><td>Permanent (default), Temporary, Contract, Deputation</td></tr><tr><td>Roles</td><td>Optional</td><td>What the employee can do in CMS. GRO, DGRO, PGR_LME and CSR are typical</td></tr></tbody></table>

<div align="left"><img src="../../.gitbook/assets/Create Employee roles, assignments and jurisdictions" alt="Create Employee: roles, assignments and jurisdictions" height="310" width="600"></div>

### Add Assignments

Click Add assignment and choose the Department and Designation, with From and To dates. Set Reporting To to the employee's manager: this now drives both the Org Chart and escalation, since an overdue complaint escalates to the assignee's manager. At least one assignment must be marked Current; a past assignment needs a To date.

### Add Jurisdictions

Click Add jurisdiction, pick the hierarchy, then drill down level by level to the area the employee covers. Add more to cover several areas.

Click Create. To send or resend the invitation, use Account menu → Members → Reinvite.

### Deactivate an employee

Edit the employee, set them inactive and choose a Reason for deactivation. It is kept in their history.

### Add many employees

Use Bulk import. The template lists your departments, designations, roles and boundaries for reference. After importing, download the invitations CSV to see who was invited.

### Org Chart

A read-only chart of reporting lines, built from each employee's current Reporting To. Click a person to open their record.

<table><thead><tr><th width="145.140625">Figure</th><th>Meaning</th></tr></thead><tbody><tr><td>Total</td><td>Employees shown</td></tr><tr><td>With mgr</td><td>Employees who have a manager set</td></tr><tr><td>Orphans</td><td>Employees with no reporting relationship, listed on the right</td></tr><tr><td>Unresolved</td><td>Managers set on a record who can't be found</td></tr><tr><td>Cycles</td><td>Reporting loops (A reports to B, B reports to A) that need fixing</td></tr></tbody></table>

If most people show as orphans, escalation has nowhere to go: set Reporting To on their assignments.

### Users

Every login account. Use the Type filter to show Citizen or Employee accounts. Columns: Username, Name, Mobile, Type, Active, Roles.

Create a citizen account: enter the Name and Mobile Number (which becomes their username), and optionally email and gender. Employee logins are created from Employees, not here.

<div align="left"><img src="../../.gitbook/assets/Create User" alt="Create User" height="310" width="600"></div>
