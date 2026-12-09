# mGramSeva iFIX Adapter Service

## Overview <a href="#overview" id="overview"></a>

Ifix-Adapter is a system that works as a mediator between iFIX and its clients. This system will receive requests from the client system and convert the data in the iFIX required format This document contains the details on how to set up the iFIX-adapter service and describes the functionalities it supports. It supports multiple events (Event Array) in a single request.

## Pre-requisites <a href="#pre-requisites." id="pre-requisites."></a>

Before you proceed with the configuration, make sure the following pre-requisites are met -

* _Java 8_
* The Kafka server is up and running
* The PSQL server is running
* Redis
* The following services should be up and running:
  * Client Service Like mgramseva-ifix-adapter
  * Target service IFIX- fiscal-event-service
  * Target Service IFIX-keycloak
  * Adapter master data service

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* IFIX client requests are pushed to IFIX.
* The authentication token is fetched from keycloak and cached. Token is re-fetched 5 minutes before expiry.
* project\_id from request data is getting treated as Department Entity Code to fetch Department Entity.
* COA Code fetched from COA Mapping table by client code and cached it in Redis Server.
* Every push to IFIX is recorded in the table with HTTP status
  * status series 200 considered success
  * status 400 are marked client error
* It collects projectId form request data, treats it as department\_entity\_code and calls search API to Department Entity Service. It always expects it will receive only one Department Entity against a single department\_entity\_code, if it finds multiple raises an error message.
* One project can have multiple department entities but vice-versa cannot be true. In case of multiple projects for one department entity - the system will raise an error message.

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

Deploy the latest version of the ifix-reference-adapter.

<table><thead><tr><th width="399">Environment Variables</th><th>Description</th></tr></thead><tbody><tr><td><code>kafka.topics.ifix.adaptor.mapper</code></td><td>Topic in which client requests are put. From this further listen and posting happens</td></tr><tr><td><code>keycloak.host</code></td><td><p>Host name of the key cloak authentication token provider</p><p> </p></td></tr><tr><td><code>keycloak.token.url</code></td><td>key cloak authentication token url</td></tr><tr><td><code>keycloak.credentials.clientid</code></td><td>userid of for authentication token</td></tr><tr><td><code>keycloak.credentials.clientsecret</code></td><td>password for authentication token</td></tr><tr><td><code>ifix.host</code></td><td>host name of IFIX server</td></tr><tr><td><code>ifix.event.url</code></td><td>IFIX post URL</td></tr><tr><td><code>spring.redis.host</code></td><td>Host name of the redis server</td></tr><tr><td><code>state.goverment.code</code></td><td><p>top level tenant id of the client</p><p> </p></td></tr><tr><td><code>spring.jpa.properties.hibernate.dialect</code></td><td>dialect for JPA. you can change this to oracle or my sql etc</td></tr><tr><td><code>spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation</code></td><td>will generate the required tables in the respective database . This feature is used instead of flyway to get database in-dependency</td></tr></tbody></table>

## Configuration Details <a href="#configuration-details" id="configuration-details"></a>

1. Update Key cloak credentials in dev.yaml,qa.yaml,prod.yaml according to the environment The credentials are “`keycloak.credentials.clientid` and “`keycloak.credentials.clientsecret`” Example is given in [here](https://github.com/egovernments/iFix-DevOps/blob/27c67ad236f06ad2e6a139c4d59111db184f8705/deploy-as-code/helm/environments/mgramseva-qa.yaml#L224) and [here](https://github.com/egovernments/iFix-DevOps/blob/27c67ad236f06ad2e6a139c4d59111db184f8705/deploy-as-code/helm/environments/mgramseva-qa-secrets.yaml#L65)
2. Map **clientcode**, **ifixcoacode**, **ifixid** in **ifix\_adapter\_coa\_map** table
   * “clientcode” is the tax head like “WATER\_CHARGES” or ‘10011’ used in IFIX clients like mgramseva
   * “ifixcoacode” is the 16 digit glcode in IFIX. 16-digit code is mapped then this can be ported to any environment like dev to qa, or qa to uat or from uat to prod. Prefer mapping ifixcoacode
   * an example is INSERT INTO public.ifix\_adapter\_coa\_map(id, clientcode, ifixcoacode, ifixid, tenantid)\
     VALUES (1,'10101', '0215-01-102-00-00-01', '6cbcb4a1-2431-4f78-89d7-b4f0565aba37', 'pb');
3. `state.goverment.code` set this value to the client top level tenant\_id

### Interaction Diagram <a href="#interaction-diagram" id="interaction-diagram"></a>

![](../../../../.gitbook/assets/image-20210906-060851.png)

## Reference Docs

### Doc Links <a href="#doc-links" id="doc-links"></a>

<table><thead><tr><th width="209">Title</th><th>Link</th></tr></thead><tbody><tr><td>API Swagger document</td><td><p><a href="https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/misdwss/iFix-Dev/master/reference-adapter/iFix-adapter-v1.0.yaml#tag/Event">ReDoc Interactive Demo</a></p><p> </p></td></tr><tr><td>Postman</td><td><a href="https://www.getpostman.com/collections/6bac883e1965f298e96b">https://www.getpostman.com/collections/6bac883e1965f298e96b</a></td></tr></tbody></table>

### API List

<table><thead><tr><th width="216">API</th><th>Description</th></tr></thead><tbody><tr><td>events/v1/_push</td><td>API for receiving data from client (mgram). This is the only API present in the adapter</td></tr></tbody></table>

