# HRMS Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | HRMS (egov-hrms), namespace "egov"                                                                                           |
| Endpoints under test | <p>POST /egov-hrms/employees/_create<br>POST /egov-hrms/employees/_search</p>                                                |
| Container image      | egovio/egov-hrms:master-bd88994                                                                                              |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 HRMS pod configuration

| **Component**                      | **Configuration**                                                        |
| ---------------------------------- | ------------------------------------------------------------------------ |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                    |
| Namespace                          | egov                                                                     |
| Replicas                           | 4                                                                        |
| Horizontal Pod Autoscaler          | Not configured                                                           |
| CPU limit / request                | 300m / 50m                                                               |
| Memory limit / request             | 512Mi / 256Mi                                                            |
| JVM heap                           | -Xmx384m -Xms256m                                                        |
| Tomcat max threads                 | 10                                                                       |
| Tomcat max connections             | 500                                                                      |
| DB pool (Hikari maximum-pool-size) | 2                                                                        |
| DB pool initial size               | 1                                                                        |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                 |
| Liveness / readiness probe         | GET /egov-hrms/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

HRMS is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)**  | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ------------------------ | -------- | ------- | ---------- | ------------ |
| boundary-service (egov)  | 3        | 500m    | 1Gi        | -Xmx512m     |
| egov-filestore (egov)    | 5        | 200m    | 512Mi      | -Xmx256m     |
| egov-idgen (egov)        | 4        | 500m    | 1Gi        | -Xmx1024m    |
| egov-localization (egov) | 3        | 1200m   | 4500Mi     | -Xmx3072m    |
| egov-otp (egov)          | 1        | 200m    | 512Mi      | -Xmx256m     |
| egov-user (egov)         | 4        | 350m    | 768Mi      | -Xmx256m     |
| individual (egov)        | 3        | 300m    | 512Mi      | -Xmx384m     |
| mdms-v2 (egov)           | 3        | 300m    | 2Gi        | -Xmx1536m    |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**                       | **Type**    | **Behaviour**                                               |
| ---------------------------------- | ----------- | ----------------------------------------------------------- |
| POST /egov-hrms/employees/\_create | Synchronous | Response returns inline. Figures measure full request cost. |
| POST /egov-hrms/employees/\_search | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| **Item**                       | **Value**                                                        |
| ------------------------------ | ---------------------------------------------------------------- |
| Tenant                         | demo                                                             |
| Create payload                 | 1 permanent Employee per call, one jurisdiction, no assignments  |
| Create distinct data rows      | 4, recycled across all threads                                   |
| Search payload                 | Empty criteria, narrowed by the userServiceUuids query parameter |
| Create response size           | 1,971–1,985 bytes per request                                    |
| Search response size           | 2,418 bytes per request                                          |
| Auth token                     | One pre-fetched token shared by every thread                     |
| Dataset the search ran against | 1 row matched the search filter (lookup by user uuid)            |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested** |
| ------------ | ----------------------------- |
| Create       | 10, 100, 500, 600, 750        |
| Search       | 10, 100, 500, 1,000           |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.4 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Create

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 3.80 s  | 4.82 s  | 4.82 s  | 4.83 s  | 0.00        | 2.1/s          |
| 100       | Clean      | 12.2 s  | 15.7 s  | 16.5 s  | 17.2 s  | 0.00        | 5.7/s          |
| 500       | Clean      | 34.8 s  | 56.1 s  | 58.9 s  | 63.0 s  | 0.00        | 7.8/s          |
| 600       | Clean      | 44.3 s  | 66.7 s  | 69.2 s  | 73.7 s  | 0.00        | 8.0/s          |
| 750       | FAILED     | —       | —       | —       | —       | 100.00      | —              |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 44.3 s      | 300                    | 44.3 s      | 6.8/s                        |
| p90            | 66.7 s      | 540                    | 66.8 s      | 8.1/s                        |
| p95            | 69.2 s      | 570                    | 69.4 s      | 8.2/s                        |
| p99            | 73.7 s      | 594                    | 73.9 s      | 8.0/s                        |
| All requests   | 74.7 s      | 600                    | 74.8 s      | 8.0/s                        |

| **Measure**                      | **Value**                                     |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 600 concurrent, 0 failures out of 600 samples |
| First failing level              | 750 concurrent, 100.00% error                 |
| Peak throughput at a clean level | 8.0 req/s                                     |
| Fastest single request           | 2.15 s                                        |

#### 6.2 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 22.3 s  | 23.2 s  | 23.2 s  | 23.3 s  | 0.00        | 0.4/s          |
| 100       | Clean      | 35.8 s  | 37.9 s  | 38.2 s  | 38.3 s  | 0.00        | 2.6/s          |
| 500       | Clean      | 47.4 s  | 71.1 s  | 72.4 s  | 73.4 s  | 0.00        | 6.8/s          |
| 1,000     | FAILED     | 16.0 s  | 16.1 s  | 16.1 s  | 16.1 s  | 99.80       | 0.1/s          |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 47.4 s      | 250                    | 47.4 s      | 5.3/s                        |
| p90            | 71.1 s      | 450                    | 71.2 s      | 6.3/s                        |
| p95            | 72.4 s      | 475                    | 72.4 s      | 6.6/s                        |
| p99            | 73.4 s      | 495                    | 73.5 s      | 6.7/s                        |
| All requests   | 73.7 s      | 500                    | 73.8 s      | 6.8/s                        |

| **Measure**                      | **Value**                                     |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 500 concurrent, 0 failures out of 500 samples |
| First failing level              | 1,000 concurrent, 99.80% error                |
| Peak throughput at a clean level | 6.8 req/s                                     |
| Fastest single request           | 1.04 s                                        |

#### 6.3 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes**    |
| ------------ | --------- | ----------- | ---------- | ---------------------- |
| Create       | 750       | 100.00      | 750        | 750 RemoteDisconnected |
| Search       | 1,000     | 99.80       | 998        | 998 RemoteDisconnected |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Create

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 4.82 s       | 2.1/s          |
| 100             | Pass                       | 16.5 s       | 5.7/s          |
| 500             | Pass                       | 58.9 s       | 7.8/s          |
| 600             | Pass — highest clean level | 69.2 s       | 8.0/s          |
| 750             | Fail — 100.00% error       | 0.00 s       | 0/s            |

#### 7.2 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 23.2 s       | 0.4/s          |
| 100             | Pass                       | 38.2 s       | 2.6/s          |
| 500             | Pass — highest clean level | 72.4 s       | 6.8/s          |
| 1,000           | Fail — 99.80% error        | 16.1 s       | 0.1/s          |

### 8. Stress Test

| **Measure**                       | **Create**       | **Search**       |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 600              | 500              |
| First failing level               | 750 — 100.00%    | 1,000 — 99.80%   |
| p95 at highest clean level        | 69.2 s           | 72.4 s           |
| Throughput at highest clean level | 8.0/s            | 6.8/s            |
| Failure class                     | Connection-level | Connection-level |

These runs were executed between 09:45–12:48 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                         | **Value**                  |
| ---------------------------------- | -------------------------- |
| Create — highest clean concurrency | 600 (69.2s p95, 8.0 req/s) |
| Create — first failing level       | 750 at 100.00% error       |
| Search — highest clean concurrency | 500 (72.4s p95, 6.8 req/s) |
| Search — first failing level       | 1,000 at 99.80% error      |
