# Performance Test Report

## Overview

This page reports the first round of load tests run on DIGIT 3.0 services. It gives the results for each service, the environment and method used, and the issues the tests found. It is for platform engineers, implementation partners and architects who need to size a deployment or judge where the platform's limits are.

{% hint style="info" %}
**Note:** These are round 1 results, measured on 29/10/2026, with reruns at lower load on 30/10/2026. The services ran as images built from `digit3` commit `7068862`. Expect the figures to change as the issues below are fixed.
{% endhint %}

Each service was load tested on its own for 5 minutes through the application programming interface (API) gateway (Kong), with its full authentication and authorisation chain. The test started at 1,500 concurrent virtual users (VUs). A service passed if fewer than 2% of its requests failed while all VUs were running.

<table><thead><tr><th width="236.234375">Outcome</th><th>Services</th></tr></thead><tbody><tr><td>Passed at 1,500 VUs (10)</td><td>individual, idgen, localization, boundary, workflow, filestore, account, billing, apportion, pg-service</td></tr><tr><td>Passed at reduced VUs (5)</td><td>registry (1,000), url-shortener (1,000), employee (1,000), otp (500), notify (300)</td></tr><tr><td>Failed (1)</td><td>mdms-v2: returned stale data after updates, at every load level tried</td></tr></tbody></table>

Key results:

* **The API gateway sets the ceiling, not the services.** All five services that needed reduced VUs failed at 1,500 VUs only because Kong rejected requests: the `token-revocation` plugin could not reach Redis. At lower concurrency the same services handled more traffic with almost no errors.
* **No service restarted or ran out of memory** during any run.
* **Throughput in steady state ranged from 426 to 2,505 requests per second (RPS) per service.** billing and pg-service were the slowest, because billing generates a Portable Document Format (PDF) file for every bill and receipt.

## Performance Testing Details

### Test Environment

<table><thead><tr><th width="150.68359375">Item</th><th>Value</th></tr></thead><tbody><tr><td>Host</td><td>One virtual machine with 8 virtual central processing units (vCPUs) and 32 GB of memory, running k3s. The load generator ran on the same machine.</td></tr><tr><td>Deployment</td><td>Each service deployed on its own (the per-service deployment shape), at images built from <code>digit3</code> commit <code>7068862</code></td></tr><tr><td>Database</td><td>PostgreSQL 18.6 with PostGIS 3.6, in the cluster</td></tr><tr><td>Resource limits</td><td>No central processing unit (CPU) limits on any pod. Memory limit of 1.5–2 gibibytes (GiB) per service.</td></tr><tr><td>Load tool</td><td>k6 v2.3.0</td></tr><tr><td>Run length</td><td>5 minutes per service: 30 seconds ramp up, 4 minutes steady, 30 seconds ramp down</td></tr></tbody></table>

{% hint style="info" %}
**Note:** mdms-v2 and notify are not part of the standard deployment shapes. They were deployed on their own for this test.
{% endhint %}

### Test Method

* **Load model.** Each VU sends its next request as soon as the previous one returns, with no pause. At 1,500 VUs, response times are therefore mostly time spent waiting in a queue. At 100 VUs, the same individual test gave 1,366 RPS with a 95th percentile response time of 112 ms.
* **Choosing the load.** The VU count was calibrated on individual runs with 3-minute runs at 100 to 1,600 VUs. 1,500 was the highest count with fewer than 2% errors. Services that failed at 1,500 VUs were rerun at lower counts until they passed.
* **Each iteration is a full lifecycle.** A VU creates a record, searches for it, reads it, updates it, confirms the new value and then deletes or deactivates it. Every read checks that it returned the new data, so no result comes from a warm cache. A successful response with old data counts as an error.
* **Searches look up the record just created.** Each iteration creates its record with a unique key (built from a new UUID) and then searches by that key: by ID, code, mobile number, tag and so on. Every search therefore asks for a different record, and each search matches one record. There is no separate create phase whose records are searched later, and no record is searched repeatedly across iterations. The exceptions are:
  * **otp:** each iteration reads the same three OTP configurations (`login`, `registration`, `transaction`). OTP generation was left out because it returned 503 in this environment.
  * **pg-service:** `gateway_search` returns the same gateway list every time. The transaction searches use the new bill's ID but return no rows, because no transaction is created (that needs a live Stripe key).
  * **workflow:** every search uses the same process code (`PERFWF2`) but filters on a unique `entityId`.
