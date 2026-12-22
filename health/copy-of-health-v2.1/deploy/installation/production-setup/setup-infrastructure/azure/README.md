---
description: Provision infra for DIGIT HCM on Azure using Terraform
---

# Azure

## Overview

This guide installs HCM (DIGIT Health v2.2) on Azure with a GitHub Actions workflow. You prepare a few things in Azure and GitHub, edit three files in your fork, and push. The workflow then creates an AKS cluster, a PostgreSQL database and the network with Terraform, and deploys DIGIT on it.

{% hint style="info" %}
**Before you start:** The install creates Azure resources that cost money while they run (AKS nodes, PostgreSQL, a load balancer and storage). Use a subscription you are allowed to spend on, and remove the installation when you no longer need it (see [Removing the installation](steps.md#removing-the-installation)).
{% endhint %}

[Azure Kubernetes Service (AKS)](https://docs.microsoft.com/en-us/azure/aks/) manages your hosted Kubernetes environment. AKS enables you to deploy and manage containerised applications without requiring container orchestration expertise. AKS also enables you to do many common maintenance operations without taking your app offline. These operations include provisioning, upgrading, and scaling resources on demand.

<figure><img src="../../../../../.gitbook/assets/image (485).png" alt=""><figcaption></figcaption></figure>

## Installation Steps

{% content-ref url="azure-pre-requisites.md" %}
[azure-pre-requisites.md](azure-pre-requisites.md)
{% endcontent-ref %}

{% content-ref url="steps.md" %}
[steps.md](steps.md)
{% endcontent-ref %}
