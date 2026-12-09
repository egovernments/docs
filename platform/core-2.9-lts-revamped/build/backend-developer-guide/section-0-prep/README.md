---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/backend-developer-guide/section-0-prep
---

# Section 0: System Setup

Set up everything you need before writing code.

Ensure the following is done:

* confirm prerequisites and access
* review required design inputs
* set up your local dev environment + connect to a shared sandbox (if used)

### Exit criteria

You’re ready to start Section 1 when:

* You can build and run a Spring Boot service locally
* Your local Kafka + PostgreSQL is running (or you know your team’s alternative)
* You can access the shared environment (Kubernetes) if your team uses one

### Do these in order

{% stepper %}
{% step %}
### 1) Development prerequisites

Install core tools and confirm you have the required repo + environment access.

{% content-ref url="development-pre-requisites.md" %}
[development-pre-requisites.md](development-pre-requisites.md)
{% endcontent-ref %}
{% endstep %}

{% step %}
### 2) Design inputs

Collect the design artefacts you need before implementation.

{% content-ref url="design-inputs/" %}
[design-inputs](design-inputs/)
{% endcontent-ref %}
{% endstep %}

{% step %}
### 3) Development environment setup

Set up your machine (JDK/IDE/Postman/etc), run Kafka + PostgreSQL locally, and configure `kubectl` access to your sandbox (if applicable).

{% content-ref url="development-environment-setup.md" %}
[development-environment-setup.md](development-environment-setup.md)
{% endcontent-ref %}
{% endstep %}
{% endstepper %}

{% hint style="info" %}
If you don’t use a shared Kubernetes environment, you can skip the `kubectl` parts.
{% endhint %}
