---
description: >-
  Configure document categories and verify file storage so that DIGIT 3.0
  services and portals can upload and download documents.
---

# Filestore

## Overview

This page explains how to configure the Filestore service for a tenant: the storage backend it writes to and the document categories that govern every upload. It is for implementers who enable document upload in their portals and services.&#x20;

Filestore lets portals and services upload documents, such as application attachments, and download them later. Configure it with the DIGIT command-line interface (CLI) or the Filestore application programming interface (API). Filestore keeps file bytes in object storage and file metadata in PostgreSQL. Services and portals refer to files by their `fileStoreId`.

* **Storage.** The installer deploys an in-cluster **MinIO** (Amazon Simple Storage Service (S3)-compatible) in the `backbone` namespace. Filestore writes to the bucket `unified-dev-bucket-s3`, which `03-backbone.sh` creates. The MinIO chart creates no bucket itself.
* **Document categories.** Every upload names a `module`. Filestore looks up a document category whose **`type` equals that module**, and validates each file against the first matching category: the category must be active, and the file must match its allowed formats and size limits. For known extensions (for example `.pdf`, `.jpg`, `.png`, `.docx`) the file content must also match the extension. Without a matching category, the upload fails. A pre-signed upload uniform resource locator (URL) request is checked for an active category and an allowed format only; the size limits apply to multipart uploads.

## Pre-requisites

```bash
export DIGIT_URL=https://my-digit.example.org   # public URL of the API gateway (Kong)
export TENANT=<TENANT-CODE>                       # tenant code, for example MYTENANT
export TOKEN=<access-token>                       # see Tenant Onboarding > Mint an access token
```

To obtain a token, see Mint an access token. For CLI setup, see DIGIT CLI.

Through Kong, you send `X-Tenant-ID` but not `X-User-ID`: the `header-enrichment` plugin injects the caller's identity from the JSON Web Token (JWT).

## Use Cases

* Let citizens and employees attach supporting documents to applications.
* Restrict each document type to allowed formats and size limits.
* Mark categories that hold sensitive data.
* Upload large files directly to storage through pre-signed URLs.
* Store files in the in-cluster MinIO or in a managed S3 bucket.

## Steps

#### 1. Check the storage configuration

The installer configures Filestore for the in-cluster MinIO; see Sample Configuration for the values. To use a managed S3 bucket instead, override these values in the `filestore` chart and create the bucket yourself.

Confirm the bucket exists (the installer creates it in `03-backbone.sh`; run this only if uploads fail with `NoSuchBucket`):

```bash
kubectl exec -n backbone minio-0 -- sh -c \
  'mc alias set local http://localhost:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD" >/dev/null && mc mb -p local/unified-dev-bucket-s3'
```

#### 2. Log in with the CLI

Skip this step if you use only the API.

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant "$TENANT" --username <admin-email> --password-stdin <<< "$PW"
```

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster URL. If a service command fails with `401 "Token rejected by Keycloak"`, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`.
{% endhint %}

#### 3. Create a document category

**With the CLI:**

```bash
digit create-filestore-document-category \
  --code TRADE_LICENSE_DOCS \
  --type business-license \
  --allowed-format pdf --allowed-format jpg \
  --min-size 1KB --max-size 5MB \
  --description "Supporting documents for trade licence applications" \
  --active
```

Uploads with `--module business-license` are now validated against this category.

**With the API:**

```bash
curl -s -X POST "$DIGIT_URL/filestore/v3/document-categories" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -H "Content-Type: application/json" \
  -d '{
    "code": "TRADE_LICENSE_DOCS",
    "type": "business-license",
    "allowedFormats": ["pdf", "jpg"],
    "minSize": "1KB",
    "maxSize": "5MB",
    "isSensitive": false,
    "description": "Supporting documents for trade licence applications",
    "isActive": true
  }'
```

#### 4. Upload a test file

**With the CLI:**

```bash
digit upload-file --file ./sample.pdf --module business-license --tag TRADE_LICENSE_DOCS
```

