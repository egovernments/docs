# System Users

### Introduction

A system user is a person who uses the application service. A user often has a user account and is identified to the system by a username. A user is a person who accesses a particular application to perform a set of actions.

Each user has a certain number of set tasks, the user would be allowed to perform a task by assigning particular roles which are Super Admin, Trade License Approver, Data Entry Admin and Trade License document verifier etc.

### Data Table

<table><thead><tr><th width="107">Sl No.</th><th>Name*</th><th>Mobile No*</th><th>Father/Husband's Name *</th><th>Gender *</th><th>Date of Birth*</th><th>Email</th><th>Correspondence Address *</th><th>ULB*</th><th>Role*</th><th>Employment Type *</th><th>Current Assignment</th><th>Status *</th><th>Hierarchy *</th><th>Boundary Type *</th><th>Boundary *</th><th>Assigned from Date*</th><th>Department*</th><th>Designation*</th></tr></thead><tbody><tr><td>1</td><td>Pooja</td><td>9999999999</td><td>Mr.Bala Chandra</td><td>FEMALE</td><td>22/01/1987</td><td><a href="mailto:poojachandra914@gmail.com">poojachandra914@gmail.com</a></td><td>Nagar Nigam Haldwani-PIN CODE-263139</td><td>Haldwani</td><td>Super User</td><td>PERMANENT</td><td>Yes</td><td>EMPLOYED</td><td>REVENUE</td><td>City</td><td>Haldwani</td><td>05/10/2019</td><td>Revenue</td><td>Tax Inspector</td></tr><tr><td>2</td><td>M.C. Joshi</td><td>9999999999</td><td>Late Jai Dutt Joshi</td><td>MALE</td><td>04/08/1965</td><td><a href="mailto:haldwaninagarnigam@gmail.com">haldwaninagarnigam@gmail.com</a></td><td>Nagar Nigam Haldwani</td><td>Haridwar</td><td>TL Counter Employee</td><td>PERMANENT</td><td>Yes</td><td>EMPLOYED</td><td>REVENUE</td><td>City</td><td>Haldwani</td><td>30/10/2019</td><td>Revenue</td><td>Tax Collector</td></tr></tbody></table>

{% hint style="info" %}
Data given in the table is sample data for reference.
{% endhint %}

### Procedure

#### Data Definition

<table><thead><tr><th width="109">Sr No</th><th>Column Name</th><th>Data Type</th><th>Data Size</th><th>Is Mandatory?</th><th>Definition/ Description</th></tr></thead><tbody><tr><td>1</td><td>Name</td><td>Text</td><td>256</td><td>Yes</td><td>The Name of his/her to whom the access to the system is provided, so he/she can use the application to perform the role function assigned</td></tr><tr><td>2</td><td>Mobile Number</td><td>Alphanumeric</td><td>10</td><td>Yes</td><td>The Mobile number of his/her to whom the access to an application provided. The mobile number is relevant so in an emergency case the person can be contacted</td></tr><tr><td>3</td><td>Father/Husband's Name</td><td>Text</td><td>256</td><td>Yes</td><td>The Name of the Father/Husband of his/her to whom the access to an application provided. This information is for internal records</td></tr><tr><td>4</td><td>Gender</td><td>Text</td><td>64</td><td>Yes</td><td>The Gender of the individual person. This information is for internal records</td></tr><tr><td>5</td><td>Date of Birth</td><td>Date</td><td>10</td><td>Yes</td><td>The Date of birth of the individual person. This information is for internal records</td></tr><tr><td>6</td><td>Email</td><td>Alphanumeric</td><td>256</td><td>No</td><td>The email id of his/her, this email id is linked to receiving all the official communication from the customers and other counterparts</td></tr><tr><td>7</td><td>Correspondence Address</td><td>Text</td><td>256</td><td>Yes</td><td>The address of his/her, this information is saved for internal records</td></tr><tr><td>8</td><td>ULB</td><td>Text</td><td>256</td><td>Yes</td><td>A ULB to be assigned against the individual employee, So that the assigned role can perform his/her duty within that assigned ULB</td></tr><tr><td>9</td><td>Role</td><td>Text</td><td>256</td><td>Yes</td><td>A Role is a permission for users to perform a group of tasks, a role is assigned to the user to perform a function within the application. A user can be assigned multiple roles. Click <a href="user-roles.md">User Roles</a> for the Role master Data</td></tr><tr><td>10</td><td>Employment Type</td><td>Text</td><td>256</td><td>Yes</td><td>The employment types indicate the type of contract which he/she hold with the organization. This indicates whether he/she is a permanent employee or a contract employee for short period. The employment type “Permanent”, “Temporary”, “DailyWages” and “Contract” either one should be selected</td></tr><tr><td>11</td><td>Current Assignment</td><td>Text</td><td>64</td><td>Yes</td><td>The current assignment type to indicate whether the employee is currently assigned to a particular department and designation. A user can be also be assigned multiple assignments to perform his/her function</td></tr><tr><td>12</td><td>Status</td><td>Text</td><td>256</td><td>Yes</td><td>The Status indicates the type of status which he/she hold, whether employed or not within the organization</td></tr><tr><td>13</td><td>Hierarchy</td><td>Text</td><td>256</td><td>Yes</td><td>The hierarchy indicates the hierarchy type for the Boundary to which he/she is assigned</td></tr><tr><td>14</td><td>Boundary Type</td><td>Text</td><td>256</td><td>Yes</td><td>The boundary type indicates assigning a city to his/her role within the organization. A user can be assigned multiple Boundary Type to perform in different function. (Example: City, Zone, Block and Locality)</td></tr><tr><td>15</td><td>Boundary</td><td>Text</td><td>256</td><td>Yes</td><td>The boundary indicates assigning a particular city to his/her role wherein they perform role function of the application for the particular city. A user can be assigned multiple Boundary to perform in a different location (Example: City Name and Tenant Zone)</td></tr><tr><td>16</td><td>Assigned from Date</td><td>Date</td><td>10</td><td>Yes</td><td>The assigned from date indicates the date from which his/her role is assigned to perform the role function assigned</td></tr><tr><td>17</td><td>Department</td><td>Text</td><td>256</td><td>Yes</td><td>The Department indicates the particular department to which his/her role is assigned</td></tr><tr><td>18</td><td>Designation</td><td>Text</td><td>256</td><td>Yes</td><td>The designation indicates a particular designation is assigned to his/her role</td></tr></tbody></table>

