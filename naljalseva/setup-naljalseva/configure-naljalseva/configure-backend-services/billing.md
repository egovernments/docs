# Billing

The main objective of the billing module is to serve the Bill for all revenue Business services. To serve the Bill, Billing-Service requires demand. Demands will be prepared by Revenue modules and stored by billing based on which it will generate the Bill.

## **Pre-requisites** <a href="#pre-requisites" id="pre-requisites"></a>

1. Prior knowledge of Java/J2EE.
2. Prior knowledge of Spring Boot.
3. Prior knowledge of KAFKA
4. Prior knowledge of REST APIs and related concepts like path parameters, headers, JSON, etc.
5. Prior knowledge of the demand-based systems.
6. The following services should be up and running:
   * user
   * MDMS
   * Id-Gen
   * URL-Shortening
   * notification-sms

## **Key Functionalities** <a href="#key-functionalities" id="key-functionalities"></a>

* **eGov** billing service creates and maintains demands.
* Generates bills based on demands.
* Updates the demands from payment when the collection service takes a payment.

## **Deployment Details** <a href="#deployment-details" id="deployment-details"></a>

* Deploy the latest image of the billing service available.

## **Configuration Details** <a href="#configuration-details" id="configuration-details"></a>

In the MDMS data configuration, the following master data is needed for the functionality of billing

### **MDMS Configuration** <a href="#mdms-configuration" id="mdms-configuration"></a>

#### Business Service JSON

```
{
  "tenantId": "pb",
  "moduleName": "BillingService",
  "BusinessService": [
    {
      "businessService": "PropertyTax",
      "code": "PT",
      "isBillAmendmentEnabled":"true",
      "collectionModesNotAllowed": [
        "DD","OFFLINE_NEFT","OFFLINE_RTGS","POSTAL_ORDER"
      ],
      "partPaymentAllowed": true,
      "minAmountPayable":100,
      "isAdvanceAllowed": false,
      "demandUpdateTime": 86400000,
      "isVoucherCreationEnabled": true,
      "billGineiURL" : "egov-searcher/bill-genie/billswithaddranduser/_get"
    },
    {
      "businessService": "WaterCharges",
      "code": "WC",
      "isBillAmendmentEnabled":"true",
      "collectionModesNotAllowed": [
        "DD","OFFLINE_NEFT","OFFLINE_RTGS","POSTAL_ORDER"
      ],
      "partPaymentAllowed": false,
      "isAdvanceAllowed": true,
      "demandUpdateTime": 86400000,
      "isVoucherCreationEnabled": false
    },
    {
      "businessService": "TradeLicense",
      "code": "TL",
      "collectionModesNotAllowed": [
        "DD","OFFLINE_NEFT","OFFLINE_RTGS","POSTAL_ORDER"
      ],
      "partPaymentAllowed": false,
      "isAdvanceAllowed": false,
      "demandUpdateTime": 604800000,
      "isVoucherCreationEnabled": true
    }
  ]
}
```

#### TAX-Head JSON

```
{
  "tenantId": "pb",
  "moduleName": "BillingService",
  "TaxHeadMaster": [
    {
      "category": "ADVANCE_COLLECTION",
      "service": "PT",
      "name": "Pt advance carry forward",
      "code": "PT_ADVANCE_CARRYFORWARD",
      "isDebit": true,
      "isActualDemand": false,
      "order": "0",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "Pt owner exemption",
      "code": "PT_OWNER_EXEMPTION",
      "isDebit": true,
      "isActualDemand": true,
      "order": "5",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "Pt time rebate",
      "code": "PT_TIME_REBATE",
      "isDebit": true,
      "isActualDemand": true,
      "order": "2",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "Pt unit usage excemption",
      "code": "PT_UNIT_USAGE_EXEMPTION",
      "isDebit": true,
      "isActualDemand": true,
      "order": "6",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "Pt adhoc penalty",
      "code": "PT_ADHOC_PENALTY",
      "isDebit": false,
      "isActualDemand": false,
      "order": "1",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "propertytax",
      "code": "PT_TAX",
      "isDebit": false,
      "isActualDemand": true,
      "order": "0",
      "isRequired": false
    },
    {
      "category": "TAX",
      "service": "PT",
      "name": "Pt fire cess",
      "code": "PT_FIRE_CESS",
      "isDebit": false,
      "isActualDemand": true,
      "order": "7",
      "isRequired": false
    }
  ]
}
```

#### Tax-Period JSON

