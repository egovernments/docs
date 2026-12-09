---
description: Configure Google Maps in CMS
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/configure/google-maps
---

# Google Maps

## Overview

The end user can select the complaint location using Google Maps integrated within the system.\
We can enable Google Maps geo-location, which captures the exact coordinates of the selected location and helps accurately identify the place on the map.

## Steps

Below are the steps to configure Google Maps.

{% stepper %}
{% step %}
### Configure Google API keys

Configure the Google API keys in -

* The Secrets file (env-secrets.yaml)
* The globalConfigsPGR.js file (referenced in env.yaml)

Ensure these files are updated correctly as part of the deployment process.

#### API Key Requirement

A valid Google API Key is required to enable this functionality.\
This is a paid service, and the client must purchase the necessary APIs listed below.

[ Get Google Maps API Key](https://developers.google.com/maps/documentation/javascript/get-api-key)

{% hint style="info" %}
**Billing Note:** The first $200 of usage per month is currently free under Google’s pricing policy. Charges may apply beyond this limit. Please refer to the official Google Cloud pricing documentation for the most up-to-date information, as billing terms are subject to change over time.
{% endhint %}
{% endstep %}

{% step %}
### Enable APIs

**Required APIs**

Enable the following APIs:

1. Maps JavaScript API (Web Client)\
   Enables rendering of maps and location interaction in the browser.
2. Geolocation API\
   Returns the location and accuracy radius of a device using Wi-Fi or cell towers.
3. Places API for Web (Web Server)\
   Converts a phone number, address, or name into a place, and returns details like name and address.
{% endstep %}
{% endstepper %}
