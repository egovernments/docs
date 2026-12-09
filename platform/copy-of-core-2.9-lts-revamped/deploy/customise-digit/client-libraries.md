---
description: >-
  The Java and Go libraries for building services on DIGIT 3.0 and calling its
  platform services, with dependency coordinates and key APIs.
---

# Client Libraries

## Overview

This page introduces the libraries you use when you build a service on DIGIT 3.0 or automate it: what each library is for, how to add it, and its main application programming interfaces (APIs). It is for backend developers. Each library's README in the source repository is the complete reference.

Four libraries support service development on DIGIT 3.0: three Java libraries for Spring Boot services, and one Go library.

<table><thead><tr><th width="129.59765625">Library</th><th width="169.87109375">Language</th><th width="280.0390625">Purpose</th><th>Source</th></tr></thead><tbody><tr><td><code>digit-client</code></td><td>Java (Spring Boot 4, Java 25)</td><td>Typed clients for the platform services, with automatic header propagation</td><td><a href="https://github.com/digitnxt/digit3/blob/modulith/src/libraries/digit-client/README.md">digit3 <code>src/libraries/digit-client</code></a></td></tr><tr><td><code>tracer</code></td><td>Java (Spring Boot 4, Java 25)</td><td>Correlation and tenant identifiers (IDs), the uniform error contract, pub/sub messaging, outbound Hypertext Transfer Protocol (HTTP) and observability</td><td><a href="https://github.com/digitnxt/digit3/blob/modulith/src/libraries/tracer/README.md">digit3 <code>src/libraries/tracer</code></a></td></tr><tr><td><code>tenant-migration</code></td><td>Java (Spring Boot 4, Java 25)</td><td>A PostgreSQL schema per tenant, created and migrated automatically, with per-request schema routing</td><td><a href="https://github.com/digitnxt/digit3/blob/modulith/src/libraries/tenant-migration/README.md">digit3 <code>src/libraries/tenant-migration</code></a></td></tr><tr><td><code>digit-library</code></td><td>Go 1.21 or later</td><td>Go client for the platform services; the DIGIT command-line interface (CLI) is built on it</td><td><a href="https://github.com/digitnxt/digit-client-tools/tree/main/client-libraries/digit-library">digit-client-tools <code>client-libraries/digit-library</code></a></td></tr></tbody></table>

## Pre-requisites

* For the Java libraries: a service on Spring Boot 4 and Java 25.
* For the Go library: Go 1.21 or later.

{% hint style="info" %}
**Warning:** The three Java libraries target **Spring Boot 4 and Java 25**. The tracer README states that it does not work on a Spring Boot 3 or Java 17 service. Plan your service's baseline accordingly.
{% endhint %}

## Use Cases

* Call the platform services from a Java service with typed clients (`digit-client`).
* Give a Java service correlation and tenant IDs, the uniform error contract, messaging and observability (`tracer`).
* Give each tenant its own PostgreSQL schema in your service's database (`tenant-migration`).
* Script tenant setup, or integrate DIGIT 3.0 from Go (`digit-library`).

## Steps

#### 1. Add the Nexus repository

The Java libraries are published as snapshots to the DIGIT Nexus repository, which their build files reference. The coordinates on this page are the versions used by the standard DIGIT 3.0 installation; the platform services depend on the same tracer and tenant-migration versions. Take the version from the library's `pom.xml` on the branch you build against. Add the repository to your `pom.xml` if your build does not already resolve it:

```xml
<repositories>
    <repository>
        <id>repo.digit.org</id>
        <url>https://nexus-repo.digit.org/nexus/content/repositories/snapshots/</url>
    </repository>
</repositories>
```

#### 2. Add the library dependencies

Add the dependency for each Java library you use. The coordinates are in digit-client (Java), tracer (Java) and tenant-migration (Java). For Go, run `go get` as shown in Go client library.

#### 3. Configure the libraries

