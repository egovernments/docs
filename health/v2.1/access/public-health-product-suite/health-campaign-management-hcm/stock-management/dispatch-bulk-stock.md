---
description: Bulk stock dispatch via Console (Excel upload)
---

# Dispatch Bulk Stock

## Overview

Use the bulk stock dispatch option when you need to dispatch stock to many facilities at once. For example, a national-level dispatch to 30 or more State warehouses, instead of recording each transaction one at a time.

The Bulk Shipment Template is a standard file for recording each stock dispatch. Complete one row for each facility and commodity, then upload the file to create all dispatches together.

{% hint style="info" %}
**Before you begin:**

Bulk upload only works with the standard Bulk Shipment Template. It is a system-controlled file and must not be restructured. Bulk upload is not supported offline.
{% endhint %}

## Steps

{% stepper %}
{% step %}
### Log in and open the upload screen

Log in to HCM Admin Console (or the Commodity Management web module) with your Campaign Manager, Logistics Manager, or State Warehouse Manager credentials.
{% endstep %}

{% step %}
### Download the Bulk Shipment Template

Click Download Template. This gives you the standard Excel or CSV file with columns for receiving facility code, commodity code, and quantity.

<div align="left"><img src="../../../../.gitbook/assets/unknown (99).png" alt="" height="289" width="549"></div>
{% endstep %}

{% step %}
### Fill in the template

One row equals one stock issuance transaction to one facility. Fill in the receiving facility code, commodity type, and quantity for every dispatch. Every row needs valid facility and commodity codes, a quantity greater than zero, and a receiving facility within your permitted hierarchy.

<div align="left"><img src="../../../../.gitbook/assets/unknown (100).png" alt="" height="265" width="554"></div>
{% endstep %}

{% step %}
### Upload the file

Return to the console and upload your completed file.

<img src="../../../../.gitbook/assets/unknown (79).png" alt="" data-size="original">
{% endstep %}

{% step %}
### Review the preview screen

The system shows every parsed row marked Valid, Warning, or Error. Correct invalid rows directly where possible, remove rows you do not want to submit, or download the error report to fix offline and re-upload.
{% endstep %}

{% step %}
### Submit

Submission is only enabled once all blocking errors are resolved. On submission, the system creates one transaction per receiving facility, each with its own unique transaction reference, all linked under a single Bulk Upload Reference ID.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
#### Common errors

* Missing mandatory columns, wrong column order, or an altered template structure will cause the whole file to be rejected.
* A facility or commodity code that does not exist in master data will flag that row as an error.
* Duplicate rows (same facility and same commodity) are flagged for review.
* Insufficient stock is re-validated at the moment of submission. A row that looked valid in preview can still fail if the available balance changed in the meantime.
{% endhint %}

If you sent the wrong stock: issued quantities cannot be edited directly. Use the stock return flow to correct it.
