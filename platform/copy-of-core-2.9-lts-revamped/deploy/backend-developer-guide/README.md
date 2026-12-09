# Backend Developer Guide

This guide provides detailed steps for developers to create a new microservice on top of DIGIT 3.0. At the end of this guide, you will be able to run the [CMS module](https://github.com/digitnxt/digit3/tree/11b02a69a501282acceea9c93172ff584025c12a/pgrown3.0_copy) provided and test it out locally.

**Steps to create a microservice:**

* Set up your development environment
* Configure DIGIT services using [DIGIT CLI](https://github.com/digitnxt/digit3/tree/de5d714c59919e61e68a83072badde6f4b2a0ae4/tools/digit-cli)
* Develop the registries, services, and APIs for the module described in the [Design Guide](https://docs.digit.org/digit-ui)
* Integrate with an existing DIGIT environment and re-use a lot of the common services using [DIGIT Client Library](https://github.com/digitnxt/digit3/tree/de5d714c59919e61e68a83072badde6f4b2a0ae4/src/libraries/digit-client)
* Test the new module

The guide is divided into multiple sections for ease of use. Click on the section cards below to follow the development steps.

Please note that you can complete step 2 using an LLM or any other method you prefer.

<table data-view="cards"><thead><tr><th>Section</th><th>Description</th></tr></thead><tbody><tr><td><a href="step-0-system-setup.md"><strong>Section 0: System Setup</strong></a></td><td>Learn all about the development pre-requisites, design inputs, and environment setup</td></tr><tr><td><a href="step-1.-deploy-digit.md"><strong>Section 1: Deploy DIGIT</strong></a></td><td>Deploy DIGIT across local developer machines and production or sandbox environments.</td></tr><tr><td><a href="step-2-configure-digit-services.md"><strong>Section 2: Configure DIGIT Services</strong></a></td><td>Configure the account, users, roles and all the DIGIT service templates needed for this PGR module using DIGIT CLI.</td></tr><tr><td><a href="step-3-generate-project.md"><strong>Section 3: Generate Project</strong></a></td><td>Generate most of your spring boot project in (almost) 1 click!</td></tr><tr><td><a href="step-4-fill-logic-in-controller-layer.md"><strong>Section 4: Fill the logic in Controller Layer</strong></a></td><td>Converting the generated controller stub to a complete controller layer</td></tr><tr><td><a href="step-5-create-service-layer.md"><strong>Section 5: Creating Service Layer</strong></a></td><td>Creating the service implementation logic.</td></tr><tr><td><a href="step-6-create-validation-layer.md"><strong>Section 6: Creating Validation Layer</strong></a></td><td>This layer performs checks that depend on external platform data, such as boundaries or file references.</td></tr><tr><td><a href="step-7-create-client-layer.md"><strong>Section 7: Creating Client Layer</strong></a></td><td>The client layer turns platform integrations into simple method calls.</td></tr><tr><td><a href="step-8-run-application.md"><strong>Section 8: Run and Test your module</strong></a></td><td>Test run the built application in the local environment.</td></tr></tbody></table>

Access the sample CMS module [here](https://github.com/digitnxt/digit3/tree/11b02a69a501282acceea9c93172ff584025c12a/pgrown3.0_copy). Download and run this in the local environment.