Set each library's properties in `application.properties`. The Sample Configuration combines all three Java libraries; each library section describes its properties.

#### 4. Call the platform services

Inject the clients and call them from your service layer. See Service clients and Headers and tenant context.

## Sample Configuration

A combined `application.properties` for a Spring Boot service that uses all three Java libraries. Values in angle brackets are placeholders.

```properties
spring.application.name=my-service

# digit-client: one base URL per platform service you call
digit.services.workflow.base-url=http://<workflow-host>:<port>
digit.services.idgen.base-url=http://<idgen-host>:<port>
digit.services.registry.base-url=http://<registry-host>:<port>
digit.services.timeout.connect=5000
digit.services.timeout.read=30000
digit.propagate.headers.allow=authorization,x-correlation-id,x-request-id,x-tenant-id,x-user-id,x-client-id,x-roles
digit.propagate.headers.prefixes=x-ctx-,x-trace-

# tracer
spring.kafka.bootstrap-servers=<broker:9092>
management.opentelemetry.tracing.export.otlp.endpoint=http://<collector>:4318/v1/traces
management.tracing.sampling.probability=1.0

# tenant-migration (the init container owns the public schema, so in-process Flyway is off)
digit.tenant-migration.enabled=${TENANT_MIGRATION_ENABLED:false}
digit.tenant-migration.schema-table=${TENANT_MIGRATION_SCHEMA_TABLE:myservice_schema}
digit.tenant-migration.consumer-group=${TENANT_MIGRATION_CONSUMER_GROUP:myservice}
spring.flyway.enabled=false
```

### digit-client (Java)

A Java Spring client library with typed clients for the core DIGIT 3.0 services. Adding the Java archive (JAR) is enough: Spring Boot auto-configuration wires a `RestTemplate` with header propagation and an error handler, and all client beans.

#### Dependency

```xml
<dependency>
    <groupId>org.digit.services</groupId>
    <artifactId>digit-client</artifactId>
    <version>1.1.0-SNAPSHOT</version>
</dependency>
```

#### Configuration

Set a base uniform resource locator (URL) for each service you call, in `application.properties`. Unset URLs default to `http://localhost:808x`.

```properties
digit.services.workflow.base-url=http://<workflow-host>:<port>
digit.services.idgen.base-url=http://<idgen-host>:<port>
digit.services.registry.base-url=http://<registry-host>:<port>
# … one property per service: individual, filestore, mdms, notification,
#   boundary, billing, account, employee, otp

digit.services.timeout.connect=5000
digit.services.timeout.read=30000

# headers copied from the incoming request to every outgoing call
digit.propagate.headers.allow=authorization,x-correlation-id,x-request-id,x-tenant-id,x-user-id,x-client-id,x-roles
digit.propagate.headers.prefixes=x-ctx-,x-trace-
```

#### Service clients

