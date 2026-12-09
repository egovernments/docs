# Property Bifurcation

## Introduction&#x20;

**What does bifurcation of property mean?**

* A property is divided into two or more parts.&#x20;
* New properties which come into existence are called child properties.&#x20;
* The property that got bifurcated is known as parent property.&#x20;
* The owner(s) of the parent and child properties remain the same.&#x20;
* The relationship of child and parent properties is maintained to track the bifurcation.&#x20;
* Change in ownership of child properties is achieved through the Mutation (Title Transfer) process.&#x20;
* A building property can be divided into.&#x20;
  * Building + Building&#x20;
  * Building + Vacant Land&#x20;
* A vacant land property can be divided into vacant lands only.

**How is the bifurcation of property accomplished on the ground?**

The bifurcation is considered a service and the owner(s) has to apply for it. An application is submitted for a property bifurcation with the required supporting documents. There is no fee associated with the bifurcation of property application.

## Key Metrics&#x20;

Below are state-wise approximate figures of amalgamation applications received and processed in a year.

| State             | On the basis of                                       | No. of applications received/ processed |
| ----------------- | ----------------------------------------------------- | --------------------------------------- |
| Andhra Pradesh    | On basis of data available in the property tax system | 1624                                    |
| Punjab            | On the basis of application received manually         |                                         |
| Uttarakhand       | On the basis of application received manually         |                                         |
| Cantonment Boards | On the basis of application received manually         |                                         |
| Orissa            | On the basis of application received manually         |                                         |

## Proposed Solution&#x20;

**How to achieve this with the DIGIT Platform?**

1. A new application type ‘BIFURCATION’ is created.&#x20;
2. The no. of properties resulting due to bifurcation is restricted to five which is configurable and can be changed according to the need of implementations.&#x20;
3. The application number format is defined and configured.&#x20;
4. Only one application is created and the record of the same is maintained and the new properties created as a result of bifurcation are linked to that application.&#x20;
5. The workflow component is integrated.&#x20;
6. The status of parent and child properties is maintained as ‘In Workflow’ while the application is in flow.&#x20;
7. On the approval of the application, bifurcation comes into effect and all the properties become active.&#x20;
8. Newly created properties are given a new property ID.&#x20;
9. Though there are no instances where the application fee is charged for bifurcation, the applicability of the application fee is to be made configurable.&#x20;
10. Bifurcation comes into effect from the date of approval of the application.&#x20;
11. No final document is generated as proof of bifurcation.&#x20;
12. Applicant(s) is/are intimated through SMS/ email notifications about the status and completion of the application.&#x20;

**Validations**&#x20;

1. The parent property should be active.&#x20;
2. Ownership of all the properties (parent + child) remains the same.&#x20;
3. The total land area of the parent property (before bifurcation) should be equal to the total land area of all the properties (parent + child).&#x20;
4. The total built-up area of the parent property (before bifurcation) should be equal to the total built-up area of all the properties (parent + child).&#x20;
5. All the child properties inherit the ownership from the parent property.&#x20;

## User Persona

<table><thead><tr><th width="106">S.No.</th><th>As a</th><th>&#x3C;Role></th><th>I want</th><th>&#x3C;What></th><th>so that</th><th>&#x3C;Why></th></tr></thead><tbody><tr><td>1.</td><td>As a</td><td>Employee orCitizen</td><td>I want</td><td>Search a property by unique property ID</td><td>so that</td><td>I can create an application for bifurcation of property.</td></tr><tr><td>2.</td><td>As a</td><td>Employee orCitizen</td><td>I want</td><td>Search a property by owner’s mobile no.</td><td>So that</td><td>I can create an application for bifurcation of property.</td></tr><tr><td>3.</td><td>As a</td><td>Employee or Citizen</td><td>I want</td><td>Search a property by owner’s name or by door no.</td><td>So that</td><td>I can create an application for bifurcation of property.</td></tr><tr><td>3.</td><td>As a</td><td>Employee orCitizen</td><td>I want</td><td>Initiate new application for property bifurcation</td><td>So that</td><td>I can create an application to bifurcate a property.</td></tr><tr><td>4.</td><td>As a</td><td>Citizen</td><td>I want</td><td>Notification for my property bifurcation application</td><td>So that</td><td>I can keep track of my application (notification sent will be according to workflow)</td></tr><tr><td>5.</td><td>As a</td><td>Employee (Workflow)</td><td>I want</td><td>Bifurcation application in my inbox</td><td>So that</td><td>I can take appropriate action on the application.</td></tr><tr><td>6.</td><td>As a</td><td>Employee</td><td>I want</td><td>Search application</td><td>So that</td><td>I can search and see the application details.</td></tr><tr><td>7.</td><td>As a</td><td>Citizen</td><td>I want</td><td>My Applications</td><td>So that</td><td>I can see the application details and keep track of the application.</td></tr></tbody></table>