For large files, use a pre-signed URL:

```bash
digit create-file-upload-url --file-name sample.pdf --content-type application/pdf \
  --module business-license --tag TRADE_LICENSE_DOCS
# upload the bytes to the returned preSignedUrl, then:
digit confirm-file-upload --file-store-id <fileStoreId>
```

**With the API (multipart):**

```bash
curl -s -X POST "$DIGIT_URL/filestore/v3/files/upload?module=business-license&tag=TRADE_LICENSE_DOCS" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT" \
  -F "file=@./sample.pdf"
```

#### 5. Read it back

```bash
digit search-files --tag TRADE_LICENSE_DOCS
digit get-file-download-urls --file-store-id <fileStoreId>
digit download-file --file-store-id <fileStoreId> --output ./downloaded.pdf
```

## Sample Configuration

The `filestore` chart configures the service through environment variables. The installer's values point it at the in-cluster MinIO:

<table><thead><tr><th width="146.9375">Variable</th><th width="202.1484375">Installer value</th><th>Meaning</th></tr></thead><tbody><tr><td><code>S3_SOURCE</code></td><td><code>s3</code></td><td><code>s3</code> uses the S3 API (MinIO or Amazon Web Services (AWS) S3). Any other value stores files on local disk under <code>FILESTORE_LOCAL_DIR</code> (default <code>/tmp/filestore-data</code>), which is for local development only.</td></tr><tr><td><code>S3_ENDPOINT</code></td><td><code>minio.backbone.svc.cluster.local:9000</code></td><td>S3 endpoint, <code>host:port</code>. Service default: <code>s3.ap-south-1.amazonaws.com</code>.</td></tr><tr><td><code>S3_USE_SSL</code></td><td><code>false</code></td><td>Use HTTPS to reach the endpoint. Service default: <code>true</code>.</td></tr><tr><td><code>S3_REGION</code></td><td><code>ap-south-1</code></td><td>Bucket region.</td></tr><tr><td><code>S3_BUCKET</code>, <code>S3_READ_BUCKET</code></td><td><code>unified-dev-bucket-s3</code></td><td>Write and read buckets.</td></tr><tr><td><code>S3_ACCESS_KEY</code>, <code>S3_SECRET_KEY</code></td><td>From the <code>minio</code> secret (<code>accesskey</code>, <code>secretkey</code>)</td><td>Storage credentials.</td></tr></tbody></table>

The request body in step 3 is a complete sample of a document category.

## Data Model

#### Document category

<table><thead><tr><th width="189.1953125">Field</th><th width="116.70703125">Required</th><th>Description</th></tr></thead><tbody><tr><td><code>code</code></td><td>Yes</td><td>Category code, 2 to 64 characters. Cannot be changed after creation.</td></tr><tr><td><code>type</code></td><td>Yes</td><td>Category type, 2 to 64 characters. Uploads match on this value through their <code>module</code>. Cannot be changed after creation.</td></tr><tr><td><code>allowedFormats</code></td><td>Yes</td><td>Permitted file extensions, for example <code>["pdf", "jpg"]</code>. Matched case-insensitively; a leading dot is optional. An empty list allows any format.</td></tr><tr><td><code>minSize</code>, <code>maxSize</code></td><td>No</td><td>Number and unit with no space, units in upper case: <code>512KB</code>, <code>2MB</code>, <code>1.5GB</code>.</td></tr><tr><td><code>isSensitive</code></td><td>Yes</td><td>Boolean. Marks the category as holding sensitive data. The request is rejected when it is absent.</td></tr><tr><td><code>description</code></td><td>No</td><td>Up to 256 characters. Cannot be changed after creation.</td></tr><tr><td><code>isActive</code></td><td>No</td><td>Boolean. When omitted it is <code>false</code>, so the category is <strong>inactive</strong>. Set it explicitly.</td></tr></tbody></table>

