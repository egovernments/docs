# Trade License Data Model

The TL services are used to issue licenses to applicants after verification. The service is designed in such a way that it can be used to serve different types of licenses. Currently used to issue trade licenses, perform stakeholder registration and issue lockdown passes. The service is integrated with configurable workflows that define the steps for approval of the application.

## TL Services Entity Details

* [eg\_tl\_accessory](trade-license-data-model.md#eg_tl_accessory)
* [eg\_tl\_institution](trade-license-data-model.md#eg_tl_institution)
* [eg\_tl\_tradelicensedetail](trade-license-data-model.md#eg_tl_tradelicensedetail)
* [eg\_tl\_tradelicensedetail\_audit](trade-license-data-model.md#eg_tl_tradelicensedetail_audit)
* [eg\_tl\_owner](trade-license-data-model.md#eg_tl_owner)
* [eg\_tl\_address](trade-license-data-model.md#eg_tl_address)
* [eg\_tl\_applicationdocument](trade-license-data-model.md#eg_tl_applicationdocument)
* [eg\_tl\_tradelicense](trade-license-data-model.md#eg_tl_tradelicense)
* [eg\_tl\_tradeunit](trade-license-data-model.md#eg_tl_tradeunit)
* [eg\_tl\_tradelicense\_audit](trade-license-data-model.md#eg_tl_tradelicense_audit)
* [eg\_tl\_document\_owner](trade-license-data-model.md#eg_tl_document_owner)
* [eg\_tl\_verificationdocument](trade-license-data-model.md#eg_tl_tradelicense-1)

## Data Constructs

### eg\_tl\_accessory

{% tabs %}
{% tab title="Description" %}
This entity captures the accessory details required for the applied trade.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="239">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (64)</td><td>unique id of the accessory</td><td>Y</td></tr><tr><td>tenantid</td><td>character varying (64)</td><td>tenantid of the trade license</td><td>Y</td></tr><tr><td>accessorycategory</td><td>character varying (64)</td><td>a code for the accessory category</td><td>Y</td></tr><tr><td>uom</td><td>character varying (64)</td><td>unit of measurement</td><td>Y</td></tr><tr><td>uomvalue</td><td>character varying (64)</td><td>value of unit of measurement</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tradelicensedetailid (FK)</mark></td><td>character varying (64)</td><td>unique id of tradelicense details</td><td>Y</td></tr><tr><td>active</td><td>boolean</td><td>whether the accessory is active</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>user id of user who created the accessory</td><td>N</td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>user id of user who last modified the accessory</td><td>N</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch for time on which accessory was created</td><td>N</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch for time on which accessory was last modified</td><td>N</td></tr><tr><td>count</td><td>integer</td><td>how many such accessories are required</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                                                                   |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.accessories.\*.id                                                  |
| tenantid             | Licenses.\*.tradeLicenseDetail.accessories.\*.tenantId                                            |
| accessorycategory    | Licenses.\*.tradeLicenseDetail.accessories.\*.accessoryCategory                                   |
| uom                  | Licenses.\*.tradeLicenseDetail.accessories.\*.uom                                                 |
| uomvalue             | Licenses.\*.tradeLicenseDetail.accessories.\*.uomValue                                            |
| tradelicensedetailid | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.accessories\[\*].id)].tradeLicenseDetail.id         |
| active               | Licenses.\*.tradeLicenseDetail.accessories.\*.active                                              |
| createdby            | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.accessories\[\*].id)].auditDetails.createdBy        |
| lastmodifiedby       | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.accessories\[\*].id)].auditDetails.lastModifiedBy   |
| createdtime          | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.accessories\[\*].id)].auditDetails.createdTime      |
| lastmodifiedtime     | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.accessories\[\*].id)].auditDetails.lastModifiedTime |
| count                |                                                                                                   |
{% endtab %}
{% endtabs %}

### eg\_tl\_institution

{% tabs %}
{% tab title="Description" %}
This entity captures the trade institution details for the applied trade license.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="248">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td>tenantid</td><td>character varying (256)</td><td>unique id for the tenant in whcih trade is set up</td><td>Y</td></tr><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (64)</td><td>unique id for the institution</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tradelicensedetailid (FK)</mark></td><td>character varying (64)</td><td>unique id for the tradelicense detail</td><td>Y</td></tr><tr><td>name</td><td>character varying (64)</td><td>name of the trade</td><td>Y</td></tr><tr><td>type</td><td>character varying (64)</td><td>type of trade</td><td>Y</td></tr><tr><td>designation</td><td>character varying (64)</td><td></td><td></td></tr><tr><td>createdby</td><td>character varying (64)</td><td>user id of user who created the application</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>bigint</td><td>user id of user who last modified the application</td><td>Y</td></tr><tr><td>createdtime</td><td>character varying (64)</td><td>epoch for time on which application was created</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch for time on which application was last modified</td><td>Y</td></tr><tr><td>active</td><td>boolean</td><td>whether trade is active</td><td>Y</td></tr><tr><td>institutionname</td><td>character varying (250)</td><td>name of institution</td><td>Y</td></tr><tr><td>contactno</td><td>character varying (50)</td><td>contact number of the institution</td><td>Y</td></tr><tr><td>organizationregistrationno</td><td>character varying (50)</td><td>unique registration number for the institution</td><td>Y</td></tr><tr><td>address</td><td>character varying (512)</td><td>address of the institution</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name             | Mapping Details                                        |
| -------------------------- | ------------------------------------------------------ |
| tenantid                   | Licenses.\*.tradeLicenseDetail.institution.tenantId    |
| id                         | Licenses.\*.tradeLicenseDetail.institution.id          |
| tradelicensedetailid       | Licenses.\*.tradeLicenseDetail.id                      |
| name                       | Licenses.\*.tradeLicenseDetail.institution.name        |
| type                       | Licenses.\*.tradeLicenseDetail.institution.type        |
| designation                | Licenses.\*.tradeLicenseDetail.institution.designation |
| createdby                  | Licenses.\*.auditDetails.createdBy                     |
| lastmodifiedby             | Licenses.\*.auditDetails.lastModifiedBy                |
| createdtime                | Licenses.\*.auditDetails.createdTime                   |
| lastmodifiedtime           | Licenses.\*.auditDetails.lastModifiedTime              |
| active                     | Licenses.\*.tradeLicenseDetail.institution.active      |
| institutionname            |                                                        |
| contactno                  |                                                        |
| organizationregistrationno |                                                        |
| address                    |                                                        |
{% endtab %}
{% endtabs %}

### eg\_tl\_tradelicensedetail

{% tabs %}
{% tab title="Description" %}
This entity captures the trade license application details.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="247">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (64)</td><td>unique id for the tradelicense details</td><td>Y</td></tr><tr><td>surveyno</td><td>character varying (64)</td><td></td><td></td></tr><tr><td>subownershipcategory</td><td>character varying (64)</td><td>ownership category</td><td>Y</td></tr><tr><td>channel</td><td>character varying (64)</td><td></td><td></td></tr><tr><td>additionaldetail</td><td>jsonb</td><td>any additional details</td><td>N</td></tr><tr><td><mark style="background-color:green;">tradelicenseid (FK)</mark></td><td>character varying (256)</td><td>unique id of the tradelicense</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>user id of user who created the application</td><td>Y</td></tr><tr><td></td><td></td><td></td><td></td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>user id of user who last modified the application</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch for time on which application was created</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch for time on which application was last modified</td><td>Y</td></tr><tr><td>noofemployees</td><td>integer</td><td>number of employees in the trade</td><td>N</td></tr><tr><td>structuretype</td><td>character varying (64)</td><td>type of structure (kutcha, pakka)</td><td>Y</td></tr><tr><td>adhocexemption</td><td>numeric (12, 2)</td><td></td><td></td></tr><tr><td>adhocpenalty</td><td>numeric (12, 2)</td><td></td><td></td></tr><tr><td>adhocexemptionreason</td><td>character varying (1024)</td><td></td><td></td></tr><tr><td>adhocpenaltyreason</td><td>character varying (1024)</td><td></td><td></td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                     |
| -------------------- | --------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.id                   |
| surveyno             | Licenses.\*.tradeLicenseDetail.surveyNo             |
| subownershipcategory | Licenses.\*.tradeLicenseDetail.subOwnerShipCategory |
| channel              | Licenses.\*.tradeLicenseDetail.channel              |
| additionaldetail     | Licenses.\*.tradeLicenseDetail.additionalDetail     |
| tradelicenseid       | Licenses.\*.id                                      |
| createdby            | Licenses.\*.auditDetails.createdBy                  |
| lastmodifiedby       | Licenses.\*.auditDetails.lastModifiedBy             |
| createdtime          | Licenses.\*.auditDetails.createdTime                |
| lastmodifiedtime     | Licenses.\*.auditDetails.lastModifiedTime           |
| noofemployees        | Licenses.\*.tradeLicenseDetail.noOfEmployees        |
| structuretype        | Licenses.\*.tradeLicenseDetail.structureType        |
| adhocexemption       | Licenses.\*.tradeLicenseDetail.adhocExemption       |
| adhocpenalty         | Licenses.\*.tradeLicenseDetail.adhocPenalty         |
| adhocexemptionreason | Licenses.\*.tradeLicenseDetail.adhocExemptionReason |
| adhocpenaltyreason   | Licenses.\*.tradeLicenseDetail.adhocPenaltyReason   |
{% endtab %}
{% endtabs %}

### eg\_tl\_tradelicensedetail\_audit

{% tabs %}
{% tab title="Description" %}
This entity captures the trade license application audit details.
{% endtab %}

{% tab title="Attribute Details" %}
| Attribute Name                                                   | Data Type               | Definition                                            | Mandatory (Y/N) |
| ---------------------------------------------------------------- | ----------------------- | ----------------------------------------------------- | --------------- |
| <mark style="background-color:red;">id (PK)</mark>               | character varying(64)   | unique id of the tradelicense audit                   | Y               |
| surveyno                                                         | character varying(64)   |                                                       |                 |
| subownershipcategory                                             | character varying(64)   | owners category                                       | Y               |
| channel                                                          | character varying(64)   |                                                       |                 |
| additionaldetail                                                 | jsonb                   | any additional details                                | N               |
| <mark style="background-color:green;">tradelicenseid (FK)</mark> | character varying(256)  | unique id of the tradelicensedetail                   | Y               |
| createdby                                                        | character varying(64)   | user id of user who created the application           | Y               |
| lastmodifiedby                                                   | character varying(64)   | user id of user who last modified the application     | Y               |
| createdtime                                                      | bigint                  | epoch for time on which application was created       | Y               |
| lastmodifiedtime                                                 | bigint                  | epoch for time on which application was last modified | Y               |
| noofemployees                                                    | integer                 | number of employees in the trade                      | N               |
| structuretype                                                    | character varying(64)   | type of structure (kutcha, pakka)                     | Y               |
| adhocexemption                                                   | numeric(12, 2)          |                                                       |                 |
| adhocpenalty                                                     | numeric(12, 2)          |                                                       |                 |
| adhocexemptionreason                                             | character varying(1024) |                                                       |                 |
| adhocpenaltyreason                                               | character varying(1024) |                                                       |                 |
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                     |
| -------------------- | --------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.id                   |
| surveyno             | Licenses.\*.tradeLicenseDetail.surveyNo             |
| subownershipcategory | Licenses.\*.tradeLicenseDetail.subOwnerShipCategory |
| channel              | Licenses.\*.tradeLicenseDetail.channel              |
| additionaldetail     | Licenses.\*.tradeLicenseDetail.additionalDetail     |
| tradelicenseid       | Licenses.\*.id                                      |
| createdby            | Licenses.\*.auditDetails.createdBy                  |
| lastmodifiedby       | Licenses.\*.auditDetails.lastModifiedBy             |
| createdtime          | Licenses.\*.auditDetails.createdTime                |
| lastmodifiedtime     | Licenses.\*.auditDetails.lastModifiedTime           |
| noofemployees        | Licenses.\*.tradeLicenseDetail.noOfEmployees        |
| structuretype        | Licenses.\*.tradeLicenseDetail.structureType        |
| adhocexemption       | Licenses.\*.tradeLicenseDetail.adhocExemption       |
| adhocpenalty         | Licenses.\*.tradeLicenseDetail.adhocPenalty         |
| adhocexemptionreason | Licenses.\*.tradeLicenseDetail.adhocExemptionReason |
| adhocpenaltyreason   | Licenses.\*.tradeLicenseDetail.adhocPenaltyReason   |
{% endtab %}
{% endtabs %}

### eg\_tl\_owner

{% tabs %}
{% tab title="Description" %}
This entity captures the trade establishment owner details provided in the trade license application.
{% endtab %}

{% tab title="Attribute Details" %}
| Attribute Name                                                         | Data Type              | Definition                                         | Mandatory (Y/N) |
| ---------------------------------------------------------------------- | ---------------------- | -------------------------------------------------- | --------------- |
| <mark style="background-color:red;">id (PK)</mark>                     | character varying(64)  | uuid of the owner                                  | Y               |
| tenantid                                                               | character varying(256) | tenant id of the owner                             | Y               |
| <mark style="background-color:green;">tradelicensedetailid (FK)</mark> | character varying(64)  | id of the tradelicense details                     | Y               |
| isactive                                                               | boolean                | whether owner is active                            | Y               |
| isprimaryowner                                                         | boolean                | whether owner is primary                           | Y               |
| ownertype                                                              | character varying(64)  | type of owner(single, multiple)                    | Y               |
| ownershippercentage                                                    | character varying(64)  | percentage of ownership                            | N               |
| relationship                                                           | character varying(64)  | guardian relation                                  | N               |
| active                                                                 | boolean                | whether guardian is active                         | Y               |
| institutionid                                                          | character varying(64)  | id of institution, in case of institutional owners | N               |
| createdby                                                              | character varying(64)  | user id of user who created owner                  | Y               |
| createdtime                                                            | bigint                 | time when owner was created                        | Y               |
| lastmodifiedby                                                         | character varying(64)  | user id of user who last modified owner            | Y               |
| lastmodifiedtime                                                       | bigint                 | time when owner was last modified                  | Y               |


{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                                                              |
| -------------------- | -------------------------------------------------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.owners.\*.uuid                                                |
| tenantid             | Licenses.\*.tradeLicenseDetail.owners.\*.tenantId                                            |
| tradelicensedetailid | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.owners\[\*].id)].tradeLicenseDetail.id         |
| isactive             | Licenses.\*.tradeLicenseDetail.owners.\*.userActive                                          |
| isprimaryowner       | Licenses.\*.tradeLicenseDetail.owners.\*.isPrimaryOwner                                      |
| ownertype            | Licenses.\*.tradeLicenseDetail.owners.\*.ownerType                                           |
| ownershippercentage  | Licenses.\*.tradeLicenseDetail.owners.\*.ownerShipPercentage                                 |
| relationship         | Licenses.\*.tradeLicenseDetail.owners.\*.relationship                                        |
| active               | Licenses.\*.tradeLicenseDetail.owners.\*.userActive                                          |
| institutionid        |                                                                                              |
| createdby            | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.owners\[\*].id)].auditDetails.createdBy        |
| createdtime          | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.owners\[\*].id)].auditDetails.createdTime      |
| lastmodifiedby       | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.owners\[\*].id)].auditDetails.lastModifiedBy   |
| lastmodifiedtime     | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.owners\[\*].id)].auditDetails.lastModifiedTime |
{% endtab %}
{% endtabs %}

