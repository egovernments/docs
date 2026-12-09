---
description: >-
  Everything you need to confirm, provision, and decide before running a single
  deployment command
---

# Pre-requisites

This page details the steps to deploy the core DIGIT platform services and reference applications.

The steps here can be used to deploy:

* DIGIT core platform services
* Public Grievance & Redressal module
* Trade Licence module
* Property Tax module
* Water & Sewerage module or any other DIGIT modules.

### **Pre-requisites** <a href="#pre-requisites" id="pre-requisites"></a>

1. DIGIT uses [golang](https://golang.org/doc/install#download) (required v1.13.3) automated scripts to deploy the builds onto Kubernetes - [Linux](https://golang.org/dl/go1.13.3.linux-amd64.tar.gz) or [Windows](https://golang.org/dl/go1.13.3.windows-amd64.msi) or [Mac](https://golang.org/dl/go1.13.3.darwin-amd64.pkg)
2. All DIGIT services are packaged using Helm charts - [Installing Helm](https://helm.sh/docs/intro/install/)
3. [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) is a CLI to connect to the Kubernetes cluster from your machine
4. Install [CURL](https://help.ubidots.com/en/articles/2165289-learn-how-to-install-run-curl-on-windows-macosx-linux) for making API calls
5. [Install VisualStudio](https://code.visualstudio.com/download) IDE Code for better code/configuration editing capabilities
6. [Install Postman](https://www.postman.com/downloads/) to run digit bootstrap scripts

### Run Deployer <a href="#run-deployer" id="run-deployer"></a>

Once all the deployment configs are ready, run the command given below. Input the necessary details as prompted on the screen, and the interactive installer will take care of the rest.

Run the egov-deployer golang script from the [DIGIT-Devops repo](https://github.com/egovernments/DIGIT-DevOps).

```
root@ip:# cd DIGIT-DevOps/deploy-as-code/deployer

root@ip:# go run standalone_installer.go

#Be prepared for the following questions
1. Do you have the Kubernetes Setup?
2. Provide the path of the intended env kubeconfig file
3. Which version of the DIGIT do you want to install
4. Which DIGIT Modules will you choose to install (Choose PGR)
5. All done, now do you want to preview the deployment manifests 
6. Are you good to proceed with the DIGIT Installation

All Done.
```

All done, wait and watch for 10 min. The DIGIT setup is complete, and the application will run on the URL.

{% hint style="info" %}
**Note:**

* <mark style="color:$danger;">**If you do not have your domain yet, you can edit the host file entries and map the nginx-ingress-service load balancer id like below**</mark>
  * <mark style="color:$danger;">**When you find it, add the following lines to the host file, save and close it.**</mark>
  * <mark style="color:$danger;">**`aws-load-balancer-id digit.try.com`**</mark>
* <mark style="color:$danger;">**If you have a GoDaddy account or similar and DNS records edit access, you can map the load balancer ID to the desired DNS. Create a**</mark> [<mark style="color:$danger;">**cname**</mark>](https://in.godaddy.com/help/add-a-cname-record-19236) <mark style="color:$danger;">**record with the load balancer ID and domain.**</mark>
{% endhint %}

You can now test the DIGIT application status in the command prompt/terminal using the command below.

```
curl -Is https://digit.try.com/employee/login |  head -n 1

OutPut:
HTTP/2 200
```
