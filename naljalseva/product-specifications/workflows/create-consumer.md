---
hidden: true
---

# Create Consumer

{% hint style="info" %}
This feature is hidden in Naljal. We use the Bulk Upload Script to Upload Consumers/Beneficiaries.
{% endhint %}

The household masters must be created in the system to initiate the demand generation and collection process. These consumers are also referred to as the household that regularly avails the water connection and supply.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FZCyYUnAtcUbu5lnrzHaH%252Fimage.png%3Falt%3Dmedia%26token%3D1acba00a-2845-4f3f-822d-e04d037eb38d\&width=300\&dpr=4\&quality=100\&sign=8732551\&sv=1)

Select the Create Consumer option from the list of tiles/cards on the home page. This redirects the user to the Create Consumer page.

Data element details for the consumer are listed in the table below -

<table><thead><tr><th width="165">Field Name</th><th width="125">Type</th><th width="120">Mandatory Y/N</th><th>Description</th></tr></thead><tbody><tr><td>Consumer’s Name</td><td>Text</td><td>Y</td><td>Name of the household or connection owner.</td></tr><tr><td>Gender</td><td>Radio</td><td>Y</td><td>Male, Female, Transgender</td></tr><tr><td>Father's Name</td><td>Text</td><td>Y</td><td>Name of the father of the owner</td></tr><tr><td>Mobile Number</td><td>Numeric</td><td>Y</td><td>Mobile number for the consumer</td></tr><tr><td>Old Connection id</td><td>Alpha Numeric</td><td>Y</td><td>Old connection id or ref number for reference</td></tr><tr><td>Door Number</td><td>Alpha Numeric</td><td>N</td><td>Address details with door number for the connection</td></tr><tr><td>Street No/Street Name</td><td>Alpha Numeric</td><td>N</td><td>Street number or name of the house for the connection</td></tr><tr><td>Ward</td><td>Drop Down</td><td>Y</td><td><ul><li>For a tenant which has a single ward, the ward field is not shown</li><li>For a tenant which has multiple wards, the ward field is shown as a single select dropdown</li></ul></td></tr><tr><td>Gram Panchayat</td><td>Display</td><td>-</td><td>For info. the GP or tenant in which the connection master is created.</td></tr><tr><td>Property Type</td><td>Drop Down</td><td>Y</td><td>Dropdown with the list of property types from Master ( Ex - Residential, Commercial, Mixed, etc)</td></tr><tr><td>Service Type</td><td>Drop Down</td><td>Y</td><td>Dropdown with the list of service types from Master (Ex - Metered, Non-metered)</td></tr><tr><td>Meter Number</td><td>Alpha - Numeric</td><td>Y</td><td><strong>Only for Metered connections -</strong> Meter number will be attached to consumer respectively</td></tr><tr><td>Previous meter reading date</td><td>Date selection</td><td>Y</td><td><strong>Only for Metered connections -</strong> This field is used to tag arrears to a demand. Less than current Date.</td></tr><tr><td>Previous meter reading</td><td>Numeric</td><td>Y</td><td><strong>Only for Metered connections -</strong> This field is used to attach arrears to a demand.</td></tr><tr><td>Last Billing Cycle Billed</td><td>Drop Down</td><td>Y</td><td><strong>Only for Non-metered connections -</strong> Dropdown with the list of Billing Cycles prior to the current cycle. This field is used to specify the arrears or total outstanding as of the billing cycle.</td></tr><tr><td>Arrears as of Last Bill</td><td>Numeric</td><td>Y</td><td><p>Arrears as of date - This will be considered for the first Demand/Bill generation as total outstanding or arrears as of the billing period mentioned.</p><p>If no arrears are present to a HH, '0' has to be entered by the user.</p></td></tr><tr><td>Submit</td><td>Button</td><td>-</td><td>On click of Submit button, the consumer master is created with the detail entered above. The new connection id is also generated as per the configuration.</td></tr></tbody></table>

Multiple connections (HH or household records) can be created using the same phone number.

* Phone numbers can be the same, but a new HH record cannot be created using the same old connection ID. The old connection ID should be different to create a new HH record.

A single HH record, cannot be registered in the system more than once. Trying to register the same record on the system again displays the error message “This connection already exists”.

### Additional Notes & Validation <a href="#additional-notes-and-validation" id="additional-notes-and-validation"></a>

* Clicking on the **Submit** button creates the consumer master and a new consumer ID is assigned to the master. The consumer ID generated is based on logic defined as - “WS-\<GP id>-<4 digit running seq No>”
* If the connection ID already exists, the system displays an error message.
* On first-time/new-load, all data entry fields and dropdowns are empty (since no records are prefilled except for the default fields).
* SMS is not sent to any user upon consumer (HH) creation.
* **Submit** is disabled until all mandatory fields are entered. Once all inputs are made, the button is enabled.
* Arrears demand:
  * **Metered** - The arrear demand for the period is created, where the From date is counted as the start of the Financial year and the To date as the period mentioned on the screen.
  * **Non-metered** - The arrear demand is created for the selected billing cycle.

### **Successful Actions** <a href="#successful-actions" id="successful-actions"></a>

1. Successful creation of consumer records displays the toast message “ Registration successful”.
2. Closing this toast message, using the close icon, refreshes the page and the user sees an empty consumer creation screen.

| **Consumer creation - non metered** | **Consumer creation - metered** |
| ----------------------------------- | ------------------------------- |
|                                     |                                 |

