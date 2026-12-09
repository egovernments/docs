# Generate Bill

This page provides the UI screen technical details for the following features -

* [Manual bulk generation of demand for non-metered connections](https://mgramseva.digit.org/introducing-mgramseva/platform/technical-user-docs/tech-user-manual/generate-bill#manual-bulk-demand-generation)
* [Bill generation for metered connections](https://mgramseva.digit.org/introducing-mgramseva/platform/technical-user-docs/tech-user-manual/generate-bill#bill-generation-metered)

## Manual Bulk Demand Generation <a href="#manual-bulk-demand-generation" id="manual-bulk-demand-generation"></a>

Users are redirected to this screen once they click on the Generate Demand card on the home screen.

* This is used in cases when the scheduler is not running (due to technical errors) and the GP wants to run it manually.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FCMN2IogP68M5sZf5z2wZ%252Fimage.png%3Falt%3Dmedia%26token%3D30cab4a9-4582-4b9d-84d3-9905178c7db6\&width=300\&dpr=4\&quality=100\&sign=7dfb09d4\&sv=1)

**Link** → {base url}/mgramseva/home/billmanualgenerate

**Default Values Set**

* The service category displays water charges by default
* The service type displays a non-metered connection by default

#### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Set the billing year from the drop-down which contains the list of financial years.
* Set the Billing cycle which contains billing cycles for the selected financial year.
* On clicking the Generate Demand Button, Bulk Demand is generated and the user is navigated to the success screen.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FMKQJjYFm4uvmN16ZCHsV%252Fimage.png%3Falt%3Dmedia%26token%3Dd98630c2-dee1-4b74-a08d-f3a6a5e6de2a\&width=300\&dpr=4\&quality=100\&sign=199aba2\&sv=1)

#### **Logic Implemented For Billing Cycles** <a href="#logic-implemented-for-billing-cycles" id="logic-implemented-for-billing-cycles"></a>

* The Billing Cycle drop-down shows a list of months starting from the selected financial year **from Date** month till the current date month.
* On selection of the desired month, the billing period value is set from the selected month’s first date to the selected month’s last date. (Eg. Selected Billing Cycle: June 2021, so Billing period: 01/07/2021 - 30/07/2021)

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/GenerateBill.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/GenerateBill/GenerateBill.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

| Fields          | Validations   |
| --------------- | ------------- |
| Billing Year\*  | `isMandatory` |
| Billing Cycle\* | `isMandatory` |

| API End Point                  | Input Params (Module)                                                                                    | Description                                                                                                                                                                                                                                                                                       |
| ------------------------------ | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `egov-mdms-service/v1/_search` | <p><code>ws-services-masters</code></p><p><code>PropertyTax</code></p><p><code>BillingService</code></p> | <p>To Fetch the Details of</p><ul><li><code>connectionType</code> from <code>ws-services-masters</code></li><li><code>TaxPeriod</code> from <code>BillingService</code> where <code>service=='WS' &#x26;&#x26; @.fromDate &#x3C;= $datestamp &#x26;&#x26; @.toDate >= $datestamp</code></li></ul> |

### **API Details** <a href="#api-details" id="api-details"></a>

| End Point                                   | Request Method | Request Info                        |
| ------------------------------------------- | -------------- | ----------------------------------- |
| `/ws-calculator/waterCalculator/_bulkDeman` | `POST`         | "tenantId": {}, "billingPeriod": {} |

### **Stack**

1 → Home Screen. + Generate Bulk Demand Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th width="157">Widgets</th><th width="387">File Path</th><th>Description</th></tr></thead><tbody><tr><td><ul><li><code>SelectFieldBuilder</code></li></ul><p><strong>(Primary File)</strong></p><ul><li><code>SearchSelectFieldBuilder</code></li></ul><p><strong>(Secondary File)</strong></p></td><td><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart</a></p><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart</a></p></td><td>Searchable Dropdown</td></tr><tr><td><code>CommonSuccessPage</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart</a></td><td>Success Screen</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr></tbody></table>

## Bill Generation - Metered <a href="#bill-generation-metered" id="bill-generation-metered"></a>

Users are redirected to the Generate New Bill screen once they click on the Generate New Bill option in the household detail screen.

