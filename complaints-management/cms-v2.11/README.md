---
description: The complaints resolution and management system
icon: hand-wave
---

# DIGIT Complaint Management

The **DIGIT Complaint Management (CMS)** is a web and mobile platform for registering and resolving public grievances. Citizens submit complaints anytime, from anywhere. Municipal staff resolve them within defined SLAs. The system is configurable, omni-channel, and built on the open-source DIGIT platform.

{% hint style="info" %}
**CMS was formerly known as Public Grievance Redressal (PGR).** You may see references to the older name in some parts of the documentation and user manuals.
{% endhint %}

***

## Get Started By Role

{% tabs %}
{% tab title="🧑‍💻 Developers" %}
You are setting up, configuring, or extending the CMS. Start with the architecture, then move through setup → configure → customise.

**Your path:** [Solution Architecture](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/solution-architecture) → [Quick Install](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/quick-install) → [Configure](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure) → [Customise](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/customise)

**Key references:**

* [API Specs](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/complaints-api-specs)
* [Data Model](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/data-model)
* [Workflows](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications/pgr-workflows)
* [Setup Infrastructure](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/production-setup/setup-infrastructure)
{% endtab %}

{% tab title="📋 Product Managers" %}
You are understanding capabilities, managing rollout, or reviewing performance. Start with functional specs, then workflows and release notes.

**Your path:** [Functional Specifications](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications) → [Workflows](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications/pgr-workflows) → [User Manuals](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-user-manual) → [Release Notes](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/digit-complaints-management/release-notes)

**Key references:**

* [Complaint Types List](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications/complaint-types-list)
* [Citizen User Manual](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-user-manual/citizen-user-manual)
* [Employee User Manual](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-user-manual/employee-user-manual)
* [Roadmap](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/community/roadmap)
{% endtab %}

{% tab title="🏛️ Program Teams" %}
You are planning rollout across departments, ULBs, or states. Focus on governance, tenancy, and SLA design.

**Your path:** [Functional Specifications](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications) → [User Personas](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/user-personas) → [Master Data Templates](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/master-data/master-data-templates) → [SLA Configuration](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/service-level-agreement-sla)

**Key references:**

* [Tenancy Setup](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/tenancy)
* [Boundary Hierarchy](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/boundary-hierarchy)
* [Localisation](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/localisation)
{% endtab %}
{% endtabs %}

***

## Browse By Category

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>📖 Functional Specs</strong></td><td>Feature scope, workflows, complaint types, and user personas — the complete functional picture of CMS.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-functional-specifications">Functional Specifications</a></td><td></td></tr><tr><td><strong>📐 Architecture</strong></td><td>Solution design, data model, API specs, sequence diagrams, and domain configuration.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture">Architecture</a></td><td></td></tr><tr><td><strong>🚀 Setup &#x26; Install</strong></td><td>Quick install on AWS, production deployment, first-run configuration, and troubleshooting FAQ.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup">Setup</a></td><td></td></tr><tr><td><strong>⚙️ Configuration</strong></td><td>All 13 configuration areas — workflow, MDMS, SLA, Inbox v2, notifications, boundary, S3, and more.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure">Configure</a></td><td></td></tr><tr><td><strong>🎨 Customise</strong></td><td>Frontend (React) and backend (Spring Boot) customisation guides for adapting CMS to local needs.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/customise">Customise</a></td><td></td></tr><tr><td><strong>📚 User Manuals</strong></td><td>Step-by-step guides for citizens, employees, and counter service representatives.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/access/pgr-user-manual">User Manual</a></td><td></td></tr></tbody></table>

***

## Setup & Installation

{% stepper %}
{% step %}
#### Install the platform

Choose your deployment path first. Use **Quick Install** for a 1-click AWS deployment with default master data pre-loaded. Use **Production Setup** for a full Kubernetes deployment.

[Quick Install](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/quick-install) → [Production Setup](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/production-setup)
{% endstep %}