## Navigation&#x20;

### Employee&#x20;

Login → Search Property → View Property Details → Select ‘Bifurcate Property’ Action.&#x20;

### Citizen&#x20;

Login → Bifurcate Property → Search Property → Search Result → Select Property.

### Application No. Format&#x20;

Application no. should follow the given format - PT-\<runningsequence>

## User Flow&#x20;

1. Citizen/ Counter Employee - Application is initiated by citizen/ counter employee.&#x20;
2. Document Verification - The application and documents attached to it are verified by a document verifier.&#x20;
3. Field Inspection - The field inspector performs the field visit for the physical verification of properties.&#x20;
4. Approval of application - In the case no application fee is applicable, the application is approved and bifurcation comes into effect with approval.&#x20;
5. Payment of application fee - In the case the application fee is applicable, bifurcation comes into effect only after the payment of the application fee.

<figure><img src="../../../../.gitbook/assets/image (79).png" alt=""><figcaption></figcaption></figure>

### Application Form

<table><thead><tr><th>Field Name</th><th width="174">Data Type</th><th width="137">Is Mandatory?</th><th>Description</th></tr></thead><tbody><tr><td><strong>Property Address</strong></td><td><br></td><td><br></td><td><br></td></tr><tr><td>Pincode</td><td>Display</td><td>Yes</td><td>Pincode of area property is located.</td></tr><tr><td>City</td><td>Display</td><td>Yes</td><td>City name of the property.</td></tr><tr><td>Locality/ Mohalla</td><td>Display</td><td>Yes</td><td>Locality or mohalla name property is located.</td></tr><tr><td>Street Name</td><td>Display</td><td>Yes</td><td>Street name property is located.</td></tr><tr><td>Door No./ House No.</td><td>Display</td><td>Yes</td><td>House or door no. of the property.</td></tr><tr><td><strong>Ownership Details</strong></td><td><br></td><td><br></td><td><br></td></tr><tr><td>Ownership Type</td><td>Display</td><td>Yes</td><td>Display of ownership type.</td></tr><tr><td>Institution Name</td><td>Display</td><td>Yes</td><td>It is applicable for the ownership type institution.</td></tr><tr><td>Institution Type</td><td>Display</td><td>Yes</td><td>It is applicable for the ownership type institution.</td></tr><tr><td>Name</td><td>Display</td><td>Yes</td><td>Name of the owner of property or the authorized person in case of institutional property.</td></tr><tr><td>Guardian Name</td><td>Display</td><td>Yes</td><td>Name of guardian and applicable for single and multiple ownership type only.</td></tr><tr><td>Gender</td><td>Display</td><td>Yes</td><td>Gender of owner/authorized person of the property.</td></tr><tr><td>Landline No.</td><td>Display</td><td>Yes</td><td>Office landline no. in case of institutional ownership.</td></tr><tr><td>Mobile No.</td><td>Display</td><td>Yes</td><td>Mobile no. of the owner/ authorized person.</td></tr><tr><td>Designation</td><td>Display</td><td>Yes</td><td>Designation of the authorized person</td></tr><tr><td>Email </td><td>Display</td><td>Yes</td><td>Email address of owner/ authorized person.</td></tr><tr><td>Corresponding Address</td><td>Display</td><td>Yes</td><td>Corresponding address of the owner/ authorized person.</td></tr><tr><td><strong>Assessment Details</strong></td><td><br></td><td><br></td><td><br></td></tr><tr><td>Property Type</td><td>Drop-down</td><td>Yes</td><td>Type of property</td></tr><tr><td>Property Usage</td><td>Drop-down</td><td>Yes</td><td>Usage of property, residential, non-residential, or mixed.</td></tr><tr><td>Plot Size (In Sq. Ft.)</td><td>Textbox</td><td>Yes</td><td>Total area of land in square feet on which the property is constructed.</td></tr><tr><td>Unit 1</td><td><br></td><td><br></td><td><br></td></tr><tr><td>Floor No.</td><td>Drop-down</td><td>Yes</td><td>Floor no. unit is located.</td></tr><tr><td>Usage</td><td>Drop-down</td><td>Yes</td><td>Usage of unit, residential/ non-residential.</td></tr><tr><td>Sub-usage</td><td>Drop-down</td><td>Yes</td><td>Sub-usage of unit, mandatory in case of non-residential usage.</td></tr><tr><td>Occupancy</td><td>Drop-down</td><td>Yes</td><td>The type of occupancy of property.</td></tr><tr><td>Annual Rent</td><td>Textbox</td><td>Yes</td><td>Annual rent in INR, in case property is rented out.</td></tr><tr><td>Built-up Area</td><td>Textbox</td><td>Yes</td><td>Built-up area of the unit in square feet.</td></tr><tr><td>Child Propertie(s)</td><td><br></td><td><br></td><td><br></td></tr><tr><td>Add Child Property</td><td>Icon</td><td>Yes</td><td>To add child property.</td></tr><tr><td>Property 1</td><td><br></td><td><br></td><td><br></td></tr><tr><td>Property ID</td><td>Display</td><td>Yes</td><td>Unique Property ID.</td></tr><tr><td>Door/ House No.</td><td>Display</td><td>Yes</td><td>House no./ Door no. of newly created child property.</td></tr><tr><td>Property Type</td><td>Display</td><td>Yes</td><td>Type of property of child property.</td></tr><tr><td>Property Usage</td><td>Display</td><td>Yes</td><td>Usage of child property, residential, non-residential, or mixed.</td></tr><tr><td>Plot Size (In Sq. Ft.)</td><td>Display</td><td>Yes</td><td>Total area of land in square feet on which the child property is constructed.</td></tr><tr><td>No. of floors</td><td>Display</td><td>Yes</td><td>No. of floors child property is having.</td></tr><tr><td>Total Builtup Area (Sq. Ft.)</td><td>Display</td><td><br></td><td>Total built-up area of the child property across all the floors.</td></tr><tr><td>Property 2</td><td><br></td><td><br></td><td><br></td></tr><tr><td>Property ID</td><td>Display</td><td>Yes</td><td>Unique Property ID.</td></tr><tr><td>Door/ House No.</td><td>Display</td><td>Yes</td><td>House no./ Door no. of newly created child property.</td></tr><tr><td>Property Type</td><td>Display</td><td>Yes</td><td>Type of property of child property.</td></tr><tr><td>Property Usage</td><td>Display</td><td>Yes</td><td>Usage of child property, residential, non-residential, or mixed.</td></tr><tr><td>Plot Size (In Sq. Ft.)</td><td>Display</td><td>Yes</td><td>Total area of land in square feet on which the child property is constructed.</td></tr><tr><td>No. of floors</td><td>Display</td><td>Yes</td><td>No. of floors child property is having.</td></tr><tr><td>Total Builtup Area (Sq. Ft.)</td><td>Display</td><td><br></td><td>Total built-up area of the child property across all the floors.</td></tr><tr><td>View Property Details/ Remove Property</td><td>Hyperlink</td><td>Yes</td><td>To view the completed property details/ remove the added property.</td></tr><tr><td>Documents</td><td>File Picker</td><td>Yes</td><td>The documents required to process the request.</td></tr><tr><td>Timelines</td><td>Workflow</td><td>Yes</td><td>Display of workflow steps completed.</td></tr></tbody></table>