`PUT /filestore/v3/document-categories/{docCode}` validates the same fields as create and then **replaces** `allowedFormats`, `isActive`, `isSensitive`, `minSize` and `maxSize` with the values in the request. Send the complete category: a request without `isActive: true` deactivates it. The CLI's `update-filestore-document-category` reads the category first and changes only the flags you pass.

#### Endpoints

<table><thead><tr><th width="177.625">Method</th><th width="265.13671875">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/filestore/v3/document-categories</code></td><td>Create a category</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/document-categories</code></td><td>Search categories. Optional query parameters: <code>type</code>, <code>docCode</code>, <code>isSensitive</code> (<code>true</code> or <code>false</code>), <code>limit</code>, <code>offset</code></td></tr><tr><td><code>GET</code> / <code>PUT</code> / <code>DELETE</code></td><td><code>/filestore/v3/document-categories/{docCode}</code></td><td>Read, update, delete a category</td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/upload</code></td><td>Multipart upload: parts <code>file</code> (repeatable), parameters <code>module</code>, <code>tag</code>, <code>ownerIds</code></td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/upload-url</code></td><td>Get a pre-signed upload URL: <code>{fileName, contentType, module, tag, ownerIds}</code></td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/confirm-upload</code></td><td>Register a file uploaded through a pre-signed URL</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/files</code></td><td>Search file metadata by <code>tag</code>, <code>ownerIds</code> or <code>fileStoreIds</code> (comma-separated); at least one is required</td></tr><tr><td><code>GET</code> / <code>DELETE</code></td><td><code>/filestore/v3/files/{fileStoreId}</code></td><td>Download the file content, delete a file</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/files/download-urls?fileStoreIds=</code></td><td>Get pre-signed download URLs (<code>fileStoreIds</code> comma-separated)</td></tr></tbody></table>

Pre-signed upload and download URLs are valid for one hour. Every endpoint requires the `X-Tenant-ID` header. Each operation also has a twin under `/filestore/v3/canonical/...` that carries the request metadata in the body instead of headers.

#### Permissions

The tenant realm's authorisation rules (created by the account service from `realm_config.json`) grant File Store access as follows:

<table><thead><tr><th width="246.5546875">Role</th><th>Covers</th></tr></thead><tbody><tr><td><code>view:document-category</code></td><td><code>GET</code> on <code>/filestore/v3/document-categories</code> and <code>/filestore/v3/document-categories/{docCode}</code></td></tr><tr><td><code>manage:document-category</code></td><td><code>POST</code>, <code>PUT</code> and <code>DELETE</code> on document categories</td></tr><tr><td><code>view:file</code></td><td><code>GET /filestore/v3/files</code>, <code>GET /filestore/v3/files/{fileStoreId}</code>, <code>GET /filestore/v3/files/download-urls</code></td></tr><tr><td><code>upload:file</code></td><td><code>POST</code> on <code>files/upload</code>, <code>files/upload-url</code> and <code>files/confirm-upload</code></td></tr><tr><td><code>delete:file</code></td><td><code>DELETE /filestore/v3/files/{fileStoreId}</code></td></tr><tr><td><code>EMPLOYEE</code>, <code>CITIZEN</code></td><td>Upload, confirm, download (<code>files/{fileStoreId}</code> and <code>files/download-urls</code>) and delete files. Not file search, and not category reads on <code>/filestore/v3/document-categories</code></td></tr><tr><td><code>SUPERUSER</code></td><td>Every permission, including the above</td></tr></tbody></table>

The canonical (`/filestore/v3/canonical/...`) endpoints are granted to `SUPERUSER` only. If portals must read categories with an `EMPLOYEE` or `CITIZEN` token, assign `view:document-category` to those users. See Users, Roles & Access.

### Command reference

