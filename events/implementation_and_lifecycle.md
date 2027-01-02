*[Observability & Me](../README.md) › [Chapter 5: Canonical Log Lines and Wide Events](./README.md) › Section 5.2*

# Wide Event Implementation and Lifecycle

The value of [Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md) depends on keeping instrumentation out of business code. In practice, that is achieved by binding an **event accumulator** to the request or job lifecycle and emitting it **once** at the boundary.

---

## 1. The Core Mechanism: Request-Scoped Event Bag + Boundary Middleware

Rather than passing a logger through every function signature or scattering log statements across layers, attach a mutable **event bag** to the execution context:

- **Go:** `context.Context`
- **Node.js / TypeScript:** `AsyncLocalStorage`
- **Python:** `contextvars.ContextVar`
- **Java / JVM:** `ScopedValue`, `ThreadLocal`, or OpenTelemetry `Context`

### Lifecycle Flow

1. **Ingress (middleware / job wrapper):** Create a fresh wide event with envelope fields (`service`, `version`, `env`, `trace_id`, `request_id`, start time).
2. **Execution (middleware, auth, domain, clients):** Layers enrich the active event in place—setting domain fields (`tenant_id`, `order_id`, `outcome`) and incrementing dependency rollups (`db.query_count`, `db.duration_ms`, `payment.attempts`).
3. **Egress (`finally` / `defer`):** Finalize `duration_ms` and status, classify any unhandled exception as `outcome=system_failed`, scrub sensitive fields, derive low-cardinality metrics, and emit **one** structured record.

---

## 2. Two Implementation Paths: Log-Backed vs. Span-Backed

| Approach | How It Works | Strengths | Trade-Offs |
| :--- | :--- | :--- | :--- |
| **Canonical JSON log line** | Middleware writes one JSON object per unit of work to `stdout` (or an async log buffer), shipped by Fluent Bit, Vector, or the [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/). | Zero tracing infrastructure required; works in legacy apps, cron jobs, and serverless (pairs cleanly with AWS EMF); easy to inspect locally. | Does not carry a parent/child call graph on its own unless correlated via `trace_id` and `span_id`. |
| **Enriched OTel root span** | Reuses the service's active OpenTelemetry root span (`span.setAttribute(...)`) as the event bag; emits when `span.end()` runs. | No custom context-bag library to maintain; built-in [Context Propagation](https://opentelemetry.io/docs/concepts/context-propagation/) and distributed call-graph causality; metrics can be derived downstream via collector connectors. | Requires tracing pipelines and careful tail-sampling rules so critical business outcomes are not dropped at the head. |

Many teams start with **canonical JSON logs** for immediate simplicity—including `trace_id` and `span_id` in the envelope—or unify onto **enriched OTel root spans** once their backend supports high-cardinality span querying and tail sampling.

---

## 3. Handling Concurrency and Async Boundaries

Concurrency is the easiest place to introduce subtle bugs into a wide-event accumulator:

- **In-request parallelism (fan-out):** If a handler spawns concurrent tasks/goroutines/threads that update the same request's event (for example, incrementing `db.query_count` or accumulating `downstream.duration_ms`), the event bag must be **thread-safe** (using a mutex or atomic counters).
- **Detached background work:** Fire-and-forget tasks, queue consumers, and scheduled workers must **never** mutate a parent HTTP request's event bag—that parent event may already have been emitted. Instead, propagate correlation IDs (`trace_id`, `order_id`, `parent_request_id`) and start a **new** wide event scoped to the async job's own unit of work.
- **Keep last-write semantics explicit:** Use `set_if_absent()` for default fallbacks (such as generic `system_failed`) so boundary middleware does not overwrite a more specific domain classification already set by business code.

---

## 4. The Platform / Infrastructure Golden Path

Connecting back to [Business Truth vs. Diagnostic Telemetry](../instrumentation/business_truth_vs_diagnostic_telemetry.md), wide events succeed across an organization when **Infrastructure / Platform teams make the right path the easiest path**:

1. **Ship one standard middleware / job wrapper** per language that automatically handles envelope fields, `trace_id` extraction, HTTP/gRPC/queue timings, and safe `finally` emission.
2. **Auto-collect dependency rollups** inside standard DB, cache, and HTTP client wrappers (`db.query_count`, `db.duration_ms`, `http.client.retries`) so product teams never track them manually.
3. **Bake guardrails into the emitter:** centralize PII/secret scrubbing, field-size truncation, and a standard `outcome` enum so individual services cannot accidentally leak secrets or drift in naming.
4. **Leave Product engineers with minimal surface area:** 3–5 explicit domain enrichment lines at the use-case boundary, rather than dozens of ad-hoc log statements and metric registrations.

