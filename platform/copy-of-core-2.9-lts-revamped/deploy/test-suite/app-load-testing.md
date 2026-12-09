# App Load Testing

## k6 Methodology

### EC2 instances and resources used

* Load generator (k6 host):
* Application host (PGR stack)
* App host capacity used for test: `4 vCPU`, `8 GB RAM`

### Scenario profile

* Executor: `ramping-vus`
* Ramp-up: `1m` to `350` VUs
* Hold: `4m` at `350` VUs
* Ramp-down: `30s`
* Total duration: `5m30s`

### Lifecycle per iteration

* `POST /create`
* `POST /update` (`ASSIGN`)
* `POST /update` (`RESOLVE`)
* `GET /search?serviceRequestId=...`
* `serviceRequestId` extracted from create response and reused in downstream steps.

### k6 script behaviour

* Implemented lifecycle chaining with dynamic `serviceRequestId` extraction from `create`.
* Added per-step checks: `create`, `assign`, `resolve`, `search`.

### Load profiles used

* Multiple runs at `200`, `250`, `300`, `350` VUs.
* Typical stage pattern:
  * Ramp-up (`30s` or `1m`)
  * Hold (`4m` or `7m`)
  * Ramp-down (`30s`)
* Throughput was similar across profiles.

### Validation checks

* Step checks: `create`, `assign`, `resolve`, `search`

### Capacity note

* CPU saturation on the app EC2 was observed beyond approximately `400` VUs.

## Results

<figure><img src="../../.gitbook/assets/image (836).png" alt=""><figcaption></figcaption></figure>
