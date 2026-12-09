---
description: Installation steps for DIGIT HCM
---

# Installation

### DIGIT HCM Installation:

The DIGIT HCM installation comprises five steps to create a new production-ready server that can be scaled on demand. The installation process is currently supported only for AWS. However, support for other cloud platforms such as Azure and GCP will be available in the future.

**Step 1:** [**Execute GitHub Action for installation**](install-using-github-actions-in-aws.md): Execute a GitHub action for the installation process.&#x20;

**Step 2**: [**Execute the System Data Setup**](system-data-setup.md): Execute this setup to load system-required data.

**Step 3:** [**Execute the Project Data Setup**](project-data-setup.md): Execute the minimum setup data required to run a campaign.

**Step 4:** [**Generating the APK for the Server**](setup-mobile-app.md): Generate the APK pointing to the server as mentioned above.

**Step 5:** [**Kibana Dashboard Setup**](setup-kibana-dashboard/)**:** To create and configure health campaign dashboards in a different space within Kibana.



### **DIGIT HCM Cleanup:**&#x20;

After completing the HCM Installation, if you want to uninstall/destroy the server, follow the steps mentioned in [**Server Cleanup**](server-cleanup.md).

