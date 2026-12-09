---
description: >-
  Build DIGIT 3.0 bundle images from your own digit3 source tree and deploy them
  to a k3s VM without a registry.
---

# Build Images From Source

## Overview

This page builds DIGIT 3.0 images from your own digit3 checkout and deploys them. It is for developers who change platform code or who run a custom grouping whose images are not published.

The normal installation path uses **published images** (`egovio/<name>:modulith-<sha>`) built by the digit3 GitHub Actions pipeline, selected with a single tag (`DIGIT_TAG`). You need a local build only when you deploy code that has not been published.

## Pre-requisites

In addition to the installation prerequisites, the build workstation needs:

<table><thead><tr><th width="240.20703125">Tool</th><th width="281.9921875">Version</th><th>Why</th></tr></thead><tbody><tr><td>Java Development Kit (JDK)</td><td>25 (Temurin)</td><td>Compiles the services and bundles.</td></tr><tr><td>Maven</td><td>3.9 or later</td><td>Builds the modules.</td></tr><tr><td>Docker with <code>buildx</code></td><td>any current</td><td>Builds <code>linux/amd64</code> images, including on Apple silicon workstations.</td></tr><tr><td>digit3 checkout</td><td>The branch used by the standard DIGIT 3.0 installation, or your branch based on it</td><td>The source to build.</td></tr></tbody></table>

Platform libraries (`tracer`, `tenant-migration`) resolve from the project's Nexus repository, exactly as for the published images. A library change must therefore be deployed to Nexus before images that depend on it are built; a locally installed library (`mvn install`) shadows the Nexus snapshot while you work on it.

Phase 01 must have run, because `05-build.sh` loads images into the virtual machine (VM) using the connection settings in `scripts/.env`. Phases 02 to 04 must have run before you deploy the images with Phase 06.

## Use Cases

Choose the path that matches what you are doing:

<table><thead><tr><th width="171.91796875">Path</th><th width="318.9609375">Use when</th><th>Images go to</th></tr></thead><tbody><tr><td><code>05-build.sh</code></td><td>Iterating on code for a <strong>bundle</strong> shape (<code>single-container</code>, <code>domain-bundles</code>, or a custom manifest).</td><td>Built locally and loaded straight into the VM's container runtime.</td></tr><tr><td>Manual build plus <code>install.sh --local-images</code></td><td>Running the one-command installer with images you built yourself, typically for a custom grouping.</td><td>Built locally; the installer loads them into the node after phase 01.</td></tr><tr><td>Actions pipeline</td><td>Images should be shared or pulled like the stock images.</td><td>Docker Hub, as <code>egovio/&#x3C;bundle>:&#x3C;branch>-&#x3C;sha></code>. See Custom Bundling.</td></tr></tbody></table>

{% hint style="info" %}
**Warning:** The `per-service` shape has **no local build path**. Its 16 service images come from the Actions pipeline only. The local build scripts build bundle images.
{% endhint %}

{% hint style="info" %}
**Note:** The installation scripts do not push images to a registry. Locally built images are side-loaded into the single node's container runtime with `docker save | k3s ctr images import`, and the charts use `pullPolicy: IfNotPresent`, so no registry is involved. To use your own registry, publish through a pipeline of your own; that is outside the scope of these scripts.
{% endhint %}

## Steps

Follow one of the two paths below. Path A suits iterating on code for a bundle shape; path B runs the one-command installer with your own images.

#### Path A: build with `05-build.sh`

**1. Run the build**

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
./05-build.sh ~/Documents/digit3                                   # default manifest: dev-bundle.package.yaml
./05-build.sh ~/Documents/digit3 domain-split.package.yaml         # the four domain bundles
./05-build.sh ~/Documents/digit3 <yourshape>.package.yaml          # a custom manifest
```

The second argument is a manifest file name under `<digit3>/src/bundles/`.

The script:

1. regenerates the bundle modules from the manifest with `generate_bundle.py`, and stops unless the generator reports `no unresolved property conflicts`;
2. computes the tag `modulith-<short-sha>` from the digit3 checkout's `HEAD` commit;
3. for every bundle in the manifest, builds `egovio/<bundle>:<tag>` (build context: the repository root, using the generated `src/bundles/<bundle>/Dockerfile`) and `egovio/<bundle>-db:<tag>` (build context: `src/bundles/<bundle>/src/main/resources/db`), both for `linux/amd64`;
4. loads both images into the VM's container runtime;
5. records the tag in `scripts/.last-build-tag`.

**2. Deploy the built images**

Run phase 06 without a tag; it uses `scripts/.last-build-tag`:

```bash
./06-deploy.sh ~/Documents/digit3 single-container         # matches dev-bundle.package.yaml
./06-deploy.sh ~/Documents/digit3 domain-bundles           # matches domain-split.package.yaml
./06-deploy.sh ~/Documents/digit3 ~/Documents/digit3/src/bundles/<yourshape>.package.yaml
```

Pass the shape that matches the manifest you built. Then seed and verify as usual with `07-seed.sh`.

{% hint style="info" %}
**Warning:** The app image and its `-db` migration image must come **from the same source tree**. A migration image built from a different tree fails Flyway checksum validation against the history the bundle already applied. `05-build.sh` always builds both together.
{% endhint %}

The tag is derived from the commit, not from your working tree. If you rebuild uncommitted changes at the same commit, the tag is unchanged; because the charts use `pullPolicy: IfNotPresent`, restart the bundle deployment after loading so that the pod uses the newly imported image.

#### Path B: build manually and use `--local-images`

Use this path to drive the whole installation with `install.sh` from images you built yourself.

**1. Generate and build the images**

The tag is free-form; both images of a bundle must carry the same tag, and that tag is used for every bundle in the shape.

```bash
cd ~/Documents/digit3
python3 src/bundles/generate_bundle.py src/bundles/<manifest>.package.yaml   # must print "no unresolved property conflicts"