<table><thead><tr><th width="262.8203125">Command</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-filestore-document-category</code></td><td><code>--code</code>, <code>--type</code>, <code>--allowed-format</code> (repeatable) (required); <code>--min-size</code>, <code>--max-size</code>, <code>--description</code>, <code>--sensitive</code>, <code>--active</code></td></tr><tr><td><code>update-filestore-document-category</code></td><td><code>--code</code> (required); <code>--allowed-format</code>, <code>--min-size</code>, <code>--max-size</code>, <code>--sensitive</code>, <code>--active</code> (<code>--active=false</code> deactivates)</td></tr><tr><td><code>search-filestore-document-category</code></td><td><code>--code</code>, <code>--type</code>, <code>--sensitive</code>, <code>--limit</code>, <code>--offset</code></td></tr><tr><td><code>delete-filestore-document-category</code></td><td><code>--code</code> (required)</td></tr><tr><td><code>upload-file</code></td><td><code>--file</code> (repeatable, required), <code>--module</code>, <code>--tag</code>, <code>--owner-id</code></td></tr><tr><td><code>create-file-upload-url</code></td><td><code>--file-name</code>, <code>--content-type</code>, <code>--module</code>, <code>--tag</code> (required); <code>--owner-id</code></td></tr><tr><td><code>confirm-file-upload</code></td><td><code>--file-store-id</code> (required)</td></tr><tr><td><code>get-file-download-urls</code></td><td><code>--file-store-id</code> (repeatable, required)</td></tr><tr><td><code>search-files</code></td><td><code>--file-store-id</code>, <code>--owner-id</code>, <code>--tag</code></td></tr><tr><td><code>download-file</code></td><td><code>--file-store-id</code> (required), <code>--output</code></td></tr><tr><td><code>delete-file</code></td><td><code>--file-store-id</code> (required)</td></tr></tbody></table>

### Verify

```bash
curl -s "$DIGIT_URL/filestore/v3/document-categories/TRADE_LICENSE_DOCS" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"

curl -s "$DIGIT_URL/filestore/v3/files/download-urls?fileStoreIds=<fileStoreId>" \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant-ID: $TENANT"
```

The category must show `isActive: true`, and a test upload with the matching `module` must return a `fileStoreId`.

### How License & Permits uses Filestore

The License & Permits onboarding call registers one always-present personal-upload category and a tenant-wide master document catalogue built from the bundled certificate types. Citizen and employee portals read the applicable category before uploading, and the License & Permits (LnP) backend checks categories and file existence when an application is submitted. See Worked Example: License & Permits.

### Common pitfalls

| Symptom                                                                            | Cause                                                                                    | Fix                                                                         |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `404` "module '…' does not exist — create a document category with type '…' first" | No category whose `type` equals the upload's `module`                                    | Create the category with that `type`                                        |
| Upload rejected: "document category '…' is not active"                             | Categories default to inactive                                                           | Update the category with `--active` / `isActive: true`                      |
| Upload rejected for format or size                                                 | File outside `allowedFormats`, `minSize` or `maxSize` of the first category of that type | Adjust the category or the file                                             |
| `NoSuchBucket` on the first upload                                                 | The MinIO bucket was never created                                                       | Create `unified-dev-bucket-s3` (see step 1)                                 |
| Size values rejected                                                               | Unit in lower case or with a space                                                       | Use forms such as `512KB`, `2MB`                                            |
| `400` "Field validation for 'isSensitive' failed on the 'required' tag"            | `isSensitive` (or `allowedFormats`) missing from a create or update body                 | Send both fields; the CLI always sends `isSensitive`                        |
| Category became inactive after an update                                           | `PUT` replaced `isActive` with `false` because the body omitted it                       | Send the full category with `isActive: true`, or use the CLI update command |
| `403` creating a category                                                          | Token lacks `manage:document-category`                                                   | Use an admin token or assign the role                                       |
| `403` reading categories with an employee or citizen token                         | Stock `EMPLOYEE` and `CITIZEN` rules do not cover `/filestore/v3/document-categories`    | Assign `view:document-category`, or read with an admin token                |

## Related Pages

* Filestore (service design)
* File Store API specification
* Service README: [filestore](https://github.com/digitnxt/digit3/blob/master/src/services/filestore/README.md)
