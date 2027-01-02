*[Observability & Me](../README.md) › [Chapter 7: Telemetry Sampling](./README.md) › Section 7.2*

# Sampling Strategies and Context Propagation

In a distributed system, **sampling strategy** (*when* you decide to keep or drop telemetry) and **context propagation** (*how* that decision or trace identity travels across services and collectors) are two halves of the same design. Choose one without thinking through the other, and you either drop the exact failures you need or pay to store broken, half-missing traces.

---

## 1. Sampling Strategies: When You Decide and What It Actually Saves

| Strategy | Where Decision Happens | What It Actually Saves | Core Strength | Core Pitfall / Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Head-Based** | Request ingress (root span creation), *before* work runs | **Everything:** app CPU/GC, serialization, internal network egress, collector compute, vendor storage | Simple, stateless, zero buffering, protects app latency under load | **Decides blind:** does not know if the request will fail or stall—`1%` head sampling drops `99%` of rare errors |
| **Tail-Based** | Collector gateway, *after* the trace completes | **Vendor ingestion, indexing, and storage** (plus query speed) — *not* app CPU or internal egress | **Outcome-aware:** keep `100%` of errors, slow tails (`> p99`), and critical flows; drop routine `200 OK` | Stateful collector fleet, RAM sizing under bursts, requires `trace_id`-aware routing, wait-window truncation on long async flows |
| **Dynamic / Adaptive** | Edge, SDK (remote config), or collector | Prevents noisy routes from blowing budget while preserving low-RPS routes | Targets a throughput budget per key `(service, route, status)` instead of a flat `%` | Extra moving parts; requires tracking/propagating `sample_rate` per event so rollups remain accurate |
| **Hybrid (Head + Tail)** | Coarse filter at ingress + outcome filter at gateway | Balances **both** app/egress protection and high error capture | Standard pattern at high RPS (e.g., drop or `0.1%` `/health` at head, tail-sample core APIs) | Composed probabilities (`head_rate × tail_rate`) must be tracked cleanly; errors dropped at the head cannot be recovered at the tail |

### The Key Architectural Distinction
- **Head sampling** is the only strategy that reduces **application-side overhead** (observer effect) and **internal cross-AZ network transfer**.
- **Tail sampling** is an **information-density and vendor-cost** optimization—it actually *adds* internal stateful infrastructure and memory overhead in exchange for near-`100%` capture of errors and tail-latency outliers.

---

## 2. SDK Defaults and Vendor Incentives

A common surprise in practice: modern instrumentation SDKs often emit **`100%` of traces by default** rather than head-sampling out of the box—pushing sampling policy downstream to an agent, collector, or vendor intake tier.

| Stack / Vendor | Default SDK / Agent Behavior | Where Sampling Is Typically Enforced |
| :--- | :--- | :--- |
| **OpenTelemetry SDKs** | Defaults to **`ParentBased(AlwaysOn)`** (`100%` emitted). Head sampling is opt-in via `OTEL_TRACES_SAMPLER` (e.g., `parentbased_traceidratio`). | Self-hosted **OTel Collector** (`tail_sampling` processor) or vendor intake. |
| **Datadog APM (`dd-trace` + Agent)** | You do not configure head sampling in SDK code by default, *but* the local **Datadog Agent automatically pushes dynamic head-sampling rates** back to the SDK targeting **10 traces/sec per Agent** (`auto`), plus up to **10 error traces/sec**. The SDK still instruments `100%` of requests locally so the Agent can compute exact RED metrics first. | **Intake-side Retention Filters** (tail filtering *after* ingestion). Teams that raise SDK ingestion to `100%` (or ship via OTel) and rely on UI Retention Filters still pay for **ingested GBs** even for spans they do not retain. |
| **AWS X-Ray** | **Head-samples by default:** **1 req/sec reservoir + 5% fixed rate**, controlled via centralized rules polled by the SDK/daemon (see [AWS X-Ray Sampling Rules](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-sampling.html)). | **Head sampling** (no native managed tail sampler). |
| **New Relic** | Proprietary APM agents **head-sample adaptively by default** (low per-instance target). **OTel** defaults to `100%`. | **Infinite Tracing** — a paid, vendor-hosted **tail sampler** at intake. |
| **Dynatrace** | Proprietary **OneAgent** applies **adaptive head-based** traffic management automatically under load. **OTel** defaults to `100%`. | OneAgent adaptive head, or upstream **OTel Collector** tail sampling. |
| **Honeycomb** | OTel SDK defaults to **`100%`**. | **Honeycomb Refinery** — a **self-hosted** trace-aware tail/dynamic sampling proxy running inside your own VPC before shipping to Honeycomb. |
| **Grafana Tempo** | OTel SDK defaults to **`100%`**. | **OTel Collector / Grafana Alloy** `tail_sampling` (or ingesting higher percentages because Tempo stores traces cheaply in object storage without full-attribute indexing). |