### eg\_tl\_address

{% tabs %}
{% tab title="Description" %}
This entity captures and stores the trade establishment address details furnished in the trade license application.
{% endtab %}

{% tab title="Attribute Details" %}
\<!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}-->

| Attribute Name                                                                     | Data Type              | Definition                          | Mandatory (Y/N) |
| ---------------------------------------------------------------------------------- | ---------------------- | ----------------------------------- | --------------- |
| <mark style="color:red;background-color:red;">id (PK)</mark>                       | character varying(64)  | unique id of the address object     | Y               |
| tenantid                                                                           | character varying(64)  | tenant id of the location           | Y               |
| doorno                                                                             | character varying(64)  | door number                         | N               |
| buildingname                                                                       | character varying(64)  | building name                       | N               |
| addressid                                                                          | character varying(64)  |                                     |                 |
| addressnumber                                                                      | character varying(64)  |                                     |                 |
| type                                                                               | character varying(64)  |                                     |                 |
| addressline1                                                                       | text                   | full address                        | N               |
| addressline2                                                                       | character varying(256) | full address                        | N               |
| landmark                                                                           | character varying(64)  | any landmark                        | N               |
| street                                                                             | character varying(64)  | Street name/ number                 | N               |
| city                                                                               | character varying(64)  | city name                           | Y               |
| locality                                                                           | character varying(64)  | locality name                       | Y               |
| pincode                                                                            | character varying(64)  | pincode                             | N               |
| detail                                                                             | character varying(64)  | other details                       | N               |
| <mark style="color:green;background-color:green;">tradelicensedetailid (FK)</mark> | character varying(64)  | id of the tradelicense details      | Y               |
| createdby                                                                          | character varying(64)  | user who created the address        | Y               |
| lastmodifiedby                                                                     | character varying(64)  | user who last modified the address  | Y               |
| createdtime                                                                        | bigint                 | time when address was created       | Y               |
| lastmodifiedtime                                                                   | bigint                 | time when address was last modified | Y               |
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                      |
| -------------------- | ---------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.address.id            |
| tenantid             | Licenses.\*.tradeLicenseDetail.address.tenantId      |
| doorno               | Licenses.\*.tradeLicenseDetail.address.doorNo        |
| buildingname         | Licenses.\*.tradeLicenseDetail.address.buildingName  |
| addressid            | Licenses.\*.tradeLicenseDetail.address.addressId     |
| addressnumber        | Licenses.\*.tradeLicenseDetail.address.addressNumber |
| type                 | Licenses.\*.tradeLicenseDetail.address.type          |
| addressline1         | Licenses.\*.tradeLicenseDetail.address.addressline1  |
| addressline2         | Licenses.\*.tradeLicenseDetail.address.addressline2  |
| landmark             | Licenses.\*.tradeLicenseDetail.address.landmark      |
| street               | Licenses.\*.tradeLicenseDetail.address.street        |
| city                 | Licenses.\*.tradeLicenseDetail.address.city          |
| locality             | Licenses.\*.tradeLicenseDetail.address.locality.code |
| pincode              | Licenses.\*.tradeLicenseDetail.address.pincode       |
| detail               | Licenses.\*.tradeLicenseDetail.address.detail        |
| tradelicensedetailid | Licenses.\*.tradeLicenseDetail.id                    |
| createdby            | Licenses.\*.auditDetails.createdBy                   |
| lastmodifiedby       | Licenses.\*.auditDetails.lastModifiedBy              |
| createdtime          | Licenses.\*.auditDetails.createdTime                 |
| lastmodifiedtime     | Licenses.\*.auditDetails.lastModifiedTime            |
{% endtab %}
{% endtabs %}

