# Referral Management Service -Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="218.859375">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Referral Management (referralmanagement), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /referralmanagement/v1/bulk/_create</td></tr><tr><td>Container image</td><td>egovio/referralmanagement:master-b912a1c</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Referral Management pod configuration

<table><thead><tr><th width="293.328125">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>1</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>768Mi / 512Mi</td></tr><tr><td>JVM heap</td><td>-Xmx384m -Xms384m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Server-side search cap</td><td>SEARCH_API_LIMIT = 1000</td></tr><tr><td>Liveness / readiness probe</td><td>GET /referralmanagement/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Referral Management is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)             | Pods | CPU  | Memory | JVM heap  |
| ------------------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov)         | 1    | 500m | 1Gi    | -Xmx512m  |
| egov-idgen (egov)               | 2    | 500m | 1Gi    | -Xmx1024m |
| egov-location (egov)            | 1    | 200m | 512Mi  | -Xmx192m  |
| egov-user (egov)                | 3    | 350m | 768Mi  | -Xmx256m  |
| facility (health)               | 1    | 300m | 512Mi  | -Xmx256m  |
| health-individual (health)      | 2    | 300m | 512Mi  | -Xmx384m  |
| health-project (health)         | 4    | 300m | 1Gi    | -Xmx768m  |
| health-service-request (health) | 1    | 300m | 512Mi  | -Xmx256m  |
| household (health)              | 1    | 400m | 768Mi  | -Xmx512m  |
| mdms-v2 (egov)                  | 1    | 300m | 2Gi    | -Xmx1536m |
| product (health)                | 1    | 300m | 512Mi  | -Xmx384m  |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="206.67578125">Endpoint</th><th width="148.48828125">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /referralmanagement/v1/bulk/_create</td><td>Asynchronous</td><td>Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="276.87109375">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Bulk create payload</td><td>1 Referral per call: referrer id, FACILITY recipient, reason code</td></tr><tr><td>Bulk create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Bulk create response size</td><td>197 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Table size</td><td>2,746 rows for this tenant</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted.

### 5. Load Profile

<table><thead><tr><th width="211.48046875">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Bulk create</td><td>10, 100, 500, 1,000, 1,250, 1,500</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.8 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Bulk create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.74 s | 0.78 s | 0.78 s | 0.78 s | 0.00    | 12.8/s     |
| 100   | Clean  | 4.06 s | 4.83 s | 4.87 s | 4.88 s | 0.00    | 19.8/s     |
| 500   | Clean  | 11.2 s | 14.2 s | 14.5 s | 14.6 s | 0.00    | 34.0/s     |
| 1,000 | Clean  | 9.96 s | 15.4 s | 15.7 s | 16.6 s | 0.00    | 59.5/s     |
| 1,250 | Clean  | 11.4 s | 17.3 s | 18.5 s | 18.9 s | 0.00    | 65.4/s     |
| 1,500 | FAILED | 9.47 s | 13.2 s | 13.8 s | 14.3 s | 64.87   | 36.0/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 11.3 s  | 625                | 11.4 s  | 54.6/s                   |
| p90          | 17.3 s  | 1,125              | 17.4 s  | 64.7/s                   |
| p95          | 18.5 s  | 1,188              | 18.7 s  | 63.5/s                   |
| p99          | 18.9 s  | 1,238              | 19.1 s  | 64.8/s                   |
| All requests | 19.1 s  | 1,250              | 19.1 s  | 65.4/s                   |

<table><thead><tr><th width="273.93359375">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>1,250 concurrent, 0 failures out of 1,250 samples</td></tr><tr><td>First failing level</td><td>1,500 concurrent, 64.87% error</td></tr><tr><td>Peak throughput at a clean level</td><td>65.4 req/s</td></tr><tr><td>Fastest single request</td><td>0.25 s</td></tr></tbody></table>

#### 6.2 Failure detail

<table><thead><tr><th width="123.22265625">Endpoint</th><th width="98.4921875">Users</th><th width="110.5859375">Error %</th><th width="102.6640625">Failed</th><th>Failure classes</th></tr></thead><tbody><tr><td>Bulk create</td><td>1,500</td><td>64.87</td><td>973</td><td>926 RemoteDisconnected, 47 IncompleteRead</td></tr></tbody></table>

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Bulk create

<table><thead><tr><th width="145.296875">Concurrency</th><th width="233.65625">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>0.78 s</td><td>12.8/s</td></tr><tr><td>100</td><td>Pass</td><td>4.87 s</td><td>19.8/s</td></tr><tr><td>500</td><td>Pass</td><td>14.5 s</td><td>34.0/s</td></tr><tr><td>1,000</td><td>Pass</td><td>15.7 s</td><td>59.5/s</td></tr><tr><td>1,250</td><td>Pass — highest clean level</td><td>18.5 s</td><td>65.4/s</td></tr><tr><td>1,500</td><td>Fail — 64.87% error</td><td>13.8 s</td><td>36.0/s</td></tr></tbody></table>

### 8. Stress Test

| Measure                           | Bulk create      |
| --------------------------------- | ---------------- |
| Highest clean concurrency         | 1,250            |
| First failing level               | 1,500 — 64.87%   |
| p95 at highest clean level        | 18.5 s           |
| Throughput at highest clean level | 65.4/s           |
| Failure class                     | Connection-level |

These runs were executed between 09:35–12:34 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                                  | Value                         |
| --------------------------------------- | ----------------------------- |
| Bulk create — highest clean concurrency | 1,250 (18.5s p95, 65.4 req/s) |
| Bulk create — first failing level       | 1,500 at 64.87% error         |
