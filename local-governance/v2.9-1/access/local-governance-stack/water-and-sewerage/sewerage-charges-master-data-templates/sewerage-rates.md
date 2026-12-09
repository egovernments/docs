# Sewerage Rates

## Introduction <a href="#introduction" id="introduction"></a>

Sewerage Charges are recurring charges levied for a pre-defined billing period. The billing period is configurable as per the state or ULB requirement. The rate for calculation of sewerage charges can vary widely and is dependent upon various parameters. For instance, they can be dependent either upon plot size slab combined with property usage type or solely dependent upon property usage type. In some cases, sewerage charges can also be levied as a percentage of water charges.

## Data Table <a href="#data-table" id="data-table"></a>

<table><thead><tr><th width="136.89453125">Sr. No.</th><th>*Property Usage Type</th><th>*Property size slab from (units)</th><th>*Property size slab to (units)</th><th>*Percentage of water charges (%)</th><th>*Flat fee (in Rs)</th><th>*Rate</th></tr></thead><tbody><tr><td>1</td><td>Residential</td><td>1</td><td>150</td><td>30</td><td>200</td><td>5</td></tr><tr><td>2</td><td>Residential</td><td>151</td><td>300</td><td>40</td><td>500</td><td>10</td></tr></tbody></table>

The data given in the table is sample data for reference.

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definition <a href="#data-definition" id="data-definition"></a>

<table><thead><tr><th width="102.3203125">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th width="116.3515625">Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Property usage type</td><td>Text</td><td>64</td><td>Yes</td><td>Refer to <a href="https://docs.digit.org/configure-digit/configuring-master-data-templates/module-setup/fire-noc-data/building-usage-type">property usage type</a>​</td></tr><tr><td>2</td><td>Slab (Property size value)</td><td>Decimal</td><td>(10,2)</td><td>Yes</td><td>From and to value for property size</td></tr><tr><td>3</td><td>Flat fee</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>Flat sewerage charges collected based on property usage type</td></tr><tr><td>4</td><td>Percentage of water charges</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>Percent value</td></tr><tr><td>5</td><td>Rate</td><td>Decimal</td><td>(3,2)</td><td>Yes</td><td>Consumption charges per unit corresponding to the usage type</td></tr></tbody></table>

### Steps to fill data <a href="#steps-to-fill-data" id="steps-to-fill-data"></a>

1. Download the data template attached to this page.
2. Refer to the ‘Data Definition’ section of this document to learn more about the template sheet, data type, size, and definitions.
3. Please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Select the relevant Property Usage Type from the available drop-down list.
5. Enter the From and To value for property size to specify the range applicable for the selected property.
6. Enter the Flat Fee applicable for the selected property and Slab.
7. Enter the applicable Percentage of Water Charges value. The sewerage charges will be calculated as a percentage of the water charges.
8. Enter the corresponding consumption Rate per unit.
9. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist contains a set of activities to be performed once the data is filled into a template to ensure data entry requirements are met. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="92.05598958333331">Sr. No.</th><th width="522.203125">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td>​<a href="https://docs.digit.org/configure-digit/configuring-master-data-templates/module-setup/common-config/checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

Separate Entity Specific Checklist is not required for this module data.

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Configuration data template - Sewerage rates.xlsx" %}

{% file src="../../../../.gitbook/assets/Sample configuration data - Sewerage rates.xlsx" %}
