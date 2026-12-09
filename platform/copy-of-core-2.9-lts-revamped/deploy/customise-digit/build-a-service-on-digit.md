---
description: >-
  A condensed walkthrough of building a new Spring Boot service on DIGIT 3.0
  with the DIGIT CLI, an OpenAPI generator and the DIGIT client library.
---

# Build a Service on DIGIT

## Overview

This page walks you through building a new domain service on DIGIT 3.0, using a Complaint Management System (CMS) "citizen service" as the example. It is for backend developers who already have a DIGIT 3.0 environment and want to see how a service reuses platform capabilities instead of rebuilding them. Refer to the [backend developer tutorial](../backend-developer-guide/) for detailed steps.

For the architectural guidance behind this pattern, refer to [Building Your Own Service](../../design/reference-architecture/build-your-own-service.md) first.

The example service exposes create, update and search application programming interfaces (APIs) for citizen service requests. It owns only its business logic; everything else comes from the platform:

<table><thead><tr><th width="192.87890625">Concern</th><th width="148.6015625">Platform service</th><th>How the example uses it</th></tr></thead><tbody><tr><td>Identity and roles</td><td>Keycloak</td><td>The tenant is taken from the JSON Web Token (JWT) issuer (the realm); roles from <code>realm_access.roles</code></td></tr><tr><td>Request identifiers (IDs)</td><td>ID Generation</td><td>A <code>pgr</code> template generates the service request ID</td></tr><tr><td>Persistence</td><td>Registry</td><td>A <code>pgr2</code> registry schema stores the service request; no service-owned database tables</td></tr><tr><td>Lifecycle</td><td>Workflow</td><td>A <code>PGR</code> process; <code>APPLY</code> on create, further actions on update</td></tr><tr><td>Reference validation</td><td>Boundary, File Store</td><td>The boundary code and the attached file are checked before saving</td></tr><tr><td>Messaging</td><td>Notification</td><td>An email template is sent on create and on workflow actions</td></tr></tbody></table>

## Pre-requisites

Install the development tools:

<table><thead><tr><th width="420.15234375">Tool</th><th>Purpose</th></tr></thead><tbody><tr><td>Git</td><td>Clone the repositories</td></tr><tr><td>Java Development Kit (JDK) 25</td><td>Build the service against the current client libraries (see the note below)</td></tr><tr><td>Maven 3.9 or later</td><td>Build and run the service (<code>mvn clean install</code>, <code>mvn spring-boot:run</code>)</td></tr><tr><td>An integrated development environment (IDE), such as IntelliJ IDEA, with the Lombok plugin</td><td>The generated code uses Lombok annotations</td></tr><tr><td><a href="https://openapi-generator.tech/docs/installation/">OpenAPI Generator command-line interface (CLI)</a></td><td>Generate the project from the API specification</td></tr><tr><td>Postman or <code>curl</code></td><td>Call the APIs</td></tr><tr><td>DIGIT CLI</td><td>Configure the platform for your service</td></tr></tbody></table>

You also need a running DIGIT 3.0 environment to configure and call. Use an installation from Setup, such as a Quick Install.

{% hint style="info" %}
**Note:** The linked tutorial and its project generator target Spring Boot 3.5.6, Java 17 and `digit-client` `1.0.1-SNAPSHOT`. To build on the current Java libraries (**Spring Boot 4 and Java 25**, `digit-client` `1.1.0-SNAPSHOT`), update the generated `pom.xml`: set the `spring-boot-starter-parent` version to `4.0.7`, `java.version` to `25`, and the `digit-client` dependency to group `org.digit.services` (the generated file uses `org.egov.services`) and version `1.1.0-SNAPSHOT` (the versions the standard DIGIT 3.0 installation builds with). The generator's custom templates provide only a Spring Boot 3 `pom.xml` (`pom-sb3.mustache`, selected by `useSpringBoot3=true`), so this edit is manual. Then use the method signatures in Client Libraries, for example `isFileAvailable(fileId)` and `isValidBoundariesByCodes(codes, hierarchyType)`. Step 1 below uses the current DIGIT CLI syntax, which separates a platform identity from a per-tenant login.
{% endhint %}