### eg\_tl\_applicationdocument

{% tabs %}
{% tab title="Description" %}
This entity captures and stores the supporting documents uploaded by the trade license applicant.&#x20;
{% endtab %}

{% tab title="Attribute Details" %}
| Attribute Name                                                         | Data Type             | Definition                                         | Mandatory (Y/N) |
| ---------------------------------------------------------------------- | --------------------- | -------------------------------------------------- | --------------- |
| <mark style="background-color:red;">id (PK)</mark>                     | character varying(64) | unique id of the application document              | Y               |
| tenantid                                                               | character varying(64) | tenant id of the trade license                     | Y               |
| documenttype                                                           | character varying(64) | type of document (id proof, address proof etc)     | Y               |
| filestoreid                                                            | character varying(64) | id of the document media files                     | N               |
| tradecategorydetail                                                    | character varying(64) | Trade category (good or services)                  | N               |
| <mark style="background-color:green;">tradelicensedetailid (FK)</mark> | character varying(64) | Unique id for the trade license details            | N               |
| active                                                                 | boolean               | Whether trade is active or not                     | N               |
| createdby                                                              | character varying(64) | user id of user who created the document           | N               |
| lastmodifiedby                                                         | character varying(64) | user id of user who last modified the document     | N               |
| createdtime                                                            | bigint                | epoch for time on which document was created       | N               |
| lastmodifiedtime                                                       | bigint                | epoch for time on which document was last modified | N               |
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                                                                            |
| -------------------- | ---------------------------------------------------------------------------------------------------------- |
| id                   | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.id                                                  |
| tenantid             | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.tenantId                                            |
| documenttype         | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.documentType                                        |
| filestoreid          | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.fileStoreId                                         |
| tradecategorydetail  | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.tradecategorydetail                                 |
| tradelicensedetailid | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.applicationDocuments\[\*].id)].tradeLicenseDetail.id         |
| active               | Licenses.\*.tradeLicenseDetail.applicationDocuments.\*.active                                              |
| createdby            | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.applicationDocuments\[\*].id)].auditDetails.createdBy        |
| lastmodifiedby       | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.applicationDocuments\[\*].id)].auditDetails.lastModifiedBy   |
| createdtime          | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.applicationDocuments\[\*].id)].auditDetails.createdTime      |
| lastmodifiedtime     | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.applicationDocuments\[\*].id)].auditDetails.lastModifiedTime |
{% endtab %}
{% endtabs %}

