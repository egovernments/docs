# Water

Water service is a DIGIT application that helps and gives flexibility to municipalities and citizens to manage water service requirements like applying for a water connection or searching for water connections. The application goes through various steps as defined by the states. The application is passed through different users who verify and inspect the application details before moving it to the next stage. Based on the state, citizens get notifications (SMS and in-app ). Citizens can also pay application fees or employees can collect the fee for the application.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the documentation, make sure the following pre-requisites are met -

* _Java 8_
* Kafka server is up and running
* egov-persister service is running and has a water service persister config path added to it
* PSQL server is running and a database is created to store water connection/application data
* knowledge of eGov-mdms service, eGov-persister, eGov-idgen, eGov-sms, eGov-email,eGov-user, eGov-localization, eGov-workflow-service will be helpful.

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* Add old water connection to the system with/without arrears
* Create a new Water Connection
* Searching for water connections
* Notification based on the application state

| Environment variables                                    | Description                                                                                                                   |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `egov.waterservice.createwaterconnection`                | This variable contains the kafka topic name which is used to create new water connection application in the system.           |
| `egov.waterservice.updatewaterconnection`                | This variable contains the kafka topic name which is used to update the existing water connection application in the system.  |
| `egov.waterservice.updatewaterconnection.workflow.topic` | This variable contains the kafka topic name which is used to update the process instance of the water connection application. |
| `egov.idgen.wcapid.name`                                 | This variable contains the idgen format name for water application                                                            |
| `egov.idgen.wcapid.format`                               | This variable contains the idgen format for water application ex:- WS/\[CITY.CODE]/\[fy:yyyy-yy]/\[SEQ\_EGOV\_COMMON]         |
| `egov.idgen.wcid.name`                                   | This variable contains the idgen format name for water connection                                                             |
| `egov.idgen.wcid.format`                                 | This variable contains the idgen format for water connection ex:- WS\_AP/\[CITY.CODE]/\[fy:yyyy-yy]/\[SEQ\_EGOV\_COMMON]      |

## Interaction Diagram <a href="#interaction-diagram" id="interaction-diagram"></a>

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FL5m6VU1qvSzds3pNo6eh%252Fimage.png%3Falt%3Dmedia%26token%3D6eec8c4e-e013-4277-b714-a0f9de248deb&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=ad727801&#x26;sv=1" alt=""><figcaption></figcaption></figure>

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F3JE6ddHEH27HHQ0TDP1P%252Fimage.png%3Falt%3Dmedia%26token%3Dce2193db-84fa-439c-a68a-90f6eba1b369&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=c64ede84&#x26;sv=1" alt=""><figcaption></figcaption></figure>

## Configuration Details <a href="#configuration-details" id="configuration-details"></a>

**MDMS configuration:**