## Use Cases

* Build a new domain service that reuses platform identity, ID generation, persistence, workflow, validation and messaging.
* Learn the controller, service, validation and client layers that DIGIT services share.
* Configure a tenant for a new service with the DIGIT CLI.

## Steps

#### 1. Configure the platform with the DIGIT CLI

Create and configure everything the service depends on: a tenant (account), ID generation templates, the workflow, a notification template, users and roles, boundaries, and the registry schema. The sequence below follows the tutorial, written in the current DIGIT CLI syntax:

```bash
# Platform identity, then the tenant (account) and a session for it
read -rs PW    # type the platform password; it is not echoed or saved in history
digit config set --server https://<digit-host> \
  --platform-realm master --client-id admin-cli \
  --username <platform-admin> --password-stdin <<< "$PW" \
  --tenant-client-id auth-server --tenant-client-secret <auth-server-client-secret>
# <auth-server-client-secret>: the tenant realm's auth-server client secret, from the Keycloak admin
# console (Clients > auth-server > Credentials); 08-token.sh reads the same secret through the admin API
digit create-account --name <Tenant-Name> --email <admin-email>
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant <TENANT-CODE> --username <admin-email> --password-stdin <<< "$PW"

# ID generation: one template for request IDs, one for registry IDs
digit create-idgen-template --template-code pgr --template "{ORG}-{DATE:yyyyMMdd}-{SEQ}-{RAND}" \
  --scope DAILY --start 1 --padding-length 4 --padding-char "0" --random-length 2 --random-charset "A-Z0-9"
digit create-idgen-template --template-code registryId --template "{ORG}-{DATE:yyyyMMdd}-{SEQ}-{RAND}" \
  --scope DAILY --start 1 --padding-length 4 --padding-char "0" --random-length 2 --random-charset "A-Z0-9"

# Workflow process: a copy of the CLI's examples/workflow.yaml with the process code set to PGR
digit create-workflow --file <path>/pgr-workflow.yaml

# Email notification template
digit create-notification-template --template-id "my-template" --version "1.0.0" --type "EMAIL" \
  --subject "<subject>" --content "<content>"

# User and roles
digit create-user --username <username> --password <password> --email <user-email>
digit create-role --role-name CSR --description "Citizen Service Representative"
digit assign-role --username <username> --role-name SUPERUSER
digit assign-role --username <username> --role-name CSR

# Boundaries: a hierarchy, the boundaries, then their place in the hierarchy
digit create-boundary-hierarchy --file <path>/boundary-hierarchy.yaml
digit create-boundaries --file <path>/boundaries.yaml
# Repeat per boundary; omit --parent for the root boundary
digit create-boundary-relationships --code <boundary-code> --hierarchy-type <hierarchy-type> \
  --boundary-type <boundary-type> --parent <parent-code>

# Registry schema for the service's records (the schema code comes from the file)
digit create-registry-schema --file <path>/pgr2-registry-schema.yaml
```

{% hint style="info" %}
**Warning:** The `--scope` value is case-sensitive (`GLOBAL`, `DAILY`, `MONTHLY` or `YEARLY`), and workflows and boundaries are created from YAML files. Example files for each are in the CLI's [`examples`](https://github.com/digitnxt/digit-client-tools/tree/main/digit-cli/examples) directory.
{% endhint %}

