---
description: >-
  How DIGIT 3.0 authenticates users, authorises every API call, protects
  personal data with Vault, and how it aligns with NIST CSF, a security maturity
  model and a shared responsibility model.
---

# Security & Identity

## Overview

This page describes the security architecture of DIGIT 3.0: identity and authentication, authorisation at the application programming interface (API) gateway, protection of personal data, secrets handling and auditability. It also sets out the standards, maturity model and shared responsibility model that governments can use to operate DIGIT securely. It is for security architects, platform teams and service developers.

DIGIT 3.0 follows a zero-trust model: every request is authenticated and authorised, regardless of where it comes from. The main controls are:

<table><thead><tr><th width="180.7890625">Concern</th><th>Control in DIGIT 3.0</th></tr></thead><tbody><tr><td>Identity</td><td>Keycloak, with one realm per tenant, issuing OAuth 2.0 / OpenID Connect tokens</td></tr><tr><td>API protection</td><td>API gateway (Kong) verifies every token, checks revocation and asks Keycloak to authorise each method and path</td></tr><tr><td>Data in transit</td><td>Transport Layer Security (TLS) at the ingress, with certificates issued by cert-manager</td></tr><tr><td>Personal data at rest</td><td>Field-level encryption with HashiCorp Vault Transit, one key per tenant, with keyed hashes for search</td></tr><tr><td>Tenant isolation</td><td>Separate Keycloak realm and PostgreSQL schema per tenant</td></tr><tr><td>Secrets</td><td>Encrypted deployment secrets; runtime cryptographic keys held in Vault</td></tr><tr><td>Accountability</td><td>Audit fields from the verified user identity, record history in registries, and an optional signed change-data-capture audit trail</td></tr></tbody></table>

## Authentication

#### Keycloak realms

Each tenant has its own Keycloak realm, created by the Account service when the tenant is onboarded. The realm template provides:

* **Clients** for the platform's portals and services, including the `citizen` and `employee` portal clients and the confidential `auth-server` client that holds the realm's authorisation settings. (The `admin` portal client used by License & Permits is not in the default realm configuration; see License & Permits (LnP): Platform Integration.)
* **Persona roles** such as `SUPERUSER`, `ADMIN`, `EMPLOYEE` and `CITIZEN`, and **capability roles** that name individual platform operations, for example `view:bill`, `create:payment`, `execute:workflow`, `manage:registry-schema` and `upload:file`.
* **Token lifetimes** are set from the Account service configuration (access token lifespan and single sign-on session maximum lifespan).

The first administrator of a tenant is created together with the tenant and receives the `SUPERUSER` and `ADMIN` roles. A service provider administrator can also configure the tenant's own identity provider (for example, Google or a custom Keycloak).

#### Sign-in

Portals sign users in with OpenID Connect against the tenant's realm. Keycloak's email and short message service (SMS) one-time password (OTP) authenticator calls the OTP service, which sends the code through the Notification service. The platform's design guidance requires the Authorisation Code flow with Proof Key for Code Exchange (PKCE) for public clients such as browser and mobile apps, and short-lived access tokens with refresh token rotation.

#### Token verification at the gateway

The `dynamic-jwt` gateway plugin verifies every token on protected routes:

1. It reads the realm from the token's issuer (`.../realms/<TENANT-CODE>`).
2. It fetches that realm's JavaScript Object Notation (JSON) Web Key Set from Keycloak's in-cluster uniform resource locator (URL) and caches it.
3. It verifies the token signature and rejects invalid or missing tokens with `401`.

The verified payload is the only source the later plugins trust. A plugin never re-decodes the raw token, so unverified claims cannot reach a service.

#### Logout and revocation

The `token-revocation` plugin keeps a denylist in Redis keyed by the token's **session**, not the individual token identifier (ID), so every token minted in that session stops working at once. A `POST` to a path ending in `logout` revokes the session. The denylist entry outlives the longest possible session plus the last token it could mint. If Redis is unreachable, the plugin denies requests rather than accepting a token it cannot check.

## Authorisation

