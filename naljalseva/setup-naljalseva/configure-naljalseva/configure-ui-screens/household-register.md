# Household Register

Users are redirected to this screen once they select the Household Register tile/card on the home screen.

The Household Register tile/card is displayed to the user with `COLLECTION_OPERATOR` role.

**Link** → {base url}/mgramseva/home/householdRegister

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F4zK3tMxmjQvQloky16RP%252Fimage.png%3Falt%3Dmedia%26token%3Dc05b8778-3dfe-4080-9e76-ae9afdf643b3\&width=768\&dpr=4\&quality=100\&sign=5ef1288\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* From the text field, users can search for connections by using the connection ID.
* Users can see all the connection data of the selected tenant till the current date based on their payment status (Ex: All, Paid, Pending).
* Initially, only 10 connections are loaded for the selected tab. The pagination drop-down and right arrow click enable users to view more connections.
* Selecting any connection ID redirects users to the View Consumer Details screen.
* Click on the Download button to get all the household records in PDF format.
* Click on Share to share the PDF on Whats App.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FfsV8AEiChrE44REcisPy%252Fimage.png%3Falt%3Dmedia%26token%3De6c95b55-db07-426a-91ec-c139962cb3f7\&width=300\&dpr=4\&quality=100\&sign=aab03094\&sv=1)

### **File Path** <a href="#file-path" id="file-path"></a>

Primary Files:

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/HouseholdRegister/HouseholdRegister.dartgithub.com" %}

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/HouseholdRegister/HouseholdSearch.dartgithub.com" %}

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/HouseholdRegister/HouseholdList.dartgithub.com" %}

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/HouseholdRegister/household_pdf.dartgithub.com" %}

### **API Details** <a href="#api-details" id="api-details"></a>

| End Point                        | Request Method | Request Info                                                                                                                                                                                                                                                                                               |
| -------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| /`ws-services/wc/_search`        | POST           | <p><code>tenantId</code> : {} <code>offset</code> ; {} <code>limit</code> : {} <code>toDate</code> : {} <code>isCollectionCount</code>: {}</p><p><code>isBillPaid</code> <code>connectionNumber</code>: {} <code>freeSearch</code>: {}</p><p><code>sortOrder</code>: {}</p><p><code>sortBy</code> : {}</p> |
| `/filestore/v1/files`            | POST           | <p><code>tenantId</code> : {}</p><p><code>module</code> : {}</p>                                                                                                                                                                                                                                           |
| `/egov-url-shortening/shortener` | POST           | `url` : {}                                                                                                                                                                                                                                                                                                 |

### **Stack**

1 → Home Screen. + Household Register Screen

Pop → Household Register Screen→ Home Screen

2 → Home Screen. + Household Register Screen + View Consumer Details Screen

Pop → View Consumer Details Screen → Household Register Screen

**Widgets used from the Library**

<table><thead><tr><th width="150">Widgets</th><th width="380">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>Pagination</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/pagination.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line"></a><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/pagination.dart"><strong>https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/pagination.dart</strong></a></td><td>Pagination</td></tr><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/TextFieldBuilder.dart at master · misdwss/punjab-mgramseva</a></td><td>Text Field</td></tr><tr><td><code>BillsTable</code></td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/components/Dashboard/BillsTable.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/BillsTable.dart at master · misdwss/punjab-mgramseva</a></td><td>Table</td></tr><tr><td><code>LabelText</code></td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/LabelText.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/LabelText.dart at master · misdwss/punjab-mgramseva</a></td><td>Title</td></tr><tr><td><code>SubLabelText</code></td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/widgets/SubLabel.dart"><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/SubLabel.dart at master · misdwss/punjab-mgramseva</a></td><td>Subtitle</td></tr></tbody></table>

### **Role Access Mapping** <a href="#role-access-mapping" id="role-access-mapping"></a>

```
case Routes.HOUSEHOLD:
    return ['COLLECTION_OPERATOR', 'SUPERUSER'];
```

### **File Path** <a href="#file-path-1" id="file-path-1"></a>

**Model** →

&#x20;[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/water\_connection.dart at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/model/connection/water_connection.dart)

&#x20;[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/water\_connections.dart at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/model/connection/water_connections.dart)

**View** →

{% embed url="https://github.com/misdwss/punjab-mgramseva/tree/master/frontend/mgramseva/lib/screeens/HouseholdRegister" %}

**Controller** ->

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/providers/household_register_provider.dart" %}

{% embed url="https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/repository/search_connection_repo.dart" %}
