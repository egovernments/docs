---
metaLinks:
  alternates:
    - https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/implementation-guide
---

# Implementation Guide

### Reimagine & build for new domains on the DIGIT platform

1. Install the DIGIT core using the [Installation Guide](../deploy/installation-guide/). Customising the DIGIT core platform components is not recommended. Please raise issues or PRs for bug fixes on the [DIGIT discussion board.](https://github.com/egovernments/Digit-Core/discussions)
2. Deploy the DIGIT UI build from the [published service build updates](../introducing-digit/releases/digit-2.9.2/service-build-updates.md).
3. Verify the deployment by setting up the Complaints Management application (optional). Or ensure that all services are running in the Kubernetes cluster.
4. Verify that the Citizen portal is available at `<hostname>/digit-ui/citizen`.
5. Verify that the Employee portal is available at `<hostname>/digit-ui/employee`.
6. For further customisations of existing DIGIT UI modules or to build new modules, please fork the latest [release tag](https://github.com/egovernments/DIGIT-Frontend/tags) from the [DIGIT-Frontend](https://github.com/egovernments/DIGIT-Frontend) repository. Check the [service build updates](../introducing-digit/releases/digit-2.9.2/service-build-updates.md) page for a description of the UI releases to pick the appropriate release.
7. If you are building a new domain on the DIGIT platform, start with a clean slate with only basic UI modules. Fork the [quick start tag](https://github.com/egovernments/DIGIT-Frontend/releases/tag/quick-start-v1.0) from [DIGIT-Frontend](https://github.com/egovernments/DIGIT-Frontend). Start adding new UI modules as folders within the [micro-ui-internals folder](https://github.com/egovernments/DIGIT-Frontend/tree/master/micro-ui/web/micro-ui-internals).
