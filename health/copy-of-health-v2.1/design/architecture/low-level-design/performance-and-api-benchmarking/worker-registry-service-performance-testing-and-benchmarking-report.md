# Worker Registry Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | Worker Registry (worker-registry), namespace "egov"                                                                          |
| Endpoints under test | POST /worker/v1/\_search                                                                                                     |
| Container image      | egovio/worker-registry:master-b912a1c                                                                                        |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering                                                                                                              |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Worker Registry pod configuration

| **Component**                      | **Configuration**                                                     |
| ---------------------------------- | --------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                 |
| Namespace                          | egov                                                                  |
| Replicas                           | 2                                                                     |
| Horizontal Pod Autoscaler          | Not configured                                                        |
| CPU limit / request                | 300m / 50m                                                            |
| Memory limit / request             | 512Mi / 368Mi                                                         |
| JVM heap                           | -Xmx256m -Xms256m                                                     |
| Tomcat max threads                 | 10                                                                    |
| Tomcat max connections             | 500                                                                   |
| DB pool (Hikari maximum-pool-size) | 2                                                                     |
| DB pool initial size               | 1                                                                     |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                              |
| Liveness / readiness probe         | GET /worker/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

Worker Registry is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)** | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ----------------------- | -------- | ------- | ---------- | ------------ |
| egov-enc-service (egov) | 1        | —       | 512Mi      | -Xmx256m     |
| egov-idgen (egov)       | 4        | 500m    | 1Gi        | -Xmx1024m    |
| individual (egov)       | 3        | 300m    | 512Mi      | -Xmx384m     |
| mdms-v2 (egov)          | 3        | 300m    | 2Gi        | -Xmx1536m    |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**             | **Type**    | **Behaviour**                                               |
| ------------------------ | ----------- | ----------------------------------------------------------- |
| POST /worker/v1/\_search | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| **Item**                       | **Value**                                                                    |
| ------------------------------ | ---------------------------------------------------------------------------- |
| Tenant                         | demo                                                                         |
| Search payload                 | Body filter {"workerSearch":{"tenantId":"\<tenant>","id":\["\<workerId>"]\}} |
| Search distinct data rows      | 1, recycled across all threads                                               |
| Search response size           | 830 bytes per request                                                        |
| Auth token                     | One pre-fetched token shared by every thread                                 |
| Dataset the search ran against | 1 row returned (lookup by id); this endpoint does not report a total         |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested** |
| ------------ | ----------------------------- |
| Search       | 10, 100, 500, 750, 900, 1,000 |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.3 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 1.22 s  | 1.22 s  | 1.23 s  | 1.23 s  | 0.00        | 8.2/s          |
| 100       | Clean      | 6.12 s  | 7.68 s  | 7.87 s  | 7.88 s  | 0.00        | 12.5/s         |
| 500       | Clean      | 21.3 s  | 29.7 s  | 30.8 s  | 30.9 s  | 0.00        | 16.1/s         |
| 750       | Clean      | 18.6 s  | 26.3 s  | 26.7 s  | 27.1 s  | 0.00        | 27.4/s         |
| 900       | Clean      | 17.4 s  | 27.0 s  | 27.5 s  | 27.9 s  | 0.00        | 32.0/s         |
| 1,000     | FAILED     | 7.99 s  | 10.3 s  | 10.8 s  | 11.1 s  | 81.30       | 16.7/s         |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 17.4 s      | 450                    | 17.4 s      | 25.8/s                       |
| p90            | 27.0 s      | 810                    | 27.1 s      | 29.9/s                       |
| p95            | 27.5 s      | 855                    | 27.6 s      | 31.0/s                       |
| p99            | 27.9 s      | 891                    | 28.0 s      | 31.8/s                       |
| All requests   | 28.1 s      | 900                    | 28.1 s      | 32.0/s                       |

| **Measure**                      | **Value**                                     |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 900 concurrent, 0 failures out of 900 samples |
| First failing level              | 1,000 concurrent, 81.30% error                |
| Peak throughput at a clean level | 32.0 req/s                                    |
| Fastest single request           | 0.31 s                                        |

#### 6.2 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**                       |
| ------------ | --------- | ----------- | ---------- | ----------------------------------------- |
| Search       | 1,000     | 81.30       | 813        | 782 RemoteDisconnected, 31 IncompleteRead |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 1.23 s       | 8.2/s          |
| 100             | Pass                       | 7.87 s       | 12.5/s         |
| 500             | Pass                       | 30.8 s       | 16.1/s         |
| 750             | Pass                       | 26.7 s       | 27.4/s         |
| 900             | Pass — highest clean level | 27.5 s       | 32.0/s         |
| 1,000           | Fail — 81.30% error        | 10.8 s       | 16.7/s         |

### 8. Stress Test

| **Measure**                       | **Search**       |
| --------------------------------- | ---------------- |
| Highest clean concurrency         | 900              |
| First failing level               | 1,000 — 81.30%   |
| p95 at highest clean level        | 27.5 s           |
| Throughput at highest clean level | 32.0/s           |
| Failure class                     | Connection-level |

These runs were executed between 09:30–12:30 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                         | **Value**                   |
| ---------------------------------- | --------------------------- |
| Search — highest clean concurrency | 900 (27.5s p95, 32.0 req/s) |
| Search — first failing level       | 1,000 at 81.30% error       |
