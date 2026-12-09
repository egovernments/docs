# Custom Reports User Manual

## Overview

This manual explains how campaign reports are configured and consumed within the HCM platform. It covers two roles:

* Campaign Manager — configures which reports are generated for a campaign and how often they run.
* Program Manager / National Supervisor — accesses campaign-scoped reports directly from their dashboard and downloads them.

Once a Campaign Manager selects and configures reports during campaign setup, those reports automatically become available to Program Managers and National Supervisors for every campaign assigned to them, without any additional setup.

Report configuration is one of the final steps of campaign setup, alongside delivery strategy, mobile app setup, and supervisor checklists.

## Steps

{% stepper %}
{% step %}
### Open Configure Reports

From the campaign home page, locate the **Configure Reports** card.

Click **Configure Reports**.

<div align="left"><img src="../../../../.gitbook/assets/unknown (137).png" alt="Figure 1: Campaign setup checklist with the “Configure reports” step highlighted." height="276" width="600"></div>
{% endstep %}

{% step %}
### Select the reports to include

On the **Select the reports for the campaign** screen, review the list of available reports.

Check the box next to each report to include it. All reports are selected by default.

The heading above the list (example: _Available Reports (6 selected)_) updates to reflect your current selection.

Click **Next** to continue.

<div align="left"><img src="../../../../.gitbook/assets/unknown (138).png" alt="Figure 2: Report selection screen" height="274" width="600"></div>

Six report types are available. The available report types are:

<table><thead><tr><th width="179.9375">Report</th><th>Purpose</th></tr></thead><tbody><tr><td>Stock Report</td><td>Tracks stock transactions, movement, quantities, facilities, users, and transaction details.</td></tr><tr><td>Attendance Report</td><td>Tracks attendance records and field worker participation.</td></tr><tr><td>Beneficiary Visit List Report</td><td>Lists beneficiary visits recorded during the campaign.</td></tr><tr><td>Anomaly Report</td><td>Tracks anomalies generated across provinces and districts, along with associated users.</td></tr><tr><td>Registered Report</td><td>Tracks beneficiaries and households registered through the campaign, with registration details.</td></tr><tr><td>Adverse Reaction Report</td><td>Tracks reported adverse reactions during the campaign.</td></tr></tbody></table>
{% endstep %}

{% step %}
### Set the frequency for each report

On the **Configure Report Frequency** screen, open the **Select Frequencies** dropdown for each report.

Choose one or more frequencies — Daily and/or End of Campaign. Multiple frequencies can be selected per report.

<div align="left"><img src="../../../../.gitbook/assets/unknown (139).png" alt="Figure 3: Frequency dropdown open for the Registered Report, showing Daily and End of Campaign options." height="274" width="600"></div>

Selected frequencies appear as removable tags (e.g. “Daily ✕”) below the dropdown. Use **Clear All** to remove all frequencies for a report.

Click **Save Configuration** once all required reports have a frequency set.

<div align="left"><img src="../../../../.gitbook/assets/unknown (140).png" alt="Figure 4: Confirmation banner after saving — “Reports configuration saved successfully.”" height="274" width="600"></div>

{% hint style="info" %}
Note: Reports marked with a red asterisk (\*) require at least one frequency before the configuration can be saved.
{% endhint %}

After saving, the reports and their configured frequencies are attached to the campaign and become visible to Program Managers and National Supervisors automatically.
{% endstep %}

{% step %}
### Access Campaign Reports

Program Managers / National Supervisors do not need to configure anything themselves. Once they log in, campaign-scoped reports configured by the Campaign Manager are available directly from their dashboard.
{% endstep %}

{% step %}
### Log in and open the Dashboard

Log in to the HCM platform.

Select **Dashboard** from the home screen.

<div align="left"><img src="../../../../.gitbook/assets/unknown (141).png" alt="Figure 5: Home screen showing the Dashboard tile." height="181" width="400"></div>
{% endstep %}

{% step %}
### View assigned campaigns

The Dashboard opens to **My campaigns,** listing every campaign assigned to the logged-in user.

Each campaign card shows its name, type, boundary, project type, start/end dates, and campaign number.

Use the **Campaign name** and **Campaign type** filters to search for a specific campaign.

<div align="left"><img src="../../../../.gitbook/assets/unknown (142).png" alt="Figure 6: “My campaigns” list, showing assigned campaigns with View Reports and View Dashboard actions." height="274" width="600"></div>
{% endstep %}

{% step %}
### Open reports for a campaign

On the campaign card, click **View Reports**.

The **Reports** screen lists the report types configured for that campaign — matching the selections the Campaign Manager made in Section 2.

Click **View Reports** next to any report type to open it.

<div align="left"><img src="../../../../.gitbook/assets/unknown (143).png" alt="Figure 7: Campaign-scoped Reports list (Stock, Anomaly, Attendance, Registered, etc.)." height="271" width="600"></div>

{% hint style="info" %}
**Note:** Only the report types selected by the Campaign Manager during setup appear here. If a report is missing, ask the Campaign Manager to add it under “Configure Reports.”
{% endhint %}
{% endstep %}

{% step %}
### View and Download a Report

On the **Report Detail** screen, reports are grouped by frequency (example: **Daily Reports**) and listed by date, most recent first.

Use **Filter by Trigger Date** and **Search** to find a report for a specific date.

Each dated entry shows a status:

* **In Progress** — the report is still being generated; a progress bar shows completion percentage.
* **Completed** — the report is ready, showing its triggered time and file size, with a **Download Report** button.

<div align="left"><img src="../../../../.gitbook/assets/unknown (144).png" alt="Figure 8: Stock Report detail screen — reports for 14–17 September are still in progress" height="274" width="600"></div>

<div align="left"><img src="../../../../.gitbook/assets/unknown (145).png" alt="Figure 9: Scrolling down shows the 17th September report completed, with file size and a Download Report button" height="273" width="600"></div>

Click **Download Report** to save the completed report file.

To generate a report for a custom date range instead of a fixed frequency, click **Generate Custom Range Reports** at the top of the screen.

{% hint style="info" %}
**Note:** Reports labelled **Contains PII** include personally identifiable information. Handle downloaded files according to your organization's data protection policy.
{% endhint %}
{% endstep %}
{% endstepper %}