<table><thead><tr><th width="182.0703125">Client</th><th>Key methods</th></tr></thead><tbody><tr><td><code>WorkflowClient</code></td><td><code>executeTransition(...)</code>, <code>executeSystemTransition(...)</code>, <code>listStates</code>, <code>getProcessDefinition</code>, <code>getProcessByCode</code>, <code>searchTransitions</code>, <code>countTransitions</code>; process, state, action and escalation create, read, update and delete (CRUD); <code>createProcessDefinition</code></td></tr><tr><td><code>IndividualClient</code></td><td><code>createIndividual</code>, <code>getIndividualById</code>, <code>searchIndividualsByName</code>, <code>searchAllIndividuals</code>, <code>isIndividualExist</code></td></tr><tr><td><code>FilestoreClient</code></td><td><code>isFileAvailable(fileId)</code> (returns <code>false</code> on any error), <code>validateFileAvailability(fileId)</code> (throws on 4xx); document-category CRUD</td></tr><tr><td><code>IdGenClient</code></td><td><code>generateId(templateCode[, variables])</code>, <code>generateIds(code, count[, variables])</code> (bulk); template create, update, search, delete</td></tr><tr><td><code>MdmsClient</code></td><td><code>isMdmsDataValid(schemaCode, uniqueIdentifiers)</code>, <code>searchMdmsData(...)</code>, <code>createSchema</code>, <code>createMasterData</code>. Master Data Management Service (MDMS) v2 is not part of the stock deployment shapes, so this client needs an MDMS v2 deployment of your own, such as the <code>mdms-v2</code> release that the License &#x26; Permits overlay installs.</td></tr><tr><td><code>NotificationClient</code></td><td><code>sendEmail(...)</code>, <code>sendSMS(...)</code>, template create, update, search and preview</td></tr><tr><td><code>BoundaryClient</code></td><td><code>isValidBoundariesByCodes(codes, hierarchyType)</code>, <code>searchBoundariesByCodes</code>, boundary, hierarchy and relationship create and search</td></tr><tr><td><code>BillingClient</code></td><td><code>createDemand</code>, <code>searchDemands</code>, <code>generateBill</code>, <code>createPayment</code>; business-service and tax-head creation</td></tr><tr><td><code>RegistryClient</code></td><td><code>createRegistryData(schemaCode, data)</code>, <code>searchRegistryData(...)</code> (by registry ID or by field value), <code>updateRegistryData(...)</code>; schema create, update, delete</td></tr><tr><td><code>AccountClient</code></td><td><code>getTenantByCode</code>, <code>searchTenants</code>, tenant config create, search, get and update</td></tr><tr><td><code>EmployeeClient</code></td><td><code>createEmployee(s)</code>, <code>searchEmployees</code>, <code>getEmployeeById</code>, <code>updateEmployee</code>, <code>patchEmployee</code>, <code>deleteEmployee</code></td></tr><tr><td><code>OtpClient</code></td><td><code>generateOtp</code>, <code>verifyOtp</code> / <code>isOtpValid</code>, <code>resendOtp</code>, <code>invalidateOtp</code>; one-time password (OTP) config CRUD</td></tr></tbody></table>

```java
// Generate an ID from a template configured for the tenant
String id = idGenClient.generateId("pgr");

// Move an entity through its workflow
WorkflowTransitionResponse resp = workflowClient.executeTransition(
    "<PROCESS-CODE>", "<entity-id>", "APPROVE", "Looks good");

// Validate references before persisting
boolean fileOk = filestoreClient.isFileAvailable(fileStoreId);
boolean boundaryOk = boundaryClient.isValidBoundariesByCodes(List.of(boundaryCode), "<HIERARCHY-TYPE>");
```

{% hint style="info" %}
**Warning:** The gateway in the standard DIGIT 3.0 installation routes the singular prefixes `/individual` and `/account` (for example `/individual/v3/individuals` and `/account/v3/tenants`) and does not strip them. `AccountClient` uses `/account/v3/...` and works through Kong unchanged. `IndividualClient` calls `/individuals/v3/individuals` and `/individuals/v3/configs`, and the Go `digit-library` calls `/individuals/v3/...` and `/accounts/v3/...`; these plural paths are not served: the gateway returns `404 no Route matched`, and the services themselves are mounted at `/individual` and `/account`. To use these clients, add Kong alias routes for `/individuals` and `/accounts` that strip the prefix and forward to the singular paths, as the License & Permits overlay does (`lnp/kong-routes.json`).
{% endhint %}

#### Headers and tenant context

* **You do not pass `tenantId` to client methods.** The `HeaderPropagationInterceptor` copies the allowed headers, including `X-Tenant-ID`, from the incoming request to every outgoing call.
* **Keep `x-user-id` in the allow list.** Billing and workflow reject writes without it, and registry rejects every call without it.
* **MDMS needs `X-Client-ID`.** It is the only service that requires it, and no gateway adds it; `MdmsClient` fails fast if it is missing.
* **Outside a request** (a Kafka consumer, `@Async` method, scheduled job or bootstrap code) there is no inbound request to copy from. Supply the context explicitly:

