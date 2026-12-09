# Rollout Dashboard

The NalJalSeva Rollout Dashboard Scripts gather data from the NalJalSeva database and services for the Metabase Rollout dashboard. This Python script transfers data daily from NalJalSeva to a database table, which is then used to create visual dashboards in Metabase.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the configuration, make sure the following pre-requisites are met -

* _Python 3.9_
* NalJalSeva DB
* NalJalseva user details who has access to MDMS service API
* NalJalSeva MDMS service access

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

Collects data on specific points and inserts it into the rollout dashboard table in the database. User Story details:

&#x20;[![](https://digit-discuss.atlassian.net/images/icons/issuetypes/story.svg)IFIX-485: \[1.0.1\] Rollout Dashboards on MetabaseQA SIGNOFF](https://digit-discuss.atlassian.net/browse/IFIX-485)

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

Deploy the following build -&#x20;

* **rollout-dashboard-cronjob:develop-2a8d6a44-3**

## Integration Details <a href="#integration" id="integration"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

NalJalSeva Rollout Dashboard is not directly integrated with any of the services except this scripts fetch the data from the MDMS service and NalJalSeva DB

Configure the username, tenantId, and password of the user for which mdms service access is available in the environment-specific yaml file in DevOps. Refer to the example below -

&#x20;[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">iFix-DevOps/mgramseva-qa.yaml at e471be940b88ccd8811b2dfb7a0e4187b0ec39cd · misdwss/iFix-DevOps](https://github.com/misdwss/iFix-DevOps/blob/e471be940b88ccd8811b2dfb7a0e4187b0ec39cd/deploy-as-code/helm/environments/mgramseva-qa.yaml#L224)

#### Steps to run locally <a href="#steps-to-run-locally" id="steps-to-run-locally"></a>

Follow the steps below to run this in the local environment.

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/LOCALSETUP.md at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/utilities/rollout-dashboard-cronjob/LOCALSETUP.md)

#### Loading to Metabase <a href="#loading-to-metabase" id="loading-to-metabase"></a>

The Python script inserts the data into the table “`roll_out_dashboard`“ in NalJalSevaDb for every run, it cleans the old data and creates new data.

This table has to be loaded into the metabase by adding NalJalSeva DB to the metabase.
