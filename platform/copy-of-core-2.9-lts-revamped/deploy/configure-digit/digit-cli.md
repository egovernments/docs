---
description: >-
  Install the DIGIT CLI, configure its platform and tenant identities, and use
  its commands to configure a DIGIT 3.0 tenant.
---

# DIGIT CLI

## Overview

The DIGIT command-line interface (CLI) `digit` is the preferred way to load tenant configuration that the account service does not provision: users and roles, identifier (ID) generation templates, boundaries, registry and Master Data Management Service (MDMS) data, workflows, document categories, employees and notification templates. This page covers installation, sign-in, the full command reference and the example documents shipped with the CLI.

Use the CLI to sign in to tenants and to create, search and update their configuration from a terminal or a script. The CLI is a single Go binary built from the [digit-client-tools](https://github.com/digitnxt/digit-client-tools) repository, on top of the Go client library in the same repository.

It works with two kinds of identity:

<table><thead><tr><th width="150.73828125">Identity</th><th width="225.62109375">Realm</th><th>Used for</th></tr></thead><tbody><tr><td><strong>Platform</strong></td><td><code>master</code> (configurable)</td><td>Creating, updating, deactivating and deleting tenant accounts</td></tr><tr><td><strong>Tenant session</strong></td><td>The tenant's own realm</td><td>Everything else</td></tr></tbody></table>

Configuration and sessions are stored in `~/.digit/config.yaml`, written with owner-only permissions because it holds tokens. Several tenant sessions can be held at once, and you can switch between them without re-entering a password.

## Pre-requisites

* The public uniform resource locator (URL) of the DIGIT 3.0 gateway.
* A tenant administrator's username and password, and the secret of the tenant realm's `auth-server` client.
* A platform identity in the `master` realm, only if you manage tenant accounts.
* Go 1.21 or newer, only if you build the CLI from source.

## Use Cases

* Load the configuration of a newly onboarded tenant: roles, ID templates, boundaries, workflows, document categories and notification templates.
* Onboard employees and manage users and realm roles in Keycloak.
* Create, update and deactivate tenant accounts with a platform identity.
* Hold sessions for several tenants and switch between them.
* Script repeatable configuration from the shipped example documents.

## Steps

#### 1. Install the CLI

Release archives for Linux, macOS and Windows (x86\_64 and arm64) are published on the [releases page](https://github.com/digitnxt/digit-client-tools/releases). Each archive contains the `digit` binary, the `README.md` and the `examples/` folder used by the `--file` flags.

**Linux**

```bash
# x86_64; use digit-cli_Linux_arm64.tar.gz on arm64
curl -L -o digit-cli.tar.gz \
  "https://github.com/digitnxt/digit-client-tools/releases/latest/download/digit-cli_Linux_x86_64.tar.gz"
tar -xzf digit-cli.tar.gz
sudo mv digit /usr/local/bin/
digit --help
```

**macOS**

```bash
# Apple Silicon; use digit-cli_Darwin_x86_64.tar.gz on Intel
curl -L -o digit-cli.tar.gz \
  "https://github.com/digitnxt/digit-client-tools/releases/latest/download/digit-cli_Darwin_arm64.tar.gz"
tar -xzf digit-cli.tar.gz
sudo mv digit /usr/local/bin/
digit --help
```

**Windows**

```powershell
Invoke-WebRequest -Uri "https://github.com/digitnxt/digit-client-tools/releases/latest/download/digit-cli_Windows_x86_64.zip" -OutFile digit-cli.zip
Expand-Archive digit-cli.zip -DestinationPath digit-cli
# Add the digit-cli folder to your PATH, then verify:
digit --help
```

**From source**

Requires Go 1.21 or newer.

```bash
git clone https://github.com/digitnxt/digit-client-tools.git
cd digit-client-tools/digit-cli
go build -o digit .
./digit --help
```

#### 2. Store the server and the platform identity

```bash
read -rs PW    # type the platform password; it is not echoed or saved in history
digit config set --server https://my-digit.example.org \
  --platform-realm master --client-id admin-cli \
  --username <platform-admin> --password-stdin <<< "$PW" \
  --tenant-client-id auth-server --tenant-client-secret <auth-server-client-secret>
```

<table><thead><tr><th width="249.6640625">Flag</th><th>Description</th></tr></thead><tbody><tr><td><code>--server</code></td><td>Base URL of the gateway. The CLI appends service paths such as <code>idgen/v3/…</code> and <code>keycloak/…</code> to it.</td></tr><tr><td><code>--platform-realm</code>, <code>--client-id</code>, <code>--client-secret</code>, <code>--username</code>, <code>--password</code> / <code>--password-stdin</code></td><td>The platform identity in the <code>master</code> realm. Omit <code>--client-secret</code> for a public client such as <code>admin-cli</code>.</td></tr><tr><td><code>--tenant-client-id</code>, <code>--tenant-client-secret</code></td><td>The Keycloak client <code>digit login</code> uses for tenant realms. On realms created by the account service this is <code>auth-server</code>, a confidential client.</td></tr><tr><td><code>-f, --file</code></td><td>Load all of the above from a configuration file instead (see Configuration contexts).</td></tr></tbody></table>

You only need a platform identity to manage tenant accounts. For everything else, the server and the tenant client are enough.

#### 3. Log in to a tenant

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant MYTENANT --username <admin-email> --password-stdin <<< "$PW"
digit config show
```

`digit login` performs a password grant against the tenant's realm and stores the session. Renewals use the refresh token; pass `--store-password` to keep the password for unattended use beyond the realm's single sign-on (SSO) idle window. When `--username` is omitted, the CLI looks up the tenant's registered admin email from the account service.

#### 4. Switch between tenants

```bash
read -rs PW    # type the password; it is not echoed or saved in history
digit login --tenant OTHERTENANT --username <admin-email> --password-stdin <<< "$PW"
digit use-tenant              # list stored sessions
digit use-tenant MYTENANT     # make one active
digit logout --tenant OTHERTENANT
```

Prefer `--password-stdin` to `--password`: a flag value is visible to anyone who can run `ps` and is kept in your shell history. The examples on this page read the password into a variable with `read -rs PW` and pass it with `<<< "$PW"`, so it is neither echoed nor saved in your history.

## Sample Configuration

#### Configuration contexts

A configuration file can define several named contexts. The shipped `examples/digit-config.yaml`:

```yaml
apiVersion: v1
kind: Config
current-context: development

contexts:
  # Minimum needed when the platform auth flag is off: where the server is, and which Keycloak
  # client 'digit login' should authenticate tenant users with.
  - name: development
    context:
      server: https://my-digit.example.org
      tenant-client-id: auth-server
      tenant-client-secret: <auth-server-client-secret>

  # Adds a platform identity, for when the tenant-lifecycle endpoints require one.
  - name: development-with-platform
    context:
      server: https://my-digit.example.org
      tenant-client-id: auth-server
      tenant-client-secret: <auth-server-client-secret>
      realm: master
      client-id: admin-cli
      client-secret: ""
      username: <platform-admin>
      password: <platform-password>
```

```bash
digit config set --file digit-config.yaml
digit config get-contexts --file digit-config.yaml
digit config use-context development-with-platform --file digit-config.yaml
```

#### Example documents

The `examples/` folder holds a working document for each command that takes `--file`:

| File                         | Used by                                                   | Described in                   |
| ---------------------------- | --------------------------------------------------------- | ------------------------------ |
| `digit-config.yaml`          | `config set`, `config get-contexts`, `config use-context` | Configuration contexts         |
| `boundary-hierarchy.yaml`    | `create-boundary-hierarchy`                               | Boundary                       |
| `boundaries.yaml`            | `create-boundaries`                                       | Boundary                       |
| `registry-schema.yaml`       | `create-registry-schema`                                  | Master Data & Registry Schemas |
| `registry-data.yaml`         | `create-registry-data`                                    | Master Data & Registry Schemas |
| `mdms-schema.yaml`           | `create-mdms-schema`                                      | Master Data & Registry Schemas |
| `mdms-data.yaml`             | `create-mdms-data`                                        | Master Data & Registry Schemas |
| `workflow.yaml`              | `create-workflow`, `update-workflow`                      | Workflow                       |
| `notification-template.yaml` | `create-notification-template`                            | Notifications & Templates      |

#### A first configuration session

The sequence below loads a minimal configuration into a fresh tenant using the shipped examples, the `ADMIN` boundary files from Boundary (`admin-hierarchy.yaml` and `admin-boundaries.yaml`) and inline flags. Adjust codes and values for your tenant.

```bash
read -rs PW    # type the admin password; it is not echoed or saved in history
digit login --tenant MYTENANT --username <admin-email> --password-stdin <<< "$PW"

# identifiers the employee and individual services draw from
digit create-idgen-template --template-code EmployeeCode --template "EMP-{SEQ}" --padding-length 5
digit search-idgen-template

# a role for workflow actions
digit create-role --role-name APPROVER --description "Approves applications"

# geography: hierarchy, boundaries, then relationships root-first (the ADMIN example from Boundary)
digit create-boundary-hierarchy --file admin-hierarchy.yaml
digit create-boundaries --file admin-boundaries.yaml
digit create-boundary-relationships --code CITY-01 --hierarchy-type ADMIN --boundary-type CITY
digit create-boundary-relationships --code ZONE-01 --hierarchy-type ADMIN --boundary-type ZONE --parent CITY-01
digit create-boundary-relationships --code WARD-001 --hierarchy-type ADMIN --boundary-type WARD --parent ZONE-01

# a document category, then a workflow
digit create-filestore-document-category --code APPLICATION_FORM --type business-license \
  --allowed-format pdf --max-size 2MB --active
digit create-workflow --file examples/workflow.yaml
digit search-workflow --code PGR67
```

The user and role commands print the tenant they acted on. Add `--json` to most other commands to see the service's raw response.

### Using a gateway token directly

Every service command accepts `--jwt-token` (and `--server`) to override the stored identity. The tenant and the user identity sent to the services are read from the token itself: the tenant is the realm that issued it.

{% hint style="info" %}
**Warning:** On environments built with the DIGIT-DevOps installer, Kong's `keycloak-rbac` plugin accepts only tokens issued through Keycloak's in-cluster URL. A token obtained by `digit login` through the public URL can be rejected by the gateway with `401 "Token rejected by Keycloak"`. If that happens, mint a token with `08-token.sh` and pass it with `--jwt-token "$TOKEN"`. See Mint an access token.
{% endhint %}

### Branch and deployment compatibility

Some CLI service paths differ from those of the standard DIGIT 3.0 installation. Check these differences before using the CLI against a standard installation:

<table><thead><tr><th width="229.328125">Commands</th><th>What to know</th></tr></thead><tbody><tr><td><code>*-account</code>, <code>*-account-config</code></td><td>Use <code>/accounts/v3</code>. The standard DIGIT 3.0 installation serves <code>/account/v3</code>, so these fail unless the plural path is routed (the License &#x26; Permits (LnP) overlay adds alias routes). Use the account application programming interface (API) instead. See Tenant Onboarding.</td></tr><tr><td><code>*-individual</code>, <code>*-individual-config</code></td><td>Use <code>/individuals/v3</code>; the standard installation serves <code>/individual/v3</code>. Same remedy.</td></tr><tr><td><code>digit login</code> without <code>--username</code></td><td>Looks the admin email up through the account path above. Pass <code>--username</code> explicitly.</td></tr><tr><td><code>*-mdms-*</code></td><td>Need an MDMS v2 deployment. The stock deployment shapes do not deploy MDMS. See Master Data &#x26; Registry Schemas.</td></tr><tr><td><code>create-notification-template</code></td><td>Sends a <code>version</code> field, but the notification service assigns versions itself (create is always <code>v1</code>). See Notifications &#x26; Templates.</td></tr></tbody></table>

All other commands use the same paths in every build.

### Common flags

<table><thead><tr><th width="149.8984375">Flag</th><th>Description</th></tr></thead><tbody><tr><td><code>--server</code></td><td>Server URL, overriding the stored configuration</td></tr><tr><td><code>--jwt-token</code></td><td>JSON Web Token (JWT) to use instead of the configured identity</td></tr><tr><td><code>--json</code></td><td>Print the service's raw JSON response instead of a table</td></tr><tr><td><code>--tenant</code></td><td>On commands that address a tenant's realm or account record. Defaults to the active session, except on destructive commands, which require it explicitly together with <code>--confirm</code>.</td></tr></tbody></table>

The boundary commands and the Keycloak commands other than `search-user` and `search-role`, take no `--json`.

### Command reference

The tables list every command with its required flags and the flags you use most. The [CLI README](https://github.com/digitnxt/digit-client-tools/blob/main/digit-cli/README.md#command-reference) documents every flag of every command, and `digit <command> --help` prints them.

#### Sessions and configuration

<table><thead><tr><th width="194.14453125">Command</th><th width="306.4921875">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>config set</code></td><td>Store the server, platform identity and tenant client</td><td><code>--server</code>, <code>--platform-realm</code>, <code>--client-id</code>, <code>--client-secret</code>, <code>--username</code>, <code>--password-stdin</code>, <code>--tenant-client-id</code>, <code>--tenant-client-secret</code>, <code>-f</code></td></tr><tr><td><code>config show</code></td><td>Show the active configuration and stored sessions</td><td></td></tr><tr><td><code>config get-contexts</code></td><td>List contexts in a configuration file</td><td><code>-f</code></td></tr><tr><td><code>config use-context &#x3C;name></code></td><td>Switch to a context from a configuration file</td><td><code>-f</code></td></tr><tr><td><code>login</code></td><td>Authenticate against a tenant and make it active</td><td><code>--tenant</code> (required), <code>--username</code>, <code>--password-stdin</code>, <code>--client-id</code>, <code>--client-secret</code>, <code>--store-password</code></td></tr><tr><td><code>logout</code></td><td>Discard a stored tenant session</td><td><code>--tenant</code>, <code>--all</code></td></tr><tr><td><code>use-tenant [&#x3C;TENANT>]</code></td><td>List sessions, or switch the active tenant</td><td></td></tr></tbody></table>

#### Accounts (tenants)

<table><thead><tr><th width="177.234375">Command</th><th width="201.39453125">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-account</code></td><td>Create a tenant</td><td><code>--name</code>, <code>--email</code> (required); <code>--password</code>, <code>--phone</code>, <code>--address</code>, <code>--city</code>, <code>--state</code>, <code>--pincode</code>, <code>--country</code>, <code>--attribute key=value</code></td></tr><tr><td><code>search-account</code></td><td>Search or list tenants</td><td><code>--tenant</code>, <code>--name</code>, <code>--email</code>, <code>--active</code>, <code>--page</code>, <code>--size</code></td></tr><tr><td><code>update-account</code></td><td>Update contact details</td><td><code>--id</code> or <code>--tenant</code>; <code>--phone</code>, <code>--address</code>, <code>--city</code>, <code>--state</code>, <code>--pincode</code>, <code>--country</code>, <code>--attribute</code></td></tr><tr><td><code>deactivate-account</code></td><td>Block all sign-ins for a tenant</td><td><code>--tenant</code> or <code>--id</code>, <code>--confirm</code></td></tr><tr><td><code>reactivate-account</code></td><td>Reactivate a tenant</td><td><code>--tenant</code> or <code>--id</code></td></tr><tr><td><code>delete-account</code></td><td>Permanently delete a tenant</td><td><code>--tenant</code> or <code>--id</code>, <code>--confirm</code></td></tr><tr><td><code>create-account-config</code></td><td>Add a configuration entry</td><td><code>--key</code>, <code>--value</code> (required); <code>--description</code></td></tr><tr><td><code>search-account-config</code></td><td>List a tenant's configuration</td><td><code>--key</code>, <code>--active</code>, <code>--tenant</code>, <code>--page</code>, <code>--size</code></td></tr><tr><td><code>update-account-config</code></td><td>Update a configuration entry</td><td><code>--id</code> (required); <code>--key</code>, <code>--value</code>, <code>--description</code>, <code>--active</code></td></tr></tbody></table>

#### Users and roles (Keycloak)

<table><thead><tr><th width="172.6328125">Command</th><th width="215.88671875">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-user</code></td><td>Create a user in the tenant's realm</td><td><code>-u, --username</code>, <code>-e, --email</code> (required); <code>-p, --password</code>, <code>--temporary</code>, <code>--first-name</code>, <code>--last-name</code>, <code>--require-action</code>, <code>--enabled</code>, <code>--email-verified</code></td></tr><tr><td><code>search-user</code></td><td>Search users</td><td><code>-u, --username</code> (substring)</td></tr><tr><td><code>update-user</code></td><td>Update a user</td><td><code>-u, --username</code> (required); <code>-e, --email</code>, <code>--first-name</code>, <code>--last-name</code>, <code>--enabled</code></td></tr><tr><td><code>delete-user</code></td><td>Delete a user</td><td><code>-u, --username</code>, <code>--tenant</code>, <code>--confirm</code></td></tr><tr><td><code>reset-password</code></td><td>Set a user's password</td><td><code>-u, --username</code>, <code>-p, --password</code> (required); <code>--temporary</code></td></tr><tr><td><code>send-password-reset</code></td><td>Email a set-password link</td><td><code>-u, --username</code> (required); <code>--actions</code> (default <code>UPDATE_PASSWORD</code>)</td></tr><tr><td><code>create-role</code></td><td>Create a realm role</td><td><code>-n, --role-name</code> (required); <code>-d, --description</code></td></tr><tr><td><code>search-role</code></td><td>List realm roles, or a user's roles</td><td><code>-u, --username</code></td></tr><tr><td><code>assign-role</code></td><td>Assign a realm role to a user</td><td><code>-n, --role-name</code>, <code>-u, --username</code> (required)</td></tr><tr><td><code>delete-role</code></td><td>Delete a realm role</td><td><code>-n, --role-name</code>, <code>--tenant</code>, <code>--confirm</code></td></tr></tbody></table>

#### ID generation

| Command                 | Purpose                            | Key flags                                                                                                                                     |
| ----------------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `create-idgen-template` | Create a template                  | `--template-code`, `--template` (required); `--scope`, `--start`, `--padding-length`, `--padding-char`, `--random-length`, `--random-charset` |
| `update-idgen-template` | Create a new version of a template | Same as create                                                                                                                                |
| `search-idgen-template` | List templates                     | `--template-code`, `--version`, `--id`, `--limit`, `--offset`                                                                                 |
| `delete-idgen-template` | Delete one version                 | `--template-code`, `--version` (required)                                                                                                     |
| `generate-id`           | Generate one ID                    | `--template-code` (required); `--variable key=value`                                                                                          |
| `generate-id-bulk`      | Generate up to 1000 IDs            | `--template-code`, `--count` (required); `--variable`                                                                                         |

#### File store

| Command                              | Purpose                      | Key flags                                                                                                                                                   |
| ------------------------------------ | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `create-filestore-document-category` | Create a document category   | `--code`, `--type`, `--allowed-format` (required; `--allowed-format` is repeatable); `--min-size`, `--max-size`, `--sensitive`, `--active`, `--description` |
| `search-filestore-document-category` | List categories              | `--code`, `--type`, `--sensitive`, `--limit`, `--offset`                                                                                                    |
| `update-filestore-document-category` | Update a category            | `--code` (required); `--allowed-format`, `--min-size`, `--max-size`, `--sensitive`, `--active`                                                              |
| `delete-filestore-document-category` | Delete a category            | `--code` (required)                                                                                                                                         |
| `upload-file`                        | Upload one or more files     | `--file` (required, repeatable); `--module`, `--tag`, `--owner-id`                                                                                          |
| `create-file-upload-url`             | Get a pre-signed upload URL  | `--file-name`, `--content-type`, `--module`, `--tag` (required); `--owner-id`                                                                               |
| `confirm-file-upload`                | Register a pre-signed upload | `--file-store-id` (required)                                                                                                                                |
| `get-file-download-urls`             | Get pre-signed download URLs | `--file-store-id` (required, repeatable)                                                                                                                    |
| `search-files`                       | Search stored files          | `--file-store-id`, `--owner-id`, `--tag`                                                                                                                    |
| `download-file`                      | Download a file              | `--file-store-id` (required); `--output`                                                                                                                    |
| `delete-file`                        | Delete a file                | `--file-store-id` (required)                                                                                                                                |

#### Boundaries

| Command                         | Purpose                         | Key flags                                                                                                                           |
| ------------------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `create-boundary-hierarchy`     | Create a hierarchy from YAML    | `--file` (required)                                                                                                                 |
| `search-boundary-hierarchy`     | Get a hierarchy                 | `--hierarchy-type` (required)                                                                                                       |
| `update-boundary-hierarchy`     | Replace a hierarchy             | `--id`, `--file` (required)                                                                                                         |
| `create-boundaries`             | Create boundaries from YAML     | `--file` (required)                                                                                                                 |
| `search-boundaries`             | Search by code or by point      | `--code`, or `--latitude` and `--longitude`; `--limit`, `--offset`                                                                  |
| `update-boundary`               | Replace a boundary              | `--id`, `--file` (required)                                                                                                         |
| `create-boundary-relationships` | Place a boundary in a hierarchy | `--code`, `--hierarchy-type`, `--boundary-type` (required); `--parent`                                                              |
| `search-boundary-relationships` | Search relationships            | `--hierarchy-type`, `--boundary-type`, `--code`, `--parent`, `--include-children`, `--include-parents`, `--latitude`, `--longitude` |
| `update-boundary-relationship`  | Replace a relationship          | `--id`, `--file` (required)                                                                                                         |

#### Registry

<table><thead><tr><th width="223.48828125">Command</th><th width="248.640625">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-registry-schema</code></td><td>Create a schema</td><td><code>--file</code> (required); the schema code is read from the file's <code>schemaCode</code></td></tr><tr><td><code>update-registry-schema</code></td><td>Create a new schema version</td><td><code>--schema-code</code>, <code>--file</code> (required)</td></tr><tr><td><code>search-registry-schema</code></td><td>List schemas or fetch one</td><td><code>--schema-code</code>, <code>--version</code></td></tr><tr><td><code>delete-registry-schema</code></td><td>Delete a schema</td><td><code>--schema-code</code> (required)</td></tr><tr><td><code>create-registry-data</code></td><td>Create a record</td><td><code>--file</code> or <code>--data</code>; <code>--schema-code</code> (required with <code>--data</code>; overrides the file's <code>schemaCode</code>)</td></tr><tr><td><code>update-registry-data</code></td><td>Replace a record</td><td><code>--schema-code</code>, <code>--id</code>, <code>--version</code> (required); <code>--file</code> or <code>--data</code></td></tr><tr><td><code>get-registry-data</code></td><td>Fetch one record</td><td><code>--schema-code</code> (required); <code>--id</code> or <code>--registry-id</code>; <code>--history</code></td></tr><tr><td><code>search-registry-data</code></td><td>Search records</td><td><code>--schema-code</code> (required); <code>--filter key=value</code>, <code>--contains key=value</code>, <code>--limit</code>, <code>--offset</code></td></tr><tr><td><code>delete-registry-data</code></td><td>Delete a record</td><td><code>--schema-code</code>, <code>--id</code> (required)</td></tr><tr><td><code>check-registry-data</code></td><td>Check a record exists</td><td><code>--schema-code</code>, <code>--id</code> (required)</td></tr><tr><td><code>check-registry-field</code></td><td>Check a field value is in use</td><td><code>--schema-code</code>, <code>--value</code> (required); <code>--field</code> (default <code>registryId</code>)</td></tr><tr><td><code>verify-registry-data</code></td><td>Verify a record's signature</td><td><code>--schema-code</code> (required); <code>--id</code> or <code>--registry-id</code></td></tr></tbody></table>

#### Workflow

<table><thead><tr><th width="204.98828125">Command</th><th width="222.7265625">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-workflow</code></td><td>Create a full definition from YAML</td><td><code>--file</code> (required)</td></tr><tr><td><code>update-workflow</code></td><td>Replace a definition (new version)</td><td><code>--code</code>, <code>--file</code> (required)</td></tr><tr><td><code>search-workflow</code></td><td>List definitions or fetch one</td><td><code>--code</code>, <code>--version</code></td></tr><tr><td><code>delete-workflow</code></td><td>Delete a definition</td><td><code>--code</code> (required)</td></tr><tr><td><code>create-workflow-state</code> / <code>update-workflow-state</code></td><td>Add or update a state</td><td><code>--process-code</code>, <code>--code</code> (required); <code>--name</code>, <code>--type</code>, <code>--sla</code>, <code>--description</code>, <code>--parallel</code>, <code>--join</code>, <code>--branch-state</code></td></tr><tr><td><code>search-workflow-state</code> / <code>delete-workflow-state</code></td><td>List, fetch or delete states</td><td><code>--process-code</code> (required); <code>--code</code> (required on delete)</td></tr><tr><td><code>create-workflow-action</code> / <code>update-workflow-action</code></td><td>Add or update an action</td><td><code>--process-code</code>, <code>--state-code</code>, <code>--code</code> (required), <code>--next-state</code> (required on create); <code>--label</code>, <code>--role</code>, <code>--assignee-check</code></td></tr><tr><td><code>search-workflow-action</code> / <code>delete-workflow-action</code></td><td>List, fetch or delete actions</td><td><code>--process-code</code>, <code>--state-code</code> (required); <code>--code</code> (required on delete)</td></tr><tr><td><code>create-workflow-escalation</code> / <code>update-workflow-escalation</code></td><td>Add or update an escalation rule</td><td><code>--process-code</code>, <code>--state-code</code> (required); <code>--escalation-action</code>, <code>--state-sla-minutes</code>, <code>--process-sla-minutes</code></td></tr><tr><td><code>search-workflow-escalation</code> / <code>delete-workflow-escalation</code></td><td>List or delete escalation rules</td><td><code>--process-code</code> (required); <code>--state-code</code> (required on delete)</td></tr><tr><td><code>run-workflow-auto-escalation</code></td><td>Apply escalation rules now</td><td><code>--process-code</code> (required)</td></tr><tr><td><code>search-workflow-auto-escalations</code></td><td>List automatically escalated entities</td><td><code>--process-code</code>, <code>--page</code>, <code>--size</code></td></tr><tr><td><code>transition-workflow</code></td><td>Move an entity through a workflow</td><td><code>--process-code</code>, <code>--entity-id</code> (required); <code>--init</code>, <code>--action</code>, <code>--current-state</code>, <code>--assignee</code>, <code>--comment</code>, <code>--role</code>, <code>--system</code>, <code>--version</code></td></tr><tr><td><code>search-workflow-transitions</code></td><td>Search entities in workflows</td><td><code>--process-code</code>, <code>--entity-id</code>, <code>--current-state</code>, <code>--assignee</code>, <code>--history</code>, <code>--escalated</code>, <code>--page</code>, <code>--size</code></td></tr><tr><td><code>count-workflow-transitions</code></td><td>Count entities</td><td><code>--count-type</code> (required: <code>total</code>, <code>status</code>, <code>inbox</code>, <code>escalated</code>, <code>slaBreached</code>, <code>nearSla</code>, <code>actionTaken</code>); <code>--process-code</code>, <code>--sla-type</code>, <code>--from-date</code>, <code>--to-date</code></td></tr></tbody></table>

#### Individuals

<table><thead><tr><th width="181.8359375">Command</th><th width="181.41015625">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-individual</code></td><td>Create a person record</td><td><code>--given-name</code>, <code>--family-name</code>, <code>--mobile-number</code>, <code>--email</code>, <code>--gender</code>, <code>--date-of-birth</code>, <code>--file</code> (addresses, identifiers, documents)</td></tr><tr><td><code>search-individual</code></td><td>Search individuals</td><td><code>--id</code>, <code>--individual-id</code>, <code>--user-id</code>, <code>--mobile-number</code>, <code>--given-name</code>, <code>--gender</code>, <code>--date-of-birth</code>, <code>--include-deleted</code>, <code>--page</code>, <code>--size</code></td></tr><tr><td><code>get-individual</code></td><td>Fetch one individual</td><td><code>--id</code> (required)</td></tr><tr><td><code>update-individual</code></td><td>Update an individual</td><td><code>--id</code>, <code>--version</code> (required) plus the create flags</td></tr><tr><td><code>delete-individual</code></td><td>Delete an individual</td><td><code>--id</code> (required)</td></tr><tr><td><code>check-individual</code></td><td>Check whether a match exists</td><td>Same filters as search</td></tr><tr><td><code>create-individual-config</code></td><td>Set the tenant's validation rules</td><td><code>--mobile-regex</code>, <code>--name-regex</code>, <code>--uniqueness-criterion</code></td></tr><tr><td><code>search-individual-config</code></td><td>Show the tenant's validation rules</td><td></td></tr></tbody></table>

#### Employees

<table><thead><tr><th width="170.1640625">Command</th><th width="223.90234375">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>onboard-employee</code></td><td>Create a login, a person record and an employee in one call</td><td><code>--file</code> (required)</td></tr><tr><td><code>create-employee</code></td><td>Create an employee for an existing login and person</td><td><code>--user-id</code>, <code>--individual-id</code>, <code>--code</code>, <code>--department</code>, <code>--designation</code>, <code>--employee-type</code>, <code>--status</code>, <code>--date-of-appointment</code>, <code>--file</code></td></tr><tr><td><code>search-employee</code></td><td>Search employees</td><td><code>--id</code>, <code>--code</code>, <code>--user-id</code>, <code>--department</code>, <code>--designation</code>, <code>--employee-type</code>, <code>--status</code>, <code>--role</code>, <code>--active</code>, <code>--limit</code>, <code>--offset</code></td></tr><tr><td><code>get-employee</code></td><td>Fetch one employee</td><td><code>--id</code> (required)</td></tr><tr><td><code>update-employee</code></td><td>Replace an employee record</td><td><code>--id</code> (required) plus the create flags</td></tr><tr><td><code>patch-employee</code></td><td>Change named fields</td><td><code>--id</code>, <code>--version</code> (required); <code>--department</code>, <code>--designation</code>, <code>--employee-type</code>, <code>--status</code>, <code>--active</code></td></tr><tr><td><code>deactivate-employee</code> / <code>reactivate-employee</code></td><td>Change an employee's status</td><td><code>--id</code> (required)</td></tr><tr><td><code>delete-employee</code></td><td>Delete an employee</td><td><code>--id</code> (required)</td></tr><tr><td><code>create-employee-jurisdiction</code></td><td>Give an employee a jurisdiction</td><td><code>--employee-id</code> (required); <code>--hierarchy-type</code>, <code>--boundary-type</code>, <code>--boundary-code</code>, <code>--file</code></td></tr><tr><td><code>search-employee-jurisdiction</code></td><td>List or fetch jurisdictions</td><td><code>--employee-id</code> (required); <code>--id</code></td></tr><tr><td><code>update-employee-jurisdiction</code></td><td>Replace a jurisdiction</td><td><code>--employee-id</code>, <code>--id</code> (required)</td></tr></tbody></table>

#### Notification

<table><thead><tr><th width="209.21875">Command</th><th width="193.39453125">Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>create-notification-template</code></td><td>Create a template</td><td><code>--template-id</code>, <code>--type</code>, <code>--subject</code>, <code>--content</code> or <code>--content-file</code>, <code>--html</code>, <code>--version</code>; or <code>--file</code>; or <code>--default --template-id</code></td></tr><tr><td><code>search-notification-template</code></td><td>Fetch a template</td><td><code>--template-id</code> (required)</td></tr><tr><td><code>delete-notification-template</code></td><td>Delete one version</td><td><code>--template-id</code>, <code>--version</code> (required)</td></tr></tbody></table>

#### MDMS

| Command              | Purpose         | Key flags                                     |
| -------------------- | --------------- | --------------------------------------------- |
| `create-mdms-schema` | Create a schema | `--file`, or `--default` with `--code`        |
| `search-mdms-schema` | Fetch a schema  | `--code` (required)                           |
| `create-mdms-data`   | Create records  | `--file`, or `--default` with `--schema-code` |
| `search-mdms-data`   | Search records  | `--code` (required); `--unique-identifiers`   |

#### Build

<table><thead><tr><th width="222.57421875">Command</th><th>Purpose</th><th>Key flags</th></tr></thead><tbody><tr><td><code>build &#x3C;github_repo_url></code></td><td>Clone a repository, test it, build an image, scan it and push it</td><td><code>--branch</code>, <code>--image-name</code>, <code>--docker-org</code>, <code>--docker-user</code>, <code>--docker-token</code>, <code>--workdir</code>, <code>--skip-scan</code></td></tr></tbody></table>

`digit build` is not a configuration command; it is covered in Build Images from Source.

### Common pitfalls

| Symptom                                              | Cause                                                                                                                                                                        | Fix                                                                                                                                        |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `no tenant client configured` on `digit login`       | `config set` did not store `--tenant-client-id`.                                                                                                                             | Run `digit config set --tenant-client-id auth-server --tenant-client-secret <secret>`, or pass `--client-id`/`--client-secret` to `login`. |
| `could not determine the username for tenant …`      | The account lookup path is not routed on this deployment.                                                                                                                    | Pass `--username <admin-email>`.                                                                                                           |
| `401 Token rejected by Keycloak` on service commands | Token issued through the public Keycloak URL on an installer-built environment.                                                                                              | Pass `--jwt-token` with a token from `08-token.sh`.                                                                                        |
| `--tenant is required for …`                         | Destructive commands never use the active session implicitly.                                                                                                                | Name the tenant and add `--confirm`.                                                                                                       |
| `404` on account or individual commands              | Paths in the standard DIGIT 3.0 installation are singular (`/account`, `/individual`).                                                                                       | Use the API for those operations, or route the plural paths.                                                                               |
| `send-password-reset` fails                          | Keycloak cannot send the email: realms created by the account service in the standard DIGIT 3.0 installation have no Simple Mail Transfer Protocol (SMTP) server configured. | Configure SMTP on the realm in Keycloak, or use `reset-password`.                                                                          |

## Related Pages

* Tenant Onboarding
* Client Libraries
