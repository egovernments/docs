# Respond To Reverification Prompts: Distributor

## Overview

At random points during the day, the app asks you to scan your face again. This confirms the person holding the device is still the person who checked in that morning. The prompt is non-blocking: it will not interrupt a registration or a delivery you are in the middle of.

## Steps

{% stepper %}
{% step %}
### Watch for the ticker

An orange strip appears at the top of the screen reading Face Verification Required, with a countdown, the attempt count (for example, 1/3), and a VERIFY button. The ticker persists as you move between screens.

Finish what you are doing. You do not have to stop mid-task. The prompt does not block registration or delivery workflows.
{% endstep %}

{% step %}
### Open the prompt

Tap VERIFY on the ticker. The Scan your face to Proceed panel opens, showing the remaining time on a countdown and the attempt number.

<div align="left"><figure><img src="../../../../.gitbook/assets/image (552).png" alt="" width="145"><figcaption></figcaption></figure></div>
{% endstep %}

{% step %}
### Tap Verify Now

The camera opens. Scan your face as you did at login. On success, the verification is recorded as a Re-verification event.
{% endstep %}

{% step %}
### Or tap Remind Me Later

The prompt is deferred and returns before the countdown expires. Use this sparingly.&#x20;

Do not let the window expire. If the countdown runs out without a scan, the missed window is logged and appears as an anomaly in the supervisor’s view.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**What the supervisor sees:**

Missed re-verification windows are logged and surfaced as anomaly flags. Attendance records can be reviewed with the face scan result, timestamp, GPS coordinates, and confidence score attached to each event.

The re-verification prompt is intended for the Distributor role only. If you see it while logged in under another role, report it — this is a known defect in this release.
{% endhint %}
