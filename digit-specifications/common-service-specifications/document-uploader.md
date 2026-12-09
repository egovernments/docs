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

# Document Uploader

The document uploader is used by ULB employees to upload the document, which makes it visible to the citizens.&#x20;

{% openapi-operation spec="document-uploader" path="/egov-document-uploader/egov-du/document/_create" method="post" %}
[OpenAPI document-uploader](https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/core-services/docs/egov-document-uploader-contract.yml)
{% endopenapi-operation %}

{% openapi-operation spec="document-uploader" path="/egov-document-uploader/egov-du/document/_delete" method="post" %}
[OpenAPI document-uploader](https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/core-services/docs/egov-document-uploader-contract.yml)
{% endopenapi-operation %}

{% openapi-operation spec="document-uploader" path="/egov-document-uploader/egov-du/document/_search" method="post" %}
[OpenAPI document-uploader](https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/core-services/docs/egov-document-uploader-contract.yml)
{% endopenapi-operation %}

{% openapi-operation spec="document-uploader" path="/egov-document-uploader/egov-du/document/_update" method="post" %}
[OpenAPI document-uploader](https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/core-services/docs/egov-document-uploader-contract.yml)
{% endopenapi-operation %}

{% openapi-schemas spec="document-uploader" schemas="AuditDetails,DocumentEntity,DocumentRequest,DocumentResponse,Link,RequestInfoWrapper,Role,User" grouped="true" %}
[OpenAPI document-uploader](https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/core-services/docs/egov-document-uploader-contract.yml)
{% endopenapi-schemas %}
