# Reference Architecture

## Overview

This section documents License & Permits (LnP), the reference implementation of a public service built on DIGIT 3.0. It is for architects and developers who want to see how a complete domain application uses the platform, and for teams designing their own service on DIGIT.

#### What a reference implementation is

A reference implementation is a working, end-to-end application that shows how the platform is meant to be used. It is not a template to copy as is; it demonstrates a pattern:

* **A domain user interface (UI)** presents the user journey.
* **A domain backend** owns the business operation: it authorises the action, validates the data and applies domain rules.
* **Selected platform services** supply the supporting capabilities: identity, geography, workflow, fees, documents, credentials and notifications.

The main business path is always **domain UI → domain backend → selected platform application programming interfaces (APIs)**. The UI may call some platform APIs directly for configuration, reference data, payment initiation and read views, where API permissions allow it, but those calls never replace backend validation of business actions.

#### Why License & Permits

Licensing exercises almost every part of the platform in one journey. A citizen applies for a licence or permit; the application needs identity, applicant and institution records, geography, supporting documents, a configurable workflow with staff review, fee calculation and online payment, and finally an issued certificate as a Portable Document Format (PDF) and a verifiable credential. Administrators configure each licence type without code, and employees are provisioned with the right roles.

LnP models licences, permits, certificates, registrations and no-objection certificates as **configurable certificate types**. A `certificateTypeCode` selects the form, category tree, geography, workflow, fee rules, PDF template and credential type for an application. New licence or permit types are therefore configuration, not code.

The source is public at [digitnxt/license-certificate](https://github.com/digitnxt/license-certificate) (branch `dev`).

### How LnP maps onto DIGIT 3.0

<figure><img src="../../.gitbook/assets/design-reference-architecture-readme-1.png" alt=""><figcaption></figcaption></figure>

<table><thead><tr><th width="318.0625">LnP concern</th><th>Provided by</th></tr></thead><tbody><tr><td>Tenant, realm and first user</td><td>Platform: Account and Keycloak</td></tr><tr><td>Licence and permit types, applications, drafts, lifecycle</td><td>LnP: License backend</td></tr><tr><td>Form, checklist and UI schemas</td><td>LnP: Schema Registry</td></tr><tr><td>Fee rules and estimates</td><td>LnP: Calculator, which creates demands and bills in platform Billing</td></tr><tr><td>Applicants and representatives</td><td>Platform: Individual</td></tr><tr><td>Institutions</td><td>Platform: Registry</td></tr><tr><td>Geography</td><td>Platform: Boundary</td></tr><tr><td>Documents</td><td>Platform: File Store</td></tr><tr><td>Application and certificate numbers</td><td>Platform: ID Generation</td></tr><tr><td>Review process</td><td>Platform: Workflow</td></tr><tr><td>Payment</td><td>Platform: Billing and Payment Gateway, with a Kafka payment event back to LnP</td></tr><tr><td>Issued certificate</td><td>LnP: PDF service, stored in platform File Store</td></tr><tr><td>Verifiable credential</td><td>LnP: Credential service, signing through walt.id and Vault Transit</td></tr><tr><td>Themes, menus and UI actions</td><td>Platform: Master Data Management Service (MDMS)</td></tr><tr><td>Labels and messages</td><td>Platform: Localization</td></tr><tr><td>Staff</td><td>Platform: Employee, Individual and Keycloak</td></tr></tbody></table>

{% hint style="info" %}
**Note:** LnP uses the platform selectively. A new domain should connect only the services its operations need; following the pattern does not mean every domain uses every service.
{% endhint %}

### In this section

<table><thead><tr><th width="230.43359375">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="license-and-permits-solution-architecture.md">LnP: Solution Architecture</a></td><td>Layered architecture, deployment view, portals and the backend with its supporting services.</td></tr><tr><td><a href="license-and-permits-components.md">LnP: Components</a></td><td>Each component's responsibilities, interfaces and the platform services it depends on.</td></tr><tr><td><a href="license-and-permits-key-flows.md">LnP: Key Flows</a></td><td>Onboarding, configuration, the citizen journey, payment, issuance and validation, step by step.</td></tr><tr><td><a href="license-and-permits-platform-integration.md">LnP: Platform Integration</a></td><td>Exactly which DIGIT 3.0 APIs, Kong routes, Keycloak policies and events LnP uses.</td></tr><tr><td><a href="build-your-own-service.md">Build Your Own Service</a></td><td>The generalised pattern and a checklist for designing a new service on DIGIT 3.0.</td></tr></tbody></table>

To install LnP on a running DIGIT 3.0 cluster, see Deploy License & Permits.
