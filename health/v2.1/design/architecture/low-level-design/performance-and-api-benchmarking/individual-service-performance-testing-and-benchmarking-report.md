# Individual Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="244.05078125">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Individual (health-individual), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /health-individual/v1/bulk/_create<br>POST /health-individual/v1/_search</td></tr><tr><td>Container image</td><td>egovio/health-individual:master-bd88994</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Individual pod configuration

<table><thead><tr><th width="296.49609375">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>2</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>512Mi / 256Mi</td></tr><tr><td>JVM heap</td><td>-Xmx384m -Xms256m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Liveness / readiness probe</td><td>GET /health-individual/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Individual is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)        | Pods | CPU   | Memory | JVM heap  |
| -------------------------- | ---- | ----- | ------ | --------- |
| beneficiary-idgen (health) | 1    | 300m  | 1Gi    | -Xmx384m  |
| boundary-service (egov)    | 1    | 500m  | 1Gi    | -Xmx512m  |
| egov-enc-service (egov)    | 0    | —     | 512Mi  | -Xmx256m  |
| egov-idgen (egov)          | 2    | 500m  | 1Gi    | -Xmx1024m |
| egov-localization (egov)   | 2    | 1200m | 4500Mi | -Xmx3072m |
| egov-user (egov)           | 3    | 350m  | 768Mi  | -Xmx256m  |
| mdms-v2 (egov)             | 1    | 300m  | 2Gi    | -Xmx1536m |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="215.53515625">Endpoint</th><th width="159.94921875">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /health-individual/v1/bulk/_create</td><td>Asynchronous</td><td>Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue.</td></tr><tr><td>POST /health-individual/v1/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="261.625">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Bulk create payload</td><td>1 Individual per call: given and family name, gender, date of birth, mobile number</td></tr><tr><td>Bulk create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Search payload</td><td>Body filter {"Individual":{"id":["&#x3C;individualId>"]}}</td></tr><tr><td>Search distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Bulk create response size</td><td>196 bytes per request</td></tr><tr><td>Search response size</td><td>1,815–5,094 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>1 row matched the search filter (lookup by id)</td></tr><tr><td>Table size</td><td>167,546 rows for this tenant</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="211.953125">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Bulk create</td><td>10, 100, 500, 750, 900, 1,000</td></tr><tr><td>Search</td><td>10, 100, 500, 750, 900, 1,000</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 1.7 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.31 s | 0.31 s | 0.31 s | 0.31 s | 0.00    | 32.1/s     |
| 100   | Clean  | 1.74 s | 2.15 s | 2.16 s | 2.19 s | 0.00    | 45.6/s     |
| 500   | Clean  | 7.94 s | 10.3 s | 10.5 s | 10.6 s | 0.00    | 46.6/s     |
| 750   | Clean  | 4.26 s | 6.74 s | 6.88 s | 6.94 s | 0.00    | 107.2/s    |
| 900   | Clean  | 5.81 s | 8.68 s | 8.85 s | 9.11 s | 0.00    | 97.7/s     |
| 1,000 | FAILED | 1.26 s | 2.05 s | 2.10 s | 2.15 s | 87.60   | 56.1/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 5.81 s  | 450                | 5.9 s   | 76.0/s                   |
| p90          | 8.68 s  | 810                | 8.7 s   | 92.8/s                   |
| p95          | 8.85 s  | 855                | 9.0 s   | 95.2/s                   |
| p99          | 9.11 s  | 891                | 9.2 s   | 96.7/s                   |
| All requests | 9.20 s  | 900                | 9.2 s   | 97.7/s                   |

<table><thead><tr><th width="295.5859375">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>900 concurrent, 0 failures out of 900 samples</td></tr><tr><td>First failing level</td><td>1,000 concurrent, 87.60% error</td></tr><tr><td>Peak throughput at a clean level</td><td>107.2 req/s</td></tr><tr><td>Fastest single request</td><td>0.17 s</td></tr></tbody></table>

#### 6.2 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.86 s | 1.02 s | 1.02 s | 1.02 s | 0.00    | 9.8/s      |
| 100   | Clean  | 4.60 s | 6.64 s | 6.75 s | 6.94 s | 0.00    | 14.4/s     |
| 500   | Clean  | 19.0 s | 29.0 s | 29.6 s | 30.2 s | 0.00    | 16.5/s     |
| 750   | Clean  | 13.8 s | 21.2 s | 21.8 s | 22.3 s | 0.00    | 33.4/s     |
| 900   | Clean  | 14.1 s | 22.6 s | 23.4 s | 24.0 s | 0.00    | 35.2/s     |
| 1,000 | FAILED | 7.81 s | 11.4 s | 11.9 s | 12.2 s | 72.00   | 22.9/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 14.1 s  | 450                | 15.4 s  | 29.3/s                   |
| p90          | 22.6 s  | 810                | 24.3 s  | 33.4/s                   |
| p95          | 23.4 s  | 855                | 25.0 s  | 34.2/s                   |
| p99          | 24.0 s  | 891                | 25.6 s  | 34.8/s                   |
| All requests | 24.2 s  | 900                | 25.6 s  | 35.2/s                   |

| Measure                          | Value                                         |
| -------------------------------- | --------------------------------------------- |
| Highest clean level              | 900 concurrent, 0 failures out of 900 samples |
| First failing level              | 1,000 concurrent, 72.00% error                |
| Peak throughput at a clean level | 35.2 req/s                                    |
| Fastest single request           | 0.10 s                                        |

#### 6.3 Failure detail

| Endpoint    | Users | Error % | Failed | Failure classes                           |
| ----------- | ----- | ------- | ------ | ----------------------------------------- |
| Bulk create | 1,000 | 87.60   | 876    | 856 RemoteDisconnected, 20 IncompleteRead |
| Search      | 1,000 | 72.00   | 720    | 720 RemoteDisconnected                    |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 0.31 s   | 32.1/s     |
| 100         | Pass                       | 2.16 s   | 45.6/s     |
| 500         | Pass                       | 10.5 s   | 46.6/s     |
| 750         | Pass                       | 6.88 s   | 107.2/s    |
| 900         | Pass — highest clean level | 8.85 s   | 97.7/s     |
| 1,000       | Fail — 87.60% error        | 2.10 s   | 56.1/s     |

#### 7.2 Search

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 1.02 s   | 9.8/s      |
| 100         | Pass                       | 6.75 s   | 14.4/s     |
| 500         | Pass                       | 29.6 s   | 16.5/s     |
| 750         | Pass                       | 21.8 s   | 33.4/s     |
| 900         | Pass — highest clean level | 23.4 s   | 35.2/s     |
| 1,000       | Fail — 72.00% error        | 11.9 s   | 22.9/s     |

### 8. Stress Test

| Measure                           | Bulk create      | Search           |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 900              | 900              |
| First failing level               | 1,000 — 87.60%   | 1,000 — 72.00%   |
| p95 at highest clean level        | 8.85 s           | 23.4 s           |
| Throughput at highest clean level | 97.7/s           | 35.2/s           |
| Failure class                     | Connection-level | Connection-level |

These runs executed between 09:26–12:31 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                                  | Value                       |
| --------------------------------------- | --------------------------- |
| Bulk create — highest clean concurrency | 900 (8.8s p95, 97.7 req/s)  |
| Bulk create — first failing level       | 1,000 at 87.60% error       |
| Search — highest clean concurrency      | 900 (23.4s p95, 35.2 req/s) |
| Search — first failing level            | 1,000 at 72.00% error       |
