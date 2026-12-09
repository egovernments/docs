# Notify

## Overview

Notify is a pluggable notification service that dispatches messages over short message service (SMS), email, WhatsApp and push. The vendors that deliver messages are not compiled into it: they are separate provider jars, discovered when the service starts. This page is for architects who evaluate notification options and developers who write providers.

{% hint style="info" %}
**Full reference:** [Notify README](https://github.com/digitnxt/digit3/blob/master/src/services/notify/README.md) ·&#x20;

**Application programming interface (API) specification:** [Notify](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/notify.md) (does not match the served paths; see APIs)
{% endhint %}

{% hint style="info" %}
**Note:** Notify is not installed by the DIGIT 3.0 deployment shapes. It is excluded from bundling by design (it needs the `--enable-preview` Java virtual machine flag), the DevOps charts include no Notify release, and in the standard DIGIT 3.0 installation Kong programs no route for it. The shapes and the License & Permits (LnP) overlay send one-time passwords (OTPs) and messages through the Notification service instead. If you run Notify, run it as its own process.
{% endhint %}

This page describes the version of Notify documented in the linked README. The standard DIGIT 3.0 installation contains an earlier version with unversioned paths (for example `POST /notify`) that does not use the platform libraries.

Notify separates three concerns:

| Concern                                                                       | Where it lives                                                  |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Notification config**: what a message says on each channel                  | Stored per tenant, keyed by a template code                     |
| **Provider**: which vendors are available                                     | Discovered from jars in the plugins directory; listed read-only |
| **Provider mapping**: which vendor a tenant's channel uses, and in what order | Stored per tenant, per channel and, optionally, per country     |

The caller sends a template code and a recipient. Notify renders each enabled channel, picks providers from the mapping (falling back to the next provider if one fails) and records every attempt.

### Key Capabilities

* Multi-channel dispatch: SMS, email, WhatsApp and push.
* A provider plugin model: `notify-spi` defines the contract (`NotificationChannelProvider`), and provider fat jars are loaded from the plugins directory at startup. A provider whose credentials are missing does not register; the service still starts.
* Ordered provider fallback, per-tenant provider mappings and optional per-country routing.
* Switching a provider on or off for every tenant at runtime.
* Sending over Hypertext Transfer Protocol (HTTP) or, optionally, over a publish/subscribe topic through the same code path.
* Optional schema-per-tenant separation through `org.digit:tenant-migration`.
* Example providers for Gmail (email), SMSCountry (SMS) and Twilio (WhatsApp), and a provider template project.

## Architecture

<table><thead><tr><th width="149.73046875">Aspect</th><th>Detail</th></tr></thead><tbody><tr><td>Stack</td><td>Java 25 with preview features, Spring Boot 4, Jakarta Persistence API (JPA), <code>org.digit:tracer</code>, <code>org.digit:tenant-migration</code></td></tr><tr><td>Modules</td><td><code>notify-spi</code> (thin contract jar), <code>notify-app</code> (the runnable service), <code>notify-provider-examples</code>, <code>notify-provider-template</code></td></tr><tr><td>Data store</td><td>PostgreSQL. Flyway migrates the shared schema at startup unless <code>SPRING_FLYWAY_ENABLED=false</code>, with history table <code>notify_schema</code>.</td></tr><tr><td>Providers</td><td>External jars in <code>NOTIFY_PLUGINS_DIR</code> (default <code>/providers</code>)</td></tr><tr><td>Topics</td><td>Consumes <code>notify-send</code> when the topic consumer is enabled; consumes <code>account-migration</code> when tenant migration is enabled</td></tr></tbody></table>

<figure><img src="../../.gitbook/assets/design-services-notify-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

### API Contract Link

* API specification: [Notify](https://github.com/digitnxt/digit3/blob/master/docs/access/specifications/notify.md) (does not match the served paths; see APIs)
* Service reference: [Notify README](https://github.com/digitnxt/digit3/blob/master/src/services/notify/README.md)

### APIs

Every route except `/v3/providers` requires `X-Tenant-ID`. `X-User-ID` is optional and recorded as the actor. The service sets no context path by default; a deployment sets `SERVER_SERVLET_CONTEXT_PATH=/notify`, so the paths become `/notify/v3/...`.

<table><thead><tr><th width="190.6328125">Method</th><th width="261.00390625">Path</th><th>Purpose</th></tr></thead><tbody><tr><td><code>POST</code></td><td><code>/v3/notifications</code></td><td>Send a notification (<code>202</code> with the per-channel outcome)</td></tr><tr><td><code>POST</code></td><td><code>/v3/notification-configs</code></td><td>Create a notification config</td></tr><tr><td><code>GET</code></td><td><code>/v3/notification-configs</code></td><td>List notification configs (<code>templateCode</code>, <code>tag</code>, <code>isActive</code> filters)</td></tr><tr><td><code>GET</code>, <code>PUT</code>, <code>DELETE</code></td><td><code>/v3/notification-configs/{id}</code></td><td>Get, update or delete a notification config</td></tr><tr><td><code>POST</code></td><td><code>/v3/provider-mappings</code></td><td>Create a provider mapping</td></tr><tr><td><code>GET</code></td><td><code>/v3/provider-mappings</code></td><td>List provider mappings</td></tr><tr><td><code>PUT</code>, <code>DELETE</code></td><td><code>/v3/provider-mappings/{id}</code></td><td>Update or delete a provider mapping</td></tr><tr><td><code>GET</code></td><td><code>/v3/providers</code></td><td>List loaded providers</td></tr><tr><td><code>PATCH</code></td><td><code>/v3/providers/{id}/status</code></td><td>Switch a provider on or off</td></tr></tbody></table>

{% hint style="info" %}
**Note:** The published Notify specification (version `1.0.0`, base path `/v1`, unversioned resource paths such as `/notify`) does not match these `/v3` paths. Treat the service README as the reference for the implemented API.
{% endhint %}

## Data Model

The service stores its data in PostgreSQL. The database migrations in `src/services/notify/notify-app/src/main/resources/db/migration` create these tables:

* `notification_config`
* `provider_mapping`
* `provider`
* `notification_log`
* `notification_attempt`

## Configuration

| Variable                        | Default                                   | Description                                                                 |
| ------------------------------- | ----------------------------------------- | --------------------------------------------------------------------------- |
| `SPRING_DATASOURCE_URL`         | `jdbc:postgresql://localhost:5432/notify` | PostgreSQL Java Database Connectivity (JDBC) uniform resource locator (URL) |
| `SPRING_DATASOURCE_USERNAME`    | `notify`                                  | Database user                                                               |
| `SPRING_DATASOURCE_PASSWORD`    | Set through a secret                      | Database password                                                           |
| `SPRING_FLYWAY_ENABLED`         | `true`                                    | Set to `false` where an init container runs the migrations                  |
| `SERVER_SERVLET_CONTEXT_PATH`   | None                                      | Set to `/notify` in a deployment                                            |
| `NOTIFY_PLUGINS_DIR`            | `/providers`                              | Directory that contains provider fat jars                                   |
| `NOTIFY_TOPIC_SEND_ENABLED`     | `false`                                   | Enable the topic consumer                                                   |
| `NOTIFY_TOPIC_SEND`             | `notify-send`                             | Topic to consume                                                            |
| `PUBSUB_TYPE`                   | `kafka`                                   | `kafka` or `redis`                                                          |
| `KAFKA_BROKERS`                 | `localhost:9092`                          | Kafka bootstrap servers                                                     |
| `TENANT_MIGRATION_ENABLED`      | `false`                                   | Per-tenant schemas, created from `account-migration`                        |
| `TENANT_MIGRATION_SCHEMA_TABLE` | `notify_schema`                           | Flyway history table; must match the init container's                       |

Each provider reads its own credentials from the environment (for example `GMAIL_FROM_ADDRESS` and `GMAIL_APP_PASSWORD` for the Gmail example).

### Dependencies

<table><thead><tr><th width="148.109375">Direction</th><th width="274.33984375">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>PostgreSQL</td><td>Required</td></tr><tr><td>Infrastructure</td><td>Kafka or Redis</td><td>Optional: the send topic. When tenant migration is enabled, use the same backend as Account, which publishes <code>account-migration</code>.</td></tr><tr><td>External</td><td>Provider jars and their vendors</td><td>Message delivery</td></tr></tbody></table>

Notify makes no synchronous calls to other platform services.

### Deployment Notes

* Not deployed by any DIGIT 3.0 shape, and not part of the bundle manifests.
* To write a provider, add `notify-spi` as a `provided` dependency and implement `NotificationChannelProvider`. Register the class in `META-INF/services/org.digit.notify.spi.NotificationChannelProvider`, then build a shaded jar that excludes `notify-spi`. Copy the jar into the plugins directory, set its credentials and restart the service. `GET /v3/providers` confirms registration.

### Related Pages

* [Notifications & Templates configuration](../../deploy/configure-digit/notifications-and-templates.md)
* [Notification](notification.md)
* [Deployment Shapes](../architecture/deployment-shapes.md)
