# Add Expense

Enables employees to add expenses - the process of onboarding the end-users. Add Expenses card is available on the home screen for defined user roles having the EXPENSE PROCESSING permission.

**Link** → {base url}/mgramseva/home/addExpense

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FzziPOWMrxnT5Jg7J8KpZ%252Fimage.png%3Falt%3Dmedia%26token%3D4419e2c0-0736-426c-9132-c71ade51189d\&width=300\&dpr=4\&quality=100\&sign=8111a186\&sv=1)

Clicking the Add Expense Record tile/card on the home screen navigates the user to the Add Expenses screen. The user enters the required details to add the expenses for the vendors.

If a user logs in for the first time then a walkthrough is populated following the same logic as in the home screen.

Clicking on the Submit button navigates the user to the Expenditure Added Successful acknowledgement screen.

### **Logic Implemented For Date Validation And File Attachments** <a href="#logic-implemented-for-date-validation-and-file-attachments" id="logic-implemented-for-date-validation-and-file-attachments"></a>

#### **File Attachments** <a href="#file-attachments" id="file-attachments"></a>

This feature allows the user to take a picture or choose a single file. The [Image Picker](https://pub.dev/packages/image_picker) plugin is used to implement this.

Whenever this application is used on mobile, it prompts the user with two options - Camera and File Picker. If the application is opened on desktop or laptop browsers, the camera option is not available. The user has to select an image from the folder.

The maximum supported file size is 5 MB.

#### **Date Validation** <a href="#date-validation" id="date-validation"></a>

For validating the form we use the Form widget. Once the user selects a bill date the Bill Pay option is enabled. Otherwise, the auto-validation process is enabled. Based on the bill date, the party selection date is enabled. If the user selects the party selection date first, the bill date can be selected only after entering the party date. Whenever the bill paid option is true, the paid date field is enabled and mandatory. The date selection range allows date input only after the bill date and before the current date.

### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files -

​[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/ExpenseDetails.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/AddExpense/ExpenseDetails.dart)​

[​<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/WalkThroughContainer.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/AddExpense/AddExpenseWalkThrough/WalkThroughContainer.dart)​

[​<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/expenseWalkThrough.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/AddExpense/AddExpenseWalkThrough/expenseWalkThrough.dart)​

<table><thead><tr><th width="246">Field</th><th>Validation</th></tr></thead><tbody><tr><td>Vendor Name*</td><td><code>[A-Za-z ]</code></td></tr><tr><td>Mobile Number*</td><td><code>[0-9] &#x26; is mandatory only if a new vendor is added</code></td></tr><tr><td>Type of Expense*</td><td>None</td></tr><tr><td>Amount*</td><td><code>[0-9]</code></td></tr><tr><td>Bill Date*</td><td>Before Current Date and after party Bill Date.</td></tr><tr><td>Party Bill Date</td><td><code>Should be before the Bill Date</code></td></tr><tr><td>Bill Paid</td><td>None</td></tr><tr><td>Paid Date</td><td>After Bill date and less than current Date.</td></tr><tr><td>Attach Documents</td><td>Option to upload a single document, Supported files - PDF, JPEG, PNG (maximum 5MB)</td></tr></tbody></table>

**Note:** All fields are validated on Submit apart from the Mobile number which gets validated on change.

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th>API</th><th width="330">Params</th><th>Description</th></tr></thead><tbody><tr><td><code>/egov-mdms-service/v1/_search</code></td><td><code>[{"moduleName": "Expense", "masterDetails": [{"name": "ExpenseType"},]}, {"moduleName": "BillingService", "masterDetails": [{"name": "BusinessService"}, {"name": "TaxHeadMaster"},]}]</code></td><td>To get the Expense Type for the Dropdown</td></tr><tr><td><code>egov.org.in/vendor/v1/_search</code></td><td><code>tenantId: {}</code></td><td>To get the list of vendors in the selected tenant for the suggestion text box - Vendor Name</td></tr></tbody></table>

### **Stack**

1 → Home Screen. + Add Expense Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th>Widgets</th><th width="383">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart"><strong>https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</strong></a></td><td>Text Field</td></tr><tr><td><code>AutoCompleteView</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/auto_complete.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/auto_complete.dart</a></td><td>Suggestion Text Field</td></tr><tr><td><ul><li><code>SelectFieldBuilder</code></li></ul><p><strong>(Primary File)</strong></p><ul><li><code>SearchSelectFieldBuilder</code></li></ul><p><strong>(Secondary File)</strong></p></td><td><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart</a></p><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart</a></p></td><td>Searchable Drop down</td></tr><tr><td><code>DatePickerFieldBulder</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/DatePickerFieldBuilder.dart</a></td><td>Date Picker</td></tr><tr><td><code>CommonSuccessPage</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/CommonSuccessPage.dart</a></td><td>Success Screen</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr></tbody></table>

