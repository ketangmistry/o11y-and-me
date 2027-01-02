*[Observability & Me](../README.md) › [Chapter 7: Telemetry Sampling](./README.md) › Section 7.3*

# `sample_rate` Math and Statistical Pitfalls

Once you sample telemetry—especially with **tail-based** or **dynamic** sampling where different requests are kept at different rates—the stored dataset is no longer a literal count of production traffic. Understanding `sample_rate` weighting (and where weighting breaks down) prevents misleading dashboards and false incident conclusions.

---

## 1. Probability vs. `sample_rate` (The Multiplier)

Teams routinely confuse the two conventions:

- **Sampling probability (`p`):** the fraction of events kept (for example, `0.05` = `5%`).
- **`sample_rate` (`R`, or OpenTelemetry's *adjusted count*):** how many real events each kept event represents:

```text
R = 1 / p
```

Examples:
- Keep **`5%`** of routine `200 OK` requests → `sample_rate = 20` (each retained event stands in for ~20 real requests).
- Keep **`100%`** of errors or slow outliers → `sample_rate = 1`.

### Multi-Stage (Hybrid) Sampling Multiplies
When sampling happens at more than one stage—such as coarse head sampling at the edge followed by tail sampling at a collector—the effective weights multiply:

```text
R_total = R_head × R_tail
```

For example, head sampling at `20%` (`R_head = 5`) followed by tail sampling routine traffic at `5%` (`R_tail = 20`) produces:

```text
R_total = 5 × 20 = 100   (1% effective retention)
```

> **Subtle trap:** Errors kept at `100%` at the tail (`R_tail = 1`) still carry `R_total = 5 × 1 = 5`, **not** `1`, because `80%` of errors were already dropped at the head.

---

## 2. Why Unweighted Queries Lie (Worked Example)

Suppose a service handles **1,010 real requests**:
- **1,000** fast `200 OK` requests (`50 ms`), tail-sampled at **`5%`** (`sample_rate = 20`) → **50** events stored.
- **10** slow `500` errors (`2,000 ms`), tail-sampled at **`100%`** (`sample_rate = 1`) → **10** events stored.

Compare ground truth against naive unweighted queries on the **60** stored events versus `sample_rate`-weighted queries:

| Metric | Ground Truth (1,010 reqs) | Unweighted Query (60 stored) | Weighted by `sample_rate` (`R_i`) |
| :--- | :--- | :--- | :--- |
| **Total Count** | `1,010` | `60` *(17× too low)* | `sum(R_i) = (50 × 20) + (10 × 1) = 1,010` |
| **Error Rate** | `0.99%` | `16.7%` *(**17× inflated**)* | `sum_err(R_i) / sum_all(R_i) = 10 / 1,010 = 0.99%` |
| **Mean Latency** | `69.3 ms` | `375 ms` *(**5.4× inflated**)* | `sum(x_i × R_i) / sum(R_i) = (50,000 + 20,000) / 1,010 = 69.3 ms` |

For **weighted percentiles** (`p50`, `p95`, `p99`), each retained event contributes `R_i` virtual copies to the empirical distribution before selecting the quantile.

---

## 3. Five Statistical Pitfalls (Even When You Weight Properly)

### 1. Backends That Silently Ignore `sample_rate`
- Sampling-native backends (such as Honeycomb, or explicit `SUM(sample_rate)` queries in ClickHouse) weight events automatically.
- Traditional log/trace UIs and naive SQL (`COUNT(*)`, `AVG(duration)`) do **not**. During an incident, engineers instinctively run `COUNT(*)` against tail-sampled events and misread error rates or latencies by `10×–20×`.

### 2. Small-Sample Variance ("Spiky Phantom" Traffic on Low-RPS Endpoints)
- Statistical precision depends on the number of **kept samples (`k`)**, with relative error scaling roughly as `1 / √k`—not on the raw traffic volume.
- If a quiet endpoint receives `20 req/min` and is flat head-sampled at `1%` (`R = 100`), most minutes capture `0` events (`0 req/min`), then one minute catches a single event and spikes to `100 req/min` (`5×` reality).
- **Fix:** Use **dynamic or reservoir sampling** (keep at least *N* events/sec per `(service, route)` key) so low-volume endpoints remain at `R = 1`.

### 3. Broken `COUNT(DISTINCT ...)` (Unique Users, Tenants, or Impacted Customers)
- You **cannot** multiply `COUNT(DISTINCT user_id)` by `sample_rate`.
- A heavy user making `500` requests is almost guaranteed to appear in a `5%` sample, whereas a user making `1` request has only a `5%` chance of appearing. Naive scaling wildly distorts unique cardinality.
- **Fix:** Do not compute unique impacted users or DAU/MAU from sampled telemetry—use pre-sampling metrics/HyperLogLog or authoritative domain state (Lane 1 / Lane 2).

### 4. Rule-Specific `sample_rate` Mismatch (Wrecked Tails and Missing `MAX`)
- Every retained event must carry the exact `sample_rate` of the **specific rule** that kept it (`R = 1` for slow `> 1,000 ms`, `R = 20` for fast `<= 1,000 ms`). Stamping a single global `sample_rate = 20` onto a tail-sampled stream multiplies every slow outlier by `20×` and destroys `p95`/`p99`.
- Under **head** sampling, `MAX` and extreme tails (`p99.9`) are fundamentally lossy—if the single slowest request was dropped at ingress, no multiplier can reconstruct it.

### 5. Silent Uncompounded Multi-Stage Sampling
- If an edge proxy head-samples at `10%` (`R = 10`) and a downstream collector tail-samples at `10%` (`R = 10`), but the collector ignores the upstream `tracestate` threshold and stamps `sample_rate = 10` instead of `100`, all downstream volume estimates quietly under-report by **`10×`**.

---

## 4. The Practical Rule of Thumb (Tying Back to the 3 Lanes)

- **Use pre-sampling derived metrics (Lane 2)** for **SLOs, burn-rate alerts, exact request/error rates, and latency histograms**—zero sampling variance, zero `sample_rate` bugs (see [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md#7-calculating-error-rates-from-sampled-telemetry)).
- **Use `sample_rate`-weighted queries on sampled telemetry (Lane 3)** for **high-cardinality exploration** (*"which tenant, build SHA, or feature flag is driving this spike?"*), where statistical trends and relative proportions matter far more than exact-to-the-digit totals.

---

## See Also

- [Why We Sample and the Sampling Litmus Test](./why_we_sample_and_the_sampling_litmus_test.md)
- [Sampling Strategies and Context Propagation](./strategies_and_context_propagation.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)
- [OpenTelemetry: Sampling](https://opentelemetry.io/docs/concepts/sampling/)

---

← **Previous:** [7.2 Sampling Strategies and Context Propagation](./strategies_and_context_propagation.md) | [Chapter 7](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 8: Error Grouping and Deduplication](../errors/README.md) →
