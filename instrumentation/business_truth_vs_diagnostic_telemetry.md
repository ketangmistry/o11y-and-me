*[Observability & Me](../README.md) › [Chapter 4: Instrumentation and Business Outcomes](./README.md) › Section 4.3*

# Business Truth vs. Diagnostic Telemetry (and Who Owns What)

[Patterns for Business-Aligned Telemetry](./patterns_for_business_aligned_telemetry.md) improves how observability pipelines capture business context. This note asks the deeper architectural—and organizational—question:

> Should business success and failure even be tracked through traditional observability pipelines at all?

As noted in [README.md](../README.md), *telemetry (logs, traces, metrics) is observational and best-effort*. Observability pipelines are built for low overhead, sampling, and fast triage. Business outcomes (*Did the payment clear? How many orders are stalled? Did revenue drop?*) demand **exactness, durability, and state awareness**. Forcing one system to do both leaves teams either paying huge bills for un-sampled telemetry or relying on dashboards that drift from reality.

---

## Alternative Paradigms for Tracking Business Truth

Instead of relying on best-effort observational side-effects to mirror business outcomes, four paradigms observe **authoritative state and execution** directly:

### 1. State-Based and Invariant Monitoring
Observe durable business state directly rather than reconstructing it from emitted logs or counters:

- **Stuck-state and invariant monitors:** Alert on durable state conditions—for example, *orders stuck in `AUTHORIZED` without reaching `FULFILLED` for more than 15 minutes*, *unreconciled ledger rows*, or *non-empty dead-letter queues*.
- **Continuous reconciliation:** Compare two systems of record (such as an internal order database vs. payment-provider settlement). Reconciliation catches silent business failures that return `HTTP 200` across every trace and log line.
- **Why it works:** Eliminates dual-write drift, handles long-lived async lifecycles naturally, and catches crashes where a process died before emitting *any* telemetry.