### Child Property Form

<table><thead><tr><th>Field Name</th><th width="146">Data Type</th><th>Is Mandatory?</th><th>Description</th></tr></thead><tbody><tr><td>Property ID</td><td>Display</td><td>Yes</td><td>Unique Property ID.</td></tr><tr><td>Door/ House No.</td><td>Display</td><td>Yes</td><td>Full address of property.</td></tr><tr><td>Assessment Details</td><td></td><td></td><td></td></tr><tr><td>Property Type</td><td>Drop-down</td><td>Yes</td><td>Type of property</td></tr><tr><td>Property Usage</td><td>Drop-down</td><td>Yes</td><td>Usage of property, residential, non-residential, or mixed.</td></tr><tr><td>Plot Size (In Sq. Ft.)</td><td>Textbox</td><td>Yes</td><td>Total area of land in square feet on which the property is constructed.</td></tr><tr><td>Unit 1</td><td></td><td></td><td></td></tr><tr><td>Floor No.</td><td>Drop-down</td><td>Yes</td><td>Floor no. unit is located.</td></tr><tr><td>Usage</td><td>Drop-down</td><td>Yes</td><td>Usage of unit, residential/ non-residential.</td></tr><tr><td>Sub-usage</td><td>Drop-down</td><td>Yes</td><td>Sub-usage of unit, mandatory in case of non-residential usage.</td></tr><tr><td>Occupancy</td><td>Drop-down</td><td>Yes</td><td>The type of occupancy of property.</td></tr><tr><td>Annual Rent</td><td>Textbox</td><td>Yes</td><td>Annual rent in INR, in case property is rented out.</td></tr><tr><td>Built-up Area</td><td>Textbox</td><td>Yes</td><td>Built-up area of the unit in square feet.</td></tr></tbody></table>

