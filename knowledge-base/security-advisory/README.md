# Security Advisory

{% hint style="info" %}
**Publish Date: 1 December 2026**

**Reference: CERT-In Vulnerability Note CIVN-2026-0570 | CVE-2026-136706**
{% endhint %}

## Security Update for DIGIT Core Platform (Response to CIVN 2026-0570)

### Overview

eGovernments Foundation (eGov) is issuing this statement to provide clarity regarding the recent Indian Computer Emergency Response Team (CERT-In) Vulnerability Note CIVN-2026-0570 (CVE-2026-136706), published on 25 November 2026.

All eGov-managed deployments and empanelled implementation partner environments were patched and secured prior to the public disclosure. No exploitation of this vulnerability has been reported to eGov to date.

The vulnerability—an unauthenticated SQL injection issue affecting the User Service and Access Control Service components of the DIGIT platform—was responsibly reported to eGov in October 2026. Following established coordinated disclosure protocols, eGov engineered, tested, and rolled out the remediation across production deployments ahead of public release in [DIGIT Core v2.9.3](https://github.com/egovernments/Digit-Core/releases/tag/v2.9.3) on 12 November 2026.

### Chronology of Responsible Disclosure & Remediation

To ensure ecosystem-wide protection before public disclosure, eGov executed a structured, multi-week response in coordination with CERT-In and DIGIT implementation partners:

<table><thead><tr><th width="174.5703125">Date</th><th>Key Events &#x26; Action Taken</th></tr></thead><tbody><tr><td>September 2026</td><td>CERT-In initially routed its communication to a general contact address (contact@egovernments.org), where it was not flagged for security triage at the time. In October, CERT-In followed up with a formal letter prompting immediate engagement between eGov’s DPO and CERT-In.</td></tr><tr><td>24 October 2026</td><td>An independent security researcher, Syed Anas Mohiuddin, responsibly reported the SQL injection vulnerability to eGov via GitHub.</td></tr><tr><td>26 October 2026</td><td>eGov Engineering completed root-cause analysis and developed the security patch.</td></tr><tr><td>27 October 2026</td><td>CERT-In independently reported an unauthenticated SQL injection vulnerability in the DIGIT Platform to eGov via email, following a report submitted to CERT-In by independent security researcher Sarthak Chauhan.</td></tr><tr><td>27 October 2026</td><td>eGov initiated controlled patch distribution to delivery teams and implementation partners via a private repository branch and formally acknowledged CERT-In’s notification.</td></tr><tr><td>28 October – 11 November 2026</td><td>eGov coordinated production rollout and verification across all eGov-managed environments and empanelled DIGIT implementation partners.</td></tr><tr><td>12 November 2026</td><td>The remediation was officially released  in <a href="https://github.com/egovernments/Digit-Core/releases/tag/v2.9.3">DIGIT Core v2.9.3</a>.</td></tr><tr><td>18 – 20 November 2026</td><td>eGov confirmed production deployment completion to CERT-In, submitted the formal Action Taken Report (ATR), and provided version-mapping documentation.</td></tr><tr><td>25 November 2026</td><td>Following the verification of remediation, CERT-In published a public advisory CIVN-2026-0570 (CVE-2026-136706).</td></tr><tr><td>1 December 2026</td><td>Gov issued a formal Technical Security Advisory (EGOV-SEC-2026-001) to all empanelled implementation partners mandating post-patch audit log verification and upstream Java runtime hardening. </td></tr></tbody></table>

### Technical Summary of Fix

The vulnerability stemmed from improper handling of input parameters during SQL query construction in the DIGIT User Service and Access Control Service modules. eGov remediated the issue by enforcing parameterised query construction and strict input validation across the affected services.

All organisations and hosting agencies deploying DIGIT should ensure their environments are running DIGIT Core v2.9.3 or have applied the corresponding official security patch.

### Commitment to Digital Public Good Security

As stewards of DIGIT, an open-source Digital Public Good powering citizen service delivery across states and countries, eGov treats platform security and data protection with the highest priority. We thank independent security researchers Syed Anas Mohiuddin and Sarthak Chauhan, as well as CERT-In, for their constructive coordination throughout the disclosure lifecycle.&#x20;

{% hint style="info" %}
Issued by:

Sathish P, Data Protection Officer (DPO)

eGovernments Foundation (eGov)

Security & Disclosure Contact: sathish.p@egov.org.in
{% endhint %}
