# Change Password

Users are redirected to this screen once they click on the Change Password option in the sidebar app drawer.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FTzxD5VoBypuKAIp0kJ34%252Fimage.png%3Falt%3Dmedia%26token%3D68012628-2992-4af5-8d4a-234bd11b6e92\&width=300\&dpr=4\&quality=100\&sign=77df3c89\&sv=1)

**Link** → {base url}/mgramseva/home/changepassword

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Enter the Current Password
* Enter and Confirm a New Password to set the login credentials for the next time login
* Click the Change Password Button. The user login password is set to the new password.

### **Password Hint Card** <a href="#password-hint-card" id="password-hint-card"></a>

This feature helps match the user password to the requirements and checks if the password contains

* Minimum 6 digits
* At least one special character ( !#$%^&...)
* At least one letter
* At least one number

### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Changepassword.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ChangePassword/Changepassword.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="263">Fields</th><th>Validation</th></tr></thead><tbody><tr><td>Current Password*</td><td>No Validation</td></tr><tr><td>Set a New Password*</td><td><code>r'^(?=.*?[A-Za-z])(?=.*?[0-9])(?=.*?[#?!@$%^&#x26;*-]).{6,}$'</code></td></tr><tr><td>Confirm New Password*</td><td>Match with New Password</td></tr></tbody></table>

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="234">End Point</th><th width="147">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>user/password/_update</code></td><td><code>POST</code></td><td>"userName": {}, "existingPassword": {}, "newPassword": {}, "tenantId": {}, "type": {}</td></tr></tbody></table>

**Stack**

1 → Home Screen. + Change Password Screen

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th width="152">Widgets</th><th width="366">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>Button</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/Button.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/Button.dart</a></td><td>Button</td></tr></tbody></table>
