# Update Consumer

## Overview

The Update Consumer screen allows users to edit and update consumer information and details.

## Design & Workflow

Users can search for the consumers using -

1. Consumer mobile number
2. Name of the consumer
3. New connection ID

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdopuQyLm8HBaNBEwWmFUdaUjclRhEEahWpQQGKfjOwD9llX4XFnmLd23_re9pUrjxKDvqHl8NZD9lKqRyx2pPWHbMp089nw8ZHBlPpEAczCs9a2Wo5D9bLUnv3bx8eybohHNwFxA?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

The user details are fetched based on the input search criteria.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeNDlIbYPvIxKLRTK-4TplVdWy1bAtGE4ui6w8yE48raRPTrA99FfsQOY63w5O6dWO5ABoax1KqHBDVJqZPV-aq6m5-oRmtsudjeNa2S0nyA0KfmWBkCFBnR8y7JGc08xnSPaOSbA?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

### Edit Screen <a href="#edit-screen" id="edit-screen"></a>

* Users with permission to edit consumer records can click on the **Edit Consumer** info tile on the home screen. This navigates them to the consumer search screen.
* Users can navigate to the Consumer Edit Screen from the search screen or the search results screen (Case when multiple search results are displayed).
* On the successful load of the consumer edit screen, all data parameters of the consumer are shown (with editable and non-editable fields).
* By Default - A new consumer ID is shown on the top of the screen and is non-editable.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfJYtTFglDioPzMZOQ21wssB2pJcERbvrV6nbTQ3dNLmwv36DgpbJrMoI4t6yL3dt9MX_rizGnWkxDGbppQieTwzn3nPor0GfaA_dkN-bzrdcRIXFBVFqVL7BLgZkhHMWMxI0-KLg?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

The table below lists the editable field details -

<table><thead><tr><th width="180">Date Field</th><th width="169">Before First Demand</th><th width="159">After First Demand</th><th>Comments</th></tr></thead><tbody><tr><td>New Consumer ID</td><td>NO</td><td>NO</td><td>Consumer ID is generated while user creation and is not editable</td></tr><tr><td>Consumer’s Name</td><td>YES</td><td>YES</td><td>bills, receipts, bill generation screens etc starts displaying the newly entered consumer name</td></tr><tr><td>Gender</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Father’s Name</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Phone number</td><td>YES</td><td>YES</td><td><p>Use Cases</p><ol><li>After the phone number is changed, searching with the old/new phone number in the connection search screen leads to the same HH screen</li><li>SMS notifications are sent to the new mobile number of the user from the date of the change</li></ol></td></tr><tr><td>Old Connection ID</td><td>YES</td><td>NO</td><td>Validated for unique IDs in the system for the GPWSC</td></tr><tr><td>Door Number</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Street Number / Name</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Ward Number / Name</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Gram Panchayat Name</td><td>NO</td><td>NO</td><td></td></tr><tr><td>Property Type</td><td>YES</td><td>YES</td><td>Charges applicable as per rate master. Effects take place from the next billing cycle</td></tr><tr><td>Service Type</td><td>YES</td><td>YES</td><td><ul><li>Effects take place from the next billing cycle</li><li>The last date of the current billing cycle is taken as the last meter reading date</li><li>Previous meter reading is captured while generating the demand</li></ul></td></tr><tr><td>Meter Number</td><td>YES</td><td>YES</td><td></td></tr><tr><td>Previous meter reading Date</td><td>YES</td><td>NA</td><td>This field is not shown on screen after the first demand is generated</td></tr><tr><td>Previous Meter Reading</td><td>YES</td><td>NA</td><td>This field is not shown on the screen after the first demand is generated</td></tr><tr><td>Last Billing Cycle Billed</td><td>YES</td><td>NA</td><td>This field is not shown on the screen after the first demand is generated</td></tr><tr><td>Arrears as of Last Bill</td><td>YES</td><td>NA</td><td>This field is not shown on the screen after the first demand is generated. When changed the arrear demand is deleted and updated accordingly based on the selected service type.</td></tr><tr><td>Mark Connection as inactive</td><td>YES</td><td>YES</td><td><p>If a connection is marked inactive, it is not considered for demand generation for future billing cycles.</p><p>An inactive connection can be reactivated later from this screen.</p></td></tr></tbody></table>

### Edit Options <a href="#edit-options" id="edit-options"></a>

1. In case there are arrears, demand is generated. If there are no arrears, demand is not generated.
2. Users can modify the arrear value. In such a case, demand is generated with the updated value.
3. Users can add arrear to the connection, for which arrear was zero at the time of creating the connection. In such a case, new demand is generated.

Clicking on the Submit button shows a nudge saying **Details Submitted Successfully**. Closing the nudge navigates the user back to the home screen.

The CTA is activated only when any field is changed or updated. Else, it is in an inactive state.
