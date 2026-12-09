# User Management

## Overview

User management is a critical component of any software system, involving the administration of user accounts, roles, permissions, and authentication mechanisms. It ensures that users have the appropriate access to system resources and functionality while maintaining security and compliance.

Below are some important points for User Management -

1. Assign Users to Root Tenants: All the users (CITIZEN/EMPLOYEE) get created at the root tenant level, ensuring that user data is scoped to the tenant.
2. Manage User Roles within a Tenant: Allow for managing user roles specific to each root tenant or sub-tenant. This will ensure that the user is restricted from doing the transactions in other tenants for which the user does not have access
3. Standardized Roles: We will have the predefined roles below.&#x20;
   * CITIZEN (Will have access at root tenant level)
   * EMPLOYEE (Will have the access at subtenant level)
   * ADMIN (Can do everything within root tenant and subtenant)
   * SUPERADMIN (Only allowed to do tenant operations and the permissions cannot be edited)
   * USER (user role can perform operations on its data. Example: profile update)

### User Registration and Creation

#### Self Registration

Users can sign up for accounts themselves, typically used for public-facing systems where end-users (e.g., citizens) need access. Self-register users will get only the “CITIZEN” role

Self-user registration is a two-step process

1. Create the user an active flag as “False”
2. Activate the user by verifying the email/mobile number

<figure><img src="../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

### User Admin Operation

#### Create User&#x20;

Implement an API for admins to create users with various roles (Citizen/Employee/Admin). This should include input fields for user details and role selection.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXf4KJNV05ib-qqQD6wqBrGJpfyrvffOoEI0a4EyWjUC5uadjGCiWYVSJ0AzO68li92jtKe38ebgwjxrVNyWbhq4JAw9Bu_bxfDpU7Q-w7CUZl0yltmSxxZYT_OWpX3hvrYnfEDipq87MXQBL_J4Zu3--amu?key=sG-yO7qL-bU-69cbIOk_xA" alt=""><figcaption></figcaption></figure>

#### Block User&#x20;

Develop functionality to block a user. Blocking should prevent the user from logging in and accessing any system resources.

* Admin will select the user&#x20;
* Admin performs block action for the user
* Block action will call the user/\_block API
* Update the status of the user from Active to Blocked&#x20;
* Publish an event on the queue. This can be used if a notification needs to be sent to the user &#x20;

#### Unlock User&#x20;

Allow admins to unlock previously blocked users.&#x20;

* Admin will select the user&#x20;
* Admin performs block action for the user
* Unblock action will call the user/\_unblock API
* Update the status of the user from Blocked to Active&#x20;
* Publish an event on the queue. This can be used if a notification needs to be sent to the user &#x20;

#### Change Password:&#x20;

Provide an admin interface to change user passwords. Ensure that passwords meet security guidelines.

#### Delete User:&#x20;

Implement functionality to delete users. Ensure that this operation securely removes user data or marks it for deletion.

* Admin will select the user&#x20;
* Admin performs delete action for the user
* Delete action will call the user/\_delete API
* Update the status of the user from AnyStatus to Deleted&#x20;
* Publish an event on the queue. This can be used if a notification needs to be sent to the user &#x20;

#### Add Role and associated Tenant to User:&#x20;

Allow admins to assign additional roles and tenants to users. This should include validation to prevent conflicts or over-privileged roles.

#### Remove Role and associated Tenant from User:&#x20;

Provide functionality to remove roles and tenant associations from users.

#### Map Role to User:&#x20;

Enable admins to map specific roles to users, defining their permissions within the system.

#### Delete Role from User:&#x20;

Implement functionality to remove specific roles from users.
