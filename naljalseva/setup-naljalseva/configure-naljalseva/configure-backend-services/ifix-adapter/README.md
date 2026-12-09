# iFIX Adapter

The purpose of the NalJalSeva IFIX adapter service is to push the demand, bill, and payment events to IFIX from the NalJalSeva.

### Overview <a href="#overview" id="overview"></a>

NalJalSeva IFIX adapter service is a wrapper for pushing data from the NalJalSeva to IFIX. When demand or payment is generated in the NalJalSeva system, the NalJalSeva IFIX adapter service listens to those topics and it calls the IFIX reference adapter service push API to publish the data to IFIX.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the configuration, make sure the following pre-requisites are met -

* _Java 8_
* Kafka
* Spring boot

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* Pushing demand, bill and payment events to the IFIX adapter

The following topics interact with the NalJalSeva IFIX adapter service - When we create demand for ws-services, then it sends an event as demand for IFIX. If it is expense demand, it sends the event as a bill for IFIX. If it is a ws-services payment, then it sends the event as a receipt for IFIX. If it is an expense payment, it sends the payment as an event for IFIX.

* naljalseva-create-demand
* naljalseva-update-demand
* egov.collection.payment-create

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

Deploy the following build.

* **ifix-adapter:v1.0.0-4e24064-14**

## Integration Details <a href="#integration" id="integration"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

NalJalSeva IFIX adapter is integrated with the IFIX Reference adaptor service. NalJalSeva IFIX adapter Application internally invokes the IFIX Reference adaptor service to push the data.

### Integration Steps <a href="#steps-to-integration" id="steps-to-integration"></a>

NalJalSeva IFIX adapter application triggers IFIX-reference-adapter/events/v1/\_push to push the demand, bill, and payment events from NalJalSeva to IFIX.
