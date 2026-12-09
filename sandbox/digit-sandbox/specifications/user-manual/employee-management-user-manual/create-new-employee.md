# Create New Employee

1. Navigate to **Employee Management >> Create Employee** on the left panel.

<figure><img src="../../../.gitbook/assets/FE59AB7E-2C06-49E5-9FBF-D6225A61EA28.jpeg" alt=""><figcaption></figcaption></figure>

2. Fill in the employee details on the form. Refer to the table below for input reference details.

<table><thead><tr><th width="179">Field</th><th width="139">Mandatory (Y/N)</th><th>Description</th></tr></thead><tbody><tr><td>Name</td><td>Y</td><td>Name of user (“employee”) to be created</td></tr><tr><td>Mobile Number</td><td>Y</td><td>Mobile number of employee. This needs to be unique. For demo purposes, you can use any mobile number you like as long as it is not shared by another HRMS employee.</td></tr><tr><td>Gender</td><td>Y</td><td>Gender of Employee</td></tr><tr><td>Date of Birth</td><td>Y</td><td>Dd-mm-yyyy format</td></tr><tr><td>Email ID</td><td>Y</td><td>Email ID of employee. This needs to be valid and unique, and will be used for OTP verification.</td></tr><tr><td>Correspondence Address</td><td>Y</td><td>Address of employee. Enter any address here for demo purposes.</td></tr><tr><td>Employee Type</td><td>Y</td><td>Choose whether the employee is permanent, contract, etc.</td></tr><tr><td>Date of Appointment</td><td>Y</td><td>DD-MM-YYYY</td></tr><tr><td>Hierarchy</td><td>Y</td><td>This represents the boundary hierarchy, and can be either revenue or admin. If you have not created a boundary hierarchy and are using the default, you can select either revenue or admin from the dropdown</td></tr><tr><td>Boundary Type</td><td>Y</td><td>Choose “City” if you are going with default boundary configurations. </td></tr><tr><td>Boundary</td><td>Y</td><td>Select your organization name from the drop-down if you are going with default boundaries.</td></tr><tr><td>Role</td><td>Y</td><td>Select a role based on what permissions you want this employee to have. A summary of roles is given below.</td></tr><tr><td>Assigned From Date</td><td>Y</td><td>The date from which employee has been in the assigned designation</td></tr><tr><td>Assigned To Date</td><td>Y</td><td><p>NA if “Currently Assigned here” is checked. Otherwise, assign any date after “Assigned From Date”.</p><p>Please note that an employee has to have at least one current assignment.</p></td></tr><tr><td>Department</td><td>Y</td><td>The department to assign the employee to</td></tr><tr><td>Designation</td><td>Y </td><td>Designation of the employee. Select any department and designation for demo purposes.</td></tr></tbody></table>

<figure><img src="../../../.gitbook/assets/538652A4-D23C-4C08-A107-24A5640C29FD.jpeg" alt=""><figcaption></figcaption></figure>

3. Click on **Submit** to create the employee record. Click on **Go back to home page** button to navigate to the home page. Refer to the [Role-Action Mapping table](create-new-employee.md#role-action-mapping) for details on assigned roles and permissions linked to each role.

<figure><img src="../../../.gitbook/assets/DF79CAE6-30C0-4FD4-B3EC-2B89775D290F.jpeg" alt=""><figcaption></figcaption></figure>



## Role-Action Mapping

Below is a list of roles that an employee can be assigned, along with the permissions associated with the role:

<table><thead><tr><th width="268">Role</th><th>Actions</th></tr></thead><tbody><tr><td>Superuser</td><td>All actions associated with Sandbox &#x26; its products</td></tr><tr><td>Admin</td><td>Employee Management + All Complaints actions (including dashboards)</td></tr><tr><td>Employee</td><td>View Inbox (list of complaints)</td></tr><tr><td>Complaints-Admin</td><td>All Complaints actions (including dashboards)</td></tr><tr><td>Assigner</td><td>File Complaint, Assign Complaint, Reject Complaint, Reassign Complaint</td></tr><tr><td>Resolver</td><td>Resolve Complaint</td></tr></tbody></table>

### Default Employees

To save a Sandbox user the trouble of creating employees, the module has 2 employee roles pre-created for you to use.&#x20;

<table><thead><tr><th width="210">Employee ID</th><th width="153">Employee Role</th><th>Permissions</th></tr></thead><tbody><tr><td>Assigner@demo.com</td><td>Assigner</td><td>File Complaint, Assign Complaint, Reject Complaint, Reassign Complaint</td></tr><tr><td>Resolver@demo.com</td><td>Resolver</td><td>Resolve Complaint</td></tr></tbody></table>