TAG=custom-$(git rev-parse --short HEAD)
for B in <bundle-1> <bundle-2>; do          # the bundle names in your manifest
  docker buildx build --platform linux/amd64 --load -t egovio/$B:$TAG \
    -f src/bundles/$B/Dockerfile .
  docker buildx build --platform linux/amd64 --load -t egovio/$B-db:$TAG \
    src/bundles/$B/src/main/resources/db
done
```

Name the images `egovio/<bundle>` and `egovio/<bundle>-db`; the installer looks them up under those names.

**2. Install with `--local-images`**

```bash
cd ~/Documents/DIGIT-DevOps/deploy-as-code/helm/charts/digit3/scripts
./install.sh --key <key> --domain <domain> --digit3 ~/Documents/digit3 \
  --shape <shape-or-manifest-path> --tag "$TAG" --local-images \
  --tenant "My Tenant" --email <admin-email>
```

With `--local-images`, the preflight checks your local Docker for every image and its `-db` pair instead of Docker Hub, and right after phase 01 the installer loads each one into the node's container runtime.

## Sample Configuration

Image tags configure which images a deployment uses:

| Source                          | Tag form                                         | Set by                                                                             |
| ------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| Actions pipeline (stock images) | `modulith-<sha>`                                 | The pipeline; you pass it with `--tag` or as the third argument of `06-deploy.sh`. |
| Actions pipeline (your bundle)  | `<branch>-<sha>`                                 | The pipeline.                                                                      |
| `05-build.sh`                   | `modulith-<short-sha>` of your checkout's `HEAD` | The script, recorded in `scripts/.last-build-tag`.                                 |
| Manual build                    | Any string, for example `custom-<short-sha>`     | You.                                                                               |

Every digit3 image in a deployment (bundles, their `-db` images, and any standalone services) is tagged from the single `DIGIT_TAG` value; tags are never set in the environment files. A service you left out of every bundle uses its published per-service images at that same tag, so a free-form local tag works only if every image the shape needs exists under it.

### Build and test a bundle with Maven

To compile and test a bundle before building images, install the member services' plain Java archives (JARs), then build the bundle module:

```bash
cd ~/Documents/digit3
for s in <member-services>; do (cd src/services/$s && mvn install -DskipTests); done

python3 src/bundles/generate_bundle.py src/bundles/dev-bundle.package.yaml
cd src/bundles/dev-bundle
mvn clean test           # boots all members in one context; needs a local PostgreSQL
mvn package -DskipTests
```

`template-config` lives under `src/utilities/template-config` rather than `src/services/`.

Running a bundle locally needs PostgreSQL on `localhost:5432` (database `postgres`), Redis, Keycloak with `--features=admin-fine-grained-authz`, and Kafka (without a broker, migrate tenants with `POST /internal/migrate`). The full local recipe is in [`src/bundles/README.md`](https://github.com/digitnxt/digit3/blob/modulith/src/bundles/README.md).

{% hint style="info" %}
**Note:** Each service's Maven build publishes two JARs: a plain JAR (used as a dependency by bundles) and an `-exec` fat JAR (used by the standalone service). The generated bundle module depends on the plain JARs.
{% endhint %}

## Related Pages

* [Custom Bundling: define your own grouping.](../setup-digit/custom-bundling.md)
* [Deployment Shapes: how bundles are generated and routed.](../../design/architecture/deployment-shapes.md)
* [Develop a Service on DIGIT: build a new service against the platform.](build-a-service-on-digit.md)