{% step %}
#### Complete pre-deployment configuration

Complete all required configurations before deploying the `ccrs-services` image. Follow this order: Workflow → Master Data → Localisation → Persister → SLA → IDGen → Inbox v2 → Indexer → Boundary → SMS/Email → Google Maps → S3 → Common Guidelines.

[Configuration Reference](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure)
{% endstep %}

{% step %}
#### Load ULB data after deployment

After deployment, use **DIGIT Workbench** to load ULB-specific data such as departments, complaint types, and user roles. Quick Install preloads baseline data via the Default Data Handler.

[Get Started](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/get-started)
{% endstep %}

{% step %}
#### Go live and customise

Run go-live checks next. Validate dashboards and SMS templates, then onboard users. Customise the frontend or backend as needed.

[Customise](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/customise) → [FAQ](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/setup/faq)
{% endstep %}
{% endstepper %}

***

## Architecture At A Glance

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Solution Architecture</strong></td><td>CMS service, Inbox v2, MDMS, IDGen, Persister, Indexer, Kafka, Elasticsearch — and how they connect.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/solution-architecture">Solution Architecture</a></td></tr><tr><td><strong>API Specs</strong></td><td>Full REST endpoint definitions, request/response schemas, and authentication for the CMS backend.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/complaints-api-specs">Complaints API Specs</a></td></tr><tr><td><strong>Data Model</strong></td><td>PostgreSQL schema, entity relationships, and field-level definitions for complaints, assignments, and audit.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/data-model">Data Model</a></td></tr><tr><td><strong>Sequence Diagrams</strong></td><td>Service interaction flows for create, update, search, and notification operations.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/sequence-diagrams">Sequence Diagrams</a></td></tr><tr><td><strong>CMS Workflows</strong></td><td>State machine: registration → assignment → resolution → closure → reopen. Roles and actions per stage.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/cms-workflows">CMS Workflows</a></td></tr><tr><td><strong>User Personas</strong></td><td>Citizen, Assigning Officer, Last Mile Employee, CSR — roles, permissions, and access scope.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/user-personas">User Personas</a></td></tr></tbody></table>

***

## Configuration Reference

{% hint style="warning" %}
All configurations below must be loaded **before** deploying the `ccrs-services` application image. Complete them in the numbered order.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>01 · Workflow</strong></td><td>Lifecycle stages, transitions, actors, and actions for the complaint journey.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/workflow">Workflow</a></td></tr><tr><td><strong>02 · Master Data (MDMS)</strong></td><td>Service definitions, complaint types, departments, roles, and ULB info.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/master-data">Master Data</a></td></tr><tr><td><strong>03 · Localisation</strong></td><td>Translations for UI labels, error messages, and service names across all languages.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/localisation">Localisation</a></td></tr><tr><td><strong>04 · Persister</strong></td><td>PostgreSQL DB mappings for all CMS-related Kafka topic events.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/persister">Persister</a></td></tr><tr><td><strong>05 · SLA</strong></td><td>Service-level agreements per complaint type and department. Auto-escalation on breach.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/service-level-agreement-sla">Service Level Agreement (SLA)</a></td></tr><tr><td><strong>06 · ID Generation</strong></td><td>Format patterns and sequences for generating unique complaint ticket numbers.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/id-generation-idgen">ID Generation (IDGen)</a></td></tr><tr><td><strong>07 · Inbox v2 &#x26; Elasticsearch</strong></td><td>Advanced inbox filtering and fast search for the v2.11 release baseline.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/inbox-v2-and-elastic-search">Inbox v2 &#x26; Elastic Search</a></td></tr><tr><td><strong>08 · Indexer</strong></td><td>Elasticsearch indexing configuration for complaint search and reporting.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/indexer">Indexer</a></td></tr><tr><td><strong>09 · Boundary</strong></td><td>Geospatial boundaries with backend validation and configurable hierarchy support in v2.11.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/boundary">Boundary</a></td></tr><tr><td><strong>10 · SMS &#x26; Email</strong></td><td>Notification templates per event type across SMS, WhatsApp, and email channels.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/sms-and-email">SMS &#x26; Email</a></td></tr><tr><td><strong>11 · Google Maps</strong></td><td>GIS location integration for citizen complaint location capture.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/google-maps">Google Maps</a></td></tr><tr><td><strong>12 · AWS S3</strong></td><td>Object storage for complaint photos and file attachments.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/aws-s3-bucket">AWS S3 Bucket</a></td></tr><tr><td><strong>13 · Common Guidelines</strong></td><td>Cross-cutting configuration patterns and best practices reference.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/common-configuration-guidelines">Common Configuration Guidelines</a></td></tr><tr><td><strong>14· WhatsApp Setup Guide</strong></td><td>Instructions for configuring the end-to-end WhatsApp notification ecosystem</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/deploy/configure/whatsapp-setup-guide">WhatsApp Setup Guide</a></td></tr></tbody></table>