---

## 5. Language-Agnostic Middleware Blueprint

### Platform Core: Wide Event Accumulator and Guardrails

```text
COMPONENT WideEvent:
    STATE:
        start_time   = monotonic_now()
        envelope     = { service, version, env, host, trace_id, span_id, request_id }
        attributes   = empty map
        rollups      = empty map     // numeric counters & accumulated durations
        dropped      = 0

    // --- Minimal API exposed to callers (all operations thread-safe) ---

    OPERATION set(key, value):
        IF attributes has reached MAX_FIELDS and key is new:
            increment dropped
            RETURN
        attributes[key] = sanitize(key, value)

    OPERATION set_if_absent(key, value):
        IF key not in attributes:
            set(key, value)

    OPERATION set_outcome(outcome, reason = none):
        ASSERT outcome IN { succeeded, business_rejected, degraded, system_failed }
        set("outcome", outcome)
        IF reason is present:
            set("outcome.reason", reason)

    OPERATION increment(key, delta = 1):
        rollups[key] = rollups.get(key, 0) + delta

    OPERATION add_duration(key, elapsed_ms):
        rollups[key] = rollups.get(key, 0) + elapsed_ms

    // --- Centralized Guardrails ---

    FUNCTION sanitize(key, value):
        IF key matches SENSITIVE_PATTERNS (token, secret, password, auth, card, pii):
            RETURN "[REDACTED]"
        IF value is a nested object or unbounded list:
            RETURN "[DROPPED_COMPLEX_TYPE]"
        IF value is a string longer than MAX_LENGTH:
            RETURN truncate(value, MAX_LENGTH)
        RETURN value

    OPERATION finalize():
        RETURN merge(
            { timestamp: utc_now(), duration_ms: monotonic_now() - start_time },
            envelope,
            attributes,
            rollups,
            (if dropped > 0: { "telemetry.dropped_fields": dropped })
        )
```

### Platform Ingress Middleware (Boundary + Derived Metrics + Sampling)

```text
MIDDLEWARE handle_unit_of_work(request, next_handler):
    trace_context = extract_trace_headers(request)
    event         = new WideEvent(envelope from platform config + trace_context)

    event.set("route", request.templated_route)     // e.g. "/orders/:id", never raw URL
    event.set("method", request.method)

    // Bind event to request-scoped execution context (context propagation)
    WITH active_event = event:
        TRY:
            response = next_handler(request)
            event.set("status_code", response.status)

            // Fallback classification only if business code did not set one explicitly
            IF response.status >= 500:
                event.set_if_absent("outcome", "system_failed")
            ELSE IF response.status >= 400:
                event.set_if_absent("outcome", "business_rejected")
            ELSE:
                event.set_if_absent("outcome", "succeeded")

            RETURN response

        ON UNHANDLED ERROR err:
            event.set("status_code", 500)
            event.set_if_absent("outcome", "system_failed")
            event.set("error.type", err.type)
            event.set("error.code", err.code)
            RETHROW err

        FINALLY:
            record = event.finalize()

            // Step 1: Always derive low-cardinality metrics BEFORE sampling
            emit_red_metrics(
                route        = record.route,
                outcome      = record.outcome,
                status_class = status_class(record.status_code),
                duration_ms  = record.duration_ms
            )

            // Step 2: Decide whether to retain the raw wide event
            IF should_keep(record):
                emit_structured_event(record)


RULE should_keep(record):
    IF record.outcome IN { system_failed, degraded }: RETURN true
    IF record.duration_ms >= SLOW_THRESHOLD_MS:       RETURN true
    IF record.debug_force_sample == true:             RETURN true

    // Sample routine happy-path events and attach sample_rate for accurate rollups
    IF random_chance(HAPPY_PATH_SAMPLE_RATE):
        record.sample_rate = 1 / HAPPY_PATH_SAMPLE_RATE
        RETURN true
    RETURN false
```

*(For queue consumers or scheduled jobs, the same middleware runs around each message or batch chunk—swapping `route`/`method` for `queue`/`job_name`/`attempt`—so async work always gets its own isolated wide event.)*

### Platform Client Wrappers (Automatic Dependency Rollups)

```text
WRAPPER database_execute(query):
    start = monotonic_now()
    TRY:
        RETURN execute_raw(query)
    FINALLY:
        event = get_active_event_or_noop()
        event.increment("db.query_count")
        event.add_duration("db.duration_ms", monotonic_now() - start)


WRAPPER downstream_call(target_service, request):
    start = monotonic_now()
    TRY:
        (result, attempts) = call_with_retry_and_jitter(target_service, request)
        RETURN result
    FINALLY:
        event = get_active_event_or_noop()
        event.increment("downstream." + target_service + ".calls")
        event.increment("downstream." + target_service + ".retries", attempts - 1)
        event.add_duration("downstream." + target_service + ".duration_ms", monotonic_now() - start)
```

