# Select Language

Users land on the Language Selection screen.

Link → {base url}/mgramseva/selectLanguage

<div align="left"><figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F238770250-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-legacy-files%2Fo%2Fassets%252F-Mfb8ehcimjt6ER7QOME%252F-MkMbL3y8YcH5PxpU1GS%252F-MkMeKA4SjNd5S-OpRgR%252Fimage.png%3Falt%3Dmedia%26token%3D3b886a41-753d-4592-8379-5aaed539ed53&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=e129986a&#x26;sv=1" alt=""><figcaption><p>App - initial screen</p></figcaption></figure></div>



### User Interaction On Screen <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users can switch to different languages that the application supports.
* Click on [Continue](https://mgramseva.digit.org/introducing-mgramseva/platform/technical-user-docs/tech-user-manual/login) to navigate to the next screen.

### File Path <a href="#data-storage" id="data-storage"></a>

Primary files:

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/languageSelection.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/SelectLanguage/languageSelection.dart)

Secondary files:

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/DesktopView.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/SelectLanguage/DesktopView.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/MobileView.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/SelectLanguage/MobileView.dart)

### Data Storage <a href="#data-storage-1" id="data-storage-1"></a>

LocalStorage

| Key                         | Stored Data                             |
| --------------------------- | --------------------------------------- |
| `states_key`                | State Information for From MDMS Service |
| ex :`pn_IN`,`en_IN`,`hi_IN` | Localization codes                      |

### **API Details** <a href="#api-details" id="api-details"></a>

| API EndPoint                                                         | Input Params (Modules)                                   | Description                                                           |
| -------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------- |
| `egov-mdms-service/v1/_search`                                       | `common-masters tenant`                                  | To fetch details State info Logo background Image Languages supported |
| `localization/messages/v1/_search?module`={}`locale`={}`tenantId`={} | ALL the necessary Modules, with locale key and tenant Id | To Load the Localized data                                            |

#### Stack <a href="#stack" id="stack"></a>

0 → Language selection screen

Pop → Application closes

Widgets utilized from library

| Widgets Library |
| --------------- |
| Button Bar      |