### Workflow

<table><thead><tr><th width="120">S.No.</th><th>Action</th><th>Role</th><th>From State</th><th>To State</th></tr></thead><tbody><tr><td>1</td><td>Initiate Application</td><td>Citizen/ Counter Employee</td><td></td><td>Initiated</td></tr><tr><td>2</td><td>Submit Application</td><td>Citizen/ Counter Employee</td><td>Initiated</td><td>Pending for document verification</td></tr><tr><td>3</td><td>Verify and Forward</td><td>Document Verifier</td><td>Pending for document verification</td><td>Pending for field inspection</td></tr><tr><td>4</td><td>Verify and Forward</td><td>Field Inspector</td><td>Pending for field inspection</td><td>Pending approval for bifurcation</td></tr><tr><td>5</td><td>Send Back</td><td>Document Verifier</td><td>Pending for document verification</td><td>Pending for citizen action</td></tr><tr><td>6</td><td>Send Back</td><td>Field Inspector</td><td>Pending for Field inspection</td><td>Pending for document verification</td></tr><tr><td>7</td><td>Send Back</td><td>Approver</td><td>Pending approval for bifurcation</td><td>Pending for field inspection</td></tr><tr><td>8</td><td>Send Back To Citizen</td><td>&#x3C;roles having access></td><td>&#x3C;Current Status></td><td>Pending for citizen action</td></tr><tr><td>9</td><td>Re-submit</td><td>Citizen/ Counter Employee</td><td>Pending for citizen action</td><td>Pending for document verification</td></tr><tr><td>10</td><td>Re-submit</td><td>Document Verifier</td><td>Pending for document verification</td><td>Pending for field inspection</td></tr><tr><td>11</td><td>Re-submit</td><td>Field Inspector</td><td>Pending for field inspection</td><td>Pending approval for bifurcation</td></tr><tr><td>12</td><td>Approve</td><td>Approver</td><td>Pending approval for bifurcation</td><td>Approved</td></tr><tr><td>13</td><td>Reject</td><td>&#x3C;roles having access></td><td>&#x3C;Current Status></td><td>Rejected</td></tr></tbody></table>

