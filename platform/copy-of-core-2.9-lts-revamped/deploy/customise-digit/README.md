---
description: >-
  Extend DIGIT 3.0 by building platform images from source, using the client
  libraries, and developing your own services on the platform.
---

# Customise DIGIT

## Overview

This section is for developers who go beyond configuring DIGIT 3.0: building platform images from your own source, calling the platform from code, and building new domain services on top of it.

<figure><img src="../../.gitbook/assets/deploy-customise-readme-1.png" alt=""><figcaption></figcaption></figure>

A domain service built on DIGIT 3.0 owns its business logic and reuses the platform for identity, identifier (ID) generation, persistence through the registry, workflow, notifications, boundaries and files. The libraries on these pages make that reuse a matter of method calls:

<table><thead><tr><th width="412.95703125">You want to</th><th>Start with</th></tr></thead><tbody><tr><td>Change a platform service and run your own image</td><td>Build Images from Source</td></tr><tr><td>Call platform services from Java or Go, or give your service the platform's tenant, error and messaging conventions</td><td>Client Libraries</td></tr><tr><td>Build a new service on DIGIT 3.0 end to end</td><td>Develop a Service on DIGIT</td></tr></tbody></table>

Before you customise, make sure you can install and configure a standard environment: see Setup and Configure. For architectural guidance on new services, see Building Your Own Service.

### In this section

<table><thead><tr><th width="252.55078125">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="build-images-from-source.md">Build Images from Source</a></td><td>Build DIGIT 3.0 bundle images from the digit3 repository and use them in your deployment.</td></tr><tr><td><a href="client-libraries.md">Client Libraries</a></td><td>digit-client, tracer and tenant-migration for Java services, and the Go digit-library.</td></tr><tr><td><a href="build-a-service-on-digit.md">Develop a Service on DIGIT</a></td><td>Build a Spring Boot service on DIGIT 3.0 with the DIGIT command-line interface (CLI), generated code and the client library.</td></tr></tbody></table>
