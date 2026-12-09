# Update Consumer

This screen enables employees to update consumer details.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FsnpJzWUwT5U2F8mAnvGW%252Fimage.png%3Falt%3Dmedia%26token%3D18afda58-34bf-4265-aecb-f098cadf2565\&width=300\&dpr=4\&quality=100\&sign=3cc6db8b\&sv=1)

Users are redirected to this screen/page when they click on the Update Consumer Details card.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FxIlNsiKAqsTQJfh1eZXM%252Fimage.png%3Falt%3Dmedia%26token%3Dc971f164-4b7f-4c70-8211-345a7442b312\&width=300\&dpr=4\&quality=100\&sign=1217ca7a\&sv=1)

**Link**

→ {base url}/mgramseva/home/consumersearchupdate?Mode=update

→ {base url}/mgramseva/home/consumersearchresult

It redirects to [Search Connection](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1925316787) Page in `update` mode where users enter specific consumer details to search for consumers. The search result screen has the Edit Consumer button. Clicking on this button navigates the users to the Update Consumer screen.

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

| Fields                 | Validations    |
| ---------------------- | -------------- |
| consumer Name\*        | `[A-Za-z ]`    |
| Gender\*               | None           |
| Spouse/Parent’s Name\* | `[A-Za-z ]`    |
| Phone Number\*         | `[0-9]`        |
| Old Connection No      | None           |
| Category               | None           |
| Sub Category           | None           |
| Door Number            | None           |
| Street Name/Number     | None           |
| Gram Panchayat Name\*  | None- Disabled |
| Propert Type\*         | None           |
| Service Type\*         | None           |
| Meter Id               | `[a-zA-Z0-9]`  |
| Meter Reading          | `[0-9]`        |
| Billing Cycle          | None           |
| Arrears                | `[0-9.]`       |
| Advance                | `[0-9.]`       |
| Penalty                | `[0-9.]`       |

**Note**: All fields are validated on Submit apart from the phone number which gets validated on change.

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th>API</th><th width="402">Params</th><th>Description</th></tr></thead><tbody><tr><td><code>/egov-mdms-service/v1/_search</code></td><td><code>[{"moduleName":"ws-services-masters","masterDetails":[{"name":"connectionType"}]},{"moduleName":"PropertyTax","masterDetails":[{"name":"PropertyType"}]},{"moduleName":"BillingService","masterDetails":[{"name":"TaxPeriod","filter":"[?(@.service=='WS' &#x26;&#x26; @.fromDate &#x3C;= 1631989800000 &#x26;&#x26; @.toDate >= 1631989800000)]</code></td><td>To get the Property Type and service Type and billing cycle values for the Dropdown</td></tr><tr><td><code>egov-location/location/v11/boundarys/_search?</code></td><td><code>hierarchyTypeCode=REVENUE&#x26;boundaryType=Locality&#x26;tenantId={tenantID}</code></td><td>To get the values for Locality Dropdown</td></tr><tr><td><code>billing-service/demand/_search</code></td><td><code>consumerCode</code>, <code>businessService</code>, <code>tenantId</code></td><td>To Fetch Demand Details</td></tr><tr><td><code>property-services/property/_search</code></td><td><code>propertyIds</code>, <code>tenantId</code></td><td>To Fetch Property Type</td></tr><tr><td><code>ws-services/wc/_search</code></td><td><code>connectionNumber</code>, <code>tenantId</code></td><td>On Demand this API is Made</td></tr></tbody></table>

Components utilised from **Widgets Library**

| Components File Links                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [TextField Builder](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart)                 |
| [RadioButtonField Builder](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart)   |
| [SearchSelectField Builder](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart) |
| [DatePicker Builder](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart)          |
