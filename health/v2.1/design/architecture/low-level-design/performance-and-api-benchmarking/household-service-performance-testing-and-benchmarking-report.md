# Household Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="200.16015625">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Household (household), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /household/v1/bulk/_create<br>POST /household/v1/_search</td></tr><tr><td>Container image</td><td>egovio/household:master-b912a1c</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report contains only this service's measurements.

### 2. Test Environment

#### 2.1 Household pod configuration

<table><thead><tr><th width="277.52734375">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>1</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>400m / 50m</td></tr><tr><td>Memory limit / request</td><td>768Mi / 384Mi</td></tr><tr><td>JVM heap</td><td>-Xmx512m -Xms256m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Liveness / readiness probe</td><td>GET /household/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Household is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)        | Pods | CPU  | Memory | JVM heap  |
| -------------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov)    | 1    | 500m | 1Gi    | -Xmx512m  |
| egov-idgen (egov)          | 2    | 500m | 1Gi    | -Xmx1024m |
| health-individual (health) | 2    | 300m | 512Mi  | -Xmx384m  |
| mdms-v2 (egov)             | 1    | 300m | 2Gi    | -Xmx1536m |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="194.96484375">Endpoint</th><th width="151.6875">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /household/v1/bulk/_create</td><td>Asynchronous</td><td>Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue.</td></tr><tr><td>POST /household/v1/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="263.62890625">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Bulk create payload</td><td>1 Household per call: member count, household type, address locality code</td></tr><tr><td>Bulk create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Search payload</td><td>Body filter {"Household":{"boundaryCode":"&#x3C;code>"}}</td></tr><tr><td>Search distinct data rows</td><td>2, recycled across all threads</td></tr><tr><td>Bulk create response size</td><td>188 bytes per request</td></tr><tr><td>Search response size</td><td>49,396–49,621 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>5,391 rows matched the search filter</td></tr><tr><td>Table size</td><td>15,597 rows for this tenant</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="243.58984375">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Bulk create</td><td>10, 100, 500, 1,500, 2,250, 2,600, 3,000</td></tr><tr><td>Search</td><td>10, 100, 500, 1,000, 1,250, 1,500</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.9 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.95 s | 0.95 s | 0.95 s | 0.95 s | 0.00    | 10.5/s     |
| 100   | Clean  | 2.12 s | 2.90 s | 2.90 s | 2.92 s | 0.00    | 34.1/s     |
| 500   | Clean  | 9.00 s | 11.4 s | 11.4 s | 11.5 s | 0.00    | 42.9/s     |
| 1,500 | Clean  | 12.7 s | 20.7 s | 21.4 s | 21.6 s | 0.00    | 67.9/s     |
| 2,250 | Clean  | 8.96 s | 14.5 s | 18.3 s | 18.9 s | 0.00    | 70.3/s     |
| 2,600 | Clean  | 9.79 s | 15.2 s | 15.8 s | 16.4 s | 0.00    | 111.3/s    |
| 3,000 | FAILED | 9.01 s | 14.9 s | 15.8 s | 16.4 s | 57.20   | 76.1/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 9.78 s  | 1,300              | 10.2 s  | 128.1/s                  |
| p90          | 15.2 s  | 2,340              | 15.7 s  | 149.4/s                  |
| p95          | 15.8 s  | 2,470              | 16.4 s  | 150.5/s                  |
| p99          | 16.4 s  | 2,574              | 16.7 s  | 154.0/s                  |
| All requests | 22.8 s  | 2,600              | 23.4 s  | 111.3/s                  |

<table><thead><tr><th width="280.45703125">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>2,600 concurrent, 0 failures out of 2,600 samples</td></tr><tr><td>First failing level</td><td>3,000 concurrent, 57.20% error</td></tr><tr><td>Peak throughput at a clean level</td><td>111.3 req/s</td></tr><tr><td>Fastest single request</td><td>0.12 s</td></tr></tbody></table>

