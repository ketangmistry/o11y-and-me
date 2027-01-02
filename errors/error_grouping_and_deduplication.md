*[Observability & Me](../README.md) › [Chapter 8: Error Grouping and Deduplication](./README.md) › Section 8.1*

# Error Grouping and Deduplication

## The Problem

When an error condition persists in an application, the same error message and stack trace are often written repeatedly to log files or `stdout` until the underlying issue is fixed. In a traditional log explorer, this shows up as a flat flood of individual log events—making it hard to see whether you are looking at one recurring bug or several distinct failures, and burying unrelated signals in noise.

A more useful mental model flips this around: **a single canonical error** (with its stack trace and metadata) paired with **a timeline and list of occurrences**.

## How Observability Vendors Flip the View

### 1. Error Fingerprinting & Issue Grouping

*Examples: [Sentry Issue Grouping](https://docs.sentry.io/concepts/data-management/event-grouping/), [Bugsnag Error Grouping](https://docs.bugsnag.com/product/error-grouping/), [Rollbar Grouping](https://docs.rollbar.com/docs/grouping-algorithm), [Datadog Error Tracking](https://docs.datadoghq.com/error_tracking/), [Google Cloud Error Reporting](https://docs.cloud.google.com/error-reporting/docs), [New Relic Errors Inbox](https://docs.newrelic.com/docs/triage-inbox/errors-inbox/)*

Instead of displaying raw log rows, the platform computes a **fingerprint** (a stable hash/signature) for each incoming error event and collapses matching occurrences into a single **Issue**:

- **How fingerprinting works:** Combines exception type, normalized stack frames (typically prioritizing *in-app* frames and tolerating minor line-number drift), and a normalized error message (stripping dynamic values like UUIDs, timestamps, or numeric IDs). Most tools also support custom fingerprinting rules when defaults misgroup.
- **What the UI surfaces:**
  - One canonical error with its representative stack trace and metadata.
  - **First seen / last seen** timestamps and release/version attribution.
  - An **occurrence timeline** (sparkline/histogram showing spikes and regressions).
  - Tag/attribute distributions (e.g., affected hosts, regions, users) plus a drill-down list of individual timestamped occurrences.
  - Lifecycle workflow states (`unresolved`, `resolved`, `ignored`, `regressed` when an error reappears in a newer release).

### 2. Log Pattern Clustering (Template Mining)

*Examples: [Datadog Log Patterns](https://docs.datadoghq.com/logs/explorer/analytics/patterns/), [New Relic Log Patterns](https://docs.newrelic.com/docs/logs/ui-data/find-unusual-logs-log-patterns/), [Elastic/Kibana Log Pattern Analysis](https://www.elastic.co/docs/solutions/observability/logs/inspect-log-anomalies), [Sumo Logic LogReduce](https://www.sumologic.com/help/docs/search/logreduce/), [Grafana Loki Patterns](https://grafana.com/docs/grafana-cloud/learn-and-build/visualizations/simplified-exploration/logs/patterns/)*

When errors only exist as plain `stdout` or file logs without rich SDK exception payloads, vendors apply **log template mining algorithms** (commonly variants of [Drain / Drain3](https://github.com/logpai/Drain3)):

- High-cardinality dynamic tokens are replaced with wildcards (e.g., `Timeout calling payment-api for order <*> after <*>ms`).
- Thousands of repeated lines collapse into one pattern row showing total count, percentage of log volume, occurrence trend over time, and representative sample logs.
- **Prerequisite for stack traces:** File/`stdout` logs must either emit structured JSON (stack trace in a single field) or configure **multiline log stitching** in the collector—otherwise every line of a stack trace is treated as a separate log event.

### 3. Trace-Derived Error Aggregation & Attribute Correlation

*Examples: [Datadog APM Error Tracking](https://docs.datadoghq.com/tracing/error_tracking/), [Elastic APM Errors](https://www.elastic.co/docs/solutions/observability/apm/errors), [New Relic Errors Inbox](https://docs.newrelic.com/docs/triage-inbox/errors-inbox/), [OpenTelemetry Exceptions Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/exceptions/), [Honeycomb BubbleUp](https://docs.honeycomb.io/investigate/analyze/identify-outliers)*

- Errors are captured as structured **[OpenTelemetry exception](https://opentelemetry.io/docs/specs/semconv/exceptions/exceptions-spans/)** span events (`exception.type`, `exception.message`, `exception.stacktrace`) rather than scraped from `stdout`.
- Vendors apply the same fingerprinting/issue grouping while automatically linking every occurrence to its full distributed trace (upstream caller, downstream dependencies, deployment version).
- Tools like **[Honeycomb BubbleUp](https://docs.honeycomb.io/investigate/analyze/identify-outliers)** complement stack-trace grouping by comparing error events against healthy baseline events to surface which high-cardinality attributes (e.g., a specific `tenant_id`, `region`, or `build_id`) correlate most strongly with the recurring error.

### 4. Pipeline Deduplication & Log-to-Metrics Rollups

*Examples: [OpenTelemetry Collector `logdedup` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/logdedupprocessor), [Fluent Bit](https://docs.fluentbit.io/manual), syslog, [Chronosphere Telemetry Pipeline](https://docs-xcor.paloaltonetworks.com/pipeline), [Datadog Logs-to-Metrics](https://docs.datadoghq.com/logs/log_configuration/logs_to_metrics/)*

To reduce noise and ingestion cost *before* storage:

- **Windowed deduplication:** Collapses identical recurring errors within a time window into a single record carrying `count`, `first_observed_timestamp`, and `last_observed_timestamp` (similar to syslog's `"last message repeated N times"`).
- **Log-to-metrics + sampling:** Converts recurring error logs into a low-cost **counter metric** (preserving the exact occurrence time series) while retaining only a sample of full error payloads and stack traces.

## The Core Trade-off: Compression vs. Incident Granularity

The trade-offs of error grouping mirror those of [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md). Both run into the same fundamental observability tension: **compression saves cost and reduces noise, but risks stripping away the granularity engineers need during an incident.**

- **Dropping error dimensions (over-grouping distinct bugs):** Fingerprinting and pattern mining are heuristic. A generic wrapper exception (`RuntimeException`, `HTTP 500`) or an overly broad template can merge two genuinely distinct bugs into one group—making a new failure invisible inside a known issue. Conversely, dynamic text leaking into a message can *under-group* one bug into dozens of noisy issues.
- **Dropping business context (high-cardinality attributes):** Knowing *"this error happened 4,200 times between 14:00 and 14:15"* tells you the **shape** of an outage, not its **blast radius**. During an incident—or post-incident recovery—engineers often need to answer:
  - Is this affecting every user, or exclusively `customer_id=42`?
  - Which exact `order_id`s or `job_id`s failed so we can replay, reconcile, or notify affected customers?

## Ingest-Time Deduplication vs. Query-Time Grouping

Because of this risk, **where** grouping happens matters as much as **how** it happens:

- **Destructive ingest-time deduplication** (e.g., pipeline `logdedup` or pure log-to-metrics rollups): Cheap and quiet, but **irreversible**. Once individual occurrences are collapsed into a single stack trace plus counts/timestamps, per-occurrence business context (`customer_id`, `order_id`, input payload) is lost permanently.
- **Non-destructive indexing & query-time grouping** (e.g., issue trackers with indexed tags/distributions, or high-cardinality wide-event stores): Preserves the clean "single error + occurrence timeline" view at the top level while keeping per-occurrence attributes (or linked `trace_id`s and attribute breakdowns) underneath so engineers can still slice by business context during an incident.

## See Also

- [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Logs](../terms/logs.md)
- [Context](../terms/context.md)
- [Span](../terms/span.md)

---

← **Previous:** [Chapter 8: Error Grouping and Deduplication](./README.md) | [Chapter 8](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 9: Monitors, Thresholds, and SLO Burn Rates](../monitors/README.md) →
