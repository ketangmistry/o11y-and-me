*[Observability & Me](../README.md) › [Chapter 7: Telemetry Sampling](./README.md) › Section 7.1*

# Why We Sample and the Sampling Litmus Test

## Is Sampling All About Cost Savings?

**No.** Cost is usually the *trigger* that forces teams to adopt sampling, so it often gets framed purely as a FinOps lever. In reality, even if observability ingestion and storage were free, high-scale systems would still require sampling for **five engineering reasons**:

### 1. Cost Control (The Visible Trigger, Not the Whole Story)
- Vendor ingestion, indexing, storage, cross-AZ network egress, and query-time scan compute scale linearly—or worse, with high-cardinality indexing—with raw telemetry volume.
- At high request rates, retaining 100% of raw distributed traces, verbose logs, or wide events can easily cost more than the production compute serving the actual traffic.

### 2. Application Overhead and the Observer Effect
- Generating, enriching, serializing, and flushing spans or structured events consumes CPU, memory/GC cycles, disk I/O, and network bandwidth *inside the service itself*.
- **Head sampling** skips instrumentation work before spans and attributes are even allocated or serialized—protecting application latency and reducing the observer effect (see [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)).
- *(Important distinction: **tail sampling** reduces downstream storage and egress costs, not upstream application CPU and memory overhead.)*

### 3. Pipeline Reliability and Controlled Load-Shedding Under Stress
- During an incident—retry storms, timeout cascades, or exception floods—telemetry volume spikes **10×–100×** right when systems are most fragile.
- Without deliberate sampling and rate-limiting, agents, collectors, and ingestion endpoints saturate and start **dropping data randomly**—losing the exact failure signals you need—or exert backpressure and OOM the host (**reliability inversion**, see [Critique of Traditional Coupled Observability](../instrumentation/critique_of_traditional_coupled_observability.md)).
- Intentional sampling replaces **uncontrolled, chaotic dropping** during an outage with **predictable, policy-driven shedding** that retains errors and sheds repetitive noise.

### 4. Signal-to-Noise Ratio and Diminishing Returns
- In a healthy high-volume service, 99.9% of requests are nearly identical `200 OK` happy-path executions.
- Recording the 10-millionth identical happy-path request adds almost zero new debugging information while burying rare edge cases, tail latency anomalies, and novel failure modes.
- Smart sampling (tail, dynamic, outcome-aware) does not just shrink volume—it **reshapes the dataset** so rare and interesting events are retained at 100% (errors, slow tails, high-value flows, canary builds) while routine baseline traffic is represented proportionally via a `sample_rate`.

### 5. Query Speed and Incident MTTR
- Even with an unlimited budget, scanning billions of redundant raw rows during a Sev-1 makes ad-hoc, high-cardinality queries slow or time out.
- Keeping a leaner, higher-signal dataset—paired with pre-aggregated metrics for exact counts and SLOs—lets on-call engineers slice, filter, and diagnose in seconds rather than minutes.

---

## The Sampling Litmus Test

Sampling works because diagnostic telemetry is statistical and observational. That leads to a sharper architectural rule (also noted in [README.md](../README.md)):

> **The Sampling Litmus Test:** If a stream cannot tolerate sampling (or best-effort loss), it probably does not belong in a traditional observability platform in the first place.

### How Observability Pipelines Get Held Hostage

In practice, teams frequently mix non-sampleable business or compliance data into observability pipelines out of **convenience**:

1. The telemetry shipper (Fluent Bit, OpenTelemetry Collector, CloudWatch agent) is already running and backed by a fast search UI.
2. Application teams take the path of least resistance and emit security/compliance audit trails, billing records, or business-reporting events to `stdout` logs or traces.
3. Later, when Infrastructure/Platform tries to introduce sampling—to control cost, reduce host overhead, or shed load during an outage—Security, Finance, or Product blocks it: *"You can't sample our logs; we use them for audits, customer disputes, or revenue reconciliation."*

Once that happens, the observability platform is trapped acting as an **accidental, best-effort system of record**:
- Infrastructure loses the ability to safely sample or shed load under stress.
- The organization pays observability-tier indexing rates for compliance or analytical data.
- Worse, the pipeline still cannot guarantee exactness because telemetry suffers from async buffering, drop-on-overload behavior, and the **non-atomic dual-write problem** (see [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md#the-non-atomic-dual-write-problem)).

---

## The Clean 3-Lane Separation

To sample confidently without breaking compliance, finance, or SLO math, separate data into three explicit lanes:

| Lane | Examples | Belongs in O11y Platform? | Can Be Sampled? |
| :--- | :--- | :--- | :--- |
| **1. Authoritative & Compliance Truth** | Security/compliance audit trails, billing and financial ledgers, durable business state transitions | **No** — belongs in durable, transactional, or immutable systems (transactional outbox/CDC, WORM audit store, SIEM, data warehouse). | **Never** |
| **2. Exact Operational Aggregates** | SLI/SLO numerators and denominators, RED counters, alert-driving metrics | **Yes** — derived *before* sampling as cheap, low-cardinality metrics (see [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md#7-calculating-error-rates-from-sampled-telemetry)). | **No** *(compute pre-sampling, or mathematically weight)* |
| **3. Diagnostic Telemetry** | Distributed traces, wide events, debug logs, continuous profiles | **Yes** — this is the observability platform's core job (*explaining why*). | **Yes** — designed to be sampled |

### Why This Separation Unlocks Everything Else

Once **Lane 1** is evicted to proper durable systems (see [Business Truth vs. Diagnostic Telemetry](../instrumentation/business_truth_vs_diagnostic_telemetry.md)) and **Lane 2** is pre-aggregated before sampling drops routine traffic (see [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)):

- **Everything left in Lane 3 is safe to sample aggressively.**
- Telemetry cost, host overhead, and incident backpressure become controllable engineering knobs rather than organizational standoffs.
- Observability returns to what it is built for: **high-signal runtime diagnosis**.

---

## See Also

- [Sampling Strategies and Context Propagation](./strategies_and_context_propagation.md)
- [`sample_rate` Math and Statistical Pitfalls](./sample_rate_math_and_statistical_pitfalls.md)
- [Observability & Me](../README.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](../instrumentation/business_truth_vs_diagnostic_telemetry.md)
- [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)
- [Wide Event Pitfalls, Edge Cases, and Trade-Offs](../events/pitfalls_and_tradeoffs.md)
- [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)
- [Critique of Traditional Coupled Observability](../instrumentation/critique_of_traditional_coupled_observability.md)

---

← **Previous:** [Chapter 7: Telemetry Sampling](./README.md) | [Chapter 7](./README.md) | [Table of Contents](../README.md) | **Next:** [7.2 Sampling Strategies and Context Propagation](./strategies_and_context_propagation.md) →
