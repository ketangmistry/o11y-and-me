*[Observability & Me](../README.md) › [Chapter 6: Audit Logging and Proof of Work](./README.md) › Section 6.1*

# Audit Logging: Proof of Work Attempted

## What It Is

In day-to-day engineering, **audit logging** often refers to log events written to a file or `stdout` to leave a trail showing that an application process actually ran and attempted a unit of work—sometimes called **"proof of work attempted"**.

Examples include:
- A scheduled job logging that it started, how many records it picked up, and when it finished.
- A message consumer logging that it received and processed (or failed to process) a specific event.
- A service logging key state transitions (e.g., payment initiated, webhook dispatched).

## Operational vs. Security/Compliance Audit Logs

It helps to distinguish two different things people call "audit logging":

- **Operational / Engineering audit logs ("proof of work attempted"):** Written for engineers to verify execution, trace progress, and debug silent failures. Typically emitted to `stdout` or local files and collected by a telemetry pipeline.
- **Security / Compliance audit logs:** Written for governance, forensics, and regulation (who did what, to which resource, and when). These require stronger guarantees—immutability, strict retention, and reliable delivery—that best-effort `stdout` logging alone does not provide.

## Why "Attempted" Matters: Nuances, Pros, and Cons

Logging an *attempt* sits in the gap between **intent** ("the process started or tried to do X") and **reality** ("X actually took effect"). Understanding that gap reveals why this pattern is both widely useful and easy to misuse.

### Pros

- **Exposes silent failures and mid-flight crashes:** If an application only logs upon completion, a process that hangs, deadlocks, OOM-kills, or gets evicted leaves no trail at all. A "started/attempting" log with no matching completion log immediately flags abandoned or stuck work.
- **Separates "never triggered" from "triggered and failed":** During incident triage, knowing whether a cron job, queue consumer, or handler actually fired quickly narrows down the failure domain (scheduler/trigger issue vs. application/downstream issue).
- **Makes retries and partial progress visible:** When a batch job processes 40 of 100 records before timing out, or a worker retries a flaky downstream call, attempt logs show how far execution got and how many tries occurred.
- **Low barrier to adoption:** Emitting structured lines to `stdout` or a file works everywhere—legacy services, cron scripts, CLI tools, and containers—without requiring full tracing infrastructure upfront.

### Cons & Pitfalls

- **False confidence ("log-driven truth"):** A log line only proves execution reached that statement, not that the side effect actually succeeded or persisted. Logging `"Sent email"` or `"Updated record"` before a transaction commits—or before checking an async response—can make failed work look successful.
- **Non-atomic dual writes (logs vs. real state):** Performing the actual work and writing a log entry are two separate operations with no shared transaction—leaving the log trail able to drift out of sync with reality (see [The Non-Atomic Dual-Write Problem](#the-non-atomic-dual-write-problem)).
- **Inferring success from silence:** Teams frequently log `"Processing order 123"` on entry without a paired terminal log (`succeeded`, `failed`, `skipped`, `timed_out`). Relying on the *absence* of an error log to assume success is brittle, especially when logs can be dropped or truncated.
- **Log volume, cost, and signal dilution:** Logging both start and end events for high-throughput paths doubles log volume and ingestion costs. When applied to every fine-grained step rather than meaningful work boundaries, it turns into noise that hides real anomalies.
- **Best-effort delivery:** File and `stdout` logging is typically buffered and asynchronous. Full disks, container restarts, log rotation, or backpressured log shippers can drop lines—meaning a missing log entry does not strictly prove work was never attempted.

## What Makes It Useful

Connecting back to [Logs](../terms/logs.md) and [Context](../terms/context.md), an operational audit log is most valuable when it is **structured** and carries **context**:

- **Timestamp** — when the attempt started or completed.
- **Correlation / Context** — `trace_id`, `span_id`, `job_id`, or business entity ID.
- **Action & Explicit Outcome** — what work was attempted and its terminal state (`succeeded`, `failed`, `skipped`, `retried`), logged *after* the result is known.
- **Duration / Scope** — e.g., elapsed time, batch size, or attempt number.

## Relationship to Modern Observability

In OpenTelemetry, "proof of work attempted" overlaps heavily with other signals:

- **[Spans](../terms/span.md)** naturally model a single unit of work with start time, duration, attributes, and status—without manually pairing "started" and "finished" log lines.
- **Metrics** are better suited for counting attempts, successes, retries, and failures at high volume without paying per-event log storage costs.

Structured operational audit logs still earn their place at low-to-moderate volume business boundaries, in batch/cron workloads or legacy services without tracing, and as contextual events correlated with a trace.

## The Non-Atomic Dual-Write Problem

Changing real system state (e.g., a database `COMMIT`, a payment API call, a queue publish) and emitting telemetry are two separate operations with no shared transaction. Switching from logs to distributed tracing does **not** solve this—and can sometimes widen the failure window because OpenTelemetry SDKs typically buffer and batch-export spans asynchronously (e.g., via [`BatchSpanProcessor`](https://opentelemetry.io/docs/specs/otel/trace/sdk/#batching-processor)).

### Failure Modes

1. **Work succeeded, telemetry lost:** The database commits, and milliseconds later the process gets `SIGKILL`'d, OOM-killed, or the telemetry collector drops buffered logs/spans under backpressure. The state changed, but no record of the work reaches the telemetry backend.
2. **Telemetry says `OK`, work was undone:** A log entry is written—or a child span for an `INSERT`/`UPDATE` finishes with `OK`—and a later step in the same transaction fails and triggers a `ROLLBACK`. Viewed in isolation, the telemetry makes it appear the write persisted.
3. **Telemetry says `ERROR`, work actually succeeded:** A network timeout on a `COMMIT` or downstream HTTP call logs an error or marks a span as `ERROR`, even though the remote system finished applying the change.

### What Tracing *Does* Help With

Tracing cannot make telemetry atomic with state, but it makes discrepancies easier to diagnose—for example, showing an `INSERT` span followed by a `ROLLBACK` span under the same trace, or clarifying that a failure was a client-side timeout rather than a remote rejection.

### What Actually Solves It

Solving non-atomic dual writes requires changing **where the audit record lives**, not switching telemetry signals:

- **[Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html) / Audit Table:** Write the audit record inside the **same ACID database transaction** as the business state change—both commit or both roll back. A separate relay or CDC process can then ship the record downstream.
- **Event Sourcing / Append-only Ledger:** Make the immutable audit/event log the source of truth itself and derive state from it, removing the dual write altogether.

> Telemetry (logs, traces, metrics) is observational and best-effort. When guaranteed consistency with real state is required, the audit record must participate in the state transaction itself.

## See Also

- [Error Grouping and Deduplication](../errors/error_grouping_and_deduplication.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](../instrumentation/business_truth_vs_diagnostic_telemetry.md)

---

← **Previous:** [Chapter 6: Audit Logging and Proof of Work](./README.md) | [Chapter 6](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 7: Telemetry Sampling](../sampling/README.md) →