### Product / Domain Boundary (Application Usage)

```text
HANDLER checkout(request):
    event = get_active_event_or_noop()
    event.set("tenant_id", request.auth.tenant_id)
    event.set("customer_tier", request.auth.tier)

    result = place_order(request.cart)

    event.set("order_id", result.order_id)
    event.set_outcome(result.outcome, reason = result.reason)

    RETURN map_to_response(result)
```

---

## 6. Integrating with OpenTelemetry (`SpanProcessor` Bridge)

When OpenTelemetry tracing and auto-instrumentation are already present, Infrastructure/Platform does not need to duplicate framework instrumentation or wrap every database driver and HTTP client manually.

### `trace_id` and `span_id`: Envelope Context, Not Custom Attributes
In OpenTelemetry's data model (both Spans and OTLP LogRecords), `trace_id` and `span_id` are **first-class top-level context fields**, not regular key-value attributes:

- **Span-backed wide events (or OTLP Logs):** `trace_id` and `span_id` are populated automatically by the SDK—do not duplicate them as custom attributes.
- **Plain `stdout` JSON canonical logs:** Read `active_span_context.trace_id` and `span_id` from the active OTel context and place them in the JSON envelope so collectors and backends correlate the log line with the distributed trace.

### Reusing Framework Semantic Conventions via a `SpanProcessor`
OTel auto-instrumented frameworks (HTTP servers, gRPC, messaging consumers) already attach [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/concepts/semantic-conventions/) (`http.request.method`, `http.route`, `http.response.status_code`, `messaging.system`) to the **root span**, while auto-instrumented clients attach dependency attributes (`db.system`, `http.client.*`) to **child spans**.

By registering a single lightweight `SpanProcessor` (part of the [OpenTelemetry Trace SDK](https://opentelemetry.io/docs/specs/otel/trace/sdk/)), Platform can reuse all framework attributes and automatically roll up child-span metrics onto the wide event:

```text
SPAN_PROCESSOR WideEventBridge:

    ON_START(span, parent_context):
        IF span is the local service root span (server / consumer):
            attach a new WideEvent accumulator to parent_context

    ON_END(finished_span):
        event = lookup_active_wide_event(finished_span.trace_id, root_span_id)
        IF event is none:
            RETURN

        elapsed_ms = finished_span.end_time - finished_span.start_time

        // 1. Child spans: roll up dependency counts & durations automatically
        IF finished_span is a child span:
            IF finished_span.attributes contains "db.system":
                event.increment("db.query_count")
                event.add_duration("db.duration_ms", elapsed_ms)
            ELSE IF finished_span.attributes contains "server.address" (outbound client):
                target = finished_span.attributes["server.address"]
                event.increment("downstream." + target + ".calls")
                event.add_duration("downstream." + target + ".duration_ms", elapsed_ms)
            RETURN

        // 2. Local root span: copy framework-populated OTel semantic attributes & emit
        FOR EACH (key, value) IN finished_span.attributes:
            event.set_if_absent(key, value)   // preserves explicit domain overrides

        IF emitting_canonical_json_log:
            record = event.finalize()         // includes trace_id & span_id in envelope
            emit_red_metrics(record)
            IF should_keep(record):
                emit_structured_event(record)
```

*(If your backend uses the OTel root span itself as the wide event, the `SpanProcessor` simply writes the rolled-up `db.*` and `downstream.*` attributes onto the root span before it ends—eliminating a separate JSON log pipeline altogether.)*

---

## See Also

- [Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md)
- [Wide Event Pitfalls, Edge Cases, and Trade-Offs](./pitfalls_and_tradeoffs.md)
- [Delivery Pipelines: Amazon EKS and AWS Lambda](./delivery_pipelines_eks_and_lambda.md)
- [Patterns for Business-Aligned Telemetry](../instrumentation/patterns_for_business_aligned_telemetry.md)
- [Business Truth vs. Diagnostic Telemetry (and Who Owns What)](../instrumentation/business_truth_vs_diagnostic_telemetry.md)
- [Instrumentation](../terms/instrumentation.md)
- [Context](../terms/context.md)

---

← **Previous:** [5.1 Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md) | [Chapter 5](./README.md) | [Table of Contents](../README.md) | **Next:** [5.3 Wide Event Pitfalls, Edge Cases, and Trade-Offs](./pitfalls_and_tradeoffs.md) →
