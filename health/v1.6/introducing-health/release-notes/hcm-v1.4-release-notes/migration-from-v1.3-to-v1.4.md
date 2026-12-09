---
description: >-
  The HCM v1.4 release requires migration of the boundary and MDMS data if the
  server is not a fresh deployment but an existing v1.3 deployment
---

# Migration from v1.3 to v1.4

### Boundary v2 migration

If the current environment has boundary data in MDMS v1 please follow the steps mention in the document below to migrate to boundary v2.\
\
[Boundary migration from v1 to v2 LTS](https://core.digit.org/platform/core-services/boundary-service/migrate-old-boundary-data-steps)&#x20;

### MDMS v2 migration

If the environment is new the one click installer and data loader will by default load the data required.&#x20;

If the Environment has pre existing data then the MDMS v2 migration tool should be run using the below document:

[MDMS migration from v1 to V2 LTS](https://core.digit.org/platform/core-services/mdms-v2-master-data-management-service/mdms-migration)

Following is the code link:

[Code link for the above-mentioned migration utilities](https://github.com/egovernments/Digit-Core/tree/core-2.9-lts-mvn-check/utilities)

