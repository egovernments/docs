---
description: >-
  Deploy your own grouping of DIGIT 3.0 services into JVMs by writing a bundle
  manifest and passing it to the standard installation scripts.
---

# Custom Bundling

## Overview

This page shows how to deploy a grouping of services other than the three stock shapes. It is for platform engineers who want bundles that match their own scaling or release boundaries.

The three stock shapes (`single-container`, `domain-bundles`, `per-service`) are three points on a spectrum. **Any partition of the 16-service catalogue is valid.** Which services share a Java virtual machine (JVM) is declared in one manifest per shape (`src/bundles/<name>.package.yaml` in the digit3 repository), and every layer is derived from it: the bundle Java archives (JARs), their Docker images, the Helm charts, and Kong's routing. See Deployment Shapes for the concepts.

A custom grouping deploys through the **same scripts** as the stock shapes: pass the manifest path wherever a stock shape name would go.

#### What stays the same, what changes

<table><thead><tr><th width="159.5546875">Phase</th><th width="261.1875">Stock shapes</th><th>Custom bundling</th></tr></thead><tbody><tr><td>01 Cluster</td><td><code>01-cluster.sh</code></td><td>Same</td></tr><tr><td>02 Secrets</td><td><code>02-secrets.sh</code></td><td>Same</td></tr><tr><td>03 Backbone</td><td><code>03-backbone.sh</code></td><td>Same</td></tr><tr><td>04 Vault</td><td><code>04-vault.sh</code></td><td>Same</td></tr><tr><td>Images</td><td>Published; checked by the <code>install.sh</code> preflight</td><td><strong>You build them</strong>, locally or through the Actions pipeline</td></tr><tr><td>06 Deploy</td><td><code>--shape &#x3C;name></code></td><td>Same script, <code>--shape &#x3C;path>/&#x3C;name>.package.yaml</code>; everything shape-specific is generated</td></tr><tr><td>07 Seed</td><td><code>07-seed.sh</code></td><td>Same script; phase 06 records which Service owns each seeded endpoint</td></tr></tbody></table>

Paths on this page are relative to `DIGIT-DevOps/deploy-as-code/helm/` unless they start with `<digit3>`. The `environments/` directory sits there; the helmfiles and scripts are in `charts/digit3/`.

## Pre-requisites

* Phases 01 to 04 run exactly as for the stock shapes. Complete the Prerequisites first.
* A digit3 checkout, and `python3` to run the bundle generator.
* Docker with `buildx`, if you build the images on your workstation.

## Use Cases

* Group services into bundles that match your own scaling or release boundaries.
* Move a service from one bundle to another.
* Peel a service out of a bundle to run it standalone, or re-absorb it later. See Changing a grouping later.

## Steps

#### 1. Define your grouping in a manifest

In your digit3 checkout, copy an existing manifest in `src/bundles/`. Start from `domain-split.package.yaml` (the manifest for the `domain-bundles` shape) for a multi-bundle grouping. **Name the file after your shape** (`<yourshape>.package.yaml`): the generated helmfile, bundle values, service-host map and overlay all take their names from it.

A manifest has three sections:

<table><thead><tr><th width="167.73046875">Section</th><th width="350.6640625">Purpose</th><th>What you change</th></tr></thead><tbody><tr><td><code>services:</code></td><td>The catalogue: facts about each service, declared once (<code>module</code>, <code>packageRoot</code>, and rare deviations).</td><td>Nothing. Keep it identical to the sibling manifests; the generator warns when they drift.</td></tr><tr><td><code>bundleDefaults:</code></td><td>Properties every bundle in the manifest gets: datasource and pool, Kafka, Redis, the tenant-migration switch, observability posture, and the skip list.</td><td>Copy it verbatim. Do not repeat its values under a bundle's <code>overrides:</code>.</td></tr><tr><td><code>bundles:</code></td><td>The compositions. Each entry is one JVM.</td><td>Edit this list.</td></tr></tbody></table>

Each entry in `bundles:` declares every field; see the Sample Configuration for a complete entry.

Rules the generator enforces, or that you must respect:

* **A service is in at most one bundle.** The generator exits if two bundles include the same service. A service in **no** bundle is allowed: it runs standalone from its per-service chart.
* **Intra-bundle calls** stay on loopback (`http://localhost:${SERVER_PORT}`). **Cross-bundle calls** must be environment-parameterised in `overrides:` so that they resolve to the callee's Service by default. Copy the `${<OTHER>_BUNDLE_HOST:http://<other-bundle>.egov.svc.cluster.local:8080}` pattern from `domain-split.package.yaml`.
* **Keep `boundary` last** in whichever bundle includes it. Its PostGIS migration fails fast on a database without the extension, and `include:` order is the tenant-migration order.
* `notify` is excluded from bundling by design. It is not in the manifests' service catalogue, and the stock shapes do not deploy it.

#### 2. Generate and check the report

```bash
cd <digit3>
python3 src/bundles/generate_bundle.py src/bundles/<yourshape>.package.yaml
```

The output must include `no unresolved property conflicts`. A "catalogue services in NO bundle" note lists the services that will run standalone. Generation is deterministic: running it twice changes nothing the second time.