### eg\_tl\_document\_owner

{% tabs %}
{% tab title="Description" %}
Stores information about the owner of the document used for issuing the trade license.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th width="209">Attribute Name</th><th width="215">Data Type</th><th width="265">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td>tenantid</td><td>character varying(256)</td><td>tenant id of the document owner</td><td>Y</td></tr><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying(64)</td><td>unique id of document owner</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tradelicensedetailid (FK)</mark></td><td>character varying(64)</td><td>unique id of tradelicense detail</td><td>Y</td></tr><tr><td><mark style="background-color:green;">userid (FK)</mark></td><td>character varying(128)</td><td>uuid of the owner</td><td>Y</td></tr><tr><td>documenttype</td><td>character varying(64)</td><td>type of document</td><td>Y</td></tr><tr><td>filestoreid</td><td>character varying(64)</td><td>id of document media files</td><td>N</td></tr><tr><td>active</td><td>boolean</td><td>whether document owner is active</td><td>Y</td></tr><tr><td>documentuid</td><td>character varying(64)</td><td>unique uuid for the document</td><td>Y</td></tr><tr><td>createdby</td><td>character varying(64)</td><td>user id of user who created owner</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>time when owner was created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying(64)</td><td>user id of user who last modified owner</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>time when owner was last modified</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
<table><thead><tr><th width="326.0000530884188">Attribute Name</th><th>Mapping Details</th></tr></thead><tbody><tr><td>tenantid</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].tenantId</td></tr><tr><td>id</td><td>Licenses.*.tradeLicenseDetail.owners.*.documents.*.id</td></tr><tr><td>tradelicensedetailid</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].tradeLicenseDetail.id</td></tr><tr><td>userid</td><td>Licenses.*.tradeLicenseDetail.owners[*][?({id} in @.documents[*].id)].uuid</td></tr><tr><td>documenttype</td><td>Licenses.*.tradeLicenseDetail.owners.*.documents.*.documentType</td></tr><tr><td>filestoreid</td><td>Licenses.*.tradeLicenseDetail.owners.*.documents.*.fileStoreId</td></tr><tr><td>active</td><td>Licenses.*.tradeLicenseDetail.owners.*.documents.*.active</td></tr><tr><td>documentuid</td><td>Licenses.*.tradeLicenseDetail.owners.*.documents.*.documentUid</td></tr><tr><td>createdby</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].auditDetails.createdBy</td></tr><tr><td>createdtime</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].auditDetails.createdTime</td></tr><tr><td>lastmodifiedby</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].auditDetails.lastModifiedBy</td></tr><tr><td>lastmodifiedtime</td><td>Licenses[*][?({id} in @.tradeLicenseDetail.owners.*.documents[*].id)].auditDetails.lastModifiedTime</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

