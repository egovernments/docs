# Dashboard Analytics

## Dashboard Analytics Service

APIs for DSS analytics dashboard primarily consists of 2 APIs. The one which is used to get configuration based on which the dashboard is painted. The other one is the API which gets the data needed for the visualization to paint different graphs.

{% openapi src="https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml" path="/getDashboardConfig/{dashboardId}" method="get" %}
[https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml](https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml)
{% endopenapi %}

{% openapi src="https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml" path="/getChartV2" method="post" %}
[https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml](https://raw.githubusercontent.com/egovernments/DIGIT-Specs/master/Common%20Services/dashboard-analytics.yaml)
{% endopenapi %}
