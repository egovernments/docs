# Process Search API

### Endpoint

* **Endpoint:** `/boundary-management/v1/_process-search`
* **Method:** `POST`

### Purpose

Use this endpoint to poll a boundary-processing job.

It returns the current status of a previously submitted `_process` request.

When processing completes, the response includes the processed output file id.

### Request Structure

#### Query Parameters

* `tenantId` — required.
* `id` — optional.
* `hierarchyType` — optional.
* `referenceId` — optional.

#### Body Parameters

* `RequestInfo` — request metadata and user context.

### Request Examples

Search by job id:

```
POST /boundary-management/v1/_process-search?tenantId=mz&id=650e8400-e29b-41d4-a716-446655440000
```

Search by hierarchy and reference:

```
POST /boundary-management/v1/_process-search?tenantId=mz&hierarchyType=ADMIN&referenceId=CAMP-001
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

A successful response returns the current processing record.

Key fields:

* `id` — process job id.
* `tenantId` — tenant for the job.
* `hierarchyType` — hierarchy used during processing.
* `fileStoreId` — original uploaded file id.
* `processedFileStoreId` — processed output file id when complete.
* `action` — processing action, such as `create`.
* `status` — current job status.
* `referenceId` — optional campaign or project reference.
* `additionalDetails.error` — error details when the job fails.

### Flow

1. Client calls `_process-search`.
2. Service looks up the matching process row.
3. It returns the latest status for that upload.
4. If processing is complete, it returns `processedFileStoreId`.
5. Client keeps polling until the status is terminal.

### Status States

* `inprogress`
* `completed`
* `failed`
* `invalid`
