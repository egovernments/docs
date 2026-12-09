# Approach & Concept

#### What is Public Service Delivery?

Public service delivery encompasses the systems and processes through which governments provide essential services to citizens—such as water, sanitation, healthcare, education, welfare, and civil registration. From a citizen perspective, it represents the primary touchpoint with government, where public needs are addressed through efficient, user-friendly interactions that minimise bureaucracy and maximise value.

Citizens typically interact with public services through key stages of a journey:

1. **Discovery** - Finding and learning about available services
2. **Information** - Understanding eligibility, requirements, and processes
3. **Application** - Submitting service requests and required information
4. **Documentation** - Uploading supporting documents and evidence
5. **Payment** - Paying applicable fees
6. **Tracking** - Monitoring application status and progress
7. **Communication** - Receiving notifications and updates
8. **Fulfilment** - Receiving the service outcome or benefit
9. **Feedback** - Providing input on service quality
10. **Post-delivery** - Accessing certificates, renewals, or follow-up services

When delivered effectively, these services improve well-being, equity, and public trust.

#### Challenges in Public Service Delivery Digitisation

Governments around the world have made significant strides in digitising public service delivery. However, most early systems were siloed vertical applications or monolithic ERP implementations. While they addressed immediate needs, they introduced long-term challenges:

* Fragmented data requiring citizens to repeatedly provide the same information
* Disconnected tools forcing government employees to navigate multiple systems
* Lack of real-time visibility for administrators to monitor service delivery
* Rigid, unscalable architectures with high vendor lock-in

Access to public services remains uneven—especially for marginalised communities—due to manual processes, complex bureaucracy, and limited transparency. Citizens often face multiple barriers, including:

* Inconsistent information across different government channels
* Cumbersome application processes requiring multiple in-person visits
* Limited visibility into application status and decision-making
* Difficulty accessing services in their preferred language or format
* Lack of accessible options for persons with disabilities

#### Why DIGIT: A New Approach to Digital Public Service Delivery

DIGIT represents a new phase of digital transformation—one that is modular, interoperable, and citizen-centric. It enables governments to build inclusive, accessible, and accountable digital infrastructure for public service delivery.

With DIGIT, governments can:

* Deliver services through a common infrastructure, reducing duplication
* Create unified citizen interfaces that simplify discovery and access
* Implement digital workflows that increase transparency and efficiency
* Adopt open standards that promote ecosystem collaboration
* Deploy configurable components that support local adaptation
* Reuse data and processes across departments
* Support inclusive service access in multiple languages and formats
* Monitor operations in real-time and make data-driven decisions

Its suite of backend services and frontend applications is modular, configurable, and extensible—allowing local customisation while preserving platform consistency. DIGIT helps governments modernise service delivery processes through integrated digital infrastructure, streamlined workflows, and citizen-friendly interfaces.

### Platform & Products

DIGIT 3.0 separates the **platform** from the **products** built on it:

* **The platform** is the catalogue of shared services described in [Services](../design/services/). It is installed once per environment and configured per tenant.
* **Products** are business applications, such as License & Permits, that compose platform services with their own domain logic and user interfaces. They are deployed alongside the platform and never modify it.

[License & Permits](../design/reference-architecture/license-and-permits-solution-architecture.md) is the reference implementation: a complete product built on DIGIT 3.0, documented as a pattern you can follow for your own services.