```java
DigitContextHolder.run(
        DigitRequestContext.builder()
                .tenantId("<TENANT-CODE>")
                .userId("<user-id>")          // required by billing, workflow and registry
                .clientId("<client-id>")      // required by MDMS only
                .authToken(token)
                .build(),
        () -> registryClient.createRegistryData("<schema-code>", data));
```

Precedence is: headers you set on the call, then `DigitContextHolder`, then the inbound request.

{% hint style="info" %}
**Note:** With no `X-Tenant-ID` header, the library falls back to a `realm` claim in the JSON Web Token (JWT). Keycloak does not issue that claim (the realm is in the `iss` URL), so either send `X-Tenant-ID` on the inbound request or supply a `DigitRequestContext`.
{% endhint %}

#### Errors and caching

* All client methods throw `DigitClientException` on missing required parameters, non-2xx responses, and network or serialisation failures. `FilestoreClient.isFileAvailable()` is the one exception and returns `false` instead.
* With `spring.cache.type=redis`, `RegistryClient` caches `{registryId, version}` lookups so updates can skip a search. Without Redis, it falls back to search-before-update.
* The interceptor is not attached to your other `RestTemplate` beans unless you set `digit.propagate.auto-register-all-rest-templates=true`, so tenant, user and `Authorization` headers are not sent to third-party hosts by default.

### tracer (Java)

The tracer is the platform baseline for every DIGIT 3.0 Java service. It is a Spring Boot auto-configuration: no `@Import`, no component scan, and every bean can be overridden.

#### Dependency

```xml
<dependency>
    <groupId>org.digit</groupId>
    <artifactId>tracer</artifactId>
    <version>3.0.0-MODULITH-SNAPSHOT</version>
</dependency>
```

```properties
spring.application.name=my-service
spring.kafka.bootstrap-servers=<broker:9092>
management.opentelemetry.tracing.export.otlp.endpoint=http://<collector>:4318/v1/traces
management.tracing.sampling.probability=1.0
```

#### What it provides

<table><thead><tr><th width="187.1328125">Capability</th><th>Key API or behaviour</th></tr></thead><tbody><tr><td>Correlation and tenant</td><td><code>X-Correlation-ID</code> and <code>X-Tenant-ID</code> are put in the logging mapped diagnostic context (MDC), echoed in responses, and forwarded on HTTP calls and messages</td></tr><tr><td>Error handling</td><td>A central <code>@ControllerAdvice</code> returns every error as a bare JavaScript Object Notation (JSON) array: <code>[{ "code", "message", "description", "params" }]</code>. Throw <code>CustomException(code, message[, status])</code>; pass a downstream body through with <code>ServiceCallException</code>.</td></tr><tr><td>Messaging</td><td>One <code>PubSubClient</code> for Kafka or Redis Streams (<code>tracer.pubsub.type</code>): <code>publish(topic, payload)</code> blocks until the broker acknowledges and throws <code>EVENT_BUS_FAILURE</code> on failure; <code>subscribe(topic, group, handler)</code> retries and then dead-letters</td></tr><tr><td>Outbound HTTP</td><td>The <code>logAwareRestClient</code> bean: bounded timeouts (2 s connect, 10 s read by default), ID forwarding, client spans and metrics</td></tr><tr><td>Observability</td><td>OpenTelemetry Protocol (OTLP) traces and Prometheus metrics with a tenant dimension, and trace continuity through messaging</td></tr><tr><td>Validation</td><td><code>@CustomSafeHtml</code> rejects markup outside jsoup's basic safelist</td></tr></tbody></table>

```java
throw new CustomException("usr_404", "user not found", HttpStatus.NOT_FOUND);

@Autowired private PubSubClient pubSubClient;
pubSubClient.publish("order-events", Map.of("event", "ORDER_CREATED", "orderId", id));

@Autowired @Qualifier("logAwareRestClient") private RestClient restClient;
```

