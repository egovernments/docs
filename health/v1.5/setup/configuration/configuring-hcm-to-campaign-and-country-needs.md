# Configuring HCM to Campaign and Country Needs

## Overview

This document will cover the steps to configure HCM for a campaign. Every new campaign in a country or province will ideally require a few configurations to be done on the basic HCM application to cater to the exact needs of the campaign.

## Steps for configuring HCM to campaign and country needs

First, the application must be installed using the procedure mentioned [here](https://health.digit.org/setup/installation/install-using-github-actions-in-aws). For easy installation, you may refer to [this](https://drive.google.com/drive/folders/1IiUipCq2pvQsd1A4s8r9ki5O_M9qAdPG?usp=sharing) video. Once the application is installed, you will have access to the admin console and workbench using which a campaign can be configured to the needs of the country and campaign.

1. Loading of new boundary hierarchy/boundary

&#x20;       a. Each country will have its boundary hierarchy, which must be configured using the console/workbench feature. Refer to the [documentation](https://egov-digit.gitbook.io/0.1/technology/architecture/services/hcm-console-web/boundary-bulk-upload) for doing this. The login URL will be the \<domain configured during the installation>/workbench-ui/employee/user/language-selection

&#x20;       b. After the hierarchy has been configured, the boundary master data will be uploaded.

2. Setting up a campaign and related master data using the HCM Console

&#x20;       a. Refer to [this](https://egov-digit.gitbook.io/0.1/product-specification/setup-campaigns/user-manual) document for using the console for campaign setup

&#x20;       b. Set up users for various roles

&#x20;       c. Set up all other masters for HCM

3. Setting up the configuration parameters for the HCM app

&#x20;       a. Using the workbench link, configure the parameters per the [instructions](https://egov-digit.gitbook.io/hcm-console/v/0.1/setup/configuration).

4. Changing the labels and messages as per the campaign needs

&#x20;       a. Login to the workbench URL, select the localisation option and appropriately change the values for the keys. Refer to [this](https://workbench.digit.org/) document for instructions.

&#x20;       b. These localisation changes will apply to both the web and the mobile application.

5. Making the APK as per the new configuration

&#x20;       a. Once the master data and language configuration, including loading of values are done, you are ready to make an APK.

&#x20;       b. Follow the steps mentioned [here](https://health.digit.org/setup/installation/setup-mobile-app) to make the APK which can then be installed on your Android device.

5. Installing the APK on a device and making it ready for use

&#x20;       a. Once the APK is made, it can be downloaded and installed on the device.

&#x20;       b. Enable the permissions to run background services.

&#x20;       c. Enable the permission to access the camera.

&#x20;       d. Enable location permissions.

&#x20;       e. Check for the other recommended prerequisites mentioned below

&#x20;            i. ​​RAM: Recommended is 6GB and minimum is 4GB.

&#x20;            ii. Processor: Octa-core processors.

&#x20;            iii. Battery: Minimum 5000 mAh. The higher the mAh, the better it is. Battery consumption is heavily dependent upon phone searching, network searching, and GPS usage.

&#x20;           iv. Screen: Generally the bigger the better for the field teams, but a minimum 6.5-inch screen size is recommended.

&#x20;            v. Storage: Minimum 32 GB. Typically 4 GB or 6GB RAM phones are available with more than 32 GB storage.

7. Login to the new application on the device

&#x20;      a. Click on the icon with the name HCM <img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfXr6zxntO4fsAt0yMUKtaINPZDhgAuUxQodhJLPzYYi9Nhrh3oL5tbiRkgh3bAbCggbWSfeSxbt7NVkPUFyQkB6vYAW3iVSM43rrnKfLiSQgancHf6wVyJPDNO9r-0svn0Szx9QqXqlj2gD8zRrQAQzBbP?key=1Q9Jrt6aonIiZiDzq3PkEQ" alt="" data-size="line">to open the application.

&#x20;      b. Login using the user credentials created using the console.

8. Login to the web application

log in        a. Using the domain URL configured while installing, you should be able to log in to the web application.

&#x20;       b. Select the language of your choice.

&#x20;       c. You can use the user credentials configured using the console.

&#x20;       d. Once logged in you can see the menu options are per the roles assigned to this user.

9. Configuring Dashboard

&#x20;       a. Kibana will be installed as part of the installation. Visualisations relevant to the campaign can be added to the dashboard by following the steps mentioned [here](https://health.digit.org/setup/installation/setup-kibana-dashboard).

&#x20;      b. Follow the Kibana help documents for adding new charts and graphs.

&#x20;      c. You should be able to log in to the web application using the dashboard role the user created as part of Step 1.
