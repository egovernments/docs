# Work Offline

## Overview

Everything after enrollment works without a network connection. Face matching runs on the device, and events are held locally until the device reconnects.

## Details

<table><thead><tr><th width="165.2890625">Action</th><th width="143.421875">Works offline?</th><th>Notes</th></tr></thead><tbody><tr><td>First-time face enrollment</td><td>No</td><td>Requires an active internet connection. Do not start enrollment offline — the behaviour is untested in this release and the page may hang.</td></tr><tr><td>Face login / check-in</td><td>Yes</td><td>Matching runs on the device. The attendance event is stored locally.</td></tr><tr><td>Re-verification</td><td>Yes</td><td>Prompts trigger and scans complete normally.</td></tr><tr><td>PIN fallback</td><td>Yes</td><td>The PIN is validated on the device.</td></tr><tr><td>Helper verification</td><td>Yes</td><td>Helper enrollment, however, needs the system user present and is not supported offline mid-campaign.</td></tr><tr><td>Sync to backend</td><td>On reconnection</td><td>Stored events sync automatically with no user action. Duplicate event IDs are prevented on sync.</td></tr></tbody></table>

{% hint style="info" %}
**Protect your unsynced data:**

Do not clear the app storage or uninstall the app while you have unsynced events. Anything not yet synced will be lost.

You can see unsynced records and the time of the last sync from the app. Check this before handing a device back or wiping it.
{% endhint %}
