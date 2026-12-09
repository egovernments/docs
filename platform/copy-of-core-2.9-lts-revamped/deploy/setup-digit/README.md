---
description: >-
  Install DIGIT 3.0 on a single-node k3s virtual machine, in the deployment
  shape of your choice, and optionally add the License & Permits reference
  implementation.
---

# Setup DIGIT

## Overview

This section takes you from an empty Ubuntu virtual machine (VM) to a running, seeded DIGIT 3.0 installation with Vault-backed personally identifiable information (PII) encryption. It is written for platform engineers and system integrators who install and operate DIGIT 3.0.

The installation is driven by a set of idempotent phase scripts in the DIGIT-DevOps repository ([`deploy-as-code/helm/charts/digit3`](https://github.com/egovernments/DIGIT-DevOps/tree/modulith/deploy-as-code/helm/charts/digit3)). Every installation path uses the same scripts and produces the same result; they differ only in how much of the process you drive yourself.

The scripts run on your **workstation** and reach the VM over Secure Shell (SSH). They install k3s on the VM, open an SSH tunnel to the Kubernetes application programming interface (API), generate and encrypt fresh secrets, deploy the backbone (PostgreSQL, Kafka, Redis, MinIO, cert-manager, ingress-nginx and Vault), deploy Keycloak and the DIGIT 3.0 services in one of three deployment shapes, program the API gateway (Kong) and seed a first tenant.

{% hint style="info" %}
**Note:** Every phase is idempotent. Re-running a phase that already completed converges to a no-op, so re-running after an interruption is always safe.
{% endhint %}

## Installation Options

<table><thead><tr><th width="175.66015625">Option</th><th width="287.25390625">What you run</th><th>Best for</th></tr></thead><tbody><tr><td><a href="quick-install.md"><strong>Quick Install</strong></a></td><td>One command, <code>install.sh</code>, which runs every phase in order and prompts for anything you do not pass as a flag.</td><td>First installations, demos, continuous integration (CI) pipelines.</td></tr><tr><td><a href="step-by-step-installation.md"><strong>Step-by-Step Installation</strong></a></td><td>The numbered phase scripts <code>01-cluster.sh</code> to <code>08-token.sh</code>, one at a time.</td><td>Learning what each phase does, inspecting the cluster between phases, recovering a single phase.</td></tr><tr><td><a href="custom-bundling.md"><strong>Custom Bundling</strong></a></td><td>The same scripts, with a manifest of your own (<code>&#x3C;name>.package.yaml</code>) in place of a stock shape name.</td><td>Grouping services into Java virtual machines (JVMs) that match your own scaling or release boundaries.</td></tr><tr><td><strong>License &#x26; Permits (LnP) overlay</strong></td><td><code>09-lnp.sh</code>, after any of the above. The overlay files are not part of the standard DIGIT 3.0 installation; they are on the <a href="https://github.com/egovernments/DIGIT-DevOps/tree/feat/modulith-lnp-overlay"><code>feat/modulith-lnp-overlay</code> branch of DIGIT-DevOps</a>. See Deploy License &#x26; Permits.</td><td>Adding the LnP reference implementation on top of an installed shape.</td></tr></tbody></table>

#### Choose Setup Option

| If you want to…                                      | Use                                              |
| ---------------------------------------------------- | ------------------------------------------------ |
| Get a working installation with the fewest decisions | Quick Install with `--shape single-container`    |
| Understand or audit each phase before moving on      | Step-by-Step Installation                        |
| Build images from your own digit3 source tree        | Build Images from Source, then either path above |
| Run a grouping other than the three stock shapes     | Custom Bundling                                  |
| Evaluate an end-to-end business service on DIGIT 3.0 | Any install path, then Deploy License & Permits  |

## Steps

#### 1. Prepare your workstation and VM

Install the workstation tools, provision an Ubuntu 22.04 VM, map a Domain Name System (DNS) name to it and clone the two repositories. See Prerequisites.

#### 2. Install DIGIT 3.0

Run Quick Install or follow the Step-by-Step Installation. Choose a deployment shape, or define your own with Custom Bundling.

#### 3. Verify the installation

Confirm that pods are healthy, mint an API token, call an API through Kong, back up the encryption key and enable Transport Layer Security (TLS). See Post-Installation Checks.

#### 4. Configure the platform

Onboard tenants and configure users, boundaries, master data, workflows and notifications. See Configure.

#### 5. Deploy License & Permits (optional)

Add the LnP reference implementation as an overlay on the installed shape. See Deploy License & Permits.

If anything fails along the way, start with Troubleshooting.

### In this section

<table><thead><tr><th width="234.33984375">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="pre-requisites.md">Pre-requisites</a></td><td>Workstation tools, VM sizing, network, SSH key, Docker Hub credentials and repositories.</td></tr><tr><td><a href="quick-install.md">Quick Install</a></td><td>Install DIGIT 3.0 with a single command.</td></tr><tr><td><a href="step-by-step-installation.md">Step-by-Step Installation</a></td><td>Run and verify each phase script yourself.</td></tr><tr><td><a href="custom-bundling.md">Custom Bundling</a></td><td>Deploy your own grouping of services into JVMs.</td></tr><tr><td>Deploy License &#x26; Permits</td><td>Add the LnP reference implementation as a Helm overlay.</td></tr><tr><td><a href="post-installation-checks.md">Post-Installation Checks</a></td><td>Verify, secure, back up and upgrade an installation.</td></tr><tr><td><a href="troubleshooting.md">Troubleshooting</a></td><td>Symptoms, causes and fixes, grouped by phase.</td></tr></tbody></table>
