# Latency Profile Report

## Latency Summary

| load_level | p50 | p95 | p99 | error_rate |
|------------|-----|-----|-----|------------|
| 1 | 20.29 | 36.24 | 46.65 | 0.67% |
| 5 | 6.15 | 31.19 | 34.59 | 0.67% |
| 10 | 15.92 | 41.43 | 61.08 | 1.00% |
| 25 | 60.88 | 221.11 | 341.47 | 1.33% |
| 50 | 89.56 | 135.94 | 138.87 | 0.67% |


## Latency vs Load

![Latency vs Load](charts/latency-vs-load.png)

## Latency Knee

The latency knee was identified at **load level 25**.

Criterion used:
The latency knee is defined as the first load level where the step-over-step
increase in **p95 latency** exceeds a derivative threshold of **100 ms**.

Observed p95 derivative at the knee:

**179.67 ms**

Since **179.67 ms > 100 ms**, load level **25**
is identified as the latency knee.

## Analysis

Latency remained relatively stable at lower load levels before increasing
significantly at load level **25**, indicating the point
where the service began experiencing substantially higher response times.

Error rates remained low across all load levels, suggesting that latency
degradation occurred before significant request failures were observed.

Percentiles were computed using
`statistics.quantiles(..., method="inclusive")`.

Note: p95 at load level 50 (135.94 ms) is lower than at load level 25 (221.11 ms),
which is non-monotonic. This pattern persisted after rerunning with a larger sample size,
suggesting it is not sampling noise but a real effect  possibly connection-pool
warm-up in httpx.AsyncClient at higher concurrency, or a server-side queuing/batching
behavior in the fixture API that improves throughput once a high level of concurrency
is sustained. This does not affect the knee identification, since the knee criterion
is based on the largest step-over-step derivative, which occurs at load level 25.
