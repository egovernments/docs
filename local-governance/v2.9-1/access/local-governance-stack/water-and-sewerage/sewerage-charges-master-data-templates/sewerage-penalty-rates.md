# Sewerage Penalty Rates

## Introduction <a href="#introduction" id="introduction"></a>

The penalty is levied on the consumer if the consumer fails to make the payment for the bill raised before a specified due date. The consumer has to make the full payment before the due date to avoid penalty charges. The number of days after which the penalty is applicable should be configurable at the ULB level.

The penalty can be -

1. Fixed amount; or
2. Percentage: In case of percentage, it can be levied on either
   1. Entire bill amount; or
   2. Balance pending when partial payments have been made

## Data Table <a href="#data-table" id="data-table"></a>

<table><thead><tr><th width="94.796875">Sr. No.</th><th width="196.0390625">*Penalty based on (Bill amount/Balance pending)</th><th width="205.4609375">*Grace period (days)</th><th width="213.453125">Penalty flat amount (Rs)</th><th>Penalty (%)</th></tr></thead><tbody><tr><td>1</td><td>Balance Pending</td><td>15</td><td>40</td><td>10</td></tr></tbody></table>

The data given in the table is sample data for reference.

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definition <a href="#data-definition" id="data-definition"></a>

<table><thead><tr><th width="104.3515625">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Grace period</td><td>Integer</td><td>2</td><td>Yes</td><td>After the bill is generated, certain days are provided to the citizen for making the payment</td></tr><tr><td>2</td><td>Penalty flat amount</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>If the penalty is not levied on a percentage basis, it is generally a flat fee which is penalty charges amount</td></tr><tr><td>3</td><td>Penalty based on</td><td>Text</td><td>64</td><td>Yes</td><td>The penalty can be a certain percentage of the bill amount or balance pending if partial payments are made against the bill</td></tr><tr><td>4</td><td>Penalty (%)</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>The penalty is calculated as a percentage amount based on either Bill amount or Balance pending</td></tr></tbody></table>

### Steps to fill data <a href="#steps-to-fill-data" id="steps-to-fill-data"></a>

1. Download the data template attached to this page.
2. Refer to the ‘Data Definition’ section of this document to learn more about the template sheet, data type, size, and definitions.
3. Please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Enter the applicable value for the Grace Period.
5. Enter the corresponding Penalty Flat Amount.
6. Select the relevant parameter for Penalty Based On to specify if the calculation of the penalty is based on the bill amount or the pending balance.
7. Enter the applicable percentage value for calculating the Penalty amount.
8. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist contains a set of activities to be performed once the data is filled into a template to ensure data entry requirements are met. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="109.71223958333331">Sr. No.</th><th width="512.26953125">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td>​<a href="https://digit-discuss.atlassian.net/wiki/spaces/DO/pages/502203140/Checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

Separate Entity Specific Checklist is not required for this module data.

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Configuration data template - Penalty rates (1).xlsx" %}

{% file src="../../../../.gitbook/assets/Sample configuration data - Penalty rates (1).xlsx" %}
