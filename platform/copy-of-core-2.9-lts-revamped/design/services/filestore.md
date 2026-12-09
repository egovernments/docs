# Filestore

## Overview

The File Store service stores files for DIGIT modules and keeps their metadata. It supports direct uploads, pre-signed upload and download uniform resource locators (URLs), and the document categories a module accepts. This page is for architects and implementers who handle documents and attachments.

{% hint style="info" %}
**Full reference:** [File Store service README](https://github.com/digitnxt/digit3/blob/master/src/services/filestore/README.md) ·&#x20;

**Application programming interface (API) specification:** [File Store](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/filestore.md)
{% endhint %}

File Store is a reusable storage service with a storage abstraction. Files go to S3-compatible object storage, such as MinIO or AWS S3, or to the local filesystem. File metadata is stored per tenant in PostgreSQL. Document categories describe the kinds of documents a module accepts.

Clients can upload in two ways:

* **Direct upload**: a multipart request to the service.
* **Pre-signed upload**: request an upload URL, upload the file directly to storage, and then confirm the upload.

### Key capabilities

* Direct multipart upload.
* Pre-signed upload URL generation and upload confirmation.
* Download URL generation.
* File metadata search and lookup, and file deletion.
* Document category create, search, get, update and delete.
* S3-compatible, MinIO-compatible or local filesystem storage.
* Lifecycle events when publishing is enabled.
* Schema-per-tenant support and canonical APIs.

## Architecture

<table><thead><tr><th width="187.94140625">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25, Spring Boot 4, <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Metadata store</td><td>PostgreSQL</td></tr><tr><td>Object store</td><td>S3-compatible storage (MinIO in the per-service cluster deployment) or the local filesystem</td></tr><tr><td>Events</td><td><code>filestore-upload-file</code>, <code>filestore-create-doc-category</code>, <code>filestore-update-doc-category</code>, <code>filestore-delete-doc-category</code></td></tr></tbody></table>

## API Specifications

### API Contract Link

* API specification: [File Store](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/filestore.md)
* Service reference: [File Store service README](https://github.com/digitnxt/digit3/blob/master/src/services/filestore/README.md)

### APIs

All 3.0 routes require `X-Tenant-ID`. Uploads and document-category creates and updates also take `X-User-ID`.

<table><thead><tr><th width="135.31640625">Method</th><th width="319.1953125">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>GET</code></td><td><code>/filestore/v3/files</code></td><td>Search file metadata</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/files/{fileStoreId}</code></td><td>Download (stream) a file</td></tr><tr><td><code>DELETE</code></td><td><code>/filestore/v3/files/{fileStoreId}</code></td><td>Delete a file</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/files/download-urls</code></td><td>Generate download URLs</td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/upload</code></td><td>Direct multipart upload</td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/upload-url</code></td><td>Generate a pre-signed upload URL</td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/files/confirm-upload</code></td><td>Confirm a pre-signed upload</td></tr><tr><td><code>POST</code></td><td><code>/filestore/v3/document-categories</code></td><td>Create a document category</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/document-categories</code></td><td>Search document categories</td></tr><tr><td><code>GET</code></td><td><code>/filestore/v3/document-categories/{docCode}</code></td><td>Get a document category</td></tr><tr><td><code>PUT</code></td><td><code>/filestore/v3/document-categories/{docCode}</code></td><td>Update a document category</td></tr><tr><td><code>DELETE</code></td><td><code>/filestore/v3/document-categories/{docCode}</code></td><td>Delete a document category</td></tr></tbody></table>

Canonical twins are served under `/filestore/v3/canonical/...`. The canonical multipart upload sends its metadata as a `RequestMetadata` JavaScript Object Notation (JSON) part alongside the `file` parts.

## Data Model

The service stores file metadata in PostgreSQL and file contents in the object store. The database migrations in `src/services/filestore/src/main/resources/db/migration` create these metadata tables:

* `eg_filestoremap_v2`
* `eg_doc_metadata_v2`

### Web Sequence Diagrams

<figure><img src="../../.gitbook/assets/design-services-filestore-1.png" alt=""><figcaption></figcaption></figure>

## Configuration

| Property                         | Environment variable       | Default                       | Description                                                              |
| -------------------------------- | -------------------------- | ----------------------------- | ------------------------------------------------------------------------ |
| `server.servlet.context-path`    | `SERVER_CONTEXT_PATH`      | `/filestore`                  | Service context path                                                     |
| `server.port`                    | `HTTP_PORT`                | `8106`                        | Hypertext Transfer Protocol (HTTP) port when the service runs standalone |
| `filestore.api.canonical-prefix` | `CANONICAL_API_PREFIX`     | `canonical`                   | Canonical route prefix                                                   |
| `filestore.s3.source`            | `S3_SOURCE`                | `s3`                          | Storage backend: `s3` (S3-compatible) or `local`                         |
| `filestore.s3.endpoint`          | `S3_ENDPOINT`              | `s3.ap-south-1.amazonaws.com` | S3 endpoint                                                              |
| `filestore.s3.region`            | `S3_REGION`                | `ap-south-1`                  | S3 region                                                                |
| `filestore.s3.write-bucket-name` | `S3_BUCKET`                | empty                         | Write bucket                                                             |
| `filestore.s3.read-bucket-name`  | `S3_READ_BUCKET`           | empty                         | Read bucket                                                              |
| `filestore.s3.local-dir`         | `FILESTORE_LOCAL_DIR`      | `/tmp/filestore-data`         | Local storage directory                                                  |
| `filestore.pubsub.enabled`       | `PUBSUB_ENABLED`           | `false`                       | Publish events (the chart sets `true`)                                   |
| `digit.tenant-migration.enabled` | `TENANT_MIGRATION_ENABLED` | `false`                       | Schema-per-tenant separation (the charts set `true`)                     |

### Dependencies

<table><thead><tr><th width="152.14453125">Direction</th><th width="249.296875">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>S3-compatible storage (for example MinIO) or a local directory</td><td>Required, one of the two</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional, for events. Tenant provisioning consumes <code>account-migration</code> on the same backend Account publishes to (<code>PUBSUB_TYPE</code>).</td></tr><tr><td>Downstream</td><td>Notification</td><td>Downloads email attachments by file identifier (ID)</td></tr><tr><td>Downstream</td><td>Domain services</td><td>Store application documents</td></tr></tbody></table>

### Deployment Notes

* File Store belongs to the **admin** domain: `admin-bundle` in domain-bundles, `dev-bundle` in single-container.
* **Storage backend**: every stock deployment shape stores files in the in-cluster MinIO, with credentials from the `minio` secret. The bundle manifests pin `filestore.s3.source=local`, because the S3 backend needs credentials when its beans are created, but the installer's bundle values (`environments/bundle-defaults.yaml` in DIGIT-DevOps) set `FILESTORE_S3_SOURCE=s3` and the MinIO connection for any bundle that contains File Store, and the environment variable takes precedence. A bundle run without those values, for example with `java -jar`, stores files on local disk under `FILESTORE_LOCAL_DIR`.
* An init container applies the public-schema migrations. Tenant schemas are created from `account-migration`. To migrate a tenant by hand, call `POST /filestore/internal/migrate` with `X-Tenant-ID` when the service runs standalone, or `POST /internal/migrate` on the bundle.

## Related Pages

* [File Store configuration](../../deploy/configure-digit/filestore.md)
* [Notification](notification.md)
* [Deployment Shapes](../architecture/deployment-shapes.md)
