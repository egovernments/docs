---
description: The pre-requisites for deploying on Azure
---

# Azure Pre-requisites

## Overview

The Azure Kubernetes Service (AKS) is one of the Azure services for deploying, managing and scaling any distributed and containerised workloads. Here, we can provision the AKS cluster on Azure from the ground up using **Terraform** **(**&#x69;nfra-as-code) and then deploy the DIGIT platform services as config-as-code using **Helm**.

{% hint style="info" %}
**Before you start**

The install creates Azure resources that cost money while they run (AKS nodes, PostgreSQL, a load balancer and storage). Use a subscription you are allowed to spend on, and remove the installation when you no longer need it (see [Removing the installation](steps.md#removing-the-installation)).
{% endhint %}

## **Pre-requisites**​

* A GitHub account to fork the repositories and run the workflow.
* An Azure subscription and a service principal on it (client ID, client secret, tenant ID, subscription ID). See step 1.
* The Azure CLI (`az`) and kubectl on your machine.
* A domain or subdomain you can add DNS records for.
* Postman, for API testing after the install (optional).
* The `project-factory` secret value from the DevOps team or HCM Product Engineering (needed after the install).
