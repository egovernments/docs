# Search Connection

Users are redirected to this screen once they click on the Collect Payment card or the Update Consumer Details card or the Download Bills and Receipts card on the home screen. ​

**Link**

→ {base url}/mgramseva/home/householdSearch?Mode=collect

→ {base url}/mgramseva/home/consumersearchupdate?Mode=update

→ {base url}/mgramseva/home/householdReceiptsSearch?Mode=receipts

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F1qKhk0ir4OjUTMRDuq5x%252Fimage.png%3Falt%3Dmedia%26token%3D2716e51f-a43a-43ec-93a3-1f17743c2b3a\&width=300\&dpr=4\&quality=100\&sign=652b6457\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users can search the consumer/connection with their Mobile Number / Name / Old Connection ID / New Connection ID ( `Search with any one of these`)
* Click on Search to get the household details of the Consumer/Connection.

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/SearchConnection.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ConnectionResults/SearchConnection.dart)

### Field Validations <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="275">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Owner Mobile Number</td><td><code>r'^(?:[+0]9)?[0-9]{10}$'</code></td></tr><tr><td>Name of the Consumer</td><td><code>r'^[A-Za-z ]'</code></td></tr><tr><td>Old Connection ID</td><td><code>No Validation</code></td></tr><tr><td>New Connection ID</td><td><code>No Validation</code></td></tr></tbody></table>

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="244">End Point</th><th width="211">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>/ws-services/wc/_search</code></td><td><code>POST</code></td><td><p>tenantId: {}</p><p>oldConnectionNumber: {}</p><p>name: {}</p><p>connectionNumber: {}</p><p>mobileNumber: {}</p></td></tr></tbody></table>

### Stack <a href="#stack" id="stack"></a>

1 → Home Screen. + Search Connection Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th>Widgets</th><th width="303">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/TextFieldBuilder.dart at develop · egovernments/punjab-mgramseva</a></td><td>Text Field</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/BottonButtonBar.dart at develop · egovernments/punjab-mgramseva</a></td><td>Button</td></tr></tbody></table>
