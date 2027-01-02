*[Observability & Me](../README.md) › [Chapter 4: Instrumentation and Business Outcomes](./README.md) › Section 4.2*

# Patterns for Business-Aligned Telemetry

When staying within an observability-backed architecture, the core remedy to the issues in [Critique of Traditional Coupled Observability](./critique_of_traditional_coupled_observability.md) is to stop asking telemetry to *guess* business outcomes from scattered technical side-effects. Instead, separate **infrastructure execution mechanics** from **explicit domain outcomes**, and emit fewer, richer signals at clean boundaries.

---

## 1. Clean Split of Responsibility (Mechanics vs. Meaning)

Stop asking auto-instrumentation to understand domain intent, and stop asking manual business code to log low-level execution mechanics:

- **Auto-instrumentation / [eBPF](https://ebpf.io/what-is-ebpf/) / service mesh** owns *execution mechanics*: latency, saturation, network hops, database queries, and runtime health—with zero telemetry clutter inside business functions.
- **Thin boundary instrumentation** owns *business meaning*: recording an explicit domain outcome and a small, curated set of domain identifiers (`order_id`, `tenant_id`, `flow`, `outcome`, `rejection_reason`) at the entry and exit of a use case rather than scattered inside helper functions.

---

## 2. Wide Events / Canonical Log Lines

Popularized under the names **canonical log lines** ([Stripe](https://stripe.com/blog/canonical-log-lines)) and **wide events** (Honeycomb / *Observability 2.0*), this pattern replaces dozens of scattered log statements, counters, and span updates across a request with **one rich structured event (or enriched root span) emitted once at the boundary of a unit of work**.

- **Eliminates the three-pillar multiplication tax:** Context accumulates throughout execution and is emitted once, cutting log noise and duplicate recording.
- **Preserves high-cardinality business context:** Makes it straightforward to slice outcomes by domain fields (e.g., `outcome=business_rejected` grouped by `payment_provider` and `customer_tier`).
- **Derives metrics downstream:** Low-cardinality counters and histograms are extracted from the wide event/span downstream—such as via [AWS CloudWatch Embedded Metric Format (EMF)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html) or an OpenTelemetry Collector span-to-metrics connector—rather than maintaining duplicate metric calls inside business code.

### Backend & Vendor Landscape

Wide events are a **vendor-agnostic instrumentation pattern**, but how well they pay off depends heavily on the backend's storage model and pricing:

| Backend Family | Examples | Fit & Trade-Offs |
| :--- | :--- | :--- |
| **Event-native / columnar stores** | Honeycomb, New Relic (NRDB), Dynatrace (Grail), ClickHouse-backed stacks (ClickStack, SigNoz, Axiom, Dash0, Parseable) | Built for schema-flexible, high-cardinality wide events and ad-hoc slicing at query time. |
| **Log-to-metric hybrid** | AWS CloudWatch EMF (with AWS Powertools) | Emits one wide JSON log per unit of work while asynchronously extracting selected low-cardinality fields into metrics without cardinality penalties. |
| **Traditional pillar-separated platforms** | Datadog, Grafana LGTM (Loki / Tempo / Mimir) | Technically support wide JSON logs and richly tagged root spans (e.g., Loki with minimal indexed labels + query-time JSON parsing, or Datadog APM span tags), but pricing or architecture still favors pre-aggregated metrics for high-throughput dashboards and alerting. |

> **Cost reality:** Wide events do not make telemetry cost disappear—they *shift* it from custom-metric cardinality bills to raw event storage and query-time scan compute. At high request rates, even wide-event architectures pair raw events with **tail sampling** and **derived pre-aggregated metrics** for alerting and long-term retention.

---

## 3. Typed Outcome Models at the Boundary

Instead of inferring success or failure from `try/catch` blocks or HTTP status codes, make business code return an **explicit outcome taxonomy** and map it to telemetry in *one* boundary wrapper or middleware:

| Domain Outcome | Example | Telemetry Mapping |
| :--- | :--- | :--- |
| **`Succeeded`** | Order confirmed and persisted | `outcome=succeeded`, span `OK` |
| **`BusinessRejected`** | Validation error, fraud block, insufficient funds | `outcome=business_rejected`, span `OK` — visible to business analytics, does **not** burn technical error budget |
| **`DegradedFallback`** | Stale cache served, partial response returned | `outcome=degraded`, tagged explicitly so silent degradation cannot hide behind `HTTP 200` |
| **`SystemFailed`** | Unhandled exception, dependency outage, write failure | `outcome=system_failed`, span `ERROR` — burns error budget and routes to alerting |

Because outcomes live in the type system, adding a new business outcome forces the boundary mapper to classify it—closing both the semantic impedance mismatch and the silent-drift gap.

---

## 4. Decouple via Domain Hooks / Observer Interfaces

Keep observability SDKs (OpenTelemetry, Prometheus, logging frameworks) out of core business logic:

- Business services emit lightweight **domain events** or call an injected domain-level interface (e.g., `CheckoutObserver.completed(result)`).
- A separate telemetry adapter translates those domain calls into wide events, spans, or metrics.

This keeps business logic readable, avoids SDK lock-in inside domain code, and lets engineers unit-test business outcomes directly without mocking telemetry libraries.

---

## 5. Tail-Based and Outcome-Aware Sampling

To counter telemetry bloat and reliability inversion under load, decide what raw detail to retain *after* the outcome is known (see [OpenTelemetry Tail Sampling](https://opentelemetry.io/docs/concepts/sampling/#tail-sampling)):

- Retain **100%** of `system_failed`, `degraded`, high-latency tail (`> p99`), and critical high-value flows.
- Aggressively sample routine `succeeded` traffic while still deriving accurate aggregate counts and latency histograms before dropping raw events.

---

## 6. Treat Telemetry Schemas as Tested Contracts

To stop observability code from silently drifting as business rules evolve:

- Standardize attribute names using [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) alongside a small, owned schema for domain attributes.
- Add lightweight unit tests on boundary adapters asserting that each domain outcome emits the expected `outcome` classification and required attributes—catching broken dashboards and alerts in CI rather than mid-incident.

---

## See Also

- [Canonical Log Lines and Wide Events](../events/canonical_log_lines_and_wide_events.md)
- [Critique of Traditional Coupled Observability](./critique_of_traditional_coupled_observability.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](./business_truth_vs_diagnostic_telemetry.md)
- [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)
- [Instrumentation](../terms/instrumentation.md)
- [Observability](../terms/observability.md)

---

← **Previous:** [4.1 Critique of Traditional Coupled Observability](./critique_of_traditional_coupled_observability.md) | [Chapter 4](./README.md) | [Table of Contents](../README.md) | **Next:** [4.3 Business Truth vs. Diagnostic Telemetry (and Who Owns What)](./business_truth_vs_diagnostic_telemetry.md) →