[mdms-mgramseva/data at DEV · egovernments/egov-mdms-data](https://github.com/egovernments/mdms-mgramseva) master-config.json for water service

```
"ws-services-masters": {
    "connectionCategory": {
      "masterName": "connectionCategory",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.code"
      ]
    },
    "connectionType": {
      "masterName": "connectionType",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.code"
      ]
    },
    "waterSource": {
      "masterName": "waterSource",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.code"
      ]
    },
    "billingPeriod": {
      "masterName": "billingPeriod",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.billingCycle"
      ]
    },
    "waterSourceWithSubSource": {
      "masterName": "waterSourceWithSubSource",
      "isStateLevel": true,
      "uniqueKeys": []
    }
  },
  "ws-services-calculation": {
    "WaterCess": {
      "masterName": "WaterCess",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "Interest": {
      "masterName": "Interest",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.fromFY"
      ]
    },
    "Rebate": {
      "masterName": "Rebate",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.fromFY"
      ]
    },
    "Penalty": {
      "masterName": "Penalty",
      "isStateLevel": true,
      "uniqueKeys": [
        "$.fromFY"
      ]
    },
    "WCBillingSlab": {
      "masterName": "WCBillingSlab",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "WS_CHARGE": {
      "masterName": "WS_CHARGE",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "WS_TIME_PENALTY": {
      "masterName": "WS_TIME_PENALTY",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "WS_WATER_CESS": {
      "masterName": "WS_WATER_CESS",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "MeterStatus": {
      "masterName": "MeterStatus",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "WS_Round_Off": {
      "masterName": "WS_Round_Off",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "PlotSizeSlab": {
      "masterName": "PlotSizeSlab",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "PropertyUsageType": {
      "masterName": "PropertyUsageType",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "FeeSlab": {
      "masterName": "FeeSlab",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "RoadType": {
      "masterName": "RoadType",
      "isStateLevel": true,
      "uniqueKeys": []
    },
    "CalculationAttribute": {
      "masterName": "CalculationAttribute",
      "isStateLevel": true,
      "uniqueKeys": []
    }
  }
```

**ConnectionType:**

Two connection types supported Metered and Non metered.

```
{
  "tenantId": "pb",
  "moduleName": "ws-services-masters",
  "connectionType": [
    {
      "name": "Metered",
      "code": "Metered",
      "active": true
    },
    {
      "name": "Non Metered",
      "code": "Non_Metered",
      "active": true
    }
  ]
}
```

**CheckList:**

A checklist is used to define the Q\&A for the feedback form and its validation.

```
{
	"tenantId": "pb",
	"moduleName": "ws-services-masters",
	"CheckList": [{
			"code": "HAPPY_WATER_SUPPLY",
			"name":"Are you happy with water supply?",
			"active": true,
			"required": true,
			"type": "SINGLE_SELECT",
			"options": [
				"1",
				"2",
				"3",
				"4",
				"5"
			]
		},
		{
			"code": "WATER_SUPPLY_REGULAR",
			"name": "Is the water supply regular?",
			"active": true,
			"type": "SINGLE_SELECT",
			"required": true,
			"options": [
				"1",
				"2",
				"3",
				"4",
				"5"
			]
		},
		{
			"code": "WATER_QUALITY_GOOD",
			"name":"Is the water quality good?",
			"active": true,
			"type": "SINGLE_SELECT",
			"required": true,
			"options": [
				"1",
				"2",
				"3",
				"4",
				"5"
			]
		}
	]
}
```

**Category:**

A predefined list of categories is allowed.

```
{
  "tenantId": "pb",
  "moduleName": "ws-services-masters",
  "Category": [
    {
      "code": "APL",
      "name": "APL"
    },
    {
      "code": "BPL",
      "name": "BPL"
    }
  ]
}
```

**SubCategory:**

A pre-defined list of subcategories is allowed.

```
{
  "tenantId": "pb",
  "moduleName": "ws-services-masters",
  "SubCategory": [
    {
      "code": "SC",
      "name": "SC"
    },
     {
      "code": "ST",
      "name": "ST"
    },
    {
      "code": "GENERAL",
      "name": "General"
    }
  ]
}
```

Property creation through WNS module [mdms-mgramseva/PTWorkflow.json at DEV · egovernments/egov-mdms-data](https://github.com/egovernments/mdms-mgramseva/blob/DEV/data/pb/PropertyTax/PTWorkflow.json)

**Persister configuration:**

[config-mgramseva/water-persist.yml at DEV · egovernments/configs](https://github.com/egovernments/config-mgramseva/blob/DEV/egov-persister/water-persist.yml) [<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">configs/water-meter.yml at master · egovernments/configs](https://github.com/egovernments/configs/blob/master/egov-persister/water-meter.yml)

### Actions & Role Action Mapping <a href="#actions-and-role-action-mapping" id="actions-and-role-action-mapping"></a>

**Actions:**

```
[
  {
      "id": {{PLACEHOLDER1}},
      "name": "Create Water Connection",
      "url": "/ws-services/wc/_create",
      "displayName": "Create Water COnnection",
      "orderNumber": 0,
      "enabled": false,
      "serviceCode": "ws-services",
      "code": "null",
      "path": ""
    },
    {
      "id": {{PLACEHOLDER2}},
      "name": "Search Water Connection",
      "url": "/ws-services/wc/_search",
      "displayName": "Search Water COnnection",
      "orderNumber": 0,
      "enabled": false,
      "serviceCode": "ws-services",
      "code": "null",
      "path": ""
    },
    {
      "id": {{PLACEHOLDER3}},
      "name": "Update Water Connection",
      "url": "/ws-services/wc/_update",
      "displayName": "Update Water COnnection",
      "orderNumber": 0,
      "enabled": false,
      "serviceCode": "ws-services",
      "code": "null",
      "path": ""
    },
   {
      "id": {{PLACEHOLDER4}},
      "name": " feedback create",
      "url": "/ws-services/wc/_submitfeedback",
      "parentModule": "",
      "displayName": "create feedback",
      "orderNumber": 2,
      "enabled": false,
      "serviceCode": "ws-services",
      "code": "null",
      "path": ""
    },
	{
      "id": {{PLACEHOLDER5}},
      "name": " feedback search",
      "url": "/ws-services/wc/_getfeedback",
      "parentModule": "",
      "displayName": "get feedback",
      "orderNumber": 2,
      "enabled": false,
      "serviceCode": "ws-services",
      "code": "null",
      "path": ""
    }
]

```

**Role Action Mapping:**

```
[
 
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER1}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "SUPERUSER",
      "actionid": {{PLACEHOLDER1}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER1}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "SUPERUSER",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "COLLECTION_OPERATOR",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "BULK_DEMAND_PROCESSING",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "EXPENSE_PROCESSING",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "DASHBOARD_VIEWER",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    }, 
    {
      "rolecode": "EMPLOYEE",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "COLLECTION_OPERATOR",
      "actionid": {{PLACEHOLDER2}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "EMPLOYEE",
      "actionid": {{PLACEHOLDER3}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER3}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "SUPERUSER",
      "actionid": {{PLACEHOLDER3}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER3}},
      "actioncode": "",
      "tenantId": "pb"
    },
    {
      "rolecode": "GP_ADMIN",
      "actionid": {{PLACEHOLDER5}},
      "actioncode": "",
      "tenantId": "pb"
    }
]

```

**Roles available:**

```

		{
      "code": "GP_ADMIN",
      "name": "GP Admin",
      "description": "Who has a access to ws-services"
    },
		{
      "code": "COLLECTION_OPERATOR",
      "name": "Collection Operator",
      "description": "Who has a access to ws-services,demand, bill and payment"
    },
		{
      "code": "BULK_DEMAND_PROCESSING",
      "name": "Bulk Demand Processing",
      "description": "Who has a access to bulk demand generation,raise bill, downloa bill and receipts"
    },
		{
      "code": "EXPENSE_PROCESSING",
      "name": "Expense Processing",
      "description": "Who has a access to create and update expenses"
    },
		{
      "code": "DASHBOARD_VIEWER",
      "name": "Dashbaord Viewer",
      "description": "Who has a access to dashboard of revenue and expenditure"
    }
```

_Workflow business service config:_

Create businessService (workflow configuration) using the `/businessservice/_create`. Following is the product configuration for water servic&#x65;_:_

```
{
  "RequestInfo": {
    "apiId": "Rainmaker",
    "action": "",
    "did": 1,
    "key": "",
    "msgId": "20170310130900|en_IN",
    "requesterId": "",
    "ts": 1513579888683,
    "ver": ".01",
    "authToken": "{{Auth_Token}}"
  },
  "BusinessServices": [
    {
      "tenantId": "pb",
      "businessService": "NewWS1",
      "business": "WS",
      "businessServiceSla": 0,
      "states": [
        {
          "tenantId": "pb",
          "sla": null,
          "state": null,
          "applicationStatus": "DRAFT",
          "docUploadRequired": false,
          "isStartState": true,
          "isTerminateState": false,
          "isStateUpdatable": false,
          "actions": [
            {
              "tenantId": "pb",
              "action": "SUBMIT",
              "nextState": "APPROVE",
              "roles": [
                "GP_ADMIN"
              ],
              "active": true
            }
          ]
        },
        {
          "tenantId": "pb",
          "sla": null,
          "state": "APPROVED",
          "applicationStatus": "ACTIVE",
          "docUploadRequired": false,
          "isStartState": false,
          "isTerminateState": true,
          "isStateUpdatable": true,
          "actions": null
        }
      ]
    }
  ]
}
```

_Indexer config for water_ _service_:

* The indexer provides the facility for indexing the data to elastic search.[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">config-mgramseva/water-service.yml at DEV · egovernments/config-mgramseva](https://github.com/egovernments/config-mgramseva/blob/DEV/egov-indexer/water-service.yml)

**Setup**

1. Write the configuration for the water service.[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">config-mgramseva/water-service.yml at DEV · egovernments/config-mgramseva](https://github.com/egovernments/config-mgramseva/blob/DEV/egov-indexer/water-service.yml)
2. Provide the absolute path of the checked-in file to DevOps, to add it to the file-read path of egov-indexer. The file will be added to the egov-indexer's environment manifest file for it to be read at the start-up of the application.
3. Put the indexer config file into the config repo under egov-indexer folder.([<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">GitHub - egovernments/configs at master](https://github.com/egovernments/configs/tree/master) )
4. Run the egov-indexer app, Since it is a consumer, it starts listening to the configured topics and indexes the data.

**Notification**

Notification will be sent to the property owners and connection holders based on different application states.

**Capturing Connection Holders**

We can add connection holders to the water connection which will be the owner of the connection. We can fill in the connection holders' details or we can just make the property owner to the connection holder.

The connection holder will get a notification based on a different state of the application. We are pushing the data of the connection holders in the user service too.

**Multiple Road Type Support**

We can add road-cutting details of multiple roads to the water connection. For each road that goes undercutting process, we have to fill in the road type and the cutting area details. Based on this information, the application one-time fee estimate is calculated.

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

1. Add mdms configs required for water connection registration and restart mdms service.
2. Deploy the latest version of the ws-services service.
3. Add water-service and water-services-meter persister yaml path in persister configuration and restart persister service.
4. Add Role-Action mapping for API’s.
5. Create businessService (workflow configuration) according to trade water connection, modify water connection
6. Add ws-service indexer yaml path in indexer service configuration and restart indexer service.

## Integration Details <a href="#integration" id="integration"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

This ws-service module is used to manage water service connections against a property in the system.

### Integration Benefits <a href="#integration-benefits" id="integration-benefits"></a>

* Provide backend support for the different water connection registration processes.
* Mseva and SMS notifications on application status changes.
* The elastic search index for creating visualizations and Dashboards.
* Supports configurable workflows.

### Integration Steps <a href="#steps-to-integration" id="steps-to-integration"></a>

1. To integrate, the host of the ws-service module should be overwritten in the helm chart.
2. `/ws-services/wc/_create` should be added as the endpoint for creating water applications/connections in the system.
3. `/ws-services/wc/_search` should be added as the search endpoint. This method handles all requests to search existing records depending on different search criteria.
4. `/ws-services/wc/_update` should be added as the update endpoint. This method is used to update fields in existing records or to update the status of the application based on workflow.

## Reference Docs <a href="#reference-docs" id="reference-docs"></a>

#### Doc Links <a href="#doc-links" id="doc-links"></a>

<table><thead><tr><th width="293">Title</th><th>Link</th></tr></thead><tbody><tr><td>API Swagger Documentation</td><td><a href="https://editor.swagger.io/?url=https://raw.githubusercontent.com/egovernments/municipal-services/master/docs/water-sewerage-services.yaml#!/">Swagger Documentation</a></td></tr><tr><td>Water Calculator Service</td><td>Water-Service Calculator</td></tr></tbody></table>

#### API List <a href="#api-list" id="api-list"></a>

<table><thead><tr><th width="317">Title</th><th>Link</th></tr></thead><tbody><tr><td><em>/ws-services/wc/_create</em></td><td><a href="https://www.getpostman.com/collections/b7f8f02e80eec21f926d">https://www.getpostman.com/collections/b7f8f02e80eec21f926d</a></td></tr><tr><td><em>/ws-services/wc/_update</em></td><td><a href="https://www.getpostman.com/collections/b7f8f02e80eec21f926d">https://www.getpostman.com/collections/b7f8f02e80eec21f926d</a></td></tr><tr><td><em>/ws-services/wc/_search</em></td><td><a href="https://www.getpostman.com/collections/b7f8f02e80eec21f926d">https://www.getpostman.com/collections/b7f8f02e80eec21f926d</a></td></tr><tr><td>/ws-services/wc/_submitfeedback</td><td><a href="https://www.getpostman.com/collections/b7f8f02e80eec21f926d">https://www.getpostman.com/collections/b7f8f02e80eec21f926d</a></td></tr><tr><td>/ws-services/wc/_getfeedback</td><td><a href="https://www.getpostman.com/collections/b7f8f02e80eec21f926d">https://www.getpostman.com/collections/b7f8f02e80eec21f926d</a></td></tr><tr><td>/ws-services/wc/_revenueDashboard</td><td><a href="https://www.getpostman.com/collections/d79438f50b433917269d">https://www.getpostman.com/collections/d79438f50b433917269d</a></td></tr><tr><td>/ws-services/wc/_revenueCollectionData</td><td><a href="https://www.getpostman.com/collections/d79438f50b433917269d">https://www.getpostman.com/collections/d79438f50b433917269d</a></td></tr></tbody></table>

_(Note: All the APIs are in the same Postman collection therefore the same link is added in each row)_