DIGIT 3.0 uses **Keycloak Authorisation Services** as the single policy decision point. The realm's `auth-server` client defines a resource for each protected platform endpoint (with uniform resource identifier templates such as `{id}` for path parameters) and permissions that grant those resources to roles.

<figure><img src="../../.gitbook/assets/design-architecture-security-1.png" alt=""><figcaption></figcaption></figure>

* The gateway's `keycloak-rbac` plugin asks Keycloak whether the caller's token may perform the Hypertext Transfer Protocol (HTTP) method on the request path. It passes the untouched path; Keycloak resolves it against the resource URIs.
* An endpoint that is not declared in the realm returns `404` rather than `403`, so "not configured" is distinguishable from "refused".
* Decisions are cached by realm, role set, method and path. Changes to roles take effect immediately; changes to realm resources or permissions take effect when the cache entry expires.
* Because authorisation lives in the realm, adding a new protected API means adding a resource and permission to the realm. There is no separate rule registry to seed.

{% hint style="info" %}
**Warning:** Gateway authorisation answers "may this role call this endpoint?". It does not answer "may this user act on this record?". Services and domain backends must still enforce ownership, tenant checks and business rules, as the License & Permits reference implementation does for applicants and holders.
{% endhint %}

Some routes intentionally carry no gateway authentication plugins: `/account` (except `POST` and `PUT` on the account config endpoints), `/keycloak`, and `GET` on account config, so a tenant's login screen can load its branding. On `/account` the Account service applies its own check: creating, updating and deleting a tenant require a token from the platform realm (`master`) with the `SUPERADMIN` role. Tenant search (`GET /v3/tenants`) and self-service registration (`/v3/tenants/registrations` and its `/verify` and `/resend` steps) need no token, and `/verify` creates a tenant; set `SIGNUP_ENABLED=false` to switch registration off. See Unauthenticated routes. Making an endpoint public is done by adding a narrower route without the authentication plugins; see API Gateway (Kong). Keep anything readable on a public route free of secrets.

### Protecting personal data with Vault

Services that hold personally identifiable information (PII) encrypt it with the HashiCorp Vault **Transit** engine. Vault is enabled by default in the stock installation for the services that need it; the installer can skip it (`--skip-vault`).

<table><thead><tr><th width="211.64453125">Aspect</th><th>Behaviour</th></tr></thead><tbody><tr><td>Encrypted fields</td><td>In Individual: <code>mobileNumber</code>, <code>altContactNumber</code> and Aadhaar <code>identifierId</code>. OTP also uses Vault, and stores OTPs as hash-based message authentication code (HMAC) hashes.</td></tr><tr><td>Storage format</td><td>Ciphertext stored as <code>vault:v1:...</code></td></tr><tr><td>Keys</td><td>One Transit key per tenant, created automatically on first encryption</td></tr><tr><td>Search</td><td>A keyed HMAC "blind index" of the mobile number supports exact-match search and uniqueness checks without decrypting</td></tr><tr><td>Service authentication</td><td>Vault AppRole (<code>digit-services</code> role) with a policy limited to Transit encrypt, decrypt, sign, verify and key operations</td></tr><tr><td>Availability</td><td>After a Vault restart the seal closes and must be unsealed. PII encrypt and decrypt calls fail while sealed; services stay up.</td></tr></tbody></table>

Read paths that need only non-PII fields (names, email, IDs) avoid Vault calls entirely, which keeps the cost of encryption off common searches.

For setup and operation, see PII Encryption (Vault).

### Secrets management

* **Deployment secrets** (database, MinIO, Keycloak, Kafka, HMAC and Vault AppRole credentials) are generated per environment and stored encrypted with SOPS and age. They are decrypted only for the duration of a deployment.
* **Runtime keys** for encryption and signing live in Vault and never leave it; services call Vault to encrypt, decrypt or sign.
* Secrets are never stored in source code or container images.

## Auditability

