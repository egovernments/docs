# 🟢 Configure

## Objective

To ensure the **Complaint Management** functions smoothly across all interfaces—**citizen portal, mobile app, dashboards, and employee interfaces**—a set of core configurations must be completed **before deploying the service**.

***

## Configurations Needed&#x20;

Before deploying the `ccrs-services` application image, the following configurations and data must be **preloaded**:

1. [**Workflow Configuration**](workflow.md) **-** Define workflows for each stage of the complaint lifecycle (e.g., registration, assignment, resolution, closure).
2. [**Master Data (MDMS)**](master-data/) **-** Load necessary master data, including service definitions, complaint types, departments, roles, and ULB information.
3. [**Localisation Messages**](localisation.md) **-** Add translations for all UI labels, error messages, and service names across supported languages.
4. [**Persister Configuration**](persister.md) **-** Configure how and where data will be stored (PostgreSQL DB mappings for CMS-related actions).
5. [**SLA Configuration**](service-level-agreement-sla.md) **-** Establish service-level agreements for each complaint type and department to monitor and track resolution timelines.
6. [**IDGen Configuration**](id-generation-idgen.md) **-** Define ID formats for generating unique complaint IDs using the ID generation service.
7. [**Inbox**](inbox-v2-and-elastic-search.md) **&** [**Indexer Configuration**](indexer.md) **-** Configure inbox filters for employees and indexing settings for search and reporting.
8. [**Boundary Configuration**](boundary.md) **-** Load geospatial boundaries (e.g., wards, zones) to map complaints accurately to locations.
9. [**Google Maps** ](google-maps.md) **-** Configure Google Maps to pinpoint the exact location of the complaints.
10. [**WhatsApp Setup**](whatsapp-setup-guide.md) **-** Set up WhatsApp to enable users to raise or track complaints through this channel.
11. [**Common Configuration**](common-configuration-guidelines.md) **-** Configure your brand colours and logos as required.