#### 6.2 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 1.19 s | 1.23 s | 1.23 s | 1.23 s | 0.00    | 8.1/s      |
| 100   | Clean  | 4.76 s | 6.52 s | 6.83 s | 6.87 s | 0.00    | 14.6/s     |
| 500   | Clean  | 10.7 s | 15.5 s | 15.8 s | 16.2 s | 0.00    | 30.4/s     |
| 1,000 | Clean  | 8.07 s | 14.1 s | 14.6 s | 15.1 s | 0.00    | 65.6/s     |
| 1,250 | Clean  | 10.1 s | 17.4 s | 18.1 s | 18.5 s | 0.00    | 66.5/s     |
| 1,500 | FAILED | 6.79 s | 12.0 s | 12.5 s | 13.0 s | 69.80   | 34.1/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 10.1 s  | 625                | 10.1 s  | 61.7/s                   |
| p90          | 17.4 s  | 1,125              | 17.6 s  | 63.9/s                   |
| p95          | 18.1 s  | 1,188              | 18.2 s  | 65.1/s                   |
| p99          | 18.5 s  | 1,238              | 18.7 s  | 66.2/s                   |
| All requests | 18.8 s  | 1,250              | 18.8 s  | 66.5/s                   |

<table><thead><tr><th width="276.12109375">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>1,250 concurrent, 0 failures out of 1,250 samples</td></tr><tr><td>First failing level</td><td>1,500 concurrent, 69.80% error</td></tr><tr><td>Peak throughput at a clean level</td><td>66.5 req/s</td></tr><tr><td>Fastest single request</td><td>0.28 s</td></tr></tbody></table>

#### 6.3 Failure detail

| Endpoint    | Users | Error % | Failed | Failure classes                             |
| ----------- | ----- | ------- | ------ | ------------------------------------------- |
| Bulk create | 3,000 | 57.20   | 1,716  | 1,666 RemoteDisconnected, 50 IncompleteRead |
| Search      | 1,500 | 69.80   | 1,047  | 1,047 RemoteDisconnected                    |

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 0.95 s   | 10.5/s     |
| 100         | Pass                       | 2.90 s   | 34.1/s     |
| 500         | Pass                       | 11.4 s   | 42.9/s     |
| 1,500       | Pass                       | 21.4 s   | 67.9/s     |
| 2,250       | Pass                       | 18.3 s   | 70.3/s     |
| 2,600       | Pass — highest clean level | 15.8 s   | 111.3/s    |
| 3,000       | Fail — 57.20% error        | 15.8 s   | 76.1/s     |

#### 7.2 Search

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 1.23 s   | 8.1/s      |
| 100         | Pass                       | 6.83 s   | 14.6/s     |
| 500         | Pass                       | 15.8 s   | 30.4/s     |
| 1,000       | Pass                       | 14.6 s   | 65.6/s     |
| 1,250       | Pass — highest clean level | 18.1 s   | 66.5/s     |
| 1,500       | Fail — 69.80% error        | 12.5 s   | 34.1/s     |

### 8. Stress Test

| Measure                           | Bulk create      | Search           |
| --------------------------------- | ---------------- | ---------------- |
| Highest clean concurrency         | 2,600            | 1,250            |
| First failing level               | 3,000 — 57.20%   | 1,500 — 69.80%   |
| p95 at highest clean level        | 15.8 s           | 18.1 s           |
| Throughput at highest clean level | 111.3/s          | 66.5/s           |
| Failure class                     | Connection-level | Connection-level |

These runs executed between 09:08–12:29 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                                  | Value                          |
| --------------------------------------- | ------------------------------ |
| Bulk create — highest clean concurrency | 2,600 (15.8s p95, 111.3 req/s) |
| Bulk create — first failing level       | 3,000 at 57.20% error          |
| Search — highest clean concurrency      | 1,250 (18.1s p95, 66.5 req/s)  |
| Search — first failing level            | 1,500 at 69.80% error          |
