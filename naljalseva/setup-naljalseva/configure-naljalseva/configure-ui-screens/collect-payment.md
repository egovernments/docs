# Collect Payment

The Revenue Collector uses the Collect Payment screen to collect payment against the demand generated for metered and non-metered connections or any arrears.

Collect Payment card is available on the home screen to the user role having the `COLLECTION_OPERATOR` permission.

**Link** → {base url}/mgramseva/household/details/collectPayment

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FF4cofSXOVEAwhHvd3VdC%252Fimage.png%3Falt%3Dmedia%26token%3D77e836ce-3316-46ad-bdc3-d8d1c4c10aaa\&width=300\&dpr=4\&quality=100\&sign=158de123\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users can pay the total due amount that is set by default.
* Or, users can also pay an advance amount or partial amount by changing the value in the payment amount field to a higher or lower value. If a partial amount is to be paid, then users need to provide a lower amount than the total due amount. If the advance amount is to be paid, users need to provide a higher amount than the total due amount.
* Clicking on Collect Payment opens a confirmation popup to confirm if the amount entered is correct.
* Clicking on Confirm navigates the user to the Payment Success screen. The user can download the receipt or share the receipt for the collected amount.
* Users can also print mini receipts with the help of Bluetooth thermal printers by selecting the [Print mini receipt](https://mgramseva.digit.org/introducing-mgramseva/platform/technical-user-docs/tech-user-manual/bluetooth-thermal-printer-integration) option.

### **Logic Implemented For Advance** <a href="#logic-implemented-for-advance" id="logic-implemented-for-advance"></a>

`billing-service/demand/_search` API is used to calculate the advance amount for the current bill. The advance amount is fetched from the logic - if `taxHeadMasterCode` is `'WS_ADVANCE_CARRYFORWARD'.` This has two properties - collection amount and tax amount. The tax amount is the advance amount that is added to the system and the collection amount is the amount utilised from the total advance amount. We can get the current advance from the `taxAmount - collectionAmount.`

### **Logic Implemented For Time Penalty** <a href="#logic-implemented-for-time-penalty" id="logic-implemented-for-time-penalty"></a>

`ws-calculator/waterCalculator/_getPenaltyDetails` API is used to calculate the Time Penalty amount. The time penalty amount is fetched from the logic - if `taxHeadMasterCode` is`'WS_TIME_PENALTY'.` The time penalty amount is retrieved from the tax amount property of the latest demand.

The due date is calculated by adding the `billexpirtyDate` days to the demand generation date.

If the due date is crossed, `billing-service/demand/_search` API gives the Time Penalty applied.

### **Logic Implemented For First Demand Penalty** <a href="#logic-implemented-for-first-demand-penalty" id="logic-implemented-for-first-demand-penalty"></a>

`billing-service/demand/_search` API gives the Normal Penalty. The Penalty placeholder in the bill details is visible if it is the first demand and has the `taxHeadMasterCode` as `10201.`

### **Logic Implemented For Arrears Breakup** <a href="#logic-implemented-for-arrears-breakup" id="logic-implemented-for-arrears-breakup"></a>

The arrears are broken into 'BL\_(TaxHeadCode)' fetched from Bill Details-->Bill Account Details --> Tax Head Code. The amount of particular arrears is similar to the Bill Details--> Amount from the Fetch Bill API.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FUuTLLP0zPU5PhhKx3EYa%252Fimage.png%3Falt%3Dmedia%26token%3Df938486d-73d7-4cce-bf0e-504dde3007bc\&width=300\&dpr=4\&quality=100\&sign=838115a6\&sv=1)

(For instance, `if there are two bills with tax head codes is 10101 and 10102, then arrears break up is represented as BL_10101(Water Charges) with the corresponding amount and BL_10102(Water Charges-Arrears) with the corresponding amount`).

**Note:**

* The “Penalty” details displayed under the “Bill Details“ section is displayed only if the config flag “Penalty enabled” is set as true. If it is set as false, then the penalty details is not displayed.
* The “Advance” details displayed under the “Bill Details“ section is displayed only if the config flag “Advance enabled” is set as true. If it is set as false, then the advance details is not displayed.

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files: [https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/screeens/common/collect\_payment.dart](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/screeens/common/collect_payment.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

| Fields                                           | Validations                  |
| ------------------------------------------------ | ---------------------------- |
| Partial Amount (`If Partial Amount is selected`) | `r'^[0-9]+$' , Can not be 0` |
| Payment Method                                   | **Defaulted to Cash**        |

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="190">API End Point</th><th>Input Params (Modules)</th><th>Description</th></tr></thead><tbody><tr><td>egov-mdms-service/v1/_search</td><td>[{"moduleName":"BillingService","masterDetails":[{"name":"BusinessService","filter":"[?(@.code=='WS')]"}]}]</td><td>To get the billGeneiURL, Calculation of Water services and collectionModesNotAllowed</td></tr><tr><td>billing-service/bill/v2/_fetchbill</td><td><p>consumerCode : {}</p><p>businessService : WS</p><p>tenantId : {}</p></td><td>To fetch the bills of the connection/Consumer</td></tr><tr><td>billing-service/demand/_search</td><td>consumerCode, businessService, tenantId</td><td>To Fetch Demand Details</td></tr><tr><td>ws-calculator/waterCalculator/_getPenaltyDetails</td><td><p>{ "tenantId": "", "consumerCodes": "", "isGetPenaltyEstimate": "true"},</p><p>{</p><p>"GetBillCriteria":</p><p>{"tenantId": "", "isGetPenaltyEstimate": true, "consumerCodes": [""] }</p><p>}</p></td><td>To get the Time Penalty Amount</td></tr></tbody></table>

### **Stack**

1 → Home Screen. + Search Connection Screen + Household Results + Household Details Screen + Collect Payment Screen

Pop → Household Details Screen

Widgets utilised from the Library

<table><thead><tr><th width="154">Widgets</th><th width="330">File Path</th><th>Description</th></tr></thead><tbody><tr><td>BuildTextField</td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td>BottomButtonBar</td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr><tr><td>RadioButtonField</td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart">https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart</a></td><td>Radio Buttons for options</td></tr><tr><td>ConfirmationPopUp</td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/ConfirmationPopUp.dart">https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/ConfirmationPopUp.dart</a></td><td>Dialog box to confirm and proceed to next step</td></tr><tr><td>CustomDetailsCard</td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/CustomDetails.dart">https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/CustomDetails.dart</a></td><td>Secondary theme color Card to display Details Eg. Penalty Card</td></tr></tbody></table>

