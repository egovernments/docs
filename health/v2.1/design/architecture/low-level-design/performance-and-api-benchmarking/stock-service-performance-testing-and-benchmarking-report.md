# Stock Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="224.953125">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Stock (stock), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /stock/v1/bulk/_create<br>POST /stock/v1/_search</td></tr><tr><td>Container image</td><td>egovio/stock:master-b912a1c</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Stock pod configuration

<table><thead><tr><th width="306.7890625">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>1</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>512Mi / 256Mi</td></tr><tr><td>JVM heap</td><td>-Xmx384m -Xms256m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Server-side search cap</td><td>SEARCH_API_LIMIT = 1000</td></tr><tr><td>Liveness / readiness probe</td><td>GET /stock/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Stock is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)     | Pods | CPU  | Memory | JVM heap  |
| ----------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov) | 1    | 500m | 1Gi    | -Xmx512m  |
| egov-idgen (egov)       | 2    | 500m | 1Gi    | -Xmx1024m |
| egov-user (egov)        | 3    | 350m | 768Mi  | -Xmx256m  |
| facility (health)       | 1    | 300m | 512Mi  | -Xmx256m  |
| health-project (health) | 4    | 300m | 1Gi    | -Xmx768m  |
| mdms-v2 (egov)          | 1    | 300m | 2Gi    | -Xmx1536m |
| product (health)        | 1    | 300m | 512Mi  | -Xmx384m  |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="188.859375">Endpoint</th><th width="150.2578125">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /stock/v1/bulk/_create</td><td>Asynchronous</td><td>Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue.</td></tr><tr><td>POST /stock/v1/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="240.65234375">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Project referenced</td><td>1c202363-34af-48da-8559-eddc7b64f21f</td></tr><tr><td>Product variants used</td><td>PVAR-2025-05-09-000150, PVAR-2025-05-15-000152, PVAR-2026-07-09-000215, PVAR-2026-07-14-000216</td></tr><tr><td>Quantities used</td><td>5, 10, 25</td></tr><tr><td>Bulk create payload</td><td>1 Stock item per call: referenceIdType PROJECT, transactionType DISPATCHED, transactionReason RECEIVED, senderType and receiverType STAFF</td></tr><tr><td>Bulk create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Search payload</td><td>Body filter {"Stock":{"referenceId":"&#x3C;projectId>"}}</td></tr><tr><td>Search distinct data rows</td><td>1, recycled across all threads</td></tr><tr><td>Bulk create response size</td><td>184 bytes per request</td></tr><tr><td>Search response size</td><td>46,044 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>20,394 rows matched the search filter</td></tr><tr><td>Table size</td><td>20,447 rows for this tenant</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="196.33203125">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Bulk create</td><td>10, 100, 500, 1,500, 2,250, 2,600, 3,000</td></tr><tr><td>Search</td><td>10, 100, 300, 400, 500</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 1.7 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.52 s | 0.52 s | 0.52 s | 0.52 s | 0.00    | 19.1/s     |
| 100   | Clean  | 1.95 s | 2.12 s | 2.21 s | 2.21 s | 0.00    | 44.9/s     |
| 500   | Clean  | 5.65 s | 7.12 s | 7.52 s | 7.60 s | 0.00    | 65.7/s     |
| 1,500 | Clean  | 9.59 s | 16.7 s | 17.4 s | 17.8 s | 0.00    | 81.1/s     |
| 2,250 | Clean  | 8.38 s | 14.3 s | 14.5 s | 16.5 s | 0.00    | 99.7/s     |
| 2,600 | Clean  | 8.59 s | 13.8 s | 14.2 s | 18.1 s | 0.00    | 140.5/s    |
| 3,000 | FAILED | 6.85 s | 10.9 s | 11.4 s | 12.0 s | 69.87   | 69.9/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 8.59 s  | 1,300              | 8.9 s   | 145.5/s                  |
| p90          | 13.8 s  | 2,340              | 14.2 s  | 164.7/s                  |
| p95          | 14.2 s  | 2,470              | 14.4 s  | 171.2/s                  |
| p99          | 18.1 s  | 2,574              | 18.3 s  | 140.3/s                  |
| All requests | 18.3 s  | 2,600              | 18.5 s  | 140.5/s                  |

