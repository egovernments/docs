# Setup Common Masters

## Overview

You can set up departments, designations and categories of complaints a citizen can file, on top of the tenant and boundaries you have created.&#x20;

The purpose of this phase is to set up the reference data that determines how complaints get categorised and routed: departments, designations, and the complaint-type hierarchy. Everything created here becomes selectable in Phase 4 when assigning departments and designations to individual employees — accuracy here matters as much as completeness, since it directly shapes Phase 4.

## Steps

This phase consists of 3 steps:

1. [Upload Common Master Excel](setup-common-masters.md#upload-common-master-excel)
2. [Create Departments and Designations](setup-common-masters.md#upload-common-master-excel)
3. [Create Complaint Types](setup-common-masters.md#create-complaint-types)

{% stepper %}
{% step %}
### Upload Common Master Excel

Click on **Start Setup** to get started.&#x20;

What this step does: This is where you hand CMS the raw data for your departments and designations before anything is actually created.

{% hint style="info" %}
**Note:** Uploading the Common master excel file covers the steps for uploading the master Excel and creating departments and designations.<br>
{% endhint %}

<div align="left"><img src="../../.gitbook/assets/unknown (131).png" alt="" height="318" width="517"></div>

Click "Download Template" to get Common and Complaint Master.xlsx, containing two sheets.

1. Department

<table><thead><tr><th width="109.640625">Column</th><th>Description</th><th>Example</th></tr></thead><tbody><tr><td>code</td><td>Short, unique department code</td><td>WORKS</td></tr><tr><td>name</td><td>Department display name</td><td>Public Works Department</td></tr><tr><td>active</td><td>true or false</td><td>true</td></tr></tbody></table>

2. Designation

<table><thead><tr><th width="140.33203125">Column</th><th width="368.2578125">Description</th><th>Example</th></tr></thead><tbody><tr><td>code</td><td>Short, unique designation code</td><td>WORKS_OFFICER</td></tr><tr><td>name</td><td>Designation title</td><td>Field Officer</td></tr><tr><td>description</td><td>Short description of the role</td><td>Handles ground complains</td></tr><tr><td>department</td><td>One or more department codes - comma-separated if the designation spans multiple departments</td><td>PWD</td></tr><tr><td>active</td><td>true or false</td><td>true</td></tr></tbody></table>

Fill in one row per department and one row per designation.

Upload the completed file.

<div align="left"><img src="../../.gitbook/assets/unknown (132).png" alt="" height="328" width="524"></div>

You'll see a preview of the first rows from each sheet - check department codes and designation-to-department mappings before proceeding.

<div align="left"><img src="../../.gitbook/assets/unknown (133).png" alt="" height="317" width="498"></div>

{% hint style="info" %}
Note: The above image is illustrative only and does not reflect live or actual data.
{% endhint %}

After review, click on **Create & Continue**.
{% endstep %}

{% step %}
### Create Complaint Types

<div align="left"><img src="../../.gitbook/assets/unknown (134).png" alt="" height="383" width="485"></div>

1. **Define Complaint hierarchy:** name your complaint-category structure (default: “PGR”) and set its levels, top to bottom (default: Authority Type → Main Category → Sector → Sub-Type). Minimum 2 levels.
2. **Download the generated template:** Unlike Phase 3's first template, this one is genuinely shaped by the levels you just defined: one column per level, plus Department Name, Resolution Time (in hours), and Search Words. Fill in one row per specific, lowest-level complaint type (e.g. “Garbage not collected” under Environment → Sanitation).
3. **Verify:** Review a tabbed summary of Sub-types (the individual complaint types) versus Hierarchy nodes (the category levels above them) before confirming.

The end of these steps marks the end of Phase 3!
{% endstep %}
{% endstepper %}
