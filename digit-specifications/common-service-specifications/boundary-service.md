---
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Boundary Service

The Boundary Management Service provides APIs to process, generate, search boundary data, with proper hierarchy management and localisation support.

{% openapi-operation spec="boundary-management" path="/v1/_process" method="post" %}
[OpenAPI boundary-management](https://raw.githubusercontent.com/egovernments/DIGIT-Common/refs/heads/master/egov-bndry-mgmnt/boundary-service-swagger.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="boundary-management" path="/v1/_generate" method="post" %}
[OpenAPI boundary-management](https://raw.githubusercontent.com/egovernments/DIGIT-Common/refs/heads/master/egov-bndry-mgmnt/boundary-service-swagger.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="boundary-management" path="/v1/_process-search" method="post" %}
[OpenAPI boundary-management](https://raw.githubusercontent.com/egovernments/DIGIT-Common/refs/heads/master/egov-bndry-mgmnt/boundary-service-swagger.yaml)
{% endopenapi-operation %}

{% openapi-operation spec="boundary-management" path="/v1/_generate-search" method="post" %}
[OpenAPI boundary-management](https://raw.githubusercontent.com/egovernments/DIGIT-Common/refs/heads/master/egov-bndry-mgmnt/boundary-service-swagger.yaml)
{% endopenapi-operation %}

{% openapi-schemas spec="boundary-management" schemas="RequestInfo,UserInfo,Role,ResourceDetails,BoundaryProcessRequest,BoundaryProcessResponse,BoundaryGenerateRequest,BoundaryGenerateResponse,BoundarySearchRequest,BoundarySearchResponse,BoundaryDownloadRequest,BoundaryDownloadResponse,ResponseInfo,ErrorResponse,Error" grouped="true" %}
[OpenAPI boundary-management](https://raw.githubusercontent.com/egovernments/DIGIT-Common/refs/heads/master/egov-bndry-mgmnt/boundary-service-swagger.yaml)
{% endopenapi-schemas %}
