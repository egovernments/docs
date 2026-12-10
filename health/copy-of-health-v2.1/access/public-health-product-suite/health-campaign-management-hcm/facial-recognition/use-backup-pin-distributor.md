---
description: Follow these steps if face verification fails
---

# Use Backup Pin: Distributor

## Overview

You get three attempts at a face scan. If all three fail, the app offers the PIN. The reason for the fallback is tagged on the attendance event, so a PIN check-in is distinguishable from a face check-in in the records.

## Steps

{% stepper %}
{% step %}
### Retry the scan

After a failed attempt, the app shows Attempt 1 of 3 with the match percentage achieved. Reposition your face, improve the lighting, and capture again.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (549).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Read the failure screen

After three failed attempts, you see Face Verification Failed — Maximum face verification attempts exceeded.
{% endstep %}

{% step %}
### Tap Use PIN Instead

The PIN keypad opens with the prompt: Enter the 4-digit backup PIN.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (550).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Enter your PIN&#x20;

Tap Verify PIN. Use the PIN issued at the end of your enrollment. An incorrect entry shows Invalid PIN and clears the field.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (551).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### You are logged in

Continue working. The event is recorded against your user with PIN Used rather than a face match, and appears that way in Verification History.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**Note for system users:**

A system user has two fallback routes: the enrollment PIN and their normal HCM credentials. A helper has neither — a helper can only be verified by face, by the Distributor whose device they are enrolled on.

Repeated PIN use is visible in the records but is not automatically flagged as an anomaly in this release. Supervisors should review the Verification History for workers who check in by PIN more than occasionally.
{% endhint %}
