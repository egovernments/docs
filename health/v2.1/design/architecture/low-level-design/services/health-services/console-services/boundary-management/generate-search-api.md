# Generate Search API

### Endpoint

* **Endpoint:** `/boundary-management/v1/_generate-search`
* **Method:** `POST`

### Purpose

Use this endpoint to poll a template generation job.

Search by job `id`, or by `tenantId` and `hierarchyType`.

If no generated template exists yet for the requested hierarchy, the service can trigger generation instead of returning an empty result.

### Request Structure

#### Query Parameters

* `tenantId` — required.
* `hierarchyType` — required when `id` is not provided.
* `id` — optional.
* `referenceId` — optional.

#### Body Parameters

* `RequestInfo` — request metadata and user context.

### Request Examples

Search by hierarchy:

```
POST /boundary-management/v1/_generate-search?tenantId=mz&hierarchyType=ADMIN
```

Search by job id:

```
POST /boundary-management/v1/_generate-search?tenantId=mz&id=550e8400-e29b-41d4-a716-446655440000
```

Example body:

```json
{
  "RequestInfo": {
    "apiId": "Rainmaker",
    "authToken": "{{authToken}}",
    "msgId": "1761036073664|en_MZ"
  }
}
```

### Response Structure

A successful response returns the current generation record.

Key fields:

* `id` — generation job id.
* `tenantId` — tenant for the job.
* `hierarchyType` — hierarchy used for the template.
* `fileStoreId` — generated file id when the job is complete.
* `status` — current job status.
* `locale` — locale used for headers and sheet labels.
* `referenceId` — optional campaign or project reference.
* `additionalDetails.error` — error details when the job fails.

### Flow

1. Client calls `_generate-search`.
2. Service looks up the matching generation row.
3. If the row exists, it returns the current status.
4. If the row is complete, it also returns `fileStoreId`.
5. If no row exists, the service can start generation for that hierarchy.
6. Client keeps polling until the status is terminal.

### Status States

* `inprogress`
* `completed`
* `failed`
* `expired`
