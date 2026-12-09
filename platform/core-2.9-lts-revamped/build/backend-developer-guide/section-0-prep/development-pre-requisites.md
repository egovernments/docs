---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/backend-developer-guide/section-0-prep/development-pre-requisites
---

# Development Pre-requisites

## Checklist

Before starting development on top of DIGIT make sure:

* [x] To check out the [Development Pre-requisites Training Resources ](https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/pre-requisites-training-resources#backend-pre-requisites-tutorials)page to learn how to deploy the required tools.
* [x] DIGIT code from DIGIT-OSS, egov-mdms-data, configs etc.. has been forked from GitHub under your organization’s umbrella account.
* [x] You have access to the forked repositories from your GitHub user account. Note that the user account is different from the organization's account.
* [x] Access a DIGIT environment - FQDN, Access keys etc..The DIGIT environment can be a single VM setup for a development environment. Please refer to these docs for the installation of DIGIT.
* [x] Install DIGIT in a development environment (Single VM setup) by following the [quick setup guide](https://core.digit.org/guides/installation-guide/quick-setup).
* [x] It is recommended to deploy the following services in the development environment -
  * [User](../../core-services/user/)
  * [MDMS](../../core-services/mdms-v2-master-data-management-service/mdms-master-data-management-service/)
  * [Localization](../../core-services/location.md)
  * [Id-Gen](../../core-services/id-generation-service.md)
  * [URL-shortener](../../core-services/url-shortening-service.md)
  * [Workflow](../../core-services/workflow/)

Some of the above services can also be port-forwarded using Kubernetes to bypass user authentication.

* [x] Make sure the following DIGIT services are running in the local environment:
  * [Persister](../../core-services/persister-service/)
  * [Indexer ](../../core-services/indexer-service/)(optional)
  * [PDF Service](../../core-services/pdf-generation-service.md)
* [x] [CD/CI](../../../deploy/installation-guide/infrastructure-setup/ci-cd-set-up/) has been set up for DIGIT. This is a pre-requisite to deploying new DIGIT modules. CD/CI processes will be used to build and deploy the new module that will be developed.
* [x] [Design phase artefacts](design-inputs/)
* [x] In addition, knowledge of the following technologies is required for developing on DIGIT: (Refer to the [DIGIT Pre-requisites tutorials](https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/pre-requisites-training-resources#backend-pre-requisites-tutorials) for help with installing and deploying these tools)
  * Java/J2EE
  * Spring Boot
  * REST APIs and related concepts like path parameters, headers, JSON etc.
  * Git
  * PostgreSQL
  * Kafka
