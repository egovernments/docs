# Auth Proxy Setup and Configuration for Kibana

## Overview

This Node.js service acts as a reverse proxy for Kibana, enforcing authentication and access control based on specific rules. It validates requests using DIGIT’s authentication API.The service utilizes express, express-http-proxy, and axios for proxying and API interaction.<br>

## Setup & Configuration

The service relies on environment variables defined in envVariables for key configuration. These variables include:

These configurations can be overridden by environment variables, and they include:

* SERVER\_PORT: The port on which the Node.js service will run.
* EGOV\_USER\_HOST and EGOV\_USER\_SEARCH: The host and path for the external authentication API.
* KIBANA\_HOST and KIBANA\_BASE\_PATH: The Kibana server URL and base path.
* KIBANA\_ACCEPTED\_CONTEXT\_UI\_PATHS: List of valid context paths for referer validation.
* KIBANA\_ACCEPTED\_DOMAIN\_NAME: Domain name allowed for Kibana access.
* KIBANA\_EXCLUDE\_URL\_PATTERNS: URL patterns excluded from authentication.

## Deployment Configuration

[Helm Charts](https://github.com/egovernments/DIGIT-DevOps/tree/unified-env/deploy-as-code/helm/charts/health-services/auth-proxy)

## Build Details

Auth-Proxy : auth-proxy-urlencoded-fix-aad9a5959c-23

