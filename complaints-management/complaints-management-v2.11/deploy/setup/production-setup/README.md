---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/setup/production-setup
---

# Production Setup

## Overview

This section covers the full production setup flow for DIGIT Complaints Management. Start with infrastructure provisioning, move to CMS deployment, then complete data setup, validation, and first access checks.

### Key topics

* [Setup Infrastructure](setup-infrastructure/) for environment provisioning on your target platform:
  * [Amazon Web Services (AWS)](setup-infrastructure/amazon-web-services-aws.md)
  * [Azure](setup-infrastructure/azure.md)
  * [Google Cloud Provider (GCP)](setup-infrastructure/google-cloud-provider-gcp.md)
  * [On Premise](setup-infrastructure/on-premise/)
* [Deploy CMS](deploy-complaints-management/) for application configuration, secrets, deployment, and verification.
* [Data Setup](deploy-complaints-management/data-setup.md) for loading tenant, boundary, complaint, and employee data.
* [Unified Approach](deploy-complaints-management/unified-approach/) for an end-to-end notebook-based data onboarding flow.
* [Alternative Approach](deploy-complaints-management/alternative-approach/) for a phased setup using separate notebooks.
* [Error Handling](deploy-complaints-management/error-handling.md) for troubleshooting upload and processing failures.

Use the topics in the given order if you are setting up a new production environment.