If the generator reports an unresolved property conflict, add an `overrides:` entry for that property in the affected bundle and regenerate. Do not ignore the warning; at runtime the last import wins silently.

#### 3. Get the images

Each bundle needs an **app image** and a **database migration image** (`<bundle>-db`), and both must be built **from the same digit3 tree**. A migration image from a different tree fails Flyway checksum validation.

One tag pins everything: the deploy's `--tag` (`DIGIT_TAG`) is used for every bundle image and its `-db` image, and for the per-service images of any service you left standalone. Publish your bundle images at that same tag.

**Already published**

If someone already built this exact manifest at your tag, there is nothing to build. Check with registry look-ups (run `docker login` first):

```bash
for I in core-bundle other-bundle; do        # your bundle names
  for T in $I $I-db; do docker manifest inspect egovio/$T:<tag> >/dev/null 2>&1 \
    && echo "ok $T" || echo "MISSING $T"; done
done
```

**Actions pipeline**

This is how the stock bundles are built. In digit3:

1. Register the image pair in `build/build-config.yml`: the app image from `src/bundles/<bundle>` and the `-db` image from `src/bundles/<bundle>/src/main/resources/db`.
2. Add the bundle name to the `service` drop-down in `.github/workflows/build.yaml`.
3. Push and run the workflow for each bundle.

The images appear on Docker Hub as `egovio/<bundle>:<branch>-<sha>` and `egovio/<bundle>-db:<branch>-<sha>`, and the virtual machine (VM) pulls them like any other image.

**Build locally**

Build both images for `linux/amd64` with the repository root as the build context:

```bash
TAG=custom-$(git -C <digit3> rev-parse --short HEAD)
for B in core-bundle other-bundle; do        # your bundle names
  docker buildx build --platform linux/amd64 --load -t egovio/$B:$TAG \
    -f <digit3>/src/bundles/$B/Dockerfile <digit3>
  docker buildx build --platform linux/amd64 --load -t egovio/$B-db:$TAG \
    <digit3>/src/bundles/$B/src/main/resources/db
done
```

Then pass `--local-images` to `install.sh`. The preflight checks your local Docker instead of Docker Hub, and the images are loaded into the node right after phase 01. See Build Images from Source.

Standalone services use the published per-service images and are never built here.

#### 4. Deploy

One command runs the whole installation once the images exist:

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
./install.sh --key <key> --domain <domain> --digit3 <digit3> \
  --shape <digit3>/src/bundles/<yourshape>.package.yaml --tag <tag> \
  --tenant "My Tenant" --email <admin-email>
# add --local-images if you built the images on this workstation
```

Or phase by phase:

```bash
./01-cluster.sh <key> <domain> [vm-user]
./02-secrets.sh
./03-backbone.sh
./04-vault.sh
./06-deploy.sh <digit3> <digit3>/src/bundles/<yourshape>.package.yaml <tag>
./07-seed.sh "My Tenant" <admin-email> --verify
```

On the phase-by-phase path with locally built images, load them into the node yourself (or use `05-build.sh`, which does it for you); see Build Images from Source.

#### 5. Seed and verify

Nothing extra is needed. `07-seed.sh` reads `scripts/.last-owners`, written by phase 06 from your manifest, to find the Service that owns the Account, ID Generation, Individual, Notification and one-time password (OTP) endpoints. You can still override this with `ACCOUNT_SVC=... IDGEN_SVC=... INDIVIDUAL_SVC=... NOTIFICATION_SVC=... OTP_SVC=...` in the environment.

```bash
./07-seed.sh "My Tenant" <admin-email> --verify
./08-token.sh MYTENANT <admin-email> '<one-time-password>'
```

#### 6. Commit the generated files

Commit the manifest in digit3, and in DIGIT-DevOps commit `environments/generated/<yourshape>-*`, the helmfile, `charts/bundles/<bundle>/` and the overlay, so that the next deployment and code review see the same thing.

## Sample Configuration

A bundle entry in a manifest's `bundles:` section. Each entry declares every field:

```yaml
bundles:
  - name: core-bundle              # becomes the Kubernetes release and Service name
    groupId: org.digit.bundles
    artifactId: core-bundle
    version: 1.0.0-SNAPSHOT
    bootVersion: 4.0.7
    javaVersion: 25
    mainPackage: org.digit.bundles.core
    mainClass: CoreBundleApplication
    port: 8080                     # namespace-scoped in Kubernetes; keep 8080
    outputDir: core-bundle
    include:                       # the services in THIS JVM; order = tenant-migration order
      - idgen
      - individual
      - account
      - otp
    overrides:                     # only what this bundle's membership determines
      # one entry per intra-bundle call (loopback) and per cross-bundle call,
      # parameterised so it defaults to the callee bundle's cluster DNS name
  # ...more bundles
