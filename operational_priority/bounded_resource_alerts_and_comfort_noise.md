*[Observability & Me](../README.md) › [Chapter 10: Operational Priority and On-Call Practice](./README.md) › Section 10.2*

# Bounded Resource Alerts: The "90% Full" Trap & Comfort Noise

## The Postmortem Shortcut

After a resource-exhaustion incident (full disk, exhausted database connection pool, overflowing queue), stakeholders and product owners naturally ask how to "close the monitoring gap." The quickest action item to write down is a static threshold alert—for example, *"alert when disk or connection pool reaches 90% full."*

It feels concrete and easy to check off in a postmortem, but treated as a default strategy it becomes an operational trap.

---

## Why "Alert at 90% Full" Is a Trap

1. **Percentage ignores *rate of change* (Time-to-Exhaustion):**
   - A 10 TB disk at **90% full** growing by 1 GB/day still has ~1,000 days of runway—paging an engineer is pure noise.
   - A 100 GB disk or a database connection pool at **70% full** during a runaway loop or retry storm can hit 100% in 60 seconds—a 90% alert fires too late to act.
   - Operationally, **time remaining before exhaustion** matters far more than a raw percentage snapshot.
2. **Utilization ≠ Saturation:**
   - Many systems are intentionally sized to run at 85–95% utilization (caches such as Redis, OS page caches, JVM heaps, right-sized cloud instances)—otherwise you are paying for idle hardware.
   - Alerting on `% full` confuses **utilization** (how busy/full a resource is) with **saturation** (requests actively queueing, waiting, or failing because the resource cannot keep up—see the [USE Method](https://www.brendangregg.com/usemethod.html)).
3. **Postmortem alert accretion ("fighting the last war"):**
   - Adding a static threshold alert after every incident steadily bloats the alert set. Teams end up bumping thresholds (`90% → 95% → 98%`) or muting noisy channels, weakening trust in real pages.
4. **Substitutes human toil for engineering resilience:**
   - Wiring a human pager to a 90% disk or pool alert often papers over missing automation or guardrails—such as log rotation/TTLs, storage autoscaling, connection timeouts, bounded retries, backpressure, or query/index fixes.

---

## The Nuance: Lead-Time Early Warnings vs. "Comfort Alerts"

In practice, teams often keep bounded resource warnings for two distinct reasons—one operationally valid, the other psychological.

### 1. The Valid Case: Buying Lead Time Before a Hard Cliff

Early-warning alerts *do* earn their place when **mitigation requires real wall-clock lead time** and hitting 100% causes a **cliff-edge failure** rather than graceful degradation:

- Resizing a multi-TB database volume or requesting a cloud quota increase.
- Draining a large consumer backlog before retention expires.
- Rotating an expiring TLS certificate or credential.

If waiting for a user-facing SLO alert leaves zero time to intervene before the system locks up, an early warning is justified—**provided** it is based on **time-to-exhaustion or sustained saturation** and routed at the right urgency (typically a business-hours ticket, not a wake-up page).

### 2. The Psychological Trap: "Comfort Alerts" ("The Warm Feeling")

Teams also keep low-threshold bounded alerts because total silence in an alert channel feels unsettling: *"Is my service actually healthy, or did the telemetry pipeline or alerting rule silently break?"*

This anxiety is understandable—as noted in [README.md](../README.md), *telemetry is observational and best-effort*, and it echoes the same instinct behind [Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md) logging. However, using noisy bounded warnings as proof-of-life backfires:

- **Normalization of deviance:** When on-call sees routine *"80% full"* warnings every week and safely ignores them, a warning that actually signals accelerating failure blends into the background.
- **Hidden alert fatigue:** Even non-paging Slack chatter trains engineers to tune out operational channels and blurs real priorities.

---

## Healthier Alternatives & Clear Urgency Tiers

### Separate Proof-of-Life from Actionable Alerts

- **Dead Man's Switch / Watchdog heartbeat:** Use an always-firing synthetic heartbeat (e.g., Prometheus Alertmanager's `Watchdog` sent to a service like [Healthchecks.io](https://healthchecks.io/docs/)) to verify the **entire telemetry and alerting pipeline end-to-end**, paging *only* if the heartbeat stops.
- **Outside-in synthetics & curated status views:** Give on-call immediate positive proof that real user journeys are green right now—without generating warning noise.

### Route by Urgency Tier

| Urgency Tier | What Belongs Here | Example |
| :--- | :--- | :--- |
| **Page (interrupt now)** | Active or imminent user impact | SLO error-budget fast burn ([Google SRE: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/)), hard outage, or `< 2–4 hours` to an unmitigated hard cliff |
| **Ticket / Async warning (business hours)** | Slow-burn drift or lead-time headroom warnings | Forecasted exhaustion in `< 7 days` (e.g., via [`predict_linear`](https://prometheus.io/docs/prometheus/latest/querying/functions/#predict_linear)), expiring certs, sustained DLQ growth—picked up in the [weekly routine](./non_on_call_engineer_routine.md) |
| **Dashboard only (no alert)** | Raw utilization & diagnostic signals | `% full` metrics for weekly capacity review and incident debugging |

### Apply the "3 AM Test" to Every Postmortem Alert Proposal

Before accepting a new bounded-resource alert as a postmortem action item, ask:

1. *Can we automate or bound this failure mode so no human needs to intervene?*
2. *If this fires at 3 AM, is there an immediate, unambiguous human action that prevents user impact—or should it be a business-hours forecast ticket or dashboard panel instead?*

## See Also

- [Non-On-Call Engineer Routine (Weekly & Daily)](./non_on_call_engineer_routine.md)
- [On-Call Priorities: Out-of-Hours vs. Business Hours](./on_call_priorities.md)
- [Cause vs. Symptom and Alerting Options](../root_cause/cause_vs_symptom_and_alerting.md)
- [Monitor Threshold Types](../monitors/threshold_types.md)
- [Designing Alerts for the 3 AM Brain](../the_3am_page/designing_alerts_for_3am.md)
- [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Google SRE: Practical Alerting](https://sre.google/sre-book/practical-alerting/)

---

← **Previous:** [10.1 On-Call Priorities: Out-of-Hours vs. Business Hours](./on_call_priorities.md) | [Chapter 10](./README.md) | [Table of Contents](../README.md) | **Next:** [10.3 Non-On-Call Engineer Routine (Weekly & Daily)](./non_on_call_engineer_routine.md) →
