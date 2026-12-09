# KPI Acceptance

### Introduction

Key Performance Indicators(KPI) are a way of showing certain insights from the data available which would help the key management authorities to take important business decisions in order to improve the business, enhance the business process and help the people improve the way of functioning. This exercise largely becomes dependent on the data.

The insight could be shown in various available forms such as line graph, bar graph or a tabular format.

### Data Table

<table><thead><tr><th width="154"></th><th></th><th></th><th></th></tr></thead><tbody><tr><td><strong>Sr. No</strong></td><td><strong>Module*</strong></td><td><strong>KPI Chart Type*</strong></td><td><strong>Description*</strong></td></tr><tr><td><ol><li></li></ol></td><td>PGR</td><td>Line Chart</td><td>Showing the status of closed complaints over a year month-wise</td></tr><tr><td></td><td></td><td>Pie Chart</td><td>Showing the various type of complaints</td></tr><tr><td></td><td></td><td>Metric</td><td>Showing the rate of different complaint status by percentage in a tabular format</td></tr><tr><td>2.</td><td>Property Tax</td><td>Horizontal Bar Graph</td><td>Showing the various information about property application status month-wise over a year</td></tr></tbody></table>

### Procedure

#### Data Definition

| Sr. No. | Column Name    | Data Type | Data Size | Mandatory | Description                                                                              |
| ------- | -------------- | --------- | --------- | --------- | ---------------------------------------------------------------------------------------- |
| 1       | Module Name    | Text      | 256       | Yes       | The name of the module for which the KPI chart types have to be defined                  |
| 2       | KPI Chart Type | Text      | 256       | Yes       | The type of chart which has to display information                                       |
| 3       | Description    | Text      | 256       | Yes       | A brief description of the information that the chart has to display. Steps to fill Data |

#### Steps to fill Data

1. Download the data template attached to this page.
2. Get a good understanding of all the headers in the template sheet, their data type, size, and definitions by referring to the ‘Data Definition’ section of this document.
3. In case of any doubt, please reach out to the person who has shared this template with you to discuss and clear your doubts.
4. Present the client with information about various available chart types.
5. Show the client how the various KPI’s will look on the web page by showing the reference page from the attachments.
6. After which the gather the information for various chart types and the information that the chart types have to display in the description column.
7. Verify the data once again by going through the checklist and making sure that each and every point mentioned in the checklist is covered.

### Checklist

This checklist covers all the activities which are common across the entities.

| Sr. No. | Checklist Parameter                                                               | Example                                                                                                                   |
| ------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 1       | Make sure that each and every point in this reference list has been taken care of | [Checklist](../../../../deploy/configure-digit/configuring-master-data-templates/module-setup/common-config/checklist.md) |

#### Entity Specific Checklist

This checklist covers the activities which are specific to the entity:

| Sr. No.            | Checklist Parameter                                                                                          | Example |
| ------------------ | ------------------------------------------------------------------------------------------------------------ | ------- |
| <ol><li></li></ol> | Make sure that the chart types are chosen from the list of available chart types from the attachment section | -       |

### Attachment

{% file src="../../../../.gitbook/assets/configurable-data-template-kpi-acceptance-v1.xlsx" %}
Configuration Data Template&#x20;
{% endfile %}

{% file src="../../../../.gitbook/assets/configurable-sample-data-kpi-acceptance-v1.xlsx" %}
Sample Data
{% endfile %}

{% file src="../../../../.gitbook/assets/list-of-available-chart-types-v1.xlsx" %}
List of Available Chart Types
{% endfile %}

{% file src="../../../../.gitbook/assets/sample-pgr-dashboard.pdf" %}
Sample PGR Dashboard
{% endfile %}
