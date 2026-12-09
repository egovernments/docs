# Update Password

Users are redirected to the Update Password screen once they log in successfully the first time.

**Link:** → {base url}/mgramseva/selectLanguage/login/`updatepassword`

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FjoBiUPLgqKMOBAgDpFkt%252Fimage.png%3Falt%3Dmedia%26token%3D3b4b9487-6710-41c3-818e-382f98fba114\&width=300\&dpr=4\&quality=100\&sign=b5e275fd\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Enter the OTP sent on the user’s 10-digit mobile number.
* Set the new password for logging into the application.
* Click on Change Password to apply new password credentials for the user.
* Users can see the allocated Gram Panchayat name and code in the table.

### **Password Hint Card** <a href="#password-hint-card" id="password-hint-card"></a>

This feature helps match the user’s password and check if the password contains

* Minimum 6 digits
* At least one special character ( !#$%^&...)
* At least one letter
* At least one number

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/Updatepassword.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ResetPassword/Updatepassword.dart)

### **Logic For Tenant Filtration** <a href="#logic-for-tenant-filtration" id="logic-for-tenant-filtration"></a>

Fetch the tenants from MDMS, based on the user roles in the user request filtering the tenants by comparing tenant IDs.

### **Field Validations** <a href="#field-validations" id="field-validations"></a>

| Fields                 | Validations                                                |
| ---------------------- | ---------------------------------------------------------- |
| Enter the OTP sent \*  | `r'^[0-9]+$'` , 6 digit                                    |
| Enter a New Password\* | `r'^(?=.*?[A-Za-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{6,}$'` |
| Confirm New Password   | Match with New Password                                    |

### API Details <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="205">End Point</th><th width="144">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>user/password/nologin/_update</code></td><td><code>POST</code></td><td>"otpReference": {}, "userName": {}, "newPassword": {}, "tenantId": {}, "type": “Employee”</td></tr><tr><td><code>egov-mdms-service/v1/_search</code></td><td>POST</td><td>"MdmsCriteria": { "tenantId": tenantId, "moduleDetails": [ { "moduleName": "tenant", "masterDetails": [ {"name": "tenants"} ], }, ] }</td></tr></tbody></table>

### **Stack** <a href="#stack" id="stack"></a>

1 → Language selection screen + Login screen + Update password + Update password success

Pop → Login

Widgets utilized from the library

<table><thead><tr><th>Widgets</th><th width="344">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>BottomButtonBar</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/BottonButtonBar.dart</a></td><td>Button</td></tr><tr><td><code>PasswordHint</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/PasswordHint.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/PasswordHint.dart</a></td><td>Password Hint Card</td></tr></tbody></table>

### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

View →

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/Updatepassword.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/ResetPassword/Updatepassword.dart)

Controller →

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/tendants\_repo.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/repository/tendants_repo.dart)