* Every write records the acting user from `X-User-ID`, which the gateway derives from the verified token's subject.
* The Registry service keeps record history and can verify the signature of a stored record.
* The `cdc-audit` utility can read change-data-capture events, sign them per tenant with Vault Transit and chain each signature to the previous one, producing a tamper-evident audit trail. See Data Architecture.

## Verifiable Credentials & Wallets

The platform's identity architecture combines centralised identity (OAuth 2.0 and OpenID Connect through Keycloak) with decentralised, citizen-held credentials:

| Layer                           | Purpose                                             | Example                                                 |
| ------------------------------- | --------------------------------------------------- | ------------------------------------------------------- |
| OAuth 2.0                       | Delegated access to APIs                            | A portal calls a department API on the citizen's behalf |
| OpenID Connect                  | Verified identity                                   | The portal knows who the citizen is after login         |
| Decentralised identifiers (DID) | Portable identifiers for citizens and issuers       | An issuer's `did:` identifier                           |
| Verifiable credentials (VC)     | Signed, tamper-evident digital documents            | A licence, income or property certificate               |
| Wallet                          | Citizen-controlled storage and selective disclosure | A mobile app holding credentials                        |
| OID4VC                          | Standard protocols to issue and present credentials | A welfare department requests an income credential      |
| Status lists (StatusList2021)   | Credential revocation                               | A verifier checks status before accepting               |

The License & Permits reference implementation issues signed JSON Web Token (JWT) credentials through a credential service that delegates signing to a wallet.id issuer backed by Vault Transit.

## Standards Alignment

DIGIT's security guidance builds on complementary standards:

<table><thead><tr><th width="376.05859375">Standard</th><th>Role</th></tr></thead><tbody><tr><td>National Institute of Standards and Technology (NIST) Cybersecurity Framework (CSF) 2.0</td><td>Risk-based outcomes for planning and continuous improvement ("the how")</td></tr><tr><td>NIST SP 800-53, SP 800-228</td><td>Security and privacy control catalogue; API protection for cloud-native systems</td></tr><tr><td>ISO/IEC 27001, 27002, 27701</td><td>Certifiable information security and privacy management systems ("the proof")</td></tr><tr><td>United Nations (UN) Universal Digital Public Infrastructure (DPI) Safeguards Framework</td><td>Technical, normative and organisational safeguards specific to digital public infrastructure ("the why")</td></tr></tbody></table>

### NIST CSF 2.0 Mapping

The table maps the six CSF 2.0 functions to the DIGIT 3.0 capabilities and practices that support them.

<table><thead><tr><th width="125.61328125">Function</th><th width="205.640625">Outcome</th><th>How DIGIT 3.0 supports it</th></tr></thead><tbody><tr><td>Govern</td><td>Policies, roles and oversight</td><td>Shared responsibility model and security maturity model on this page; per-tenant administrative roles</td></tr><tr><td>Identify</td><td>Understand systems, data and risk</td><td>Explicit service catalogue and deployment manifests; data classification of PII fields encrypted by Vault</td></tr><tr><td>Protect</td><td>Safeguards for critical services</td><td>Keycloak identity, gateway token verification and authorisation, TLS, Vault field encryption, schema-per-tenant isolation, encrypted deployment secrets</td></tr><tr><td>Detect</td><td>Identify cybersecurity events</td><td>Centralised logging, metrics and tracing; request correlation IDs from the gateway; audit fields on every write</td></tr><tr><td>Respond</td><td>Act on detected incidents</td><td>Session revocation at the gateway; incident response playbooks (operator responsibility)</td></tr><tr><td>Recover</td><td>Restore capabilities</td><td>Idempotent, scripted deployments; per-tenant migrations that can be re-run; tested, encrypted backups (operator responsibility)</td></tr></tbody></table>

CSF implementation tiers (Partial, Risk Informed, Repeatable, Adaptive) can be used to assess where an operating organisation stands, and current and target profiles to plan improvements.

## Security Maturity Model

Governments with limited security capacity can adopt DIGIT in phases. Each level adds to the previous one.