<table><thead><tr><th width="274.15625">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>2,600 concurrent, 0 failures out of 2,600 samples</td></tr><tr><td>First failing level</td><td>3,000 concurrent, 69.87% error</td></tr><tr><td>Peak throughput at a clean level</td><td>140.5 req/s</td></tr><tr><td>Fastest single request</td><td>0.26 s</td></tr></tbody></table>

#### 6.2 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.95 s | 1.03 s | 1.04 s | 1.06 s | 0.00    | 9.4/s      |
| 100   | Clean  | 6.99 s | 9.84 s | 10.1 s | 10.3 s | 0.00    | 9.7/s      |
| 300   | Clean  | 13.2 s | 20.2 s | 20.6 s | 20.7 s | 0.00    | 14.3/s     |
| 400   | Clean  | 16.5 s | 26.9 s | 28.5 s | 28.6 s | 0.00    | 14.0/s     |
| 500   | FAILED | 22.0 s | 35.7 s | 36.6 s | 36.9 s | 1.20    | 13.2/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 16.5 s  | 200                | 16.5 s  | 12.1/s                   |
| p90          | 26.9 s  | 360                | 26.9 s  | 13.4/s                   |
| p95          | 28.5 s  | 380                | 28.5 s  | 13.3/s                   |
| p99          | 28.6 s  | 396                | 28.6 s  | 13.8/s                   |
| All requests | 28.6 s  | 400                | 28.6 s  | 14.0/s                   |

<table><thead><tr><th width="273.1796875">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>400 concurrent, 0 failures out of 400 samples</td></tr><tr><td>First failing level</td><td>500 concurrent, 1.20% error</td></tr><tr><td>Peak throughput at a clean level</td><td>14.3 req/s</td></tr><tr><td>Fastest single request</td><td>0.11 s</td></tr></tbody></table>

#### 6.3 Failure detail

<table><thead><tr><th width="120.1484375">Endpoint</th><th width="96.53515625">Users</th><th width="97.32421875">Error %</th><th width="90.50390625">Failed</th><th>Failure classes</th></tr></thead><tbody><tr><td>Bulk create</td><td>3,000</td><td>69.87</td><td>2,096</td><td>2,015 RemoteDisconnected, 81 IncompleteRead</td></tr><tr><td>Search</td><td>500</td><td>1.20</td><td>6</td><td>6 HTTP 400</td></tr></tbody></table>

Error returned by the service on failure:

<table><thead><tr><th width="138.4453125">Endpoint</th><th>Code</th><th>Message</th></tr></thead><tbody><tr><td>Search</td><td>QUERY_EXECUTION_ERROR</td><td>Database operation failed</td></tr></tbody></table>

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 0.52 s   | 19.1/s     |
| 100         | Pass                       | 2.21 s   | 44.9/s     |
| 500         | Pass                       | 7.52 s   | 65.7/s     |
| 1,500       | Pass                       | 17.4 s   | 81.1/s     |
| 2,250       | Pass                       | 14.5 s   | 99.7/s     |
| 2,600       | Pass — highest clean level | 14.2 s   | 140.5/s    |
| 3,000       | Fail — 69.87% error        | 11.4 s   | 69.9/s     |

#### 7.2 Search

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 1.04 s   | 9.4/s      |
| 100         | Pass                       | 10.1 s   | 9.7/s      |
| 300         | Pass                       | 20.6 s   | 14.3/s     |
| 400         | Pass — highest clean level | 28.5 s   | 14.0/s     |
| 500         | Fail — 1.20% error         | 36.6 s   | 13.2/s     |

### 8. Stress Test

| Measure                           | Bulk create      | Search      |
| --------------------------------- | ---------------- | ----------- |
| Highest clean concurrency         | 2,600            | 400         |
| First failing level               | 3,000 — 69.87%   | 500 — 1.20% |
| p95 at highest clean level        | 14.2 s           | 28.5 s      |
| Throughput at highest clean level | 140.5/s          | 14.0/s      |
| Failure class                     | Connection-level | HTTP 400    |

These runs were executed between 09:03–12:24 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                                  | Value                          |
| --------------------------------------- | ------------------------------ |
| Bulk create — highest clean concurrency | 2,600 (14.2s p95, 140.5 req/s) |
| Bulk create — first failing level       | 3,000 at 69.87% error          |
| Search — highest clean concurrency      | 400 (28.5s p95, 14.0 req/s)    |
| Search — first failing level            | 500 at 1.20% error             |
