*[Observability & Me](../README.md) › [Chapter 10: Operational Priority and On-Call Practice](./README.md) › Section 10.3*

# Non-On-Call Engineer Routine (Weekly & Daily)

## Why Operational Priority Still Matters Off-Call

Observability is not only for on-call firefighting. Many production problems begin as slow degradation ([Getting Worst Over Time](../root_cause/getting_worst_over_time.md)), low-volume recurring errors ([Error Grouping and Deduplication](../errors/error_grouping_and_deduplication.md)), or stalled background work ([Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)) that have not yet crossed paging thresholds.

A short, disciplined check-in by engineers who are **not** on call keeps the team connected to production reality, catches drift during working hours, and prevents avoidable midnight pages—without turning into shadow on-call or derailing planned feature work.

---

## Start of the Week (Monday — ~15–20 Minutes): Zoom Out & Spot Drift

Monday is for stepping back to catch slow-moving trends and carry-over from the weekend before committing to the week's work:

1. **Review SLOs & Error Budget Burn:** Check weekly availability and latency budgets—including any slow-burn ticket alerts (`1×`–`3×`) that accumulated over the weekend—and look for slow upward drift in p95/p99 latency or resource saturation that static alerts may have missed (see [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md) and [Cause vs. Symptom and Alerting Options](../root_cause/cause_vs_symptom_and_alerting.md)).
2. **Read the On-Call Handover / Weekend Summary:** Note any pages, manual mitigations, or recurring noisy alerts from the past week so genuine reliability work gets prioritized alongside feature work.
3. **Triage the Error Tracking Inbox (New & Regressed Issues):** Review newly introduced or regressed error groups from the past 7 days rather than scanning raw log streams. Decide what needs a fix this week, what needs better grouping, and what is expected noise.
4. **Verify Weekend Batch Jobs & Maintenance Pipelines:** Confirm that weekend scheduled jobs, data pipelines, and reconciliation tasks actually ran and finished cleanly—and check dead-letter queues (DLQs) for silent buildup.
5. **Check Capacity Headroom & Upcoming Risk:** Glance at resource saturation trends (database storage, slow query trends, connection pools, queue depth, expiring certificates/quotas) ahead of the week's planned releases.

---

## Start of Subsequent Days (Tuesday–Friday — ~5–10 Minutes): Zoom In & Verify Yesterday

Mid-week checks should be fast and focused on **what changed since yesterday**:

1. **Check for Active Incidents Before Making Changes:** Before merging, deploying, or running migrations, confirm the system is healthy and there is no active incident or deploy freeze.
2. **Verify Yesterday's Deploys & Feature Flags:** If the team shipped code, schema changes, or config updates yesterday, check Golden Signals / RED metrics and error tracking for subtle regressions (latency shifts, new error fingerprints, elevated retries).
3. **Scan Overnight Jobs & Async Queues:** Confirm overnight cron jobs, consumers, and DLQs completed as expected without silent stalls or growing backlogs.
4. **Glance at New or Spiking Error Groups:** Focus strictly on *new*, *regressed*, or *spiking* issues since yesterday rather than re-reading known baseline noise.
5. **Coordinate or Capture—Don't Shadow On-Call:**
   - If you spot active user impact, alert and coordinate with the on-call engineer immediately rather than silently making competing changes.
   - If you spot non-urgent drift or alert toil, file a ticket linked to the relevant dashboard, error group, or trace and return to planned work.

---

## Why This Cadence Works: Change vs. Saturation

> Changes are the #1 *trigger* of availability and latency incidents; saturation is the #1 *amplifier* that turns slowdowns, spikes, and bad changes into cascading outages.

- **Daily checks prioritize *change* (Tue–Fri):** Industry postmortem data consistently shows that most production outages (roughly 50–70%) are triggered by changes—code deployments, configuration pushes, feature flags, schema/index migrations, routing/DNS edits, or expiring certificates—followed by downstream dependency and network failures. Checking what changed since yesterday is therefore the highest-yield daily signal.
- **Weekly checks prioritize *capacity & saturation headroom* (Monday):** Under queueing theory, latency degrades non-linearly as utilization approaches saturation. Systems rarely run out of raw CPU first; they more often exhaust bounded resources such as database connection pools, thread/worker pools, locks, disk IOPS, queues, or rate limits. Even when saturation is not the original trigger—for example, a slow dependency holding connections open or a retry storm ([Unwanted Synchronization](../emergent_behavior_taxonomy/unwanted_synchronization.md))—healthy headroom is the safety margin that absorbs small spikes and prevents slow decay ([Getting Worst Over Time](../root_cause/getting_worst_over_time.md)) from turning into a full cascade.

---

## Guardrails (Keeping It Sustainable)

- **Time-box it:** If a daily check takes 30–45 minutes, the problem is noisy telemetry or missing summary views—not that engineers need to stare at dashboards longer.
- **Use curated views, not raw logs:** Rely on SLO dashboards, grouped error inboxes, and job/DLQ health summaries rather than tailing `stdout` logs.
- **Respect the on-call boundary:** Non-on-call checks are for *early detection and engineering ownership*, not replacing the on-call rotation or fragmenting incident command.

## See Also

- [On-Call Priorities: Out-of-Hours vs. Business Hours](./on_call_priorities.md)
- [Bounded Resource Alerts: The "90% Full" Trap & Comfort Noise](./bounded_resource_alerts_and_comfort_noise.md)
- [Cause vs. Symptom and Alerting Options](../root_cause/cause_vs_symptom_and_alerting.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Getting Worst Over Time](../root_cause/getting_worst_over_time.md)
- [Error Grouping and Deduplication](../errors/error_grouping_and_deduplication.md)
- [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Load-Induced Failures, Queues, and Resilience](../distributed_failure_modes/load_induced_failures_and_resilience.md)
- [Escalation, Handoff, and Post-Page Recovery](../the_3am_page/escalation_handoff_and_recovery.md)

---

← **Previous:** [10.2 Bounded Resource Alerts: The "90% Full" Trap & Comfort Noise](./bounded_resource_alerts_and_comfort_noise.md) | [Chapter 10](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 11: The 3 AM Page](../the_3am_page/README.md) →