### eg\_tl\_tradelicense\_audit

{% tabs %}
{% tab title="Description" %}
When the trade license is edited, the old entry is stored in the audit table. Maintains the transaction history.
{% endtab %}

{% tab title="Attribute Details" %}
| Attribute Name    | Data Type              | Definition                                            | Mandatory (Y/N) |
| ----------------- | ---------------------- | ----------------------------------------------------- | --------------- |
| id                | character varying(64)  | unique id for trade license audit                     | Y               |
| accountid         | character varying(64)  | uuid of the user who created the application          | N               |
| tenantid          | character varying(64)  | tenant id of the trade license                        | Y               |
| licensetype       | character varying(64)  | type of trade (permanent, temporary)                  | Y               |
| licensenumber     | character varying(64)  | unique number of the license                          | Y               |
| applicationnumber | character varying(64)  | unique number of the application                      | Y               |
| oldlicensenumber  | character varying(64)  | old license number, if expired                        | N               |
| propertyid        | character varying(256) |                                                       | N               |
| oldpropertyid     | character varying(64)  |                                                       | N               |
| applicationdate   | bigint                 | date on which application was created                 | Y               |
| commencementdate  | bigint                 | Date on which trade started                           | Y               |
| issueddate        | bigint                 | Date on which license issued                          | Y               |
| financialyear     | character varying(64)  | Financial year during which applicaation is valid     | Y               |
| validfrom         | bigint                 | epoch for time from which application is valid        | Y               |
| validto           | bigint                 | epoch for time upto which application is valid        | Y               |
| action            | character varying(64)  | action which was taken on the application             | Y               |
| status            | character varying(64)  | current status of the application                     | Y               |
| createdby         | character varying(64)  | user id of user who created the application           | Y               |
| lastmodifiedby    | character varying(64)  | user id of user who last modified the application     | Y               |
| createdtime       | bigint                 | epoch for time on which application was created       | Y               |
| lastmodifiedtime  | bigint                 | epoch for time on which application was last modified | Y               |
| tradename         | character varying(256) | name of the trade                                     | Y               |
| businessservice   | character varying(64)  | name of the business service (TL)                     | Y               |
| applicationtype   | character varying(64)  | type of application (new or renewal)                  | Y               |
| workflowcode      | character varying(64)  | new or edit renewal or direct renewal                 | Y               |
| filestoreid       | character varying(256) | id of the validation document media files             | N               |
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name    | Mapping Details                           |
| ----------------- | ----------------------------------------- |
| id                | Licenses.\*.id                            |
| accountid         | Licenses.\*.accountId                     |
| tenantid          | Licenses.\*.tenantId                      |
| licensetype       | Licenses.\*.licenseType                   |
| licensenumber     | Licenses.\*.licenseNumber                 |
| applicationnumber | Licenses.\*.applicationNumber             |
| oldlicensenumber  | Licenses.\*.oldLicenseNumber              |
| propertyid        |                                           |
| oldpropertyid     |                                           |
| applicationdate   | Licenses.\*.applicationDate               |
| commencementdate  | Licenses.\*.commencementDate              |
| issueddate        | Licenses.\*.issuedDate                    |
| financialyear     | Licenses.\*.financialYear                 |
| validfrom         | Licenses.\*.validFrom                     |
| validto           | Licenses.\*.validTo                       |
| action            | Licenses.\*.action                        |
| status            | Licenses.\*.status                        |
| createdby         | Licenses.\*.auditDetails.createdBy        |
| lastmodifiedby    | Licenses.\*.auditDetails.lastModifiedBy   |
| createdtime       | Licenses.\*.auditDetails.createdTime      |
| lastmodifiedtime  | Licenses.\*.auditDetails.lastModifiedTime |
| tradename         | Licenses.\*.tradeName                     |
| businessservice   | Licenses.\*.businessService               |
| applicationtype   | Licenses.\*.applicationType               |
| workflowcode      | Licenses.\*.workflowCode                  |
| filestoreid       | Licenses.\*.fileStoreId                   |
{% endtab %}
{% endtabs %}