* **Data volume.** Each service started on a new, empty load-test tenant, so the tables held only the data the test itself wrote. account, url-shortener, workflow, mdms-v2, boundary, billing and pg-service keep their records, which adds up to tens of thousands of rows per run (for example, about 53,000 process instances for workflow and 21,000 hierarchies for boundary). individual, localisation, notify, idgen, employee, filestore and registry delete each record at the end of the iteration, so their tables stay close to empty.
* **What the search figures do not cover.** The search results are a best case: narrow lookups by a unique key on small tables. The tests did not measure searches against production-sized data, searches that match or page through many records, or repeated reads of popular records. Measuring those needs a data set loaded before the run and search-only scenarios that pick keys at random from it.
* **Full gateway chain.** Requests go through Kong's JSON Web Token (JWT) validation, `token-revocation` check (Redis), Keycloak role-based access control (RBAC) and header enrichment. apportion is the exception: billing calls it internally and it has no RBAC resources, so it was called directly.
* **Measurements.** Throughput, error rate and percentiles cover the 4-minute steady window. CPU and memory come from Prometheus over the same window.
* **Scripts and raw results.** The k6 scripts, the run scripts and the round 1 CSVs are in `perf-tests/`, with instructions for running a round.

### Results By Service

p50, p95 and p99 are the 50th, 95th and 99th percentile response times. "Failed requests" covers the whole run. "Error %" covers the steady window and decides pass or fail.

| Service         | Result                                  | VUs   | Steady RPS | Requests | Failed requests       | Error % | p50    | p95     | p99     | Max     |
| --------------- | --------------------------------------- | ----- | ---------- | -------- | --------------------- | ------- | ------ | ------- | ------- | ------- |
| `account`       | Passed                                  | 1,500 | 1,889      | 530,247  | 880                   | 0.07    | 583 ms | 1.00 s  | 1.34 s  | 51.58 s |
| `apportion`     | Passed (direct, not through Kong)       | 1,500 | 1,212      | 363,924  | 0                     | 0       | 1.23 s | 1.50 s  | 1.78 s  | 2.84 s  |
| `billing`       | Passed                                  | 1,500 | 426        | 128,179  | 0                     | 0       | 3.42 s | 4.96 s  | 5.71 s  | 8.75 s  |
| `boundary`      | Passed                                  | 1,500 | 1,109      | 340,715  | 647                   | 0.23    | 1.30 s | 2.00 s  | 2.41 s  | 3.32 s  |
| `employee`      | Passed at reduced VUs (3.80% at 1,500)  | 1,000 | 727        | 209,410  | 1,360                 | 0.57    | 1.30 s | 2.16 s  | 2.73 s  | 4.64 s  |
| `filestore`     | Passed                                  | 1,500 | 702        | 200,059  | 826                   | 0.49    | 1.19 s | 2.28 s  | 16.41 s | 62.18 s |
| `idgen`         | Passed                                  | 1,500 | 1,741      | 521,192  | 0                     | 0       | 811 ms | 1.25 s  | 1.57 s  | 2.45 s  |
| `individual`    | Passed                                  | 1,500 | 1,186      | 364,301  | 1,397                 | 0.49    | 1.18 s | 2.03 s  | 2.41 s  | 4.50 s  |
| `localization`  | Passed                                  | 1,500 | 1,305      | 392,590  | 31                    | 0.01    | 1.08 s | 1.79 s  | 2.16 s  | 3.70 s  |
| `mdms-v2`       | Failed (stale reads)                    | 1,500 | 818        | 246,539  | 0 (6,244 stale reads) | 2.45    | 1.81 s | 2.48 s  | 2.77 s  | 4.07 s  |
| `notify`        | Passed at reduced VUs (17.48% at 1,500) | 300   | 1,901      | 557,576  | 3                     | 0       | 144 ms | 237 ms  | 366 ms  | 1.13 s  |
| `otp`           | Passed at reduced VUs (30.16% at 1,500) | 500   | 2,505      | 749,939  | 0                     | 0       | 190 ms | 276 ms  | 327 ms  | 934 ms  |
| `pg-service`    | Passed                                  | 1,500 | 428        | 128,477  | 0                     | 0       | 9 ms   | 11.67 s | 13.34 s | 19.22 s |
| `registry`      | Passed at reduced VUs (12.44% at 1,500) | 1,000 | 1,539      | 474,915  | 2,437                 | 0.66    | 594 ms | 1.06 s  | 1.29 s  | 2.22 s  |
| `url-shortener` | Passed at reduced VUs (3.49% at 1,500)  | 1,000 | 1,206      | 361,398  | 0                     | 0       | 823 ms | 1.15 s  | 1.33 s  | 1.84 s  |
| `workflow`      | Passed                                  | 1,500 | 1,424      | 424,953  | 0                     | 0       | 1.02 s | 1.40 s  | 1.68 s  | 2.78 s  |

### Resource Usage By Service

CPU figures are in cores, averaged and at peak over the steady window. The machine has 8 cores in total.

