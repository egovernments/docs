---
description: HCM v2.2 service build details
---

# Service Build Updates

## Health Service

| Category / Tag                                                                      | Services                    | Builds/Docker Image                               | Remarks     |
| ----------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------------- | ----------- |
|  [v2.2](https://github.com/egovernments/health-campaign-services/releases/tag/v2.2) | Project                     | <p></p><p>project:master-b3e95cd</p>              | Changed     |
|                                                                                     | project-factory             | egovio/project-factory:master-32ff216             | Changed     |
|                                                                                     | Excel Ingestion             | egovio/excel-ingestion:master-d673cfa             | Changed     |
|                                                                                     | Facility                    | facility:master-b3e95cd                           | Changed     |
|                                                                                     | Boundary Management         | egovio/boundary-management:master-b912a1c         | Not changed |
|                                                                                     | Health Notification Service | egovio/health-notification-service:master-b912a1c | Not changed |
|                                                                                     | Push Notification Service   | egovio/egov-notification-push:master-7f8a6b8      | Not changed |
|                                                                                     | Household                   | egovio/household:master-b912a1c                   | Not changed |
|                                                                                     | Product                     | egovio/product:master-b912a1c                     | Not changed |
|                                                                                     | Referral Management         | egovio/referralmanagement:master-b912a1c          | Not changed |
|                                                                                     | Stock                       | egovio/stock:master-b912a1c                       | Not changed |
|                                                                                     | Airflow Trigger Service     | egovio/airflow-trigger-service:master-38dc577     | Not changed |
|                                                                                     | Transformer                 | egovio/transformer:transformer-final-2.1-2c59d3b  | Not changed |
|                                                                                     | HRMS                        | egovio/egov-hrms:master-bd88994                   | Not changed |
|                                                                                     | Worker Registry-HCM         | egovio/worker-registry:master-b912a1c             | Not changed |

## Core Services

<table><thead><tr><th width="184.16015625">Services</th><th width="392.60546875">Builds/Docker Image</th><th>Remarks</th></tr></thead><tbody><tr><td>User Service</td><td>egovio/egov-user:user-bulk-upgrade-960226f</td><td>Not changed</td></tr><tr><td>Persister</td><td>egovio/egov-persister:master-perf-fe334d2</td><td>Not changed</td></tr><tr><td>Filestore</td><td>egovio/egov-filestore:master-1e8d2bb</td><td>Not changed</td></tr><tr><td>Localization</td><td>egovio/egov-localization:redis-localization-key-5c0a4c4</td><td>Not changed</td></tr><tr><td>Malware Detection</td><td>egovio/egov-malware-detection:master-malware-fix-77a437a</td><td>Not changed</td></tr></tbody></table>

## Works Services

| Category/ Tag                                                                     | Services           | Builds/Docker Image                             | Remarks     |
| --------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------- | ----------- |
| [DIGIT-Works v2.1](https://github.com/egovernments/DIGIT-Works/releases/tag/v2.1) | Attendance         | egovio/health-attendance:master-5767379         | Not changed |
|                                                                                   | Expense            | egovio/health-expense:master-fcb1889            | Not changed |
|                                                                                   | Muster Roll        | egovio/health-muster-roll:master-fcb1889        | Not changed |
|                                                                                   | Expense Calculator | egovio/health-expense-calculator:master-a5e4c31 | Not changed |

## UI Builds

<table><thead><tr><th width="177.4921875">Services</th><th width="360.18359375">Builds/Docker Image</th><th>Remarks</th></tr></thead><tbody><tr><td>Workbench UI</td><td>workbench-ui:master-2fcd60e</td><td>Changed</td></tr><tr><td>Dashboard UI</td><td>egovio/dashboard-ui:master-7bcb936</td><td>Not changed</td></tr><tr><td>Payments UI</td><td>egovio/payments-ui:master-89df4c7</td><td>Not changed</td></tr></tbody></table>
