# Sewerage Interest Rates

## Introduction <a href="#introduction" id="introduction"></a>

Interest is levied on the consumer if the consumer fails to make the bill payment before a specified due date. The consumer has to make the full payment before the due date to avoid interest charges. The number of days after which the interest is applicable is configurable at the ULB level. The interest amount is charged to the consumer on a daily basis once the specified grace period is over and till the bill payment is done.

Interest rate: The interest rate on a daily basis can be levied on -

1. Entire bill amount
2. Balance pending when partial payments have been made

## Data Table <a href="#data-table" id="data-table"></a>

<table><thead><tr><th width="105.48046875">Sr. No.</th><th width="237.11328125">*Interest based on (Bill amount/Balance pending)</th><th width="201.58984375">*Grace Period (days)</th><th>*Interest rate</th></tr></thead><tbody><tr><td>1</td><td>Balance Pending</td><td>15</td><td>5</td></tr></tbody></table>

Data given in the table is sample data for reference.

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definition <a href="#data-definition" id="data-definition"></a>

<table><thead><tr><th width="100.96875">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Grace period</td><td>Integer</td><td>2</td><td>Yes</td><td>After the bill is generated, certain days are provided to the citizen for making the payment</td></tr><tr><td>2</td><td>Interest-based on</td><td>Text</td><td>64</td><td>Yes</td><td>Interest can be levied on either bill amount or balance pending if partial payments are made against the bill</td></tr><tr><td>3</td><td>Interest rate</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>Time-based Interest percentage</td></tr></tbody></table>

### Steps to fill data <a href="#steps-to-fill-data" id="steps-to-fill-data"></a>

1. Download the data template attached to this page.
2. Refer to the ‘Data Definition’ section of this document to learn more about the template sheet, data type, size, and definitions.
3. Please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Enter the applicable Grace Period for calculating interest.
5. Select the relevant parameter for Interest-Based On to specify if the interest is applied to the bill amount or the pending balance.
6. Enter the applicable percentage value for the interest rate that will be used to calculate the interest amount.
7. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist contains a set of activities to be performed once the data is filled into a template to ensure data entry requirements are met. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="103.38020833333331">Sr. No.</th><th width="535.44140625">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td>​<a href="https://digit-discuss.atlassian.net/wiki/spaces/DO/pages/502203140/Checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

Separate Entity Specific Checklist is not required for this module data.

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Configuration data template - Interest rate (1).xlsx" %}

{% file src="../../../../.gitbook/assets/Sample configuration data - Interest rate (1).xlsx" %}