| Service         | Service CPU avg / max | Service memory max (mebibytes, MiB) | PostgreSQL CPU avg / max | Kong CPU avg | Machine CPU avg / max |
| --------------- | --------------------- | ----------------------------------- | ------------------------ | ------------ | --------------------- |
| `account`       | 1.58 / 1.67           | 612                                 | 0.59 / 0.66              | 1.11         | 6.66 / 7.21           |
| `apportion`     | 1.14 / 1.24           | 835                                 | 0.63 / 0.72              | Not used     | 4.28 / 4.70           |
| `billing`       | 3.62 / 4.31           | 1,052                               | 0.62 / 0.73              | 0.38         | 6.97 / 7.15           |
| `boundary`      | 2.01 / 2.89           | 956                                 | 1.29 / 1.83              | 0.99         | 7.02 / 7.75           |
| `employee`      | 0.95 / 1.68           | 934                                 | 0.52 / 0.68              | 0.58         | 7.47 / 7.93           |
| `filestore`     | 0.87 / 1.09           | 777                                 | 0.53 / 0.62              | 0.67         | 7.27 / 7.91           |
| `idgen`         | 1.13 / 1.24           | 832                                 | 1.13 / 1.75              | 1.41         | 6.08 / 6.72           |
| `individual`    | 1.33 / 1.57           | 1,047                               | 0.75 / 0.95              | 1.20         | 6.51 / 7.19           |
| `localization`  | 2.12 / 2.46           | 980                                 | 0.49 / 0.60              | 1.00         | 6.46 / 6.87           |
| `mdms-v2`       | 0.77 / 1.09           | 819                                 | 3.57 / 4.53              | 0.64         | 7.21 / 7.64           |
| `notify`        | 1.40 / 1.59           | 746                                 | 0.69 / 0.84              | 1.18         | 6.50 / 7.00           |
| `otp`           | 1.04 / 1.15           | 722                                 | 0.36 / 0.42              | 1.58         | 5.60 / 5.93           |
| `pg-service`    | 0.15 / 0.17           | 645                                 | 0.45 / 0.57              | 0.35         | 6.79 / 7.28           |
| `registry`      | 1.26 / 1.47           | 990                                 | 1.01 / 1.35              | 1.31         | 6.31 / 6.74           |
| `url-shortener` | 0.63 / 0.71           | 755                                 | 1.77 / 2.15              | 0.95         | 7.07 / 7.32           |
| `workflow`      | 1.68 / 2.00           | 771                                 | 1.60 / 1.79              | 0.99         | 7.04 / 7.34           |

### Results By API

These are the per-operation figures from the same runs as Results by service, at the same VU counts. Operations are listed in the order a VU calls them in one iteration. The same endpoint can appear more than once. For example, a search before and after an update.

{% hint style="info" %}
**Note:** Each VU runs its service's operations one after another, so every operation in a service is called at the same rate: the service's iteration rate. The RPS column is therefore the operation's share of the service's throughput, not the most that endpoint can handle on its own. The per-operation response times and error rates are the figures to compare.
{% endhint %}

A few points stand out:

* **pg-service:** its own searches answer in about 5 ms at p50. The slow figures in the service results come from the billing calls it makes to set up each iteration (`demand_create`, `bill_generate`, about 10 s at p50).
* **filestore:** `upload` and `download` cause the long tail (p99 of 50 s and 60 s). The searches have a p99 of about 14 s.
* **employee:** `onboard` is the slowest operation (p50 1.62 s against about 1.3 s for the others).
* **url-shortener:** `redirect_cached` is no faster than `redirect_db` at this load.
* **mdms-v2:** shows 0% errors per operation because the stale reads that failed the service are counted by the lifecycle check, not as failed requests.

