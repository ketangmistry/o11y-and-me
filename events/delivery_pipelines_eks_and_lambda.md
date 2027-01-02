*[Observability & Me](../README.md) › [Chapter 5: Canonical Log Lines and Wide Events](./README.md) › Section 5.4*

# Delivery Pipelines: Amazon EKS and AWS Lambda

Once an application emits a [Canonical Log Line / Wide Event](./canonical_log_lines_and_wide_events.md), the Infrastructure/Platform layer is responsible for moving it reliably from compute to an observability backend. **Amazon EKS** and **AWS Lambda** use different collection mechanisms, but both can converge onto a single **Central OpenTelemetry Collector Gateway** in front of a third-party vendor.

---

## 1. Amazon EKS Pipeline

On Kubernetes, containers write to node-local storage (`/var/log/pods/...`), making the [OTel Collector Agent (DaemonSet)](https://opentelemetry.io/docs/collector/deploy/agent/) → [OTel Collector Gateway](https://opentelemetry.io/docs/collector/deploy/gateway/) pattern the standard architecture:

```text
[App Container]
   │ writes 1 single-line JSON wide event to stdout
   ▼
[Node Disk: /var/log/pods/...]
   │ tailed by filelog receiver (reassembles CRI splits, parses JSON, promotes trace_id/span_id)
   ▼
[OTel Collector DaemonSet (Node Agent)]
   │ enriches with k8sattributes (pod, namespace, deployment, node) + memory_limiter + batch
   ▼  (OTLP over internal network)
[Central OTel Collector Gateway (Deployment)]
   │ PII redaction, derived RED metrics, outcome/tail sampling, retry queue
   ▼  (OTLP / vendor exporter)
[3rd-Party Vendor]
```

### Practical EKS Gotchas
- **16 KB CRI line splitting:** `containerd` splits `stdout` lines longer than ~16 KB into partial entries. Configure the `filelog` receiver's `container` parser to reassemble partial lines before JSON parsing, and keep wide events compact.
- **Promote trace context to envelope fields:** Have the `filelog` parser map `trace_id` and `span_id` from the JSON payload into OTLP's native top-level `TraceId` and `SpanId` fields so backends correlate logs and traces automatically.
- **Span-backed alternative:** If the wide event is an **enriched OTel root span** rather than a JSON log line, the app exports OTLP directly to the node DaemonSet's `otlp` receiver—skipping disk I/O and CRI line-splitting entirely.

---

## 2. AWS Lambda Pipelines

In AWS Lambda, there is no persistent worker node filesystem to scrape. Writing wide events to `stdout` still works cleanly, with two primary routing patterns:

### Option A: OTel Collector Lambda Extension (Telemetry API)
*Unified with EKS; avoids CloudWatch Logs double-billing.*

```text
[Lambda Function]
   │ writes JSON wide event to stdout (or sends OTLP to localhost:4318)
   ▼  (pushed out-of-band via AWS Lambda Telemetry API)
[OTel Collector Lambda Extension Layer]
   │ batches & forwards over fast in-VPC OTLP
   ▼
[Central OTel Collector Gateway (in-VPC on EKS/ECS)]
   │ PII redaction, derived RED metrics, sampling, vendor auth
   ▼
[3rd-Party Vendor]
```

- **How it works:** The collector extension subscribes to the [AWS Lambda Telemetry API](https://docs.aws.amazon.com/lambda/latest/dg/telemetry-api.html), receiving function `stdout` or loopback OTLP telemetry out-of-band without routing through CloudWatch Logs.
- **Strengths:** Feeds the exact same Central OTel Gateway as EKS; avoids paying both CloudWatch Logs ingestion and third-party vendor ingestion (once `logs:PutLogEvents` is restricted or removed).
- **Watch-outs:** Adds cold-start latency and memory overhead to each function, and flushing batches at invocation end extends billed extension duration. Point the extension at a **fast, in-VPC regional OTel Collector Gateway** rather than directly over the public internet to a third-party vendor.

### Option B: CloudWatch Logs Subscription Filter
*Zero cold-start tax; simplest function runtime.*

```text
[Lambda Function]
   │ writes JSON wide event to stdout
   ▼  (captured automatically by AWS)
[CloudWatch Log Group]
   │ Subscription Filter (real-time stream)
   ▼
[Amazon Data Firehose  OR  Forwarder Lambda]
   ▼
[Central OTel Collector Gateway  OR  3rd-Party Vendor]
```

- **How it works:** AWS automatically captures `stdout` into CloudWatch Logs, and a [CloudWatch Logs Subscription Filter](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/SubscriptionFilters.html) streams events out to Firehose, a forwarder function, or an OTLP endpoint.
- **Strengths:** Zero Lambda extension layer overhead, no cold-start penalty, and resilient even if a function times out immediately after flushing `stdout`.
- **Watch-outs:** **Double ingestion cost** (CloudWatch Logs ingestion + Firehose/forwarder transfer on top of third-party vendor ingestion) plus a few seconds of delivery delay. Keep CloudWatch Log Group retention short when using it purely as a transit buffer.

*(Note: When CloudWatch itself is the observability backend, [AWS Embedded Metric Format (EMF)](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html) turns `stdout` wide JSON directly into CloudWatch Metrics and Logs Insights without a forwarding hop.)*

---

## 3. Why a Shared Central OTel Collector Gateway Matters

Routing both EKS and Lambda through one [OpenTelemetry Collector Gateway](https://opentelemetry.io/docs/collector/deploy/gateway/) before exporting to a third-party vendor gives Infrastructure/Platform teams a single control plane:

- **One place for policy:** PII scrubbing, derived RED metrics (computed *before* sampling drops routine events), and outcome/tail sampling rules live centrally rather than duplicated across dozens of services and functions.
- **Credential isolation:** Third-party vendor API keys stay inside the gateway rather than distributed to every workload.
- **Vendor portability:** Switching vendors—or dual-shipping during a migration—becomes a gateway configuration change with zero application deploys.

---

## 4. Quick Decision Matrix

| Environment | Recommended Path | Key Watch-Out |
| :--- | :--- | :--- |
| **EKS (JSON wide events)** | `stdout` → OTel DaemonSet (`filelog` + `k8sattributes`) → Central OTel Gateway → Vendor | Enable `container` parser for 16 KB CRI splits; promote `trace_id`/`span_id` to OTLP envelope fields. |
| **EKS (Span-backed wide events)** | App OTLP → OTel DaemonSet (`otlp`) → Central OTel Gateway → Vendor | Avoids disk I/O; run tail sampling and span-to-metrics connectors at the Central Gateway. |
| **Lambda (High volume / cost-sensitive)** | `stdout`/OTLP → OTel Lambda Extension (Telemetry API) → In-VPC OTel Gateway → Vendor | Watch cold-start and memory tax; keep the gateway in-VPC/in-region to minimize flush duration. |
| **Lambda (Low volume / latency-sensitive)** | `stdout` → CloudWatch Logs → Subscription Filter / Firehose → Vendor | Watch double-ingestion cost (CloudWatch + vendor); set short CloudWatch retention. |

---

## See Also

- [Canonical Log Lines and Wide Events](./canonical_log_lines_and_wide_events.md)
- [Wide Event Implementation and Lifecycle](./implementation_and_lifecycle.md)
- [Wide Event Pitfalls, Edge Cases, and Trade-Offs](./pitfalls_and_tradeoffs.md)
- [Patterns for Business-Aligned Telemetry](../instrumentation/patterns_for_business_aligned_telemetry.md)
- [Sampling Strategies and Context Propagation](../sampling/strategies_and_context_propagation.md)

---

← **Previous:** [5.3 Wide Event Pitfalls, Edge Cases, and Trade-Offs](./pitfalls_and_tradeoffs.md) | [Chapter 5](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 6: Audit Logging and Proof of Work](../audit_logging/README.md) →