#### Steps to fill data

1. Download the data template attached to this page.
2. Have it open and go through all the headers and understand the meaning of them by referring 'Data Definition' section.
3. Make sure all the headers, its data type, field size and its definition/ description is understood properly. In case of any doubt, please reach out to the person who has shared this document with you to discuss the same and clear out the doubts.
4. Start filling the data starting from serial no. and complete a record at once. repeat this exercise until the entire data is filled into a template.
5. Verify the data once again by going through the checklist and taking care of each and every point mentioned in the checklist.

### Checklist

The checklist is a set of activities to be performed once the data is filled into a template to ensure data type, size, and format of data is as per the expectation. These activities have been divided into 2 groups as given below.

#### Common Checklist

This checklist covers all the activities which are common across the entities.

<table><thead><tr><th width="122.33333333333331">Sr. No</th><th width="370">Checklist Parameter</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>Make sure that each and every point in this reference list has been taken care of</td><td><a href="https://digit-discuss.atlassian.net/wiki/spaces/DO/pages/502203140/Checklist">Checklist</a></td></tr></tbody></table>

#### Entity Specific Checklist

This checklist covers the activities which are specific to the entity.

<table><thead><tr><th width="121.33333333333331">Sr. No.</th><th>Activity</th><th>Example</th></tr></thead><tbody><tr><td>1</td><td>The Name should not have any special character</td><td><p>Pooja : [Allowed]</p><p>#Pooja! : [Not allowed]</p></td></tr><tr><td>2</td><td>The date should be in DD/MM/YYYY format</td><td><p>DD/MM/YYYY : [Allowed]</p><p>YYYY/DD/MM : [Not allowed]</p></td></tr><tr><td>3</td><td>The Email ID should be valid Id, email Id should contain the Company/Firm name or an individual personal name before the “@” and the “<a href="http://xxxxx.com/">XXXXX.com</a>” after the “@”</td><td><a href="mailto:ABCLtd@xeror.com">ABCLtd@xeror.com</a></td></tr></tbody></table>

### Attachments

{% file src="../../../../.gitbook/assets/configuration-data-template-system-user.xlsx" %}
Configuration Data Template&#x20;
{% endfile %}

{% file src="../../../../.gitbook/assets/sample-confugration-data-system-user.xlsx" %}
Sample Data&#x20;
{% endfile %}

