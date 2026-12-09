# Login

Users are redirected to this screen once they select the preferred language in the previous screen.

Link → {base url}/mgramseva/selectLanguage/login

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F238770250-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-Mfb8ehcimjt6ER7QOME%252F-MkMeYDtmbSGq9gFtUsn%252F-MkMeryxdSejVdCjRrGR%252Fimage.png%3Falt%3Dmedia%26token%3D4b8bfe7a-be6b-4ced-bb1c-c5691816a7a4\&width=768\&dpr=4\&quality=100\&sign=d19df8ff\&sv=1)

#### User Interaction On Screen <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users enter the registered Phone Number and Password.
* Click on Continue.
* First-time login users navigate to Reset Password Page.

**Log in with the default password**

YES → [Reset Password/ Update Password Screen](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1922662535)​

NO → [Home Screen](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1923416085)​

### File Path <a href="#files-path" id="files-path"></a>

Primary Files:

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Login/Login.dart)[punjab-mgramseva/Login.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Login/Login.dart)​

### Field Validations <a href="#field-validations" id="field-validations"></a>

| Fields         | Validations                                                |
| -------------- | ---------------------------------------------------------- |
| Phone Number\* | `r'^[0-9]+$'`                                              |
| Password\*     | `r'^(?=.*?[A-Za-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{6,}$'` |

#### API Details <a href="#field-validations-1" id="field-validations-1"></a>

| End Point           | Request Method | Request Info                                                                               |
| ------------------- | -------------- | ------------------------------------------------------------------------------------------ |
| `/user/oauth/token` | `POST`         | username: {} password:{} scope: read grant\_type: password tenantId: {} userType: EMPLOYEE |

**Stack**

1 → Language selection screen. + Login screen.

Pop → Language selection screen.

Widgets utilized from the library

<table><thead><tr><th width="145">Widgets</th><th width="387">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>Button</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/Button.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/Button.dart</a></td><td>Button</td></tr></tbody></table>

