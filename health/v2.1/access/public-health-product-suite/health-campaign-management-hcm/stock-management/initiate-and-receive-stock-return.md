# Initiate & Receive Stock Return

## Overview

Use this to send unused, damaged, or excess stock back up the hierarchy, for example a Distributor returning leftover nets to the Health Facility, or a Health Facility returning stock to the LGA warehouse.

{% hint style="info" %}
**Important:** Returns can only go to your immediate parent facility. The system auto-suggests the parent and does not let you pick an arbitrary destination. Return initiation works offline using QR code scanning. You can also record receipt confirmation offline, but it will be marked pending sync.
{% endhint %}

## Steps

**Initiate a return**

{% stepper %}
{% step %}
### Go to Manage Stock

Navigate to Stock Returned, then Create Transaction (or the Record Stock Issue tab, depending on your app version).

<div align="left"><img src="../../../../.gitbook/assets/unknown (121).png" alt="" height="308" width="152"></div>
{% endstep %}

{% step %}
### Enter the commodity

Enter the quantity and receiving facility details. Select or scan the QR code of your parent facility or supervisor. Add remarks if needed.

<div align="left"><img src="../../../../.gitbook/assets/unknown (122).png" alt="" width="211"> <figure><img src="../../../../.gitbook/assets/unknown (123).png" alt="" width="213"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Submit

The system validates that you have enough stock, generates a unique transaction ID and QR code, and marks the transaction as Pending Receipt. Your available balance is reduced immediately, marked in transit, but the receiving facility is not credited yet.

<div align="left"><img src="../../../../.gitbook/assets/unknown (124).png" alt="" height="313" width="157"></div>
{% endstep %}
{% endstepper %}

**Receive a return**

{% stepper %}
{% step %}
### Record stock receipt

Go to Manage Stock, then Record Stock Receipt.

<div align="left"><img src="../../../../.gitbook/assets/unknown (125).png" alt="" height="308" width="152"></div>
{% endstep %}

{% step %}
### Scan the QR code

Scan the QR code or enter the transaction ID. Review the transaction details.

<div align="left"><img src="../../../../.gitbook/assets/unknown (126).png" alt="" width="213"> <figure><img src="../../../../.gitbook/assets/unknown (127).png" alt="" width="297"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Confirm receipt

Confirm receipt and submit. The transaction status changes to Completed, and your stock balance is credited.

<div align="left"><img src="../../../../.gitbook/assets/unknown (128).png" alt="" height="313" width="157"></div>
{% endstep %}
{% endstepper %}
