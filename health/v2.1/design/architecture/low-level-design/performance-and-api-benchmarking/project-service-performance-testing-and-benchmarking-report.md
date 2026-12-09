# Project Service - Performance Testing & Benchmarking Report

### 1. Document Information

<table><thead><tr><th width="209.44921875">Field</th><th>Details</th></tr></thead><tbody><tr><td>Product</td><td>DIGIT HCM</td></tr><tr><td>Service under test</td><td>Project (health-project), namespace "health"</td></tr><tr><td>Endpoints under test</td><td>POST /health-project/v1/_create<br>POST /health-project/v1/_search<br>POST /health-project/staff/v1/bulk/_create</td></tr><tr><td>Container image</td><td>egovio/health-project:master-perf-2d35084</td></tr><tr><td>Environment</td><td>unified-dev (AWS EKS), tenant "dev"</td></tr><tr><td>Test date</td><td>18 August 2026</td></tr><tr><td>Purpose</td><td>Establish how many concurrent requests a single pod absorbs before it rejects them, and how latency behaves up to that point</td></tr><tr><td>Prepared By</td><td>HCM Engineering Team</td></tr><tr><td>Release</td><td>HCM v2.1</td></tr></tbody></table>

Metric definitions, the test method and a glossary of terms are in the Common Reference document. This report carries only this service's measurements.

### 2. Test Environment

#### 2.1 Project pod configuration

<table><thead><tr><th width="294.08984375">Component</th><th>Configuration</th></tr></thead><tbody><tr><td>Cloud provider / orchestration</td><td>AWS, Amazon EKS (unified-dev cluster)</td></tr><tr><td>Namespace</td><td>health</td></tr><tr><td>Replicas</td><td>4</td></tr><tr><td>Horizontal Pod Autoscaler</td><td>Not configured</td></tr><tr><td>CPU limit / request</td><td>300m / 50m</td></tr><tr><td>Memory limit / request</td><td>1Gi / 512Mi</td></tr><tr><td>JVM heap</td><td>-Xmx768m -Xms384m</td></tr><tr><td>Tomcat max threads</td><td>10</td></tr><tr><td>Tomcat max connections</td><td>500</td></tr><tr><td>DB pool (Hikari maximum-pool-size)</td><td>2</td></tr><tr><td>DB pool initial size</td><td>1</td></tr><tr><td>Database</td><td>PostgreSQL (shared unified-dev instance)</td></tr><tr><td>Redis cache</td><td>redis.backbone:6379, TTL 60s</td></tr><tr><td>Server-side search cap</td><td>SEARCH_API_LIMIT = 1000</td></tr><tr><td>Liveness / readiness probe</td><td>GET /health-project/health — failureThreshold 5, period 60s / 30s, timeout 3s</td></tr></tbody></table>

#### 2.2 Dependent service configurations

Project is wired to call the services below. Their own pod sizing is listed because a downstream limit constrains this service regardless of how it is configured itself. All values were read from the live cluster.

| Service (namespace)        | Pods | CPU  | Memory | JVM heap  |
| -------------------------- | ---- | ---- | ------ | --------- |
| boundary-service (egov)    | 1    | 500m | 1Gi    | -Xmx512m  |
| egov-idgen (egov)          | 2    | 500m | 1Gi    | -Xmx1024m |
| egov-location (egov)       | 1    | 200m | 512Mi  | -Xmx192m  |
| egov-user (egov)           | 3    | 350m | 768Mi  | -Xmx256m  |
| facility (health)          | 1    | 300m | 512Mi  | -Xmx256m  |
| health-individual (health) | 2    | 300m | 512Mi  | -Xmx384m  |
| household (health)         | 1    | 400m | 768Mi  | -Xmx512m  |
| mdms-v2 (egov)             | 1    | 300m | 2Gi    | -Xmx1536m |
| product (health)           | 1    | 300m | 512Mi  | -Xmx384m  |