Do not wire your own `@KafkaListener`s; they receive no correlation context and no dead-letter support. See the [tracer README](https://github.com/digitnxt/digit3/blob/modulith/src/libraries/tracer/README.md) for the full `tracer.*` property reference.

### tenant-migration (Java)

Gives each tenant its own PostgreSQL schema in your service's database. When the Account service creates a tenant, it publishes `{"tenantId":"<code>"}` to the `account-migration` topic; every service with tenant migration enabled consumes the event, creates the schema and runs **its own** Flyway migrations into it. From then on, requests carrying `X-Tenant-ID` are served from that schema. See Multi-Tenancy for the platform view.

#### Dependency and properties

```xml
<dependency>
    <groupId>org.digit</groupId>
    <artifactId>tenant-migration</artifactId>
    <version>3.3.0-MODULITH-SNAPSHOT</version>
</dependency>
```

```properties
digit.tenant-migration.enabled=${TENANT_MIGRATION_ENABLED:false}
digit.tenant-migration.schema-table=${TENANT_MIGRATION_SCHEMA_TABLE:myservice_schema}
digit.tenant-migration.consumer-group=${TENANT_MIGRATION_CONSUMER_GROUP:myservice}
```

<table><thead><tr><th width="191.86328125">Property</th><th>Notes</th></tr></thead><tbody><tr><td><code>enabled</code></td><td>Defaults to <code>false</code>: adding the dependency changes nothing until you enable it.</td></tr><tr><td><code>schema-table</code></td><td>No default. Must match the history table your init container's migration script uses; a wrong value re-runs every migration.</td></tr><tr><td><code>consumer-group</code></td><td>Defaults to <code>spring.application.name</code>. Pin it, because a new consumer group replays every retained tenant event.</td></tr></tbody></table>

Optional properties (`topic`, `flyway-locations`, `tenant-header`, `filter.extra-skip-paths`) have working defaults. No Java code is needed: the auto-configuration registers a migration service, the `POST /internal/migrate` endpoint, a tenant context filter, a `DataSource` wrapper that sets `search_path` on each connection, and the migration consumer.

#### Before you enable it

* Remove any in-process Flyway and set `spring.flyway.enabled=false`; your init container owns the `public` schema.
* Remove hard-coded `public.` prefixes from Structured Query Language (SQL) statements; they bypass `search_path`.
* Bind the tenant explicitly for database work off the request thread (`@Async`, `@Scheduled`, consumers): `try (var scope = TenantContext.open(tenantId)) { … }`.
* Forward `X-Tenant-ID` when you call other services; the tenant is not carried automatically by this library.
* Tenant IDs longer than 63 bytes are rejected because PostgreSQL truncates schema names.

#### `POST /internal/migrate`

Migrates one tenant directly, for a missed event or a tenant that predates your service:

```bash
curl -X POST http://<service-host>:<port>/internal/migrate -H 'X-Tenant-ID: <TENANT-CODE>'
```

<table><thead><tr><th width="133.1171875">Status</th><th>Meaning</th></tr></thead><tbody><tr><td><code>200</code></td><td>Migrated; repeating it for an already-migrated tenant is a safe no-op</td></tr><tr><td><code>400</code></td><td>Missing <code>X-Tenant-ID</code>, or a value that cannot be a schema name</td></tr><tr><td><code>409</code></td><td><code>TENANT_MIGRATION_DISABLED</code>: <code>enabled=false</code>, nothing was created</td></tr><tr><td><code>500</code></td><td>The migration failed</td></tr></tbody></table>

### Go client library (digit-client-tools)

`digit-library` is the Go client library in the [digit-client-tools](https://github.com/digitnxt/digit-client-tools) repository; the DIGIT CLI is built on it. Use it to script tenant setup or integrate DIGIT 3.0 from Go.

```go
import "github.com/digitnxt/digit-client-tools/client-libraries/digit-library/digit"
```

```bash
go get github.com/digitnxt/digit-client-tools/client-libraries/digit-library
```

The library is a separate Go module (`go 1.21`), versioned with tags of the form `client-libraries/digit-library/vX.Y.Z`.

<table><thead><tr><th width="189.84765625">Area</th><th>Example functions</th></tr></thead><tbody><tr><td>Auth</td><td><code>PasswordGrant(server, realm, clientID, clientSecret, username, password)</code>, <code>RefreshGrant(...)</code></td></tr><tr><td>Account and account config</td><td><code>CreateTenant</code>, <code>UpdateTenant</code>, <code>SearchTenants</code>, <code>DeleteTenant</code>, <code>FindTenantByCode</code>; <code>CreateAccountConfig</code>, <code>SearchAccountConfigs</code>, <code>UpdateAccountConfig</code></td></tr><tr><td>ID generation</td><td><code>CreateIdGenTemplate</code>, <code>UpdateIdGenTemplate</code>, <code>SearchIdGenTemplates</code>, <code>DeleteIdGenTemplate</code>, <code>GenerateID</code>, <code>BulkGenerateIDs</code></td></tr><tr><td>File store</td><td><code>UploadFiles</code>, <code>SearchFiles</code>, <code>DownloadFile</code>, <code>DeleteFile</code>, <code>CreateFileUploadURL</code>, <code>ConfirmFileUpload</code>, <code>GetFileDownloadURLs</code>; document-category CRUD</td></tr><tr><td>Individual</td><td><code>CreateIndividual</code>, <code>SearchIndividuals</code>, <code>IndividualExists</code>, <code>GetIndividual</code>, <code>UpdateIndividual</code>, <code>DeleteIndividual</code>; individual config</td></tr><tr><td>Employee</td><td><code>OnboardEmployee</code>, <code>CreateEmployees</code>, <code>SearchEmployees</code>, <code>GetEmployee</code>, <code>UpdateEmployee</code>, <code>PatchEmployee</code>, <code>DeleteEmployee</code>, <code>SetEmployeeActive</code>; jurisdictions</td></tr><tr><td>Notification templates</td><td><code>CreateTemplate</code>, <code>SearchNotificationTemplate</code>, <code>DeleteNotificationTemplate</code></td></tr><tr><td>Users and roles (Keycloak)</td><td><code>CreateUser</code>, <code>SearchUser</code>, <code>UpdateUser</code>, <code>DeleteUser</code>, <code>ResetPassword</code>, <code>CreateRole</code>, <code>AssignRoleToUser</code>, <code>DeleteRole</code></td></tr><tr><td>Boundary</td><td><code>CreateBoundaries</code>, <code>SearchBoundaries</code>, <code>UpdateBoundary</code>; hierarchy and relationship create, search and update</td></tr><tr><td>MDMS</td><td><code>CreateSchema</code>, <code>SearchSchema</code>, <code>CreateMdmsData</code>, <code>SearchMdmsData</code></td></tr><tr><td>Registry</td><td>Schema CRUD; <code>CreateRegistryData</code>, <code>GetRegistryData</code>, <code>SearchRegistryData</code>, <code>UpdateRegistryData</code>, <code>DeleteRegistryData</code>, <code>RegistryDataExists</code>, <code>VerifyRegistryData</code></td></tr><tr><td>Workflow</td><td>Process-definition, process, state, action and escalation-config CRUD; <code>Transition</code>, <code>SystemTransition</code>, <code>SearchTransitions</code>, <code>CountTransitions</code>, <code>RunAutoEscalation</code></td></tr></tbody></table>

Most functions take the server URL and a JWT, followed by a tenant ID (or, for the account functions, a client ID), as their first arguments, return the raw response body as a string, and have matching `Parse…` helpers that decode it into typed structs.

## Related Pages

* [Develop a Service on DIGIT](build-a-service-on-digit.md)
* [DIGIT CLI](../configure-digit/digit-cli.md)
