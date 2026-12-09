# Household Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | Household (household), namespace "egov"                                                                                      |
| Endpoints under test | <p>POST /household/v1/bulk/_create<br>POST /household/v1/_search</p>                                                         |
| Container image      | egovio/household:master-b912a1c                                                                                              |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Household pod configuration

| **Component**                      | **Configuration**                                                          |
| ---------------------------------- | -------------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                      |
| Namespace                          | egov                                                                       |
| Replicas                           | 3                                                                          |
| Horizontal Pod Autoscaler          | Configured: household-hpa, 1–3 replicas, CPU target 70%, memory target 80% |
| CPU limit / request                | 400m / 50m                                                                 |
| Memory limit / request             | 768Mi / 384Mi                                                              |
| JVM heap                           | -Xmx512m -Xms256m                                                          |
| Tomcat max threads                 | 10                                                                         |
| Tomcat max connections             | 500                                                                        |
| DB pool (Hikari maximum-pool-size) | 2                                                                          |
| DB pool initial size               | 1                                                                          |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                   |
| Redis cache                        | redis.backbone:6379, TTL 60s                                               |
| Liveness / readiness probe         | GET /household/health — failureThreshold 5, period 60s / 30s, timeout 3s   |

#### 2.2 Dependent service configurations

Household is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)** | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ----------------------- | -------- | ------- | ---------- | ------------ |
| boundary-service (egov) | 3        | 500m    | 1Gi        | -Xmx512m     |
| egov-idgen (egov)       | 4        | 500m    | 1Gi        | -Xmx1024m    |
| individual (egov)       | 3        | 300m    | 512Mi      | -Xmx384m     |
| mdms-v2 (egov)          | 3        | 300m    | 2Gi        | -Xmx1536m    |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**                     | **Type**     | **Behaviour**                                                                                                                |
| -------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| POST /household/v1/bulk/\_create | Asynchronous | Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue. |
| POST /household/v1/\_search      | Synchronous  | Response returns inline. Figures measure full request cost.                                                                  |

### 4. Test Data

| **Item**                       | **Value**                                                                 |
| ------------------------------ | ------------------------------------------------------------------------- |
| Tenant                         | demo                                                                      |
| Bulk create payload            | 1 Household per call: member count, household type, address locality code |
| Bulk create distinct data rows | 4, recycled across all threads                                            |
| Search payload                 | Body filter {"Household":{"boundaryCode":"\<code>"\}}                     |
| Search distinct data rows      | 2, recycled across all threads                                            |
| Bulk create response size      | 188 bytes per request                                                     |
| Search response size           | 49,396–49,621 bytes per request                                           |
| Auth token                     | One pre-fetched token shared by every thread                              |
| Dataset the search ran against | 5,391 rows matched the search filter                                      |
| Table size                     | 15,597 rows for this tenant                                               |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested**            |
| ------------ | ---------------------------------------- |
| Bulk create  | 10, 100, 500, 1,500, 2,250, 2,600, 3,000 |
| Search       | 10, 100, 500, 1,000, 1,250, 1,500        |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.9 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 0.95 s  | 0.95 s  | 0.95 s  | 0.95 s  | 0.00        | 10.5/s         |
| 100       | Clean      | 2.12 s  | 2.90 s  | 2.90 s  | 2.92 s  | 0.00        | 34.1/s         |
| 500       | Clean      | 9.00 s  | 11.4 s  | 11.4 s  | 11.5 s  | 0.00        | 42.9/s         |
| 1,500     | Clean      | 12.7 s  | 20.7 s  | 21.4 s  | 21.6 s  | 0.00        | 67.9/s         |
| 2,250     | Clean      | 8.96 s  | 14.5 s  | 18.3 s  | 18.9 s  | 0.00        | 70.3/s         |
| 2,600     | Clean      | 9.79 s  | 15.2 s  | 15.8 s  | 16.4 s  | 0.00        | 111.3/s        |
| 3,000     | FAILED     | 9.01 s  | 14.9 s  | 15.8 s  | 16.4 s  | 57.20       | 76.1/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 9.78 s      | 1,300                  | 10.2 s      | 128.1/s                      |
| p90            | 15.2 s      | 2,340                  | 15.7 s      | 149.4/s                      |
| p95            | 15.8 s      | 2,470                  | 16.4 s      | 150.5/s                      |
| p99            | 16.4 s      | 2,574                  | 16.7 s      | 154.0/s                      |
| All requests   | 22.8 s      | 2,600                  | 23.4 s      | 111.3/s                      |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 2,600 concurrent, 0 failures out of 2,600 samples |
| First failing level              | 3,000 concurrent, 57.20% error                    |
| Peak throughput at a clean level | 111.3 req/s                                       |
| Fastest single request           | 0.12 s                                            |

