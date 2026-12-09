# Create Employee

## Overview

The Create Employee feature in the HRMS application enables users to add employee details.

## Design & Workflows

### State User Creation

State user is created the very first time with the desired Role as STATE\_ADMIN, HRMS\_ADMIN, MDMS\_ADMIN Using API of create Employee in Egov-hrms.

### Create Block Users

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXektLkmPld1xddNenlWl30BPO62hEVesIxG0EENE7pEIxavyGqpP8AuzEEUk92f_5rwjjly3RhSieRs2U5RS2R10QkYmrdWjEXxFgoHhbnApeDc5tB0s0OhPiLEbgvTQG1l9HAz?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

Click on “Create Block user” and add the employee details.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdciN6UIcQ7dYdXJIuhm1euBmmlqadXbC5pMCCyHXS3R383GlvsE_OEhDFefNb_GOYcxiaedAMVENSJJbvCVALGL6o7y3S7A2rvdnj_rx64PTxM9SI_9XQy5rNpM4lu2gvf7R7MBQ?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

| Field Name    | Type          | Mandatory Y/N | Description                                  |
| ------------- | ------------- | ------------- | -------------------------------------------- |
| Employee Name | Text          | Y             | Name of the employee                         |
| Gender        | Radio         | Y             | Male, Female, Transgender                    |
| Mobile Number | Numeric       | Y             | Employee mobile number                       |
| Email ID      | Alpha Numeric | Y             | Email ID of employee                         |
| Block List    | Dropdown      | -             | List of Block Configured in MDMS tenant file |
| Scheme List   | Dropdown      | Y             | List of Scheme under selected Block          |

Once created the Employee Creation Successful Screen is deployed it generates a unique Employee Code.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXc6_ySJrQ7FhTucmqJg2asnkzAc1FSYig7iDOJ-ZW3L_X0oluAv-MqDlIUFdyZUr5l14ArbQyo95ZTA9xELBUwTwEgDzREVicu8kFNsTzA8qgPlUsBvENx-07lPmd3ogZPnQ6t-xQ?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

The employee gets a message to log in with one-time login credentials.

“Dear, You've been invited to mGramSeva Application of Assam. Please login using https://naljalseva.jjm.gov.in/uat/mgramseva/login. Username: Password:”

Block users can log into HRMS and Create Other field Users, namely Revenue Collector, Chairmen or Secretary.

### Create Field Users

Homepage of Block Users - Block users can select the scheme from the dropdown list and add field users to the selected scheme.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfCwhiK5XJZZQ_8f_v6KZWz4sKhQ_Z5_Qya0aI__807Fi5UoTOj7BxZkXMsc1n3c9wo7AJ5xq5Cch3qMoFmubnj4tbWHPbUHcFpDxtmTxgcNPWbhfyEoJgtfEWTWwwcVJ_KADg2?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

Click on Create Employee to create the field Employee.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdD_cc6uAoWv70jgIMTYIM3tsFwlsxZ4bswHgjWdzKMYWdg_TukPfMet3jkGfjKpkaTV5ySm6ZEryvdQKJtjTAdhX1piImeahaLPPaTWFGcMtfTlLcgTYR4IOWMMQmbdsiBnGoJ?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

By default, the selected scheme in the dropdown will be preselected in the jurisdiction details. This is the primary scheme meaning you cannot remove this scheme from the user once it is created Block User can add other schemes to the same Employee by clicking on Add Jurisdiction.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXcgz7pFLCDc6OKEN3D0HlZPUVq-6ZvNrPQRN-lm8uoqP3RABqYzIrKbg7l-6UztqItz5EJn5MBEc4PfJSUtnMRG-Y5maAvJhzoqltOe50gZVSEj-ln7dkhJd8ZhwoWsxPN2dL9VYw?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

| Field Name    | Type          | Mandatory Y/N | Description                                                             |
| ------------- | ------------- | ------------- | ----------------------------------------------------------------------- |
| Employee Name | Text          | Y             | Name of the employee                                                    |
| Gender        | Radio         | Y             | Male, Female, Transgender                                               |
| Mobile Number | Numeric       | Y             | Employee mobile number                                                  |
| Email ID      | Alpha Numeric | Y             | Email ID of employee                                                    |
| Type of User  | Dropdown      | Y             | Type of user (DWSS)                                                     |
| Designation   | Dropdown      | Y             | List of designations for the selected user type                         |
| Boundary      | Dropdown      | Y             | List of boundary/scheme mapped to the logged in block user              |
| Roles         | Dropdown      | Y             | List of available roles - 1. Revenue collector 2. Chairmen 3. Secretary |

The below screen is displayed upon successful creation of user -

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeKInZ37JiY6PjEfro2_GXQTkI0he9AvulUZHA9DUQ8_6xtT7K3pTBdi5dnwIZWUYGGwvDYXWJVK5nQUCk8lKsxYtypXg_MqOJydDbMuNHnvRBv63u6b8PGJdcdfjUBWPp2sGIkbw?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

A message will trigger to the employee with a one-time login credentials -

“Dear , You've been invited to mGramSeva Application of Assam. Please login using https://naljalseva.jjm.gov.in/uat/mgramseva/login. Username: Password:”