***

## What's New — v2.12

{% hint style="success" %}
**CMS v2.12** offers a configurable platform that supports multiple complaint, service-request, and case-management use cases.
{% endhint %}

**Highlights:**

* **Complaint categories** are no longer fixed at two levels — configure any depth needed and assign to the right responsible units
* **Automated SMS/WhatsApp/Email updates** at key stages
* **Overdue complaints auto-escalate** to the next responsible level or to supervisors for visibility
* **Country-specific formats/validation** for phone numbers, postal codes, names, and emails — no longer hardcoded to one geography

For the full changelog, build details, and known issues, see the release references below.

[Full Release Notes](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/digit-complaints-management/release-notes) → [Service Build Updates](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/digit-complaints-management/release-notes/mdms-configuration-and-service-build-updates) → [Test Cases](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/digit-complaints-management/release-notes/test-cases) → [Migration Guide](https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/digit-complaints-management/release-notes/migration-guide)

***

## Key Concepts

{% hint style="info" %}
New to DIGIT CMS? These four concepts underpin everything else in the system.
{% endhint %}

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Tenancy</strong></td><td>How ULBs and states are isolated. Each tenant has its own data, configuration, and user base within a shared DIGIT instance.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/tenancy">Tenancy</a></td></tr><tr><td><strong>Boundary Hierarchy</strong></td><td>State → District → ULB → Ward → Zone. Complaint locations and assignment routing depend on this hierarchy being correctly configured.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/boundary-hierarchy">Boundary Hierarchy</a></td></tr><tr><td><strong>Masters List</strong></td><td>All MDMS master configurations — departments, complaint categories, service codes, and DIGIT-specific data structures that drive the system.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/masters-list">Masters List</a></td></tr><tr><td><strong>Default Data Handler</strong></td><td>Provides baseline master data on installation so v2.11 works out of the box with minimal manual MDMS setup.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/default-data-handler">Default-data-handler</a></td></tr></tbody></table>

***

## Community Resources

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>⭐ Source Code</strong></td><td>Full CMS codebase on GitHub — frontend React micro-frontends and backend Spring Boot microservices.</td><td><a href="https://github.com/egovernments/Citizen-Complaint-Resolution-System">https://github.com/egovernments/Citizen-Complaint-Resolution-System</a></td></tr><tr><td><strong>🗺️ Roadmap</strong></td><td>Planned features, upcoming releases, and the long-term direction for the CMS module.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/community/roadmap">Roadmap</a></td></tr><tr><td><strong>🧪 Try the Sandbox</strong></td><td>Explore a live demo of CMS without any setup. Includes citizen and employee interfaces.</td><td><a href="https://sandbox.digit.org/sandbox-ui/">https://sandbox.digit.org/sandbox-ui/</a></td></tr></tbody></table>

{% embed url="https://egov.org.in/contact-us/" %}
