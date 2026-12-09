# Departments

## Overview

These are the departments that exist in your organisation or entity. Examples: “Water and Sanitation Department”, “Electricity Department”, etc.  In this step, you also add designations, which are the job titles your staff hold. Example: Ward Officer.

{% hint style="info" %}
**Remember:** You need at least one department and at least one designation to continue. Every employee you add later must belong to a department and hold a designation.
{% endhint %}

<div align="left"><img src="../../.gitbook/assets/unknown (188).png" alt="" height="391" width="624"></div>

## Steps

### Step 1. Add departments one at a time

1. Select Create manually (or Add department if you already have some).
2. Type the Department name. Example: Roads and Infrastructure.
3. A Department code is suggested from the name. Example: ROADS\_AND\_INFRASTRUCTURE. You can change it. This is used by the system to identify these departments.
4. Select Add department.

<div align="left"><img src="../../.gitbook/assets/unknown (189).png" alt="" height="391" width="624"></div>

### Step 2. Add designations (job titles)

1. Under Designations, select Add designation.
2. Type the Designation name. Example: Ward Officer, and check the suggested code. The code is used by the system to identify these designations.
3. Optional: tick the departments where this designation is used.
4. Select Add designation.
5. After adding the designation, we map it to all the departments that may hold employees with this designation.

<table><thead><tr><th width="135.14453125">Field</th><th>Note</th></tr></thead><tbody><tr><td>Name</td><td>Required. Under 100 characters.</td></tr><tr><td>Code</td><td>Required. Capital letters, numbers and underscores (_) only, for example WARD_OFFICER. Must not already be used. Cannot be changed once saved.</td></tr></tbody></table>

<div align="left"><img src="../../.gitbook/assets/unknown (190).png" alt="" height="391" width="624"></div>

### Step 3. Add many at once (bulk upload)

1. Select Bulk upload, then Download template.
2. The file has two sheets: Department and Designation. Fill in one row for each.
3. Select Choose a file and pick your filled-in file.
4. Check the summary. Example: "3 departments and 5 designations", and any problems listed by row.
5. Select Bring them in.

<table><thead><tr><th width="147.1875">Sheet</th><th width="334.95703125">Columns</th><th>Example</th></tr></thead><tbody><tr><td>Department</td><td>code, name, active</td><td>WORKS, Public Works, true</td></tr><tr><td>Designation</td><td>code, name, description, department, active</td><td>INSPECTOR, Inspector, Senior Inspector, WORKS, true</td></tr></tbody></table>

{% hint style="info" %}
**Tip:** Use capital letters, numbers and underscores in codes, as you would when adding manually.

In the Designation sheet, the department column takes department codes. Separate several with commas. Example: ENV, WORKS.

Rows with active set to false are not imported. Codes you already have are skipped, so uploading the same file twice is safe.
{% endhint %}

<div align="left"><img src="../../.gitbook/assets/unknown (191).png" alt="" height="391" width="624"></div>

### Step 4. Edit or remove

* Select a row to edit its name. The code cannot be changed.
* Select Remove to stop using a department or designation.

{% hint style="info" %}
**Important:** Removing a department that has employees or complaint types linked to it can stop complaints from reaching anyone. Move those complaints first.
{% endhint %}
