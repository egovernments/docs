# Create Consumer

Enables employees to create new Consumers or Connections - The process of onboarding the end-users.

**Link**

→ {base url}/mgramseva/home/consumercreate

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FFJizdnoYPpg7uhmzrS0F%252Fimage.png%3Falt%3Dmedia%26token%3D4ef17529-9972-4fa4-b091-28b3e5230da5\&width=300\&dpr=4\&quality=100\&sign=fdab39e6\&sv=1)

The Create Consumer card is available on the home screen as per the defined user role.

Click on the Consumer Create card navigates the user to the consumer creation screen.

Users enter the required details for the creation of a consumer.

If a user logs in for the first time then a walkthrough is populated following the same logic as in the home screen.

### File Path <a href="#file-path" id="file-path"></a>

Primary Files -

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/WalkFlowContainer.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ConsumerDetails/ConsumerDetailsWalkThrough/WalkFlowContainer.dart)

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/walkthrough.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ConsumerDetails/ConsumerDetailsWalkThrough/walkthrough.dart)

<table><thead><tr><th width="395">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>consumer Name*</td><td><code>[A-Za-z ]</code></td></tr><tr><td>Gender*</td><td>None</td></tr><tr><td>Spouse/Parent’s Name*</td><td><code>[A-Za-z ]</code></td></tr><tr><td>Phone Number*</td><td><code>[0-9]</code></td></tr><tr><td>Old Connection No</td><td>None</td></tr><tr><td>Category</td><td>None</td></tr><tr><td>Sub Category</td><td>None</td></tr><tr><td>Door Number</td><td>None</td></tr><tr><td>Street Name/Number</td><td>None</td></tr><tr><td>Gram Panchayat Name*</td><td>None- Disabled</td></tr><tr><td>Propert Type*</td><td>None</td></tr><tr><td>Service Type*</td><td>None</td></tr><tr><td>Meter Id</td><td><code>[a-zA-Z0-9]</code></td></tr><tr><td>Meter Reading</td><td><code>[0-9]</code></td></tr><tr><td>Billing Cycle</td><td>None</td></tr><tr><td>Arrears</td><td><code>[0-9.]</code></td></tr><tr><td>Advance</td><td><code>[0-9.]</code></td></tr><tr><td>Penalty</td><td><code>[0-9.]</code></td></tr></tbody></table>

**Note**: All fields are validated on Submit except the Phone number which gets validated on change.

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="141">API</th><th width="386">Params</th><th>Description</th></tr></thead><tbody><tr><td><code>/egov-mdms-service/v1/_search</code></td><td><code>[{"moduleName":"ws-services-masters","masterDetails":[{"name":"connectionType"}]},{"moduleName":"PropertyTax","masterDetails":[{"name":"PropertyType"}]},{"moduleName":"BillingService","masterDetails":[{"name":"TaxPeriod","filter":"[?(@.service=='WS' &#x26;&#x26; @.fromDate &#x3C;= 1631989800000 &#x26;&#x26; @.toDate >= 1631989800000)]</code></td><td>To get the Property Type and service Type and billing cycle values for the Dropdown</td></tr><tr><td><code>egov-location/location/v11/boundarys/_search?</code></td><td><code>hierarchyTypeCode=REVENUE&#x26;boundaryType=Locality&#x26;tenantId={tenantID}</code></td><td>To get the values for Locality DropDow</td></tr></tbody></table>

### Process Details <a href="#process-details" id="process-details"></a>

Consumer creation involves 2 sequential processes

1. Property Creation
2. Water connection Creation

After creating a property, the Property ID is linked to the WaterConnection Request JSON.

Water connection creation is of two types:

A metered connection that requires Meter ID and meter installation Date/ Last Meter Reading Date and an optional field to capture meter readin&#x67;**.**

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FcxEXUEkz5GEdozAxB6Es%252Fimage.png%3Falt%3Dmedia%26token%3Df7563cc3-aefe-425a-835f-6ebcc19e8118\&width=300\&dpr=4\&quality=100\&sign=9bcd40c\&sv=1)

Non-Metered Connection which requires the last billing cycle as mandatory params captured in the field as shown below.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FMEg64ZH3tbUzQmGmprGJ%252Fimage.png%3Falt%3Dmedia%26token%3Dd8245bbf-005c-42dd-b0be-0ac953b6f382\&width=300\&dpr=4\&quality=100\&sign=e97af26b\&sv=1)

Users can switch between connection types by selecting a desired value from the **Service Type** DropDown.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252Fry1ejTWpjtSh1NvIN9bB%252Fimage.png%3Falt%3Dmedia%26token%3D18b7a616-7cb7-4e63-9e15-70b65a5272c1\&width=300\&dpr=4\&quality=100\&sign=ad10a0c1\&sv=1)

### **Advance and Penalty**

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F0LXz3sI9b7FdFf5kUVcm%252Fimage.png%3Falt%3Dmedia%26token%3D58c8e55d-8385-4534-9f88-f076885db43f\&width=300\&dpr=4\&quality=100\&sign=ddd9ad0e\&sv=1)

