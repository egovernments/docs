---
hidden: true
---

# The concept of Registry in DIGIT

**What is a registry?**

A **registry** in DIGIT is a service that holds the canonical, authoritative record for a real-world entity — a person, a household, an employee, an organisation, a property. Every domain module (CMS, PT, TL, Water, HCM) reads and writes against these shared records instead of keeping its own private copy, which is what lets DIGIT present a single, trusted view of "who" and "what" across otherwise independent services.

This single-source-of-truth principle is one of DIGIT-Core's foundational design goals: shared logic and registries are centralised specifically to prevent duplication across modules.

**Core DIGIT Registries**

<table><thead><tr><th width="196.6953125">Registry</th><th width="285.140625">Holds</th><th>Typical consumers</th></tr></thead><tbody><tr><td><strong>Individual Registry</strong></td><td>Citizen / user records</td><td>CMS (complainant), HCM (beneficiary), any citizen-facing module</td></tr><tr><td><strong>Household Registry</strong></td><td>Household groupings of individuals</td><td>HCM (beneficiary tracking at family level)</td></tr><tr><td><strong>HRMS</strong></td><td>Employee records — assignments, service history, jurisdiction</td><td>CMS (GRO/LME assignment), Works, HCM</td></tr><tr><td><strong>Organisation Registry</strong></td><td>Departments, ULBs, vendors, and other institutional actors</td><td>Works, procurement-linked modules</td></tr><tr><td><strong>Property / Trade / Asset registries</strong></td><td>Domain-specific master records (property, trade license, asset)</td><td>PT, TL, billing services</td></tr></tbody></table>

**Registries vs MDMS**

The two are easy to conflate:

* **MDMS** holds _configuration/reference data_ — static or slow-changing lists like complaint categories, designations, boundary types, workflow business services.
* **Registries** hold _transactional master records_ — dynamic entities with a lifecycle (a person, employee, or household that gets created, updated, deactivated).

**Architectural pattern**

Registries follow the same core-services backbone as the rest of DIGIT:

* Each registry exposes standard `_create` / `_update` / `_search` APIs.
* Writes flow through **Persister** for database storage.
* **Indexer** pushes records into Elasticsearch to support fast search.
* **Boundary hierarchy** is a cross-cutting dimension almost every registry references — an employee's jurisdiction, a household's location, a property's ward — rather than being a registry in its own right.