| Level         | Goal                                     | Governance                                                                                                                                       | Operations                                                                                                                                         | Technical                                                                                                                                                                                                                                |
| ------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Foundation | Basic hygiene that prevents easy attacks | Named security owner; acceptable use and access policy; access inventory                                                                         | multi-factor authentication (MFA) for administrators and developers; basic audit logging; threat assessment of critical services                   | Centralised authentication (Keycloak); TLS and disk encryption; no secrets in code; read-only file systems for stateless containers                                                                                                      |
| 2. Structured | Defence in depth                         | Security policy with roles; incident response playbook; periodic access reviews                                                                  | Automated patching; log alerts (failed logins, privilege escalation); infrastructure as code with peer review                                      | Vault for all secrets; role-based access control (RBAC) in Kubernetes and the API gateway; least-privilege service accounts; web application firewall (WAF) or gateway protection; Center for Internet Security (CIS) Level 1 benchmarks |
| 3. Proactive  | Security as a foundation                 | Formal risk assessment and data classification; privacy by design; security training                                                             | DevSecOps scanning in continuous integration and continuous delivery (CI/CD); network policies and namespace isolation; backup and incident drills | Least privilege everywhere; mTLS between services; integrity checking; credential revocation; wallet-based credential flows                                                                                                              |
| 4. Optimised  | Automated, policy-driven, zero trust     | Compliance framework (for example ISO 27001); security service level agreements (SLAs) and key performance indicators (KPIs); security champions | Runtime threat detection; automated benchmark checks; misconfiguration monitoring                                                                  | Policy enforcement in Kubernetes (OPA Gatekeeper or Kyverno); immutable infrastructure; anomaly detection; selective disclosure in credential flows                                                                                      |

Pursue certification such as ISO/IEC 27001 after reaching level 2 or 3, once a documented management system, risk assessments and at least one cycle of internal audit and management review exist.

## Shared Responsibility Model

Security spans infrastructure, platform, services and operations. Responsibilities are shared as follows.

| Layer                                                   | Primary responsibility                           | Supporting                          |
| ------------------------------------------------------- | ------------------------------------------------ | ----------------------------------- |
| Platform infrastructure                                 | Platform / DevOps team                           | Cloud and network administrators    |
| Authentication and identity and access management (IAM) | Platform security team                           | Application developers              |
| Secrets management                                      | Platform / DevOps team                           | Developers, database administrators |
| API and service security                                | Application developers                           | Platform team                       |
| Credential management (VCs)                             | Platform security team                           | Application developers, wallet team |
| Data security and encryption                            | Database administrators                          | Platform team, compliance           |
| Network security                                        | Network / cloud team                             | DevOps                              |
| Monitoring and audit logs                               | DevOps / site reliability engineering (SRE) team | Platform team                       |
| Compliance and risk                                     | Security and legal team                          | All engineering functions           |

<details>

<summary><strong>Team Responsibilities</strong></summary>

**Platform team:** operate Keycloak and default token, scope and role policies; operate Vault and grant scoped access; enforce TLS and firewall rules; centralise logging and monitoring; manage TLS and credential-signing certificates; provide self-service onboarding.

**Application developers:** never bypass gateway authorisation; enforce ownership and business rules in the service; forward tenant context on service-to-service calls; avoid hard-coded credentials; follow Open Worldwide Application Security Project (OWASP) practices for input validation; log meaningful actions with traceability.

**DevOps / SRE:** secure infrastructure as code; restrict and audit access to secrets and deployments; automate key and token rotation; monitor runtime environments; enforce TLS termination, rate limiting and resource quotas; patch and harden base images.

**Database administrators:** encrypt sensitive data at rest; apply least-privilege database roles; enable access and query logging; inject secrets from Vault or equivalent; run and test backups.

**Compliance and governance:** maintain data classification and privacy policies; define consent and data-sharing standards; track regulatory alignment (for example Digital Personal Data Protection (DPDP) or General Data Protection Regulation (GDPR)); lead breach notification and incident response.

</details>

## Related Pages

* Users, Roles & Access
* PII Encryption (Vault)
* API Gateway (Kong)
* Design Principles