#### 6.2 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 1.19 s  | 1.23 s  | 1.23 s  | 1.23 s  | 0.00        | 8.1/s          |
| 100       | Clean      | 4.76 s  | 6.52 s  | 6.83 s  | 6.87 s  | 0.00        | 14.6/s         |
| 500       | Clean      | 10.7 s  | 15.5 s  | 15.8 s  | 16.2 s  | 0.00        | 30.4/s         |
| 1,000     | Clean      | 8.07 s  | 14.1 s  | 14.6 s  | 15.1 s  | 0.00        | 65.6/s         |
| 1,250     | Clean      | 10.1 s  | 17.4 s  | 18.1 s  | 18.5 s  | 0.00        | 66.5/s         |
| 1,500     | FAILED     | 6.79 s  | 12.0 s  | 12.5 s  | 13.0 s  | 69.80       | 34.1/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 10.1 s      | 625                    | 10.1 s      | 61.7/s                       |
| p90            | 17.4 s      | 1,125                  | 17.6 s      | 63.9/s                       |
| p95            | 18.1 s      | 1,188                  | 18.2 s      | 65.1/s                       |
| p99            | 18.5 s      | 1,238                  | 18.7 s      | 66.2/s                       |
| All requests   | 18.8 s      | 1,250                  | 18.8 s      | 66.5/s                       |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 1,250 concurrent, 0 failures out of 1,250 samples |
| First failing level              | 1,500 concurrent, 69.80% error                    |
| Peak throughput at a clean level | 66.5 req/s                                        |
| Fastest single request           | 0.28 s                                            |

#### 6.3 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**                         |
| ------------ | --------- | ----------- | ---------- | ------------------------------------------- |
| Bulk create  | 3,000     | 57.20       | 1,716      | 1,666 RemoteDisconnected, 50 IncompleteRead |
| Search       | 1,500     | 69.80       | 1,047      | 1,047 RemoteDisconnected                    |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 0.95 s       | 10.5/s         |
| 100             | Pass                       | 2.90 s       | 34.1/s         |
| 500             | Pass                       | 11.4 s       | 42.9/s         |
| 1,500           | Pass                       | 21.4 s       | 67.9/s         |
| 2,250           | Pass                       | 18.3 s       | 70.3/s         |
| 2,600           | Pass — highest clean level | 15.8 s       | 111.3/s        |
| 3,000           | Fail — 57.20% error        | 15.8 s       | 76.1/s         |

#### 7.2 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 1.23 s       | 8.1/s          |
| 100             | Pass                       | 6.83 s       | 14.6/s         |
| 500             | Pass                       | 15.8 s       | 30.4/s         |
| 1,000           | Pass                       | 14.6 s       | 65.6/s         |
| 1,250           | Pass — highest clean level | 18.1 s       | 66.5/s         |
| 1,500           | Fail — 69.80% error        | 12.5 s       | 34.1/s         |

### 8. Stress Test

| **Measure**                       | **Bulk create**  | **Search**       |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 2,600            | 1,250            |
| First failing level               | 3,000 — 57.20%   | 1,500 — 69.80%   |
| p95 at highest clean level        | 15.8 s           | 18.1 s           |
| Throughput at highest clean level | 111.3/s          | 66.5/s           |
| Failure class                     | Connection-level | Connection-level |

These runs were executed between 09:12–12:33 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                              | **Value**                      |
| --------------------------------------- | ------------------------------ |
| Bulk create — highest clean concurrency | 2,600 (15.8s p95, 111.3 req/s) |
| Bulk create — first failing level       | 3,000 at 57.20% error          |
| Search — highest clean concurrency      | 1,250 (18.1s p95, 66.5 req/s)  |
| Search — first failing level            | 1,500 at 69.80% error          |
