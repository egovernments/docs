# Areas Served Master

## Introduction <a href="#introduction" id="introduction"></a>

In almost all the states fire stations serve both the urban as well as the rural areas, therefore we need to prepare the masters for both urban areas as well as the rural areas being served in the state.

## Data Table <a href="#data-table" id="data-table"></a>

### Urban Area Master <a href="#urban-area-master" id="urban-area-master"></a>

| Sr. No. | \*District Code | \*District Name | \*ULB Code | \*ULB Name |
| ------- | --------------- | --------------- | ---------- | ---------- |
| 1       | DC01            | Amritsar        | ULB01      | Amritsar   |
| 2       | DC01            | Amritsar        | ULB02      | Ajnala     |

### Rural Area Master <a href="#rural-area-master" id="rural-area-master"></a>

<table><thead><tr><th width="98">Sr. No.</th><th>*District Code</th><th>*District Name</th><th>*Sub District Code</th><th>*****Sub District Name</th></tr></thead><tbody><tr><td>1</td><td>DC02</td><td>Patiala</td><td>SDC01</td><td>Jhabal</td></tr><tr><td>2</td><td>DC02</td><td>Patiala</td><td>SDC02</td><td>Patran</td></tr></tbody></table>

The data given in the above table is sample data.

## Procedure <a href="#procedure" id="procedure"></a>

### Data Definitions <a href="#data-definitions" id="data-definitions"></a>

**Urban Area**

<table><thead><tr><th width="102">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>District Code</td><td>Alphameric</td><td>64</td><td>Yes</td><td>The code is given to the district by the state team. Eg: DC01 for Amritsar, DC02 Patiala.</td></tr><tr><td>2</td><td>District Name</td><td>Text</td><td>256</td><td>Yes</td><td>Name of the district Eg: Amritsar, Patiala</td></tr><tr><td>3</td><td>ULB Code</td><td>Text</td><td>256</td><td>Yes</td><td>The code is given to the district by the state team. Eg: ULB01 for Amritsar, ULB02 Ajnala</td></tr><tr><td>4</td><td>ULB Name</td><td>Alphameric</td><td>64</td><td>Yes</td><td>Name of the ULB Eg: Amritsar, Ajnala</td></tr></tbody></table>

**Rural Area**

<table><thead><tr><th width="93">Sr. No.</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Mandatory</th><th>Description</th></tr></thead><tbody><tr><td>1</td><td>District Code</td><td>Alphameric</td><td>64</td><td>Yes</td><td>The code is given to the district by the state team. Eg: DC01 for Amritsar, DC02 Patiala</td></tr><tr><td>2</td><td>District Name</td><td>Text</td><td>256</td><td>Yes</td><td>Name of the district Eg: Amritsar, Patiala</td></tr><tr><td>3</td><td>Sub-district Code</td><td>Text</td><td>256</td><td>Yes</td><td>The code is given to the subdistrict by the state team. Eg: SDC01 for Jhabal, SDC02 Patran</td></tr><tr><td>4</td><td>Sub-district Name</td><td>Alphameric</td><td>64</td><td>Yes</td><td>Name of the sub-district Eg: Jhabal, Patran</td></tr></tbody></table>

### How to fill data <a href="#how-to-fill-data" id="how-to-fill-data"></a>

**Urban Areas**

1. Download the data template attached to this page.
2. Get a good understanding of all the headers in the template sheet, their data type, size, and definitions by referring to the ‘Data Definition’ section of this document.
3. In case of any doubt, please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Identify the districts where fire services are provided and enter their names in the District Name column.
5. Give each district a unique code and enter the code in the District Code column, next to the District Name.
6. Identify all the ULBs within each district where fire services are provided and enter their name in the ULB Name column next to its District Name.
7. Give each ULB a unique code and enter the code in the ULB Code column.
8. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

**Rural Areas**

1. Download the data template attached to this page.
2. Get a good understanding of all the headers in the template sheet, their data type, size, and definitions by referring to the ‘Data Definition’ section of this document.
3. In case of any doubt, please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Identify the districts where fire services are provided and enter their names in the District Name column.
5. Give each district a unique code and enter the code in the District Code column, next to the District Name.
6. Identify all the Sub District within each district where fire services are provided and enter their name in the Sub District Name column next to its District Name.
7. Give each Sub District a unique code and enter the code in the Sub District Code column.
8. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

## Checklist <a href="#checklist" id="checklist"></a>

The checklist is a set of activities to be performed once the data is filled into a template to ensure data type, size, and format of data is as per the expectation. These activities have been divided into 2 groups as given below.

### Common Checklist <a href="#common-checklist" id="common-checklist"></a>

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="102.33333333333331">Sr. No.</th><th width="445">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of.</td><td>​<a href="https://digit-discuss.atlassian.net/wiki/spaces/DO/pages/502203140/Checklist">Checklist</a>​</td></tr></tbody></table>

### Entity Specific Checklist <a href="#entity-specific-checklist" id="entity-specific-checklist"></a>

This checklist covers the activities which are specific to the entity.

<table><thead><tr><th width="93.33333333333331">Sr. No.</th><th width="411">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>District Codes, Sub District Codes, and ULB Codes should be alphanumeric and Unique.</td><td><p>ULB01: Amritsar</p><p>SDC01: Jhabal</p></td></tr><tr><td>2</td><td>District Name, Sub District Name, and ULB Name should not contain any special characters.</td><td><p>Amritsar : [Allowed]</p><p>#Amritsar! : [Not allowed]</p></td></tr></tbody></table>

## Attachments <a href="#attachments" id="attachments"></a>

{% file src="../../../../.gitbook/assets/Sample configuration data - Area Master.xlsx" %}

{% file src="../../../../.gitbook/assets/Configuration data template - Area Master.xlsx" %}