Same for every service above: Tomcat max threads 10, Tomcat max connections 500, Hikari pool 2.

### 3. Test Scope

<table><thead><tr><th width="234.8359375">Endpoint</th><th width="150.23046875">Type</th><th>Behaviour</th></tr></thead><tbody><tr><td>POST /health-project/v1/_create</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr><tr><td>POST /health-project/v1/_search</td><td>Synchronous</td><td>Response returns inline. Figures measure full request cost.</td></tr><tr><td>POST /health-project/staff/v1/bulk/_create</td><td>Asynchronous</td><td>Validates synchronously, returns 202 Accepted, produces to Kafka. Figures measure accept capacity — validation plus enqueue.</td></tr></tbody></table>

### 4. Test Data

<table><thead><tr><th width="292.484375">Item</th><th>Value</th></tr></thead><tbody><tr><td>Tenant</td><td>dev</td></tr><tr><td>Create payload</td><td>1 Project per call: name, project type, start and end dates</td></tr><tr><td>Create distinct data rows</td><td>4, recycled across all threads</td></tr><tr><td>Search payload</td><td>Body filter {"Projects":[{"id":"&#x3C;projectId>"}]}</td></tr><tr><td>Search distinct data rows</td><td>1, recycled across all threads</td></tr><tr><td>Staff bulk create payload</td><td>1 ProjectStaff link per call: a fixed projectId and a distinct userId</td></tr><tr><td>Staff bulk create distinct data rows</td><td>750, recycled across all threads</td></tr><tr><td>Create response size</td><td>932–933 bytes per request</td></tr><tr><td>Search response size</td><td>5,615 bytes per request</td></tr><tr><td>Staff bulk create response size</td><td>199 bytes per request</td></tr><tr><td>Auth token</td><td>One pre-fetched token shared by every thread</td></tr><tr><td>Dataset the search ran against</td><td>1 row matched the search filter (lookup by id)</td></tr></tbody></table>

Row counts were read from this service's own search API on 20 August, two days after the runs, so they include rows the create tests inserted. A search that matches one row is an indexed lookup and its figures should not be read as the cost of a broad search; one that matches thousands is scanning and filtering real volume.

### 5. Load Profile

<table><thead><tr><th width="252.9453125">Endpoint</th><th>Concurrency levels tested</th></tr></thead><tbody><tr><td>Create</td><td>10, 100, 500, 600, 750</td></tr><tr><td>Search</td><td>10, 100</td></tr><tr><td>Staff bulk create</td><td>10, 100, 500, 1,500</td></tr></tbody></table>

One request per thread, so samples equal threads on every row. All threads for a level are released simultaneously; observed thread-start span was 0.0 to 0.8 seconds.

### 6. Benchmark Metrics

Latency is shown in seconds, measured client-side, computed from the raw sample logs.

Each endpoint was measured on its own. Only one endpoint carried load at any moment and only one concurrency level ran at a time, so these figures are not influenced by traffic to the service's other endpoints. Within a level, every request is concurrent: all threads are released together and each sends one request.

#### 6.1 Create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.97 s | 1.12 s | 1.12 s | 1.12 s | 0.00    | 8.9/s      |
| 100   | Clean  | 6.02 s | 6.75 s | 6.94 s | 6.95 s | 0.00    | 14.4/s     |
| 500   | Clean  | 20.5 s | 26.6 s | 26.9 s | 27.1 s | 0.00    | 18.4/s     |
| 600   | Clean  | 14.6 s | 21.2 s | 21.6 s | 21.8 s | 0.00    | 27.2/s     |
| 750   | FAILED | 11.7 s | 14.5 s | 14.8 s | 15.2 s | 87.07   | 6.3/s      |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 14.6 s  | 300                | 14.7 s  | 20.4/s                   |
| p90          | 21.2 s  | 540                | 21.2 s  | 25.4/s                   |
| p95          | 21.6 s  | 570                | 21.6 s  | 26.3/s                   |
| p99          | 21.8 s  | 594                | 21.9 s  | 27.1/s                   |
| All requests | 21.9 s  | 600                | 22.0 s  | 27.2/s                   |