### Why Modern Stacks Default to `100%` at the SDK
1. **Zero-surprise onboarding:** If a developer instruments a new service and `95%` of test traces disappear silently, they assume instrumentation is broken. `AlwaysOn` makes onboarding predictable.
2. **Operational decoupling:** Hardcoding sampling rates inside SDKs requires redeploying dozens or hundreds of services whenever traffic shifts or an incident hits. Centralizing policy in a collector or remote control plane lets Infrastructure tune sampling in seconds without touching application code.
3. **Commercial incentives (who captures the savings?):**
   - **Vendor-side intake tail sampling** (e.g., Retention Filters after `100%` ingestion, or managed cloud tail samplers) removes the burden of operating stateful collectors—**but you still pay cross-AZ/internet egress and vendor ingestion charges** on the `100%` firehose before the vendor drops `95%` of it.
   - **Self-hosted VPC tail sampling** (OTel Collector Gateway, Honeycomb Refinery) adds stateful infrastructure for your Infrastructure team to run—**but keeps the egress and ingestion savings on your side of the boundary**.

---

## 3. Distributed Consistency and Context Propagation

### Why Naive Per-Service Sampling Breaks Traces
If Service A, Service B, and Service C each roll an independent `10%` sampling coin:
- The probability of capturing a complete 3-hop trace is `0.10³ = 0.1%`.
- The other `99.9%` of what you pay to store consists of **orphaned, fragmented spans** with missing parents or missing downstream causes.

**Rule:** Trace sampling must be **trace-consistent**—keep the whole call tree, or drop the whole call tree.

