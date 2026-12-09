---
description: >-
  This page provides different views of the data model to help partners, SI
  integrators, developers & product managers understand the relationships
  between entities.
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/design/architecture/data-model
---

# Data Model

Explore the **data model architecture** for the Complaints Management module to understand the foundation for how complaint information is stored, tracked, and processed within the system. It defines the relationships between various entities (citizen, complaint, service, status, actions, etc.) required to handle the end-to-end grievance lifecycle.

### 📦 Simple ERD (entities only)

Use this when you're a product manager, business analyst, or anyone modelling reports / dashboards and you just need to see the entities, their attributes, and how they relate — without worrying about which microservice each one lives in.

Solid lines show real foreign-key relationships. Dotted lines show config that's consulted at runtime (templates, ID formats, validation rules) rather than joined.



<figure><img src="../../.gitbook/assets/PGR-ERD-Simple.png" alt=""><figcaption></figcaption></figure>

### Functional Data Model (with system boundaries)

Use this when you're an architect, engineer, or integrator and you need to know who owns what.

Every entity is colour-coded by its owning system — PGR's own database, the workflow service, MDMS master data, other DIGIT services, or operational config. Cross-boundary relationships are drawn explicitly, so you can see at a glance which service to call when you need a given field.

<figure><img src="../../.gitbook/assets/PGR-Functional-Data-Model.png" alt=""><figcaption></figcaption></figure>

### Complaints Management ERD (data owned by the service)

<figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>
