*[Observability & Me](../README.md) › [Chapter 9: Monitors, Thresholds, and SLO Burn Rates](./README.md) › Section 9.2*

# SLO Burn-Rate Monitors

Traditional monitors typically derive thresholds by eyeballing historical volume graphs—*"we normally see ~5 errors/min, so let's page at > 20/min."* **SLO burn-rate monitors** break that habit by shifting from fragile historical counts to **scale-invariant proportions** and **budget-consumption multipliers**.

---

## 1. Breaking the "Historical Volume" Habit

Static thresholds anchored to past volumes fail in three predictable ways:

- **Fragile to traffic changes:** If traffic doubles during a sale or organic growth, a static error count becomes routine noise (driving threshold creep: `20 → 50 → 100`). If traffic drops overnight, the same count can miss a 100% outage.
- **History ≠ user tolerance:** Basing alerts on *what the system used to do* bakes in past mediocrity—or past over-provisioning—rather than what users actually tolerate.
- **Blind to cumulative urgency:** Raw counts struggle to distinguish a brief harmless blip from a slow, multi-hour bleed that quietly ruins the user experience.

Burn-rate alerting replaces historical counts with two structural primitives:

1. **Proportions (SLIs):** Measuring `good_events / valid_events` makes the signal scale-invariant—a `1%` error rate means `1%` of requests failed whether traffic is 100 RPS or 100,000 RPS.
2. **Multipliers (Burn Rates):** Instead of asking *"is this higher than last week?"*, burn rate asks ***"how fast are we exhausting our finite error budget?"***

---

## 2. The Math Behind `14.4×`, `6×`, `3×`, and `1×`

For a standard **30-day compliance window** (`W = 30 × 24 = 720 hours`) and an SLO target `S` (for example, `99.9% = 0.999`):

- **Error budget (`B`):** The allowable proportion of bad events over the window:
  - `B = 1 - S`
  - For `99.9%`, `B = 0.001` (`0.1%`, equivalent to `43.2 minutes` of 100% downtime per 30 days).
- **Burn rate (`r`):** How many times faster than the steady-state budget rate you are consuming budget given observed error rate `e`:
  - `r = e / (1 - S)`
  - At `1×`, you exhaust `100%` of the 30-day budget in exactly `720 hours` (`30 days`).
  - Time to 100% exhaustion at constant burn rate `r`: `T_exhaust = 720 hours / r`.

### Deriving the Multiplier Formula

Suppose you want an alert when a rolling window of `w` hours consumes fraction `f` of the entire 30-day error budget:

```text
budget_fraction_consumed = r × (w / W) = f

Solving for burn rate r:
r = f × (W / w) = f × (720 / w)
```

Plugging in standard budget-consumption tolerances produces the familiar multipliers from [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/):

| Alert Tier | Budget Consumed (`f`) | Long Window (`w`) | Short Window (`w / 12`) | Calculation (`f × 720 / w`) | Burn Rate (`r`) | Time to 100% Exhaustion | Error Rate at `99.9%` SLO | Channel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Fast burn** | `2%` (`0.02`) | `1h` | `5m` | `0.02 × 720 / 1` | **`14.4×`** | `50 hours` (~2.1d) | `1.44%` | **Page** |
| **Medium burn** | `5%` (`0.05`) | `6h` | `30m` | `0.05 × 720 / 6` | **`6×`** | `120 hours` (5d) | `0.60%` | **Page** |
| **Slow burn (1-day)** | `10%` (`0.10`) | `24h` | `2h` | `0.10 × 720 / 24` | **`3×`** | `240 hours` (10d) | `0.30%` | **Ticket** |
| **Slow burn (3-day)** | `10%` (`0.10`) | `72h` | `6h` | `0.10 × 720 / 72` | **`1×`** | `720 hours` (30d) | `0.10%` | **Ticket** |

*(Note: `3×` also arises from `5%` budget consumed in `12h`: `0.05 × 720 / 12 = 3×`.)*

---

## 3. Three Key Mathematical Properties

### A. Multipliers Are Independent of the SLO Target
The SLO target `S` does **not** appear in `r = f × (W / w)`:

- Whether a service targets `99%`, `99.9%`, or `99.99%`, **`14.4×` always means `2%` of a 30-day budget in `1 hour`**.
- The SLO target only scales the underlying error-rate trigger (`e = r × (1 - S)`):
  - `99%` SLO (`1%` budget): `14.4×` triggers at `14.4%` errors.
  - `99.9%` SLO (`0.1%` budget): `14.4×` triggers at `1.44%` errors.
  - `99.99%` SLO (`0.01%` budget): `14.4×` triggers at `0.144%` errors.
- This allows Platform/Infrastructure teams to standardize **one universal burn-rate alerting template** across all services—each service simply plugs in its own SLO target.

