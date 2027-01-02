*[Observability & Me](../README.md) › [Chapter 4: Instrumentation and Business Outcomes](./README.md) › Section 4.1*

# Critique of Traditional Coupled Observability

In the traditional observability approach, observability code runs alongside business code to emit metrics, logs, and traces. Business code holds its own domain perspective of success and failure; observability code attempts to mirror that outcome in telemetry—and typically generates large volumes of data in the process.

This note examines the structural tensions built into that model.

---

## 1. Telemetry as a "Secondary Narrator"

Business code executes real state transitions; observability code sits next to it emitting side-effects to *narrate* what happened. Because the narration is decoupled from the state transition itself, it is always an approximation:

- Even on happy paths, engineers maintain **two parallel representations** of every business outcome—the domain logic and the telemetry code describing it.
- Under crashes, timeouts, or backpressure, the narration can silently diverge from actual persisted state (see [The Non-Atomic Dual-Write Problem](../audit_logging/proof_of_work_attempted.md#the-non-atomic-dual-write-problem)).

---

## 2. Semantic Impedance Mismatch (Technical Signals ≠ Business Outcomes)

Traditional telemetry—especially auto-instrumentation—classifies execution using **transport and runtime primitives** (HTTP status codes, gRPC codes, uncaught exceptions, latency). Business code operates in **domain outcomes** (*order fulfilled*, *soft decline*, *fraud rejection*, *partial fulfillment*, *degraded fallback*).

That gap produces three recurring distortions:

| Distortion | What Happens | Example |
| :--- | :--- | :--- |
| **False positives (noise)** | Expected business outcomes are recorded as technical errors, polluting alerts and SLO error budgets. | Validation rejections (`400`), lookup misses (`404`), fraud declines, or intentional load shedding logged as `ERROR` or counted as failures. |
| **False negatives (silent failures)** | Business failures hide behind technically healthy signals. | An `HTTP 200` carrying a GraphQL/application error payload, a swallowed exception returning stale fallback data, or an enqueued job that dead-letters downstream. |
| **Ambiguous intermediate states** | Local technical signals contradict end-to-end business reality. | Transient retries emit errors even when the transaction ultimately succeeds; or every individual service call returns `OK` while a cross-step business invariant is violated. |

---

## 3. The Three-Pillar Multiplication Tax

Treating metrics, logs, and traces as separate pipelines written alongside application code encourages **triplicate recording** of the same business event:

1. Increment a metric counter (`orders_failed_total{reason=...}`),
2. Emit one or more log lines (`"Order failed: ..."`),
3. Attach attributes, span events, and `ERROR` status to a trace span.

Because each pillar has blind spots—metrics shed high-cardinality context, logs lose call-graph causality, traces are heavily sampled—engineers hedge by emitting all three and layering auto-instrumentation underneath (recording every SQL query, cache lookup, and HTTP hop).

The result is **defensive over-capture**: a single business decision fans out into dozens of technical telemetry records. Ingestion and storage costs climb, high-cardinality labels strain metric stores, and "haystack inflation" makes answering a basic question—*"did this customer's checkout actually succeed?"*—harder, not easier.

---

## 4. Interleaved Code Pollution

Manual instrumentation weaves observability plumbing directly into business logic: span lifecycles, context propagation, `try/catch/finally` wrappers, log formatting, and metric label maps.

- A short business rule routinely expands to two or three times its size once telemetry calls are interleaved.
- Control flow becomes harder to read, review, and refactor because domain intent and observational side-effects are tangled in the same functions.

---

## 5. Untested Shadow Code and Silent Drift

Business logic is protected by type systems, unit/integration tests, and user-facing regressions. Observability code sitting alongside it rarely receives the same test coverage:

- When an engineer introduces an early `return`, refactors exception handling, adds a fallback path, or renames an internal enum, the business logic keeps working while the adjacent telemetry silently stops firing or emits stale labels.
- Teams typically discover that their dashboards or alerts drifted **mid-incident**, when they depend on them most.

---

## 6. Runtime Overhead and Reliability Inversion

Executing observability code inside the business hot path is not free—string formatting, JSON serialization, lock contention on metric registries, memory allocations/GC pressure, and exporter queues all consume resources (see [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)).

Traditional telemetry also suffers from **reliability inversion**:

- Under normal load, systems emit high volumes of routine "everything is fine" telemetry.
- Under heavy load or cascading failure—when visibility matters most—error logging spikes, SDK buffers saturate, and best-effort exporters drop telemetry (or worsen application latency).

---

## 7. Blindness Across Async and Long-Lived Lifecycles

Request-scoped traces and point-in-time metrics map cleanly onto synchronous request/response hops, but real business outcomes often span message queues, scheduled jobs, webhooks, retries, and compensating sagas over minutes or hours. Reconstructing a single end-to-end business outcome across fragmented traces and log queries is slow and brittle.

---

## See Also

- [Patterns for Business-Aligned Telemetry](./patterns_for_business_aligned_telemetry.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](./business_truth_vs_diagnostic_telemetry.md)
- [Observability & Me](../README.md) — *"Telemetry (logs, traces, metrics) is observational and best-effort."*
- [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Heisenbugs and the Observer Effect](../distributed_failure_modes/heisenbugs_and_observer_effect.md)
- [Instrumentation](../terms/instrumentation.md)
- [Observability](../terms/observability.md)

---

← **Previous:** [Chapter 4: Instrumentation and Business Outcomes](./README.md) | [Chapter 4](./README.md) | [Table of Contents](../README.md) | **Next:** [4.2 Patterns for Business-Aligned Telemetry](./patterns_for_business_aligned_telemetry.md) →
