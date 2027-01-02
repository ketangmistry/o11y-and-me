*[Observability & Me](../README.md) › [Chapter 11: The 3 AM Page](./README.md) › Section 11.3*

# Designing Dashboards and Runbooks for 3 AM

Even a well-crafted alert fails if clicking its links drops a half-asleep engineer onto a 60-panel wall of graphs or a vague wiki essay with no verification steps.

---

## Part 1: Triage Dashboards vs. Kitchen-Sink Dashboards

A classic observability failure mode is the **kitchen-sink service dashboard**—panel after panel of charts bolted on after every historical incident. It works at 2:00 PM on a Wednesday for the engineer who already knows which panel matters. At 3:00 AM, asking a sleep-impaired engineer to find the root cause across 50 graphs turns triage into **looking for a needle in a haystack**—inviting cognitive overload, decision paralysis, and false leads.

### Split Dashboards into Two Tiers

| Dashboard Tier | Purpose | Visual Budget | Linked From |
| :--- | :--- | :--- | :--- |
| **Tier 1: Triage Dashboard** | Answer *"Is it broken, did a change cause it, and is it us, traffic, or a dependency?"* in **`< 60s`** | **1 screen (no scrolling), 4–8 panels max**, fixed top-to-bottom story | Every alert (3 AM pages *and* 11 AM tickets) |
| **Tier 2: Subsystem Deep-Dive** | Investigate *why* a specific layer misbehaved (SQL queries, GC/heap, queue internals, cache eviction) | Detailed panels scoped to one subsystem | Drill-down links inside Tier 1 or runbooks |

### The 3-Row "60-Second Triage" Layout

Every service's Tier 1 Triage Dashboard should follow one predictable top-to-bottom funnel:

1. **Row 1 — User Impact + Change Markers (RED + SLO):**
   - Request Rate, Error Rate (`5xx` / failed outcomes), Tail Latency (`p95`/`p99`), and SLO burn status.
   - **Overlay vertical deploy and feature-flag annotations on every chart** so deploy-triggered regressions jump out immediately.
2. **Row 2 — Fault-Domain Isolation (*"Us, Traffic, or Dependency?"*):**
   - Inbound traffic shape and top failing routes (did traffic spike `5×` or break on a single route?).
   - Outbound dependency health (error rate and `p99` latency per downstream database, cache, queue, or third-party API).
   - *Result:* Within 30 seconds you know whether to **roll back this service**, **shed/rate-limit traffic**, or **failover/escalate a dependency**.
3. **Row 3 — Saturation and Outlier Check:**
   - Core queue depths and worker/DB connection-pool saturation.
   - Per-instance / per-AZ breakdown to immediately expose single-node [Fast-Failure Blackholing](../emergent_behavior_taxonomy/fast_failure_blackholing.md) or [Gray Failures](../emergent_behavior_taxonomy/gray_failures.md) hidden by fleet averages.
   - **Curated drill-down links** to Tier 2 subsystem dashboards and pre-filtered [wide events](../events/canonical_log_lines_and_wide_events.md) / traces (`outcome = system_failed`, scoped to the alert window).

### Four Visual Hygiene Rules for a 3 AM Brain
1. **Never show a naked number—always show "normal":** Draw a red SLO/capacity threshold line or a ghosted 1-week-ago baseline (`now - 7d`) so "abnormal" requires zero mental math.
2. **Standardize across *all* services (Golden Path):** Generate Tier 1 dashboards from a shared Platform/Infrastructure template (dashboards-as-code) so Row 1 is *always* RED + Deploys, Row 2 is *always* Dependencies, and Row 3 is *always* Saturation/Outliers—even on an unfamiliar service.
3. **Pre-scope via URL parameters:** Pass `env`, `service`, `region`, and `from` directly from the alert link so no dropdown picking is required.
4. **Metrics shrink the haystack; wide events and traces find the needle:** Do not cram 40 high-cardinality diagnostic charts onto a metric dashboard—provide a one-click jump from the red spike into pre-filtered events or traces.

---

## Part 2: Closed-Loop Runbooks (e.g., Confluence)

Most runbooks fail at 3:00 AM because they read like architecture essays or bare command dumps without verification feedback. An engineer runs Step 2, gets 30 lines of output, and has **no confidence** about whether Step 2 succeeded, failed, or should be retried.

