---
description: Approve attendance registers
---

# Proximity Supervisor

## Overview

Reviews attendance registers at the end of each billing period and approves them to trigger payment. Can also add, remap, and disable workers during the campaign.

At the end of each billing period, the Proximity Supervisor receives the attendance registers mapped to them. They review worker performance and attendance days, make any corrections, and approve the register. This approved register is what the Bill Generator uses to create a payment bill.

## Steps

{% stepper %}
{% step %}
### Log in to HCM Console

Use your Proximity Supervisor credentials (UAT: Nd-psup-1, eGov@123). Navigate to Attendance, then Attendance Registers.
{% endstep %}

{% step %}
### Find the register pending approval

Registers that are ready for approval will show as Pending. Click on a register to open it.
{% endstep %}

{% step %}
### Review the register summary

At the top of the register, you will see the boundary, the Attendance Officer, total attendees, event duration, attendance duration, and the current status. Below this is the worker list with their role, Performance (number of registrations or interventions), and No. of Days Worked.
{% endstep %}

{% step %}
### Edit days worked if needed

Click the plus or minus buttons next to each worker's No. of Days Worked to adjust. You can also click on a worker's name to view their full details, including User ID, phone number, Team Code, and payment information.
{% endstep %}

{% step %}
### Save changes

Once all edits are done, click Save Changes. The register status updates.
{% endstep %}

{% step %}
### Approve the register

Click Approve. Add an optional comment. Once approved, the register status changes to Approved and becomes available to the Bill Generator.
{% endstep %}
{% endstepper %}

Figure 6: The Proximity Supervisor's attendance edit screen. Use the plus and minus controls to adjust the No. of Days Worked for each worker. The status shown here is Approved.

{% hint style="info" %}
**Tip:** The Performance column shows registrations and interventions. This is a rough confidence check, not a strict pass or fail. A few fluctuations are expected.

If you need to add or remap a worker during the campaign, use the Edit Register option to add individual users or upload an updated user list via Excel.
{% endhint %}

