# Collections Dashboard

Users are redirected to this screen if they select the GPWSC Dashboard option on the home screen.

**Link** → {base url}/mgramseva/home/dashboard?tab=0

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FMUmY17b6noJrjBwyazRx%252Fimage.png%3Falt%3Dmedia%26token%3Dfe430d87-2d58-4420-ada1-fda1bf69c583\&width=300\&dpr=4\&quality=100\&sign=38cb9750\&sv=1)

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

* Users can select the year from the drop-down which contains the list of financial years.
* From the text field, users can search for connections by using the connection ID.
* Users can see the connections data based on the property type for each respective tab (Ex: All, Residential, Commercial).
* Initially, only 10 connections are loaded for the selected tab. The pagination dropdown and right arrow click enable users to view more connections.
* By selecting any connection ID users are navigated to the [Connection update screen](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1926791195).

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

​[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Dashboard.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/Dashboard.dart)

​​[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/search\_expense.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/search_expense.dart)

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="209">End Point</th><th width="150">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td>/<code>ws-services/wc/_search</code></td><td>POST</td><td><p>tenantId : {} offset ; {} limit : {} fromDate : {} toDate : {} <code>iscollectionAmount</code>: {} <code>isPropertyCount</code>: {} <code>propertyType</code>: {} <code>connectionNumber</code>: {} <code>freeSearch</code>: {}</p><p>sortOrder ; {} sortBy : {}</p></td></tr></tbody></table>

### **Stack**

1 → Home Screen. + Dashboard collection screen + update connection screen

Pop → Dashboard collection screen → Home Screen

2 → Home Screen. + Dashboard collection screen + update connection screen + Update Success

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th>Widgets</th><th width="372">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>Pagination</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/pagination.dart"><strong>https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/pagination.dart</strong></a></td><td>Pagination</td></tr><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>BillsTable</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/BillsTable.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/BillsTable.dart</a></td><td>Table</td></tr><tr><td><code>LabelText</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/LabelText.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/LabelText.dart</a></td><td>Subtitle</td></tr></tbody></table>

### **Role Access Mapping** <a href="#role-access-mapping" id="role-access-mapping"></a>

```
case Routes.DASHBOARD:
  return ['SUPERUSER', 'DASHBOARD_VIEWER'];
```

### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

Controller →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/dashboard\_provider.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/providers/dashboard_provider.dart)&#x20;

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/search\_connection\_repo.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/repository/search_connection_repo.dart)

View →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Dashboard.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/Dashboard.dart) [ ](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/search_expense.dart)

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/search\_expense.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/search_expense.dart)

Model →

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/water\_connections.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/connection/water_connections.dart)
