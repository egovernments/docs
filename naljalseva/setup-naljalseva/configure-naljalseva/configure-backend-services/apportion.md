# Apportion

Apportion service is used to apportion the amount paid against a bill among the different tax heads based on the implemented algorithm. The default algorithm uses the order of the tax head to apportion, the tax head with the lowest order is apportioned off first while the highest-order tax head is apportioned last.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the documentation, make sure the following pre-requisites are met -

* _Java 8_
* The Kafka server is up and running
* egov-persister service is running and has an apportioned persister configuration path added to it
* PSQL server is running and a database is created to store apportion audit data

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* Apportion payment in tax heads of bill
* Apportion advance amount in tax heads of demand during demand creation

<table><thead><tr><th width="300">Environment variables</th><th>Description</th></tr></thead><tbody><tr><td>egov.apportion.default.value.order</td><td>If set to true will apportion of negative amount first irrespective of tax head order</td></tr></tbody></table>

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

1. Deploy the latest version of the egov-apportion-service service
2. Add apportion persister yaml path in persister configuration

## Configuration Details <a href="#configuration-details" id="configuration-details"></a>

There is no separate configuration required. The TaxHead master that is configured in the billing service is only used

## Integration Details <a href="#integration-details" id="integration-details"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

Any payment service which wants to divide the paid amount into different tax head buckets can integrate with the apportion service.

### Integration Benefits <a href="#integration-benefits" id="integration-benefits"></a>

* Apportions amount in tax heads

### Integration Steps <a href="#integration-steps" id="integration-steps"></a>

1. To integrate, the host of egov-apportion-service should be overwritten in the helm chart
2. /apportion-service/v2/bill/\_apportion should be called to apportion the bill
3. /apportion-service/v2/demand/\_apportion should be called to apportion advance amount in demands

## Reference Docs <a href="#reference-docs" id="reference-docs"></a>

### **Doc Links**

<table><thead><tr><th width="223">Title</th><th>Link</th></tr></thead><tbody><tr><td>Collection Service</td><td><a href="https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1620574288">https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1620574288</a></td></tr><tr><td>Billing Service</td><td><a href="https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1620672528">https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1620672528</a></td></tr><tr><td>API Swagger Documentation</td><td></td></tr></tbody></table>

### **API List**

<table><thead><tr><th width="288">Title</th><th>Link</th></tr></thead><tbody><tr><td><em>/apportion-service/v2/bill/_apportion</em></td><td><a href="https://www.getpostman.com/collections/142983a40e95da157b45">https://www.getpostman.com/collections/142983a40e95da157b45</a></td></tr><tr><td><em>/apportion-service/v2/demand/_apportion</em></td><td><a href="https://www.getpostman.com/collections/142983a40e95da157b45">https://www.getpostman.com/collections/142983a40e95da157b45</a></td></tr></tbody></table>

_(Note: All the APIs are in the same Postman collection therefore the same link is added in each row)_
