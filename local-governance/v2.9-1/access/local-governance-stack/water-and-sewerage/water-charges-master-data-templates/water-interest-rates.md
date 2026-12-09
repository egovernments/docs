# Water Interest Rates

## Introduction <a href="#introduction" id="introduction"></a>

Interest is levied from the consumer in case the consumer fails to make the payment of the bill before the specified due date. The consumer has to make the full payment before the due date to avoid interest charges. The number of days after which the interest is applicable is configurable at the ULB level. Interest Rates are calculated essentially on a daily percentage basis.

The interest rate on a daily basis can be levied on -

1. Entire bill amount
2. Balance pending when partial payments have been made

## Data Table <a href="#data-table" id="data-table"></a>

| Sr. No. | \*Interest based on (Bill amount/Balance pending) | \*Grace Period (days) | \*Interest rate (%) |
| ------- | ------------------------------------------------- | --------------------- | ------------------- |
| 1       | Bill Amount                                       | 15                    | 5                   |

The data given in the table is sample data for reference.

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definition <a href="#data-definition" id="data-definition"></a>

<table><thead><tr><th width="95.828125">Sr. No.</th><th>Column Name</th><th>Data Type</th><th width="115.83203125">Data Size</th><th>Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Grace period</td><td>Integer</td><td>2</td><td>Yes</td><td>After the bill is generated, certain days are provided to the citizen for making the payment</td></tr><tr><td>2</td><td>Interest-based on</td><td>Text</td><td>64</td><td>Yes</td><td>Interest can be levied on either bill amount or balance pending if partial payments are made against the bill.</td></tr><tr><td>3</td><td>Interest rate</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>Time-based Interest percentage</td></tr></tbody></table>

### Steps to fill data <a href="#steps-to-fill-data" id="steps-to-fill-data"></a>

1. Download the data template attached to this page.
2. Refer to the ‘Data Definition’ section of this document to learn more about the template sheet, data type, size, and definitions.
3. Please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Enter the Grace Period.
5. Select the relevant Interest-based On parameter.
6. Enter the Interest Rate.
7. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist contains a set of activities to be performed once the data is filled into a template to ensure data entry requirements are met. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="99.26302083333331">Sr. No.</th><th width="499.71875">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td>​<a href="https://digit-discuss.atlassian.net/wiki/spaces/DO/pages/502203140/Checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

Separate Entity Specific Checklist is not required for this module data.

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Configuration data template - Interest rate.xlsx" %}

{% file src="../../../../.gitbook/assets/Sample configuration data - Interest rate.xlsx" %}
