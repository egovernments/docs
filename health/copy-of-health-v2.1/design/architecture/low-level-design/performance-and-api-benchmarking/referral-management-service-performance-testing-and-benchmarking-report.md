# Referral Management Service -Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | Referral Management (referralmanagement), namespace "egov"                                                                   |
| Endpoints under test | POST /referralmanagement/v1/bulk/\_create                                                                                    |
| Container image      | egovio/referralmanagement:master-b912a1c                                                                                     |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Referral Management pod configuration

| **Component**                      | **Configuration**                                                                 |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                             |
| Namespace                          | egov                                                                              |
| Replicas                           | 1                                                                                 |
| Horizontal Pod Autoscaler          | Not configured                                                                    |
| CPU limit / request                | 300m / 50m                                                                        |
| Memory limit / request             | 768Mi / 512Mi                                                                     |
| JVM heap                           | -Xmx384m -Xms384m                                                                 |
| Tomcat max threads                 | 10                                                                                |
| Tomcat max connections             | 500                                                                               |
| DB pool (Hikari maximum-pool-size) | 2                                                                                 |
| DB pool initial size               | 1                                                                                 |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                          |
| Redis cache                        | redis.backbone:6379, TTL 60s                                                      |
| Server-side search cap             | SEARCH\_API\_LIMIT = 1000                                                         |
| Liveness / readiness probe         | GET /referralmanagement/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

Referral Management is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)** | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ----------------------- | -------- | ------- | ---------- | ------------ |
| boundary-service (egov) | 3        | 500m    | 1Gi        | -Xmx512m     |
| egov-idgen (egov)       | 4        | 500m    | 1Gi        | -Xmx1024m    |
| egov-location (egov)    | 0        | 200m    | 512Mi      | -Xmx192m     |
| egov-user (egov)        | 4        | 350m    | 768Mi      | -Xmx256m     |
| facility (egov)         | 3        | 300m    | 512Mi      | -Xmx256m     |
| individual (egov)       | 3        | 300m    | 512Mi      | -Xmx384m     |
| project (egov)          | 3        | 300m    | 1Gi        | -Xmx768m     |
| service-request (egov)  | 1        | 300m    | 512Mi      | -Xmx256m     |
| household (egov)        | 3        | 400m    | 768Mi      | -Xmx512m     |
| mdms-v2 (egov)          | 3        | 300m    | 2Gi        | -Xmx1536m    |
| product (egov)          | 1        | 300m    | 512Mi      | -Xmx384m     |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**                              | **Type**     | **Behaviour**                                                                                                                |
| ----------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| POST /referralmanagement/v1/bulk/\_create | Asynchronous | Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue. |

### 4. Test Data

| **Item**                       | **Value**                                                         |
| ------------------------------ | ----------------------------------------------------------------- |
| Tenant                         | demo                                                              |
| Bulk create payload            | 1 Referral per call: referrer id, FACILITY recipient, reason code |
| Bulk create distinct data rows | 4, recycled across all threads                                    |
| Bulk create response size      | 197 bytes per request                                             |
| Auth token                     | One pre-fetched token shared by every thread                      |
| Table size                     | 2,746 rows for this tenant                                        |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested**     |
| ------------ | --------------------------------- |
| Bulk create  | 10, 100, 500, 1,000, 1,250, 1,500 |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.8 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 0.74 s  | 0.78 s  | 0.78 s  | 0.78 s  | 0.00        | 12.8/s         |
| 100       | Clean      | 4.06 s  | 4.83 s  | 4.87 s  | 4.88 s  | 0.00        | 19.8/s         |
| 500       | Clean      | 11.2 s  | 14.2 s  | 14.5 s  | 14.6 s  | 0.00        | 34.0/s         |
| 1,000     | Clean      | 9.96 s  | 15.4 s  | 15.7 s  | 16.6 s  | 0.00        | 59.5/s         |
| 1,250     | Clean      | 11.4 s  | 17.3 s  | 18.5 s  | 18.9 s  | 0.00        | 65.4/s         |
| 1,500     | FAILED     | 9.47 s  | 13.2 s  | 13.8 s  | 14.3 s  | 64.87       | 36.0/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 11.3 s      | 625                    | 11.4 s      | 54.6/s                       |
| p90            | 17.3 s      | 1,125                  | 17.4 s      | 64.7/s                       |
| p95            | 18.5 s      | 1,188                  | 18.7 s      | 63.5/s                       |
| p99            | 18.9 s      | 1,238                  | 19.1 s      | 64.8/s                       |
| All requests   | 19.1 s      | 1,250                  | 19.1 s      | 65.4/s                       |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 1,250 concurrent, 0 failures out of 1,250 samples |
| First failing level              | 1,500 concurrent, 64.87% error                    |
| Peak throughput at a clean level | 65.4 req/s                                        |
| Fastest single request           | 0.25 s                                            |

#### 6.2 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**                       |
| ------------ | --------- | ----------- | ---------- | ----------------------------------------- |
| Bulk create  | 1,500     | 64.87       | 973        | 926 RemoteDisconnected, 47 IncompleteRead |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 0.78 s       | 12.8/s         |
| 100             | Pass                       | 4.87 s       | 19.8/s         |
| 500             | Pass                       | 14.5 s       | 34.0/s         |
| 1,000           | Pass                       | 15.7 s       | 59.5/s         |
| 1,250           | Pass — highest clean level | 18.5 s       | 65.4/s         |
| 1,500           | Fail — 64.87% error        | 13.8 s       | 36.0/s         |

### 8. Stress Test

| **Measure**                       | **Bulk create**  |
| --------------------------------- | ---------------- |
| Highest clean concurrency         | 1,250            |
| First failing level               | 1,500 — 64.87%   |
| p95 at highest clean level        | 18.5 s           |
| Throughput at highest clean level | 65.4/s           |
| Failure class                     | Connection-level |

These runs were executed between 09:35–12:34 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                              | **Value**                     |
| --------------------------------------- | ----------------------------- |
| Bulk create — highest clean concurrency | 1,250 (18.5s p95, 65.4 req/s) |
| Bulk create — first failing level       | 1,500 at 64.87% error         |
