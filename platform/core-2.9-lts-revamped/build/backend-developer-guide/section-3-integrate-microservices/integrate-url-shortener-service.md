---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/backend-developer-guide/section-3-integrate-microservices/integrate-url-shortener-service
---

# Integrate URL Shortener Service

## Overview

This page runs through the steps involved in integrating the URL shortening service.

## Steps

Utility code to talk to the URL shortener resides here:

```
/utils/UrlShortenerUtil.java
```

Add the following properties in application.properties for integration -

```
#url shortner
egov.url.shortner.host=https://dev.digit.org
egov.url.shortner.endpoint=/egov-url-shortening/shortener
```
