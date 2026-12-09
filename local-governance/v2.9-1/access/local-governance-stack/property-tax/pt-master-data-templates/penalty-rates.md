# Penalty Rates

## Introduction <a href="#introduction" id="introduction"></a>

The penalty is defined as an amount which is charged to the citizen in violation of any rule. There would be multiple penalties defined associated with different rules and acts. Penalty rate decides on how and what amount to be calculated for a penalty.

Within DIGIT, the calculation of the penalty amount is configurable at both the State & ULB level.

## Data Table <a href="#data-table" id="data-table"></a>

<table><thead><tr><th width="104">Sr. No.</th><th>Penalty Head</th><th>*Penalty Rate (In % )</th><th>Minimum Penalty Amount</th><th>*Flat Amount</th><th>*From Financial Year</th><th>*Start Date</th></tr></thead><tbody><tr><td>1</td><td>Late assessment</td><td>12.5</td><td>1000</td><td>500</td><td>2019-20</td><td>01-04-2019</td></tr><tr><td>2</td><td>Unauthorized Construction</td><td>100</td><td>5000</td><td>5000</td><td>2019-20</td><td>01-04-2019</td></tr></tbody></table>

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definition <a href="#data-definition" id="data-definition"></a>

<table><thead><tr><th width="86">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Is Mandatory?</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>Penalty Rate</td><td>Decimal</td><td>(12,2)</td><td>Yes</td><td>The Penalty charged by percentage</td></tr><tr><td>2</td><td>Min Penalty Amount</td><td>Decimal</td><td>(12,2)</td><td>No</td><td>The Minimum amount charged as penalty</td></tr><tr><td>3</td><td>Flat Amount</td><td>Decimal</td><td>(12,2)</td><td>Yes</td><td>The pre-decided amount that must be charged as penalty on the amount</td></tr><tr><td>4</td><td>From Financial Year</td><td>Decimal</td><td>(12,2)</td><td>Yes</td><td>The year from which the penalty rate begins</td></tr><tr><td>5</td><td>Penalty Start Date</td><td>Decimal</td><td>(12,2)</td><td>Yes</td><td>The Date from which the penalty amount will be applicable within a financial year</td></tr></tbody></table>

### Steps to fill Data <a href="#steps-to-fill-data" id="steps-to-fill-data"></a>

1. Download the data template attached to this page.
2. Get a good understanding of all the headers in the template sheet, their data type, size, and definitions by referring to the ‘Data Definition’ section of this document.
3. In case of any doubt, please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Identify all the different types of penalty amounts (by percentage/ by a flat amount) etc and fill them in the provided columns respectively.
5. Fill in the details of the financial year/ date from which the type of defined penalties will be applicable.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist is a set of activities to be performed one the data is filled into a template to ensure data type, size, and format of data is as per the expectation. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="106.66666666666666">Sr. No.</th><th width="373">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td>​<a href="https://docs.digit.org/configure-digit/configuring-master-data-templates/module-setup/common-config/checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

Not Applicable

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Configuration Data Template- PT Master.xlsx" %}

{% file src="../../../../.gitbook/assets/Configuration Sample Data-PT Master.xlsx" %}

