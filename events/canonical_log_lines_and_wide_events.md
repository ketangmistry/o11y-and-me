*[Observability & Me](../README.md) › [Chapter 5: Canonical Log Lines and Wide Events](./README.md) › Section 5.1*

# Canonical Log Lines and Wide Events

Traditional application logging emits many small, scattered log lines as a request moves through code. **Canonical log lines** and **wide events** flip that model: accumulate all relevant technical and domain context throughout a unit of work, and emit **one rich, structured event once at completion**.

---

## Clearing Up the Terminology

Several overlapping terms show up in observability discussions (building on [Logs](../terms/logs.md) and [Context](../terms/context.md)):

| Term | What It Actually Means |
| :--- | :--- |
| **Structured log** | Any log line formatted as key-value pairs / JSON. Structured logging alone does *not* stop a service from emitting 20 fragmented lines per request. |
| **Canonical log line** ([Stripe](https://stripe.com/blog/canonical-log-lines)) | **One** authoritative structured log line emitted at the end of a unit of work summarizing everything meaningful that happened during it. |
| **Wide event** *(Honeycomb / Observability 2.0)* | The same one-record-per-unit-of-work model, emphasizing **high cardinality and high dimensionality** (dozens to hundreds of attributes) so a columnar store can slice and aggregate it on the fly. |
| **Enriched OTel root span** | The distributed-tracing equivalent: accumulating attributes onto a service's root span during execution and emitting one wide span on `end()`, with native trace causality (`trace_id` / `parent_span_id`). |
| **Embedded metric event** ([AWS EMF](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html)) | A wide structured JSON log line carrying metadata directives so the telemetry backend asynchronously extracts low-cardinality metrics from the same event. |

---

## Before vs. After

### Traditional Scattered Logs
In production, these lines are interleaved with thousands of concurrent requests:

```text
INFO  req=r123 Received POST /checkout
INFO  req=r123 Loaded customer cust_882 (tier=enterprise)
INFO  req=r123 Calling payment provider stripe
WARN  req=r123 Payment attempt 1 timed out, retrying
WARN  req=r123 Payment declined: insufficient_funds
INFO  req=r123 Completed POST /checkout status=422 duration=842ms
```

Answering *"how many enterprise checkouts failed with `insufficient_funds` after a retry?"* requires joining multiple separate log lines by `req=r123`—slow, brittle, and expensive at scale.

### One Canonical Log Line / Wide Event
Emitted **once** when the request completes:

```json
{
  "timestamp": "2026-12-31T15:00:00.842Z",
  "service": "checkout-api",
  "version": "2.14.3",
  "env": "prod",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "request_id": "r123",

  "http.method": "POST",
  "http.route": "/checkout",
  "http.status_code": 422,
  "duration_ms": 842,

  "tenant_id": "t_acme",
  "customer_id": "cust_882",
  "customer_tier": "enterprise",
  "order_id": "ord_9914",
  "feature_flags": ["new_fraud_check"],

  "outcome": "business_rejected",
  "rejection_reason": "insufficient_funds",
  "degraded_mode": false,

  "db.query_count": 4,
  "db.duration_ms": 38,
  "payment.provider": "stripe",
  "payment.attempts": 2,
  "payment.duration_ms": 761
}
```

The same business question becomes a single filter and group-by over one record—no multi-line stitching required.

---

## Anatomy of a Well-Designed Wide Event

A clean wide event groups its attributes into **five deliberate categories** (aligning infrastructure fields with [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) where applicable):

1. **Envelope & correlation:** `timestamp`, `service`, `version`, `env`, `trace_id`, `span_id`, `request_id`
2. **Boundary mechanics:** `http.method`, `http.route` (templated route, not raw URL), `http.status_code`, `duration_ms`
3. **High-cardinality domain context:** `tenant_id`, `customer_id`, `customer_tier`, `order_id`, active feature flags / experiments
4. **Explicit business outcome:** `outcome` (`succeeded`, `business_rejected`, `degraded`, `system_failed`), `rejection_reason`, `degraded_mode`
5. **Execution & dependency rollups:** aggregate counts and timings (`db.query_count`, `db.duration_ms`, `cache.hits`, `payment.attempts`) plus structured fault details (`error.type`, `error.code`) when a system error occurs

### What Does *Not* Belong

- **Unbounded payloads:** full request/response bodies, large item arrays, or raw SQL dumps—these inflate event size, slow serialization, and drive ingestion cost spikes.
- **Raw PII and secrets:** passwords, auth headers, session tokens, card numbers, or raw personal data (use opaque IDs instead).
- **Step-by-step code narration:** `"entering calculateTax()"`, `"validated input"`—those belong in local debug logs or child spans during targeted profiling, not every production wide event.

---

## See Also

- [Wide Event Implementation and Lifecycle](./implementation_and_lifecycle.md)
- [Wide Event Pitfalls, Edge Cases, and Trade-Offs](./pitfalls_and_tradeoffs.md)
- [Patterns for Business-Aligned Telemetry](../instrumentation/patterns_for_business_aligned_telemetry.md)
- [Critique of Traditional Coupled Observability](../instrumentation/critique_of_traditional_coupled_observability.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](../instrumentation/business_truth_vs_diagnostic_telemetry.md)
- [Logs](../terms/logs.md)
- [Context](../terms/context.md)

---

← **Previous:** [Chapter 5: Canonical Log Lines and Wide Events](./README.md) | [Chapter 5](./README.md) | [Table of Contents](../README.md) | **Next:** [5.2 Wide Event Implementation and Lifecycle](./implementation_and_lifecycle.md) →