### Wireframes

Figma Link - [https://www.figma.com/file/AXXM9veAvX5IRazkhwbvqF/Digit-Design-System?node-id=38193%3A82388](https://www.figma.com/file/AXXM9veAvX5IRazkhwbvqF/Digit-Design-System?node-id=38193%3A82388)

### Screenshots

<table data-view="cards"><thead><tr><th></th><th></th><th></th></tr></thead><tbody><tr><td>My properties and selecting a property for bifurcation. The property should not be inactive or in the workflow.</td><td><img src="../../../../.gitbook/assets/image (96).png" alt=""></td><td></td></tr><tr><td>Parent property address and ownership details are displayed.</td><td><img src="../../../../.gitbook/assets/image (297).png" alt=""></td><td></td></tr><tr><td><p>Parent property assessment details are edited and the flow of screens is according to the property type of the parent property.</p><ol><li>Property Type: Individual Building</li></ol></td><td><img src="../../../../.gitbook/assets/image (542).png" alt=""></td><td><img src="../../../../.gitbook/assets/image (140).png" alt=""></td></tr><tr><td>Property Type: Flat/ Part of building</td><td><img src="../../../../.gitbook/assets/image (567).png" alt=""></td><td></td></tr><tr><td>Property Type: Vacant Land</td><td><img src="../../../../.gitbook/assets/image (568).png" alt=""></td><td></td></tr><tr><td><p>Child property (ies) is/are added to the application. To add the child property, the flow of property registration is used with the below-given limitations.</p><ol><li>Pincode, City, Locality and Street Name is inherited from parent property and are not allowed to edit. The House/ Door No. is entered newly. </li><li>Ownership and owner details are also inherited from parent property and are not allowed to edit.</li><li>The assessment details are entered afresh following the validations about the parent and child properties.</li></ol></td><td><img src="../../../../.gitbook/assets/image (541).png" alt=""></td><td></td></tr><tr><td>Documents and application summary page are displayed.</td><td><img src="../../../../.gitbook/assets/image (289).png" alt=""></td><td></td></tr></tbody></table>

## Use Case Scenarios

**UC1: There is property ‘A’ which has to be divided into 2 properties of the same usage and in the name of the same owner(s).**

1. One new property ‘B’ record is created keeping the address and owner(s) details the same as property ‘A’.
2. New door no. is provided to property ‘B’.
3. Assessment detail is added to newly created property ‘B’ keeping usage the same as ‘A’.
4. Property ‘A’ is modified to change the assessment details while the change in address and owner’s detail is now allowed.

**UC2: There is property ‘A’ which has to be divided into 2 properties of different usage and in the same of the same owner(s).**

1. One new property ‘B’ record is created keeping the address and owner(s) details the same as property ‘A’.
2. New door no. is provided to property ‘B’.
3. Assessment detail is added to the newly created property ‘B’.
4. Property ‘A’ is modified to change the assessment details while the change in address and owner’s detail is now allowed.

**UC3: There is property ‘A’ which has to be divided into 2 properties and for the second property owner(s) to be changed.**

1. Property ‘A’ is modified to change the assessment details while the change in address and owner’s detail is now allowed.
2. One new property ‘B’ record is created keeping the address and owner(s) details the same as property ‘A’.
3. New door no. is provided to property ‘B’.
4. Assessment detail is added to the newly created property ‘B’.
5. Once the bifurcation application is closed, a mutation application seeking change in the owner(s) is applied either for newly created property ‘B’ or existing property ‘A’ based on the need.

**UC4: There is property ‘A’ which has to be divided into 2 properties and for both properties' owner(s) to be changed.**

1. Property ‘A’ is modified to change the assessment details while a change in address and owner’s details is now allowed.
2. One new property ‘B’ record is created keeping the address and owner(s) details the same as property ‘A’.
3. New door no. is provided to property ‘B’.
4. Assessment detail is added to the newly created property ‘B’.
5. Once the bifurcation application is closed, mutation applications seeking change in the owner(s) are applied for newly created property ‘B’ and existing property ‘A’.