### 2. Durable Domain Events (Outbox, CDC, Event Sourcing)
When a system uses a [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html), Change Data Capture ([Debezium](https://debezium.io/documentation/reference/stable/architecture.html)), or Event Sourcing, every real business outcome produces a durable, schema-enforced event inside the state transaction itself:

- Business KPIs, funnel tracking, and SLA monitors subscribe directly to that durable stream (or downstream analytical store).
- There is **no parallel observability code** trying to replicate business outcomes—the business outcome *is* the event.

### 3. Durable Execution / Workflow Engines
For multi-step, asynchronous business processes (checkout, onboarding, fulfillment), durable workflow engines (such as [Temporal](https://docs.temporal.io/workflows), AWS Step Functions, or Restate) persist every step transition, retry, timer, compensation, and terminal state as durable execution history:

- Answering *"did customer X's order complete, where is it stuck, and why did step 3 retry?"* becomes a direct query against workflow state—exact, un-sampled, and free of manual trace stitching across queues and cron jobs.

### 4. Outside-In / Synthetic Business Verification
Instead of trusting internal application telemetry to report *"checkout is healthy,"* run continuous **synthetic business probes**—real end-to-end canary transactions exercising the customer-facing path. Outside-in verification catches broken configurations, silent domain failures, and third-party regressions even when internal metrics stay green.

---

## Putting Observability Back in Its True Lane

This shift does not replace OpenTelemetry, logs, traces, or metrics—it **stops misusing them**:

| Question | Right Source of Truth |
| :--- | :--- |
| **What happened to the business?** *(Did the order complete, stall, or reconcile?)* | Authoritative state, durable domain events (outbox/CDC), durable workflows, reconciliation, outside-in synthetics |
| **Why did the system behave that way?** *(Why was latency 4s, which lock contended, which dependency timed out?)* | Observability pipelines (auto-instrumentation, eBPF, wide events, traces, profiling, infrastructure metrics) |

Connect the two with a shared correlation ID (`order_id`, `workflow_id`, or `trace_id`).

Once observability pipelines are no longer forced to act as a lossless business ledger:
- Telemetry volume can shrink dramatically, and aggressive sampling becomes safe.
- Business code stays clean of duplicated metrics and logging plumbing.
- Observability focuses on what it is uniquely good at: **explaining emergent runtime behavior** (*observe-right*).

---

## Organizational Reality: Who Owns the Business Outcome?

The technical split above maps directly onto an organizational tension—especially in companies where **SRE is rebranded as Infrastructure**.

### How Ownership Splits in Mature Organizations

| Team | Primary Ownership | Their SLOs | Primary Customer |
| :--- | :--- | :--- | :--- |
| **Product / Domain Engineering** | Business logic, domain state, and **actual business outcomes**. | **User/business-facing SLOs** (e.g., checkout completion rate, fulfillment freshness). | End users / the business |
| **Platform / Infrastructure** *(often "SRE rebranded as Infra")* | Shared execution substrate—compute, network, databases, queues, CI/CD, and the **observability platform / golden paths**. | **Platform & infra SLOs** (cluster uptime, DB availability, telemetry pipeline delivery, ingress latency). | Product engineers |
| **SRE (Classic / Embedded)** | Systemic reliability, error-budget governance ([Embracing Risk](https://sre.google/sre-book/embracing-risk/)), capacity, and incident response structure. | **Co-owns user-facing SLOs** with Product as an independent guardrail (e.g., error-budget enforcement). | End users (reliability) and Product (guardrails) |

Even in classic embedded SRE, SREs co-own the **reliability of a user journey**, not the domain logic itself. When SRE is rebranded as **Infrastructure**, the center of gravity shifts even more toward shared foundations and tooling.

### The "Responsibility Without Authority" Trap

When an Infrastructure-branded SRE team is expected to monitor and guarantee business health without owning business code or domain schemas, a predictable anti-pattern emerges:

1. Infrastructure lacks control over domain models and business logic, so its only lever is **observing from the outside**—auto-instrumentation agents, HTTP/CPU/latency metrics, and high-volume log/trace ingestion.
2. Product teams assume *"Infrastructure / Observability has dashboards for that,"* so domain-level visibility (typed outcomes, stuck-state checks, reconciliation, durable events) is never built.
3. Infrastructure gets paged for noisy technical proxies (`5xx` bursts, CPU spikes) while silent business failures (`HTTP 200` carrying broken domain logic, stalled async jobs) go undetected until customers or finance report them.

### The Healthy Boundary

- **Product Engineering owns *Business Truth*** — defining what success, business rejection, and degradation mean; monitoring authoritative state and reconciliation; and owning primary on-call for domain logic failures.
- **Infrastructure / SRE owns *Diagnostic Capability and the Substrate*** — keeping the underlying platform reliable, providing paved observability roads (auto-instrumentation/eBPF, OTel pipelines, wide-event templates, SLO/synthetic tooling), and diagnosing systemic runtime failures (*why* things slowed down, deadlocked, or saturated).
- **The handshake between them** is a shared correlation ID and agreed-upon **SLOs**—Product defines *what* good looks like for the business, and Infrastructure/SRE makes it cheap, reliable, and low-friction to measure and diagnose.

---

## See Also

- [Critique of Traditional Coupled Observability](./critique_of_traditional_coupled_observability.md)
- [Patterns for Business-Aligned Telemetry](./patterns_for_business_aligned_telemetry.md)
- [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Why We Sample and the Sampling Litmus Test](../sampling/why_we_sample_and_the_sampling_litmus_test.md)
- [Cause vs. Symptom and Alerting](../root_cause/cause_vs_symptom_and_alerting.md)
- [Static Analysis & AI Audits vs. Runtime Observability](../distributed_failure_modes/static_analysis_vs_runtime_observability.md)
- [Observability & Me](../README.md)

---

← **Previous:** [4.2 Patterns for Business-Aligned Telemetry](./patterns_for_business_aligned_telemetry.md) | [Chapter 4](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 5: Canonical Log Lines and Wide Events](../events/README.md) →
