# Facility Service - Performance Testing & Benchmarking Report

## DIGIT HCM — Facility Service Performance Testing & Benchmarking Report

### 1. Document Information

| Field                | Details                                                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                   |
| Service under test   | Facility (facility), namespace "egov"                                                                                       |
| Endpoints under test | POST /facility/v1/\_search / POST /facility/v1/\_search?includeDescendants=true                                             |
| Container image      | egovio/facility:master-b3e95cd                                                                                              |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                      |
| Test date            | 13 November 2026                                                                                                            |
| Purpose              | Establish how many concurrent requests the service absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                        |
| Release              | HCM v2.2                                                                                                                    |

Metric definitions and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Facility pod configuration

| Component                          | Configuration                                                           |
| ---------------------------------- | ----------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                   |
| Namespace                          | egov                                                                    |
| Replicas                           | 3                                                                       |
| CPU limit / request                | 300m / 50m                                                              |
| Memory limit / request             | 512Mi / 256Mi                                                           |
| JVM heap                           | -Xmx256m -Xms256m                                                       |
| Tomcat max threads                 | 10                                                                      |
| Tomcat max connections             | 500                                                                     |
| DB pool (Hikari maximum-pool-size) | 2                                                                       |
| DB pool initial size               | 1                                                                       |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                |
| Redis cache                        | redis.backbone:6379, TTL 60s                                            |
| Liveness / readiness probe         | GET /facility/health — failureThreshold 5, period 60s / 30s, timeout 3s |

#### 2.2 Dependent service configurations

**Facility is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.**

| Service (namespace)     | Pods | CPU  | Memory | JVM heap  |
| ----------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov) | 3    | 500m | 1Gi    | -Xmx512m  |
| mdms-v2 (egov)          | 3    | 300m | 2Gi    | -Xmx1536m |

### 3. Test Scope

