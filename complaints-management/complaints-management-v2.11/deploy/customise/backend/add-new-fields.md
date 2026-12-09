---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/customise/backend/add-new-fields
---

# Add New Fields

## Overview

This guide walks you through the **end-to-end process** of introducing a new field (e.g., `landmark`) in the **CMS service module**, starting from backend model changes to data persistence and validations.

Adding a new field typically involves changes across multiple layers:

* Java models (domain classes)
* Validation and enrichment logic
* Row mapping from DB
* Persister and indexer configurations

This ensures the field is:

* Captured in incoming requests
* Validated or enriched if needed
* Persisted to the database
* Indexed for search
* Returned in query results

***

## Steps&#x20;

{% stepper %}
{% step %}
### Add a field in the model

In `Service.java` (or the appropriate domain class):

```java
private String landmark;
```
{% endstep %}

{% step %}
### Add validation (optional)

In the `validateCreate()` method inside the Validator class:

```java
if (request.getLandmark() == null) {
    throw new CustomException("PGR.LANDMARK_REQUIRED", "Landmark is required");
}
```
{% endstep %}

{% step %}
### Enrich the Request (optional)

In `enrichCreateRequest()` method:

```java
if (request.getLandmark() == null) {
    request.setLandmark("Default");
}
```
{% endstep %}

{% step %}
### Map DB Result (RowMapper)

In `PGRRowMapper.java`:

```java
service.setLandmark(rs.getString("landmark"));
```
{% endstep %}

{% step %}
### Update Persister Configuration

In `persister.yml`, under `save-pgr-request` and `update-pgr-request` topics:

```yaml
- jsonPath: $.Service.landmark
  dbColumn: landmark
  type: STRING
```

👉 After updating, **restart the Persister service**.
{% endstep %}

{% step %}
### Update Persister Configuration

In `indexer.yml`, under `save-pgr-request` and `update-pgr-request` topics:

```yaml
- jsonPath: $.Service.landmark
  dbColumn: landmark
  type: STRING
```

👉 After updating, **restart the Indexer service**.
{% endstep %}

{% step %}
### Add to Search Query (Optional)

If you want to search/filter by `landmark`:

* Update the query in `PGRQueryBuilder.java`
* Add it to the parameter map

Your new field is now fully integrated into the CMS backend — from request to persistence.
{% endstep %}
{% endstepper %}
