# Search Expense Bills

Users are redirected to this screen by selecting the Update Expense card on the home screen.

Update Expenses card is available on the home screen for defined roles that have EXPENSE PROCESSING permission.

**Link** → {base url}/mgramseva/home/searchExpense

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FXZgAMGPDLPTlTyt4XRI9%252Fimage.png%3Falt%3Dmedia%26token%3D3e868e79-03bd-4ce3-ac71-ffb08213c55e\&width=300\&dpr=4\&quality=100\&sign=6f7f8fe3\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users can search the expense bills with the Vendor Name / Type of Expense / Bill ID ( `Search with any one of these criteria` )
* Click on Search navigates the user to the expense results screen which lists the expenditure bills matching the search criteria.

### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files:

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/search\_expense.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/expense/search_expense.dart)

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/expense\_results.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/expense/expense_results.dart)

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F57oSlXKgErIWLK3hGMmZ%252Fimage.png%3Falt%3Dmedia%26token%3D6552d246-bb66-4515-9a00-90c755c7cca0\&width=300\&dpr=4\&quality=100\&sign=6457d486\&sv=1)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="277">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Owner Mobile Number</td><td><code>r'^(?:[+0]9)?[0-9]{10}$'</code></td></tr><tr><td>Name of the Consumer</td><td><code>r'^[A-Za-z ]'</code></td></tr><tr><td>Old Connection ID</td><td><code>No Validation</code></td></tr><tr><td>New Connection ID</td><td><code>No Validation</code></td></tr></tbody></table>

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="162">API</th><th width="389">Params</th><th>Description</th></tr></thead><tbody><tr><td><code>/egov-mdms-service/v1/_search</code></td><td><code>[{"moduleName": "Expense", "masterDetails": [{"name": "ExpenseType"},]}, {"moduleName": "BillingService", "masterDetails": [{"name": "BusinessService"}, {"name": "TaxHeadMaster"},]}]</code></td><td>To get the Expense Type for the Dropdown</td></tr></tbody></table>

### **Stack**

1 → Home Screen. + Search Expense Bills Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th>Widgets</th><th width="367">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><ul><li><code>SelectFieldBuilder</code></li></ul><p><strong>(Primary File)</strong></p><ul><li><code>SearchSelectFieldBuilder</code></li></ul><p><strong>(Secondary File)</strong></p></td><td><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SelectFieldBuilder.dart</a></p><p><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/SearchSelectFieldBuilder.dart</a></p></td><td>Searchable Drop down</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart"><strong>https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</strong></a></td><td>Button</td></tr></tbody></table>

