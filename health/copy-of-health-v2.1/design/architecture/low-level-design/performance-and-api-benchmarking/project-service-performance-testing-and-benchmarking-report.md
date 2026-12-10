# Project Service - Performance Testing & Benchmarking Report



### 1. Document Information

| Field                | Details                                                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Product              | DIGIT HCM                                                                                                                   |
| Service under test   | Project (project), namespace "egov"                                                                                         |
| Endpoints under test | POST /project/v1/\_search                                                                                                   |
| Container image      | egovio/project:master-b3e95cd                                                                                               |
| Environment          | hcm-demo-v2 (Azure AKS), tenant "demo"                                                                                      |
| Test date            | 13 November 2026                                                                                                            |
| Purpose              | Establish how many concurrent requests the service absorbs before it rejects them, and how latency behaves up to that point |
| Prepared By          | HCM Engineering Team                                                                                                        |
| Release              | HCM v2.2                                                                                                                    |

Metric definitions and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Project pod configuration

| Component                          | Configuration                                                                |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| Cloud provider / orchestration     | Azure, Azure Kubernetes Service (hcm-demo-v2 cluster)                        |
| Namespace                          | egov                                                                         |
| Replicas                           | 3                                                                            |
| CPU limit / request                | 300m / 50m                                                                   |
| Memory limit / request             | 1Gi / 512Mi                                                                  |
| JVM heap                           | -Xmx768m -Xms384m                                                            |
| Tomcat max threads                 | 10                                                                           |
| Tomcat max connections             | 500                                                                          |
| DB pool (Hikari maximum-pool-size) | 2                                                                            |
| DB pool initial size               | 1                                                                            |
| Database                           | PostgreSQL (shared hcm-demo-v2 instance)                                     |
| Redis cache                        | redis.backbone:6379, TTL 60s                                                 |
| Server-side search cap             | SEARCH\_API\_LIMIT = 1000                                                    |
| Search indexes                     | projectId indexes on project\_address, project\_target and project\_document |
| Liveness / readiness probe         | GET /project/health — failureThreshold 5, period 60s / 30s, timeout 3s       |

#### 2.2 Dependent service configurations

**Project is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.**

| Service (namespace)     | Pods | CPU  | Memory | JVM heap  |
| ----------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov) | 3    | 500m | 1Gi    | -Xmx512m  |
| egov-idgen (egov)       | 4    | 500m | 1Gi    | -Xmx1024m |
| egov-user (egov)        | 4    | 350m | 768Mi  | -Xmx256m  |
| facility (egov)         | 3    | 300m | 512Mi  | -Xmx256m  |
| mdms-v2 (egov)          | 3    | 300m | 2Gi    | -Xmx1536m |

### 3. Test Scope

| Endpoint                  | Type        | Behaviour                                                   |
| ------------------------- | ----------- | ----------------------------------------------------------- |
| POST /project/v1/\_search | Synchronous | Response returns inline. Figures measure full request cost. |

### 4. Test Data

| Item                           | Value                                                                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| Tenant                         | demo                                                                                                                    |
| Search payload                 | Body filter {"Projects":\[{"id":"\<projectId>"}]}                                                                       |
| Search response size           | 3,096 bytes per request                                                                                                 |
| Auth token                     | One pre-fetched token shared by every thread                                                                            |
| Connection to the service      | Through the hcm-demo-v2 gateway (https://health-demo-v2.digit.org); figures include gateway routing and its token check |
| Dataset the search ran against | 1 row matched the search filter (lookup by id)                                                                          |

Row counts were read from this service's own search API on 13 November, after the runs. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

| Endpoint | Concurrency levels tested |
| -------- | ------------------------- |
| Search   | 10, 100, 300, 500, 1,000  |

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 1.2 seconds.

### 6. Benchmark Metrics

**Latency is shown in seconds, measured client-side, computed from the samples of each run.**

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 4.19 s | 8.61 s | 8.62 s | 8.62 s | 0.00    | 1.2/s      |
| 100   | Clean  | 4.04 s | 5.32 s | 5.34 s | 5.43 s | 0.00    | 18.4/s     |
| 300   | Clean  | 8.52 s | 9.88 s | 10.3 s | 10.7 s | 0.00    | 27.7/s     |
| 500   | Clean  | 13.1 s | 14.0 s | 14.2 s | 14.7 s | 0.00    | 33.8/s     |
| 1,000 | Clean  | 25.4 s | 32.5 s | 33.0 s | 33.4 s | 0.00    | 29.7/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 25.4 s  | 500                | 25.6 s  | 19.5/s                   |
| p90          | 32.5 s  | 900                | 32.7 s  | 27.5/s                   |
| p95          | 33.0 s  | 950                | 33.2 s  | 28.6/s                   |
| p99          | 33.4 s  | 990                | 33.5 s  | 29.5/s                   |
| All requests | 33.6 s  | 1,000              | 33.6 s  | 29.7/s                   |

| Measure                          | Value                                             |
| -------------------------------- | ------------------------------------------------- |
| Highest clean level              | 1,000 concurrent, 0 failures out of 1,000 samples |
| First failing level              | Not reached up to 1,000 concurrent                |
| Peak throughput at a clean level | 33.8 req/s                                        |
| Fastest single request           | 0.17 s                                            |

### 7. Scalability Results

**Pass means zero failed samples at that concurrency.**

#### 7.1 Search

| Concurrency | Result                     | p95    | Throughput |
| ----------- | -------------------------- | ------ | ---------- |
| 10          | Pass                       | 8.62 s | 1.2/s      |
| 100         | Pass                       | 5.34 s | 18.4/s     |
| 300         | Pass                       | 10.3 s | 27.7/s     |
| 500         | Pass                       | 14.2 s | 33.8/s     |
| 1,000       | Pass — highest clean level | 33.0 s | 29.7/s     |

### 8. Stress Test

| Measure                           | Search               |
| --------------------------------- | -------------------- |
| Highest clean concurrency         | 1,000                |
| First failing level               | Not reached to 1,000 |
| p95 at highest clean level        | 33.0 s               |
| Throughput at highest clean level | 29.7/s               |
| Failure class                     | —                    |

These runs were executed between 06:36–06:39 UTC on 13 November 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the samples of each run. Failure classes and counts come from those same runs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths are listed in section 4.

These figures supersede any earlier reporting for this service.

### 10. Conclusion

| Result                             | Value                              |
| ---------------------------------- | ---------------------------------- |
| Search — highest clean concurrency | 1,000 (33.0s p95, 29.7 req/s)      |
| Search — first failing level       | not reached up to 1,000 concurrent |
