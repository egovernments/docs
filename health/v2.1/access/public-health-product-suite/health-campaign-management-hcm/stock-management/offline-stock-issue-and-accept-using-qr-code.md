# Offline Stock Issue & Accept Using QR Code

## Overview

This is for the last-level Warehouse Manager and the Distributor, who often work without connectivity.

## Steps

{% stepper %}
{% step %}
### Issue stock offline

Warehouse Manager issues stock offline. Issuing stock has never required internet. The app generates a QR code representing the transaction.
{% endstep %}

{% step %}
### Scan QR code

Distributor scans the QR code. Go to Scan Stock Receipt and scan the Warehouse Manager's QR code to accept the stock. This works fully offline; no network connection is needed for the Distributor to accept.
{% endstep %}

{% step %}
### Sync online&#x20;

Sync when back online. Up-sync your transactions before you clear app storage or uninstall the app, or the offline transactions will be lost. A push notification will auto-trigger a download of any incoming stock once you are back online. If you miss it, use the Downsync card (Section 9) to recover it manually.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**Note:** The last-level Warehouse Manager's own acceptance step, receiving stock issued to them, still requires an internet connection. This is unchanged. Only the Distributor's acceptance step works via offline QR scan.
{% endhint %}
