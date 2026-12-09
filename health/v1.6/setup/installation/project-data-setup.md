# Project Data Setup

## Overview

This step involves the execution of the Postman collection for the minimum setup data required to run a campaign from the field worker app.

## Restart Zuul service

* Before you start loading the project data, execute the below command to restart the Zuul gateway.
* Check if all the services are up and running by using the following command:

```
kubectl get pods -n egov
```

<div align="left"><figure><img src="../../.gitbook/assets/Screenshot 2024-08-01 at 2.23.52 PM.png" alt="" width="375"><figcaption></figcaption></figure></div>

* If all the services are running with Ready 1/1, then restart the Zuul service by using the command given below:

```
kubectl delete pods {zuul-pod-name} -n egov
```

## Steps to Load Project Data

All file examples in this document refer to the default branches in the health campaign DevOps and configuration repositories for example purposes. If you have replaced these repositories with your fork or clone, refer to the same here.&#x20;

**Create an environment variable file and add the below variables in Postman:**

* Click on New, and Environment, then add the following variables:

<div align="left"><figure><img src="../../.gitbook/assets/Screenshot 2024-04-03 at 1.22.15 AM.png" alt="" width="375"><figcaption></figcaption></figure></div>

* **URL -** domain\_name provided in infra-as-code/terraform/sample-aws/input.yaml
  * e.g. https://{**domain\_name**}
* **tenantId** - mz
* **apiUserName** and **apiPassword** - newly created superuser credentials
* **startDate** and **endDate** in epoch format - [`epoch converter`](https://www.epochconverter.com/)&#x20;
*   **boundaryCode** -  use the default value (**VFTw0jbRf1y**) if Master data is unchanged <br>

    <div align="left"><figure><img src="../../.gitbook/assets/Screenshot 2024-04-03 at 11.42.14 AM.png" alt="" width="563"><figcaption></figcaption></figure></div>
* **Import the seed data script**

### Seed Data Postman Script

{% file src="../../.gitbook/assets/HCM seed.postman_collection (1).json" %}

* This collection includes all the scripts to create users, projects, staff, and product variants.
* Import the HCM setup script in Postman - [import guide](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/)
* Choose the new environment created in the environment tab:

![](../../.gitbook/assets/environment-editor-select-env-v10-20.jpg)

* Once the environment is selected, click on the imported HCM setup collection, click run:&#x20;

<div align="left"><figure><img src="../../.gitbook/assets/click on run.png" alt="" width="375"><figcaption></figcaption></figure></div>

<div align="left"><figure><img src="../../.gitbook/assets/Screenshot 2024-04-03 at 12.12.32 PM.png" alt="" width="375"><figcaption></figcaption></figure></div>

## **Loading Localisation**&#x20;

**Localisation is required to load and show data in different available languages. You can add localisation for English, French, and Portuguese languages by following the instructions given below. If only one specific language is required, download that language-specific collection and run it.**&#x20;

#### Prepare To Setup

* Create a port forward to the localisation pod by executing the below command:

```shell
kubectl port-forward svc/egov-localization -n egov 8080:8080
```

* Replace the **URL** variable in the Postman Environment to http://localhost:8080

#### **All Languages (English, French, Portuguese)**

* Define locale code for localeEnglish, localeFrench, and localePortuguese in the environment file.
  * localeEnglish - en\_MZ
  * localeFrench - fr\_MZ
  * localePortuguese - pt\_MZ
* **Download the below file for all localisations (English, French, and Portuguese) data to be loaded at once:**
* Import the downloaded file into Postman, select all language localisation collections, and click on run. See the screenshot below for reference:

{% file src="../../.gitbook/assets/Localisations V0.3 console.postman_collection.json" %}

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-15-35.png" alt=""><figcaption></figcaption></figure>



<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-15-48.png" alt=""><figcaption></figcaption></figure>

#### Instructions for installation of HCM in English

* **To add localisations specific to the English language only, download the file given below:**

Import the downloaded file into Postman, select the English collection, and click on run. See the screenshot below for reference:

{% file src="../../.gitbook/assets/V0.3 Console en_MZ.postman_collection.json" %}

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-03.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-13.png" alt=""><figcaption></figcaption></figure>

#### Instructions for installation of HCM in French

* **To add localisations specific to the French language only, download the file given below:**

{% file src="../../.gitbook/assets/Localization_Seed_French.postman_collection (7).json" %}

Import the downloaded file into Postman, select the French collection, and click on run. See the screenshot below for reference:

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-24.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-32.png" alt=""><figcaption></figcaption></figure>

#### Instructions for installation of HCM in Portuguese:

* **To add localisations specific to the Portuguese language only, download the file given below:**

{% file src="../../.gitbook/assets/Localization_Seed_Portuguese.postman_collection (4).json" %}
Portuguese Localisation Collection
{% endfile %}

Import the downloaded file into Postman, select the Portuguese collection, and click on run. See the screenshot below for reference:

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-44.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Screenshot from 2024-08-09 06-16-51.png" alt=""><figcaption></figcaption></figure>

### HCM Console:

Refer to the HCM Console [User manual](https://egov-digit.gitbook.io/hcm-console/product-specification/setup-campaigns/user-manual) to set up a Campaign through HCM Console.

Help Section:

1. Ensure that the Filestore Service is running properly. If it's not, refer to this [link](https://health.digit.org/setup/installation/install-using-github-actions-in-aws#to-enable-filestore-service) for troubleshooting.
2. Create new products and use them when configuring delivery rules. Avoid using default values in the quick setup flow. Delete the default resources, click on "Add Resources," and then select the items you want to deliver.

<figure><img src="../../.gitbook/assets/Screenshot 2024-08-20 at 9.54.26 AM.png" alt=""><figcaption></figcaption></figure>
