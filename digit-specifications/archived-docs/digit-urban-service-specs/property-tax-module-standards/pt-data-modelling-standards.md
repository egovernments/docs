# Property Tax Data Model

Property services create a property, store it in the registry and various municipal activities like assessment, mutation and amalgamation take place. The service registries help track the properties and the taxes paid for them.

## PT Service Entity Details

* [eg\_pt\_property](pt-data-modelling-standards.md#eg_pt_property)
* [eg\_pt\_address](pt-data-modelling-standards.md#eg_pt_address-1)
* [eg\_pt\_institution](pt-data-modelling-standards.md#eg_pt_institution)
* [eg\_pt\_property\_migration](pt-data-modelling-standards.md#eg_pt_property_migration)
* [eg\_pt\_property\_audit](pt-data-modelling-standards.md#eg_pt_property_audit)
* [eg\_pt\_owner](pt-data-modelling-standards.md#eg_pt_owner)
* [eg\_pt\_asmt\_assessment ](pt-data-modelling-standards.md#eg_pt_asmt_assessment)
* [eg\_pt\_asmt\_unitusage](pt-data-modelling-standards.md#eg_pt_asmt_unitusage)
* [eg\_pt\_asmt\_document](pt-data-modelling-standards.md#eg_pt_asmt_document)
* [eg\_pt\_document](pt-data-modelling-standards.md#eg_pt_document)
* [eg\_pt\_unitusage\_audit](pt-data-modelling-standards.md#eg_pt_unitusage_audit)
* [eg\_pt\_asmt\_assessment\_audit](pt-data-modelling-standards.md#eg_pt_asmt_assessment_audit)
* [eg\_pt\_unit](pt-data-modelling-standards.md#eg_pt_unit)

## Data Constructs

### eg\_pt\_property

{% tabs %}
{% tab title="Description" %}
It is an immovable real asset with clear ownership, which can be a) a land parcel by itself or b) a land parcel together with a built structure or part of it along with its share of the land parcel.

A property is transferable by law or deed and can be put to a designated use.

This entity is used to create, modify, search or delete property records containing basic information related to land and owner. Can be integrated with other modules like Water and Sewerage or Trade License to act as a base entity against which water connection or trade license can be issued.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th width="163.19248806602812">Attribute Name</th><th width="198.18995921642198">Data Type</th><th width="250">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (128)</td><td>Unique Identifier of the Property for internal reference</td><td>Y</td></tr><tr><td><mark style="background-color:green;">propertyid (FK)</mark></td><td>character varying (256)</td><td>Unique Identifier of the Property</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (256)</td><td>Unique id for a tenant</td><td>Y</td></tr><tr><td>surveyid</td><td>character varying (256)</td><td>survey id of the Property</td><td>N</td></tr><tr><td>accountid</td><td>character varying (128)</td><td>UUID of the user to which the property will be associated</td><td>Y</td></tr><tr><td>oldpropertyid</td><td>character varying (128)</td><td>Old upic no of the Property. ULBs have the existing property in their system/manual records with their identification number, they want to continue the old reference number in this case the same identification number will be captured here.</td><td>N</td></tr><tr><td>status (FK - <em>Only active values considered as KEY</em>)</td><td>character varying (128)</td><td>Status of the property</td><td>Y</td></tr><tr><td>acknowledgementnumber</td><td>character varying (128)</td><td>Acknowldgement number given to citizen on submitting the application for creation or modification of the property.</td><td>Y</td></tr><tr><td>propertytype</td><td>character varying (256)</td><td>Type of a property like Private, Vacant Land, State Government, Central Government etc.</td><td>Y</td></tr><tr><td>ownershipcategory</td><td>character varying (256)</td><td>The type of ownership of the property</td><td>Y</td></tr><tr><td>usagecategory</td><td>character varying (256)</td><td>Property owners, these will be citizen users in system</td><td>Y</td></tr><tr><td>creationreason</td><td>character varying (256)</td><td>New property comes into system either property is newly constructed or existing property got sub divided. Here the reason for creation will be captured.</td><td>Y</td></tr><tr><td>nooffloors</td><td>bigint</td><td>no of floors in the property</td><td>Y</td></tr><tr><td>landarea</td><td>numeric (10,2)</td><td>Land area of the property in sq ft</td><td>Y</td></tr><tr><td>superbuiltuparea</td><td>numeric (10,2)</td><td>super builtup area of the complete property</td><td>Y</td></tr><tr><td>linkedproperties</td><td>character varying (2048)</td><td>Unique Identifier of the Properties from which the current proeprty is derived</td><td>N</td></tr><tr><td>source</td><td>character varying (128)</td><td>device type from request is sent - PC,mobile</td><td>Y</td></tr><tr><td>channel</td><td>character varying (128)</td><td>channel through which entity is created , like create,migration,update</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr><tr><td>additionaldetails</td><td>jsonb</td><td>Json object to capture any extra information which is not accommodated in the model</td><td>N</td></tr></tbody></table>


{% endtab %}

{% tab title="Mapping" %}
| Attribute Name        | Mapping Details                             |
| --------------------- | ------------------------------------------- |
| id                    | Property.id                                 |
| propertyid            | Property.propertyid                         |
| tenantid              | Property.tenantid                           |
| surveyid              | Property.surveyid                           |
| accountid             | Property.accountid                          |
| oldpropertyid         | Property.oldpropertyid                      |
| status                | Property.status                             |
| acknowledgementnumber | Property.acknowledgementnumber              |
| propertytype          | Property.propertytype                       |
| ownershipcategory     | Property.ownershipcategory                  |
| usagecategory         | Property.usagecategory                      |
| creationreason        | Property.creationreason                     |
| nooffloors            | Property.nooffloors                         |
| landarea              | Property.landarea                           |
| superbuiltuparea      | Property.superbuiltuparea                   |
| linkedproperties      | Property.linkedproperties                   |
| source                | Property.source                             |
| channel               | Property.channel                            |
| createdby             | Property.additionalDetails.createdby        |
| createdtime           | Property.additionalDetails.createdtime      |
| lastmodifiedby        | Property.additionalDetails.lastmodifiedby   |
| lastmodifiedtime      | Property.additionalDetails.lastmodifiedtime |
| additionaldetails     | Property.additionaldetails                  |


{% endtab %}
{% endtabs %}

### eg\_pt\_address

{% tabs %}
{% tab title="Description" %}
The postal location details of the listed property.

The geographical position where the item (in this case property) is situated on the earth.

This can be expressed as an Address, Digital ID or as Geo-coordinates.

Location can be situated under different jurisdictions which are captured in the fields characterising the location.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th width="261">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (256)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:red;">id (PK)</mark> </td><td>character varying (256)</td><td>system generated id for the address</td><td>Y</td></tr><tr><td><mark style="background-color:green;">propertyid (FK)</mark></td><td>character varying (256)</td><td>Unique identifier of the property</td><td>Y</td></tr><tr><td>doorno</td><td>character varying (128)</td><td>house number or door number</td><td>Y</td></tr><tr><td>plotno</td><td>character varying (256)</td><td>plot number of the house</td><td>N</td></tr><tr><td>buildingname</td><td>character varying (1024)</td><td>name of the building</td><td>N</td></tr><tr><td>street</td><td>character varying (1024)</td><td>street name</td><td>N</td></tr><tr><td>landmark</td><td>character varying (1024)</td><td>additional location detail to help find the property</td><td>N</td></tr><tr><td>city</td><td>character varying (512)</td><td>city of the address..can be representated by the tenantid</td><td>Y</td></tr><tr><td>pincode</td><td>character varying (16)</td><td>pincode of the address. Indian pincodes constitute numbers only</td><td>N</td></tr><tr><td>locality</td><td>character varying (128)</td><td>the locality in which the property is located</td><td>Y</td></tr><tr><td>district</td><td>character varying (256)</td><td>the district in which property is located</td><td>Y</td></tr><tr><td>region</td><td>character varying (256)</td><td>the region in which property is located</td><td>Y</td></tr><tr><td>state</td><td>character varying (256)</td><td>the state in which property is located</td><td>Y</td></tr><tr><td>country</td><td>character varying (512)</td><td>the country in which property is located</td><td>Y</td></tr><tr><td>latitude</td><td>numeric (9,6)</td><td>the latitude location details of the property</td><td>N</td></tr><tr><td>longitude</td><td>numeric (10,7)</td><td>the longitude location details of the property</td><td>N</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr><tr><td>additionaldetails</td><td>jsonb</td><td>Json object to capture any extra information which is not accommodated in the model</td><td>N</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name    | Mapping Details                               |
| ----------------- | --------------------------------------------- |
| tenantid          | Property.address.tenantid                     |
| id                | Property.address.id                           |
| propertyid        | Property.address.propertyid                   |
| doorno            | Property.address.doorno                       |
| plotno            | Property.address.plotno                       |
| buildingname      | Property.address.buildingname                 |
| street            | Property.address.street                       |
| landmark          | Property.address.landmark                     |
| city              | Property.address.city                         |
| pincode           | Property.address.pincode                      |
| locality          | Property.address.locality                     |
| district          | Property.address.district                     |
| region            | Property.address.region                       |
| state             | Property.address.state                        |
| country           | Property.address.country                      |
| latitude          | Property.address.geoLocation.latitude         |
| longitude         | Property.address.geoLocation.longitude        |
| createdby         | Property.address.auditDetailscreatedby        |
| createdtime       | Property.address.auditDetailscreatedtime      |
| lastmodifiedby    | Property.address.auditDetailslastmodifiedby   |
| lastmodifiedtime  | Property.address.auditDetailslastmodifiedtime |
| additionaldetails | Property.address.additionaldetails            |
{% endtab %}
{% endtabs %}

### eg\_pt\_institution

{% tabs %}
{% tab title="Description" %}
An organization, establishment, foundation, society, or the like - devoted to the promotion of a particular cause, value or program, especially characterized as useful for the public, education, research or charity.


{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th width="156">Attribute Name</th><th>Data Type</th><th width="250">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (128)</td><td>Unique Identifier of the Institution(UUID)</td><td>Y</td></tr><tr><td><mark style="background-color:green;">propertyid (FK)</mark></td><td>character varying (256)</td><td>Unique identifier of a property record</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (256)</td><td>tenant id of the Property</td><td>Y</td></tr><tr><td>name</td><td>character varying (1024)</td><td>Name of the institute</td><td>Y</td></tr><tr><td>nameofauthorizedperson</td><td>character varying (1024)</td><td>Name of the person who is taking action on behalf of institution</td><td>Y</td></tr><tr><td>type</td><td>character varying (128)</td><td>Institution type</td><td>Y</td></tr><tr><td>designation</td><td>character varying (128)</td><td>Designation of the person creating/updatingentity on behalf of the institution</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name         | Mapping Details                                    |
| ---------------------- | -------------------------------------------------- |
| id                     | Property.institution.id                            |
| propertyid             | Property.institution.propertyid                    |
| tenantid               | Property.institution.tenantid                      |
| name                   | Property.institution.name                          |
| nameofauthorizedperson | Property.institution.nameofauthorizedperson        |
| type                   | Property.institution.type                          |
| designation            | Property.institution.designation                   |
| createdby              | Property.institution.auditDetails.createdby        |
| createdtime            | Property.institution.auditDetails.createdtime      |
| lastmodifiedby         | Property.institution.auditDetails.lastmodifiedby   |
| lastmodifiedtime       | Property.institution.auditDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_property\_migration

{% tabs %}
{% tab title="Description" %}
Table to capture migration logs in batches to resume in case of failure. The entity stores the migrating legacy property registry details along with demand and collection balances.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th width="173">Attribute Name</th><th>Data Type</th><th width="254">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:green;">id (FK)</mark></td><td>character varying (128)</td><td>Unique identifier fo the entity</td><td>Y</td></tr><tr><td>batch</td><td>bigint</td><td>Order of the batch</td><td>Y</td></tr><tr><td>batchsize</td><td>bigint</td><td>Size of the current batch</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>Createdtime of the entity</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (256)</td><td>Unique id of the tenant ulb</td><td>Y</td></tr><tr><td>recordcount</td><td>bigint</td><td>Total record count till the current entry</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name | Mapping Details      |
| -------------- | -------------------- |
| id             | Property.id          |
| batch          | Property.batch       |
| batchsize      | Property.batchsize   |
| createdtime    | Property.createdtime |
| tenantid       | Property.tenantid    |
| recordcount    | Property.recordcount |
{% endtab %}
{% endtabs %}

### eg\_pt\_property\_audit

{% tabs %}
{% tab title="Description" %}
This entity captures all audit-related details for the property table.&#x20;


{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th width="163">Attribute Name</th><th>Data Type</th><th width="258">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:green;">audituuid (FK)</mark> </td><td>character varying (128)</td><td>Unique identifier of the entity record</td><td>Y</td></tr><tr><td>propertyid</td><td>character varying (128)</td><td>Unique identifier of the property record</td><td>Y</td></tr><tr><td>property</td><td>jsonb</td><td>Complete property object stored as json</td><td>Y</td></tr><tr><td>auditcreatedtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name   | Mapping Details           |
| ---------------- | ------------------------- |
| audituuid        | Property.audituuid        |
| propertyid       | Property.propertyid       |
| property         | Property.property         |
| auditcreatedtime | Property.auditcreatedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_owner

{% tabs %}
{% tab title="Description" %}
The owner of a property can be an individual/s or an organisation. The entity captures the property owner details.

Ownership is an important characteristic of the property tax module and impacts many other processes surrounding property tax like exemptions, assessments etc.&#x20;
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th>Data Type</th><th>Definition</th><th width="157">Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">ownerinfouuid (PK)</mark></td><td>character varying (256)</td><td>Unique identifier for the owner entity</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (256)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:green;">propertyid (FK)</mark></td><td>character varying (256)</td><td>Unique identifier for a property record</td><td>Y</td></tr><tr><td><mark style="background-color:green;">userid (FK)</mark></td><td>character varying (128)</td><td></td><td>Y</td></tr><tr><td>status</td><td>character varying (128)</td><td>status of the assessment determining its validity - active or cancelled</td><td>Y</td></tr><tr><td>isprimaryowner</td><td>boolean</td><td>The owner is primary or not</td><td>Y</td></tr><tr><td>ownertype</td><td>character varying (256)</td><td>Type of owner, based on this option exemptions are applied. This is master data defined in mdms.</td><td>Y</td></tr><tr><td>ownershippercentage</td><td>character varying (128)</td><td>Percentage of ownership of defined property</td><td>N</td></tr><tr><td>institutionid</td><td>character varying (128)</td><td>The id of the institution if the owner is the authorized person for one</td><td>N</td></tr><tr><td>relationship</td><td>character varying (128)</td><td>Relationship of guardian with the owner</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>


{% endtab %}

{% tab title="Mapping" %}
| Attribute Name      | Mapping Details                                  |
| ------------------- | ------------------------------------------------ |
| ownerinfouuid       | Property.owners.\*.ownerinfouuid                 |
| tenantid            | Property.owners.\*.tenantid                      |
| propertyid          | Property.owners.\*.propertyid                    |
| userid              | Property.owners.\*.userid                        |
| status              | Property.owners.\*.status                        |
| isprimaryowner      | Property.owners.\*.isprimaryowner                |
| ownertype           | Property.owners.\*.ownertype                     |
| ownershippercentage | Property.owners.\*.ownershippercentage           |
| institutionid       | Property.owners.\*.institutionid                 |
| relationship        | Property.owners.\*.relationship                  |
| createdby           | Property.owners.\*.auditDetails.createdby        |
| createdtime         | Property.owners.\*.auditDetails.createdtime      |
| lastmodifiedby      | Property.owners.\*.auditDetails.lastmodifiedby   |
| lastmodifiedtime    | Property.owners.\*.auditDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_asmt\_unitusage

{% tabs %}
{% tab title="Description" %}
The purpose for which the unit is put to use.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th width="186">Attribute Name</th><th width="177">Data Type</th><th width="264">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td>tenantid</td><td>character varying (256)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (256)</td><td>system generated id for the address</td><td>Y</td></tr><tr><td>assessmentid</td><td>character varying (256)</td><td>unique id of the assessment object</td><td>Y</td></tr><tr><td>unitid</td><td>character varying (64)</td><td>unique id of the unit</td><td>Y</td></tr><tr><td>usagecategory</td><td>character varying (256)</td><td>category of usages allowed for the property defined in the master</td><td>Y</td></tr><tr><td>occupancytype</td><td>character varying (64)</td><td>type of occupency - residential or commericial. will be validated with master data</td><td>Y</td></tr><tr><td>occupancydate</td><td>bigint</td><td>since when the occupancy of the unit started</td><td>Y</td></tr><tr><td>active</td><td>boolean</td><td>Whether the unit record is still active</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that last modified the objectusername (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name   | Mapping Details                                           |
| ---------------- | --------------------------------------------------------- |
| tenantid         | Assessment.unitUsageList.\*.tenantid                      |
| id               | Assessment.unitUsageList.\*.id                            |
| assessmentid     | Assessment.unitUsageList.\*.assessmentid                  |
| unitid           | Assessment.unitUsageList.\*.unitid                        |
| usagecategory    | Assessment.unitUsageList.\*.usagecategory                 |
| occupancytype    | Assessment.unitUsageList.\*.occupancytype                 |
| occupancydate    | Assessment.unitUsageList.\*.occupancydate                 |
| active           | Assessment.unitUsageList.\*.active                        |
| createdby        | Assessment.unitUsageList.\*.auditDetails.createdby        |
| createdtime      | Assessment.unitUsageList.\*.auditDetails.createdtime      |
| lastmodifiedby   | Assessment.unitUsageList.\*.auditDetails.lastmodifiedby   |
| lastmodifiedtime | Assessment.unitUsageList.\*.auditDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_asmt\_document

{% tabs %}
{% tab title="Description" %}
Document details relating to the assessment
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="168">Data Type</th><th width="276">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (128)</td><td>Unique identifier of the entity record</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (128)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:green;">entityid (FK)</mark></td><td>character varying (128)</td><td>Id of the assessment</td><td>Y</td></tr><tr><td>documenttype</td><td>character varying (128)</td><td>unique document type code, should be validated with document type master</td><td>Y</td></tr><tr><td>filestoreid</td><td>character varying (128)</td><td>File store reference key</td><td>Y</td></tr><tr><td>documentuid</td><td>character varying (128)</td><td>The unique id (Pancard Number, Aadhar etc.) of the given document</td><td>Y</td></tr><tr><td>status</td><td>character varying (128)</td><td>status of the document , deleted documents will become INACTIVE</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name   | Mapping Details                                            |
| ---------------- | ---------------------------------------------------------- |
| id               | Assessment.documents.\*.id                                 |
| tenantid         | Assessment.documents.\*.tenantid                           |
| entityid         | Assessment.documents.\*.entityid                           |
| documenttype     | Assessment.documents.\*.documenttype                       |
| filestoreid      | Assessment.documents.\*.filestoreid                        |
| documentuid      | Assessment.documents.\*.documentuid                        |
| status           | Assessment.documents.\*.status                             |
| createdby        | Assessment.documents.\*.additionalDetails.createdby        |
| createdtime      | Assessment.documents.\*.additionalDetails.createdtime      |
| lastmodifiedby   | Assessment.documents.\*.additionalDetails.lastmodifiedby   |
| lastmodifiedtime | Assessment.documents.\*.additionalDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_document

{% tabs %}
{% tab title="Description" %}
Document details related to the property
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="167">Data Type</th><th width="276">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (128)</td><td>system id of the Document</td><td>Y</td></tr><tr><td><mark style="background-color:green;">tenantid (FK)</mark></td><td>character varying (128)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:green;">entityid (FK)</mark></td><td>character varying (128)</td><td>id of the property</td><td>Y</td></tr><tr><td>documenttype</td><td>character varying (128)</td><td>unique document type code, should be validated with document type master</td><td>Y</td></tr><tr><td>filestoreid</td><td>character varying (128)</td><td>File store reference key</td><td>Y</td></tr><tr><td>documentuid</td><td>character varying (128)</td><td>The unique id(Pancard Number,Adhar etc.) of the given Document</td><td>Y</td></tr><tr><td>status</td><td>character varying (128)</td><td>status of the document , deleted documents will become INACTIVE</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name   | Mapping Details                                     |
| ---------------- | --------------------------------------------------- |
| id               | Property.documents.\*.id                            |
| tenantid         | Property.documents.\*.tenantid                      |
| entityid         | Property.documents.\*.entityid                      |
| documenttype     | Property.documents.\*.documenttype                  |
| filestoreid      | Property.documents.\*.filestoreid                   |
| documentuid      | Property.documents.\*.documentuid                   |
| status           | Property.documents.\*.status                        |
| createdby        | Property.documents.\*.auditDetails.createdby        |
| createdtime      | Property.documents.\*.auditDetails.createdtime      |
| lastmodifiedby   | Property.documents.\*.auditDetails.lastmodifiedby   |
| lastmodifiedtime | Property.documents.\*.auditDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_unitusage\_audit

{% tabs %}
{% tab title="Description" %}
Audit for eg\_pt\_asmt\_unit\_usage
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="168">Data Type</th><th>Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td>tenantid</td><td>character varying (256)</td><td>Unique identifier for a tenant to which user primarily belongs</td><td>Y</td></tr><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (256)</td><td>Unique identifier of the entity record</td><td>Y</td></tr><tr><td>assessmentid</td><td>character varying (256)</td><td>Unique identifier of the assessment identity record</td><td>Y</td></tr><tr><td>unitid</td><td>character varying (64)</td><td>unique uuid of the unit for which usage is being stated</td><td>Y</td></tr><tr><td>usagecategory</td><td>character varying (256)</td><td>category of usages allowed for the property defined in the master</td><td>Y</td></tr><tr><td>occupancytype</td><td>character varying (64)</td><td>type of occupancy - residential or commericial. will be validated with master data</td><td>Y</td></tr><tr><td>occupancydate</td><td>bigint</td><td>since when the occupancy of the unit started</td><td>Y</td></tr><tr><td>active</td><td>boolean</td><td>Whether the assessment is active or has become history</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr><tr><td>auditcreatedtime</td><td>bigint</td><td>createdtime for the audit entry</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name   | Mapping Details                              |
| ---------------- | -------------------------------------------- |
| tenantid         | Assessment.unitUsageList.\*.tenantid         |
| id               | Assessment.unitUsageList.\*.id               |
| assessmentid     | Assessment.unitUsageList.\*.assessmentid     |
| unitid           | Assessment.unitUsageList.\*.unitid           |
| usagecategory    | Assessment.unitUsageList.\*.usagecategory    |
| occupancytype    | Assessment.unitUsageList.\*.occupancytype    |
| occupancydate    | Assessment.unitUsageList.\*.occupancydate    |
| active           | Assessment.unitUsageList.\*.active           |
| createdby        | Assessment.unitUsageList.\*.createdby        |
| createdtime      | Assessment.unitUsageList.\*.createdtime      |
| lastmodifiedby   | Assessment.unitUsageList.\*.lastmodifiedby   |
| lastmodifiedtime | Assessment.unitUsageList.\*.lastmodifiedtime |
| auditcreatedtime | Assessment.unitUsageList.\*.auditcreatedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_asmt\_assessment\_audit

{% tabs %}
{% tab title="Description" %}
This table captures and stores the property assessment audit details.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="176">Data Type</th><th width="275">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (256)</td><td>Unique identifier of the entity record</td><td>Y</td></tr><tr><td>tenantid</td><td>character varying (256)</td><td>tenant id of the Property</td><td>Y</td></tr><tr><td>assessmentnumber</td><td>character varying (64)</td><td>Assessment number alloted to the assessment record of the property</td><td>Y</td></tr><tr><td>financialyear</td><td>character varying (256)</td><td>Financial year for which the assessment generated</td><td>Y</td></tr><tr><td>propertyid</td><td>character varying (256)</td><td>unique id of the property which is being assessed</td><td>Y</td></tr><tr><td>status</td><td>character varying (64)</td><td>status of the assessment determining its validity - active or cancelled</td><td>Y</td></tr><tr><td>source</td><td>character varying (64)</td><td>device type from request is sent - PC, mobile</td><td>Y</td></tr><tr><td>channel</td><td>character varying (256)</td><td>channel through which entity is created, migrated, or updated</td><td>Y</td></tr><tr><td>assessmentdate</td><td>bigint</td><td>date on which assessment is done</td><td>Y</td></tr><tr><td>additionaldetails</td><td>jsonb</td><td>json field to collect undefined new fields</td><td>N</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr><tr><td>auditcreatedtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name    | Mapping Details                          |
| ----------------- | ---------------------------------------- |
| id                | Assessment.id                            |
| tenantid          | Assessment.tenantid                      |
| assessmentnumber  | Assessment.assessmentnumber              |
| financialyear     | Assessment.financialyear                 |
| propertyid        | Assessment.propertyid                    |
| status            | Assessment.status                        |
| source            | Assessment.source                        |
| channel           | Assessment.channel                       |
| assessmentdate    | Assessment.assessmentdate                |
| additionaldetails | Assessment.additionaldetails             |
| createdby         | Assessment.auditDetails.createdby        |
| createdtime       | Assessment.auditDetails.createdtime      |
| lastmodifiedby    | Assessment.auditDetails.lastmodifiedby   |
| lastmodifiedtime  | Assessment.auditDetails.lastmodifiedtime |
| auditcreatedtime  | Assessment.auditcreatedtime              |
{% endtab %}
{% endtabs %}

### eg\_pt\_asmt\_assessment

{% tabs %}
{% tab title="Description" %}
The assessment set of services inside the property module is used for assessing the value of a property in a given time frame and collecting taxes for the same. Assessment is a snapshot of Property for a given transaction on that Property.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="178">Data Type</th><th width="259">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (256)</td><td>Unique identifier of the entity record</td><td>Y</td></tr><tr><td>tenantid (Unique constraint)</td><td>character varying (256)</td><td>tenant id of the Property</td><td>Y</td></tr><tr><td>assessmentnumber (Unique constraint)</td><td>character varying (64)</td><td>Assessment number alloted to the assessment record of the property</td><td>Y</td></tr><tr><td>financialyear <em>(can act as unique constraint when enabled by config)</em></td><td>character varying (256)</td><td>Financial year for which the assessment generated</td><td>Y</td></tr><tr><td>propertyid <em>(can act as unique constraint when enabled by config)</em></td><td>character varying (256)</td><td>unique id of the property which is being assessed</td><td>Y</td></tr><tr><td>status</td><td>character varying (64)</td><td>status of the assessment determining its validity - active or cancelled</td><td>Y</td></tr><tr><td>source</td><td>character varying (64)</td><td>device type from request is sent - PC,mobile</td><td>Y</td></tr><tr><td>channel</td><td>character varying (256)</td><td>channel through which entity is created , like create,migration,update</td><td>Y</td></tr><tr><td>assessmentdate</td><td>bigint</td><td>date on which assessment is done in the applicaton</td><td>Y</td></tr><tr><td>additionaldetails</td><td>jsonb</td><td>json fields for undefined additional fields</td><td>N</td></tr><tr><td>createdby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (64)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
| Attribute Name    | Mapping Details                          |
| ----------------- | ---------------------------------------- |
| id                | Assessment.id                            |
| tenantid          | Assessment.tenantid                      |
| assessmentnumber  | Assessment.assessmentnumber              |
| financialyear     | Assessment.financialyear                 |
| propertyid        | Assessment.propertyid                    |
| status            | Assessment.status                        |
| source            | Assessment.source                        |
| channel           | Assessment.channel                       |
| assessmentdate    | Assessment.assessmentdate                |
| additionaldetails | Assessment.additionaldetails             |
| createdby         | Assessment.auditDetails.createdby        |
| createdtime       | Assessment.auditDetails.createdtime      |
| lastmodifiedby    | Assessment.auditDetails.lastmodifiedby   |
| lastmodifiedtime  | Assessment.auditDetails.lastmodifiedtime |
{% endtab %}
{% endtabs %}

### eg\_pt\_unit

{% tabs %}
{% tab title="Description" %}
The smallest undividable entity within a property - Independent property might have multiple units, apartments can themselves be only one unit at times.

Part or Portion of the Property (with clear demarcation) for which at least one of the property tax factors (Use, Occupancy, Structure category,  Age etc) is different is called a unit of the property.&#x20;

Units contain a unique combination of traits such as usage, ownership, occupancy, structure type etc. A combination of such units constitutes the property.
{% endtab %}

{% tab title="Attributes" %}
<table><thead><tr><th>Attribute Name</th><th width="176">Data Type</th><th width="268">Definition</th><th>Mandatory (Y/N)</th></tr></thead><tbody><tr><td><mark style="background-color:red;">id (PK)</mark></td><td>character varying (128)</td><td>Unique identifier of the unit record</td><td>Y</td></tr><tr><td><mark style="background-color:red;">tenantid (PK)</mark> </td><td>character varying (256)</td><td>tenant id of the Property</td><td>Y</td></tr><tr><td><mark style="background-color:green;">propertyid (FK)</mark></td><td>character varying (128)</td><td>Unique identifier of the property record</td><td>Y</td></tr><tr><td>floorno</td><td>bigint</td><td>floor number of the Unit</td><td>Y</td></tr><tr><td>unittype</td><td>character varying (256)</td><td>Unit type is master data. example: Building, Room, Kitchen etc.</td><td>Y</td></tr><tr><td>usagecategory</td><td>character varying (2048)</td><td>This is about the usage of the property like Residential, Non-residential, Mixed(Property witch is gettiong used for Residential, Non-residential purpose)</td><td>Y</td></tr><tr><td>occupancytype</td><td>character varying (256)</td><td>Type of occupancy of the unit</td><td>Y</td></tr><tr><td>occupancydate</td><td>bigint</td><td>Date on which unit is occupied</td><td>Y</td></tr><tr><td>carpetarea</td><td>numeric (10,2)</td><td>Total built up area in sq ft(built-up area = carpet area + areas covered by walls)</td><td>Y</td></tr><tr><td>builtuparea</td><td>numeric (10,2)</td><td>Total built up area in sq ft(built-up area = carpet area + areas covered by walls)</td><td>Y</td></tr><tr><td>plintharea</td><td>numeric (10,2)</td><td>Area of the extension builtup of the Unit, Like balcony, sitouts.</td><td>Y</td></tr><tr><td>superbuiltuparea</td><td>numeric (10,2)</td><td>Total built up area in sq ft(built-up area + Common area = Super built-up area)</td><td>Y</td></tr><tr><td>arv</td><td>numeric (10,2)</td><td>Annual rental value of the unit</td><td>Y</td></tr><tr><td>constructiontype</td><td>character varying (1024)</td><td>Construction type is defined in MDMS ConstructionTypeMaster</td><td>N</td></tr><tr><td>constructiondate</td><td>bigint</td><td>The date when the property was constructed</td><td>N</td></tr><tr><td>dimensions</td><td>json</td><td>The dimensions of the plot or building or any unit</td><td>N</td></tr><tr><td>active</td><td>boolean</td><td>Whether the unit record is still active</td><td>Y</td></tr><tr><td>createdby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that created the object</td><td>Y</td></tr><tr><td>createdtime</td><td>bigint</td><td>epoch of the time object is created</td><td>Y</td></tr><tr><td>lastmodifiedby</td><td>character varying (128)</td><td>username (preferred) or userid of the user that last modified the object</td><td>Y</td></tr><tr><td>lastmodifiedtime</td><td>bigint</td><td>epoch of the time object is modified last</td><td>Y</td></tr></tbody></table>
{% endtab %}

{% tab title="Mapping" %}
<table><thead><tr><th width="319.76237623762376">Attribute Name</th><th>Mapping Details</th></tr></thead><tbody><tr><td>id</td><td>Property.units.*.id</td></tr><tr><td>tenantid</td><td>Property.units.*.tenantid</td></tr><tr><td>propertyid</td><td>Property.units.*.propertyid</td></tr><tr><td>floorno</td><td>Property.units.*.floorno</td></tr><tr><td>unittype</td><td>Property.units.*.unittype</td></tr><tr><td>usagecategory</td><td>Property.units.*.usagecategory</td></tr><tr><td>occupancytype</td><td>Property.units.*.occupancytype</td></tr><tr><td>occupancydate</td><td>Property.units.*.occupancydate</td></tr><tr><td>carpetarea</td><td>Property.units.*.constructionDetail.carpetarea</td></tr><tr><td>builtuparea</td><td>Property.units.*.constructionDetail.builtuparea</td></tr><tr><td>plintharea</td><td>Property.units.*.constructionDetail.plintharea</td></tr><tr><td>superbuiltuparea</td><td>Property.units.*.constructionDetail.superbuiltuparea</td></tr><tr><td>arv</td><td>Property.units.*.arv</td></tr><tr><td>constructiontype</td><td>Property.units.*.constructionDetail.constructiontype</td></tr><tr><td>constructiondate</td><td>Property.units.*.constructionDetail.constructiondate</td></tr><tr><td>dimensions</td><td>Property.units.*.constructionDetail.dimensions</td></tr><tr><td>active</td><td>Property.units.*.active</td></tr><tr><td>createdby</td><td>Property.units.*.additionalDetails.createdby</td></tr><tr><td>createdtime</td><td>Property.units.*.additionalDetails.createdtime</td></tr><tr><td>lastmodifiedby</td><td>Property.units.*.additionalDetails.lastmodifiedby</td></tr><tr><td>lastmodifiedtime</td><td>Property.units.*.additionalDetails.lastmodifiedtime</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

## Mapping Constructs

![](<../../../.gitbook/assets/image (8).png>)



[![Creative Commons License](https://i.creativecommons.org/l/by/4.0/80x15.png)](http://creativecommons.org/licenses/by/4.0/)All content on this page by [eGov Foundation ](https://egov.org.in/)is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).
