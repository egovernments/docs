# Kong - API Gateway

## Overview

Kong is the single entry point to DIGIT 3.0. It routes each request to the service, or bundle, that owns the path. It also validates the caller's JSON Web Token (JWT), checks authorisation with Keycloak, enforces logout, and adds trusted identity metadata before the request reaches the upstream. This page is for architects and operators who need to understand or change the gateway configuration.

{% hint style="info" %}
**Full reference:** [Kong README](https://github.com/digitnxt/digit3/blob/master/src/services/kong/README.md) and `src/services/kong/setup.py` ·&#x20;

**Application programming interface (API) specification:** not applicable
{% endhint %}

DIGIT 3.0 ships a custom Kong image: the official `kong` image plus five Lua plugins from `src/services/kong/plugins/`. One idempotent script, `setup.py`, programs the gateway through the Kong Admin API for every deployment shape. Every write is an upsert, so the script is safe to re-run. It retries transient Admin API failures (5xx and connection errors, five attempts, two seconds apart).

The script programs:

* one Kong **service** per DIGIT service (upstream host and port), plus `keycloak`;
* one **route** per service that keeps the request path (`strip_path=false`), so each service serves under its own context path;
* unprotected bootstrap routes for tenant creation and the Keycloak passthrough;
* the **plugin chain** on every protected route.

### Key Capabilities

* Manifest-driven upstreams: the same bundle manifest that generates the bundles also tells Kong where each service lives.
* JWT validation against each tenant realm's JSON Web Key Set (JWKS) in Keycloak.
* Per-request authorisation through Keycloak Authorisation Services, using User-Managed Access (UMA), with a decision cache.
* Logout-driven token revocation backed by Redis.
* Header and body enrichment with trusted tenant, user and tracing metadata.
* Dedicated whitelist routes for endpoints that must be public.

## Architecture

**Routes and upstreams**

<table><thead><tr><th width="295.828125">Route</th><th width="200.7734375">Paths</th><th>Plugins</th></tr></thead><tbody><tr><td>One per service: <code>workflow</code>, <code>localization</code>, <code>notification</code>, <code>template-config</code>, <code>boundary</code>, <code>individual</code>, <code>idgen</code>, <code>employee</code>, <code>otp</code>, <code>registry</code>, <code>billing</code>, <code>pg-service</code>, <code>apportion</code>, <code>filestore</code>, <code>url-shortener</code>, <code>mdms-v2</code></td><td><code>/&#x3C;service></code></td><td>Full chain</td></tr><tr><td><code>account-config-route</code></td><td><code>/account/v3/config</code>, <code>/account/v3/canonical/config</code> (<code>POST</code>, <code>PUT</code>)</td><td>Full chain</td></tr><tr><td><code>account-route</code></td><td><code>/account</code></td><td>None. Tenant creation must work before any realm exists.</td></tr><tr><td><code>account-config-read-route</code></td><td><code>/account/v3/config</code>, <code>/account/v3/canonical/config</code> (<code>GET</code>)</td><td>None. A tenant's login screen reads configuration before a token exists.</td></tr><tr><td><code>keycloak-route</code></td><td><code>/keycloak</code></td><td>None</td></tr></tbody></table>

Only the upstream host changes between deployment shapes, and `setup.py` derives it from the bundle manifest:

| Shape            | `KONG_BUNDLE_MANIFESTS`                                   | Upstream of each catalogue service                                                                         |
| ---------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Per-service      | `none`                                                    | `http://<service>.egov.svc.cluster.local:8080`                                                             |
| Single-container | unset (defaults to `src/bundles/dev-bundle.package.yaml`) | `http://dev-bundle.<namespace>.svc.cluster.local:8080`                                                     |
| Domain-bundles   | `src/bundles/domain-split.package.yaml`                   | The bundle that includes the service, for example `http://admin-bundle.<namespace>.svc.cluster.local:8080` |
| Custom grouping  | Your manifest                                             | The bundle that includes the service                                                                       |

A service listed in no manifest keeps its per-service address. If you remove a service from a bundle, its upstream reverts on the next run with no extra flags. The `mdms-v2` service and route are programmed for environments that deploy Master Data Management Service (MDMS). In the standard shapes, requests to them fail unless MDMS v2 is deployed.

**Plugin chain**

Plugins run in priority order: `dynamic-jwt` (1010), `token-revocation` (1000), `header-enrichment` (800), `keycloak-rbac` (700) and `metadata-enrichment` (690). As a result, only authenticated, non-revoked and authorised requests have their body metadata rewritten.

<table><thead><tr><th width="177.27734375">Plugin</th><th>What it does</th></tr></thead><tbody><tr><td><code>dynamic-jwt</code></td><td>Reads the token from the <code>Authorization</code> header (or a <code>jwt</code> uniform resource identifier parameter) and takes the realm from the issuer. It fetches that realm's JWKS from the configured in-cluster Keycloak uniform resource locator (URL), not from the public issuer host, and verifies the signature and <code>exp</code>.</td></tr><tr><td><code>token-revocation</code></td><td>Runs after <code>dynamic-jwt</code>. It rejects tokens whose session has been revoked, and revokes the session on a <code>POST</code> whose final path segment is <code>logout</code>. Entries live in Redis for <code>revocation_ttl</code> (<code>50400</code> seconds). If Redis is unreachable, the plugin denies the request.</td></tr><tr><td><code>header-enrichment</code></td><td>Resolves the tenant (from JWT claims first, then from the configured headers, then a default). It sets identity and tracing headers for the upstream, such as <code>X-Tenant-ID</code> and <code>X-User-ID</code>, plus correlation and response-time headers.</td></tr><tr><td><code>keycloak-rbac</code></td><td>Asks Keycloak (client <code>auth-server</code>) whether the caller may perform this path and method. Decisions are cached per nginx worker for 300 seconds. The authorisation rules are the tenant realm's resources, created when Account imports the realm, so there is nothing to seed in Kong.</td></tr><tr><td><code>metadata-enrichment</code></td><td>On canonical routes only (<code>/v3/canonical/</code>), writes verified tenant, user, roles, timestamp and tracing identifiers (IDs) into the <code>RequestMetadata</code> body block. Legacy routes are forwarded without the body being read.</td></tr></tbody></table>

After programming, anonymous requests to any protected service prefix get `401`, and `/keycloak` redirects (`303`).

<figure><img src="../../.gitbook/assets/design-services-kong-1.png" alt=""><figcaption></figcaption></figure>

## API Specifications

### API Contract Link

* API specification: Not applicable
* Service reference: [Kong README](https://github.com/digitnxt/digit3/blob/master/src/services/kong/README.md)

### APIs

Kong exposes no DIGIT API of its own. The gateway serves every service path listed on the other service pages. The Admin API is used for configuration:

<table><thead><tr><th width="143.19140625">Port</th><th>Purpose</th></tr></thead><tbody><tr><td><code>8000</code> / <code>8443</code></td><td>Proxy: Hypertext Transfer Protocol (HTTP) and HTTP Secure (HTTPS)</td></tr><tr><td><code>8001</code> / <code>8444</code></td><td>Admin API (HTTP / HTTPS). Not exposed outside the cluster; port-forward <code>svc/kong-kong-admin</code> to reach it.</td></tr></tbody></table>

## Data Model

Kong stores no DIGIT business data. `setup.py` writes the gateway configuration (services, routes and plugins) through the Kong Admin API, and the `token-revocation` plugin keeps revoked tokens in Redis.

## Configuration

`setup.py` reads these environment variables:

<table><thead><tr><th width="212.8828125">Variable</th><th width="248.1875">Default</th><th>Meaning</th></tr></thead><tbody><tr><td><code>KONG_ADMIN_URL</code></td><td><code>http://localhost:8001</code></td><td>Kong Admin API</td></tr><tr><td><code>KONG_ROUTE_HOSTS</code></td><td>A placeholder host; <strong>always set it</strong></td><td>Comma-separated hostnames that the routes match, for example <code>my-digit.example.org</code></td></tr><tr><td><code>KONG_BUNDLE_MANIFESTS</code></td><td><code>src/bundles/dev-bundle.package.yaml</code></td><td><code>none</code> for per-service upstreams; one or more manifest paths for bundles</td></tr><tr><td><code>KONG_BUNDLE_NAMESPACE</code></td><td><code>egov</code></td><td>Namespace in the derived bundle upstream hosts</td></tr><tr><td><code>KONG_BUNDLE_UPSTREAM_&#x3C;NAME></code></td><td>Derived from the manifest</td><td>Per-bundle upstream override, for example <code>KONG_BUNDLE_UPSTREAM_IDENTITY_BUNDLE</code></td></tr><tr><td><code>KONG_REVOCATION_REDIS_HOST</code></td><td><code>redis.backbone.svc.cluster.local</code></td><td>Redis used by <code>token-revocation</code></td></tr><tr><td><code>KEYCLOAK_URL</code></td><td><code>http://keycloak.keycloak.svc.cluster.local:8080/keycloak</code></td><td>In-cluster Keycloak base URL for JWKS and UMA</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** `token-revocation` keeps entries for `ssoSessionMaxLifespan + accessTokenLifespan` (36000 + 14400 seconds). Account sets both lifespans on new realms from `SSO_SESSION_MAX_LIFESPAN` and `ACCESS_TOKEN_LIFESPAN`. If you raise either value, raise `revocation_ttl` too, or a client that keeps refreshing its token will outlive the revocation.
{% endhint %}

### Dependencies

<table><thead><tr><th width="172.25">Direction</th><th width="217.80078125">Component</th><th>Use</th></tr></thead><tbody><tr><td>Infrastructure</td><td>Keycloak</td><td>JWKS for <code>dynamic-jwt</code>; UMA decisions for <code>keycloak-rbac</code></td></tr><tr><td>Infrastructure</td><td>Redis</td><td>Token revocation denylist</td></tr><tr><td>Upstream</td><td>Every catalogue service or bundle</td><td>Routing targets</td></tr><tr><td>Upstream</td><td>Account</td><td>Creates the realm resources that <code>keycloak-rbac</code> evaluates</td></tr></tbody></table>

### Deployment Notes

*   The DIGIT-DevOps deploy phase (`06-deploy.sh`) waits for the Admin API and runs `setup.py` with the right manifest for the selected shape. It sets `KONG_ROUTE_HOSTS` to your domain **and** Kong's in-cluster proxy names, so that services which call back through Kong from inside the cluster keep working. Run the script yourself only to re-point Kong outside a deploy, and keep the same host list:

    ```bash
    kubectl port-forward -n egov svc/kong-kong-admin 18001:8001 &
    cd src/services/kong
    KONG_BUNDLE_MANIFESTS=../../bundles/domain-split.package.yaml \
      KONG_ADMIN_URL=http://localhost:18001 \
      KONG_ROUTE_HOSTS=my-digit.example.org,kong-kong-proxy.egov.svc.cluster.local,kong-kong-proxy.egov \
      python3 setup.py
    ```
* Kong service names equal manifest names, except `url-shortener`, which is `urlshortener` in Kong.
* Route and plugin changes made through the Admin API take effect without a Kong restart. `setup.py` only upserts its own routes, so routes you add yourself, such as whitelist routes, survive a re-run.

#### Whitelisting an API

To make one endpoint public, create a **dedicated route** with a more specific path, an explicit method and the same hosts as the `setup.py` routes, pointing at the same Kong service, and leave the authentication plugins off it. The normal service route stays protected. The example below whitelists `POST /otp/v3/generate`.

**1. Create the whitelist route**

```bash
curl -X PUT "$KONG_ADMIN_URL/routes/whitelist-post-otp-generate" \
  -H "Content-Type: application/json" \
  -d '{"name": "whitelist-post-otp-generate", "paths": ["/otp/v3/generate"], "methods": ["POST"],
       "hosts": ["my-digit.example.org", "kong-kong-proxy.egov.svc.cluster.local", "kong-kong-proxy.egov"],
       "strip_path": false, "protocols": ["http", "https"],
       "service": {"name": "otp"}}'
```

Do not attach `dynamic-jwt`, `keycloak-rbac` or `token-revocation` to this route.

**2. Add enrichment only if the upstream needs it**

Attach `header-enrichment`, and `metadata-enrichment` for canonical APIs, with the same configuration the protected routes use.

**3. Verify**

Call the endpoint without an `Authorization` header. It must not fail with `JWT.NoToken`, `RBAC.NoJWT` or `RBAC.AccessDenied`. Then check that other methods on the same path are still protected.

To remove a whitelist, delete the dedicated route.

## Related Pages

* [Security & Identity](../architecture/security-and-identity.md)
* [Deployment Shapes](../architecture/deployment-shapes.md)
* [Custom Bundling](../../deploy/setup-digit/custom-bundling.md)
* [Users, Roles & Access](../../deploy/configure-digit/users-roles-and-access.md)
* [Troubleshooting](../../deploy/setup-digit/troubleshooting.md)
* [Account](account.md)
