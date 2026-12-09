# Monthly Dashboard

Users are redirected to this screen if they select the GPWSC Dashboard option on the home screen.

**Link** → {base url}/mgramseva/home/dashboard

### **User Interaction On Screen** <a href="#user-interaction-on-screen" id="user-interaction-on-screen"></a>

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FVP81XshFUMDpXKxT7E6m%252Fimage.png%3Falt%3Dmedia%26token%3D411b1421-6545-4cb2-8607-612cadf3d736\&width=300\&dpr=4\&quality=100\&sign=3ee1a6c9\&sv=1)

* Users can select the year from the drop-down which contains the list of the last 5 Financial years, on tap of any year respective months will be displayed.
* Users can see the user satisfaction average scores of the selected month.
* Users can see the Trend line graph plotted based on both Revenue and Expenditure.
* By selecting any Month from the table, users are navigated to the [Expenditure](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1926791281) and [Revenue](https://digit-discuss.atlassian.net/wiki/spaces/DD/pages/1926824058) Dashboard screen.
* Users can see the WhatsApp Share button, by tapping on it users can share the Monthly dashboard as a screenshot via WhatsApp.

### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/Dashboard.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/Dashboard.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_charts.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/revenue_charts.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_dashboard.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/revenue_dashboard.dart)

Secondary Files:

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/revenue.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/nested\_date\_picker.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/nested_date_picker.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/DashboardCard.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/DashboardCard.dart)

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="224">End Point</th><th width="165">Request Method</th><th>Request Info</th></tr></thead><tbody><tr><td><code>dashboard-analytics/dashboard/getChartV2</code></td><td>POST</td><td><p><code>aggregationRequestDto</code> : {}</p><p><code>requestDate</code> : {}</p><p><code>headers</code> : {}</p><p><code>RequestInfo</code> : {}</p></td></tr><tr><td><code>ws-services/wc/_revenueCollectionData</code></td><td>POST</td><td><p>tenantId : {} fromDate : {} toDate : {}</p><p><code>RequestInfo</code> : {}</p></td></tr><tr><td><code>echallan-services/eChallan/v1/_chalanCollectionData</code></td><td>POST</td><td><p>tenantId : {} fromDate : {} toDate : {}</p><p><code>RequestInfo</code> : {}</p></td></tr><tr><td><code>/filestore/v1/files</code></td><td>POST</td><td><p><code>tenantId</code> : {}</p><p><code>module</code> : {}</p></td></tr><tr><td><code>/egov-url-shortening/shortener</code></td><td>POST</td><td><code>url</code> : {}</td></tr></tbody></table>

### **Stack**

1 → Home Screen + Monthly Dashboard + Revenue Dashboard + update connection screen

Pop → Revenue Dashboard screen → Home Screen

2 → Home Screen + Monthly Dashboard + Expenditure Dashboard + update expenditure screen

Pop → Expenditure Dashboard Screen → Home Screen

3 → Home Screen + Monthly Dashboard + Revenue Dashboard + update connection screen + Update Success

Pop → Home Screen

4 → Home Screen + Monthly Dashboard + Expenditure Dashboard + update expenditure screen + Update Success

Pop → Home Screen

Widgets utilised from the Library

<table><thead><tr><th width="190">Widgets</th><th width="335">File Path</th><th>Description</th></tr></thead><tbody><tr><td><code>Pagination</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/pagination.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/pagination.dart</a></td><td>Pagination</td></tr><tr><td><code>BuildTextField</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/TextFieldBuilder.dart</a></td><td>Text Field</td></tr><tr><td><code>BillsTable</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/BillsTable.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/BillsTable.dart</a></td><td>Table</td></tr><tr><td><code>LabelText</code></td><td><a href="https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/LabelText.dart">https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/widgets/LabelText.dart</a></td><td>Subtitle</td></tr><tr><td><code>NestedDatePicker</code></td><td><a href="https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/nested_date_picker.dart">https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/components/Dashboard/nested_date_picker.dart</a></td><td>Nested Date Picker</td></tr></tbody></table>

### **Role Access Mapping** <a href="#role-access-mapping" id="role-access-mapping"></a>

```
case Routes.DASHBOARD:
  return ['SUPERUSER', 'DASHBOARD_VIEWER'];
```

### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

Model →

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_chart.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/dashboard/revenue_chart.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_dashboard.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/model/dashboard/revenue_dashboard.dart)

View →

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/Dashboard.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/Dashboard.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/custom\_tooltip\_label\_render.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/Custom%20Label%20widget/custom_tooltip_label_render.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_charts.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/revenue_charts.dart)[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenue\_dashboard.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/dashboard/revenue_dashboard/revenue_dashboard.dart)

Controller →

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/dashboard\_provider.dart at develop · egovernments/punjab-mgramsevaGitHub](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/providers/dashboard_provider.dart)

[<img src="https://github.com/fluidicon.png" alt="Logo" data-size="line">punjab-mgramseva/revenuedashboard\_provider.dart at develop · misdwss/punjab-mgramsevaGitHub](https://github.com/misdwss/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/providers/revenuedashboard_provider.dart)<br>
