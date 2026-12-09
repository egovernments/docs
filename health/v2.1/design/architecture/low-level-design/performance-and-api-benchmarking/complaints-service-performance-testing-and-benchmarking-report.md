# Complaints Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="232.8984375">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Complaints (health-pgr-services), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /health-pgr-services/v2/request/_search</td></tr><tr><td>Container image</td><td>egovio/health-pgr-services:master-c5dff1d</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Complaints pod configuration

<table><thead><tr><th width="280.71875">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>1</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>512Mi / 256Mi</td></tr><tr><td>JVM heap</td><td>-Xmx512m -Xms256m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Liveness / readiness probe</td><td>GET /health-pgr-services/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Complaints is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)      | Pods | CPU   | Memory | JVM heap  |
| ------------------------ | ---- | ----- | ------ | --------- |
| boundary-service (egov)  | 1    | 500m  | 1Gi    | -Xmx512m  |
| egov-filestore (egov)    | 1    | 200m  | 512Mi  | -Xmx256m  |
| egov-idgen (egov)        | 2    | 500m  | 1Gi    | -Xmx1024m |
| egov-localization (egov) | 2    | 1200m | 4500Mi | -Xmx3072m |
| egov-location (egov)     | 1    | 200m  | 512Mi  | -Xmx192m  |
| egov-searcher (egov)     | 0    | 300m  | 512Mi  | -Xmx192m  |
| egov-user (egov)         | 3    | 350m  | 768Mi  | -Xmx256m  |
| egov-workflow-v2 (egov)  | 1    | 200m  | 512Mi  | -Xmx192m  |
| health-hrms (health)     | 2    | 300m  | 512Mi  | -Xmx384m  |
| mdms-v2 (egov)           | 1    | 300m  | 2Gi    | -Xmx1536m |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th>Endpoint</th><th width="173.578125">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /health-pgr-services/v2/request/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="264.0703125">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Search payload</td><td>Empty search criteria with a 50-row page size</td></tr><tr><td>Search response size</td><td>94,773 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>1 row returned; this endpoint does not report a total</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup, and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="172.03125">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Search</td><td>10, 100, 500, 600</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.2 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 2.26 s | 2.36 s | 2.39 s | 2.41 s | 0.00    | 4.1/s      |
| 100   | Clean  | 13.8 s | 16.0 s | 16.0 s | 16.1 s | 0.00    | 6.2/s      |
| 500   | Clean  | 61.7 s | 84.2 s | 84.6 s | 84.7 s | 0.00    | 5.9/s      |
| 600   | FAILED | 46.9 s | 69.0 s | 69.2 s | 69.4 s | 27.67   | 6.2/s      |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 61.7 s  | 250                | 61.7 s  | 4.1/s                    |
| p90          | 84.2 s  | 450                | 84.2 s  | 5.3/s                    |
| p95          | 84.6 s  | 475                | 84.6 s  | 5.6/s                    |
| p99          | 84.7 s  | 495                | 84.7 s  | 5.8/s                    |
| All requests | 84.7 s  | 500                | 84.7 s  | 5.9/s                    |

<table><thead><tr><th width="292.84765625">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>500 concurrent, 0 failures out of 500 samples</td></tr><tr><td>First failing level</td><td>600 concurrent, 27.67% error</td></tr><tr><td>Peak throughput at a clean level</td><td>6.2 req/s</td></tr><tr><td>Fastest single request</td><td>1.75 s</td></tr></tbody></table>

#### 6.2 Failure detail

| Endpoint | Users | Error % | Failed | Failure classes |
| -------- | ----- | ------- | ------ | --------------- |
| Search   | 600   | 27.67   | 166    | 166 HTTP 400    |

Error returned by the service on failure:

<table><thead><tr><th width="126.6015625">Endpoint</th><th width="243.484375">Code</th><th>Message</th></tr></thead><tbody><tr><td>Search</td><td>An unhandled exception occurred on the server</td><td>{"ResponseInfo":null,"Errors":[{"id":"NullPointerException","parentId":null,"cod</td></tr></tbody></table>

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Search

| Concurrency | Result                     | p95 (ms) | Throughput |
| ----------- | -------------------------- | -------- | ---------- |
| 10          | Pass                       | 2.39 s   | 4.1/s      |
| 100         | Pass                       | 16.0 s   | 6.2/s      |
| 500         | Pass — highest clean level | 84.6 s   | 5.9/s      |
| 600         | Fail — 27.67% error        | 69.2 s   | 6.2/s      |

### 8. Stress Test

| Measure                           | Search       |
| --------------------------------- | ------------ |
| Highest clean concurrency         | 500          |
| First failing level               | 600 — 27.67% |
| p95 at highest clean level        | 84.6 s       |
| Throughput at highest clean level | 5.9/s        |
| Failure class                     | HTTP 400     |

These runs were executed between 09:46–12:48 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                             | Value                      |
| ---------------------------------- | -------------------------- |
| Search — highest clean concurrency | 500 (84.6s p95, 5.9 req/s) |
| Search — first failing level       | 600 at 27.67% error        |