| Endpoint                                           | Type        | Behaviour                                                   |
| -------------------------------------------------- | ----------- | ----------------------------------------------------------- |
| POST /facility/v1/\_search                         | Synchronous | Response returns inline. Figures measure full request cost. |
| POST /facility/v1/\_search?includeDescendants=true | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| Item                                                 | Value                                                                                                                                  |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Tenant                                               | demo                                                                                                                                   |
| Search payload                                       | Body filter {"Facility":{"isPermanent":true\}}, limit 50                                                                               |
| Search response size                                 | 43,232 bytes per request                                                                                                               |
| Search under a root boundary payload                 | Body filter {"Facility":{"isPermanent":true,"boundaryCode":"\<root boundary>"\}}, limit 50, includeDescendants=true, hierarchyType set |
| Search under a root boundary response size           | 160 bytes per request                                                                                                                  |
| Auth token                                           | One pre-fetched token shared by every thread                                                                                           |
| Connection to the service                            | Through the hcm-demo-v2 gateway (https://health-demo-v2.digit.org); figures include gateway routing and its token check                |
| Dataset the search ran against                       | 14,603 permanent facilities matched the filter (first 50 returned)                                                                     |
| Dataset the search under a root boundary ran against | 0 permanent facilities under the root boundary (5,043 boundaries at and below it) — the query ran over all of them and matched nothing |

Row counts were read from this service's own search API on 13 November, after the runs. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| Endpoint                     | Concurrency levels tested     |
| ---------------------------- | ----------------------------- |
| Search                       | 10, 100, 300, 500, 750, 1,000 |
| Search under a root boundary | 10, 50, 100                   |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 1.2 seconds.

### 6. Benchmark Metrics

**Latency is shown in seconds, measured client-side, computed from the samples of each run.**

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 14.5 s | 14.7 s | 14.8 s | 14.8 s | 0.00    | 0.7/s      |
| 100   | Clean  | 8.93 s | 9.89 s | 9.99 s | 10.1 s | 0.00    | 9.9/s      |
| 300   | Clean  | 19.2 s | 22.0 s | 22.3 s | 22.5 s | 0.00    | 13.3/s     |
| 500   | Clean  | 22.9 s | 28.5 s | 29.0 s | 29.5 s | 0.00    | 16.9/s     |
| 750   | FAILED | 24.9 s | 29.6 s | 29.8 s | 30.0 s | 17.20   | 20.6/s     |
| 1,000 | FAILED | 32.9 s | 34.9 s | 35.2 s | 35.6 s | 20.90   | 22.1/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 22.9 s  | 250                | 22.9 s  | 10.9/s                   |
| p90          | 28.5 s  | 450                | 28.5 s  | 15.8/s                   |
| p95          | 29.0 s  | 475                | 29.0 s  | 16.4/s                   |
| p99          | 29.5 s  | 495                | 29.5 s  | 16.8/s                   |
| All requests | 29.5 s  | 500                | 29.5 s  | 17.0/s                   |

| Measure                          | Value                                         |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 500 concurrent, 0 failures out of 500 samples |
| First failing level              | 750 concurrent, 17.20% error                  |
| Peak throughput at a clean level | 16.9 req/s                                    |
| Fastest single request           | 0.87 s                                        |

#### 6.2 Search under a root boundary

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 4.55 s | 6.08 s | 6.15 s | 6.15 s | 0.00    | 1.6/s      |
| 50    | FAILED | 32.8 s | 38.5 s | 39.5 s | 40.0 s | 4.00    | 1.2/s      |
| 100   | FAILED | 29.7 s | 42.0 s | 42.9 s | 43.4 s | 52.00   | 1.1/s      |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 4.55 s  | 5                  | 4.55 s  | 1.1/s                    |
| p90          | 6.08 s  | 9                  | 6.09 s  | 1.5/s                    |
| p95          | 6.15 s  | 10                 | 6.15 s  | 1.6/s                    |
| p99          | 6.15 s  | 10                 | 6.15 s  | 1.6/s                    |
| All requests | 6.15 s  | 10                 | 6.15 s  | 1.6/s                    |

| Measure                          | Value                                       |
| -------------------------------- | ------------------------------------------- |
| Highest clean level              | 10 concurrent, 0 failures out of 10 samples |
| First failing level              | 50 concurrent, 4.00% error                  |
| Peak throughput at a clean level | 1.6 req/s                                   |
| Fastest single request           | 2.35 s                                      |

#### 6.3 Failure detail

| Endpoint                     | Users | Error % | Failed | Failure classes                             |
| ---------------------------- | ----- | ------- | ------ | ------------------------------------------- |
| Search                       | 750   | 17.20   | 129    | 107 HTTP 504, 21 HTTP 500, 1 IncompleteRead |
| Search                       | 1,000 | 20.90   | 209    | 209 HTTP 504                                |
| Search under a root boundary | 50    | 4.00    | 2      | 2 HTTP 400                                  |
| Search under a root boundary | 100   | 52.00   | 52     | 52 HTTP 400                                 |

HTTP codes are responses returned through the gateway. RemoteDisconnected, IncompleteRead and similar are connection-level failures, where the connection closed before any response came back.

### 7. Scalability Results

**Pass means zero failed samples at that concurrency.**

#### 7.1 Search

| Concurrency | Result                     | p95    | Throughput |
| ----------- | -------------------------- | ------ | ---------- |
| 10          | Pass                       | 14.8 s | 0.7/s      |
| 100         | Pass                       | 9.99 s | 9.9/s      |
| 300         | Pass                       | 22.3 s | 13.3/s     |
| 500         | Pass — highest clean level | 29.0 s | 16.9/s     |
| 750         | Fail — 17.20% error        | 29.8 s | 20.6/s     |
| 1,000       | Fail — 20.90% error        | 35.2 s | 22.1/s     |

#### 7.2 Search under a root boundary

| Concurrency | Result                     | p95    | Throughput |
| ----------- | -------------------------- | ------ | ---------- |
| 10          | Pass — highest clean level | 6.15 s | 1.6/s      |
| 50          | Fail — 4.00% error         | 39.5 s | 1.2/s      |
| 100         | Fail — 52.00% error        | 42.9 s | 1.1/s      |

### 8. Stress Test

| Measure                           | Search           | Search under a root boundary |
| --------------------------------- | ---------------- | ---------------------------- |
| Highest clean concurrency         | 500              | 10                           |
| First failing level               | 750 — 17.20%     | 50 — 4.00%                   |
| p95 at highest clean level        | 29.0 s           | 6.15 s                       |
| Throughput at highest clean level | 16.9/s           | 1.6/s                        |
| Failure class                     | Connection-level | HTTP response                |

These runs were executed between 06:40–06:56 UTC on 13 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the samples of each run. Failure classes and counts come from those same runs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths are listed in section 4.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| Result                                                   | Value                       |
| -------------------------------------------------------- | --------------------------- |
| Search — highest clean concurrency                       | 500 (29.0s p95, 16.9 req/s) |
| Search — first failing level                             | 750 at 17.20% error         |
| Search under a root boundary — highest clean concurrency | 10 (6.15s p95, 1.6 req/s)   |
| Search under a root boundary — first failing level       | 50 at 4.00% error           |