```
{
  "tenantId": "pb",
  "moduleName": "BillingService",
  "TaxPeriod": [
    {
      "fromDate": 1554076799000,
      "toDate": 1585679399000,
      "periodCycle": "ANNUAL",
      "service": "PT",
      "code": "PTAN2019",
      "financialYear": "2019-20"
    },
    {
      "fromDate": 1522540800000,
      "toDate": 1554076799000,
      "periodCycle": "ANNUAL",
      "service": "PT",
      "code": "PTAN2018",
      "financialYear": "2018-19"
    },
    {
      "fromDate": 1491004800000,
      "toDate": 1522540798000,
      "periodCycle": "ANNUAL",
      "service": "PT",
      "code": "PTAN2017",
      "financialYear": "2017-18"
    },
    {
      "fromDate": 1459468800000,
      "toDate": 1491004799000,
      "periodCycle": "ANNUAL",
      "service": "PT",
      "code": "PTAN2016",
      "financialYear": "2016-17"
    },
    {
      "fromDate": 1522540800000,
      "toDate": 1554076799000,
      "periodCycle": "ANNUAL",
      "service": "TL",
      "code": "TLAN2018",
      "financialYear": "2018-19"
    }
  ]
}
```

<table><thead><tr><th width="161">param</th><th width="282">value</th><th>description</th></tr></thead><tbody><tr><td>bs.businesscode.demand.updateurl</td><td><p>{</p><p>"PT":"<a href="http://pt-calculator-v2:8080/pt-calculator-v2/propertytax/_updatedemand%22,%22TL%22:%22%22%7D">http://pt-calculator-v2:8080/pt-calculator-v2/propertytax/_updatedemand",</a></p><p><a href="http://pt-calculator-v2:8080/pt-calculator-v2/propertytax/_updatedemand%22,%22TL%22:%22%22%7D">"TL":""</a></p><p><a href="http://pt-calculator-v2:8080/pt-calculator-v2/propertytax/_updatedemand%22,%22TL%22:%22%22%7D">}</a></p></td><td>Each module’s application calculator should provide its updated URL. if not present then a new bill will be generated without making any changes to the demand.</td></tr><tr><td>bs.bill.billnumber.format</td><td>BILLNO-{module}-[SEQ_egbs_billnumber{tenantid}]</td><td>IdGen format for bill number</td></tr><tr><td>bs.amendment.idbs.bill.billnumber.format</td><td>BILLNO-{module}-[SEQ_egbs_billnumber{tenantid}]</td><td></td></tr><tr><td>is.amendment.workflow.enabled</td><td>true/false</td><td>enable disable workflow of bill amendment</td></tr></tbody></table>

## Integration Details <a href="#integration-details" id="integration-details"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

Billing service can be integrated with any organization or system that wants a demand-based payment system.

### Integration Benefits <a href="#integration-benefits" id="integration-benefits"></a>

* Easy to create and simple process of generating bills from demands
* The amalgamation of bills period-wise for a single entity like PT or Water connection.
* Amendment of bills in case of legal requirements.

### Integration Steps <a href="#integration-steps" id="integration-steps"></a>

1. Customers can create a demand using the /demand/\_create
2. Organizations or systems can search the demand using /demand/\_searchendpoint
3. Once the demand is raised the system can call /demand/\_update endpoint to update the demand as per need.
4. Bills can be generated using, which is a self-managing API that generates a new bill only when the old one expires /bill/\_fetchbill.
5. Bills can be searched using /bill/\_search.
6. Amendment facility can be used in case of a legal issue to add values to existing demands using /amendment/\_create and /amendment/\_update can used to cancel the created ones or update workflow if configured.

### Interaction Diagram <a href="#interaction-diagram" id="interaction-diagram"></a>

<figure><img src="../../../.gitbook/assets/image (11).png" alt=""><figcaption><p>Interaction diagram v1.1</p></figcaption></figure>

## **Reference Docs** <a href="#reference-docs" id="reference-docs"></a>

**Doc Links**

| Title          | Link |
| -------------- | ---- |
| Id-Gen service |      |
| url-shortening |      |
| MDMS           |      |

**API List**

| Title                                | Link                                                                                                                       |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| /demand/\_create, \_update, \_search | [https://www.getpostman.com/collections/900d99a85d083fb2d377](https://www.getpostman.com/collections/900d99a85d083fb2d377) |
| /bill/\_fetchbill, \_search          | [https://www.getpostman.com/collections/900d99a85d083fb2d377](https://www.getpostman.com/collections/900d99a85d083fb2d377) |
| /amendment/\_create, \_update        | [https://www.getpostman.com/collections/b195d3b1d354c767b6bd](https://www.getpostman.com/collections/b195d3b1d354c767b6bd) |

## **Apportioning** <a href="#apportioning" id="apportioning"></a>

**What is apportioning?**

Adjusting the receivable amount with the individual tax head.

**Types of apportioning V1.1:**

Default order-based apportioning(Based on apportioning order adjust the received amount with each tax head).V1.1

**Types of apportioning V1.2:**

* Proportionate-based apportioning (Adjust total receivable with all the tax heads equally)
* Order & Percentage-based apportioning(Adjust total receivable based on order and the percentage which is defined for each tax head).

**Principle of apportioning:**

The basic principle of apportioning is, that if the full amount is paid for any bill then each tax head should get nullified with their corresponding adjusted amount.

**Example**: **Case 1:** When there are no arrears all tax heads belong to their current purpose:

<table><thead><tr><th>TaxHead</th><th>Amount</th><th width="77">Order</th><th width="115">FullPayment(2000)</th><th>PartialPayment1(1500)</th><th>PartialPayment2(750)</th><th>PartialPayment2withrebate(500)</th></tr></thead><tbody><tr><td>Pt_tax</td><td>1000</td><td>6</td><td>1000</td><td>1000</td><td>750</td><td>750</td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>1000</td><td>-250</td><td>-750</td><td>-750</td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>0</td><td>0</td><td>0</td><td>0</td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Penality</td><td>500</td><td>5</td><td>500</td><td>500</td><td></td><td></td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>500</td><td>-500</td><td></td><td></td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>1000</td><td>250</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Interest</td><td>500</td><td>4</td><td>500</td><td>500</td><td></td><td></td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>500</td><td>-500</td><td></td><td></td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>1500</td><td>750</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Cess</td><td>500</td><td>3</td><td>500</td><td>500</td><td></td><td></td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>500</td><td>-500</td><td></td><td></td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>2000</td><td>1250</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Exm</td><td>-250</td><td>1</td><td>-250</td><td>-250</td><td></td><td></td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>-250</td><td>250</td><td></td><td></td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>2250</td><td>1750</td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Rebate</td><td>-250</td><td>2</td><td>-250</td><td></td><td></td><td>-250</td></tr><tr><td>AdjustedAmt</td><td></td><td></td><td>-250</td><td></td><td></td><td>250</td></tr><tr><td>RemainingAMTfromPayableAMT</td><td></td><td></td><td>2500</td><td></td><td></td><td>750</td></tr></tbody></table>

**Case 2:** Apportioning with two years of arrear: If the current financial year is 2014-15. Below are the demands

<table><thead><tr><th>TaxHead</th><th width="92">Amount</th><th width="147">TaxPeriodFrom</th><th width="128">TaxPeriodTo</th><th width="89">Order</th><th>Purpose</th></tr></thead><tbody><tr><td>Pt_tax</td><td>1000</td><td>2014</td><td>2015</td><td>6</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Penality</td><td>500</td><td>2014</td><td>2015</td><td>5</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Interest</td><td>500</td><td>2014</td><td>2015</td><td>4</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Cess</td><td>500</td><td>2014</td><td>2015</td><td>3</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Exm</td><td>-250</td><td>2014</td><td>2015</td><td>1</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr></tbody></table>

If any payment is not done, and we generate demand in 2015-16 then the demand structure will be as follows:

<table><thead><tr><th width="127">TaxHead</th><th width="99">Amount</th><th width="150">TaxPeriodFrom</th><th width="129">TaxPeriodTo</th><th width="80">Order</th><th>Purpose</th></tr></thead><tbody><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Pt_tax</td><td>1000</td><td>2014</td><td>2015</td><td>6</td><td>Arrear</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Pt_tax</td><td>1500</td><td>2015</td><td>2016</td><td>6</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Penalty</td><td>600</td><td>2014</td><td>2015</td><td>5</td><td>Arrear</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Penalty</td><td>500</td><td>2015</td><td>2016</td><td>5</td><td>Current</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Interest</td><td>500</td><td>2014</td><td></td><td>4</td><td>Arrear</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Cess</td><td>500</td><td>2014</td><td></td><td>3</td><td>Arrear</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr><tr><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Exm</td><td>-250</td><td>2014</td><td></td><td>1</td><td>Arrear</td></tr><tr><td>AdjustedAmt</td><td>0</td><td></td><td></td><td></td><td></td></tr></tbody></table>

