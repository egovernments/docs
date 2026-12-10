# Complaints Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                      |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                    |
| Service under test   | PGR (pgr-services), namespace "egov"                                                                                         |
| Endpoints under test | POST /pgr-services/v2/request/\_search                                                                                       |
| Container image      | egovio/pgr-services:master-d673cfa                                                                                           |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                       |
| Test date            | 12 November 2026                                                                                                             |
| Purpose              | Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                         |
| Release              | HCM v2.2                                                                                                                     |

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 PGR pod configuration

| **Component**                      | **Configuration**                                                           |
| ---------------------------------- | --------------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                       |
| Namespace                          | egov                                                                        |
| Replicas                           | 1                                                                           |
| Horizontal Pod Autoscaler          | Not configured                                                              |
| CPU limit / request                | 300m / 50m                                                                  |
| Memory limit / request             | 512Mi / 256Mi                                                               |
| JVM heap                           | -Xmx512m -Xms256m                                                           |
| Tomcat max threads                 | 10                                                                          |
| Tomcat max connections             | 500                                                                         |
| DB pool (Hikari maximum-pool-size) | 2                                                                           |
| DB pool initial size               | 1                                                                           |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                    |
| Liveness / readiness probe         | GET /pgr-services/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

PGR is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| **Service (namespace)**  | **Pods** | **CPU** | **Memory** | **JVM heap** |
| ------------------------ | -------- | ------- | ---------- | ------------ |
| boundary-service (egov)  | 3        | 500m    | 1Gi        | -Xmx512m     |
| egov-filestore (egov)    | 5        | 200m    | 512Mi      | -Xmx256m     |
| egov-idgen (egov)        | 4        | 500m    | 1Gi        | -Xmx1024m    |
| egov-localization (egov) | 3        | 1200m   | 4500Mi     | -Xmx3072m    |
| egov-location (egov)     | 0        | 200m    | 512Mi      | -Xmx192m     |
| egov-searcher (egov)     | 0        | 300m    | 512Mi      | -Xmx192m     |
| egov-user (egov)         | 4        | 350m    | 768Mi      | -Xmx256m     |
| egov-workflow-v2 (egov)  | 1        | 200m    | 512Mi      | -Xmx192m     |
| egov-hrms (egov)         | 4        | 300m    | 512Mi      | -Xmx384m     |
| mdms-v2 (egov)           | 3        | 300m    | 2Gi        | -Xmx1536m    |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

| **Endpoint**                           | **Type**    | **Behaviour**                                               |
| -------------------------------------- | ----------- | ----------------------------------------------------------- |
| POST /pgr-services/v2/request/\_search | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| **Item**                       | **Value**                                             |
| ------------------------------ | ----------------------------------------------------- |
| Tenant                         | demo                                                  |
| Search payload                 | Empty search criteria with a 50-row page size         |
| Search response size           | 94,773 bytes per request                              |
| Auth token                     | One pre-fetched token shared by every thread          |
| Dataset the search ran against | 1 row returned; this endpoint does not report a total |

Row counts were read from this service's own search API on 12 November, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| **Endpoint** | **Concurrency levels tested** |
| ------------ | ----------------------------- |
| Search       | 10, 100, 500, 600             |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.2 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Search

| **Users** | **Result** | **p50** | **p90** | **p95** | **p99** | **Error %** | **Throughput** |
| --------- | ---------- | ------- | ------- | ------- | ------- | ----------- | -------------- |
| 10        | Clean      | 2.26 s  | 2.36 s  | 2.39 s  | 2.41 s  | 0.00        | 4.1/s          |
| 100       | Clean      | 13.8 s  | 16.0 s  | 16.0 s  | 16.1 s  | 0.00        | 6.2/s          |
| 500       | Clean      | 61.7 s  | 84.2 s  | 84.6 s  | 84.7 s  | 0.00        | 5.9/s          |
| 600       | FAILED     | 46.9 s  | 69.0 s  | 69.2 s  | 69.4 s  | 27.67       | 6.2/s          |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| **Percentile** | **Latency** | **Requests completed** | **Elapsed** | **Throughput to that point** |
| -------------- | ----------- | ---------------------- | ----------- | ---------------------------- |
| p50            | 61.7 s      | 250                    | 61.7 s      | 4.1/s                        |
| p90            | 84.2 s      | 450                    | 84.2 s      | 5.3/s                        |
| p95            | 84.6 s      | 475                    | 84.6 s      | 5.6/s                        |
| p99            | 84.7 s      | 495                    | 84.7 s      | 5.8/s                        |
| All requests   | 84.7 s      | 500                    | 84.7 s      | 5.9/s                        |

| **Measure**                      | **Value**                                     |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 500 concurrent, 0 failures out of 500 samples |
| First failing level              | 600 concurrent, 27.67% error                  |
| Peak throughput at a clean level | 6.2 req/s                                     |
| Fastest single request           | 1.75 s                                        |

#### 6.2 Failure detail

| **Endpoint** | **Users** | **Error %** | **Failed** | **Failure classes** |
| ------------ | --------- | ----------- | ---------- | ------------------- |
| Search       | 600       | 27.67       | 166        | 166 HTTP 400        |

Error returned by the service on failure:

| **Endpoint** | **Code**                                      | **Message**                                                                       |
| ------------ | --------------------------------------------- | --------------------------------------------------------------------------------- |
| Search       | An unhandled exception occurred on the server | {"ResponseInfo":null,"Errors":\[{"id":"NullPointerException","parentId":null,"cod |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Search

| **Concurrency** | **Result**                 | **p95 (ms)** | **Throughput** |
| --------------- | -------------------------- | ------------ | -------------- |
| 10              | Pass                       | 2.39 s       | 4.1/s          |
| 100             | Pass                       | 16.0 s       | 6.2/s          |
| 500             | Pass — highest clean level | 84.6 s       | 5.9/s          |
| 600             | Fail — 27.67% error        | 69.2 s       | 6.2/s          |

### 8. Stress Test

| **Measure**                       | **Search**   |
| --------------------------------- | ------------ |
| Highest clean concurrency         | 500          |
| First failing level               | 600 — 27.67% |
| p95 at highest clean level        | 84.6 s       |
| Throughput at highest clean level | 5.9/s        |
| Failure class                     | HTTP 400     |

These runs were executed between 09:48–12:50 UTC on 12 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| **Result**                         | **Value**                  |
| ---------------------------------- | -------------------------- |
| Search — highest clean concurrency | 500 (84.6s p95, 5.9 req/s) |
| Search — first failing level       | 600 at 27.67% error        |
