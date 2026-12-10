# Stock Service - Performance Testing & Benchmarking Report

##

### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | Stock (stock), namespace "egov"                                                                                              |
| Endpoints under test | <p>POST /stock/v1/bulk/_create<br>POST /stock/v1/_search</p>                                                                 |
| Container image      | egovio/stock:master-b912a1c                                                                                                  |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Stock pod configuration

| **Component**                      | **Configuration**                                                    |
| ---------------------------------- | -------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                |
| Namespace                          | egov                                                                 |
| Replicas                           | 1                                                                    |
| Horizontal Pod Autoscaler          | Not configured                                                       |
| CPU limit / request                | 300m / 50m                                                           |
| Memory limit / request             | 512Mi / 256Mi                                                        |
| JVM heap                           | -Xmx384m -Xms256m                                                    |
| Tomcat max threads                 | 10                                                                   |
| Tomcat max connections             | 500                                                                  |
| DB pool (Hikari maximum-pool-size) | 2                                                                    |
| DB pool initial size               | 1                                                                    |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                             |
| Redis cache                        | redis.backbone:6379, TTL 60s                                         |
| Server-side search cap             | SEARCH\_API\_LIMIT = 1000                                            |
| Liveness / readiness probe         | GET /stock/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

Stock is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)** | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ----------------------- | -------- | ------- | ---------- | ------------ |
| boundary-service (egov) | 3        | 500m    | 1Gi        | -Xmx512m     |
| egov-idgen (egov)       | 4        | 500m    | 1Gi        | -Xmx1024m    |
| egov-user (egov)        | 4        | 350m    | 768Mi      | -Xmx256m     |
| facility (egov)         | 3        | 300m    | 512Mi      | -Xmx256m     |
| project (egov)          | 3        | 300m    | 1Gi        | -Xmx768m     |
| mdms-v2 (egov)          | 3        | 300m    | 2Gi        | -Xmx1536m    |
| product (egov)          | 1        | 300m    | 512Mi      | -Xmx384m     |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**                 | **Type**     | **Behaviour**                                                                                                                |
| ---------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| POST /stock/v1/bulk/\_create | Asynchronous | Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue. |
| POST /stock/v1/\_search      | Synchronous  | Response returns inline. Figures measure full request cost.                                                                  |

### 4. Test Data

| **Item**                       | **Value**                                                                                                                                 |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Tenant                         | demo                                                                                                                                      |
| Quantities used                | 5, 10, 25                                                                                                                                 |
| Bulk create payload            | 1 Stock item per call: referenceIdType PROJECT, transactionType DISPATCHED, transactionReason RECEIVED, senderType and receiverType STAFF |
| Bulk create distinct data rows | 4, recycled across all threads                                                                                                            |
| Search payload                 | Body filter {"Stock":{"referenceId":"\<projectId>"\}}                                                                                     |
| Search distinct data rows      | 1, recycled across all threads                                                                                                            |
| Bulk create response size      | 184 bytes per request                                                                                                                     |
| Search response size           | 46,044 bytes per request                                                                                                                  |
| Auth token                     | One pre-fetched token shared by every thread                                                                                              |
| Dataset the search ran against | 20,394 rows matched the search filter                                                                                                     |
| Table size                     | 20,447 rows for this tenant                                                                                                               |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested**            |
| ------------ | ---------------------------------------- |
| Bulk create  | 10, 100, 500, 1,500, 2,250, 2,600, 3,000 |
| Search       | 10, 100, 300, 400, 500                   |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 1.7 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 0.52 s  | 0.52 s  | 0.52 s  | 0.52 s  | 0.00        | 19.1/s         |
| 100       | Clean      | 1.95 s  | 2.12 s  | 2.21 s  | 2.21 s  | 0.00        | 44.9/s         |
| 500       | Clean      | 5.65 s  | 7.12 s  | 7.52 s  | 7.60 s  | 0.00        | 65.7/s         |
| 1,500     | Clean      | 9.59 s  | 16.7 s  | 17.4 s  | 17.8 s  | 0.00        | 81.1/s         |
| 2,250     | Clean      | 8.38 s  | 14.3 s  | 14.5 s  | 16.5 s  | 0.00        | 99.7/s         |
| 2,600     | Clean      | 8.59 s  | 13.8 s  | 14.2 s  | 18.1 s  | 0.00        | 140.5/s        |
| 3,000     | FAILED     | 6.85 s  | 10.9 s  | 11.4 s  | 12.0 s  | 69.87       | 69.9/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 8.59 s      | 1,300                  | 8.9 s       | 145.5/s                      |
| p90            | 13.8 s      | 2,340                  | 14.2 s      | 164.7/s                      |
| p95            | 14.2 s      | 2,470                  | 14.4 s      | 171.2/s                      |
| p99            | 18.1 s      | 2,574                  | 18.3 s      | 140.3/s                      |
| All requests   | 18.3 s      | 2,600                  | 18.5 s      | 140.5/s                      |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 2,600 concurrent, 0 failures out of 2,600 samples |
| First failing level              | 3,000 concurrent, 69.87% error                    |
| Peak throughput at a clean level | 140.5 req/s                                       |
| Fastest single request           | 0.26 s                                            |

