---
description: NalJalSeva architecture details
---

# Architecture

## Service Architecture <a href="#service-architecture" id="service-architecture"></a>

NalJalSeva is built on top of the [DIGIT ](https://docs.digit.org/)Platform. It consists of distinct layers listed below.​

**Back End  - Core Services**

1. ​[User Services ](https://core.digit.org/platform/core-services/user-services)(egov-user)
2. [​User OTP](https://core.digit.org/platform/core-services/user-otp-service) (user-otp)
3. ​[Access Control](https://core.digit.org/platform/core-services/access-control-services) (access-control)
4. ​[MDMS](https://core.digit.org/platform/core-services/mdms-master-data-management-service)
5. [​ID Generation Service](https://core.digit.org/platform/core-services/id-generation-service) (id-gen)
6. ​[Payment Gateway](https://core.digit.org/platform/core-services/payment-gateway-service) (pg-service)
7. ​[Workflow Service](https://core.digit.org/platform/core-services/workflow-service) (wf-service)
8. ​[Persister](https://core.digit.org/platform/core-services/persister-service)
9. ​[Indexer](https://core.digit.org/platform/core-services/indexer-service)
10. ​[Encryption Service](https://core.digit.org/platform/core-services/encryption-service) (data-encryption-service)
11. ​[Localization Servic](https://core.digit.org/platform/core-services/localization-service)e (localization-service)
12. ​[Boundary Servic](https://core.digit.org/platform/core-services/boundary-service)e (boundary-service)
13. [Location Service](https://core.digit.org/platform/core-services/location) (location-service)
14. ​[URL Shortening Service](https://core.digit.org/platform/core-services/url-shortening-service) (url-shortening-service)
15. ​[PDF Generation Service](https://core.digit.org/platform/core-services/pdf-generation-service) (pdf-generator)
16. ​[SMS Notifications](https://core.digit.org/platform/core-services/sms-notification-service) (notification-sms)
17. [Email Notifications](https://core.digit.org/platform/core-services/email-notification-service) (notification-email)
18. ​[Filestore](https://core.digit.org/platform/core-services/filestore-service)
19. ​[API Gateway](https://core.digit.org/platform/core-services/api-gateway)​

**Business Services**

1. ​[Billing Service​](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/billing-service)
2. ​[Collection service​](https://urban.digit.org/platform/configure-digit/services-overview/business-services/collection-service)
3. ​[Apportioning Service​](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/apportion-service)
4. ​[Dashboard Ingest​](https://urban.digit.org/platform/configure-digit/configuring-digit-services/national-dashboard-service-configuration/national-dashboard-ingest-service)
5. ​[Dashboard Analytic](https://urban.digit.org/platform/configure-digit/services-overview/business-services/dashboard-analytics-backend)s (DSS)

**Municipal Services**

1. ​[Property Service](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/property-services) (property-services)
2. ​[Water Service Calculator](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/water-calculator-service) (ws-calculator)
3. ​[Water Service](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/water-calculator-service) (ws-service)
4. ​[eChallan](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/echallans-service) (echallan)
5. ​[User Events](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/user-events-service) (user-event)
6. ​[Vendor](https://mgramseva.digit.org/introducing-mgramseva/platform/configure-mgramseva/vendor-registry-service)​
7. ​[IFIX Adaptor Integration Service](https://ifix.digit.org/exemplar/mgramseva/user-manual/backend-services/ifix-adapter-integration-service)​

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F238770250-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FS0VW1NVyguqXxlketbHB%252Fuploads%252FqWk2FvJIJ8btK9FcE15A%252FeGov_MgramSeva_Architecture.png%3Falt%3Dmedia%26token%3D9b7d18b6-fbed-49a6-b258-da64785a7689&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=9128cf71&#x26;sv=1" alt=""><figcaption></figcaption></figure>

## NalJalSeva Architecture  <a href="#mgramseva-architecture-diagram" id="mgramseva-architecture-diagram"></a>

The sequence diagram below illustrates a typical interaction between the various services. Sample sequence diagram for a typical flow of DIGIT Microservices.

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F238770250-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-Mfb8ehcimjt6ER7QOME%252F-MjIgmisnHwIZtDsYSNe%252F-MjIjnn2orGB4euQEf7C%252Fdigit_sequence_diagram.png%3Falt%3Dmedia%26token%3D2d3fda64-eb5a-4281-bc77-5a64dee5a7d7&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=c04d347c&#x26;sv=1" alt=""><figcaption></figcaption></figure>

## Application Structure

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>