### B. Detection Time Scales Automatically with Severity
A `1h` window at `14.4×` does **not** wait an hour to page on a hard outage. Because errors accumulate continuously in the rolling window, detection time under steady traffic is:

```text
t_detect = (f × W × (1 - S)) / e
```

For a `99.9%` SLO (`2%` budget in `1h` → `14.4×`):
- **100% outage** (`e = 1.0`) → fires in **~52 seconds** (`0.864 min`)
- **10% outage** (`e = 0.10`) → fires in **~8.6 minutes**
- **1.44% outage** (`e = 0.0144`) → fires in **60 minutes**

The worse the outage, the faster it pages.

### C. Why the Paired Short Window (`1/12` of Long Window) Exists
Checking only the long window (`1h`) suffers from terrible reset time: a brief **2-minute 100% outage** consumes `~4.6%` of a `99.9%` monthly budget and keeps the `1h` rolling average above `14.4×` for **58 minutes after the incident already recovered**.

Requiring **both** windows to breach simultaneously:

```text
burn_rate(1h) > 14.4  AND  burn_rate(5m) > 14.4
```

- **Fast reset:** As soon as errors stop, the `5m` window drops below `14.4×` within `≤ 5 minutes` and clears the alert.
- **Low noise:** A brief 20-second hiccup may spike the `5m` window, but will not push the `1h` window over `14.4×`—avoiding false pages.

---

## 4. Where `2%`, `5%`, and `10%` Come From

The `2%`, `5%`, and `10%` budget-consumption figures from [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) are **not laws of physics**—they are **empirical human-ergonomics defaults** balancing detection speed against on-call fatigue:

- **Why `2%` (in `1h`) for fast-burn paging?** Going much lower (e.g., `0.2%`) pages on harmless deploy blips; going much higher (e.g., `10%`) slows down hard-outage detection and lets a single incident eat too much monthly budget before mitigation begins. `2%` pages in under a minute on a hard outage while preserving ~95%+ of the monthly budget.
- **Why `5%` (in `6h`) for medium-burn paging?** Six hours approximates an overnight sleep window. Losing `5%` of the monthly budget in one night is severe enough not to wait until morning, while the 6-hour span filters out transient spikes.
- **Why `10%` (in `3d` or `24h`) for ticketing?** At `1×`–`3×` burn, exhaustion is 10–30 days away—no reason to wake anyone at 3 a.m. Losing `10%` confirms a real chronic regression that belongs at the top of the next workday's backlog or weekly review (see [Non-On-Call Engineer Routine](../operational_priority/non_on_call_engineer_routine.md)).

Because these percentages encode **risk tolerance**, teams can and should tune them—for instance, a Tier-2 service might drop the `5% / 6h` page entirely and route anything slower than fast burn to business-hours tickets.

---

## 5. Reality Check: Where "Arbitrary" and "Volume" Still Sneak Back In

Burn-rate alerting upgrades how thresholds are derived, but it does not remove human judgment or volume edge cases altogether:

1. **Historical SLO anchors:** Teams often set their first SLO by looking at last quarter's graph (*"we averaged 99.92%, so let's pick 99.9%"*) or copy-pasting `99.9%` everywhere. Clean burn-rate math on top of an arbitrary SLO still inherits that anchor (see [Google SRE: Embracing Risk](https://sre.google/sre-book/embracing-risk/)).
2. **The low-traffic denominator trap:** Pure proportions break down at tiny volumes. On a `99.9%` SLO handling `10 requests/hour`, **one failed request** is a `10%` error rate—a **`100×` burn rate**—triggering an instant page over a single error. Mitigate with a minimum-volume composite guard (`burn_rate > 14.4 AND total_requests > N`), time-based SLIs (good minutes / total minutes), or synthetic traffic.
3. **Hidden thresholds inside latency SLIs:** Availability (`HTTP 5xx`) is binary, but a latency SLI (`good = latency < 300ms`) still requires choosing that `300ms` cutoff—anchor it to user perception or caller timeout budgets rather than historical p99 drift.
4. **Still a risk-tolerance choice:** `2%`, `5%`, and `10%` are better-framed human choices than raw volume guesses, because they standardize urgency across every service and traffic scale—concentrating judgment into just two explicit decisions: the **SLO target** and the **budget fraction worth a page vs. a ticket**.

---

## 6. Pitfalls in Error-Rate Calculations

Because every burn-rate monitor feeds on `e = bad_events / valid_events`, a flawed error-rate calculation will make mathematically sound burn-rate rules fire falsely—or stay silent during real outages:

