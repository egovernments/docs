# Services

## Overview

This section covers the core platform services used by DIGIT Complaint Management. These services handle configuration, notification preferences, and event-driven notification delivery.

Use this section to understand each service's role, APIs, data model, and setup requirements.

## Services List

Select a service to explore its architecture, APIs, data model, and setup.

<table data-view="cards"><thead><tr><th>Service</th><th data-card-target data-type="content-ref">Link</th></tr></thead><tbody><tr><td><strong>Config Service</strong><br>Tenant-scoped configuration with schema validation, unique constraints, and secure handling of sensitive fields.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/services/config-service">Config Service</a></td></tr><tr><td><strong>User Preferences Service</strong><br>Manages user consent and preferred language for WhatsApp, SMS, and email notifications.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/services/user-preferences-service">User Preferences Service</a></td></tr><tr><td><strong>Novu Bridge Service</strong><br>Consumes domain events, resolves templates and providers, checks consent, and triggers notifications through Novu.</td><td><a href="https://app.gitbook.com/s/jXXjB2bSqCC6E6B5s39Y/design/architecture/services/novu-bridge-service">Novu Bridge Service</a></td></tr></tbody></table>