**Link**

→ {base url}/mgramseva/home/householddetails/billgenerate

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F3VBeUEwLrPCIprjyaeys%252Fimage.png%3Falt%3Dmedia%26token%3D160ab619-f355-41e3-8119-6259432416a4\&width=300\&dpr=4\&quality=100\&sign=8ca5a647\&sv=1)

**Default Values Set**

* The service category defaults to water charges
* The service type defaults to a metered connection
* The property type defaults to the selected property type of the consumer

#### **User Interaction On Screen** <a href="#user-interaction-on-screen-1" id="user-interaction-on-screen-1"></a>

* Previous Meter Reading: Takes input from the user only for a first-time bill generation and if the Previous meter reading is null, else it's defaulted if the meter reading is present.
* New Meter Reading: Takes input from the user
* Meter Reading Date: Defaulted to today’s date, the User can change it to the desired date.

### **User Interaction On Bill Generation Success Screen** <a href="#user-interaction-on-bill-generation-success-screen" id="user-interaction-on-bill-generation-success-screen"></a>

* Users have the option of downloading the bill or sharing it via WhatsApp
* On click of the Collect Payment button, the user is navigated to the Payment Screen

### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/GenerateBill.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/GenerateBill/GenerateBill.dart)

### **Field Validations** <a href="#field-validations-1" id="field-validations-1"></a>

<table><thead><tr><th width="222">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Previous Meter Reading*</td><td><ul><li><code>r'^[0-9]+$'</code></li><li><code>5 - digit reading</code></li><li><code>if Meter Reading &#x3C; 5 digit, prepend zeroes</code></li></ul></td></tr><tr><td>New Meter Reading*</td><td><ul><li><code>r'^[0-9]+$'</code></li><li><code>5 - digit reading</code></li><li><code>if Meter Reading &#x3C; 5 digit, prepend zeroes</code></li></ul></td></tr><tr><td>Meter Reading Date*</td><td><ul><li><code>Shows dates till today's date</code></li></ul></td></tr></tbody></table>

<table><thead><tr><th width="178">API End Point</th><th width="217">Input Params (Modules)</th><th>Description</th></tr></thead><tbody><tr><td><code>egov-mdms-service/v1/_search</code></td><td><p><code>ws-services-masters</code></p><p><code>PropertyTax</code></p><p><code>BillingService</code></p></td><td><p>To Fetch the Details of</p><ul><li><code>connectionType</code> from <code>ws-services-masters</code></li><li><code>PropertyType</code> from <code>PropertyTax</code></li><li><code>TaxHeadMaster</code> from <code>BillingService</code> where <code>service=='WS'</code></li></ul></td></tr></tbody></table>

### **API Details** <a href="#api-details-1" id="api-details-1"></a>

<table><thead><tr><th width="195">End Point</th><th width="163">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>/ws-calculator/meterConnection/_create</code></td><td><code>POST</code></td><td><p>"meterReadings": { "currentReading": {}, "currentReadingDate": {}, "billingPeriod": {}, "meterStatus": "Working", "connectionNo": {}, "lastReading": {}, "lastReadingDate": {}, "generateDemand": true, "tenantId": {}</p><p>}</p></td></tr></tbody></table>

### **Stack**

1 → Home Screen + Household Details Screen + Generate Bill Metered

Pop → Household Details Screen

Widgets utilised from the Library

<table><thead><tr><th width="148">Widgets</th><th width="380">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>MeterReading</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/GenerateBill/widgets/MeterReading.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/GenerateBill/widgets/MeterReading.dart</a></td><td>Meter Reading 5 digit boxes field</td></tr><tr><td><ul><li><code>SelectFieldBuilder</code></li></ul><p><strong>(Primary File)</strong></p><ul><li><code>SearchSelectFieldBuilder</code></li></ul><p><strong>(Secondary File)</strong></p></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart</a> <a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart</a></td><td>Searchable Drop down</td></tr><tr><td><code>DatePickerFieldBulder</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart</a></td><td>Date Picker</td></tr><tr><td><code>CommonSuccessPage</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart</a></td><td>Success Screen</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr></tbody></table>
