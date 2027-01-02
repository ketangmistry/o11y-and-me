*[Observability & Me](../README.md) › [Chapter 3: Root Cause, Failure Chains, and Symptoms](./README.md) › Section 3.2*

# Cause vs. Symptom and Alerting Options

## Cause vs. Symptom

When reasoning about incidents and monitoring, it helps to separate **causes** from **symptoms**:

- **Symptom:** *What* is broken or degraded from the perspective of a user or downstream consumer—the observable impact on service behavior (e.g., elevated p99 request latency, HTTP 5xx errors, failed checkouts, users abandoning the product).
- **Cause:** *Why* it is broken—an internal condition, resource bottleneck, defect, or change inside the system that produces or contributes to the symptom (e.g., degraded database indexing, a slow query plan, connection pool exhaustion, a memory leak, or a bad deployment).

### Symptoms and Causes in a Failure Chain

In a cascading failure like [Getting Worst Over Time](./getting_worst_over_time.md), causes and symptoms are relative along the chain:

- **Database indexing degrades** *(internal cause)*
  - **Data operation latency increases** *(symptom of index decay → cause of timeouts)*
    - **Load balancer healthchecks time out and app instances saturate** *(intermediate symptom → cause of user impact)*
      - **User experience degrades and users leave** *(user-facing symptom)*

There are countless possible internal **causes**—many of which are *unknown unknowns* you cannot predict ahead of time—but only a small, stable set of **user-facing symptoms** (availability, latency, correctness).

## Why Cause-Based, Static-Threshold Monitoring Breaks Down

Relying on individual monitors with historical static thresholds for every internal component does not scale well:

- **Reactive whack-a-mole:** Missed failure modes only get monitors *after* an incident occurs, leaving blind spots for the next novel failure.
- **Stale thresholds:** Historical baselines decay as data volumes, query patterns, and traffic grow (see [Extrapolation](../terms/extrapolation.md)).
- **Alert fatigue vs. late detection:** Tight thresholds page on harmless internal blips; loose thresholds fire only after slow degradation has already cascaded into saturation.

## Options Beyond Static Cause-Based Monitoring

### 1. Alert on Symptoms (SLOs & Error Budget Burn Rates), Debug with Causes

- Page engineers on **user-facing symptoms** via SLIs/SLOs (availability, latency, correctness) rather than internal component metrics ([Google SRE: Practical Alerting](https://sre.google/sre-book/practical-alerting/)).
- Use **multi-window, multi-burn-rate alerts** ([Google SRE Workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)) to catch both sudden outages (fast burn) and slow *"getting worse over time"* decay (slow burn) before users churn.
- **Why it handles unknown unknowns:** Regardless of *why* database latency creeps up, the latency or availability SLO triggers—and engineers then use deep cause telemetry (traces, DB metrics, logs) to diagnose *why*.

### 2. Standardize on Universal Signal Frameworks

Instead of ad-hoc monitors per component, apply a finite, consistent baseline across the system:

- **[Four Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/#xref_monitoring_golden-signals)** (Latency, Traffic, Errors, Saturation) or the **[RED Method](https://grafana.com/blog/the-red-method-how-to-instrument-your-services/)** (Rate, Errors, Duration) at **service boundaries** to capture symptoms early.
- **[USE Method](https://www.brendangregg.com/usemethod.html)** (Utilization, Saturation, Errors) on **shared resources** (databases, connection pools, CPU, disk, queues) to detect bottlenecks before they cascade.

### 3. Trend, Forecast, and Anomaly Monitoring (With Caveats)

- **Forecast / trend alerting** (e.g., [Prometheus `predict_linear`](https://prometheus.io/docs/prometheus/latest/querying/functions/#predict_linear), [Datadog Forecast Monitors](https://docs.datadoghq.com/monitors/types/forecasts/)): Alerts on the *rate of degradation* or projected time-to-exhaustion—well suited for creeping latency, index bloat, memory leaks, and filling disks.
- **Adaptive / seasonal anomaly detection** (e.g., [Datadog Anomaly Monitors](https://docs.datadoghq.com/monitors/types/anomaly/)): Learns recurring traffic cycles and flags unexpected deviations without hand-tuned static thresholds.
- **The "boiling frog" caveat:** Adaptive baselines can slowly normalize a 1–2% weekly latency creep until something snaps. Pairing trend/anomaly monitors with fixed user-centric SLO targets prevents silent drift.

### 4. Exploratory Telemetry for Unknown Unknowns

Monitors tell you *that* something is degrading; exploratory telemetry lets you discover *why* without having anticipated the failure mode:

- Emit high-cardinality structured telemetry (distributed traces with database span timings, structured wide events, query plans, and continuous profiles) so engineers can slice a latency spike by `db.operation`, `table`, `release`, or `customer_id` during an incident.

### 5. Synthetic Monitoring (Outside-In Probing)

Run lightweight synthetic probes exercising critical user journeys on a steady schedule. Synthetics provide a consistent, traffic-independent latency baseline—making gradual degradation visible even during low-traffic windows.

### 6. Break the Cascade Architecturally

Monitoring alone cannot save a system wired to amplify slowdowns. In [Getting Worst Over Time](./getting_worst_over_time.md), placing a database query inside a load balancer healthcheck turns slow DB queries into failed healthchecks, removing instances and pushing the remaining traffic onto fewer surviving nodes—accelerating saturation (an [emergent misbehavior](../terms/emergent_behavior.md)).

- Keep liveness/load-balancer healthchecks **shallow** (checking process health rather than slow downstream dependencies).
- Use **timeouts, circuit breakers, bulkheads, and load shedding** so slow dependencies degrade gracefully instead of triggering cascading collapse.

## See Also

- [Getting Worst Over Time](./getting_worst_over_time.md)
- [Monitor Threshold Types](../monitors/threshold_types.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Extrapolation](../terms/extrapolation.md)
- [Emergent Behavior](../terms/emergent_behavior.md)
- [Emergent Behavior Taxonomy](../emergent_behavior_taxonomy/README.md)
- [Load-Induced Failures, Queues, and Resilience](../distributed_failure_modes/load_induced_failures_and_resilience.md)

---

← **Previous:** [3.1 Getting Worst Over Time](./getting_worst_over_time.md) | [Chapter 3](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 4: Instrumentation and Business Outcomes](../instrumentation/README.md) →
