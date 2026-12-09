# People

## Overview

This section covers everyone connected to the system. It covers who's an employee and what they do, how departments and roles fit together, and who actually has a login to the system, separate from who's simply on the employee roster.

<table><thead><tr><th width="140.26953125">Item</th><th>What it does</th></tr></thead><tbody><tr><td><a href="people.md#employees">Employees</a></td><td>This is your employee roster (HRMS).<br>Note that this is not necessarily login access. An employee can exist here without having a working login, and vice versa.</td></tr><tr><td><a href="people.md#org-chart">Org Chart</a></td><td>A read-only visual view built from the same Department/Designation data in Employees</td></tr><tr><td><a href="people.md#users">Users</a></td><td>This contains records of every Citizen login account.</td></tr></tbody></table>

## Manage Employees

### Employees

The Employees sub-section opens to a table containing employee information. The data contains:&#x20;

<table><thead><tr><th width="177.296875">Column</th><th>Description</th></tr></thead><tbody><tr><td>Employee Code</td><td>System-generated unique ID assigned automatically when the employee is created </td></tr><tr><td>Name</td><td>Full name of the employee</td></tr><tr><td>Mobile</td><td>Registered Mobile Number</td></tr><tr><td>Status</td><td>Employment status of the individual (Inactive, Employed, Suspended, Retired, Terminated)</td></tr><tr><td>Department</td><td>The department of their latest assignment</td></tr><tr><td>Designation</td><td>Job title of their latest assignment</td></tr><tr><td>Active</td><td>Whether login/account is currently enabled</td></tr></tbody></table>

<div align="left"><img src="../../.gitbook/assets/unknown (160).png" alt="" height="379" width="624"></div>

To create a new employee, click on the “Create” button. This expands a section where you can fill in the required information to create an Employee. This involves:&#x20;

<div align="left"><img src="../../.gitbook/assets/unknown (161).png" alt="" height="336" width="531"></div>

#### Tenant

Selects which city/ULB this employee is being created under. This needs to be mandatorily selected.

#### Employee Info

<table><thead><tr><th width="137.93359375">Field</th><th width="279.23046875">Mandatory</th><th>Basis</th></tr></thead><tbody><tr><td>Name</td><td>Mandatory</td><td>Name of the employee</td></tr><tr><td>Mobile Number</td><td>Mandatory</td><td>Mobile number</td></tr><tr><td>Email</td><td>Optional</td><td>Email of the employee</td></tr><tr><td>Gender</td><td>Optional</td><td>Gender of the employee</td></tr><tr><td>Date of Appointment</td><td><p>Optional</p><p>(defaults to current date/time if left blank)</p></td><td>Date of appointment - This can either be a date in the past or one in the future for future appointees. </td></tr><tr><td>Employee Type</td><td><p>Optional</p><p>(defaults to PERMANENT if left blank)</p></td><td>Valid values: PERMANENT, TEMPORARY, CONTRACT, DEPUTATION.</td></tr><tr><td>Employee Code</td><td>Mandatory</td><td>Unique identifier for an employee</td></tr><tr><td>Date of Birth</td><td>Optional</td><td>Date of birth</td></tr><tr><td>Employee Status</td><td>Optional</td><td>Valid values include EMPLOYED, RETIRED, INACTIVE</td></tr></tbody></table>

#### Roles

The role assigned to the user for the purpose of determining what action permissions this user is able to do. This is a drop-down list, and the applicable value can be selected. Refer to the Domain Ontology document for more information on the different roles.&#x20;

#### Assignments

This is where an employee can be mapped to a department and a designation. You can also set your reporting manager. Note that this does not factor into SLA’s - This is strictly for maintaining an org chart.&#x20;

#### Jurisdictions

Using the jurisdiction dropdown, set the areas that the employee is responsible for. You have the option to click on “Add Jurisdiction” () to assign multiple geographic areas to an employee.&#x20;

#### Account Password

As an admin, you can set the initial password for an employee to perform first-time login.&#x20;

### Org Chart

For your selected account/tenant, you can find your organisation chart in this section. Note that this is purely for visual comprehension.

<div align="left"><img src="../../.gitbook/assets/unknown (163).png" alt="" height="373" width="624"></div>

### Users

This sub-section shows the records of citizens who have a login in the system. Upon clicking the **Create** button, you can create a new user by filling in their Name and Mobile Number to begin with.&#x20;

<div align="left"><img src="../../.gitbook/assets/unknown (164).png" alt="" height="397" width="624"></div>
