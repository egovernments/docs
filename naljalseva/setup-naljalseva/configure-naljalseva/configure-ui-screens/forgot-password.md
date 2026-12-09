# Forgot Password

Users are redirected to this screen once they click on the Forgot Password link on the home screen.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F76huUsem679NEdPbxZ6a%252Fimage.png%3Falt%3Dmedia%26token%3Dd21c3057-3ce0-4aa2-8d33-57344fa385de\&width=300\&dpr=4\&quality=100\&sign=fcbe4442\&sv=1)

### **OTP Request** <a href="#otp-request" id="otp-request"></a>

This feature allows users to request OTP by entering a valid (registered) mobile number.

Follow the steps below to set a new password -

* Click on the Forgot Password link visible on the login screen
* Enter the registered mobile number

The remaining steps are explained in the [Reset Password ](https://mgramseva.digit.org/introducing-mgramseva/platform/technical-user-docs/tech-user-manual/forgot-password#reset-password)section.

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/ForgotPassword.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ForgotPassword/ForgotPassword.dart)

### **Field Validation** <a href="#field-validation" id="field-validation"></a>

| **Fields**     | **Validation** |
| -------------- | -------------- |
| Phone Number\* | `r'^[0-9]+$'`  |

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="221">End Point</th><th width="154">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>user-otp/v1/_send</code></td><td><code>POST</code></td><td>"otp": { "mobileNumber": {}, "tenantId": {}, "type": "passwordreset", "userType": "Employee" }</td></tr></tbody></table>

### **Stack**

2 → Language Selection Screen. + Login Screen + ForgotPassword

Pop → Login Screen Screen

Widgets utilised from the Library

<table><thead><tr><th width="194">Widgets</th><th width="364">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td>​<a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">​<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/TextFieldBuilder.dart at develop · egovernments/punjab-mgramseva</a>​</td><td>Text Field</td></tr><tr><td><code>Button</code></td><td>​<a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/Button.dart">​<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Button.dart at develop · egovernments/punjab-mgramseva</a>​</td><td>Button</td></tr></tbody></table>

## Reset Password <a href="#reset-password" id="reset-password"></a>

Users are redirected to this screen once they click on the Continue button on the Forgot Password screen.

**Link -** → {base url}/mgramseva/selectLanguage/login/forgotPassword/resetPassword

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FC4ODFpprdksNJFplQIeu%252Fimage.png%3Falt%3Dmedia%26token%3Dbe2b8618-daa1-4eff-b234-725654941094\&width=300\&dpr=4\&quality=100\&sign=2e2b5a6c\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Enter the OTP sent on the user’s 10-digit mobile number.
* Set the new password for logging into the application.
* Click on Change Password to apply new password credentials for the user.

### **Password Hint Card** <a href="#password-hint-card" id="password-hint-card"></a>

This feature helps to provide the users with a clear indication of what the password should contain. Acceptable passwords must contain -

* Minimum 6 digits
* At least one special character ( !#$%^&...)
* At least one letter
* At least one number

### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Resetpassword.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ResetPassword/Resetpassword.dart)

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

<table><thead><tr><th width="249">Fields</th><th>Validations</th></tr></thead><tbody><tr><td>Enter the OTP sent *</td><td><code>r'^[0-9]+$'</code> , 6 digit</td></tr><tr><td>Enter a New Password*</td><td><code>r'^(?=.*?[A-Za-z])(?=.*?[0-9])(?=.*?[#?!@$%^&#x26;*-]).{6,}$'</code></td></tr><tr><td>Confirm New Password</td><td>Match with New Password</td></tr></tbody></table>

### **API Details** <a href="#api-details-1" id="api-details-1"></a>

<table><thead><tr><th width="225">End Point</th><th width="170">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>user/password/nologin/_update</code></td><td><code>POST</code></td><td>"otpReference": {}, "userName": {}, "newPassword": {}, "tenantId": {}, "type": “Employee”</td></tr></tbody></table>

### **Stack**

1 → Language Selection Screen. + Login Screen + Forgot Password + Reset Password.

Pop → Forgot Password Screen.

Widgets utilised from the Library

<table><thead><tr><th width="168">Widgets</th><th width="388">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr><tr><td><code>PasswordHint</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/PasswordHint.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/PasswordHint.dart</a></td><td>Password Hint Card</td></tr></tbody></table>