The registry schema [`pgr2-registry-schema.yaml`](https://github.com/digitnxt/digit3/blob/modulith/docs/tutorials/backend/pgr2-registry-schema.yaml), defines schema code `pgr2` as a JSON Schema object with fields such as `serviceRequestId`, `tenantId`, `serviceCode`, `description`, `accountId`, `applicationStatus`, `fileStoreId` and `boundaryCode`.

Note the codes you create (`pgr`, `PGR`, `pgr2`, `my-template`) and the boundary hierarchy type; the service is configured with them in the next steps. For the full command reference, see DIGIT CLI.

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, the gateway's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster uniform resource locator (URL). Service commands that use a token from the public `https://<digit-host>/keycloak` URL fail with `401 "Token rejected by Keycloak"`. Mint a token with `08-token.sh <TENANT-CODE> <admin-email>` (from `DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts`) and pass it to the CLI with `--jwt-token "$TOKEN"`.
{% endhint %}

#### 2. Generate the project

Generate most of the Spring Boot project from the API specification with the OpenAPI Generator and DIGIT's custom templates. The templates are in `gen-DIGIT-stub`, which exists only on a separate branch of the digit3 repository, so the commands below clone that branch:

```bash
git clone --branch openapigenerator-custom-file https://github.com/digitnxt/digit3.git
cd digit3/gen-DIGIT-stub

openapi-generator generate \
  -g spring \
  -i pgr.yaml \
  -o generated-pgr \
  -t ./final-custom-templates \
  -c config.yaml \
  --api-package com.example.pgrown30.web.controllers \
  --model-package com.example.pgrown30.web.models \
  --invoker-package com.example.pgrown30.web \
  --additional-properties=\
packageName=com.example.pgrown30,\
servicePackage=com.example.pgrown30.web.service,\
useSpringBoot3=true,\
groupId=com.example,\
artifactId=pgrown30,\
artifactVersion=0.0.1-SNAPSHOT,\
name=pgrown30,\
description="PGR Service generated from YAML",\
dbName=pgrown,\
dbSchema=public,\
dbUser=postgres,\
dbPassword=<db-password>,\
serverPort=8083,\
idgenTemplateCode=pgr,\
WorkflowProcessCode=PGR,\
RegistrySchemaCode=pgr2 \
  --global-property=apis,models,supportingFiles
```

The generator produces `pom.xml`, `application.properties`, the models, the controller and configuration classes. Update the generated `pom.xml` as described in Pre-requisites if you build on the current libraries. `idgenTemplateCode`, `WorkflowProcessCode` and `RegistrySchemaCode` must match the codes you created in step 1. Open `generated-pgr` in your IDE.

#### 3. Complete the controller layer

The controller is the entry point for Hypertext Transfer Protocol (HTTP) requests. The generated `ServiceController` needs only module-specific changes. It exposes:

| Endpoint                                         | Purpose                                                  |
| ------------------------------------------------ | -------------------------------------------------------- |
| `POST /citizen-service/create`                   | Create a service request                                 |
| `POST /citizen-service/update`                   | Update a service request or move it through the workflow |
| `PUT /citizen-service/update/{registryId}`       | Update by registry ID                                    |
| `GET /citizen-service/search?serviceRequestId=…` | Fetch a service request                                  |

Each handler reads the caller's context from the Keycloak JWT (`@AuthenticationPrincipal Jwt`): the **tenant** from the realm segment of the issuer URL (`…/realms/<TENANT>`), and the **roles** from the `realm_access.roles` claim. It sets the tenant on the request model and passes the roles to the service layer, so the tenant on the stored record comes from the token, not from the request body. Calls to platform services still carry the inbound `X-Tenant-ID` header (see step 6), so send the same tenant code in that header. Exception handlers turn bean-validation failures into `400` responses.

#### 4. Build the service layer

The service layer holds the business logic and follows the lifecycle that DIGIT services share: enrich, validate, persist, orchestrate.

**Create** (`ServiceServiceImpl.createService`):

1. Initialise the request: generate the service request ID with `IdGenClient.generateId(...)` using the `pgr` template, and set audit details and defaults.
2. Validate external references (step 5).
3. Start the workflow with the `APPLY` action and copy the workflow state onto the record.
4. Save the record to the registry.
5. Send a notification and return the response.

**Update** validates the request ID, loads the existing record from the registry, applies the changes, performs the requested workflow transition, and saves the new version to the registry.

Persistence goes through a `RegistryService` instead of a repository: `RegistryClient.createRegistryData(schemaCode, data)` stores the record and returns its `registryId`, `searchRegistryData(schemaCode, "serviceRequestId", value)` finds it, and updates use the `registryId`. The registry validates each record against the `pgr2` schema.

#### 5. Add the validation layer

Validation that depends on platform data lives in its own layer, so only consistent data enters the registry:

* `CreateServiceValidator` checks that the attached file exists (`FilestoreClient.isFileAvailable`) and that the boundary code is valid (`BoundaryClient.isValidBoundariesByCodes`, which in the current client also takes the hierarchy type you created in step 1), and rejects the request if either check fails.
* `UpdateServiceValidator` checks that a request ID is present, that the record exists in the registry, and re-validates a changed file or boundary.

#### 6. Add the client layer

Thin wrapper classes turn platform integrations into simple method calls for the service layer:

* `WorkflowServiceClient` resolves the process by code (`WorkflowClient.getProcessByCode`), executes transitions (`executeTransition`) with the entity ID, action and caller roles, and copies the resulting state onto the record.
* `NotificationServiceClient` sends an email (`NotificationClient.sendEmail`) with the configured template when the request has an email address, on create and on each workflow action.

Header propagation in `digit-client` forwards `X-Tenant-ID`, `Authorization` and the other allowed headers on every call, so none of these methods takes a tenant argument. See Client Libraries.

#### 7. Run and test

Set the base URL of each platform service the service calls (`digit.services.<service>.base-url` in `application.properties`; see Client Libraries), then build and start the service:

```bash
mvn clean install
mvn spring-boot:run
```

Get a token for your user from the tenant's realm. On an installer-built environment, use `08-token.sh <TENANT-CODE> <username>` instead of the call below: a token from the public Keycloak URL is rejected by the gateway with `401 "Token rejected by Keycloak"` when your service calls platform services through Kong. `<client-secret>` is the realm's `auth-server` client secret (Keycloak admin console, Clients > auth-server > Credentials).

```bash
curl --location 'https://<digit-host>/keycloak/realms/<TENANT-CODE>/protocol/openid-connect/token' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'client_id=auth-server' \
  --data-urlencode 'client_secret=<client-secret>' \
  --data-urlencode 'username=<username>' \
  --data-urlencode 'password=<password>'
```

Create a service request:

```bash
curl --location 'http://localhost:8083/citizen-service/create' \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Bearer <access-token>' \
  --header 'X-Tenant-ID: <TENANT-CODE>' \
  --data-raw '{
    "service": {
      "serviceCode": "PGR001",
      "description": "Garbage not collected",
      "accountId": "<citizen-account-id>",
      "fileStoreId": "<file-store-id>",
      "boundaryCode": "<boundary-code>",
      "email": "<citizen-email>",
      "mobile": "<mobile-number>"
    },
    "workflow": { "action": "APPLY" }
  }'
```

Then search for it with `GET /citizen-service/search?serviceRequestId=<id>`, and move it through the workflow by calling `POST /citizen-service/update` with the `serviceRequestId` and a further action, such as `ASSIGN`. If create, search and update all succeed, your service is working on DIGIT 3.0.

## Sample Configuration

The base URLs of the platform services this example calls, in the generated `application.properties` (see Client Libraries for every property):

```properties
digit.services.idgen.base-url=http://<idgen-host>:<port>
digit.services.registry.base-url=http://<registry-host>:<port>
digit.services.workflow.base-url=http://<workflow-host>:<port>
digit.services.boundary.base-url=http://<boundary-host>:<port>
digit.services.filestore.base-url=http://<filestore-host>:<port>
digit.services.notification.base-url=http://<notification-host>:<port>
```

The request payload for creating a service request is in step 7.

## Next steps

* Package the service as an image and deploy it alongside the platform; see Build Images from Source for how platform images are built.
* Add API tests in the style of the platform's end-to-end suite.
* Study the License & Permits reference implementation for a complete, production-shaped service built on the same pattern.
* Review the design guidance in Building Your Own Service.
