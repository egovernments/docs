# Edit Profile

Users are navigated to the Edit Profile screen once they click on the option on the sidebar app drawer.

**Link -** → {base url}/mgramseva/home/editProfile

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F7wfkAQvWKXlDYaIrYFUS%252Fimage.png%3Falt%3Dmedia%26token%3Da1e4d75c-424a-41d6-8da1-cf58e0e6d49b\&width=300\&dpr=4\&quality=100\&sign=ec9bb677\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* User can change their profile name, gender and email on this screen
* Click on the Save button triggers a Details Saved Successfully message on the screen and saves the changes to the profile.

### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/EditProfile.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Profile/EditProfile.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="155">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Name</td><td><code>r'^[a-zA-Z ]+$'</code></td></tr><tr><td>Email ID</td><td><code>r'^$|^(([^&#x3C;>()[\]\\.,;:\s@\"]+(\.[^&#x3C;>()[\]\\.,;:\s@\"]+)*)|(\".+\"))@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\])|(([a-zA-Z\-0-9]+\.)+[a-zA-Z]{2,}))$'</code></td></tr></tbody></table>

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="126">End Point</th><th width="151">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>/user/profile/_update</code></td><td><code>POST</code></td><td>"user": { "id": {}, "userName": {}, "salutation": null, "name": {}, "gender": {}, "mobileNumber": "9191919146", "emailId": {}, "altContactNumber": null, "pan": null, "aadhaarNumber": null, "permanentAddress": null, "permanentCity": null, "permanentPinCode": null, "correspondenceAddress": null, "correspondenceCity": null, "correspondencePinCode": null, "active": true, "locale": null, "type": "EMPLOYEE", "accountLocked": false, "accountLockedDate": 0, "fatherOrHusbandName": null, "relationship": null, "signature": null, "bloodGroup": null, "photo": null, "identificationMark": null, "createdBy": {}, "lastModifiedBy": {}, "tenantId": {}, "roles": [ {} ], }</td></tr></tbody></table>

**Stack**

1 → Home Screen. + Edit Profile Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th width="151">Widgets</th><th width="414">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr><tr><td><code>RadioButtonField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/RadioButtonFieldBuilder.dart</a></td><td>Radio Buttons for options</td></tr></tbody></table>