* For consumers, users can give either Advance or Arrears along with a Penalty by selecting the respective option using the radio buttons. If a user selects Advance, the field is shown or else Arrears and Penalty will be shown where the user can enter the required amount.
* The radio button “Advance” will be displayed only if the config flag “Advance enabled” is activated in the MDMS billing service.
* The “Penalty” field (displayed along with arrears) on selecting the Arrears radio button, will be displayed only if the config flag “Penalty enabled” is activated in the MDMS billing service. The user will be able to see the arrears field and can enter the arrears amount.

#### **Logic Implemented For Advance** <a href="#logic-implemented-for-advance" id="logic-implemented-for-advance"></a>

billing-service/demand/\_search API is used for calculating the advance amount for the current bill. We can get the advance amount if taxHeadMasterCode contains 'WS\_ADVANCE\_CARRYFORWARD'. Here we have two properties - collection amount and tax amount. The tax amount is the advance amount that is added to the system and the collection amount is how much we utilised from the total advance amount. We can get the current advance from the `taxAmount - collectionAmount`

#### **Logic Implemented For Time Penalty** <a href="#logic-implemented-for-time-penalty" id="logic-implemented-for-time-penalty"></a>

billing-service/demand/\_search API is used to calculate the Penalty amount. We can get the penalty amount if taxHeadMasterCode contains 'WS\_TIME\_ADHOC\_PENALTY'. We get the penalty amount from the tax amount property.

The due date is calculated by adding the billexpirtyDate days with the demand generation date.

#### **Logic Implemented For First Demand Penalty** <a href="#logic-implemented-for-first-demand-penalty" id="logic-implemented-for-first-demand-penalty"></a>

If it is the first demand and it has the taxHeadMasterCode 10201, we show the Penalty placeholder in the bill details.

<table><thead><tr><th width="216">API</th><th>Description</th></tr></thead><tbody><tr><td><code>property-services/property/_create</code></td><td><p>Property Creation Request JSON</p><p>defined in<a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/connection/property.dart"> <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/property.dart at develop · egovernments/punjab-mgramseva</a></p></td></tr><tr><td><code>ws-services/wc/_create</code></td><td>Water Connection Request JSON defined in<a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/connection/water_connection.dart"> <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/water_connection.dart at develop · egovernments/punjab-mgramseva</a></td></tr></tbody></table>

### **Role Access Mapping** <a href="#role-access-mapping" id="role-access-mapping"></a>

```
    case Routes.CONSUMER_CREATE:
        return ['GP_ADMIN', 'SUPERUSER'];
```

### **File Path** <a href="#files-path" id="files-path"></a>

**Model** →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/property.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/connection/property.dart)

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/water\_connection.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/connection/water_connection.dart)

**View** →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/ConsumerDetails.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ConsumerDetails/ConsumerDetails.dart)

**Controller** →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/consumer\_details\_repo.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/repository/consumer_details_repo.dart)

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/consumer\_details\_provider.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/providers/consumer_details_provider.dart)

Components utilised from the **Widgets Library**

<table><thead><tr><th width="695">Components File Links</th></tr></thead><tbody><tr><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">TextField Builder</a></td></tr><tr><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart">RadioButtonField Builder</a></td></tr><tr><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">SearchSelectField Builder</a></td></tr><tr><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart">DatePicker Builder</a></td></tr></tbody></table>

