---
description: Business requirements for iFIX
---

# Functional Specifications

{% hint style="info" %}
Make sure to read this in conjunction with the following documents:

1. [iFIX Bluebook](https://content.gitbook.com/content/ZRbAD9M3aULWrmEwxzIJ/blobs/GmzK84BjzQ3LNq3PCql6/PFM%20Bluebook%20Draft%202.pdf)
2. [iFIX Pitch Deck](https://docs.google.com/presentation/d/1OFbeQlmQ4rwNeMzySl_eGIeoj2SHGE2E/edit#slide=id.g14040709d96_0_0)
{% endhint %}

## Overview

This page provides the details of the fiscal event-based approach for building out iFIX as an information exchange platform. These details are used to define the technical specifications for iFIX and the functional specifications that are open for validation and inputs internally and from the ecosystem.

## Abbreviations & Common Terms

<table data-header-hidden><thead><tr><th width="139"></th><th></th></tr></thead><tbody><tr><td>AD</td><td>Administrative Department</td></tr><tr><td>ADFA</td><td>Assistant Director, Finance &#x26; Accounts</td></tr><tr><td>BCO</td><td>Budget Controlling Officer</td></tr><tr><td>BFC</td><td>Budget Finalisation Committee</td></tr><tr><td>BE</td><td>Budget Estimate</td></tr><tr><td>COA</td><td>Chart of Accounts</td></tr><tr><td>CS</td><td>Central Sector Schemes</td></tr><tr><td>CSS</td><td>Centrally Sponsored Schemes</td></tr><tr><td>DDO</td><td>Drawing &#x26; Disbursement Officer</td></tr><tr><td>DPR</td><td>Detailed Project Report</td></tr><tr><td>DWSS</td><td>Department of Water Supply and Sanitation</td></tr><tr><td>FD</td><td>Finance Department</td></tr><tr><td>FFC</td><td>Fifteenth Finance Commission</td></tr><tr><td>HoD</td><td>Head of the Department</td></tr><tr><td>IFMS</td><td>Integrated Financial Management System</td></tr><tr><td>RE</td><td>Revised Estimate</td></tr><tr><td>SNA</td><td>Single Nodal Account</td></tr><tr><td>SPS</td><td>State Plan Schemes</td></tr></tbody></table>

## Scope

The specifications have been defined from the lens of a sub-national government (state in the current context) and will be limited to interactions from a financial information perspective. The interactions in the scope of the current draft are:

1. State Finance Department (FD) and Central (National) Government
2. State Finance Department (FD) and [Line Department(s)](#user-content-fn-1)[^1]\[1] at state
3. State Line Department’s interactions with other line departments
4. State Line Department’s interactions with government autonomous bodies including local government and/or non-government agencies

The current draft of specifications was built using publicly available information and inputs from the Department of Water Supply and Sanitation (DWSS), Punjab, and the Finance Department, Punjab.

Financial information-related interactions of the Central Government with other Central Line Departments are out of the scope of the current draft.

For further details on the context of this document and our approach to reimagining Public Finance Management refer to the [Bluebook](https://docs.google.com/document/d/1r0QuzqAeXPo6LV7_iLSg8o00cGHbUkNBTGBpV5LZff8/edit?usp=sharing_eil_m\&ts=6274fd59).

## Fiscal Events-Based Approach&#x20;

The broad objective of iFIX is to enable the flow of reliable and verifiable fiscal information on time. Recognizing the multiplicity of unique types of information flows in the current PFM system, iFIX aims to simplify the information flow network. The key driver of this simplification is the application of standardised formats for fiscal information exchange. To arrive at a crystallised set of formats and protocols covering all fiscal information exchanges follow the steps below:

* **Step 1** - Define what is a fiscal event (and its types) or what is the scope of relevant fiscal information from an iFIX perspective (refer to [Fiscal Events Based Approach](functional-specifications.md#fiscal-events-based-approach) section)&#x20;
* **Step 2** - Document the current public finance management processes at a generic level, i.e. defined using actors, verbs, inputs and outputs to ensure they are representative of all minor variants of the process at the level of various sub-national governments in India. (refer to tables in [Inferring Fiscal Events from As-is-Process Flows](functional-specifications.md#_heading-h.dpekk1enhkmz), columns 1-6)&#x20;
* **Step 3** - Apply the definition of the fiscal event to the current processes to collapse or abstract the fiscal event essence of the whole process to a set of fiscal events. (refer to tables in [Inferring Fiscal Events from As-is-Process Flows](functional-specifications.md#_heading-h.dpekk1enhkmz), columns 7-9).
* **Step 4** - Extract the current data attributes used for fiscal information exchange to define the format for fiscal information exchange. (refer to tables in [Inferring Fiscal Events from As-is-Process Flows](functional-specifications.md#_heading-h.dpekk1enhkmz), columns 10)

## Definition of Fiscal Event&#x20;

Events that trigger the generation of relevant fiscal information, at any stage in the budget cycle, are termed fiscal events. To be classified as a fiscal event, the event will need to meet one of the following criteria:&#x20;

**Transaction-Based Fiscal Events:** Such fiscal events are triggered when there is fiscal information being generated due to an actual change of hands of a financial asset or in simple words due to a financial transaction.&#x20;

**Non-Transactional Fiscal Events:** While numerous non-transactional events occur throughout the budget cycle, these are termed Fiscal events only if they meet at least one of the following criteria:&#x20;

* **Minimum Degree of Finality:** A non-transactional event will be considered a fiscal event only when the action resulting from or the document produced from the event has definitive implications for the budgetary cycle. **Examples:**&#x20;
  1. A draft of the budget that has been prepared at the state line department level (DDO) and sent to the next competent authority (BCO) for approval will trigger a fiscal event. The reason for this is that it is assumed that the line department at its level has done the calculations for arriving at a final figure which then needs to be approved by the next competent authority.&#x20;
  2. For any payments to be made out of state treasury, any verbal/ email-based intra-Finance department go-ahead (between State Treasury and Cash Planning Department) to make the payment will not be considered a Fiscal Event. Only the generation of Payment Advice to the concerned bank will trigger a fiscal event.&#x20;
* **Change in ability to claim/ use/ dispose of a financial asset:** A non-transactional event will be considered a fiscal event if it results in (de-)authorizing a certain individual or entity to claim/ utilize/ dispose of a financial asset. **Examples:**&#x20;
  1. Allocation of the budget by the department to respective DDOs authorises the DDOs to utilize the funds as planned in the budget and will trigger a fiscal event.

## Types of Fiscal Events&#x20;

The fiscal information generated during each fiscal event needs to be recorded in a specific format for exchange. Based on the current budgetary practices and guidelines followed at the sub-national and national levels in India, the fiscal events triggered during the budget cycle can be classified into four major types:&#x20;

1. **Revenue Receipts:** Revenue receipts comprise receipts that do not result in the creation of a liability on the government. The total revenue receipts include the State’s Own Tax and Non-Tax revenues and Grants-in-Aid and Share in Central Taxes from the Government of India. The non-tax revenues consist mainly of interest and dividends on investments made by the Government, fees and other receipts for services rendered by the Government.&#x20;
2. **Capital Receipts:** The capital receipts are loans raised by the Government from the public (these are termed as market loans), borrowings by the Government through the sale of Treasury Bills, the loans received from Central Government and bodies, disinvestment receipts and recoveries of any loans and advances given.&#x20;
3. **Revenue Expenditure:** Revenue expenditure is for the normal running of different Government Departments and for the rendering of various services, making interest payments on debt, meeting subsidies, grants in aid, etc. Broadly, the expenditure which does not result in the creation of assets for the Government of India is treated as revenue expenditure. All grants given by the State are also treated as revenue expenditure even though some of the grants may be used for the creation of capital assets.&#x20;
4. **Capital Expenditure:** Capital payments consist of capital expenditure on the acquisition of assets like land, buildings, machinery, and equipment, as well as investments in shares, etc., and loans and advances made by the State Government to boards, corporations and other institutions.

## Fiscal Event - Sub-Types&#x20;

Further within each major type of fiscal event, there are varied types of events. To enable information exchange using an easily understandable and standardised format, subtypes of fiscal events are identified based on the similarity in nature of fiscal information generated due to these events.

{% tabs %}
{% tab title="Estimate" %}
This event results in fiscal information containing a high-level view regarding the amount of receipts/ expenditure expected/needed.&#x20;

Revenue receipts - ☑️

Capital receipts - ☑️

Revenue expenditure - ☑️

Capital expenditure - ☑️
{% endtab %}

{% tab title="Plan" %}
Event resulting in fiscal information containing a detailed view regarding **how** the estimated receipts/ expenditure will be met/ utilized.

Revenue receipts - <mark style="color:blue;">**☑️**</mark>

Capital receipts - <mark style="color:blue;">**☑️**</mark>

Revenue expenditure - <mark style="color:blue;">**☑️**</mark>

Capital expenditure - <mark style="color:blue;">**☑️**</mark>
{% endtab %}

{% tab title="Demand" %}
Event resulting in fiscal information containing a request for **transfer or payment of money into** the government account.

Revenue receipts - <mark style="color:blue;">**☑️**</mark>

Capital receipts - <mark style="color:blue;">**☑️**</mark>

Revenue expenditure -&#x20;

Capital expenditure -&#x20;
{% endtab %}

{% tab title="Bill" %}
Event resulting in fiscal information containing a request for **transfer or payment of money out** of the government account.

Revenue receipts -&#x20;

Capital receipts -&#x20;

Revenue expenditure - <mark style="color:blue;">**☑️**</mark>

Capital expenditure - <mark style="color:blue;">**☑️**</mark>
{% endtab %}

{% tab title="Receipt" %}
Event resulting in fiscal information containing **banking transaction initiation details for any fund transferred into** the government account.

Revenue receipts - <mark style="color:blue;">**☑️**</mark>

Capital receipts - <mark style="color:blue;">**☑️**</mark>

Revenue expenditure -&#x20;

Capital expenditure -&#x20;
{% endtab %}

{% tab title="Payment" %}
Event resulting in fiscal information containing **banking** **transaction initiation details for any fund transferred out** of the government account.

Revenue receipts -&#x20;

Capital receipts -&#x20;

Revenue expenditure - <mark style="color:blue;">**☑️**</mark>

Capital expenditure - <mark style="color:blue;">**☑️**</mark>
{% endtab %}

{% tab title="Debit" %}
Event resulting in fiscal information containing **banking transaction completion details for any fund transferred out** of the government account.

Revenue receipts -&#x20;

Capital receipts -&#x20;

Revenue expenditure - <mark style="color:blue;">**☑️**</mark>

Capital expenditure - <mark style="color:blue;">**☑️**</mark>
{% endtab %}

{% tab title="Credit" %}
Event resulting in fiscal information containing **banking transaction completion details for any fund transferred into** the government account.

Revenue receipts - <mark style="color:blue;">**☑️**</mark>

Capital receipts - <mark style="color:blue;">**☑️**</mark>

Revenue expenditure -&#x20;

Capital expenditure -&#x20;
{% endtab %}
{% endtabs %}

## Application of Fiscal Event Framework to As-Is-Processes <a href="#heading-h.alq7gywy6wog" id="heading-h.alq7gywy6wog"></a>

### Overview of Budget Cycle <a href="#heading-h.1fob9te" id="heading-h.1fob9te"></a>

The Budget Cycle comprises the following stages:

1. Budget Planning
2. Budget Preparation
3. Budget Approval
4. Budget Allocation
5. Budget Execution
6. Budget Accounting
7. Budget Auditing

Additionally, budget planning is an activity that sits outside of the Budget Cycle and takes place throughout the year based on need. Examples:

* A scheme/project announced by a state government official can happen at any point of the year, the planning for which begins right after the announcement. Thereafter, all the required approvals happen and estimates are prepared accordingly which then feed into the budget preparation phase of the budget cycle
* Planning for already approved projects and planning to get approval

## Inferring Fiscal Events from As-is-Process Flows <a href="#heading-h.dpekk1enhkmz" id="heading-h.dpekk1enhkmz"></a>

### Budget Planning <a href="#heading-h.ct0q1iwgpx6j" id="heading-h.ct0q1iwgpx6j"></a>

**Process for Planning for the New Projects/ Schemes (for Revenue and Capital Expenditure)**

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors (2)</th><th>Input (3)</th><th>Verb &#x26; Noun (4) </th><th>Output (5)</th><th>Attributes (6)</th><th>Does it trigger a fiscal event (7)</th><th>Fiscal Event Type (8)</th><th>Fiscal Event Sub Type (9)</th><th>Data Attributes for iFIX (10)</th></tr></thead><tbody><tr><td><strong>Department/s</strong></td><td>Announcement of the new Project/ Scheme by Chief Minister/ Department Minister</td><td>Create project/scheme</td><td>New Project/ Scheme created</td><td>Announcement Date, Place, Project/Scheme Name, Department Name, Financial Year, Announcement By</td><td>N</td><td>-</td><td></td><td><p><strong>DPR Preparation and Approval</strong></p><p><strong>CORE:</strong> Name of project, Type of Project, Goal &#x26; Objectives (Outcome) of the Project, Work Plan, Source of funding, Major milestones, Outputs of each activity, Cost of each Activity, Total Cost of the Project</p><p><strong>ANCILLARY:</strong> Administrative Approval Date, Approved By, Approval Remarks, Rejection Remarks,</p></td></tr><tr><td><strong>HoD</strong></td><td>New Project/ Scheme created</td><td>Draft Detailed Project Report</td><td>Drafted DPR</td><td>Name of project, Type of Project, Goal &#x26; Objectives (Outcome) of the Project, Work Plan, Source of funding, Major milestones, Outputs of each activity, Cost of each Activity, Total Cost of the Project</td><td>Y</td><td>Plan</td><td>DPR</td><td></td></tr><tr><td><strong>Administrative Department (AD)</strong></td><td>Drafted DPR</td><td>Review DPR</td><td>Approved DPR</td><td>Administrative Approval Date, Approved By, Remark</td><td>Y</td><td>Plan</td><td>DPR</td><td></td></tr><tr><td><strong>Administrative Department (AD)</strong></td><td>Drafted DPR</td><td>Review the DPR</td><td><p>Rejected DPR</p><p>Sent to HoD for review</p></td><td>Remarks for rejecting the DPR</td><td>Y</td><td>Plan</td><td>DPR</td><td></td></tr><tr><td><strong>Chief Minister/ Department Minister</strong></td><td>Approved DPR</td><td>Review the DPR</td><td>Approved DPR with administrative sanction</td><td>Administrative sanction date, Approved By, Remark</td><td>Y</td><td>Plan</td><td>DPR</td><td></td></tr><tr><td><strong>Chief Minister/ Department Minister</strong></td><td>Approved DPR</td><td>Review the DPR</td><td><p>Rejected DPR</p><p>Sent to AD for review</p></td><td>Remarks for rejecting the DPR</td><td>Y</td><td>Plan</td><td></td><td></td></tr><tr><td><strong>AD/ HoD</strong></td><td>Approved DPR with administrative sanction</td><td><p>Prepare Financial sanction proposal</p><p>Prepare case for financial sanction</p></td><td>Financial sanction proposal</td><td>Project Name, total Budget, Multi Year Plan, Financial Year, Project Start Year, Project Duration, Remark, Proposed COA, Amount</td><td>Y</td><td>Plan</td><td></td><td><p><strong>Financial Sanction Preparation and Approval</strong></p><p><strong>CORE:</strong> Name of project, Type of Project, Goal &#x26; Objectives (Outcome) of the Project, Work Plan, Mode of funding, Funding Agency, Major milestones, Outputs of each activity, Cost of each Activity, Total Cost of the Project</p><p><strong>ANCILLARY:</strong> Administrative Approval Date, Approved By, Approval Remarks, Rejection Remark</p></td></tr><tr><td><strong>FD/Planning Department</strong></td><td>Financial sanction proposal</td><td>Review financial sanction proposal</td><td>Approved, Generate Financial Sanction</td><td>Financial Year, Sanction No., Sanction Date, Sanction Amount, COA</td><td>Y</td><td>Plan</td><td></td><td></td></tr><tr><td><strong>FD/Planning Department</strong></td><td>Financial sanction proposal</td><td>Review Financial Sanction</td><td><p>Rejected</p><p>Objection sent to HoD for consideration and review</p></td><td>Remarks for rejecting financial proposal</td><td>Y</td><td>Plan</td><td></td><td></td></tr><tr><td><strong>AD/ HoD</strong></td><td>Approved DPR with financial sanction</td><td>Prepare plan for budget provision and send to the FD via BFC</td><td>Budget provision[2] (as RE for the current fiscal year)</td><td><p>Department Name, Project Name, Project Amount,</p><p>Financial Year,</p><p>COA</p></td><td>Y</td><td>Plan</td><td></td><td></td></tr></tbody></table>

#### Budget Preparation <a href="#heading-h.3rdcrjn" id="heading-h.3rdcrjn"></a>

#### Budget Preparation for Revenue Receipt <a href="#heading-h.a1fbazxymndl" id="heading-h.a1fbazxymndl"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event?</th><th>Fiscal event type</th><th>Fiscal event sub type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Finance Department</strong></td><td></td><td><p>Issue Budget Circular along with Budget Calendar</p><p>Budget Circular is issued to all departments inviting estimates of expenditure (Revenue) of the respective department</p></td><td>Budget Circular along with budget calendar issued</td><td>Department name, annual revenue expenditure estimates (BE and RE both), Demand for Grant details, Details of competent authority (BCO, DDO), dates</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>Estimating Officer / DDO/HoD</strong></td><td>Budget Circular</td><td><p>Prepare expenditure (Revenue) estimates</p><p>Estimating officers prepare Budget Estimate for current FY and Revised Estimate for previous FY based on historic trends, projection of future demand and effect of any policy change to be formulated by the department/State</p></td><td>Budget Estimate for current FY and Revised Estimate for previous FY created</td><td>Department Name, COA details, estimated revenue expenditure, changes in pay scale,, no. of employee, electricity tariffs, interest rates etc,</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Inputs for Department Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name, COA details, estimated revenue expenditure</p><p><strong>ANCILLARY:</strong> changes in pay scale,, no. of employee, electricity tariffs, interest rates etc,</p></td></tr><tr><td><strong>Estimating Officer / DDO</strong></td><td>Budget and Revised Estimated</td><td>Upload on IFMS</td><td>Budget and Revised Estimates uploaded on IFMS</td><td>Department Name, COA details, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>HoD</strong></td><td>Budget and Revised Estimates prepared by DDO</td><td>Scrutinize the estimates</td><td>Approved/rejected/modified estimates</td><td>Department Name, COA details, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Department Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name,COA, estimated revenue expenditure</p><p><strong>ANCILLARY:</strong> Remarks for cuts and modifications introduced by HoD, AD etc.</p></td></tr><tr><td><strong>AD</strong></td><td>Approved estimates by HoD</td><td>Scrutinize the estimates</td><td>Approved/rejected/modified estimates</td><td>Department Name, COA details, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by AD</td><td>Form Budget Finanilization Committee to scrutinize the submitted estimates</td><td>Approved/rejected/modified estimates by BFC</td><td>Department Name, COA details, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>State Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name,COA, estimated revenue expenditure</p><p><strong>ANCILLARY:</strong> Remarks for cuts and modifications introduced by BFC, Cabinet etc.</p></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by BFC</td><td><p>Prepare budget documents for submission to cabinet for approval</p><p>FD makes any necessary changes to the received estimates and consolidate s department-wise detailed estimates</p></td><td>Budget documents</td><td>Department Name,COA, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by BFC</td><td>Communicate details of finalized estimates to concerned ADs of departments for information</td><td>Consolidated department-wise estimates</td><td>Department Name, COA details, estimated revenue expenditure</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Budget documents</td><td><p>Prepare memorandum based on the budget documents and submit</p><p>to the Cabinet for approval</p></td><td>Memorandum containing all budget documents</td><td>Multiple Documents - Annual Financial Statement, Expenditure Budget, Budget At A Glance</td><td>N</td><td>-</td><td></td><td>-</td></tr></tbody></table>

#### Budget Preparation for Capital Expenditure - Capital Outlay <a href="#heading-h.mir2oad37wa5" id="heading-h.mir2oad37wa5"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Planning Department</strong></td><td></td><td><p>Issue planning Circular along with meeting Calendar</p><p>Planning circular is issued to all departments inviting ceiling of expenditure (Project/Scheme) of the respective department</p></td><td>Planning Circular along with meeting calendar issued</td><td><p>Department Name,</p><p>Meeting Date</p></td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>Department HoD</strong></td><td>Discussion on ceiling for New project/Scheme</td><td><p>Planning Dept given the budget ceiling</p><p>In the discussion, planning department define the ceiling for the budget preparation for the respective department</p></td><td>Defined the Budget ceiling for new project/Scheme</td><td>Department name, annual New capital/Project expenditure ceiling,, Details of competent authority (HoD, DDO), dates</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td></td><td><p>Issue Budget Circular along with Budget Calendar</p><p>Budget Circular is issued to all departments inviting estimates of expenditure (capital) of the respective department</p></td><td><p>Budget Circular along with budget calendar issued</p><p>Profile with all relevant details created which can be edited, enabled, disabled</p></td><td>Department name, annual capital outlay estimates (BE and RE both), Demand for Grant details, Details of competent authority (BCO, DDO), dates</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>Estimating Officer / DDO/HoD</strong></td><td>Budget Circular</td><td><p>Prepare expenditure (Capital) estimates under the defined ceiling by the planning dept.</p><p>Estimating officers prepare Budget Estimate for current FY and Revised Estimate for previous FY based on historic trends, projection of future demand and effect of any policy change to be formulated by the department/State</p></td><td>Budget Estimate for current FY and Revised Estimate for previous FY created</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Inputs for Department Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name, COA details, estimated capital outlay</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>Estimating Officer / DDO</strong></td><td>Budget and Revised Estimated</td><td>Upload on IFMS</td><td>Budget and Revised Estimates uploaded on IFMS</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>HoD</strong></td><td>Budget and Revised Estimates prepared by DDO</td><td>Scrutinize the estimates</td><td>Approved/rejected/modified estimates</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Department Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name, COA details, estimated capital outlay</p><p><strong>ANCILLARY:</strong> Remarks for cuts and modifications introduced by HOD, BCO, Planning Department etc.</p></td></tr><tr><td><strong>AD</strong></td><td>Approved estimates by BCO</td><td>Scrutinize the estimates</td><td>Approved/rejected/modified estimates</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Planning Department</strong></td><td>Approved estimated by AD</td><td>Scrutinize the estimates</td><td>Approved/rejected/modified estimates</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by PD</td><td>Form Budget Finanilization Committee to scrutinize the submitted estimates</td><td>Approved/rejected/modified estimates by BFC</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>State Level Proposed Budget</strong></p><p><strong>CORE:</strong> Department Name, COA details, estimated capital outlay</p><p><strong>ANCILLARY:</strong> Remarks for cuts and modifications introduced by BFC, Cabinet etc.</p></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by BFC</td><td><p>Prepare budget documents for submission to cabinet for approval</p><p>FD makes any necessary changes to the received estimates and consolidate department-wise detailed estimates</p></td><td>Budget documents</td><td>Department Name,COA, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Approved estimates by BFC</td><td>Communicate details of finalized estimates to concerned ADs of departments for information</td><td>Consolidated department-wise estimates</td><td>Department Name, COA details, estimated capital outlay</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Finance Department</strong></td><td>Budget documents</td><td><p>Prepare memorandum based on the budget documents and submit</p><p>to the Cabinet for approval</p></td><td>Memorandum containing all budget documents</td><td>Multiple Documents - Annual Financial Statement, Expenditure Budget, Budget At A Glance</td><td>N</td><td>-</td><td></td><td>-</td></tr></tbody></table>

#### Budget Approval <a href="#heading-h.26in1rg" id="heading-h.26in1rg"></a>

#### Budget Approval from Legislature (Same process for Revenue and Capital nature Receipts and Expenditures) <a href="#heading-h.gwrsc6eujdfv" id="heading-h.gwrsc6eujdfv"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Finance Department</strong></td><td>Memorandum containing all budget documents</td><td>Present to the Legislative Assembly</td><td>Budget speech of the FM</td><td>Priorities of the Government, Current status of some important existing schemes, New schemes and programmes to be launched during the ensuing year, Tax/Tariff proposals and reliefs to be granted, if any, Summary of Revised Estimates and Budget Estimates</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Memorandum containing all budget documents</td><td>General discussion on the budget as a whole and/or on any question of principle or policy involved therein</td><td>Tabling of the Budget Documents</td><td>Not Applicable</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Memorandum containing all budget documents</td><td>Vote on Demand for Grants</td><td>Voted Demand for Grants</td><td>Demand No., Department Name, COA, Amount for BE, RE and Actuals</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Demand for Grants</td><td>Introduce Appropriation Bill</td><td>Appropriation Bill</td><td></td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Appropriation Bill</td><td>Obtain Governor’s assent</td><td>Appropriation Act</td><td></td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Appropriation Act</td><td>Issue a circular authorising incurring of expenditure as per guidelines contained in the Appropriation Act</td><td>Circular containing details as per the Appropriation Act</td><td></td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Finance Department</strong></td><td>Appropriation Act</td><td>Issue notification in the Official Gazette</td><td>Gazette notification</td><td></td><td>N</td><td>-</td><td>-</td><td>-</td></tr></tbody></table>

#### Budget Allocation <a href="#heading-h.z6qg446wx9q9" id="heading-h.z6qg446wx9q9"></a>

#### Communication and Distribution of funds (Same process for Revenue and Capital nature Expenditure) <a href="#heading-h.m2hnupfmxk74" id="heading-h.m2hnupfmxk74"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Finance Department</strong></td><td>Circular containing details as per the Appropriation Act</td><td>Upload budget for department on IFMS</td><td><p>Budget by department</p><p>There is detailed information of allotments placed at the disposal of each department during the budget year</p></td><td>Department name, Department code, COA heads, amount, financial year, authorization authority with details</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>State Level Approved Budget</strong></p><p><strong>CORE:</strong> Department name, Department code, COA heads, amount, financial year</p><p><strong>ANCILLARY:</strong> Authorization authority with details</p></td></tr><tr><td><strong>Finance Departmen</strong>t</td><td>Circular containing details as per the Appropriation Act</td><td>Send the minutes of the meeting of BFC to the concerned AD</td><td>Minutes of the BFC</td><td>Department name, Department code, COA heads, amount, financial year, authorization authority with details</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>AD</strong></td><td>Minutes of the BFC</td><td>Issue orders for DDO-wise estimates</td><td>Order to prepare DDO wise estimates</td><td>Department name, Department code, COA heads, amount, financial year, authorization authority with details</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>HoD</strong></td><td>Order to prepare DDO wise estimates</td><td>Prepare DDO wise estimates</td><td>DDO wise estimates available on IFMS</td><td>Department name, Department code, COA heads, amount, financial year, authorization authority with details, DDO Name and Code</td><td>Y</td><td>Estimate</td><td>Approved Estimate</td><td><p><strong>DDO Level Approved Budget</strong></p><p><strong>CORE:</strong> Department name, Department code, COA heads, amount, financial year, DDO Name and Code</p><p><strong>ANCILLARY:</strong> Authorization Authority with Details</p></td></tr><tr><td><strong>DDO</strong></td><td>DDO wise estimates available on IFMS</td><td>View allocation on IFMS</td><td>DDO receives details of allotments provided for expenditure</td><td>Department name, Department code, COA heads, amount, financial year, DDO Name and Code</td><td>Y</td><td>Estimate</td><td>Approved Estimate</td><td></td></tr></tbody></table>

#### Budget Execution <a href="#heading-h.l4vmtwbogqv" id="heading-h.l4vmtwbogqv"></a>

#### Request for Release of Funds from State Treasury - Scheme-related Capital Expenditure <a href="#heading-h.g5mnubezhlw9" id="heading-h.g5mnubezhlw9"></a>

**Release of funds to DDO**

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>DDO</strong></td><td>60% of first tranche of project/scheme funds utilized</td><td>Prepare Utilization Certificate</td><td>Utilization Certificate</td><td>Department name, department code, Vendor name, project details, work done against total deliverable, amount sanctioned, amount utilized, balance amount, DDO name and DDO code</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>HoD/AD</strong></td><td>Utilization Certificate</td><td>Review utilization certificate</td><td>Approved, forward to FD with demand request</td><td>Department name, department code, Vendor name, project details, work done against total deliverable, amount sanctioned, amount utilized, balance amount, amount requested (next tranche), DDO name and DDO code</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>FD</strong></td><td>Utilization Certificate, and demand request</td><td>Review utilization certificate and demand request</td><td><p>Approve next tranche</p><p>Amount reflected on IFMS, visible to HoD</p></td><td>Approved UC + Department name, department code, amount, COA</td><td>Y</td><td>Demand</td><td></td><td><p><strong>Demand Request by DDO</strong></p><p><strong>CORE:</strong> Department name, department code, amount, COA, DDO name and DDO code</p><p><strong>ANCILLARY: (</strong>Approved UC: Department name, department code, Vendor name, project details, work done against total deliverable, amount sanctioned, amount utilized, balance amount, DDO name and DDO code)</p></td></tr><tr><td><strong>HoD</strong></td><td>Approved next tranche information</td><td>Inform to respective DDO</td><td>Amount reflected on IFMS, visible to DDO</td><td>Department name, department code, amount, COA, DDO name and DDO code</td><td>Y</td><td>Demand</td><td></td><td></td></tr></tbody></table>

**Work awarded to the vendor**

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>HoD/DDO</strong></td><td>Approved DPR with financial sanction</td><td><p>Invite bids from vendor/contract for work</p><p>Review process of tender</p></td><td>Bid invitation</td><td>Bid Reference no. Department name, Project details, date of bid invitation, selection/eligibility criteria<br>Bid Reference no.</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>HoD/DDO</strong></td><td>Bid invitation</td><td>Award work to a vendor/contractor</td><td>Work awarded to vendor/contractor</td><td>Bid Reference no. , Vendor name, date of award of work, Project details - name, terms and conditions, deliverables expected, vendor account details, Tender value, Contract rate</td><td>Y</td><td>Plan</td><td></td><td><p><strong>Work Allocation to Vendor</strong></p><p><strong>CORE:</strong> Bid Reference No., Contract Reference No., Vendor Name<strong>,</strong> Vendor account details, Tender value, Contract rate, Date of award, Project Name</p><p><strong>ANCILLARY:</strong> Project Details- Terms and Conditions, Deliverables expected</p></td></tr><tr><td><strong>HoD/DDO</strong></td><td>Contract sign</td><td>Create Work order/purchase order</td><td>Work Execution start</td><td>Bid Reference no., Contract Reference No., Vendor name, date of award of work, project details - name, terms and conditions, deliverables expected, vendor account details, Tender value, Contract rate</td><td>Y</td><td>Plan</td><td></td><td></td></tr></tbody></table>

**Work bill payment to the vendor**

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Vendor</strong></td><td>Work execution</td><td>Execute work and submit bill with Physical report of assign work</td><td>Physical report with invoice bill</td><td>Vendor name, date of award of work, project details - terms and conditions, deliverables expected, vendor account details, physical report, tender value, contract rate, invoice amount, date</td><td>Y</td><td>Bill</td><td></td><td><p><strong>Bill Generation by Vendor</strong></p><p><strong>CORE:</strong> Work order reference, Bill date, Name of vendor, Bill amount (Gross, Deduction, Net), Bill type, Bank account details</p><p><strong>ANCILLARY:</strong></p><p><strong>(</strong>Physical Report: Vendor name, date of award of work, project details - terms and conditions, deliverables expected, vendor account details, physical report, tender value, contract rate, invoice amount, date)</p></td></tr><tr><td><strong>Vendor</strong></td><td>Eligibility criteria (Milestones, MRN, PO)</td><td><p>Submit bill</p><p>Bill submitted with an invoice covering letter as per the work done on the deliverable designed</p></td><td><p>Acknowledge bill receipt</p><p>When bill is submitted, receiving received from DDO on the invoice covering letter</p></td><td>Work order reference, Bill date, Name of vendor, Bill amount (Gross, Deduction, Net), Bill type, Vendor Bank account details</td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><strong>DDO</strong></td><td>Vendor bill</td><td><p>Review bill</p><p>DDO reviews the invoice against set rules/norms (verification process)</p></td><td>Verified vendor bill</td><td><p>Project name, Sanction, Cost, Deliverable, Timeline,</p><p>Bill amount against work done, Vendor Bank account details</p></td><td>Y</td><td>Bill</td><td></td><td><p><strong>Bill Generation by DDO</strong></p><p><strong>CORE:</strong> Bill date, Name of vendor, Bill amount (Gross, Deduction, Net), Bill type, COA head, DDO code, Department code, Vendor Bank account details, Reference No.</p><p><strong>ANCILLARY:</strong> Token No., Treasury rules, Bill approval status, Approval or Rejection Remarks, Relevant Fields from Physical Report (Project name, Sanction, Cost, Deliverable, Timeline,</p><p>Bill amount against work done, Vendor Bank account details)</p></td></tr><tr><td><strong>DDO</strong></td><td>Verified vendor bill</td><td><p>Generate bill (government format)</p><p>Bill generated by DDO based on verified bill</p></td><td><p>Bill available in department system</p><p>Bill available for sharing/uploading on treasury system</p></td><td>Bill date, Name of vendor, Bill amount (Gross, Deduction, Net), Bill type, COA head, DDO code, Department code, Vendor Bank account details . Reference No.</td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Token Section</strong></p></td><td>Bill received from DDO</td><td>Assign token number and audit officer</td><td>Bill tagged with token number reflected in Treasury system</td><td><p>Token number (Bill No.), date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Vendor Bank account details</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section - auditor, accountant and treasury officer</strong></p></td><td>Bill with token number</td><td>Audit bill (as per treasury rules)</td><td>Bill status - approved or rejected, with remark</td><td><p>Treasury rules,</p><p>bill approval status (approved or rejected, with remark)</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>Rejection criteria</td><td>Create intimation (with details for reason for rejection)</td><td>Status and rejection criteria is reflected in Department Bill system</td><td><p>Remarks</p><p>DDO reviews the remarks, rectifies the bill, and sends again to treasury for payment</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Payment Section</strong></p></td><td>Bill - approved</td><td>Generate payment advice</td><td>Payment advice pushed to banking system</td><td><p>Token number, date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Vendor Bank account details</p></td><td>Y</td><td>Payment</td><td></td><td><p><strong>Payment Advice Generation</strong></p><p><strong>CORE:</strong> Token number, date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Vendor Bank account details</p><p><strong>ANCILLARY:</strong> Payment Advice Status, Remarks</p></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice receipt</td><td>Validate payment advice</td><td>Payment advice status - accepted or rejected</td><td>Payment advice status and remarks, if rejected</td><td>Y</td><td>Payment</td><td></td><td></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice - accepted</td><td><p>Credit beneficiary account</p><p>Debit State Govt account</p></td><td>e-scroll pushed to Treasury System</td><td><p>Token number,</p><p>date, gross amount,</p><p>deduction, Vendor Bank account details</p></td><td>Y</td><td>Payment</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>e-scroll</td><td>Generate voucher number</td><td>Consolidate e-scrolls for preparation of AG accounts</td><td><p>Voucher number,</p><p>Date, Amount,</p><p>COA head, DDO code,</p><p>Department code</p></td><td>Y</td><td>Debit</td><td></td><td><p><strong>Payment Completion</strong></p><p><strong>CORE:</strong> Voucher number,</p><p>Date, Amount,</p><p>COA head, DDO code,</p><p>Department code</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice - rejected</td><td>Credit suspense head</td><td>Status and rejection criteria is reflected in Treasury system</td><td>Remarks</td><td>Y</td><td>Payment</td><td></td><td>(Included in Ancillary attributes mentioned against Row 8-10 of this process. )</td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>Rejection criteria</td><td><p>Intimation of rejection</p><p>DDO rectifies the bill and sends again to treasury for payment</p></td><td>Status and rejection criteria is reflected in Department Bill System</td><td><p>Remarks</p><p>DDO reviews the remarks, Rectifications to the bill, and</p></td><td>Y</td><td>Bill</td><td></td><td>(Included in Ancillary attributes mentioned against Row 3-7 of this process. )</td></tr></tbody></table>

#### Request for Release of Funds from State Treasury - Revenue Expenditure <a href="#heading-h.jfh1a2fl6q5" id="heading-h.jfh1a2fl6q5"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>DDO (Maker)</strong></td><td>Eligibility criteria (Monthly Salary Bill/ reimbursement of TA/Medical and Other Expenditure)</td><td><p>Submit bill</p><p>Bill submitted by the maker(DDO)</p></td><td><p>Acknowledge bill receipt</p><p>When bill is submitted to DDO officer for approval</p></td><td>Department code, DDO Code, Employee name, Bank details, Month, Year, designation, Gross Amount, Net Amount, Deduction Amount, bill type(Salary/TA/Medical and other expense ), Reference No.</td><td>Y</td><td>Bill</td><td></td><td><p><strong>Bill Generation by DDO</strong></p><p><strong>CORE:</strong> Department code, DDO Code, Employee name, Bank details, Month, Year, designation, Gross Amount, Net Amount, Deduction Amount, bill type (Salary/TA/Medical and other expense ), COA (Budget Head), Reference No.</p><p><strong>ANCILLARY:</strong> Token Number, Treasury Rules, Bill Approval Status, Approval or Rejection Remarks</p></td></tr><tr><td><strong>DDO (Approval)</strong></td><td>Revenue bill</td><td><p>Review bill</p><p>DDO reviews the bill against set rules/norms (verification process)</p></td><td>Verified Revenue bill</td><td>Department code, DDO Code, Employee name, Bank details, Month, Year, designation, Gross Amount, Net Amount, Deduction Amount, bill type(Salary/TA/Medical and other expense ), Reference No.</td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><strong>DDO</strong></td><td>Verified Revenue bill</td><td><p>Generate bill (government format)</p><p>Bill generated by DDO based on verified bill</p></td><td><p>Bill available in department system</p><p>Bill available for sharing/uploading on treasury system</p></td><td>Department code, DDO Code, Employee name, Bank details, Month, Year, designation, Gross Amount, Net Amount, Deduction Amount, bill type(Salary/TA/Medical and other expense, COA (Budget Head)</td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Token Section</strong></p></td><td>Bill received from DDO</td><td>Assign token number and audit officer</td><td>Bill tagged with token number reflected in Treasury system</td><td><p>Token number (Bill No.) , date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Bank account details</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section - auditor, accountant and treasury officer</strong></p></td><td>Bill with token number</td><td>Audit bill (as per treasury rules)</td><td>Bill status - approved or rejected, with remark</td><td><p>Treasury rules,</p><p>bill approval status (approved or rejected, with remark)</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>Rejection criteria from Treasury Audit</td><td>Create intimation (with details for reason for rejection)</td><td>Status and rejection criteria is reflected in Department Bill System</td><td><p>Remarks</p><p>DDO reviews the remarks, rectifies the bill, and sends again to treasury for payment</p></td><td>Y</td><td>Bill</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Payment Section</strong></p></td><td>Bill - approved</td><td>Generate payment advice</td><td>Payment advice pushed to banking system</td><td><p>Token number, date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Bank account details</p></td><td>Y</td><td>Payment</td><td></td><td><p><strong>Payment Advice Generation</strong></p><p><strong>CORE:</strong> Token number, date,</p><p>gross amount, deduction, net amount, COA head,</p><p>DDO code, Department code,</p><p>Bank account details</p><p><strong>ANCILLARY:</strong> Payment Advice Status, Remarks</p></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice receipt</td><td>Validate payment advice</td><td>Payment advice status - accepted or rejected</td><td>Payment advice status and remarks, if rejected</td><td>Y</td><td>Payment</td><td></td><td></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice - accepted</td><td><p>Debit State Govt account</p><p>Credit beneficiary account</p></td><td>e-scroll pushed to Treasury System</td><td><p>Token number,</p><p>date, gross amount,</p><p>deduction, Bank Account details</p></td><td>Y</td><td>Payment</td><td></td><td></td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>e-scroll</td><td>Generate voucher number</td><td>Consolidate e-scrolls for preparation of AG accounts</td><td><p>Voucher number,</p><p>Date, Amount,</p><p>COA head, DDO code,</p><p>Department code</p></td><td>Y</td><td>Debit</td><td></td><td><p><strong>Payment Completion</strong></p><p><strong>CORE:</strong> Voucher number,</p><p>Date, Amount, COA head, DDO code, Department code</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>RBI/Bank</strong></td><td>Payment advice - rejected</td><td>Credit suspense head</td><td>Status and rejection criteria is reflected in Treasury system</td><td>Remarks</td><td>Y</td><td>Payment</td><td></td><td>(Included in Ancillary attributes mentioned against Row 7-9 of this process. )</td></tr><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>Rejection criteria from RBI</td><td><p>Create intimation (with details for reason for rejection)</p><p>DDO rectifies the bill and sends again to treasury for payment</p></td><td>Status and rejection criteria is reflected in Department Bill System</td><td><p>Remarks</p><p>DDO reviews the remarks, Rectifications in the Bill</p></td><td>Y</td><td>Bill</td><td></td><td>(Included in Ancillary attributes mentioned against Row 1-6 of this process.)</td></tr></tbody></table>

#### Collection of Revenue Receipt into the State Treasury <a href="#heading-h.tp04b457sc6" id="heading-h.tp04b457sc6"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>DDO</strong></td><td>Receipt (water charges collected)</td><td><p>Create profile</p><p>DDO logs in eReceipt Module of IFMS and creates profile to start receipt deposit process</p></td><td><p>Profile created</p><p>Profile with all relevant details created which can be edited, enabled, disabled</p></td><td>User name (DDO), Department Name and Code, Treasury and Sub-Treasury Name and Code, COA Head</td><td>N</td><td>-</td><td></td><td>-</td></tr><tr><td><strong>DDO</strong></td><td>DDO profile</td><td><p>Fill Challan details</p><p>DDO fills out all necessary details including the the type of payment, bank and mode of payment</p></td><td>e-Challan created</td><td>DDO details - name, division, etc., Nature of payment, Financial Year, Period (annual, monthly, etc.), COA head, gross amount, net amount, mode of payment</td><td>Y</td><td>Demand</td><td></td><td><p><strong>Challan Created</strong></p><p><strong>CORE:</strong> DDO details - name, division, etc., Nature of payment, Financial Year, Period (annual, monthly, etc.), COA head, gross amount, net amount, mode of payment</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>DDO</strong></td><td>e-Challan</td><td><p>Deposit payment - online</p><p>DDO chooses a payment mode and fills in all required details for making payment</p></td><td>Bill Invoice reflected in IFMS eReceipt</td><td>Bank details, date and time of payment, CIN, Reference Number,</td><td>Y</td><td>Payment</td><td></td><td><p><strong>Payment Initiation</strong></p><p><strong>CORE:</strong> DDO details - name, division, etc., Nature of payment, Financial Year, Period (annual, monthly, etc.), COA head, gross amount, net amount, mode of payment</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>DDO</strong></td><td>e-Challan</td><td>Deposit payment - offline[6]</td><td>Challan</td><td>Bank details, date and time of payment, CIN, Reference Number,</td><td>Y</td><td>Payment</td><td></td><td></td></tr><tr><td><strong>Bank</strong></td><td>Deposited Challan</td><td>Credit the treasury account</td><td>E-scroll generated</td><td>UTR No., CIN, date and time of transaction, Department Code, treasury code, COA head, amount</td><td>Y</td><td>Credit</td><td></td><td><p><strong>Collection Completion</strong></p><p><strong>CORE:</strong> DDO details - name, division, etc., Nature of payment, Financial Year, Period (annual, monthly, etc.), COA head, gross amount, net amount, mode of payment</p><p><strong>ANCILLARY:</strong> None</p></td></tr><tr><td><strong>Treasury</strong></td><td>e-scroll</td><td>Generate Treasury Challan No. and consolidate all challans</td><td>Consolidated report for AG</td><td>Treasury challan No. Treasury Challan Date, Amount, COA, Department Code</td><td>N</td><td>-</td><td></td><td>-</td></tr></tbody></table>

#### Request for Supplementary Grants (Same process for Revenue and Capital Expenditure) <a href="#heading-h.ncdbym53jgn6" id="heading-h.ncdbym53jgn6"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>DDO</strong></td><td>Excess expenditure /Need for supplementary grants</td><td><p>Prepare</p><p>Statement of need of Supplementary Demand for Grants</p></td><td>Submit Statement of Supplementary Demand for Grants</td><td>Department Name and Code, Demand for Grant No., DDO code, COA, Original Appropriation, Actual Expenditure, Supplementary grant (amount) required and reasons for same</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Estimation of Supplementary Grants and Approval</strong></p><p><strong>CORE:</strong> Department Name and Code, Demand for Grant No., DDO code, COA, Original Appropriation, Actual Expenditure, Supplementary grant (amount)</p><p><strong>ANCILLARY:</strong> Reasons for supplementary grant, comments from BCO, comments from AD, Approval / Rejection Remarks</p></td></tr><tr><td><strong>BCO</strong></td><td>Statement of Supplementary Demand for Grants</td><td>Review against budget provision and prepare proposal for Supplementary Grants</td><td>Proposal for Supplementary Grants</td><td>Department Name and Code, Demand for Grant No., COA, Original Appropriation, Actual Expenditure, Supplementary grant (amount) required and reasons for same, comments of BCO</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>AD</strong></td><td>Proposal for Supplementary Grants</td><td>Review the proposal</td><td>Approved, submit proposal to FD</td><td>Department Name and Code, Demand for Grant No., COA, Original Appropriation, Actual Expenditure, Supplementary grant (amount) required and reasons for same, comments of AD</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>FD</strong></td><td>Proposal for Supplementary Grants</td><td>Review the proposal</td><td>Approved, send to Legislative Assembly for approval</td><td>Department Name and Code, Demand for Grant No., COA, Original Appropriation, Actual Expenditure, Supplementary grant (amount) required</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>FD</strong></td><td>Proposal for Supplementary Grants</td><td>Review the proposal</td><td>Rejected, send communication with remarks to AD</td><td>Remarks for rejection</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>Legislative Assembly</strong></td><td>Proposal for Supplementary Grants</td><td>Review the proposal</td><td>Approved, issue communication to FD on Supplementary Demand for Grants</td><td>Department Name and Code, Demand for Grant No., COA, Original Appropriation, Actual Expenditure, Approved Supplementary grant (amount)</td><td>Y</td><td>Estimate</td><td>Approved Estimated</td><td></td></tr></tbody></table>

#### Surrender of Excess / Savings (Same process for Revenue and Capital expenditure) <a href="#heading-h.hv9qbd7okuwa" id="heading-h.hv9qbd7okuwa"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>DDO</strong></td><td>Excess savings/Need for reappropriation</td><td><p>Prepare</p><p>Statement of expected</p><p>savings/Revised Estimates of Expenditure</p></td><td>Submit Statement of expected savings/Revised Estimates of Expenditure</td><td>Department Name and Code, Demand for Grant No., DDO code, COA, Original Appropriation, Actual Expenditure, Savings and Amount</td><td>Y</td><td>Estimate</td><td></td><td><p><strong>Excess/ Savings Estimation- and Approval</strong></p><p><strong>CORE:</strong> Department Name and Code, Demand for Grant No., DDO code, COA, Original Appropriation, Actual Expenditure, Savings/Excess,- Amount</p><p><strong>ANCILLARY:</strong> Comments from BCO, Comments from AD, Remarks for rejection</p></td></tr><tr><td><strong>BCO</strong></td><td>Statement of expected savings/Revised Estimates of Expenditure</td><td>Review against budget provision and consolidate all Revised Estimates</td><td>Approved, submit proposal to AD</td><td>Comments from BCO</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>AD</strong></td><td>Consolidate Revised Estimates</td><td>Review the Revised Estimates</td><td>Approved, submit proposal to FD</td><td>Comments from AD</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>FD</strong></td><td>Consolidated Revised Estimates</td><td>Review the proposal</td><td>Approved, upload Revised Estimates on IFMS</td><td>Department Name and Code, Demand for Grant No., DDO code, COA, Original Appropriation, Actual Expenditure, Approved Savings/Excess,- Amount</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>FD</strong></td><td>Consolidated Revised Estimates</td><td>Review the proposal</td><td>Rejected, send communication with remarks to AD</td><td>Remarks for Rejection</td><td>Y</td><td>Estimate</td><td></td><td></td></tr><tr><td><strong>FD</strong></td><td>Approved request for savings</td><td>Revoke amount under the COA of respective department</td><td>Savings surrendered under the COA of respective department</td><td>Department Name and Code, Demand for Grant No., COA, Savings, Amount surrendered</td><td></td><td></td><td></td><td></td></tr></tbody></table>

#### Budget Accounting <a href="#heading-h.35nkun2" id="heading-h.35nkun2"></a>

#### Process for monthly budget accounting/reporting for Receipts (Same Process for Revenue and Capital Receipts) <a href="#heading-h.z6m0z2htk27c" id="heading-h.z6m0z2htk27c"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><strong>Treasury</strong></td><td>e-scroll</td><td>Generate Treasury Challan No. and consolidate all challans</td><td>Consolidated challans</td><td>Treasury challan No. Treasury Challan Date, Amount, COA, Department Code</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Treasury</strong></td><td>Consolidated challans</td><td>Prepare monthly receipt report</td><td>Consolidated receipt report sent to AG</td><td>Department name and code, total budget provision, receipt in the last month, total receipts till last month of the FY, expected collections remaining</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>DDO</strong></td><td></td><td>Prepare daily/bi-weekly/monthly receipt report</td><td>Consolidated report sent to BCO</td><td>Department name and code, total budget provision, receipt in the last month, total receipts till last month of the FY, expected collections remaining</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>HoD/AD</strong></td><td>Consolidated receipt report</td><td>Review consolidated receipt report</td><td>Approved, shared with AG</td><td>Department name and code, total budget provision, receipt in the last month, total receipts till last month of the FY, expected collections remaining</td><td>N</td><td>-</td><td>-</td><td>-</td></tr></tbody></table>

#### Process for monthly budget accounting/reporting -Expenditure (Same Process for Revenue and Capital Expenditure) <a href="#heading-h.6ggr7vz6frdd" id="heading-h.6ggr7vz6frdd"></a>

<table data-view="cards" data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td><p><strong>Treasury</strong></p><p><strong>Audit Section</strong></p></td><td>e-scroll</td><td>Generate voucher number and consolidate all vouchers</td><td>Consolidated vouchers</td><td><p>Voucher number,</p><p>Date, Amount,</p><p>COA head, DDO code,</p><p>Department code</p></td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>Treasury</strong></td><td>Consolidated vouchers</td><td>Prepare monthly expenditure reports</td><td>Consolidated expenditure report sent to AG</td><td>Department name and code, COA, total budget provision, expenditure incurred in the last month, total expenditure incurred till last month of the FY, balance remaining</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>DDO</strong></td><td></td><td>Prepare monthly expenditure reports</td><td>Consolidated expenditure report sent to HoD</td><td>Department name and code, total budget provision, expenditure incurred in the last month, total expenditure incurred till last month of the FY, balance remaining</td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td><strong>HoD/AD</strong></td><td>Consolidated expenditure report</td><td>Review consolidated expenditure report</td><td>Approved, shared with AG</td><td>Department name and code, total budget provision, expenditure incurred in the last month, total expenditure incurred till last month of the FY,</td><td>N</td><td>-</td><td>-</td><td>-</td></tr></tbody></table>

#### Budget Auditing <a href="#heading-h.3dekl3ilig4s" id="heading-h.3dekl3ilig4s"></a>

#### Process for budget auditing (have to explore if there are variations for revenue and expenditure) <a href="#heading-h.m1ryvcl2l222" id="heading-h.m1ryvcl2l222"></a>

<table data-full-width="true"><thead><tr><th>Actors</th><th>Input</th><th>Verb &#x26; Noun</th><th>Output</th><th>Attributes</th><th>Does it trigger a fiscal event</th><th>Fiscal event type</th><th>Fiscal event sub-type</th><th>Data attributes for iFIX</th></tr></thead><tbody><tr><td>AG</td><td>Consolidated receipt /expenditure report received from Treasury and HoD/AD</td><td>Review consolidated receipt/expenditure report</td><td>Approved, publish final accounts</td><td>&#x3C;To be Identified></td><td>N</td><td>-</td><td>-</td><td>-</td></tr><tr><td>AG</td><td>Consolidated receipt /expenditure report received from HoD/AD</td><td>Review consolidated receipt/expenditure report</td><td>Rejected, reconcile accounts with DDO</td><td>&#x3C;To be Identified></td><td>N</td><td>-</td><td>-</td><td>-</td></tr></tbody></table>

#### Definition of Format of Fiscal Event Sub-Types <a href="#heading-h.2bn6wsx" id="heading-h.2bn6wsx"></a>

Each fiscal event extracted above will be defined in terms of

* Header
* Body
* Array of Fiscal Line Items
* Attachment
* Signature

Fiscal Events and Attributes are defined here - [https://docs.google.com/spreadsheets/d/1uyfu3n7sDxspo5BAHlpqsi4pX53UF3PFdhXwLEVV3W8/edit#gid=911136275](https://docs.google.com/spreadsheets/d/1uyfu3n7sDxspo5BAHlpqsi4pX53UF3PFdhXwLEVV3W8/edit#gid=911136275)

## Annexures <a href="#heading-h.e7muzsjolocs" id="heading-h.e7muzsjolocs"></a>

### Annexure I <a href="#heading-h.q5jvcabszgcp" id="heading-h.q5jvcabszgcp"></a>

One of the key objectives of capturing the current state processes is to ensure all the variations and varieties of processes within the defined boundary are covered. In this context, certain dimensions to be kept in mind while capturing current state processes are:

#### Definitions <a href="#heading-h.2et92p0" id="heading-h.2et92p0"></a>

#### Revenue Receipts: <a href="#heading-h.tc56kn5s66dm" id="heading-h.tc56kn5s66dm"></a>

Revenue receipts comprise receipts that do not result in the creation of a liability for the government. The total revenue receipts include the State’s Own tax and Non-Tax revenues and Grants-in-Aid and Share in Central Taxes from the Government of India. The non-tax revenues consist mainly of interest and dividends on investments made by the Government, fees and other receipts for services rendered by the Government.

#### Revenue Expenditure: <a href="#heading-h.bgyd58yqi062" id="heading-h.bgyd58yqi062"></a>

Revenue expenditure is for the normal running of different Government Departments and for rendering various services, making interest payments on debt, meeting subsidies, grants in aid, etc. Broadly, the expenditure which does not result in the creation of assets for the Government of India is treated as revenue expenditure. All grants given by the State are also treated as revenue expenditure even though some of the grants may be used for the creation of capital assets.

#### Capital Receipts: <a href="#heading-h.1vl9ll2gvr6c" id="heading-h.1vl9ll2gvr6c"></a>

#### The capital receipts are loans raised by the Government from the public (these are termed as market loans), borrowings by the Government through the sale of Treasury Bills, the loans received from Central Government and bodies, disinvestment receipts and recoveries of any loans and advances given. <a href="#heading-h.d5gp9otss31e" id="heading-h.d5gp9otss31e"></a>

#### Capital Expenditure: <a href="#heading-h.voi6fa8558ei" id="heading-h.voi6fa8558ei"></a>

Capital payments consist of capital expenditure on the acquisition of assets like land, buildings, machinery and equipment as well as investments in shares, etc., and loans and advances made by the State Government to boards, corporations and other institutions.

#### Type of Scheme – Central Sector, Centrally Sponsored, State Plan Scheme <a href="#heading-h.rztz033dixs9" id="heading-h.rztz033dixs9"></a>

#### Central Sector <a href="#heading-h.bqbhl2kmgo1g" id="heading-h.bqbhl2kmgo1g"></a>

Central sector (CS) schemes are schemes with 100% funding by the Union government and implemented by the Union Government machinery. Besides, there are some other programmes that various Ministries at the Union implement directly in States and UTs which also come under CSS. However, in the latter, the financial resources are not shifted to the States. The CS schemes are mostly formulated on subjects mainly from the Union List.

#### Centrally Sponsored Scheme <a href="#heading-h.g0454j93j69r" id="heading-h.g0454j93j69r"></a>

Centrally Sponsored Schemes (CSS) are schemes by the Union government where there is financial participation by both the Union and State governments. A stipulated percentage of the funding is provided by the States in terms of percentage contribution - it may vary in 50:50, 60:40, 70:30, 75:25, or 90:10. Implementation of the CSS is the responsibility of the State/UT Governments. CSS are formulated on subjects under the State List.

#### State Plan Scheme <a href="#heading-h.ggqye1n0bldq" id="heading-h.ggqye1n0bldq"></a>

State Plan Schemes (SPS) are schemes planned, funded and implemented by State governments. SPS are formulated on subjects under the State List. At times, some existing SPS become part of the umbrella schemes (CSS or CSS) if they align with similar sectors/areas.

#### Type of Loan/ Debt – State Internal Debt or through GoI <a href="#heading-h.tyjcwt" id="heading-h.tyjcwt"></a>

#### Government Debt <a href="#heading-h.1y4xmm3pf0gf" id="heading-h.1y4xmm3pf0gf"></a>

Government debt comprises Public Debt and Public Account Liabilities. Public Debt is a component raised against the Consolidated Fund of India and included in the State Budget Document. Public Account Liabilities are raised against the Government’s Public Account comprising Small Savings, PFs, Reserve Funds etc. Public Debt comprises the following two types of loans.

#### Internal Debt <a href="#heading-h.3kiwrn95bg9w" id="heading-h.3kiwrn95bg9w"></a>

The state government raises debt from various sources within the country as allowed by the constitution. These debts, apart from the loans and advances received from the central government are known as internal debt of the state. The components of internal debt as per the Finance Accounts are as follows:

* Market Borrowings
* Special securities issued to the National Small Savings Fund (NSSF)
* Compensation and other bonds
* Loans from financial institutions
* Ways and means advance from RBI
* Other loans

#### Loans and Advances from GoI <a href="#heading-h.2k5jwqfkzru2" id="heading-h.2k5jwqfkzru2"></a>

This includes loans and advances that the states receive from the central government and the loans from International Development Partners that are on-lent by the central government to the state government.

#### Chart of Accounts <a href="#heading-h.9dgqg5xw4ucx" id="heading-h.9dgqg5xw4ucx"></a>

At present, a six-tier classification of Accounts is adopted in State Budget Documents: The budget literature prepared and presented by the Government of a State to the Legislative Assembly follows a six-tier accounting classification comprising Major Heads, Sub‐Major Heads, Minor Heads, Sub Heads, Group Heads and Object Heads. These are shown in the budget to ensure that financial transactions are recorded to the minimum detail.

* Major Heads: are the main units of accounts classification under various sectors/sub-sectors. They normally reflect the distribution of expenditure among broad functions of the government.
* Sub Major Heads: are opened under a Major Head to record those transactions which are of a distinct nature and of sufficient importance to be recorded exclusively, but at the same time allied to the function of the Major Head.
* Minor Heads: are subordinate to Major or Sub Major Heads and correspond to programmes/ broad groups of programmes undertaken to achieve objectives of the functions represented by Major Heads.
* Sub Heads represent schemes under programmes subordinate to Minor Heads.
* Group Heads represent sub-schemes under schemes and are subordinate to Sub Heads.
* Object Heads represent the actual nature and form of expenditure.

#### Coding pattern for the units of accounts <a href="#heading-h.yueznwdi336v" id="heading-h.yueznwdi336v"></a>

Under the current budget classification of the State, a 15 and 13-digit coding pattern is adopted for expenditure (with some exceptions) and receipts respectively.

<table><thead><tr><th width="200"></th><th width="251.33333333333331">Receipts coding pattern </th><th>Expenditure coding pattern</th></tr></thead><tbody><tr><td>Major Head</td><td>Four digit</td><td>Four digit</td></tr><tr><td>Sub major Head</td><td>Two digit</td><td>Two digit</td></tr><tr><td>Minor Head</td><td>Three digit</td><td>Three digit</td></tr><tr><td>Sub Head</td><td>Two digit</td><td>Two digit</td></tr><tr><td>Group Head</td><td></td><td>Two digit</td></tr><tr><td>Object Head</td><td>Two digit</td><td>Two digit</td></tr></tbody></table>

#### Criticism of current COA: Issues in Old COA structure as per Sundaramurti Committee: <a href="#heading-h.l1qb0tdpn8kd" id="heading-h.l1qb0tdpn8kd"></a>

* There is opaqueness in data on transfers to states. The State-wise details of transfers, and information on releases to states under the various functional heads are not captured.
* There is a lack of standardization of scheme classification. Plan schemes are not captured uniformly at one level. Some schemes are classified at the sub-head level, some at the detailed head level, and some others at the Minor head level.
* Major Heads, which are supposed to represent government functions, do not reflect the true functional character of expenditures and do not correspond to Heads of development used in the planning and resource allocation process.
* Breakup of central transfers into constituent flows such as Finance Commission grants, Normal Central Assistance, Additional Central Assistance, Special Central Assistance etc. are not captured.
* There are emerging special requirements such as gender budgeting, and budgeting for SC/ST, North Eastern Region (NER), that are not very well catered to by the existing system.

#### Proposed New Chart of Account <a href="#heading-h.xvm6vgv59667" id="heading-h.xvm6vgv59667"></a>

* Administrative segment - Would need a new mapper to be created based on which it can be determined which administrative departments handle which budget codes, and would vary according to geography and time
* Programme/Scheme segment - Can be derived from Minor Head, Sub Head and Group Head of existing COA
* Recipient segment - Would need additional effort to be published at the budget estimate stage itself by way of registry
* Target segment - Would need additional effort to be published at the budget estimate stage itself by way of a registry
* Object/Economic classification - Can be derived from the Object head of existing COA but would also need
* Location - Would need additional effort to put in place location codes by way of registry
* New fields might need to be added for accrual accounting - for instance, accounts receivable and payable

<table><thead><tr><th>Existing COA</th><th width="227.33333333333331">What information can be derived solely from COA</th><th>What more needs to be done</th></tr></thead><tbody><tr><td><p>Major Head (e.g. 0202</p><p>Education, Sports, Arts and</p><p>Culture)</p></td><td><p>Function Segment</p><p>In some cases: Target Segment</p></td><td>A map of which administrative departments handle which budget</td></tr><tr><td><p>Sub-major head (e.g. 01</p><p>General Education)</p></td><td><p>Function Segment</p><p>In some cases: Target Segment</p></td><td>A map of which administrative departments handle which budget codes</td></tr><tr><td><p>Minor Head (e.g. 111 Sarva</p><p>Siksha Abhiyan)</p></td><td>Programme/Scheme Segment</td><td>A map of which administrative departments handle which budget codes</td></tr><tr><td><p>Sub-head (for schemes</p><p>under Minor Head)</p></td><td>Programme/Scheme Segment</td><td>A map of which administrative departments handle which budget codes</td></tr><tr><td>Detailed Head (sub-scheme)</td><td>Programme/Scheme Segment</td><td>A map of which administrative departments handle which budget codes</td></tr><tr><td>Object Head</td><td>Economic Segment</td><td>A second map of current economic classification with new economic classification</td></tr></tbody></table>

#### Single Nodal Account (SNA) <a href="#heading-h.1t3h5sf" id="heading-h.1t3h5sf"></a>

#### Overview <a href="#heading-h.texw81b7u34y" id="heading-h.texw81b7u34y"></a>

* One bank account from which all scheme expenditure is incurred - TSA for a particular scheme
* All Implementing Agencies spend scheme funds from out-of-subsidiary accounts to SNA or through zero balance accounts linked to SNA
* Systems involved in the implementation of SNA - PFMS, State IFMS, Bank Systems
* SNA - mandatory for all Central Schemes, but States too are gradually porting their State plan schemes to PFMS and would want SNA operational for those schemes

#### Benefits of SNA <a href="#heading-h.ck40pqngqsrp" id="heading-h.ck40pqngqsrp"></a>

* Better cash and debt management
* Better reconciliation of government and bank data
* Reduces the government debt servicing cost
* Helps maximise the return on investments of surplus cash
* Enhances the overall effectiveness of the PFM system

#### Implementation arrangement of SNA <a href="#heading-h.djrb9uy9wfjt" id="heading-h.djrb9uy9wfjt"></a>

![](../../.gitbook/assets/0.png)

* The structure has been created to ensure coordination between all stakeholders
* EAT and DBT modules are the two PFMS modules relevant to SNA
* Preliminary arrangements needed for SNA implementation
  * Configuring scheme code and scheme hierarchy in PFMS
  * Mapping scheme and scheme components to IFMS CoA
  * Arrangement with scheme banks
  * Opening SNA accounts in banks
  * Registering beneficiaries/payees in PFMS
  * Release and expenditure under SNA

#### Key implementation issues wrt SNA <a href="#heading-h.lfhcng66hio8" id="heading-h.lfhcng66hio8"></a>

* Varying levels of maturity of different State IFMS
* Exchange of data between IFMS and PFMS, especially with respect to mapping and timing issues leading to a heavy reconciliation burden
* Integrating beneficiary database with IFMS and PFMS
* Reconciliation and closing of existing bank accounts of implementing agencies
* Disruptions to existing arrangements with banks

### Annexure II- Potential Impact of iFIX on Budgetary Processes (Work in Progress) <a href="#heading-h.ei76rpamzxpe" id="heading-h.ei76rpamzxpe"></a>

#### State Finance Department Lens <a href="#heading-h.utng0qjwlcny" id="heading-h.utng0qjwlcny"></a>

#### Budget Planning <a href="#heading-h.vmdgrw3zpwhw" id="heading-h.vmdgrw3zpwhw"></a>

#### Budget Preparation <a href="#heading-h.2pu3scr2u0xt" id="heading-h.2pu3scr2u0xt"></a>

1. **Disaggregated Previous year Budget Utilization data as input for Budget Review & Rationalization:** The current process of review and rationalization of budget shared by Line Departments is driven by broad Fiscal Deficit targets and ball-park estimates of how expenditure under a particular budget head will increase or decrease. Recording each fiscal event will allow easy extraction of data
2. **Outcomes/ Outputs of Budget Spent in the Previous Year by the Department as input for Budget Review & Rationalization**

#### Budget Allocation <a href="#heading-h.dg5nu8ak9d2c" id="heading-h.dg5nu8ak9d2c"></a>

#### Budget Execution <a href="#heading-h.kv5qeyj6sixp" id="heading-h.kv5qeyj6sixp"></a>

1. Near real-time view of performance against budget
2. Use of ‘Plan’ fiscal event data to inform about admitted liabilities and expected bills with respect to long-term projects

#### State Line Department Lens <a href="#heading-h.eohz7cjxz4yp" id="heading-h.eohz7cjxz4yp"></a>

#### Budget Planning <a href="#heading-h.d7r7r74zor5q" id="heading-h.d7r7r74zor5q"></a>

#### Budget Preparation <a href="#heading-h.4zbpcvlokw0o" id="heading-h.4zbpcvlokw0o"></a>

1. **Disaggregated Previous year Budget Utilization data as input for Budget Review & Rationalization:** The current process of review and rationalization of budget shared by Line Departments is driven by broad Fiscal Deficit targets and ball-park estimates of how expenditure under a particular budget head will increase or decrease. Recording each fiscal event will allow easy extraction of data
2. **Outcomes/ Outputs of Budget Spent in the Previous Year by the Department as input for Budget Review & Rationalization**

#### Budget Allocation <a href="#heading-h.jeawdww2h5do" id="heading-h.jeawdww2h5do"></a>

1. **A shortened time for allocation against the approved budget**

#### Budget Execution <a href="#heading-h.s7xr6vxi2s7r" id="heading-h.s7xr6vxi2s7r"></a>

1. **Visibility into receipts deposited into government accounts other than the State Treasury**
2. **Monitor Bill-Ageing**
3. **Near real-time view of performance against budget**

### Annexure III - Exploring Use Cases for Gender Budgeting using iFIX <a href="#heading-h.6tzcss61krm3" id="heading-h.6tzcss61krm3"></a>

#### **Gender Budget - A Brief Overview** <a href="#heading-h.90xgjgurag20" id="heading-h.90xgjgurag20"></a>

1. A gender budget, or a gender-responsive budget, is not a separate budget for women but an understanding of any form of public expenditure or revenue, or method of raising public money, from a gender perspective. Given the understanding that budgets are the constructs of specific economic, sociocultural and political contexts of any country (though prima facie it appears as gender neutral) and that there is often a lack of financial backing for gender equality policies, gender budget was proposed as a fiscal tool to translate the government’s gender commitments to fiscal commitments.
2. Gender-responsive budgeting provides the framework for undertaking this exercise, questioning the gender neutrality of budgets, and scoping the need for targeted intervention to make budgets more gender-responsive and help reduce gender inequality. Needless to say, there is a need for sex-disaggregated data and an understanding of the gender relations that would feed into each of the five stages of the budget cycle (budget planning, approval, execution, accounting, and auditing) to make gender-responsive budgeting a meaningful and fruitful exercise. A useful lens could be to question what kind of impact a fiscal tool like Gender Budget has on gender (in)equality.

#### **Gender Budgeting in India - How are Gender Budget Statements structured?** <a href="#heading-h.vo1cfeagdxm4" id="heading-h.vo1cfeagdxm4"></a>

1. The Union Government and the State Governments currently publish a Gender Budget Statement (GBS) as part of the Budget Document. The GBS is an accounting statement that presents the government’s allocation of funds and expenditure thereof on schemes substantially meant for the welfare of women and children\[8]. Like most budget documents, the GBS presents the Budgeted Estimates of the current Fiscal Year (FY), Revised Estimates of the previous FY and the Actual figures of the FY previous to the last one.
2. The GBS is usually prepared and presented under two parts – (i) Part A: reflecting schemes that have 100% allocation for women and girl children, and (ii) Part B: reflecting schemes with 30% or more (and less than 100%) allocation for women and girl children\[9]. The former are also called ‘Gender Specific Schemes’ and the latter ‘Gender Sensitive Schemes’. The total of the two parts constitutes the size of the total gender budget of the government. It may be noted that the schemes under Part B are often called composite schemes as their beneficiaries are expected to be across genders, and the challenge is then to identify the share of scheme expenditure that may specifically help the cause of gender equality (which is then to be reported in Part B of the GBS).
3. Various Ministries/Departments are expected to identify ongoing programmes/schemes/sub-schemes that are meant to primarily benefit women and girl children, and depending on the share of expenditure of those schemes, they are reported under Part A or Part B of the GBS. For instance, the allocation for the Janani Suraksha Yojna scheme, a safe motherhood intervention under the National Health Mission, is reported under Part A of the GBS by the Department of Health and Family Welfare. However, a share of those schemes under the National Rural/Urban Health Mission that would benefit the entire population, including women and girl children, would be reported under Part B of the GBS depending on the share of scheme expenditure meant for women and girl children beneficiaries.

#### **Gender Budget Statement - What are the challenges/gaps in GBS preparation?** <a href="#heading-h.1144hwlwmbuy" id="heading-h.1144hwlwmbuy"></a>

1. Guidelines exist on how a Gender Budget needs to be prepared but there are no standard processes followed across governments. To begin with, for instance, a GBS is typically structured under Part A and Part B as mentioned in Section 2.2. Neither is this structure uniform across governments (Kerala, for instance, reports all those allocations under Part B of GBS where allocations for gender concerns in a department are less than 100 %), nor is there a standard methodology to assess which departments/ministries should report scheme related expenditure in GBS and what allocations should be made by them to address existing gender concerns.
2. Gender-disaggregated data are not readily available in most departments/ministries for the various ongoing schemes. For instance, beneficiary registries for scheme/s are often not available which can help identify if the scheme is targeted towards a particular gender or would impact one gender differently than another. As a result, gender assessment frameworks are rarely used, and reported allocations in the GBS often end up being a by-product of subjective assessments of governments and concerned stakeholders involved in the process\[10].
3. The GBS rarely follows the Chart of Account (COA) structure to report allocations and expenditures of respective departments/ministries. That gender is not an attribute in the current COA is a cause of concern, but more importantly, the lack of clarity on what the GBS captures - programme or scheme or sub-scheme or detailed scheme level allocations and expenditure - is what obscures information on the real intent of the GBS. Barring a few exceptions, like Odisha GBS which reports allocations on Major Head, most GBS, including that of the Government of India, report allocations under Part and Part B while being silent on the COA. This is a challenge since compiling information for GBS then seems like an ad-hoc process with no clarity on what constitutes a Gender Budget. To the reader of the GBS, it is not clear what proportion of the total Demand for Grants of a department/ministry goes on to be reported in the GBS, and whether the gendered allocation is for the entire programme (Minor Head level) or scheme (Sub Head level) or sub-scheme (Detailed Head level). This absence of crucial information makes it difficult to slice and dice information at the aggregate and disaggregate level (hence to derive some meaningful insights) and is a major blow to overall fiscal accountability and transparency.

#### **iFIX and Gender Budget - How can iFIX enable and support gender budgeting** <a href="#heading-h.i0wyn9hp2amq" id="heading-h.i0wyn9hp2amq"></a>

1. A preliminary enquiry into the process of preparation of GBS suggests that it is an ad-hoc process with less objective and more subjective criteria involved in the same. As a result, not surprisingly, a fair amount of human effort is required to collate fiscal information for a GBS at present.
2. The [integrated Fiscal Information Exchange, or iFIX](https://ifix.digit.org/), is an information exchange platform that helps facilitate the exchange of fiscal information across central, state and local governments and also between various departments in a standardized manner. The objective of this exercise is to explore if iFIX can help collate relevant fiscal information for gender budgeting in a more standardized, efficient, timely and transparent manner, and if iFIX can play a role in incorporating gender concerns in the budgeting exercise.
3. Before we begin to explore how iFIX can enable the stated objective, it is important to underscore that iFIX is a technology platform hence capable of handling objective and not subjective information (at least with the current architecture). This is a critical aspect to understand and appreciate since it helps define the scope of iFIX with respect to gender budgeting. Gender budgeting, even in the nascent stages it is in India as well as in the most mature forms as it is in a few countries, involves a mix of objective and subjective criteria that go into designing the same. Hence, to begin with, iFIX can enable only those elements of GBS for which objective logic forms the basis of decision-making. The hope is that iFIX, along with other reforms in public financial management, will gradually enable the generation of more (and quality) fiscal information that could feed into incorporating other subjective concerns as well in gender budgeting exercise.
4. A related aspect to consider for this exercise is that gender budgeting encompasses a variety of schemes - direct benefit schemes that are targeted for women (for instance, scholarship scheme for women); schemes targeted towards the creation/maintenance of assets that would primarily benefit women (for instance, creation of creche facility in workplaces); schemes to create gender awareness (for instance, gender sensitization in workplaces). We believe that iFIX is more suited to handle schemes of the first two kinds where beneficiary data would be available (or could be made available with the intervention by competent authorities)\[11]. The gender-disaggregated data could thus feed into designing gender-specific allocations of the involved departments/ministries. Therefore, we limit the scope of this exercise to explore how iFIX can enable the generation of gender-disaggregated data for schemes of a specific nature, as elucidated above.
5. Lastly, a crucial consideration is that the nuance of gender budgeting lies in ex-ante planning and ex-post outcome analysis. Since the iFIX platform enables the exchange of fiscal information, the ex-post outcome analysis of the gender budget is out of the current scope. The utility of iFIX thus lies in enabling proper (informed) planning of gender allocations at the department/ministry level that could then feed into accounting and auditing\[12].

#### iFIX **and Gender Budget - Using the Fiscal Events-Based Approach** <a href="#heading-h.crzcz3fjsrcn" id="heading-h.crzcz3fjsrcn"></a>

1. To explore how iFIX can help in the generation of gender-disaggregated data for schemes reported under Part A and Part B of the GBS, we explore what fiscal attributes and data registries would be needed.
2. As stated above, the first point of intervention would be in the planning stage hence we look at the [list of attributes listed in the Planning stage of the budget cycle](https://ifix.digit.org/strategy-and-approach/functional-specifications). The attributes important for GBS in this stage are the scheme/project name and the name of the department. These are important to identify the department which is doing gendered allocation as well as to identify the scheme that is being run to address gender concerns. The scheme objective is crucial to understand the nature of the scheme - who is it targeted to, for what purpose, what would be the nature of intervention by the government (direct benefit transfer, construction/maintenance of the asset, gender awareness, etc.), what are the components of the scheme (sub-schemes therewith), who is responsible for designing and executing the scheme\[13], etc.
3. The next crucial aspect is to identify whether the entire scheme is targeted towards the intended beneficiaries or a sub-scheme (or a proportion of scheme expenditure targeted towards the intended beneficiaries). This is to not just assist in accurate planning and estimation of funds (scheme being reported at the Sub Head level, and sub-scheme at the Detailed Head level in the current COA), but also to ensure that the subsequent reporting and accounting can then follow making it easier to extract the gender budget component from the overall demand for grant of the involved department/ministry, which would then be reported in the GBS. It will be a crucial factor in determining accurate identification and then reporting of schemes/sub-schemes in Part A and Part B of the GBS.
4. This has to be followed by having the beneficiary registry in place. At present, the COA does not capture any information on the intended beneficiary of any government. The proposed COA by the Sundaramurti Committee Report however suggests the introduction of the ‘Target Segment’ that would be used to identify expenditures targeted at special policy objectives, including women-centric expenditures that would enable the capturing of budget and accounting data pertaining to gender budgeting. In iFIX, this would mean introducing the Beneficiary Registry that would be a constituent of the [Common Reference Data](https://ifix.digit.org/platform/architecture). The fiscal events of plan and estimate can then be linked to this registry/ common reference data to derive more value from the fiscal events data while also allowing data users to run better analytical queries.
5. At this stage, we believe that it suffices to have the attributes of the scheme name and objective in the plan and estimate fiscal events, mapped to the beneficiary registry (Target Segment) to derive relevant fiscal information needed for the preparation of GBS. As stated earlier, since the execution of the budget doesn’t distinguish between gender-specific expenditure and other expenditures, no additional attributes other than those already identified for the remaining fiscal events (demand, bill, credit/debit) would be needed.
6. The fundamental role of iFIX would be to enable the planning and estimation of funds for gender-specific or gender-sensitive schemes using data available from the relevant registries. Linking the scheme to the correct beneficiary registry is the objective criterion needed to ensure that accurate gender-disaggregated data can be used to design better gender budgets. The expenditure incurred on those schemes and the subsequent accounting would then help establish the chain of custody and trace the flow of funds from planning to the accounting stage. The availability of this fiscal information across the entire budget cycle could then also facilitate gender audits.

#### **Fiscal Events-Based Approach of iFIX - Illustrations for Part A and Part B of the GBS** <a href="#heading-h.7oc5bvtnv7bt" id="heading-h.7oc5bvtnv7bt"></a>

1. To illustrate the approach stated above, let us consider the Sarva Shiksha Abhiyan (SSA), the Government of India's flagship programme for the achievement of the Universalization of Elementary Education (UEE) in a time-bound manner. The programme is targeted towards making free and compulsory Education for Children in the 6-14 years age group, a Fundamental Right. Hence, if one were to map the target segment, the beneficiary registry for this programme would be all eligible children (irrespective of gender) in the stated age group. However, the programme covers many schemes (and sub-schemes), some targeted primarily towards girl children. These components of the programme would be reported in the GBS, some in Part A and some in Part B. A scheme under the SSA programme, the objective of which is to construct a primary school only for girls, would ideally be reported under Part A of the GBS by the Department of Education. On the other hand, if a sub-scheme under the programme entails the construction of toilets for girl children in already existing primary schools, then such allocation should ideally be reported at the sub-scheme level and in Part B of the GBS by the Department of Education.
2. This distinction is crucial at the planning stage itself so that subsequent accounting can help report accurate expenditures in the GBS. For instance, the entire allocation and the expenditure thereof on the scheme - construction of primary school for girls - would be reported under Part A of the GBS; while the allocation and the expenditure thereof the sub-scheme - construction of toilets for girls in primary schools - would constitute only a percentage of allocation (expenditure) on the scheme (construction of primary schools). This share of expenditure on the sub-scheme that is intended to have the gendered impact (encourage retention of girls in schools, who otherwise would have dropped out of schools due to lack of toilet facilities), constitutes 30% or more of the total scheme expenditure, is what would be reported in Part B of the GBS.
3. To understand how iFIX can use objective criteria as explored above to help generate gender-disaggregated data (which in turn could feed into the design of better gender budgets) can be understood by considering the scheme examples stated above. Let us first consider the scheme reported under Part A of the GBS - construction of the primary school for girls. From the beneficiary registry of all eligible children between the age group of 6-14 years, iFIX would need to fetch the subset of intended beneficiaries for this scheme, i.e. number of girls from this registry who are eligible for primary school education. This gender-disaggregated data made available from the beneficiary registry (maintained and updated regularly by the government and other relevant authorities) is what will form the basis for a needs assessment study by the Department of Education in the planning stage. The beneficiaries' data (number of eligible girl children) along with norms like ideal student-teacher ratio, would help the department determine the number of schools to be constructed, the staffing requirements attached to it, along with the other infrastructural requirements needed to construct and run a well-equipped school. Thus, instead of relying on subjective criteria, the availability of the correct beneficiary registry can help determine the estimated budget for the scheme in a somewhat objective manner. Since this scheme is targeted entirely towards girl children, the number derived from this exercise would go on to be reported as the Budget Estimate figure for the current FY under Part A of the GBS.
4. On the other hand, for the Part B scheme - construction of toilets for girls in primary schools - the starting point again has to be the beneficiary registry. The exercise stated above has to be repeated to do a needs assessment - how many toilets need to be constructed in the schools depends on the number of female students enrolled in those schools. The subset of the beneficiary registry would again be the entry point to arrive at the allocation needed for this sub-scheme. Once this is done, needs assessment would further entail determining the cost of constructing toilets and equipping them with needed facilities. This exercise would yield an estimate that would then form the basis for arriving at the total cost of this project (sub-scheme) and obtaining necessary sanctions from competent authorities. This estimate would however be a proportion of the total scheme cost (the total cost for constructing/maintaining primary schools) and would be reported under Part B of the GBS (assuming it is at least 30 per cent of the total scheme cost).
5. The design of scheme plans and derivation of scheme estimates using the gender-disaggregated data (from the relevant registries) would then feed into the fiscal information available on iFIX. This would enable better and more accurate gender budgeting by design as the fiscal events at each stage of the budget cycle would then capture the relevant fiscal attributes which would give visibility to gender allocations in the budget. This visibility would ensure that accurate identification of schemes (or sub-schemes) can happen at the department/ministry level, accurate estimates can be prepared, and then meaningful analysis be undertaken (for instance, what proportion of the department's budget is reported in the GBS can be derived by identifying programmes, schemes and sub-schemes (the relevant COA level) from the attributes of scheme objective and target segment, or beneficiaries).
6. It is to be emphasized that the ability of iFIX to enable the generation of gender-disaggregated data and gender budgeting rests on the ability of the government department to proactively engage in objective needs assessment and maintain (and thereafter judiciously utilize) the beneficiary registry to determine the scheme estimates (or allocations) right in the planning stage and estimation stages. The organization, and the Mission team in particular, thus have to actively engage with the government departments/ministries to channel the latter’s efforts in the needed direction.

### Annexure IV- Exploring Use Cases for Health using iFIX <a href="#heading-h.1tllektm7ks9" id="heading-h.1tllektm7ks9"></a>

#### PFM in health - a brief overview <a href="#heading-h.hw1z20831zg3" id="heading-h.hw1z20831zg3"></a>

Public health is generally a shared fiscal responsibility between centre and state in most LMICs. This also adds complexity to the way it is financed and how it affects the out-of-pocket (OOP) spending for beneficiaries.

Government expenditure on health affects Universal Health Coverage (UHC) at the end of the day, hence it is important to

Ideal budget planning should happen bottom up right from village to centre. Unfortunately, due to the paucity of time, processes, systems, and standards, it ends up happening on an incremental basis discounting the current needs of the beneficiaries.

#### **Understanding the problem spac**e\* <a href="#heading-h.13z0vu4ofauy" id="heading-h.13z0vu4ofauy"></a>

![](<../../.gitbook/assets/1 (2).png>)

\*This is currently based on a few preliminary interactions we have had with ecosystem partners, our experience and existing material available on this topic. As we engage with them and deep dive into the topic, this section will be refined to capture the problems/gaps in detail.

#### Centre sponsored NHM <a href="#heading-h.mg6t5bsf3ceb" id="heading-h.mg6t5bsf3ceb"></a>

#### iFIX and PFM in health - How can iFIX enable and support budgeting objectives <a href="#heading-h.cgst61rxkcl8" id="heading-h.cgst61rxkcl8"></a>

<figure><img src="../../.gitbook/assets/2.png" alt=""><figcaption></figcaption></figure>

Several siloed systems and datasets have information which can be synthesized and made available to the administration for decision-making.

For example -

1. Service delivery
   1. E.g. Number of C-sec deliveries at the facility level,
   2. Generally sits in registers or point solutions or HMIS at the facilities
2. Programmatic data
   1. E.g. epidemiological and programmatic data on malaria incidence in a particular area, number of trainings conducted
   2. Generally sits in registers, or Excels
3. Financial data
   1. E.g. amount to be spent on training, transport, HR, procurement etc
   2. Generally sits in MS Excel, point solutions, registers or paper formats, IFMIS, PFMS and other systems
   3. Key attributes - (not only NHM)
4. Health data
   1. E.g. health data of individuals stored in electronic/non-electronic formats, MCP cards, household registers etc.
   2. Generally sits in HMIS, point solutions, registers

### Opportunities <a href="#heading-h.8tnpxfs23ok1" id="heading-h.8tnpxfs23ok1"></a>

1. Need to have an interface between programmatic, service delivery and financial data
2. Identify areas of potential duplication or improve efficiency
3. Review planned activities more accurately at the central level



[^1]: Department of Rural Department & Panchayat (FFC grants are routed through RD) | PSPCL | GPWSC | DLGP (for instance, DLGP works in urban areas in providing water supply and sanitation services. So there is merit in exploring if DWSS interacts with DLGP and for what purposes).
