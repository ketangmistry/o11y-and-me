# Observability & Me

My deep and personal relationship ;-) with Observability (o11y).

## Guiding Principles

> Telemetry (logs, traces, metrics) is observational and best-effort.

> Shift-left to prevent known failures; observe-right to discover emergent ones.

> Healthy infrastructure is necessary for a healthy business, never proof of it—and noisy infrastructure doesn't always mean the business is broken.

> **The Sampling Litmus Test:** If a stream cannot tolerate sampling (or best-effort loss), it probably does not belong in a traditional observability platform in the first place.

---

**[Start Reading — Chapter 1: Distributed Failure Modes →](./distributed_failure_modes/README.md)**

---

## Table of Contents

### Part I — Understanding How Systems Fail

- **[Chapter 1: Distributed Failure Modes](./distributed_failure_modes/README.md)**
  - [1.1 Static Analysis & AI Audits vs. Runtime Observability](./distributed_failure_modes/static_analysis_vs_runtime_observability.md)
  - [1.2 Load-Induced Failures, Queues, and Resilience](./distributed_failure_modes/load_induced_failures_and_resilience.md)
  - [1.3 Heisenbugs and the Observer Effect](./distributed_failure_modes/heisenbugs_and_observer_effect.md)
- **[Chapter 2: Emergent Behavior Taxonomy](./emergent_behavior_taxonomy/README.md)**
  - [2.1 Thrashing](./emergent_behavior_taxonomy/thrashing.md)
  - [2.2 Unwanted Synchronization](./emergent_behavior_taxonomy/unwanted_synchronization.md)
  - [2.3 Metastable Failures](./emergent_behavior_taxonomy/metastable_failures.md)
  - [2.4 Retry Storms](./emergent_behavior_taxonomy/retry_storms.md)
  - [2.5 Thundering Herd & Cache Stampede](./emergent_behavior_taxonomy/thundering_herd_and_cache_stampede.md)
  - [2.6 Control-Loop Oscillation (Flapping)](./emergent_behavior_taxonomy/control_loop_oscillation.md)
  - [2.7 Cascading Node Death Spirals](./emergent_behavior_taxonomy/cascading_node_death_spirals.md)
  - [2.8 Livelock](./emergent_behavior_taxonomy/livelock.md)
  - [2.9 Fast-Failure Blackholing](./emergent_behavior_taxonomy/fast_failure_blackholing.md)
  - [2.10 Gray Failures](./emergent_behavior_taxonomy/gray_failures.md)
- **[Chapter 3: Root Cause, Failure Chains, and Symptoms](./root_cause/README.md)**
  - [3.1 Getting Worst Over Time](./root_cause/getting_worst_over_time.md)
  - [3.2 Cause vs. Symptom and Alerting Options](./root_cause/cause_vs_symptom_and_alerting.md)

### Part II — Capturing Signal: Instrumentation, Events & Audit Trails

- **[Chapter 4: Instrumentation and Business Outcomes](./instrumentation/README.md)**
  - [4.1 Critique of Traditional Coupled Observability](./instrumentation/critique_of_traditional_coupled_observability.md)
  - [4.2 Patterns for Business-Aligned Telemetry](./instrumentation/patterns_for_business_aligned_telemetry.md)
  - [4.3 Business Truth vs. Diagnostic Telemetry (and Who Owns What)](./instrumentation/business_truth_vs_diagnostic_telemetry.md)
- **[Chapter 5: Canonical Log Lines and Wide Events](./events/README.md)**
  - [5.1 Canonical Log Lines and Wide Events](./events/canonical_log_lines_and_wide_events.md)
  - [5.2 Wide Event Implementation and Lifecycle](./events/implementation_and_lifecycle.md)
  - [5.3 Wide Event Pitfalls, Edge Cases, and Trade-Offs](./events/pitfalls_and_tradeoffs.md)
  - [5.4 Delivery Pipelines: Amazon EKS and AWS Lambda](./events/delivery_pipelines_eks_and_lambda.md)
- **[Chapter 6: Audit Logging and Proof of Work](./audit_logging/README.md)**
  - [6.1 Audit Logging: Proof of Work Attempted](./audit_logging/proof_of_work_attempted.md)

### Part III — Shaping & Scaling Telemetry

- **[Chapter 7: Telemetry Sampling](./sampling/README.md)**
  - [7.1 Why We Sample and the Sampling Litmus Test](./sampling/why_we_sample_and_the_sampling_litmus_test.md)
  - [7.2 Sampling Strategies and Context Propagation](./sampling/strategies_and_context_propagation.md)
  - [7.3 `sample_rate` Math and Statistical Pitfalls](./sampling/sample_rate_math_and_statistical_pitfalls.md)
- **[Chapter 8: Error Grouping and Deduplication](./errors/README.md)**
  - [8.1 Error Grouping and Deduplication](./errors/error_grouping_and_deduplication.md)

### Part IV — Detecting, Alerting & Operating in Production

- **[Chapter 9: Monitors, Thresholds, and SLO Burn Rates](./monitors/README.md)**
  - [9.1 Monitor Threshold Types](./monitors/threshold_types.md)
  - [9.2 SLO Burn-Rate Monitors](./monitors/slo_burn_rate_monitors.md)
- **[Chapter 10: Operational Priority and On-Call Practice](./operational_priority/README.md)**
  - [10.1 On-Call Priorities: Out-of-Hours vs. Business Hours](./operational_priority/on_call_priorities.md)
  - [10.2 Bounded Resource Alerts: The "90% Full" Trap & Comfort Noise](./operational_priority/bounded_resource_alerts_and_comfort_noise.md)
  - [10.3 Non-On-Call Engineer Routine (Weekly & Daily)](./operational_priority/non_on_call_engineer_routine.md)
- **[Chapter 11: The 3 AM Page](./the_3am_page/README.md)**
  - [11.1 The Physiology of 3:00 AM](./the_3am_page/physiology_of_3am.md)
  - [11.2 Designing Alerts for the 3 AM Brain](./the_3am_page/designing_alerts_for_3am.md)
  - [11.3 Designing Dashboards and Runbooks for 3 AM](./the_3am_page/dashboards_and_runbooks_for_3am.md)
  - [11.4 Escalation, Handoff, and Post-Page Recovery](./the_3am_page/escalation_handoff_and_recovery.md)

### Appendix

- **[Appendix A: Glossary of Terms & References](./terms/README.md)** — Core definitions ([Observability](./terms/observability.md), [Telemetry](./terms/telemetry.md), [Signals](./terms/signals.md), [Pillar](./terms/pillar.md), [Logs](./terms/logs.md), [Metrics](./terms/metrics.md), [Distributed Tracing](./terms/distributed_trace.md), [Span](./terms/span.md), [Context](./terms/context.md), [Instrumentation](./terms/instrumentation.md), [Systems](./terms/systems.md), [Emergent Behavior](./terms/emergent_behavior.md), [Fan-out](./terms/fan-out.md), [Extrapolation](./terms/extrapolation.md)) and reading references.