#### 6.2 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 0.95 s  | 1.03 s  | 1.04 s  | 1.06 s  | 0.00        | 9.4/s          |
| 100       | Clean      | 6.99 s  | 9.84 s  | 10.1 s  | 10.3 s  | 0.00        | 9.7/s          |
| 300       | Clean      | 13.2 s  | 20.2 s  | 20.6 s  | 20.7 s  | 0.00        | 14.3/s         |
| 400       | Clean      | 16.5 s  | 26.9 s  | 28.5 s  | 28.6 s  | 0.00        | 14.0/s         |
| 500       | FAILED     | 22.0 s  | 35.7 s  | 36.6 s  | 36.9 s  | 1.20        | 13.2/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 16.5 s      | 200                    | 16.5 s      | 12.1/s                       |
| p90            | 26.9 s      | 360                    | 26.9 s      | 13.4/s                       |
| p95            | 28.5 s      | 380                    | 28.5 s      | 13.3/s                       |
| p99            | 28.6 s      | 396                    | 28.6 s      | 13.8/s                       |
| All requests   | 28.6 s      | 400                    | 28.6 s      | 14.0/s                       |

| **Measure**                      | **Value**                                     |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 400 concurrent, 0 failures out of 400 samples |
| First failing level              | 500 concurrent, 1.20% error                   |
| Peak throughput at a clean level | 14.3 req/s                                    |
| Fastest single request           | 0.11 s                                        |

#### 6.3 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**                         |
| ------------ | --------- | ----------- | ---------- | ------------------------------------------- |
| Bulk create  | 3,000     | 69.87       | 2,096      | 2,015 RemoteDisconnected, 81 IncompleteRead |
| Search       | 500       | 1.20        | 6          | 6 HTTP 400                                  |

Error returned by the service on failure:

| **Endpoint** | **Code**                | **Message**               |
| ------------ | ----------------------- | ------------------------- |
| Search       | QUERY\_EXECUTION\_ERROR | Database operation failed |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 0.52 s       | 19.1/s         |
| 100             | Pass                       | 2.21 s       | 44.9/s         |
| 500             | Pass                       | 7.52 s       | 65.7/s         |
| 1,500           | Pass                       | 17.4 s       | 81.1/s         |
| 2,250           | Pass                       | 14.5 s       | 99.7/s         |
| 2,600           | Pass — highest clean level | 14.2 s       | 140.5/s        |
| 3,000           | Fail — 69.87% error        | 11.4 s       | 69.9/s         |

#### 7.2 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 1.04 s       | 9.4/s          |
| 100             | Pass                       | 10.1 s       | 9.7/s          |
| 300             | Pass                       | 20.6 s       | 14.3/s         |
| 400             | Pass — highest clean level | 28.5 s       | 14.0/s         |
| 500             | Fail — 1.20% error         | 36.6 s       | 13.2/s         |

### 8. Stress Test

| **Measure**                       | **Bulk create**  | **Search**  |
| --------------------------------- | ---------------- | ----------- |
| Highest clean concurrency         | 2,600            | 400         |
| First failing level               | 3,000 — 69.87%   | 500 — 1.20% |
| p95 at highest clean level        | 14.2 s           | 28.5 s      |
| Throughput at highest clean level | 140.5/s          | 14.0/s      |
| Failure class                     | Connection-level | HTTP 400    |

These runs were executed between 09:03–12:24 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                              | **Value**                      |
| --------------------------------------- | ------------------------------ |
| Bulk create — highest clean concurrency | 2,600 (14.2s p95, 140.5 req/s) |
| Bulk create — first failing level       | 3,000 at 69.87% error          |
| Search — highest clean concurrency      | 400 (28.5s p95, 14.0 req/s)    |
| Search — first failing level            | 500 at 1.20% error             |
