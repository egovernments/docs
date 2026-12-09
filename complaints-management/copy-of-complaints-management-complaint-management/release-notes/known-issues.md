---
description: Known Issues & Limitations — DIGIT CMS v2.20
---

# Known Issues

The limitations below are known and tracked for this release. Each is logged individually in the project issue tracker — check there for current status before starting an implementation.

### Complaint Escalation

Automatic escalation is **off after the upgrade** and is one switch for the whole deployment `PGR_ESCALATION_ENABLED`), not per tenant. See the deployment changelog, section 2.

<table><thead><tr><th width="112.71875">Issue</th><th width="381.32421875">Symptom</th><th>Workaround</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2222">#2222</a></td><td>A Grievance Routing Officer can assign a complaint straight to a senior manager and skip the escalation chain.</td><td>Instruct GROs to assign to the last-mile resolver; fix pending.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2195">#2195</a></td><td>Complaints that were rejected and then reopened do not escalate automatically. How the escalation level resets on reopen is not yet defined.</td><td>Escalate reopened complaints manually.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2620">#2620</a></td><td>A percentage-only override on a complaint type that has no resolution time (<code>slaHours</code>) silently uses the default ladder.</td><td>Set <code>slaHours</code> on the complaint type, or give the override fixed timings.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2625">#2625</a></td><td>The escalation policy editor does not flag some overrides the server ignores (empty or non-list timings, very large numbers).</td><td>Check overrides against the default ladder after saving.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2130">#2130</a></td><td>Per-complaint-type overrides use a different key name than the default policy, which is easy to get wrong outside the editor.</td><td>Edit overrides in the Configurator's escalation policy editor. Fix in review.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2215">#2215</a></td><td>Escalation timings count weekends and public holidays.</td><td>Size the timings to allow for non-working days.</td></tr></tbody></table>

### Complaint Workflow

<table><thead><tr><th width="121.47265625">Issue</th><th>Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1967">#1967</a></td><td>A last-mile resolver cannot mark a complaint resolved (<code>INVALID_ASSIGNEE</code>).</td><td>Fix merged (#2405, #2406), awaiting QA.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1968">#1968</a></td><td>When a GRO assigns a complaint, the assignee list shows GROs as well as last-mile resolvers.</td><td>Pick a last-mile resolver; waiting on the role-hierarchy work.</td></tr></tbody></table>

### Employee App & Sign-in

<table><thead><tr><th width="121.37890625">Issue</th><th width="375.98828125">Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2700">#2700</a></td><td>Forgot Password on the employee sign-in page does not work.</td><td>Fix merged (#2701) and deployed for QA; awaiting sign-off.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/99">#99</a></td><td>The Privacy Policy link on the employee sign-in page does nothing; no policy text is shown.</td><td>None yet.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1970">#1970</a></td><td>Employee names and mobile numbers in the complaint timeline are shown to all users instead of being masked.</td><td>None yet. Treat as an information-disclosure risk.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1984">#1984</a></td><td>Complaint search filters list every jurisdiction and department, not only the ones assigned to the user.</td><td>Results are still scoped correctly; only the filter options are not.</td></tr></tbody></table>

### Configurator

<table><thead><tr><th width="125.38671875">Issue</th><th width="396.328125">Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2729">#2729</a></td><td>When adding an employee in the management console, the mobile number skips the country format set at onboarding.</td><td>Enter numbers in the onboarding format.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1150">#1150</a></td><td>Advanced › Role Actions has no Create or Edit buttons.</td><td>Fix merged (#1856), awaiting QA.</td></tr></tbody></table>

### Dashboards

<table><thead><tr><th width="151.09765625">Issue</th><th width="416.8203125">Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1983">#1983</a></td><td>Some KPIs (Employees with Most Open Complaints, Employee Performance, Complaints at Risk) are missing for admin and GRO users, and the SLA non-compliance rate does not match the counts shown.</td><td>None yet.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1977">#1977</a></td><td>Dashboards exported to Excel show raw numbers instead of percentages, and one pie chart has overlapping labels.</td><td>Planned for 2.21.</td></tr><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1755">#1755</a></td><td>The Add KPI list is not searchable or sorted.</td><td>Updated list deployed for QA; awaiting sign-off.</td></tr></tbody></table>

### Notifications

<table><thead><tr><th width="135.47265625">Issue</th><th width="278.6484375">Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/1975">#1975</a></td><td>When the Twilio token expires, SMS and WhatsApp messages stop.</td><td>Failed sends now appear in Configurator › Notifications › Logs. Watch the provider console for token expiry.</td></tr></tbody></table>

***

### WhatsApp Chatbot

<table><thead><tr><th width="126.76171875">Issue</th><th width="409.98046875">Symptom</th><th>Workaround / status</th></tr></thead><tbody><tr><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System/issues/2726">#2726</a></td><td>A citizen cannot change the language or name chosen at the start of a WhatsApp conversation.</td><td>None yet.</td></tr></tbody></table>