<table><thead><tr><th width="294.79296875">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>600 concurrent, 0 failures out of 600 samples</td></tr><tr><td>First failing level</td><td>750 concurrent, 87.07% error</td></tr><tr><td>Peak throughput at a clean level</td><td>27.2 req/s</td></tr><tr><td>Fastest single request</td><td>0.82 s</td></tr></tbody></table>

#### 6.2 Search

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 8.69 s | 9.01 s | 9.02 s | 9.02 s | 0.00    | 1.1/s      |
| 100   | Clean  | 34.5 s | 38.5 s | 38.8 s | 39.1 s | 0.00    | 2.5/s      |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 34.4 s  | 50                 | 34.4 s  | 1.5/s                    |
| p90          | 38.5 s  | 90                 | 38.5 s  | 2.3/s                    |
| p95          | 38.8 s  | 95                 | 38.8 s  | 2.4/s                    |
| p99          | 39.1 s  | 99                 | 39.2 s  | 2.5/s                    |
| All requests | 39.3 s  | 100                | 39.3 s  | 2.5/s                    |

<table><thead><tr><th width="283.4765625">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>100 concurrent, 0 failures out of 100 samples</td></tr><tr><td>First failing level</td><td>Not reached up to 100 concurrent</td></tr><tr><td>Peak throughput at a clean level</td><td>2.5 req/s</td></tr><tr><td>Fastest single request</td><td>5.53 s</td></tr></tbody></table>

#### 6.3 Staff bulk create

| Users | Result | p50    | p90    | p95    | p99    | Error % | Throughput |
| ----- | ------ | ------ | ------ | ------ | ------ | ------- | ---------- |
| 10    | Clean  | 0.36 s | 0.51 s | 0.51 s | 0.51 s | 0.00    | 19.6/s     |
| 100   | Clean  | 1.42 s | 1.62 s | 1.63 s | 1.63 s | 0.00    | 61.3/s     |
| 500   | Clean  | 3.01 s | 5.51 s | 5.71 s | 5.81 s | 0.00    | 85.4/s     |
| 1,500 | Clean  | 9.49 s | 15.3 s | 15.7 s | 16.2 s | 0.00    | 91.7/s     |

Latency and throughput are computed from successful requests only. A failed request still has a response time, so counting failures would make a failing level look faster and busier than a clean one. Error % is over all requests.

Throughput at each percentile — the rate achieved up to that point in the run. See the Common Reference document for how to read it.

| Percentile   | Latency | Requests completed | Elapsed | Throughput to that point |
| ------------ | ------- | ------------------ | ------- | ------------------------ |
| p50          | 9.49 s  | 750                | 9.6 s   | 77.9/s                   |
| p90          | 15.3 s  | 1,350              | 15.5 s  | 86.9/s                   |
| p95          | 15.7 s  | 1,425              | 15.9 s  | 89.4/s                   |
| p99          | 16.2 s  | 1,485              | 16.3 s  | 91.3/s                   |
| All requests | 16.3 s  | 1,500              | 16.4 s  | 91.7/s                   |

<table><thead><tr><th width="277.31640625">Measure</th><th>Value</th></tr></thead><tbody><tr><td>Highest clean level</td><td>1,500 concurrent, 0 failures out of 1,500 samples</td></tr><tr><td>First failing level</td><td>Not reached up to 1,500 concurrent</td></tr><tr><td>Peak throughput at a clean level</td><td>91.7 req/s</td></tr><tr><td>Fastest single request</td><td>0.36 s</td></tr></tbody></table>

#### 6.4 Failure detail

