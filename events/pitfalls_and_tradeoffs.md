*[Observability & Me](../README.md) › [Chapter 5: Canonical Log Lines and Wide Events](./README.md) › Section 5.3*

# Wide Event Pitfalls, Edge Cases, and Trade-Offs

[Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md) solve many of the problems of scattered logging, but they are not a silver bullet. Knowing where the pattern breaks down—and how to mitigate each edge case—prevents teams from trading one class of observability pain for another.

---

## 1. The Mid-Flight Crash and Hang Blind Spot

Because a canonical log line or wide root span is emitted in a `finally` / `defer` block at completion, a process that gets OOM-killed (`SIGKILL`), panics at the runtime level, or deadlocks indefinitely emits **no event at all**.

### Mitigations
- **Upstream boundary events:** An API gateway, load balancer, or caller service's own wide event *will* finish and record the `502`/`504`/connection-reset against the same `trace_id`.
- **Absence / heartbeat monitors:** For background workers and scheduled jobs where there is no synchronous caller, pair wide events with heartbeat or dead-man's-switch checks (see [Monitor Threshold Types](../monitors/threshold_types.md)).
- **Paired start/end markers where justified:** For low-volume, high-stakes batch or cron jobs, a lightweight start record remains useful to distinguish *"never triggered"* from *"crashed mid-flight"* (see [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)).

---

## 2. Long-Lived, Streaming, and Batch Workloads

"One event per unit of work" maps naturally onto short-lived HTTP/gRPC requests and single queue messages, but breaks down for:

- **Persistent connections** (WebSockets, server-sent events, long-lived gRPC streams),
- **Multi-hour ETL or batch jobs** processing tens of thousands of records.

Waiting hours to emit one terminal event leaves operators blind while the job runs—and accumulating per-item details in memory risks blowing heap limits.

### Mitigations
- **Redefine the unit of work to a bounded sub-unit:** Emit one wide event per message, per batch chunk, or per workflow step rather than per multi-hour process.
- **Periodic checkpoint events:** For long-lived streams or sessions, emit periodic summary/checkpoint wide events (e.g., every minute or every N messages) plus a final close event.

---

## 3. The "Junk Drawer" Anti-Pattern (Schema Sprawl, Type Collisions, and Bloat)

Exposing an unrestricted `event.set(any_key, any_value)` API across dozens of services quickly invites entropy:

- **Naming drift:** `userId`, `user_id`, `customer.id`, and `uid` proliferate across services, breaking cross-service queries.
- **Type collisions:** One service emits `amount: "42.00"` (string) while another emits `amount: 42` (number), triggering ingestion rejections or broken aggregations in strict schema backends (such as Elasticsearch/OpenSearch or typed ClickHouse columns).
- **Payload bloat:** Dumping raw request/response objects or unbounded arrays inflates events from ~2 KB to 100 KB+, increasing serialization CPU overhead and ingestion bills.

### Mitigations
- Align shared infrastructure keys with [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) and publish a small, typed set of domain field helpers.
- Enforce **field-count caps, string-length truncation, and disallowed container types** inside the platform emitter.
- Run lightweight CI contract tests on boundary adapters to catch renamed fields or type changes before deployment.

---

## 4. Accidental PII and Secret Accumulation

Because wide events intentionally gather rich business context across multiple layers, it is dangerously easy for a developer to pass an entire request DTO, raw header map, or exception string containing auth tokens, emails, addresses, or payment details into the event bag.

### Mitigations
- **Prefer opaque identifiers** (`customer_id`, `tenant_id`, `order_id`) over raw personal data.
- **Centralize allow/deny scrubbing** inside the shared platform emitter rather than trusting every service to sanitize fields manually.
- Avoid serializing raw HTTP headers, query strings, or full exception payloads without redaction.

---

## 5. Backend Cost Traps and Mapping Explosions

Wide events do not eliminate observability costs—they **move where the cost shows up**:

- **Traditional inverted-index log stores** (Elasticsearch/OpenSearch, flat-indexed log tiers in SaaS platforms): hundreds of dynamic keys across services can cause *mapping explosions* and steep per-GB + indexed-facet charges.
- **Columnar / event-native stores** (Honeycomb, ClickHouse, New Relic NRDB, Dynatrace Grail): handle wide schemas far more gracefully, but raw storage and query scan compute still scale linearly with request volume × event width.

### Mitigations
- **Tail-based / outcome-aware sampling:** Keep **100%** of `system_failed`, `degraded`, slow tail (`> p99`), and critical high-value flows, while sampling routine `succeeded` traffic (see [OpenTelemetry Tail Sampling](https://opentelemetry.io/docs/concepts/sampling/#tail-sampling)).
- **Derive pre-aggregated metrics before dropping raw events:** Compute low-cardinality counters and latency histograms at the emitter or collector layer so dashboards, alerts, and long-term trend lines stay fast and cheap without scanning raw wide events on every refresh.

---

## 6. Loss of Intra-Request Waterfall Detail

Summary rollups on a wide event—such as `db.query_count: 14, db.duration_ms: 920`—are great for spotting *that* database time spiked for a specific tenant or route, but they flatten temporal structure:

- You cannot tell from the rollup alone whether **one** query took 900 ms or **14** sequential queries took 65 ms each, nor how parallel downstream calls overlapped or queued (see [Load-Induced Failures, Queues, and Resilience](../distributed_failure_modes/load_induced_failures_and_resilience.md)).

### Mitigations
- Treat wide events and distributed traces as **complementary zoom levels**: use the wide event to filter and isolate *which* requests, tenants, or outcomes degraded, then pivot via `trace_id` into child spans (or continuous profiling) when you need the step-by-step intra-request waterfall.

---

## Summary: When Wide Events Fit Best

| Scenario | Fit | Recommended Approach |
| :--- | :--- | :--- |
| **HTTP / gRPC APIs and single queue messages** | Excellent | One wide event per request/message at the boundary. |
| **High-cardinality business debugging** | Excellent | Enrich with opaque domain IDs and explicit `outcome` taxonomy. |
| **Multi-hour batch jobs / streaming** | Requires adaptation | Emit per chunk/message or on periodic checkpoints. |
| **Silent OOM / crash detection** | Incomplete alone | Pair with upstream gateway events, heartbeats, or start markers. |
| **Deep intra-request latency profiling** | Incomplete alone | Pivot from `trace_id` into child spans or continuous profiles. |

---

## See Also

- [Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md)
- [Wide Event Implementation and Lifecycle](./implementation_and_lifecycle.md)
- [Delivery Pipelines: Amazon EKS and AWS Lambda](./delivery_pipelines_eks_and_lambda.md)
- [Patterns for Business-Aligned Telemetry](../instrumentation/patterns_for_business_aligned_telemetry.md)
- [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Monitor Threshold Types](../monitors/threshold_types.md)
- [Load-Induced Failures, Queues, and Resilience](../distributed_failure_modes/load_induced_failures_and_resilience.md)

---

← **Previous:** [5.2 Wide Event Implementation and Lifecycle](./implementation_and_lifecycle.md) | [Chapter 5](./README.md) | [Table of Contents](../README.md) | **Next:** [5.4 Delivery Pipelines: Amazon EKS and AWS Lambda](./delivery_pipelines_eks_and_lambda.md) →
