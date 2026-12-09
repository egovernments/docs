---
description: Checklist for setting up the DIGIT production environment
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/data-setup-guide/productionize-digit
---

# Setup For Production Environment

## Overview

The page here provides the checklist for setting up the production environment on DIGIT.

## Checklist

* [x] Deploy Observability Stack
  * [Monitoring - Prometheus, Grafana](../operations-guide/monitoring.md)
  * Logging - ES, Kibana
  * Log Rotation (configurable, default is 7 days) - ES-curator
    * ES default
  * Tracing - Jaeger (Application properties - Tracing to be enabled)
* [x] [Autoscaling/Scaling](../operations-guide/scaling.md)
* [x] [Backup](../operations-guide/backup-and-recovery.md)
  * Log backup (7 days)
  * ES Data (S3)
* [x] Troubleshooting
  * Kafka - Lag, Topics are not being consumed
  * ES - Indexes are mismatching, status red, misconfiguration
  * DB Connection outage
  * DB-as-a-pod (Disk issue)