| Service         | VUs   | Operation                | Endpoint                                                 | RPS   | p50     | p95     | p99     | Error % |
| --------------- | ----- | ------------------------ | -------------------------------------------------------- | ----- | ------- | ------- | ------- | ------- |
| `account`       | 1,500 | `config_create`          | `POST /accounts/v3/config`                               | 315   | 692 ms  | 1.11 s  | 1.43 s  | 0.14    |
| `account`       | 1,500 | `config_search`          | `GET /accounts/v3/config`                                | 315   | 445 ms  | 699 ms  | 1.01 s  | 0       |
| `account`       | 1,500 | `config_update`          | `PUT /accounts/v3/config/{id}`                           | 315   | 690 ms  | 1.09 s  | 1.42 s  | 0.14    |
| `account`       | 1,500 | `config_search_updated`  | `GET /accounts/v3/config`                                | 315   | 445 ms  | 698 ms  | 996 ms  | 0       |
| `account`       | 1,500 | `config_deactivate`      | `PUT /accounts/v3/config/{id}`                           | 315   | 690 ms  | 1.10 s  | 1.41 s  | 0.11    |
| `account`       | 1,500 | `config_search_inactive` | `GET /accounts/v3/config?isActive=false`                 | 315   | 445 ms  | 698 ms  | 1.01 s  | 0       |
| `apportion`     | 1,500 | `apportion_bill`         | `POST /apportion/v3/bills`                               | 606   | 1.19 s  | 1.44 s  | 1.74 s  | 0       |
| `apportion`     | 1,500 | `apportion_demand`       | `POST /apportion/v3/demands`                             | 606   | 1.27 s  | 1.53 s  | 1.82 s  | 0       |
| `billing`       | 1,500 | `demand_create`          | `POST /billing/v3/demands`                               | 19.9  | 3.20 s  | 4.84 s  | 5.57 s  | 0       |
| `billing`       | 1,500 | `demand_search`          | `GET /billing/v3/demands`                                | 20.4  | 3.09 s  | 4.49 s  | 5.22 s  | 0       |
| `billing`       | 1,500 | `demand_get`             | `GET /billing/v3/demands/{id}`                           | 20.8  | 3.11 s  | 4.46 s  | 5.15 s  | 0       |
| `billing`       | 1,500 | `demand_update`          | `PUT /billing/v3/demands`                                | 21.2  | 3.39 s  | 4.79 s  | 5.55 s  | 0       |
| `billing`       | 1,500 | `demand_patch`           | `PATCH /billing/v3/demands/{id}`                         | 21.4  | 3.37 s  | 4.76 s  | 5.41 s  | 0       |
| `billing`       | 1,500 | `demand_get_updated`     | `GET /billing/v3/demands/{id}`                           | 21.4  | 3.38 s  | 4.72 s  | 5.36 s  | 0       |
| `billing`       | 1,500 | `bill_generate`          | `POST /billing/v3/bills/generate`                        | 21.2  | 3.60 s  | 5.10 s  | 5.71 s  | 0       |
| `billing`       | 1,500 | `bill_search`            | `GET /billing/v3/bills`                                  | 21.0  | 3.63 s  | 5.20 s  | 6.03 s  | 0       |
| `billing`       | 1,500 | `payment_validate`       | `POST /billing/v3/payments/validate`                     | 20.8  | 3.89 s  | 5.59 s  | 6.36 s  | 0       |
| `billing`       | 1,500 | `payment_create`         | `POST /billing/v3/payments`                              | 20.6  | 3.78 s  | 5.04 s  | 5.57 s  | 0       |
| `billing`       | 1,500 | `payment_search`         | `GET /billing/v3/payments`                               | 20.4  | 3.69 s  | 5.09 s  | 5.78 s  | 0       |
| `billing`       | 1,500 | `payment_get`            | `GET /billing/v3/payments/{id}`                          | 20.3  | 3.57 s  | 4.90 s  | 5.62 s  | 0       |
| `billing`       | 1,500 | `demand_create_b`        | `POST /billing/v3/demands`                               | 20.0  | 3.68 s  | 5.23 s  | 6.04 s  | 0       |
| `billing`       | 1,500 | `demand_freeze`          | `POST /billing/v3/demands/{id}/freeze`                   | 19.9  | 3.48 s  | 5.04 s  | 5.67 s  | 0       |
| `billing`       | 1,500 | `demand_get_frozen`      | `GET /billing/v3/demands/{id}`                           | 19.7  | 3.37 s  | 4.84 s  | 5.38 s  | 0       |
| `billing`       | 1,500 | `bill_generate_b`        | `POST /billing/v3/bills/generate`                        | 19.6  | 3.49 s  | 4.86 s  | 5.47 s  | 0       |
| `billing`       | 1,500 | `bill_cancel`            | `POST /billing/v3/bills/cancel`                          | 19.5  | 3.49 s  | 5.08 s  | 6.03 s  | 0       |
| `billing`       | 1,500 | `bill_search_cancelled`  | `GET /billing/v3/bills?status=CANCELLED`                 | 19.5  | 3.30 s  | 4.81 s  | 5.62 s  | 0       |
| `billing`       | 1,500 | `demand_create_c`        | `POST /billing/v3/demands`                               | 19.4  | 3.32 s  | 4.91 s  | 5.70 s  | 0       |
| `billing`       | 1,500 | `demand_cancel`          | `POST /billing/v3/demands/{id}/cancel`                   | 19.4  | 3.16 s  | 4.69 s  | 5.44 s  | 0       |
| `billing`       | 1,500 | `demand_get_cancelled`   | `GET /billing/v3/demands/{id}`                           | 19.3  | 3.02 s  | 4.49 s  | 5.24 s  | 0       |
| `boundary`      | 1,500 | `create_hierarchy`       | `POST /boundary/v3/hierarchy`                            | 69.5  | 1.31 s  | 2.02 s  | 2.44 s  | 0.19    |
| `boundary`      | 1,500 | `get_hierarchy`          | `GET /boundary/v3/hierarchy`                             | 69.4  | 1.28 s  | 1.96 s  | 2.38 s  | 0.28    |
| `boundary`      | 1,500 | `update_hierarchy`       | `PUT /boundary/v3/hierarchy/{id}`                        | 69.4  | 1.31 s  | 2.00 s  | 2.44 s  | 0.25    |
| `boundary`      | 1,500 | `get_hierarchy_updated`  | `GET /boundary/v3/hierarchy`                             | 69.3  | 1.27 s  | 1.98 s  | 2.41 s  | 0.28    |
| `boundary`      | 1,500 | `create_boundaries`      | `POST /boundary/v3/boundaries`                           | 69.6  | 1.30 s  | 1.99 s  | 2.41 s  | 0.23    |
| `boundary`      | 1,500 | `search_codes`           | `GET /boundary/v3/boundaries?codes=`                     | 69.5  | 1.27 s  | 1.96 s  | 2.40 s  | 0.25    |
| `boundary`      | 1,500 | `search_geo`             | `GET /boundary/v3/boundaries?latitude=&longitude=`       | 69.7  | 1.26 s  | 1.92 s  | 2.33 s  | 0.18    |
| `boundary`      | 1,500 | `update_boundary`        | `PUT /boundary/v3/boundaries/{id}`                       | 69.7  | 1.29 s  | 1.97 s  | 2.40 s  | 0.27    |
| `boundary`      | 1,500 | `search_updated`         | `GET /boundary/v3/boundaries?codes=`                     | 69.4  | 1.27 s  | 1.95 s  | 2.37 s  | 0.25    |
| `boundary`      | 1,500 | `create_relationship`    | `POST /boundary/v3/relationship`                         | 208   | 1.35 s  | 2.07 s  | 2.46 s  | 0.2     |
| `boundary`      | 1,500 | `relationship_parents`   | `GET /boundary/v3/relationship?includeParents=true`      | 69.0  | 1.30 s  | 2.01 s  | 2.42 s  | 0.23    |
| `boundary`      | 1,500 | `update_relationship`    | `PUT /boundary/v3/relationship/{id}`                     | 69.0  | 1.35 s  | 2.03 s  | 2.45 s  | 0.25    |
| `boundary`      | 1,500 | `relationship_tree`      | `GET /boundary/v3/relationship?includeChildren=true`     | 68.7  | 1.30 s  | 2.01 s  | 2.40 s  | 0.19    |
| `boundary`      | 1,500 | `relationship_geo`       | `GET /boundary/v3/relationship?latitude=&longitude=`     | 68.8  | 1.27 s  | 1.95 s  | 2.32 s  | 0.17    |
| `employee`      | 1,000 | `onboard`                | `POST /employee/v3/employees/onboard`                    | 49.2  | 1.62 s  | 2.69 s  | 3.61 s  | 0.67    |
| `employee`      | 1,000 | `search_code`            | `GET /employee/v3/employees?codes=`                      | 48.9  | 1.36 s  | 2.19 s  | 2.90 s  | 0.54    |
| `employee`      | 1,000 | `get_by_id`              | `GET /employee/v3/employees/{id}`                        | 48.9  | 1.33 s  | 2.16 s  | 2.62 s  | 0.64    |
| `employee`      | 1,000 | `patch`                  | `PATCH /employee/v3/employees/{id}`                      | 49.0  | 1.32 s  | 2.17 s  | 2.65 s  | 0.49    |
| `employee`      | 1,000 | `put`                    | `PUT /employee/v3/employees/{id}`                        | 48.8  | 1.32 s  | 2.13 s  | 2.56 s  | 0.55    |
| `employee`      | 1,000 | `get_updated`            | `GET /employee/v3/employees/{id}`                        | 48.5  | 1.28 s  | 2.08 s  | 2.62 s  | 0.58    |
| `employee`      | 1,000 | `jur_create`             | `POST /employee/v3/employees/{id}/jurisdictions`         | 48.5  | 1.28 s  | 2.08 s  | 2.59 s  | 0.58    |
| `employee`      | 1,000 | `jur_search`             | `GET /employee/v3/employees/{id}/jurisdictions`          | 48.4  | 1.26 s  | 2.09 s  | 2.64 s  | 0.73    |
| `employee`      | 1,000 | `jur_get`                | `GET /employee/v3/employees/{id}/jurisdictions/{jid}`    | 48.3  | 1.25 s  | 2.09 s  | 2.53 s  | 0.6     |
| `employee`      | 1,000 | `jur_update`             | `PUT /employee/v3/employees/{id}/jurisdictions/{jid}`    | 48.2  | 1.27 s  | 2.08 s  | 2.50 s  | 0.48    |
| `employee`      | 1,000 | `jur_get_updated`        | `GET /employee/v3/employees/{id}/jurisdictions/{jid}`    | 47.8  | 1.26 s  | 2.08 s  | 2.59 s  | 0.54    |
| `employee`      | 1,000 | `deactivate`             | `POST /employee/v3/employees/{id}/deactivate`            | 48.3  | 1.26 s  | 2.08 s  | 2.50 s  | 0.34    |
| `employee`      | 1,000 | `search_inactive`        | `GET /employee/v3/employees?isActive=false`              | 48.1  | 1.27 s  | 2.09 s  | 2.72 s  | 0.58    |
| `employee`      | 1,000 | `reactivate`             | `POST /employee/v3/employees/{id}/reactivate`            | 47.9  | 1.27 s  | 2.05 s  | 2.48 s  | 0.69    |
| `employee`      | 1,000 | `delete`                 | `DELETE /employee/v3/employees/{id}`                     | 48.0  | 1.29 s  | 2.10 s  | 2.62 s  | 0.52    |
| `filestore`     | 1,500 | `upload`                 | `POST /filestore/v3/files/upload`                        | 89.0  | 1.36 s  | 2.85 s  | 50.09 s | 0.64    |
| `filestore`     | 1,500 | `search_id`              | `GET /filestore/v3/files?fileStoreIds=`                  | 88.0  | 1.06 s  | 2.12 s  | 14.04 s | 0.38    |
| `filestore`     | 1,500 | `search_tag`             | `GET /filestore/v3/files?tag=`                           | 87.9  | 1.06 s  | 2.03 s  | 14.39 s | 0.45    |
| `filestore`     | 1,500 | `search_owner`           | `GET /filestore/v3/files?ownerIds=`                      | 87.9  | 1.06 s  | 2.02 s  | 14.13 s | 0.33    |
| `filestore`     | 1,500 | `download_urls`          | `GET /filestore/v3/files/download-urls`                  | 87.7  | 1.06 s  | 2.03 s  | 14.09 s | 0.32    |
| `filestore`     | 1,500 | `download`               | `GET /filestore/v3/files/{id}`                           | 87.5  | 1.57 s  | 2.73 s  | 59.59 s | 1.01    |
| `filestore`     | 1,500 | `delete`                 | `DELETE /filestore/v3/files/{id}`                        | 87.5  | 1.34 s  | 2.46 s  | 14.97 s | 0.44    |
| `filestore`     | 1,500 | `search_after_delete`    | `GET /filestore/v3/files?fileStoreIds=`                  | 86.9  | 1.06 s  | 1.94 s  | 11.46 s | 0.34    |
| `idgen`         | 1,500 | `create_template`        | `POST /idgen/v3/template`                                | 218   | 814 ms  | 1.25 s  | 1.57 s  | 0       |
| `idgen`         | 1,500 | `search_template`        | `GET /idgen/v3/template`                                 | 218   | 804 ms  | 1.24 s  | 1.55 s  | 0       |
| `idgen`         | 1,500 | `update_template`        | `PUT /idgen/v3/template`                                 | 218   | 814 ms  | 1.26 s  | 1.57 s  | 0       |
| `idgen`         | 1,500 | `search_updated`         | `GET /idgen/v3/template`                                 | 218   | 804 ms  | 1.24 s  | 1.55 s  | 0       |
| `idgen`         | 1,500 | `generate`               | `POST /idgen/v3/generate`                                | 218   | 815 ms  | 1.26 s  | 1.57 s  | 0       |
| `idgen`         | 1,500 | `generate_bulk`          | `POST /idgen/v3/generate/bulk`                           | 218   | 815 ms  | 1.26 s  | 1.57 s  | 0       |
| `idgen`         | 1,500 | `delete_template`        | `DELETE /idgen/v3/template`                              | 435   | 812 ms  | 1.26 s  | 1.58 s  | 0       |
| `individual`    | 1,500 | `create`                 | `POST /individuals/v3/individuals`                       | 133   | 1.17 s  | 2.07 s  | 2.46 s  | 0.88    |
| `individual`    | 1,500 | `search_mobile`          | `GET /individuals/v3/individuals?mobileNumber=`          | 132   | 1.19 s  | 2.04 s  | 2.41 s  | 0.47    |
| `individual`    | 1,500 | `search_individual_id`   | `GET /individuals/v3/individuals?individualId=`          | 132   | 1.19 s  | 2.03 s  | 2.43 s  | 0.47    |
| `individual`    | 1,500 | `exists`                 | `GET /individuals/v3/individuals/exists`                 | 132   | 1.17 s  | 2.00 s  | 2.36 s  | 0.47    |
| `individual`    | 1,500 | `get_by_id`              | `GET /individuals/v3/individuals/{id}`                   | 132   | 1.16 s  | 2.02 s  | 2.41 s  | 0.49    |
| `individual`    | 1,500 | `update`                 | `PUT /individuals/v3/individuals/{id}`                   | 132   | 1.23 s  | 2.08 s  | 2.49 s  | 0.47    |
| `individual`    | 1,500 | `search_updated`         | `GET /individuals/v3/individuals?mobileNumber=`          | 131   | 1.22 s  | 2.04 s  | 2.42 s  | 0.44    |
| `individual`    | 1,500 | `delete`                 | `DELETE /individuals/v3/individuals/{id}`                | 131   | 1.18 s  | 2.01 s  | 2.38 s  | 0.39    |
| `individual`    | 1,500 | `exists_after_delete`    | `GET /individuals/v3/individuals/exists`                 | 130   | 1.14 s  | 1.92 s  | 2.29 s  | 0.33    |
| `localization`  | 1,500 | `create`                 | `POST /localization/v3/messages`                         | 262   | 984 ms  | 1.52 s  | 1.81 s  | 0.02    |
| `localization`  | 1,500 | `search_module`          | `GET /localization/v3/messages?module=`                  | 261   | 1.01 s  | 1.55 s  | 1.84 s  | 0.03    |
| `localization`  | 1,500 | `update`                 | `PUT /localization/v3/messages`                          | 261   | 1.03 s  | 1.59 s  | 1.89 s  | 0       |
| `localization`  | 1,500 | `search_codes`           | `GET /localization/v3/messages?codes=`                   | 261   | 987 ms  | 1.56 s  | 1.81 s  | 0       |
| `localization`  | 1,500 | `delete`                 | `DELETE /localization/v3/messages`                       | 261   | 1.46 s  | 2.14 s  | 2.51 s  | 0       |
| `mdms-v2`       | 1,500 | `create`                 | `POST /mdms-v2/v2`                                       | 102   | 1.75 s  | 2.38 s  | 2.65 s  | 0       |
| `mdms-v2`       | 1,500 | `search_uid`             | `GET /mdms-v2/v2?uniqueIdentifiers=`                     | 102   | 1.84 s  | 2.52 s  | 2.81 s  | 0       |
| `mdms-v2`       | 1,500 | `search_id`              | `GET /mdms-v2/v2?ids=`                                   | 102   | 1.84 s  | 2.52 s  | 2.80 s  | 0       |
| `mdms-v2`       | 1,500 | `search_filter`          | `GET /mdms-v2/v2?code=`                                  | 102   | 1.91 s  | 2.59 s  | 2.90 s  | 0       |
| `mdms-v2`       | 1,500 | `update`                 | `PUT /mdms-v2/v2`                                        | 102   | 1.77 s  | 2.39 s  | 2.63 s  | 0       |
| `mdms-v2`       | 1,500 | `search_updated`         | `GET /mdms-v2/v2?uniqueIdentifiers=`                     | 102   | 1.79 s  | 2.47 s  | 2.76 s  | 0       |
| `mdms-v2`       | 1,500 | `deactivate`             | `PUT /mdms-v2/v2`                                        | 102   | 1.76 s  | 2.39 s  | 2.66 s  | 0       |
| `mdms-v2`       | 1,500 | `search_inactive`        | `GET /mdms-v2/v2?isActive=false`                         | 102   | 1.84 s  | 2.52 s  | 2.79 s  | 0       |
| `notify`        | 300   | `create_config`          | `POST /notify/v3/notification-configs`                   | 317   | 146 ms  | 239 ms  | 373 ms  | 0       |
| `notify`        | 300   | `search_config`          | `GET /notify/v3/notification-configs?templateCode=`      | 317   | 142 ms  | 234 ms  | 364 ms  | 0       |
| `notify`        | 300   | `get_config`             | `GET /notify/v3/notification-configs/{id}`               | 317   | 142 ms  | 234 ms  | 357 ms  | 0       |
| `notify`        | 300   | `update_config`          | `PUT /notify/v3/notification-configs/{id}`               | 317   | 146 ms  | 239 ms  | 370 ms  | 0       |
| `notify`        | 300   | `search_updated`         | `GET /notify/v3/notification-configs?tag=`               | 317   | 142 ms  | 234 ms  | 356 ms  | 0       |
| `notify`        | 300   | `delete_config`          | `DELETE /notify/v3/notification-configs/{id}`            | 317   | 146 ms  | 239 ms  | 371 ms  | 0       |
| `otp`           | 500   | `config_purpose`         | `GET /otp/v3/config?purpose=`                            | 1,252 | 190 ms  | 276 ms  | 327 ms  | 0       |
| `otp`           | 500   | `config_list`            | `GET /otp/v3/config`                                     | 1,252 | 190 ms  | 276 ms  | 327 ms  | 0       |
| `pg-service`    | 1,500 | `demand_create`          | `POST /billing/v3/demands`                               | 71.8  | 10.28 s | 13.00 s | 14.54 s | 0       |
| `pg-service`    | 1,500 | `bill_generate`          | `POST /billing/v3/bills/generate`                        | 71.3  | 10.20 s | 12.60 s | 14.09 s | 0       |
| `pg-service`    | 1,500 | `gateway_search`         | `GET /pg-service/gateway/v3/_search`                     | 71.3  | 5 ms    | 22 ms   | 37 ms   | 0       |
| `pg-service`    | 1,500 | `txn_search_bill`        | `GET /pg-service/transaction/v3/_search?billId=`         | 71.3  | 5 ms    | 20 ms   | 36 ms   | 0       |
| `pg-service`    | 1,500 | `txn_search_consumer`    | `GET /pg-service/transaction/v3/_search?consumerCode=`   | 71.3  | 5 ms    | 19 ms   | 34 ms   | 0       |
| `pg-service`    | 1,500 | `txn_search_user`        | `GET /pg-service/transaction/v3/_search?userUuid=`       | 71.3  | 4 ms    | 18 ms   | 32 ms   | 0       |
| `registry`      | 1,000 | `create`                 | `POST /registry/v3/{schema}/data`                        | 142   | 603 ms  | 1.09 s  | 1.43 s  | 0.95    |
| `registry`      | 1,000 | `search_contains`        | `POST /registry/v3/{schema}/data/_search`                | 140   | 598 ms  | 1.06 s  | 1.27 s  | 0.6     |
| `registry`      | 1,000 | `get_by_id`              | `GET /registry/v3/{schema}/data?id=`                     | 140   | 596 ms  | 1.07 s  | 1.28 s  | 0.57    |
| `registry`      | 1,000 | `field_exists`           | `POST /registry/v3/schema/{schema}/_isExist`             | 140   | 590 ms  | 1.04 s  | 1.26 s  | 0.67    |
| `registry`      | 1,000 | `exists`                 | `GET /registry/v3/{schema}/data/_exists`                 | 140   | 586 ms  | 1.04 s  | 1.30 s  | 0.79    |
| `registry`      | 1,000 | `get_by_registry_id`     | `GET /registry/v3/{schema}/data/_registry?history=false` | 140   | 587 ms  | 1.05 s  | 1.29 s  | 0.59    |
| `registry`      | 1,000 | `update`                 | `PUT /registry/v3/{schema}/data?id=`                     | 140   | 594 ms  | 1.06 s  | 1.28 s  | 0.85    |
| `registry`      | 1,000 | `search_updated`         | `POST /registry/v3/{schema}/data/_search`                | 139   | 593 ms  | 1.05 s  | 1.24 s  | 0.47    |
| `registry`      | 1,000 | `history`                | `GET /registry/v3/{schema}/data/_registry?history=true`  | 139   | 592 ms  | 1.05 s  | 1.27 s  | 0.61    |
| `registry`      | 1,000 | `delete`                 | `DELETE /registry/v3/{schema}/data/{id}`                 | 139   | 596 ms  | 1.06 s  | 1.27 s  | 0.65    |
| `registry`      | 1,000 | `exists_after_delete`    | `GET /registry/v3/{schema}/data/_exists`                 | 138   | 596 ms  | 1.05 s  | 1.28 s  | 0.5     |
| `url-shortener` | 1,000 | `shorten`                | `POST /url-shortener/v3/short-url`                       | 302   | 670 ms  | 922 ms  | 1.08 s  | 0       |
| `url-shortener` | 1,000 | `shorten_window`         | `POST /url-shortener/v3/short-url`                       | 301   | 682 ms  | 969 ms  | 1.12 s  | 0       |
| `url-shortener` | 1,000 | `redirect_cached`        | `GET /url-shortener/{key}`                               | 302   | 942 ms  | 1.24 s  | 1.42 s  | 0       |
| `url-shortener` | 1,000 | `redirect_db`            | `GET /url-shortener/{key}`                               | 302   | 912 ms  | 1.19 s  | 1.39 s  | 0       |
| `workflow`      | 1,500 | `submit`                 | `POST /workflow/v3/transition`                           | 178   | 1.01 s  | 1.37 s  | 1.63 s  | 0       |
| `workflow`      | 1,500 | `search`                 | `GET /workflow/v3/transition?history=false`              | 178   | 1.03 s  | 1.43 s  | 1.71 s  | 0       |
| `workflow`      | 1,500 | `count`                  | `GET /workflow/v3/transition/count`                      | 178   | 996 ms  | 1.36 s  | 1.62 s  | 0       |
| `workflow`      | 1,500 | `system_verify`          | `POST /workflow/v3/system/transition`                    | 178   | 1.01 s  | 1.36 s  | 1.64 s  | 0       |
| `workflow`      | 1,500 | `search_verified`        | `GET /workflow/v3/transition?history=false`              | 178   | 1.03 s  | 1.43 s  | 1.72 s  | 0       |
| `workflow`      | 1,500 | `reject`                 | `POST /workflow/v3/transition`                           | 178   | 1.01 s  | 1.37 s  | 1.63 s  | 0       |
| `workflow`      | 1,500 | `search_history`         | `GET /workflow/v3/transition?history=true`               | 178   | 1.06 s  | 1.50 s  | 1.78 s  | 0       |
| `workflow`      | 1,500 | `count_final`            | `GET /workflow/v3/transition/count`                      | 178   | 997 ms  | 1.38 s  | 1.64 s  | 0       |

## Related Pages

<table><thead><tr><th width="190.2890625">Page</th><th>Description</th></tr></thead><tbody><tr><td><a href="./">Test Suite</a></td><td>The functional end-to-end test suite for DIGIT 3.0</td></tr><tr><td><a href="app-load-testing.md">Load tests</a></td><td>The k6 scripts and run scripts behind this report, and the round 1 CSVs</td></tr><tr><td><a href="../../design/architecture/deployment-shapes.md">Deployment Shapes</a></td><td>How services are grouped for deployment, including the per-service shape</td></tr><tr><td><a href="../../design/services/kong-api-gateway.md">API Gateway (Kong)</a></td><td>The gateway and plugin chain every request passed through</td></tr><tr><td><a href="../../design/services/">Services</a></td><td>What each service does</td></tr></tbody></table>
