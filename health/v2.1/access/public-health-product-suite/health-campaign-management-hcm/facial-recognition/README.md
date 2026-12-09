# 🌠 Facial Recognition

## Overview

Face ID Attendance replaces manual attendance marking with a biometric check-in. Instead of signing a register, a field worker scans their face on the mobile app. Every scan creates an attendance event that carries a timestamp, GPS coordinates, and a face match confidence score, so attendance can be verified after the fact rather than taken on trust.

This release is a pilot. The Facial Recognition APK runs alongside the standard Digit app on the same backend. Pilot users receive the Facial Recognition APK; everyone else continues on the standard APK. No separate console setup is required.

This manual is organised by task. Find the task you need below and go directly to that section. You do not need to read the whole document.

## Key features

* Face enrollment with six guided angle captures and a liveness check, for both system users and helpers
* Morning face scan login that creates an attendance event with timestamp, GPS, and confidence score
* A four-digit backup PIN, issued automatically at the end of enrollment, for use when face verification will not pass
* Multi-user support on one device: one system user is mapped to the device, and up to two helpers on the same team can be enrolled and verified on it
* Random re-verification prompts during the day, shown as a non-blocking ticker that does not interrupt registration or delivery
* Full offline operation: enrollment records and attendance events are stored on the device and sync automatically when the device reconnects
* Verification History on the device, showing every enrollment and every verification with match score, time, and GPS
* Supervisor view of anomaly flags, including missed re-verification windows

## User Roles

<table><thead><tr><th width="169.51171875">Role</th><th width="540.67578125">What they do</th></tr></thead><tbody><tr><td>Distributor(system user)</td><td>Enrols their own face, checks in daily by face scan, responds to re-verification prompts, and enrols helpers on their device.</td></tr><tr><td>Helper(non-system user)</td><td>Does not log in to the app. Is enrolled and verified by the Distributor on the Distributor’s device.</td></tr><tr><td>Team Supervisor</td><td><p>Reviews attendance and verification records. </p><p><strong>Note:</strong> In this release, the re-verification prompt is only intended for the Distributor role.</p></td></tr><tr><td>Attendance Supervisor</td><td>Reviews attendance records and anomaly flags, including missed re-verification windows, and manages duplicate enrollment by SOP.</td></tr></tbody></table>

{% hint style="info" %}
**Before you begin:**

Your first face enrolment requires an active internet connection. Everything after enrollment, including login and re-verification, works offline.

Use your existing HCM campaign credentials. No new account is created for Facial Recognition.

Location must be enabled on the device. Every enrollment and verification captures GPS coordinates.

Find a spot with even light, remove glasses and anything covering your face, and hold the phone 30–40 cm away.
{% endhint %}

### Overview: how Face ID attendance works

A face scan happens at four moments. Understanding the sequence makes the rest of the manual easier to follow.

<table><thead><tr><th width="140.62890625">Stage</th><th width="240.0625">When it happens</th><th>What the system records</th></tr></thead><tbody><tr><td><a href="enrol-face-distributor.md">Enrolment</a></td><td>Once, the first time you open the app. Requires internet.</td><td>Six-angle capture plus a liveness check. The profile is stored on the device and synced to the backend. A four-digit backup PIN is generated.</td></tr><tr><td><a href="daily-check-in-face-scan-distributor.md">Login check-in</a></td><td>Every morning, when you open the app.</td><td>An attendance event with timestamp, GPS coordinates, and the face match confidence score. Up to three attempts before the PIN fallback is offered.</td></tr><tr><td><a href="respond-to-reverification-prompts-distributor.md">Re-verification</a></td><td>At random points during the day, shown as a ticker.</td><td>A verification event, or a missed-window log entry if the countdown expires without a scan.</td></tr><tr><td><a href="enrol-and-verify-helpers-distributor.md">Helper verification</a></td><td>When the Distributor verifies a helper on their device.</td><td>A verification event tied to the helper’s user ID, stored under the Distributor’s device and profile.</td></tr></tbody></table>

{% hint style="info" %}
**Key dependency:**

The system user must verify their own face before any helper on that device can be verified. If the Distributor has not completed their scan, the helper’s Verify Face action will not proceed.
{% endhint %}

### Role Mapping

<table><thead><tr><th width="164.30859375">Term</th><th>Description</th></tr></thead><tbody><tr><td>System user</td><td>A worker with their own HCM login, mapped to the device. In this pilot, the <strong>Distributor</strong> role. Enrols their own face and can enrol helpers.</td></tr><tr><td>Non-system user (Helper)</td><td>A team member without an HCM login is listed under non-mobile users on the Distributor’s device. Up to two per device. Each gets their own face profile linked to their own user ID.</td></tr></tbody></table>