### 1. Missing or Mismatched Numerator and Denominator
- **Missing denominator:** Counting errors alone (e.g., exception logs or error events) without a matching `valid_requests_total` leaves you with raw volume, not a proportion.
- **Split sources:** Pulling the numerator from application logs/error trackers and the denominator from an API gateway or load balancer causes silent drift—they disagree on retries, timeouts, dropped connections, bot blocks, and ingestion lag, producing phantom spikes or error rates `> 100%`.
- **Rule:** Numerator and denominator must come from the **same instrumentation point and metric/event family** so every counted bad event is guaranteed to be a subset of the denominator.

### 2. Missing Error Time Series ("Zero Errors = No Data")
- In Prometheus/OTel counters, a labeled series such as `requests_total{outcome="system_failed"}` **does not exist until the first error occurs** (and disappears across pod restarts).
- Evaluating `rate(bad[5m]) / rate(total[5m])` returns `No Data` instead of `0`, and the first `0 → 1` increment on a brand-new counter can be missed by `rate()`.
- **Fix:** Compute **`1 - (good / valid)`** instead of `bad / valid` (since the `good` series almost always exists under traffic), or pre-initialize expected outcome labels to `0` at startup.

### 3. Polluting the Denominator or Numerator ("Valid" ≠ "All")
- **Denominator dilution:** Including `/healthz`, Kubernetes liveness probes, `/metrics`, static assets, or bot traffic in `valid_requests_total` inflates the denominator and masks real user failures behind millions of `200 OK` probes.
- **Numerator pollution:** Counting expected business rejections (`400` validation, `401`/`403` auth, `404` missing record, `429` intentional rate limiting, fraud declines) as SLO errors burns error budget when the system is working as designed.
- **Invisible failures:** Process crashes before telemetry emits, dropped connections before reaching the app, or `HTTP 200` responses carrying application-level errors never enter the numerator—making a broken service look `100%` healthy (see [Critique of Traditional Coupled Observability](../instrumentation/critique_of_traditional_coupled_observability.md)).

### 4. Retries Distorting the Ratio
- **Upstream retries inflate errors:** If callers retry a failing endpoint `3×` (or cascade retries across layers, as in [Load-Induced Failures, Queues, and Resilience](../distributed_failure_modes/load_induced_failures_and_resilience.md)), one failing user action appears as many bad events—exaggerating burn rate relative to true user impact.
- **Silent internal retries hide degradation:** If an edge proxy retries and succeeds on attempt 2, availability looks `100%` while latency and downstream saturation climb—which is why availability SLIs must be paired with latency SLIs.

### 5. Invalid Aggregation Math (Averaging Ratios or Percentiles)
- **Averaging per-pod or per-region error rates:** Computing `avg(bad / valid)` gives a quiet pod serving 10 RPS the same weight as a busy pod serving 10,000 RPS (Simpson's paradox). Always **sum first, then divide**: `sum(bad) / sum(valid)`.
- **Averaging pre-computed latency percentiles:** Never average `p99` across instances—express latency SLIs as summable histogram bucket counts (`sum(requests_under_target) / sum(valid_requests)`).

### 6. Low-Traffic and Zero-Traffic Instability (`0 / 0 = NaN`)
- **Zero traffic:** `0 / 0` yields `NaN` / no data, which can either trigger false overnight pages or mask a routing outage where traffic dropped to zero.
- **Small `N`:** `1` error out of `5` requests in a `5m` window is a `20%` error rate (`200×` burn on a `99.9%` SLO)—guard with minimum-volume composite rules, time-based SLIs, or synthetic traffic.

### 7. Calculating Error Rates from Sampled Telemetry
- Computing SLO error rates from **tail-sampled traces or wide events** (e.g., keeping `100%` of errors and `5%` of successes) without weighting by `sample_rate` inflates the measured error rate by **`20×`** (see [`sample_rate` Math and Statistical Pitfalls](../sampling/sample_rate_math_and_statistical_pitfalls.md)).
- **Rule:** Always derive SLI numerator and denominator counters **before** sampling drops routine happy-path events (see [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)).

---

## See Also

- [Monitor Threshold Types](./threshold_types.md)
- [Cause vs. Symptom and Alerting Options](../root_cause/cause_vs_symptom_and_alerting.md)
- [On-Call Priorities: Out-of-Hours vs. Business Hours](../operational_priority/on_call_priorities.md)
- [Non-On-Call Engineer Routine (Weekly & Daily)](../operational_priority/non_on_call_engineer_routine.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](../instrumentation/business_truth_vs_diagnostic_telemetry.md)
- [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)
- [Why We Sample and the Sampling Litmus Test](../sampling/why_we_sample_and_the_sampling_litmus_test.md)
- [Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)
- [Google SRE: Practical Alerting](https://sre.google/sre-book/practical-alerting/)

---

← **Previous:** [9.1 Monitor Threshold Types](./threshold_types.md) | [Chapter 9](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 10: Operational Priority and On-Call Practice](../operational_priority/README.md) →