<table><thead><tr><th width="114.4296875">Endpoint</th><th width="109.2734375">Users</th><th width="100.53515625">Error %</th><th width="92.4609375">Failed</th><th>Failure classes</th></tr></thead><tbody><tr><td>Create</td><td>750</td><td>87.07</td><td>653</td><td>640 RemoteDisconnected, 13 IncompleteRead</td></tr></tbody></table>

HTTP codes are responses returned by the service. RemoteDisconnected, IncompleteRead and similar are connection-level failures, which the sample log cannot separate from a failure of the port-forward tunnel used to reach the pod.

### 7. Scalability Results

Pass means zero failed samples at that concurrency.

#### 7.1 Create

<table><thead><tr><th width="128.359375">Concurrency</th><th width="233.90234375">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>1.12 s</td><td>8.9/s</td></tr><tr><td>100</td><td>Pass</td><td>6.94 s</td><td>14.4/s</td></tr><tr><td>500</td><td>Pass</td><td>26.9 s</td><td>18.4/s</td></tr><tr><td>600</td><td>Pass — highest clean level</td><td>21.6 s</td><td>27.2/s</td></tr><tr><td>750</td><td>Fail — 87.07% error</td><td>14.8 s</td><td>6.3/s</td></tr></tbody></table>

#### 7.2 Search

<table><thead><tr><th width="140.10546875">Concurrency</th><th width="230.2421875">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>9.02 s</td><td>1.1/s</td></tr><tr><td>100</td><td>Pass — highest clean level</td><td>38.8 s</td><td>2.5/s</td></tr></tbody></table>

#### 7.3 Staff bulk create

<table><thead><tr><th width="127.1953125">Concurrency</th><th width="234.87109375">Result</th><th>p95 (ms)</th><th>Throughput</th></tr></thead><tbody><tr><td>10</td><td>Pass</td><td>0.51 s</td><td>19.6/s</td></tr><tr><td>100</td><td>Pass</td><td>1.63 s</td><td>61.3/s</td></tr><tr><td>500</td><td>Pass</td><td>5.71 s</td><td>85.4/s</td></tr><tr><td>1,500</td><td>Pass — highest clean level</td><td>15.7 s</td><td>91.7/s</td></tr></tbody></table>

### 8. Stress Test

| Measure                           | Create           | Search             | Staff bulk create    |
| --------------------------------- | ---------------- | ------------------ | -------------------- |
| Highest clean concurrency         | 600              | 100                | 1,500                |
| First failing level               | 750 — 87.07%     | Not reached to 100 | Not reached to 1,500 |
| p95 at highest clean level        | 21.6 s           | 38.8 s             | 15.7 s               |
| Throughput at highest clean level | 27.2/s           | 2.5/s              | 91.7/s               |
| Failure class                     | Connection-level | —                  | —                    |

These runs executed between 09:29–12:33 UTC on 18 August 2026. The pod reports 0 restarts. The pod was ready on completion.

### 9. Notes on Data Validity

All latency, percentile, throughput and error-rate figures were computed directly from the raw sample logs produced by each run. Failure classes, counts and response bodies come from those same logs. Pod and dependent-service configuration was read from the live cluster. Request payloads, filters and paths come from the test plans and their data files.

These figures supersede any earlier reporting for this service. Earlier runs were executed against a different container build and, on the gateway route, blended the login call into the service figures.

### 10. Conclusion

| Result                                        | Value                              |
| --------------------------------------------- | ---------------------------------- |
| Create — highest clean concurrency            | 600 (21.6s p95, 27.2 req/s)        |
| Create — first failing level                  | 750 at 87.07% error                |
| Search — highest clean concurrency            | 100 (38.8s p95, 2.5 req/s)         |
| Search — first failing level                  | not reached up to 100 concurrent   |
| Staff bulk create — highest clean concurrency | 1,500 (15.7s p95, 91.7 req/s)      |
| Staff bulk create — first failing level       | not reached up to 1,500 concurrent |
