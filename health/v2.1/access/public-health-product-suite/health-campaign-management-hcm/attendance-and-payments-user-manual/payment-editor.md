---
description: Verify worker details
---

# Payment Editor

## Overview

Verifies and corrects the payment details for each worker in the bill (payee name, bank account, bank code, and beneficiary code), then individually approves each worker's record.

The Payment Editor is the first role in the Payments portal. They receive the generated bill, check that every worker's payee details are correct, fix any errors, and approve each record. Only fully verified workers can proceed to payment.

## Steps

{% stepper %}
{% step %}
### Open the Payments portal&#x20;

Navigate to Manage Bills. Log in to the Payments URL. Click Payments in the left menu. You will see three options: Inbox, My Bills, and Manage Bills. Click Manage Bills.
{% endstep %}

{% step %}
### Find the Bill Verification in Progress tab

The Manage Bills screen has tabs: Not Verified, Verification in Progress, Partially Verified, Verified, and Sent for Review. Open the Verification in Progress tab to find bills that need your attention.
{% endstep %}

{% step %}
### Open the bill

Click the Bill ID link to open the bill. You will see a summary (Bill Amount, No. of Workers, No. of Registers) and a worker list showing Worker ID, Worker Name, Mobile Number, Payee Name, Payment Provider, Bank Account, Bank Code, Beneficiary Code, Role, Wage Rate, Allowances, and No. of Days.
{% endstep %}

{% step %}
### Edit a worker's payment details

If a worker's payee details are incorrect, click on the Worker ID to open the Edit Worker's Details modal. Update Payee Name, Payment Provider, Bank Account, Bank Code, and/or Beneficiary Code. Click Approve in the modal to save and verify the worker.

<figure><img src="../../../../.gitbook/assets/image (536).png" alt=""><figcaption></figcaption></figure>

<table data-header-hidden><thead><tr><th width="170.7421875"></th><th></th></tr></thead><tbody><tr><td>Payee Name</td><td>The name registered with the bank for this worker's account. Must match the bank's records.</td></tr><tr><td>Payment Provider</td><td>Set to BANK for bank transfers in this release.</td></tr><tr><td>Bank Account</td><td>The worker's bank account number.</td></tr><tr><td>Bank Code</td><td>The bank's routing or sort code.</td></tr><tr><td>Beneficiary Code</td><td>An alphanumeric code up to 35 characters. Required by the payment provider for routing. Must not contain special characters.</td></tr></tbody></table>
{% endstep %}

{% step %}
### Handle verification failures

If a worker has a Verification Failed status, the system was unable to validate their bank details with the payment provider. Open their modal, correct the details, and re-verify. Check the Beneficiary Code field carefully; it must be alphanumeric and up to 35 characters.
{% endstep %}

{% step %}
### Verify all workers

Browse through all workers. Continue verifying workers until the bill moves to the Verified tab. You can also use the Edit in Excel option to download the bill as a spreadsheet, edit multiple workers at once, and upload it back.
{% endstep %}
{% endstepper %}
