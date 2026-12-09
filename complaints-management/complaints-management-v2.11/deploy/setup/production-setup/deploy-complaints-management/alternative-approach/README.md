---
description: 'Alternative Method: Using Three Separate Notebooks'
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/setup/production-setup/deploy-complaints-management/alternative-approach
---

# Alternative Approach

## Overview

Instead of using the single DataLoader.ipynb, you can use three separate notebooks for more focused data loading. This is useful when:

* Different team members handle different phases
* You want to re-run only one phase
* You prefer smaller, focused notebooks

## **The Three Notebooks**

<table><thead><tr><th width="283.59765625">Notebook</th><th width="135.83984375">Phases</th><th>What It Does</th></tr></thead><tbody><tr><td>1_TenantAndCommonMaster.ipynb</td><td>Phase 1 &#x26; 3</td><td>Tenant + Departments + Complaint Types</td></tr><tr><td>2_BoundarySetup.ipynb</td><td>Phase 2</td><td>Administrative boundaries</td></tr><tr><td>3_EmployeeOnboarding.ipynb</td><td>Phase 4</td><td>Employee creation</td></tr></tbody></table>

![](<../../../../../.gitbook/assets/unknown (17).png>)   ![](<../../../../../.gitbook/assets/unknown (18).png>)

## **Execution Order**

<mark style="color:$warning;">Important: You MUST run notebooks in this order:</mark>

<figure><img src="../../../../../.gitbook/assets/unknown (19).png" alt=""><figcaption></figcaption></figure>

**Understanding Tenants**

CMS uses a hierarchical tenant structure:

* **Root Tenant (State)** – The top-level administrative entity representing a State. This is created during system deployment.
* **City Tenant (ULB)** – Urban Local Bodies created under the root tenant. Each city has its own tenant ID in the format: `<state-code>.<city-code>` (e.g., statea.citya)

All city tenants inherit configuration from their parent root tenant.

## Login Details - For Initial Access

**Root Tenant (State-level):** The root tenant is the top-level administrative entity (typically a State) under which all city/ULB tenants are created.

* Username: SUPERADMIN
* Password: eGov@123
* Tenant ID: statea

**City Tenant (ULB-level):** City tenants are created under the root tenant and represent individual Urban Local Bodies.

* Username: CITYADMIN
* Password: eGov@123
* Tenant ID: statea.citya