### The Core Pattern: `Action → Expected Outcome → If Not Met`

Every step in a 3 AM–ready runbook must be a **closed verification loop**:
1. **Action:** One concrete, unambiguous step (exact UI path or copy-pasteable command with clear placeholders).
2. **Expected Outcome:** The exact output, HTTP status, or dashboard change proving the step succeeded—giving the engineer **confidence to advance to the next step**.
3. **If Outcome Is Not Met:** Explicit fallback—whether to **retry** (how many times and wait interval), **roll back**, branch to another step, or **stop and escalate** instead of improvising.

#### Example Runbook Step Format
```text
Step 0 — Safety Check (Target Environment)
  Action:           Verify active context / account is prod-eu-west-1 (not staging or prod-us-east-1).
  Expected outcome: Active context reads "prod-eu-west-1".
  If not met:       Switch context before running any command. Do NOT proceed until matched.

Step 1 — Check for Recent Deployment
  Action:           Open the linked Recent Deploys view for the last 2 hours.
  Expected outcome: Either (A) a deploy occurred within 15m of the spike, OR (B) no recent deploys.
  If (A):           Proceed to Step 2 (Rollback).
  If (B):           Skip to Step 3 (Check Downstream Dependencies).

Step 2 — Roll Back Latest Release
  Action:           Trigger rollback to previous known-good release via deploy pipeline.
  Expected outcome: Rollback status reaches "Succeeded" within 5m AND Checkout 5xx drops below 0.5% on Tier 1 dashboard.
  If not met:       Wait 2m and re-check once. If still > 0.5% after rollback completes, STOP retrying and escalate to @checkout-secondary.
```

### Anatomy of a 3 AM–Ready Runbook Page
1. **Header Card (5-second scan):** Alert Name/ID, Owning Team, Escalation Contact, and **Last Verified Date**.
2. **Explicit "Do NOT" Guardrails (Top of Page):** High-blast-radius irreversible actions never to execute solo at 3:00 AM.
3. **Step 0 (Access & Context Check):** Verify VPN/SSO and target cluster/region before mutating anything.
4. **Numbered Closed-Loop Steps:** Focused strictly on **safe mitigation**, not deep root-cause archaeology.
5. **Exit Criteria (*"When Can I Go Back to Sleep?"*):** Concrete proof of stability (for example, `5xx < 0.5%` for 10 consecutive minutes and burn-rate alert resolved).
6. **Morning Handoff Reminder:** Leave a brief summary in the incident channel and file a daytime ticket for root cause.

### Two Watch-Outs When Hosting Runbooks in Confluence
Confluence is well suited for runbooks—it is readable, searchable, and frictionless for engineers across Infrastructure, Product, and Support to maintain—provided you guard against two traps:
1. **Blast-radius dependency:** If Confluence (or its SSO/VPN) depends on the same production infrastructure that is currently down, you get locked out of your own recovery steps. Keep critical P1 recovery runbooks outside production's failure domain (or mirrored in Git/offline backup).
2. **Silent rot:** A stale runbook breeds false confidence at 3:00 AM. Track a **Last Verified Date** and treat any broken step discovered during a page as an immediate post-incident fix.

> **Automation signal:** Once a runbook is expressed in crisp `Action → Expected Outcome → Retry/Escalate` steps and gets executed repeatedly, it is already a specification for self-healing automation. The best 3 AM runbook is the one you eventually automate so nobody gets woken up at all.

## See Also

- [Designing Alerts for the 3 AM Brain](./designing_alerts_for_3am.md)
- [Escalation, Handoff, and Post-Page Recovery](./escalation_handoff_and_recovery.md)
- [Canonical Log Lines and Wide Events](../events/canonical_log_lines_and_wide_events.md)
- [Fast-Failure Blackholing](../emergent_behavior_taxonomy/fast_failure_blackholing.md)
- [Gray Failures](../emergent_behavior_taxonomy/gray_failures.md)

---

← **Previous:** [11.2 Designing Alerts for the 3 AM Brain](./designing_alerts_for_3am.md) | [Chapter 11](./README.md) | [Table of Contents](../README.md) | **Next:** [11.4 Escalation, Handoff, and Post-Page Recovery](./escalation_handoff_and_recovery.md) →
