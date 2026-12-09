# Modify Expenses

Enables employees to modify/edit the expenses based on the status of the payment.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FFHVW0dAUfJj57hVNKbEC%252Fimage.png%3Falt%3Dmedia%26token%3D70b5ddee-d34d-4def-a6d3-7896f939a433\&width=300\&dpr=4\&quality=100\&sign=65cc893b\&sv=1)

**Link** → {base url}/mgramseva/home/searchExpense/result/updateExpense

Update Expenses card is visible on the home screen for defined user roles that have EXPENSE PROCESSING permission. Clicking on the Update Expenditure card in the expense search results screen navigates the user to the Edit Expense Bills screen.

Users can edit the previously populated expense details for the vendors.

Clicking on the Submit button navigates the users to the Modified Expenditure Success screen.

### **Logic Implemented For Paid Or Unpaid Bills** <a href="#logic-implemented-for-paid-or-unpaid-bills" id="logic-implemented-for-paid-or-unpaid-bills"></a>

**Use Case 1:** When the status is “Unpaid”

Allows modification of all the details except the Bill ID. Users can Mark the Bill as “Cancelled” by checking on the option.

**Use Case 2:** When the status is “Paid”

Cannot modify any details. But the users can Mark the Bill as “Cancelled” by checking the option.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FhroIFfyAhgp66RfJaJxQ%252Fimage.png%3Falt%3Dmedia%26token%3Def4b2ca9-dbb6-4db4-a9c6-0c8a5a52d4be\&width=300\&dpr=4\&quality=100\&sign=e5b771cd\&sv=1)

### File Path <a href="#file-path" id="file-path"></a>

Primary Files -

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/ExpenseDetails.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/AddExpense/ExpenseDetails.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="274">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Vendor Name*</td><td><code>[A-Za-z ]</code></td></tr><tr><td>Mobile Number*</td><td><code>[0-9] &#x26; is mandatory only if a new vendor is added</code></td></tr><tr><td>Type of Expense*</td><td>None</td></tr><tr><td>Amount*</td><td><code>[0-9]</code></td></tr><tr><td>Bill Date*</td><td>Before Current Date and after party Bill Date</td></tr><tr><td>Party Bill Date</td><td><code>Should be before the Bill Date</code></td></tr><tr><td>Bill Paid</td><td>None</td></tr><tr><td>Paid Date</td><td>After Bill date and less than current Date</td></tr><tr><td>Attach Documents</td><td>Option to upload a single document, Supported files - PDF, JPEG, PNG (maximum 5MB)</td></tr><tr><td>Mark this Bill as Cancelled</td><td>None</td></tr></tbody></table>

### **API Details** <a href="#api-details" id="api-details"></a>

| API                             | Params                                                                                                                                                                                   | Description                                                                                 |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `/egov-mdms-service/v1/_search` | `[{"moduleName": "Expense", "masterDetails": [{"name": "ExpenseType"},]}, {"moduleName": "BillingService", "masterDetails": [{"name": "BusinessService"}, {"name": "TaxHeadMaster"},]}]` | To get the Expense Type for the Dropdown                                                    |
| `egov.org.in/vendor/v1/_search` | `tenantId: {}`                                                                                                                                                                           | To get the list of vendors in the selected tenant for the suggestion text box - Vendor Name |

### **Stack**

1 → Home Screen. + Search Expense Screen + Expense Results Screen + Edit Expense Bills Screen

Pop → Expense Results Screen

Widgets utilised from the Library

<table><thead><tr><th>Widgets</th><th width="439">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart"><strong>https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</strong></a></td><td>Text Field</td></tr><tr><td><code>AutoCompleteView</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/auto_complete.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/auto_complete.dart</a></td><td>Suggestion Text Field</td></tr><tr><td><ul><li><code>SelectFieldBuilder</code></li></ul><p><strong>(Primary File)</strong></p><ul><li><code>SearchSelectFieldBuilder</code></li></ul><p><strong>(Secondary File)</strong></p></td><td><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart</a></p><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart</a></p></td><td>Searchable Drop down</td></tr><tr><td><code>DatePickerFieldBulder</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart</a></td><td>Date Picker</td></tr><tr><td><code>CommonSuccessPage</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart</a></td><td>Success Screen</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr></tbody></table>