```

### What phase 06 generates

`06-deploy.sh` (and `install.sh`, which calls it) runs the chart generator `bundler/generate_bundle_chart.py` on your manifest. One run writes:

<table><thead><tr><th width="259.8359375">Output</th><th>What it is</th></tr></thead><tbody><tr><td><code>charts/bundles/&#x3C;bundle>/</code></td><td>One Helm chart per bundle, merged from the member services' charts.</td></tr><tr><td><code>charts/digit3/&#x3C;yourshape>-helmfile.yaml</code></td><td>The shape's releases: <code>cluster-configs</code>, <code>keycloak</code>, one release per bundle, and <code>gateway-kong</code>.</td></tr><tr><td><code>environments/generated/&#x3C;yourshape>-bundles.yaml.gotmpl</code></td><td>Each bundle's values, built from <code>environments/bundle-defaults.yaml</code>, with the domain and image tag filled in at deploy time.</td></tr><tr><td><code>environments/generated/&#x3C;yourshape>-service-hosts.yaml</code></td><td>The <code>egov-service-host</code> map: every bundled service points at its bundle; a service in no bundle keeps its per-service name.</td></tr><tr><td><code>environments/azure-k3s-&#x3C;yourshape>.yaml</code></td><td>Written only if absent, holding just the domain. Put only real environment choices here.</td></tr></tbody></table>

Kong is then programmed from the same manifest, and phase 06 records the shape and the owning Services in `scripts/.last-shape` and `scripts/.last-owners`.

#### How bundle values are composed

`environments/bundle-defaults.yaml` holds the settings for every bundle of every shape:

<table><thead><tr><th width="144.6953125">Key</th><th width="198.9453125">Applies to</th><th>Example contents</th></tr></thead><tbody><tr><td><code>common</code></td><td>Every bundle</td><td>Image repository and tag, <code>TENANT_MIGRATION_ENABLED</code>, Keycloak public uniform resource locator (URL), the combined migration init container.</td></tr><tr><td><code>byMember.&#x3C;service></code></td><td>Every bundle that includes that service</td><td><code>filestore</code>: MinIO-backed Simple Storage Service (S3) settings. <code>individual</code>: <code>VAULT_ENABLED</code>. <code>account</code>: realm client redirect URLs from the domain.</td></tr></tbody></table>

To change what every bundle gets (a new environment variable, a different MinIO endpoint, Vault off), edit `bundle-defaults.yaml` once; it applies on the next deployment. Do not restate bundle blocks or the service-host map in the shape overlay; the generated files are layered last and win.

#### Inside the bundle chart

The chart generator renders each member service's existing chart with `helm template`, harvests the effective container environment and migration init-container configuration, and merges them under a policy file (`bundler/merge-rules.yaml`):

* variables that would conflict with the bundle's own property chain (per-service `SERVER_PORT`, `JAVA_OPTS`, datasource and pool settings) are **dropped**, with the reason recorded;
* variables that point a bundled service at another member of the same bundle are dropped, because the bundle already routes those calls over loopback;
* identical values merge; differing values are resolved by a `resolve:` rule or reported as an **unresolved conflict** (the first value in manifest order is used, and the conflict is reported).

The resulting chart's environment is a map, so an environment file can override a single variable. Read the generator's report on every run. Never hand-edit anything under `charts/bundles/<bundle>/`; it is regenerated on every phase 06.

### Services left out of every bundle

A service in **no** bundle is not deployed by the generated helmfile, which contains bundles only and is rewritten on every phase 06 run. Deploy it from the per-service helmfile instead; a later shape sync leaves it in place:

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3
DIGIT_TAG=<tag> ./deploy.sh -f per-service-helmfile.yaml -l name=<service> sync
```

A standalone service must consume tenant events itself, so its chart values need `TENANT_MIGRATION_ENABLED: "true"` and a data source pointing to the same default `postgres` database.

### Changing a grouping later

<table><thead><tr><th width="204.546875">Change</th><th>Procedure</th></tr></thead><tbody><tr><td><strong>Regroup</strong> (move a service between bundles)</td><td>Edit the <code>include:</code> lists, regenerate the digit3 modules, rebuild the affected images, and re-run <code>06-deploy.sh</code> with the manifest. Charts, helmfile, bundle values, service-host map and Kong all follow.</td></tr><tr><td><strong>Peel out</strong> a service to run standalone</td><td>Remove it from <code>include:</code>; if co-bundled callers reached it over loopback, declare those hosts environment-overridable in <code>overrides:</code>; regenerate. Build the standalone service's app <strong>and</strong> migration image from the same source tree. Re-run phase 06, then deploy the standalone release as above. <strong>Sync the bundle before the standalone service</strong> (the ingress admission webhook rejects a duplicate path while the old bundle Ingress still owns it), and rollout-restart consumers of changed <code>egov-service-host</code> keys.</td></tr><tr><td><strong>Re-absorb</strong> a standalone service</td><td>Reverse the peel-out: add it back to <code>include:</code>, regenerate, uninstall the standalone release, re-run phase 06.</td></tr></tbody></table>

{% hint style="info" %}
**Note:** Every shape, stock or custom uses the same default `postgres` database, with tenants separated by schema. Switching groupings does not migrate or copy data; existing data stays in place.
{% endhint %}

If something fails, [see Troubleshooting](troubleshooting.md).