### eg\_tl\_tradeunit

{% tabs %}
{% tab title="Description" %}
Stores information about the unit used for accessories in the trade.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="260">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying(64)</td><td>Unique id for the trade unit</td><td>Y</td></tr><tr><td>tenantid</td><td>character varying(64)</td><td>Tenant id of the license</td><td>Y</td></tr><tr><td>tradetype</td><td>character varying(64)</td><td>Type of trade (goods, services etc)</td><td>Y</td></tr><tr><td>uom</td><td>character varying(64)</td><td>Unit of measurement</td><td>N</td></tr><tr><td>uomvalue</td><td>character varying(64)</td><td>Value of unit of measurement</td><td>N</td></tr><tr><td><mark style="background-color:green;">tradelicensedetailid (FK)</mark></td><td>character varying(64)</td><td>Unique id for trade license details</td><td>Y</td></tr><tr><td>active</td><td>boolean</td><td>Whether the trade unit is active</td><td>Y</td></tr><tr><td>createdby</td><td>character varying(64)</td><td>User id of user who created the unit</td><td>N</td></tr><tr><td>lastmodifiedby</td><td>character varying(64)</td><td>User id of user who last modified the unit</td><td>N</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch for the time on which unit was created</td><td>N</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch for the time on which unit was last modified</td><td>N</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name       | Mapping Details                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| id                   | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.id                                                  |
| tenantid             | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.tenantId                                            |
| tradetype            | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.tradeType                                           |
| uom                  | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.uom                                                 |
| uomvalue             | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.uomValue                                            |
| tradelicensedetailid | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.tradeUnits\[\*].id)].tradeLicenseDetail.id         |
| active               | Licenses.\*.tradeLicenseDetail.tradeUnits.\*.active                                              |
| createdby            | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.tradeUnits\[\*].id)].auditDetails.createdBy        |
| lastmodifiedby       | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.tradeUnits\[\*].id)].auditDetails.lastModifiedBy   |
| createdtime          | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.tradeUnits\[\*].id)].auditDetails.createdTime      |
| lastmodifiedtime     | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.tradeUnits\[\*].id)].auditDetails.lastModifiedTime |
{% endtab %}
{% endtabs %}

