# Product Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | Product (product), namespace "egov"                                                                                          |
| Endpoints under test | <p>POST /product/v1/_create<br>POST /product/v1/_search</p>                                                                  |
| Container image      | egovio/product:master-b912a1c                                                                                                |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Product pod configuration

| **Component**                      | **Configuration**                                                      |
| ---------------------------------- | ---------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                  |
| Namespace                          | egov                                                                   |
| Replicas                           | 1                                                                      |
| Horizontal Pod Autoscaler          | Not configured                                                         |
| CPU limit / request                | 300m / 50m                                                             |
| Memory limit / request             | 512Mi / 256Mi                                                          |
| JVM heap                           | -Xmx384m -Xms256m                                                      |
| Tomcat max threads                 | 10                                                                     |
| Tomcat max connections             | 500                                                                    |
| DB pool (Hikari maximum-pool-size) | 2                                                                      |
| DB pool initial size               | 1                                                                      |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                               |
| Redis cache                        | redis.backbone:6379, TTL 60s                                           |
| Liveness / readiness probe         | GET /product/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

Product is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)** | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ----------------------- | -------- | ------- | ---------- | ------------ |
| egov-idgen (egov)       | 4        | 500m    | 1Gi        | -Xmx1024m    |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**              | **Type**    | **Behaviour**                                               |
| ------------------------- | ----------- | ----------------------------------------------------------- |
| POST /product/v1/\_create | Synchronous | Response returns inline. Figures measure full request cost. |
| POST /product/v1/\_search | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| **Item**                       | **Value**                                             |
| ------------------------------ | ----------------------------------------------------- |
| Tenant                         | demo                                                  |
| Create payload                 | 1 Product per call: type, name, manufacturer          |
| Create distinct data rows      | 4, recycled across all threads                        |
| Search payload                 | Body filter {"Product":{"type":"\<type>"\}}           |
| Search distinct data rows      | 4, recycled across all threads                        |
| Create response size           | 594–615 bytes per request                             |
| Search response size           | 8,797–20,688 bytes per request                        |
| Auth token                     | One pre-fetched token shared by every thread          |
| Dataset the search ran against | 1 row returned; this endpoint does not report a total |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested**     |
| ------------ | --------------------------------- |
| Create       | 10, 100, 500, 1,000, 1,250        |
| Search       | 10, 100, 500, 1,000, 1,250, 1,500 |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.7 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Create

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 1.32 s  | 1.42 s  | 1.42 s  | 1.42 s  | 0.00        | 7.1/s          |
| 100       | Clean      | 5.10 s  | 5.82 s  | 5.83 s  | 5.83 s  | 0.00        | 16.9/s         |
| 500       | Clean      | 14.6 s  | 19.3 s  | 19.6 s  | 19.9 s  | 0.00        | 25.1/s         |
| 1,000     | Clean      | 13.9 s  | 21.2 s  | 21.7 s  | 22.0 s  | 0.00        | 45.2/s         |
| 1,250     | FAILED     | 2.46 s  | 3.48 s  | 3.60 s  | 3.68 s  | 92.32       | 25.7/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 13.9 s      | 500                    | 13.9 s      | 35.9/s                       |
| p90            | 21.2 s      | 900                    | 21.4 s      | 42.1/s                       |
| p95            | 21.7 s      | 950                    | 21.8 s      | 43.6/s                       |
| p99            | 22.0 s      | 990                    | 22.1 s      | 44.8/s                       |
| All requests   | 22.1 s      | 1,000                  | 22.1 s      | 45.2/s                       |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 1,000 concurrent, 0 failures out of 1,000 samples |
| First failing level              | 1,250 concurrent, 92.32% error                    |
| Peak throughput at a clean level | 45.2 req/s                                        |
| Fastest single request           | 0.11 s                                            |

#### 6.2 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 0.50 s  | 0.80 s  | 0.80 s  | 0.80 s  | 0.00        | 12.5/s         |
| 100       | Clean      | 2.04 s  | 2.57 s  | 2.73 s  | 2.75 s  | 0.00        | 36.1/s         |
| 500       | Clean      | 6.33 s  | 9.12 s  | 9.37 s  | 9.59 s  | 0.00        | 51.3/s         |
| 1,000     | Clean      | 11.5 s  | 16.4 s  | 16.9 s  | 17.2 s  | 0.00        | 57.5/s         |
| 1,250     | Clean      | 8.72 s  | 14.0 s  | 14.4 s  | 14.6 s  | 0.00        | 85.0/s         |
| 1,500     | FAILED     | 1.92 s  | 3.02 s  | 3.47 s  | 3.73 s  | 92.47       | 29.7/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 8.71 s      | 625                    | 8.8 s       | 71.1/s                       |
| p90            | 14.0 s      | 1,125                  | 14.1 s      | 79.9/s                       |
| p95            | 14.4 s      | 1,188                  | 14.5 s      | 82.0/s                       |
| p99            | 14.6 s      | 1,238                  | 14.7 s      | 84.3/s                       |
| All requests   | 14.7 s      | 1,250                  | 14.7 s      | 85.0/s                       |

| **Measure**                      | **Value**                                         |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 1,250 concurrent, 0 failures out of 1,250 samples |
| First failing level              | 1,500 concurrent, 92.47% error                    |
| Peak throughput at a clean level | 85.0 req/s                                        |
| Fastest single request           | 0.18 s                                            |

#### 6.3 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**                        |
| ------------ | --------- | ----------- | ---------- | ------------------------------------------ |
| Create       | 1,250     | 92.32       | 1,154      | 1,146 RemoteDisconnected, 8 IncompleteRead |
| Search       | 1,500     | 92.47       | 1,387      | 1,382 RemoteDisconnected, 5 IncompleteRead |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Create

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 1.42 s       | 7.1/s          |
| 100             | Pass                       | 5.83 s       | 16.9/s         |
| 500             | Pass                       | 19.6 s       | 25.1/s         |
| 1,000           | Pass — highest clean level | 21.7 s       | 45.2/s         |
| 1,250           | Fail — 92.32% error        | 3.60 s       | 25.7/s         |

#### 7.2 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 0.80 s       | 12.5/s         |
| 100             | Pass                       | 2.73 s       | 36.1/s         |
| 500             | Pass                       | 9.37 s       | 51.3/s         |
| 1,000           | Pass                       | 16.9 s       | 57.5/s         |
| 1,250           | Pass — highest clean level | 14.4 s       | 85.0/s         |
| 1,500           | Fail — 92.47% error        | 3.47 s       | 29.7/s         |

### 8. Stress Test

| **Measure**                       | **Create**       | **Search**       |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 1,000            | 1,250            |
| First failing level               | 1,250 — 92.32%   | 1,500 — 92.47%   |
| p95 at highest clean level        | 21.7 s           | 14.4 s           |
| Throughput at highest clean level | 45.2/s           | 85.0/s           |
| Failure class                     | Connection-level | Connection-level |

These runs were executed between 09:35–12:36 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                         | **Value**                     |
| ---------------------------------- | ----------------------------- |
| Create — highest clean concurrency | 1,000 (21.7s p95, 45.2 req/s) |
| Create — first failing level       | 1,250 at 92.32% error         |
| Search — highest clean concurrency | 1,250 (14.4s p95, 85.0 req/s) |
| Search — first failing level       | 1,500 at 92.47% error         |
