---
description: CMS Data Loader – Technical Implementation & Usage Guide
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/setup/production-setup/deploy-complaints-management/data-setup
---

# Data Setup

## Overview

This section describes the post-deployment data setup process for the DIGIT CMS module using Jupyter Notebook. It serves as a comprehensive guide to help implementation teams prepare and configure the required master data after the CMS module deployment.

The section :

* An overview of all master data that must be collected as part of CMS implementation
* Standard data collection templates, including sample/default values for reference
* A detailed list of attributes for each master, along with the expected data types and formats
* Detailed, step-by-step instructions to ingest the collected master data into the DIGIT CMS system, following the required order of execution.

This setup is designed to improve usability and make the system configuration process straightforward and intuitive.

{% hint style="info" %}
**Note:** The data setup process should be performed from the user’s local machine or VM.
{% endhint %}

***

## Pre-requisites

* Ensure that a **registered domain name** is available for the CMS application.
* Ensure you have the admin user credentials with the root tenant ID mapped. This will be created as part of the deployment.
* Python needs to be [installed](https://www.python.org/downloads/).
* Jupyter Notebook should be installed on [Linux](https://jupyter.org/install), [macOS](https://jupyter.org/install), and [Windows](https://www.geeksforgeeks.org/installation-guide/install-jupyter-notebook-in-windows/).
* Ensure that Jupyter Notebook is up and running.

## Steps

The data-loading process is divided into four major phases:

How the templates are phased out, based on the order data needed to be pushed and later the master data required in the other master.

* **Load Tenant and Branding Information** – Creates city/ULB records and configures header logo, footer logo, login page background image, and state emblem
* **Upload Boundary Master** – Defines administrative hierarchy (City → Zone → Ward → Block → Locality)
* **Upload Common Master** – Creates departments, designations, and complaint types with SLA definitions
* **Upload Employee Master** – Creates employee accounts with role assignments and jurisdiction mappings

Each phase implements three layers of validation to ensure data accuracy, consistency, and schema compliance.

### Setup CMS Notebooks

This section explains how to clone the Complaints Management repository and run the DataLoader.ipynb notebook locally.

{% stepper %}
{% step %}
### Clone the Repository

Run the following command in Terminal (macOS/Linux) or PowerShell/Command Prompt (Windows):

```
git clone https://github.com/egovernments/Citizen-Complaint-Resolution-System.git
```

After cloning, navigate to the Data Loader directory:

```
cd Citizen-Complaint-Resolution-System/utilities/crs_dataloader
git checkout  pgr-data-loader 

```
{% endstep %}

{% step %}
### Verify Jupyter Installation

Ensure Jupyter is installed:

`jupyter --version`

If not installed, refer to the [Before You Begin](data-setup.md#pre-requisites) section for installation instructions.

![](<../../../../.gitbook/assets/unknown (7).png>)
{% endstep %}

{% step %}
### Launch Jupyter Notebook

Start Jupyter Notebook:

`jupyter notebook (or) jupyter labs`

A browser window will open at:

`http://localhost:8888/tree`

![](<../../../../.gitbook/assets/unknown (8).png>)

Navigate to Citizen-Complaint-Resolution-System/utilities/crs\_dataloader and open DataLoader.ipynb

![](<../../../../.gitbook/assets/unknown (9).png>)
{% endstep %}

{% step %}
### Run the Data Loader Notebook

* Open the notebook.
* Review the notebook sections.
* Read the instructions
* Execute each cell in sequence using Shift + Enter.
* Provide any required inputs (tenant, file paths, etc.).
* Validate output logs as the loader processes data.

![](<../../../../.gitbook/assets/unknown (10).png>)
{% endstep %}
{% endstepper %}

## Next Steps

This section completes the setup, execution, and maintenance workflow for running the Data Loader notebook locally.

Once setup is complete, proceed based on your chosen approach:

<table><thead><tr><th width="254.66015625">Your Approach</th><th>Next Section</th></tr></thead><tbody><tr><td>Unified (DataLoader.ipynb)</td><td><p>User Guide → Step 1: Login</p><p><a href="unified-approach/">CMS Data Loader – Technical Implementation &#x26; Usage Guide</a></p></td></tr><tr><td>Notebook-wise (3 notebooks)</td><td><p>Alternative Method → Notebook 1: Tenant and Common Masters</p><p><a href="alternative-approach/">CMS Data Loader – Technical Implementation &#x26; Usage Guide</a></p></td></tr></tbody></table>
