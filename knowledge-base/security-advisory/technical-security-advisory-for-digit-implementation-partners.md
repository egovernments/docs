---
description: >-
  Technical Security Advisory: Mandatory Verification of DIGIT Core v2.9.3
  (CVE-2026-136706) & Upstream Java Runtime Patching (CIAD-2026-0061)
---

# Technical Security Advisory for DIGIT Implementation Partners

<table data-header-hidden><thead><tr><th width="183.609375"></th><th></th></tr></thead><tbody><tr><td>Advisory ID</td><td>EGOV-SEC-2026-001</td></tr><tr><td>Publish Date</td><td>1 December 2026</td></tr><tr><td>Severity</td><td>Critical</td></tr><tr><td>Action Required</td><td>Immediate Verification &#x26; Written Attestation within 72 Hours (by 3 December 2026)</td></tr></tbody></table>

### 1. Purpose

In October 2026, an unauthenticated SQL injection vulnerability (CVE-2026-136706 / CERT-In CIVN-2026-0570) was identified in the DIGIT User Service and Access Control Service modules and subsequently remediated in DIGIT Core v2.9.3 (released 12 November 2026). This advisory provides mandatory verification and hardening instructions for all DIGIT implementation partners, system integrators, and hosting agencies regarding:&#x20;

This advisory provides mandatory technical instructions for all DIGIT implementation partners, system integrators, and hosting agencies regarding:

1. Verification and audit log review for the remediated DIGIT application vulnerability (CVE-2026-136706 / CERT-In CIVN-2026-0570).
2. Immediate infrastructure and runtime hardening against critical upstream Oracle Java SE / OpenJDK vulnerabilities (CVE-2026-114938 "Java4Shell" / CERT-In CIAD-2026-0061 / Oracle November 2026 CSPU).

### 2. Application Layer: DIGIT Core SQL Injection Remediation (CVE-2026-136706)

* Affected Components: DIGIT User Service and Access Control Service (versions prior to v2.9.3).
* Official Remediated Release: DIGIT Core v2.9.3 (GitHub Release Tag: v2.9.3).
* Required Actions:

1. Verify Production Version: Confirm that all production, staging, and UAT instances are running DIGIT Core v2.9.3 (or have merged the official private patch commit distributed on 27 October 2026). Any legacy fork or unpatched deployment must be upgraded immediately.
2. Mandatory Pre-Patch Audit Log Verification: Partners and their respective government hosting counterparts must inspect historical database query logs, API gateway logs, and Web Application Firewall (WAF) logs covering the period prior to patch deployment for any anomalous or malformed SQL query patterns targeting User Service and Access Control Service endpoints.

* If no anomalies are found: Document the log review as formal validation of non-exploitation for your deployment records.
* If suspicious activity is detected: Immediately isolate affected database credentials, preserve forensic logs, initiate your incident response protocol, and notify eGov's Data Protection Officer immediately.

### 3. Runtime & Infrastructure Layer: Upstream Java / JVM Hardening (CIAD-2026-0061)

While CVE-2026-114938 ("Java4Shell") is an upstream vulnerability in Java runtime environments rather than DIGIT application code, DIGIT microservices run on Java/Spring Boot stacks and are exposed if hosted on unpatched runtimes.

* Upstream Advisories:
* CERT-In Advisory: CIAD-2026-0061 (Remote Code Execution Vulnerability in Oracle Java SE and Oracle GraalVM Products)
* Oracle Security Alert: November 2026 Critical Security Patch Update (cspunov2026)
* Vulnerability: CVE-2026-114938 (Pre-authentication RCE in the HotSpot JVM Base64 decoder affecting Java 17, 21, and 25 builds prior to the November 2026 security patches)
* Required Actions:

1. Inventory Runtime & Base Images: Audit all container base images, Kubernetes worker nodes, and host VMs running DIGIT services to identify Oracle Java SE, OpenJDK (including Temurin, Corretto, and OS vendor packages), or Oracle GraalVM builds prior to the November 2026 patches.
2. Patch & Rebuild Container Images: Upgrade base JDK/JRE packages to the remediated November 2026 releases in accordance with Oracle CSPU (cspunov2026) and CERT-In CIAD-2026-0061, rebuild all DIGIT microservice Docker images, and redeploy across all environments.
3. Enforce Perimeter Controls: Ensure WAF inspection is active on all internet-facing ingress routes and restrict network access to internal microservice ports.

### 4. Mandatory 72-Hour Partner Compliance Attestation

All implementation partners are requested to submit a written confirmation within 72 hours of this advisory (by 3 December 2026) covering each DIGIT deployment under their management, attesting to:

1. Deployment of DIGIT Core v2.9.3 (or verified patch backport) across all environments.
2. Completion of pre-patch audit log verification and confirmation of findings (non-exploitation validated or incident measures initiated).
3. Completion of JVM / container base image patching against CERT-In CIAD-2026-0061 / CVE-2026-114938.

{% hint style="info" %}
**Please send your attestation and any technical queries directly to eGov's designated Point of Contact:**

Sathish P

Data Protection Officer (DPO) & Associate Director – Engineering

eGovernments Foundation (eGov)

Email: sathish.p@egov.org.in
{% endhint %}

<br>
