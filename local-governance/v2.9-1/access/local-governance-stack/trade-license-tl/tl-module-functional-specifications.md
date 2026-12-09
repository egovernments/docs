---
description: Functional overview for stakeholders
---

# Local Business License Issuing Module Functional Specifications

## Introduction

The Local Business License Issuing application provides a digital interface, allowing citizens to apply for the Trade Licence and subsequently make the trade licence fee payment online.

The Local Business License Issuing application enables:

* Ease of doing business — Traders can apply for new licences, renewals, amendments, and supplemental licences
* Regulatory Tracking — Administrators can track and manage regulatory processes
* Shorter Timelines — Streamline and automate business licencing processes and help a business to be set up quickly
* Data-driven decision making — The application collates valuable information on the economic activity and employment opportunities in a ULB

## Functional Scope

The list below summarizes the key features supported by the TL module -

1. [Registration, Login and Creation of User Profile](tl-module-functional-specifications.md#registration-login-and-creation-of-user-profile)
2. [Apply for a Trade Licence](tl-module-functional-specifications.md#applying-for-a-trade-licence)
3. [Trade Licence Issue](tl-module-functional-specifications.md#trade-license-issue)
4. [Modifications to a Trade Licence](tl-module-functional-specifications.md#modifications-to-a-trade-licence)
5. [Renewal of Trade Licence](tl-module-functional-specifications.md#trade-licence-renewal)
6. [Payments and Fee](tl-module-functional-specifications.md#payment-and-fee)
7. [Dashboards and Reports](tl-module-functional-specifications.md#dashboards-and-reports)
8. [General Features](tl-module-functional-specifications.md#general-features)

### Registration, Login and Creation of User Profile

{% hint style="warning" %}
Key capabilities offered by this functional component -

* OTP-based login for citizens via Web/Mobile App
* OTP-based login for employees via Web/Mobile App
* Provision for language selection during registration for both employees and citizens
* Provision of creating a personalized profile for citizens and employees on the Web/App
* Login credentials for the various hierarchies of employees
* Role-based access for performing different actions relating to Trade License modules
{% endhint %}

### Applying for a Trade Licence

Users can apply for a new Trade Licence from the system. They can select the type of license to apply. The user enters trade details, owner details and documents after which the application can be reviewed and submitted. Similarly, a counter employee can also apply for a trade licence on behalf of the citizen. The system has a workflow integration that enables stage-wise approval before issuing the Trade Licence.

{% hint style="warning" %}
Key capabilities offered by this functional component -

* Citizens can apply for a new trade licence through mobile app/web
* Citizens/CSC can capture trade details, trade units, accessories, owner details, address, purpose, date of issuance, licence number etc.
* Citizens/CSC can upload supporting documents
* Citizens/CSC can calculate breakup based on selected trade
* Citizens/CSC can select multiple accessories for the trade
* Citizens/CSC can apply for multiple trade licences
* Citizens/CSC can download/print application summary
* Citizens/CSC can download/print trade reference number
* Citizens/CSC can view the applied licences
* The system has the facility to deliver the service online & through SEWA KENDRA.
* The portal displays all the information including the processes and documents required for citizen convenience.
* The system has the facility to assign a unique identification number based on the licence type, which will be used for all future transactions linked to the licence.
{% endhint %}

### Trade License Issue

The system has the facility to assign the application to the respective Inspector for survey and verification. After the application is submitted, it goes to the document verifier. The next step after document verification is field inspection. After the field inspector’s approval, the TL is approved by the approver.

{% hint style="warning" %}
Key capabilities offered by this functional component -

* Document Verifier - verifies & forwards or rejects the application
* Licensing Inspector - verifies and forwards the application
* Licensing Inspector - sends back or rejects the application
* Licensing Inspector - approves the application
* Citizen - pays for the licence post-verification process online or at the CSC
* CSC - collects fee post-verification
* The system allows the printing of the licence and sending the licence through e-mail.
* The system allows SMS alerts to the applicant regarding the date of inspection/visit by the inspector and approval/rejection of the application.
* The system allows the inspector to enter the field visit details and a field visit report is generated and automatically routed to the superintendent.
{% endhint %}

### Modifications to a Trade Licence

The system has the facility to edit/update the application based on the inspection report against the application.

### Trade Licence Renewal

The system has the facility to provide a hassle-free renewal process for citizens and employees, leading to increased revenues, by reducing unlicensed trades. The system allows the sending of SMS and email notifications and reminders based on the renewal cycle.

### Payment and Fee

{% hint style="warning" %}
Key capabilities offered by this functional component -

* The citizen can pay for the licence post-verification process
* CSC - collects fees post-verification
* The system allows intimating the applicant about the payment of the licence fee through SMS/email
* The system allows the generation of receipts for the payment
* The payment modes enabled are Card (offline), cash, cheque, DD
{% endhint %}

### Dashboards and Reports

{% hint style="warning" %}
Following reports offered by the module -

* Cancelled receipt register report
* Trade licence collection
* Trade licence application status- showing the number of licences approved/rejected.
* Trade licence ULB-wise status
* State dashboard: View Reports for Total Licences, Licences Issued, Payment Collected, Payment Distribution
{% endhint %}

### General Features

{% hint style="warning" %}
**Notifications -** The system can send notifications to citizens. These notifications can be sent for various steps like - verification completion, payment reminder, and payment confirmation. These notifications can be sent in the language chosen by the ULB through all channels - SMS, WhatsApp, and Email.

**Configurable Masters** - The system provides the following masters that can be configured as per the State’s requirements:

* Charges & calculation: calculation engine, rebate, penalty,
* Rate Master
* State Masters: Trade Ontology, Documents List, Accessories, Ownership, Employee Data Mapping, Boundary Data Mapping, Fee Matrix (Licence Fees)
{% endhint %}

System specification in compliance with the Ease of Doing Business (EODB) BRAP 2019

<table><thead><tr><th width="97">Reform Number</th><th width="140">Reform Area</th><th width="112">Weightage (score)</th><th width="326">Recommendation</th><th>Remarks</th></tr></thead><tbody><tr><td>80</td><td>Sector Specific</td><td>2</td><td><p>Implement an online application system with the following features:</p><p>i. Online submission of application without the need to submit physical copy of application</p><p>ii. Eliminate physical touchpoint for document submission</p><p>iii. Allow option of online payment of application fee</p><p>iv. Allow applicant to track status of application online</p><p>v. Applicant can download the final certificate online</p></td><td>Already available in the system</td></tr></tbody></table>

### List of Features- Trade Licence

<table><thead><tr><th width="359">List of Functionalities</th><th>Corresponding Features</th></tr></thead><tbody><tr><td>Registration, Login, Creation of User Profile</td><td>Provision for Language Selection during first-time registration via Mobile/Web app.</td></tr><tr><td>OTP Based Login for Citizen/ Employee via Mobile/ Web App</td><td></td></tr><tr><td>Login Credentials for the various hierarchy of employees</td><td></td></tr><tr><td>Provision of Personalized Profile for Citizen/ Employee on Web App</td><td></td></tr><tr><td>Applying for a Trade Licence</td><td>Citizen/CSC: Enters Trade Details, Trade Units, Accessories, Owner Details.</td></tr><tr><td>Citizen/CSC: Upload Documents</td><td></td></tr><tr><td>Citizen/CSC: ULB Wise Trade Selection</td><td></td></tr><tr><td>Citizen/CSC: Calculation Breakup Based on Selected Trade</td><td></td></tr><tr><td>Citizen/CSC: Multiple Accessories Field Count</td><td></td></tr><tr><td>Citizen/CSC: Multiple Trade Licence</td><td></td></tr><tr><td>Citizen/CSC: Download/Print Application Summary</td><td></td></tr><tr><td>Citizen/CSC: Download/PRINT Trade Reference No</td><td></td></tr><tr><td>Citizen/CSC: View the applied licences</td><td></td></tr><tr><td>Citizen: Pays for the licence post-verification</td><td></td></tr><tr><td>CSC: Collects fee post verification</td><td></td></tr><tr><td>Issue of trade licence</td><td>Document Verifier : Verify &#x26; Forward/ Reject the application</td></tr><tr><td>Licencing Inspector: Verify and Forward/ Send back/ Reject the Application.</td><td></td></tr><tr><td>Licencing Officer: Approve/ Send back the Application</td><td></td></tr><tr><td>Licencing Officer: Reject/ Cancel the Application</td><td></td></tr><tr><td>Modification to a Trade Licence</td><td>Edit/ Update the Application based on the Inspection report against the application.</td></tr><tr><td>Renewal of a Trade Licence</td><td>Renew trade licence</td></tr><tr><td>Payment and Fee</td><td>Configurable Workflow Rights : Edit &#x26; Payment Collection</td></tr><tr><td>Payments &#x26; Collection : Various Payment Modes</td><td></td></tr><tr><td>Dashboards and reports</td><td>Cancelled Receipt Register Report</td></tr><tr><td>Trade licence collection</td><td></td></tr><tr><td>Trade licence application status- showing the number of licences approved/rejected</td><td></td></tr><tr><td>Trade licence ULB-wise status</td><td></td></tr><tr><td>State Dashboard: View Reports for Total Licences, Licences Issued, Payment Collected, Payment Distribution</td><td></td></tr><tr><td>General features</td><td>Notifications : SMS Notifications</td></tr><tr><td>Charges &#x26; Calculation : Calculation Engine</td><td></td></tr><tr><td>Charges &#x26; Calculation : Rebate/ Penalty- Date Based</td><td></td></tr><tr><td>Charges &#x26; Calculation : Ad-Hoc Rebate/ Penalty</td><td></td></tr><tr><td>Charges &#x26; Calculation : Exemptions Trade Type &#x26; Owner Type</td><td></td></tr><tr><td>Configuration masters</td><td>Configurable Workflow Rights : Edit &#x26; Payment Collection</td></tr><tr><td>Configurable Verification &#x26; Approval</td><td></td></tr></tbody></table>

