# Product Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="208.96875">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Product (product), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /product/v1/_create<br>POST /product/v1/_search</td></tr><tr><td>Container image</td><td>egovio/product:master-b912a1c</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Product pod configuration

<table><thead><tr><th width="275.234375">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>1</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>512Mi / 256Mi</td></tr><tr><td>JVM heap</td><td>-Xmx384m -Xms256m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Liveness / readiness probe</td><td>GET /product/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Product is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace) | Pods | CPU  | Memory | JVM heap  |
| ------------------- | ---- | ---- | ------ | --------- |
| egov-idgen (egov)   | 2    | 500m | 1Gi    | -Xmx1024m |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="259.5859375">Endpoint</th><th width="166.28125">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /product/v1/_create</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr><tr><td>POST /product/v1/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="241.96484375">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Create payload</td><td>1 Product per call: type, name, manufacturer</td></tr><tr><td>Create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Search payload</td><td>Body filter {"Product":{"type":"&#x3C;type>"}}</td></tr><tr><td>Search distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Create response size</td><td>594–615 bytes per request</td></tr><tr><td>Search response size</td><td>8,797–20,688 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>1 row returned; this endpoint does not report a total</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="185.14453125">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Create</td><td>10, 100, 500, 1,000, 1,250</td></tr><tr><td>Search</td><td>10, 100, 500, 1,000, 1,250, 1,500</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.7 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 1.32 s | 1.42 s | 1.42 s | 1.42 s | 0.00    | 7.1/s      |
| 100   | Clean  | 5.10 s | 5.82 s | 5.83 s | 5.83 s | 0.00    | 16.9/s     |
| 500   | Clean  | 14.6 s | 19.3 s | 19.6 s | 19.9 s | 0.00    | 25.1/s     |
| 1,000 | Clean  | 13.9 s | 21.2 s | 21.7 s | 22.0 s | 0.00    | 45.2/s     |
| 1,250 | FAILED | 2.46 s | 3.48 s | 3.60 s | 3.68 s | 92.32   | 25.7/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 13.9 s  | 500                | 13.9 s  | 35.9/s                   |
| p90          | 21.2 s  | 900                | 21.4 s  | 42.1/s                   |
| p95          | 21.7 s  | 950                | 21.8 s  | 43.6/s                   |
| p99          | 22.0 s  | 990                | 22.1 s  | 44.8/s                   |
| All requests | 22.1 s  | 1,000              | 22.1 s  | 45.2/s                   |

<table><thead><tr><th width="271.5859375">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>1,000 concurrent, 0 failures out of 1,000 samples</td></tr><tr><td>First failing level</td><td>1,250 concurrent, 92.32% error</td></tr><tr><td>Peak throughput at a clean level</td><td>45.2 req/s</td></tr><tr><td>Fastest single request</td><td>0.11 s</td></tr></tbody></table>

#### 6.2 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.50 s | 0.80 s | 0.80 s | 0.80 s | 0.00    | 12.5/s     |
| 100   | Clean  | 2.04 s | 2.57 s | 2.73 s | 2.75 s | 0.00    | 36.1/s     |
| 500   | Clean  | 6.33 s | 9.12 s | 9.37 s | 9.59 s | 0.00    | 51.3/s     |
| 1,000 | Clean  | 11.5 s | 16.4 s | 16.9 s | 17.2 s | 0.00    | 57.5/s     |
| 1,250 | Clean  | 8.72 s | 14.0 s | 14.4 s | 14.6 s | 0.00    | 85.0/s     |
| 1,500 | FAILED | 1.92 s | 3.02 s | 3.47 s | 3.73 s | 92.47   | 29.7/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 8.71 s  | 625                | 8.8 s   | 71.1/s                   |
| p90          | 14.0 s  | 1,125              | 14.1 s  | 79.9/s                   |
| p95          | 14.4 s  | 1,188              | 14.5 s  | 82.0/s                   |
| p99          | 14.6 s  | 1,238              | 14.7 s  | 84.3/s                   |
| All requests | 14.7 s  | 1,250              | 14.7 s  | 85.0/s                   |

<table><thead><tr><th width="284.27734375">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>1,250 concurrent, 0 failures out of 1,250 samples</td></tr><tr><td>First failing level</td><td>1,500 concurrent, 92.47% error</td></tr><tr><td>Peak throughput at a clean level</td><td>85.0 req/s</td></tr><tr><td>Fastest single request</td><td>0.18 s</td></tr></tbody></table>

#### 6.3 Failure detail

<table><thead><tr><th width="113.22265625">Endpoint</th><th width="106.5234375">Users</th><th width="100.078125">Error %</th><th width="102.8671875">Failed</th><th>Failure classes</th></tr></thead><tbody><tr><td>Create</td><td>1,250</td><td>92.32</td><td>1,154</td><td>1,146 RemoteDisconnected, 8 IncompleteRead</td></tr><tr><td>Search</td><td>1,500</td><td>92.47</td><td>1,387</td><td>1,382 RemoteDisconnected, 5 IncompleteRead</td></tr></tbody></table>

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Create

<table><thead><tr><th width="131.29296875">Concurrency</th><th width="236.4375">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>1.42 s</td><td>7.1/s</td></tr><tr><td>100</td><td>Pass</td><td>5.83 s</td><td>16.9/s</td></tr><tr><td>500</td><td>Pass</td><td>19.6 s</td><td>25.1/s</td></tr><tr><td>1,000</td><td>Pass — highest clean level</td><td>21.7 s</td><td>45.2/s</td></tr><tr><td>1,250</td><td>Fail — 92.32% error</td><td>3.60 s</td><td>25.7/s</td></tr></tbody></table>

#### 7.2 Search

<table><thead><tr><th width="142.42578125">Concurrency</th><th width="241.84375">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>0.80 s</td><td>12.5/s</td></tr><tr><td>100</td><td>Pass</td><td>2.73 s</td><td>36.1/s</td></tr><tr><td>500</td><td>Pass</td><td>9.37 s</td><td>51.3/s</td></tr><tr><td>1,000</td><td>Pass</td><td>16.9 s</td><td>57.5/s</td></tr><tr><td>1,250</td><td>Pass — highest clean level</td><td>14.4 s</td><td>85.0/s</td></tr><tr><td>1,500</td><td>Fail — 92.47% error</td><td>3.47 s</td><td>29.7/s</td></tr></tbody></table>

### 8. Stress Test

| Measure                           | Create           | Search           |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 1,000            | 1,250            |
| First failing level               | 1,250 — 92.32%   | 1,500 — 92.47%   |
| p95 at highest clean level        | 21.7 s           | 14.4 s           |
| Throughput at highest clean level | 45.2/s           | 85.0/s           |
| Failure class                     | Connection-level | Connection-level |

These runs executed between 09:35–12:36 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                             | Value                         |
| ---------------------------------- | ----------------------------- |
| Create — highest clean concurrency | 1,000 (21.7s p95, 45.2 req/s) |
| Create — first failing level       | 1,250 at 92.32% error         |
| Search — highest clean concurrency | 1,250 (14.4s p95, 85.0 req/s) |
| Search — first failing level       | 1,500 at 92.47% error         |
