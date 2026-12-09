# Onboard Employees

## Overview

Employee onboarding is where you create the actual staff accounts who will use the departments, designations, and complaint types you've configured in the previous phases.

Phase 4 creates the actual staff login accounts, assigning each employee a department, designation, one or more roles, and the jurisdiction (geographic area) they're responsible for. This is the final onboarding phase; the people created here are who will actually work complaints day-to-day.

## Steps

{% stepper %}
{% step %}
### Start Phase 4

To begin, click on **Start Phase 4**, then **Download Template**.

<img src="../../.gitbook/assets/unknown (135).png" alt="" height="448" width="624">
{% endstep %}

{% step %}
### Add Employees

Fill in the details based on the template, upload your filled file. Each row is validated individually against your tenant's real, current departments, designations, roles, and boundaries.

<table><thead><tr><th width="206.74609375">Column</th><th>Notes</th></tr></thead><tbody><tr><td>employeeCode</td><td>Optiona- leave blank for auto-generation</td></tr><tr><td>name, mobileNumber, emailId</td><td>Basic contact details; mobile number is checked against the tenant's configured format</td></tr><tr><td>gender, dob</td><td>Date of birth format: YYYY-MM-DD</td></tr><tr><td>department, designation</td><td>Must match codes created in Phase 3 — comma-separate department codes if a designation spans more than one</td></tr><tr><td>roles</td><td>Must include EMPLOYEE at minimum; add GRO / PGR_LME / DGRO / CSR as appropriate</td></tr><tr><td>jurisdictions</td><td>Boundary code(s) or name(s) from Phase 2</td></tr><tr><td>dateOfAppointment</td><td>Employment start date</td></tr></tbody></table>

Rows with problems are flagged with a specific reason before you commit to creating anything.

<div align="left"><img src="../../.gitbook/assets/unknown (136).png" alt="" height="326" width="498"></div>

{% hint style="info" %}
**Note:** The above image is illustrative only and does not reflect live or actual data.
{% endhint %}

Click **Create \<N> Employees**. A confirmation dialogue appears, asking you to confirm before anything is actually created - this is your last checkpoint before accounts and credentials are generated.

After confirming, employees are created one at a time, not all at once - so if one row fails (e.g. a typo'd department code), the rest still go through instead of the entire batch being blocked.
{% endstep %}

{% step %}
### Download credentials

The completion screen shows exactly which employees were created successfully and which failed, with the specific reason for each failure.

A **Download Credentials CSV** button exports name, username, password, mobile number, department, and designation for everyone created.

{% hint style="info" %}
**Note:** Every created employee gets the same default password. Distribute credentials securely, and instruct each employee to change their password on first login.
{% endhint %}

If some rows failed, use **Re-upload Fixed File** to try again. This re-opens the file picker and sends you back through the Preview step

Once this is completed, click **Complete Setup** to finish. This takes you out of Phase 4 and into the final Onboarding Complete summary screen. This summarises everything created across all four phases and provides direct links to the Employee Login and Citizen Portal pages.

<div align="left"><img src="../../.gitbook/assets/unknown (137).png" alt="" height="573" width="610"></div>


{% endstep %}
{% endstepper %}