### eg\_tl\_tradelicense

{% tabs %}
{% tab title="Description" %}
Stores the primary information about trade licenses like application number, trade license number, financial year and status.
{% endtab %}

{% tab title="Attribute Details" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="284">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td>id</td><td>character varying(64)</td><td>System generated id for the trade license</td><td>Y</td></tr><tr><td>accountid</td><td>character varying(64)</td><td>uuid of the user who created the application</td><td>Y</td></tr><tr><td>tenantid</td><td>character varying(64)</td><td>Unique identifier for the city in which trade is set up</td><td>Y</td></tr><tr><td>licensetype</td><td>character varying(64)</td><td>Permanent or temporary set up</td><td>Y</td></tr><tr><td>licensenumber</td><td>character varying(64)</td><td>Unique license number generated by system</td><td>Y</td></tr><tr><td>applicationnumber</td><td>character varying(64)</td><td>Unique application number generated by the syatem</td><td>Y</td></tr><tr><td>oldlicensenumber</td><td>character varying(64)</td><td>Old license number, in case of expired licenses</td><td>N</td></tr><tr><td>propertyid</td><td>character varying(256)</td><td></td><td>N</td></tr><tr><td>oldpropertyid</td><td>character varying(64)</td><td></td><td>N</td></tr><tr><td>applicationdate</td><td>bigint</td><td>Date on which application created</td><td>Y</td></tr><tr><td>commencementdate</td><td>bigint</td><td>Date on which trade started</td><td>Y</td></tr><tr><td>issueddate</td><td>bigint</td><td>Date on which license issued</td><td>Y</td></tr><tr><td>financialyear</td><td>character varying(64)</td><td>Financial year during which applicaation is valid</td><td>Y</td></tr><tr><td>validfrom</td><td>bigint</td><td>epoch for time from which application is valid</td><td>Y</td></tr><tr><td>validto</td><td>bigint</td><td>epoch for time upto which application is valid</td><td>Y</td></tr><tr><td>action</td><td>character varying(64)</td><td>action which was taken on the application</td><td>Y</td></tr><tr><td>status</td><td>character varying(64)</td><td>current status of the application</td><td>Y</td></tr><tr><td>createdby</td><td>character varying(64)</td><td>user id of user who created the application</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying(64)</td><td>user id of user who last modified the application</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch for time on which application was created</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch for time on which application was last modified</td><td>Y</td></tr><tr><td>tradename</td><td>character varying(256)</td><td>name of the trade</td><td>Y</td></tr><tr><td>businessservice</td><td>character varying(64)</td><td>name of the business service (TL)</td><td>Y</td></tr><tr><td>applicationtype</td><td>character varying(64)</td><td>type of application (new or renewal)</td><td>Y</td></tr><tr><td>workflowcode</td><td>character varying(64)</td><td>new or edit renewal or direct renewal</td><td>Y</td></tr><tr><td>filestoreid</td><td>character varying(256)</td><td>id of the validation document media files</td><td>N</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name    | Mapping Details                           |
| ----------------- | ----------------------------------------- |
| id                | Licenses.\*.id                            |
| accountid         | Licenses.\*.accountId                     |
| tenantid          | Licenses.\*.tenantId                      |
| licensetype       | Licenses.\*.licenseType                   |
| licensenumber     | Licenses.\*.licenseNumber                 |
| applicationnumber | Licenses.\*.applicationNumber             |
| oldlicensenumber  | Licenses.\*.oldLicenseNumber              |
| propertyid        |                                           |
| oldpropertyid     |                                           |
| applicationdate   | Licenses.\*.applicationDate               |
| commencementdate  | Licenses.\*.commencementDate              |
| issueddate        | Licenses.\*.issuedDate                    |
| financialyear     | Licenses.\*.financialYear                 |
| validfrom         | Licenses.\*.validFrom                     |
| validto           | Licenses.\*.validTo                       |
| action            | Licenses.\*.action                        |
| status            | Licenses.\*.status                        |
| createdby         | Licenses.\*.auditDetails.createdBy        |
| lastmodifiedby    | Licenses.\*.auditDetails.lastModifiedBy   |
| createdtime       | Licenses.\*.auditDetails.createdTime      |
| lastmodifiedtime  | Licenses.\*.auditDetails.lastModifiedTime |
| tradename         | Licenses.\*.tradeName                     |
| businessservice   | Licenses.\*.businessService               |
| applicationtype   | Licenses.\*.applicationType               |
| workflowcode      | Licenses.\*.workflowCode                  |
| filestoreid       | Licenses.\*.fileStoreId                   |
{% endtab %}
{% endtabs %}

### eg\_tl\_verificationdocument

{% tabs %}
{% tab title="Description" %}
Stores the document details of the document used for verification.
{% endtab %}

{% tab title="Attribute Details" %}
| Attribute Name                                                         | Data Type             | Definition                                         | Mandatory (Y/N) |
| ---------------------------------------------------------------------- | --------------------- | -------------------------------------------------- | --------------- |
| <mark style="background-color:red;">id (PK)</mark>                     | character varying(64) | unique id of the application verification document | N               |
| tenantid                                                               | character varying(64) | tenant id of the trade license                     | N               |
| documenttype                                                           | character varying(64) | type of document (id proof, address proof etc)     | N               |
| filestoreid                                                            | character varying(64) | id of the document media files                     | N               |
| tradecategorydetail                                                    | character varying(64) | Trade category (good or services)                  | N               |
| <mark style="background-color:green;">tradelicensedetailid (FK)</mark> | character varying(64) | Unique id for the trade license details            | N               |
| active                                                                 | boolean               | Whether trade is active or not                     | N               |
| createdby                                                              | character varying(64) | user id of user who created the document           | N               |
| character varying(64)                                                  | lastmodifiedby        | user id of user who last modified the document     | N               |
| createdtime                                                            | bigint                | epoch for time on which document was created       | N               |
| lastmodifiedtime                                                       | bigint                | epoch for time on which document was last modified | N               |
{% endtab %}

{% tab title="Mapping Details" %}
| Attribute Name        | Mapping Details                                                                                             |
| --------------------- | ----------------------------------------------------------------------------------------------------------- |
| id                    | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.id                                                  |
| tenantid              | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.tenantId                                            |
| documenttype          | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.documentType                                        |
| filestoreid           | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.fileStoreId                                         |
| tradecategorydetail   | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.tradecategorydetail                                 |
| tradelicensedetailid  | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.verificationDocuments\[\*].id)].tradeLicenseDetail.id         |
| active                | Licenses.\*.tradeLicenseDetail.verificationDocuments.\*.active                                              |
| createdby             | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.verificationDocuments\[\*].id)].auditDetails.createdBy        |
| character varying(64) | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.verificationDocuments\[\*].id)].auditDetails.lastModifiedBy   |
| createdtime           | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.verificationDocuments\[\*].id)].auditDetails.createdTime      |
| lastmodifiedtime      | Licenses\[\*]\[?({id} in @.tradeLicenseDetail.verificationDocuments\[\*].id)].auditDetails.lastModifiedTime |
{% endtab %}
{% endtabs %}

## Mapping Constructs

![](<../../../.gitbook/assets/tl-services (1).png>)

[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/80x15.png)](http://creativecommons.org/licenses/by/4.0/)All content on this page by [eGov Foundation ](https://egov.org.in/)is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
