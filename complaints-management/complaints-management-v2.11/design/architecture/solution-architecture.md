---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/design/architecture/solution-architecture
---

# Solution Architecture

## Architecture Overview

Below is a high-level architecture diagram of the complaints management:

<figure><img src="../../.gitbook/assets/Screenshot 2025-07-15 at 5.53.02 PM.png" alt=""><figcaption></figcaption></figure>

The diagram below shows a detailed component breakdown:

<figure><img src="../../.gitbook/assets/Citizen Complaint Resolution System - Architecture Overview.png" alt=""><figcaption></figcaption></figure>

### Workbench UI

The workbench provides a UI interface to create, search and edit master data for all services on the DIGIT platform. It works with MDMS v2. For more information on the workbench, please [refer here](https://docs.digit.org/workbench).&#x20;

### Employee Service & UI (HRMS)

Used to create, edit, search & map employees to roles. Roles are defined as master data. The GRO, CSR & LME roles in CCRS are assigned to employees. For more information, please see the employee service.

### Inbox Service (v2)

The complaints management utilises the inbox service to populate employee inboxes with the correct action items that require their immediate attention regarding complaints. Inbox (v2) works against ElasticSearch indexes, which are populated by the Complaints service. The query is written as a configuration and stored as master data.
