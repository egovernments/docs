# Review Verification History

## Overview

Verification History is the record of everything that has happened on the device. Use it to confirm that a check-in was recorded, to check a match score, or to see whether a worker checked in by face or by PIN.

## Steps

{% stepper %}
{% step %}
### Open the history

From the home screen, tap History on the Active Session card, or open Verification History from the menu.
{% endstep %}

{% step %}
### Use the Verification tab

Lists every verification event: login verification, re-verification, and helper verification. Each entry shows the user ID, the event ID, the verification type, the method (Facial Recognition with a match percentage, or Enrollment PIN Verification), the date and time, and the GPS coordinates with accuracy in metres.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (556).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Read the status chips

Verified in green for a successful face match, Failed in red for a failed attempt, and PIN Used in amber where the worker fell back to the PIN.
{% endstep %}

{% step %}
### Use the Enrollment tab

Lists enrollment events rather than daily verifications, with the same identifying details.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (557).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Search for a worker

Use the search field at the top of either tab to filter by user. Refer to the table below for details.
{% endstep %}
{% endstepper %}

<table><thead><tr><th width="174.0703125">What you see</th><th>What it means</th></tr></thead><tbody><tr><td>Verified (green)</td><td>The face scan passed. The match percentage is shown next to Facial Recognition.</td></tr><tr><td>Failed (red)</td><td>The face scan did not reach the configured match threshold. Check the attempt sequence around it.</td></tr><tr><td>PIN Used (amber)</td><td>The worker fell back to the enrollment PIN. Shown as Enrollment Pin Verification rather than a match score.</td></tr><tr><td>Login Verification</td><td>The morning check-in event.</td></tr><tr><td>Re-verification</td><td>A scan completed in response to a random prompt during the day.</td></tr><tr><td>Face Enrollment</td><td>The original enrollment, shown under the Enrollment tab.</td></tr><tr><td>Coordinates with (±Nm)</td><td>The GPS position recorded with the event and its accuracy in metres. A large figure means the fix was poor.</td></tr></tbody></table>