### Head Sampling Propagation: W3C `traceparent` + `ParentBased`
[W3C Trace Context](https://www.w3.org/TR/trace-context/) passes a `traceparent` header across HTTP/gRPC calls and queue message metadata:

```text
traceparent: 00-<32-hex-trace_id>-<16-hex-parent_span_id>-<2-hex-trace_flags>
```

- The least-significant bit of `trace_flags` is the **`sampled` flag** (`01` = sampled, `00` = not sampled).
- Downstream services run OpenTelemetry's **`ParentBased`** sampler (see [OpenTelemetry Tracing SDK Spec](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling)):
  - Incoming remote parent has `sampled = 1` → **always record and export**.
  - Incoming remote parent has `sampled = 0` → **always drop**.
  - No parent (root span at the edge) → execute the configured root sampler (`TraceIDRatioBased`, route rules, or debug override).
- **Result:** One edge decision governs the entire distributed call tree with zero central coordination.

### Consistent Probability Sampling (`trace_id` + `tracestate`)
Because every span in a trace shares the same 128-bit `trace_id`, hashing or comparing its randomness bits against a threshold lets any hop or collector make the **exact same deterministic decision** without shared state.

OpenTelemetry extends this via W3C `tracestate` (carrying an explicit sampling threshold such as `ot=th:<hex_threshold>`):
- Downstream collectors and backends can read the **exact sampling probability / adjusted count (`sample_rate`)** directly from the trace context.
- This makes **multi-stage (hybrid head + tail) sampling** mathematically composable without distorting downstream counts or aggregations.

### Tail Sampling Routing: `trace_id` as the Sharding Key
With tail sampling, services emit all spans (`sampled = 1`), so `traceparent` no longer makes the drop decision—instead, **`trace_id` becomes the sharding key**.

Placing stateful tail-sampling collectors behind a naive round-robin load balancer breaks traces: Service A's `200 OK` spans hit Collector 1 (and get dropped), while Service B's `500` error span hits Collector 2 (and gets kept as an orphan).

Production tail sampling uses a **two-tier collector topology** (see [OpenTelemetry Collector Gateway](https://opentelemetry.io/docs/collector/deploy/gateway/) and [Delivery Pipelines: Amazon EKS and AWS Lambda](../events/delivery_pipelines_eks_and_lambda.md)):

```text
Services / DaemonSets (emit 100% of spans)
   │
   ▼
Tier 1: Stateless Routing / Load-Balancing Layer
   │  Consistent hash on trace_id (every span of a trace → same Tier 2 pod)
   ▼
Tier 2: Stateful Tail-Sampling Collectors
   │  1. Derive exact RED / SLI metrics BEFORE sampling drops spans
   │  2. Buffer spans per trace_id for decision_wait (e.g., 10–30s)
   │  3. Evaluate policies: 100% errors, 100% slow (> p99), sample routine 200s
   ▼
Observability Vendor / Backend
```

---

## 4. Real-World Context Propagation Pitfalls

1. **Untrusted external `traceparent` headers (Telemetry Billing DoS):**
   - Never blindly honor incoming `traceparent` headers with `sampled = 1` from the public internet.
   - A misbehaving client or attacker sending `traceparent: 00-...-01` on every request bypasses your head sampler and forces `100%` trace ingestion across your entire backend.
   - **Fix:** Strip, ignore, or re-root untrusted external trace headers at the public edge gateway (optionally recording the external ID as a span attribute or link if needed for partner debugging).

2. **Async boundaries (SQS, Kafka, EventBridge, cron):**
   - HTTP/gRPC frameworks auto-propagate `traceparent` out of the box, but message queues and scheduled jobs frequently drop context unless producers explicitly inject `traceparent` into message attributes/headers and consumers extract it (see [OpenTelemetry Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/)).
   - When context breaks at a queue, the consumer starts a brand-new root trace with an independent sampling roll—severing upstream causality.

3. **Batch fan-in and span links:**
   - A batch worker pulling 500 messages from 500 different upstream traces cannot have 500 parent spans.
   - Model batch consumption with **span links** rather than a single parent-child relationship—and recognize that `ParentBased` head sampling does not automatically cascade across multiple links the way it does for a single parent.

4. **Tail wait-window splits on slow async workflows:**
   - If an HTTP ingress completes in `50 ms` and a downstream queue worker runs `5 minutes` later, the Tier 2 tail sampler's `30 s` decision buffer has already flushed and made its keep/drop decision.
   - Do not try to hold minutes or hours of spans in collector RAM; instead, treat synchronous ingress and delayed async workers as linked traces correlated by `trace_id` or business entity ID (e.g., `order_id`, `workflow_id`).

---

## See Also

- [Why We Sample and the Sampling Litmus Test](./why_we_sample_and_the_sampling_litmus_test.md)
- [`sample_rate` Math and Statistical Pitfalls](./sample_rate_math_and_statistical_pitfalls.md)
- [Delivery Pipelines: Amazon EKS and AWS Lambda](../events/delivery_pipelines_eks_and_lambda.md)
- [Wide Event Implementation and Lifecycle](../events/implementation_and_lifecycle.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)
- [OpenTelemetry: Sampling](https://opentelemetry.io/docs/concepts/sampling/)
- [OpenTelemetry: Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry: Tracing SDK Specification (Sampling)](https://opentelemetry.io/docs/specs/otel/trace/sdk/#sampling)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [AWS X-Ray: Configuring Sampling Rules](https://docs.aws.amazon.com/xray/latest/devguide/xray-console-sampling.html)

---

← **Previous:** [7.1 Why We Sample and the Sampling Litmus Test](./why_we_sample_and_the_sampling_litmus_test.md) | [Chapter 7](./README.md) | [Table of Contents](../README.md) | **Next:** [7.3 `sample_rate` Math and Statistical Pitfalls](./sample_rate_math_and_statistical_pitfalls.md) →
