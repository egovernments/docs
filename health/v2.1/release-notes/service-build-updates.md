---
description: HCM v2.1 service build details
---

# Service Build Updates

***

### Health Service

| Category / Tag                                                                       | Services                    | Builds/Docker Image                               | Remarks |
| ------------------------------------------------------------------------------------ | --------------------------- | ------------------------------------------------- | ------- |
|  [v2.1 ](https://github.com/egovernments/health-campaign-services/releases/tag/v2.1) | Boundary Management         | egovio/boundary-management:master-b912a1c         | Changed |
|                                                                                      | project-factory             | egovio/project-factory:master-32ff216             | Changed |
|                                                                                      | Excel Ingestion             | egovio/excel-ingestion:master-d673cfa             | Changed |
|                                                                                      | Facility                    | egovio/facility:master-b912a1c                    | Changed |
|                                                                                      | Health Notification Service | egovio/health-notification-service:master-b912a1c | Changed |
|                                                                                      | Push Notification Service   | egovio/egov-notification-push:master-7f8a6b8      | Changed |
|                                                                                      | Household                   | egovio/household:master-b912a1c                   | Changed |
|                                                                                      | Product                     | egovio/product:master-b912a1c                     | Changed |
|                                                                                      | Project                     | egovio/project:master-af73edf                     | Changed |
|                                                                                      | Referral Management         | egovio/referralmanagement:master-b912a1c          | Changed |
|                                                                                      | Stock                       | egovio/stock:master-b912a1c                       | Changed |
|                                                                                      | Airflow Trigger Service     | egovio/airflow-trigger-service:master-38dc577     | Changed |
|                                                                                      | Transformer                 | egovio/transformer:transformer-final-2.1-2c59d3b  | Changed |
|                                                                                      | HRMS                        | egovio/egov-hrms:master-bd88994                   | Changed |
|                                                                                      | Worker Registry-HCM         | egovio/worker-registry:master-b912a1c             | Changed |

***

### Core

| Services          | Builds/Docker Image                                      | Remarks |
| ----------------- | -------------------------------------------------------- | ------- |
| User Service      | egovio/egov-user:user-bulk-upgrade-960226f               | Changed |
| Persister         | egovio/egov-persister:master-perf-fe334d2                | Changed |
| Filestore         | egovio/egov-filestore:master-1e8d2bb                     | Changed |
| Localization      | egovio/egov-localization:redis-localization-key-5c0a4c4  | Changed |
| Malware Detection | egovio/egov-malware-detection:master-malware-fix-77a437a | Changed |

***

### Works

| Category/ Tag                                                                     | Services           | Builds/Docker Image                             | Remarks |
| --------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------- | ------- |
| [DIGIT-Works v2.1](https://github.com/egovernments/DIGIT-Works/releases/tag/v2.1) | Attendance         | egovio/health-attendance:master-5767379         | Changed |
|                                                                                   | Expense            | egovio/health-expense:master-fcb1889            | Changed |
|                                                                                   | Muster Roll        | egovio/health-muster-roll:master-fcb1889        | Changed |
|                                                                                   | Expense Calculator | egovio/health-expense-calculator:master-a5e4c31 | Changed |

***

### UI Builds

| Services     | Builds/Docker Image                | Remarks |
| ------------ | ---------------------------------- | ------- |
| Workbench UI | egovio/workbench-ui:master-5070235 | Changed |
| Dashboard UI | egovio/dashboard-ui:master-7bcb936 | Changed |
| Payments UI  | egovio/payments-ui:master-89df4c7  | Changed |

### Newly Added Services in v2.1

| Services                                           | Category | Notes                                                                                                 |
| -------------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------- |
| Worker Registry                                    | Health   | Underpins attendance registers, muster rolls and expense claims; integrates with DIGIT-Works and HRMS |
| Health Notification Service                        | Health   | Health-domain and scheduled notification service                                                      |
| Push Notification Service (egov-notification-push) | Health   | Firebase Cloud Messaging push delivery to app/mobile users                                            |
| Airflow Trigger Service                            | Health   | Triggers Airflow DAGs for the newly added custom reports feature.                                     |

***

