*[Observability & Me](../README.md) › [Chapter 11: The 3 AM Page](./README.md) › Section 11.2*

# Designing Alerts for the 3 AM Brain

> **Core Principle:** At 3:00 AM, the alert payload must do the cognitive work the engineer's prefrontal cortex cannot. Within **30 seconds**, the engineer should know **what is broken for users, how bad it is, where to look, and the safest reversible first step**—without hunting through Slack, Jira, or dashboard dropdowns.

---

## Two Complementary 3 AM Rules

Separate **when an alert wakes someone up** from **how well the alert is designed**:

1. **The 3 AM Routing Test (Urgency):** *Does this require immediate human intervention right now, or can it wait for business hours?* (Decides **Page vs. Ticket**; see [Bounded Resource Alerts](../operational_priority/bounded_resource_alerts_and_comfort_noise.md#apply-the-3-am-test-to-every-postmortem-alert-proposal).)
2. **The 3 AM Design Standard (Universal Quality Gate):** *Could a half-asleep engineer understand the impact and execute the safest first step in 30 seconds?* **Every monitor must pass this bar before going live—even if it only tickets at 11:00 AM on a Tuesday.**

### Why Applying the 3 AM Standard to *All* Monitors Helps at 11:00 AM Tuesday Too
- **Procedural muscle memory beats executive reasoning:** Under sleep inertia, deliberate analysis is offline while familiar habits still function. When every daytime Slack or ticket alert uses the exact same structure as an overnight page, engineers practice reading that layout all week—making 3:00 AM triage automatic.
- **Midday Sev-1s mimic sleep inertia:** Juggling war-room threads, stakeholder updates, and multiple failing services at 11:00 AM degrades working memory in much the same way sleep inertia does.
- **Prevents alert debt on promotion:** Daytime tickets routinely get promoted to paging alerts after a postmortem or handled by a new engineer on their first rotation. Gating every monitor at creation time prevents cryptic alerts from ever leaking into the paging tier.
- **Enforceable in CI (Monitors-as-Code):** Platform/Infrastructure teams can enforce the standard automatically in PR/Terraform checks—blocking any monitor missing an `owner`, plain-English impact summary, pre-scoped dashboard link, and deep-linked runbook URL.

---

## Six Rules for a 3 AM–Ready Alert

### 1. Lead with Plain-English User Impact (Not Query Syntax)
Start with **Environment + Service + User Symptom + Severity**. Never open a page with a raw PromQL expression, an internal pod hash, or an obscure team acronym—working memory at 3:00 AM is too small to parse telemetry formulas.

### 2. Answer *"Why Am I Awake?"* Immediately
Include concrete magnitude and duration (for example, `4.8% 5xx over 5m — 14.4× SLO burn rate`). Remove the groggy hesitation loop (*"Is this prod or staging? Is it still firing? Is it real?"*).

### 3. Provide 2–3 Pre-Scoped, Zero-Click Links (Not a Link Dump)
- **Tier 1 Triage Dashboard:** Pre-filtered via URL parameters (`env`, `service`, `region`, `time window`).
- **Deep-Linked Runbook:** Points directly to the exact alert's anchor (`#checkout-5xx-burn`), never a wiki homepage.
- **Recent Changes Feed:** Deployments, config changes, and feature-flag flips in the last 2 hours—the single most common trigger of sudden overnight incidents.

### 4. Inline the "First 5 Minutes" Reversible Playbook
Include 2–3 pre-vetted, reversible bullets right inside the alert notification:
- Confirm blast radius (one check).
- Safest reversible mitigation (rollback, kill-switch, failover, scale up).
- Explicit escalation trigger and explicit **"Do NOT"** guardrail against high-blast-radius irreversible actions.

### 5. Protect Attention from Noise and Self-Resolving Blips
- **Grouping and deduplication:** Page **once** per cascading failure (grouped by `service` or `cluster`), not 40 pod alerts buzzing while the engineer tries to think.
- **Multi-window confirmation / hysteresis:** Require sustained breach (such as paired `1h + 5m` burn windows; see [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)) so a 30-second blip does not ruin the rest of the night only to auto-resolve 90 seconds later.
- **Inhibition:** Suppress downstream symptom floods when an upstream root outage (such as a primary database outage) is already paging.

### 6. Treat Every Bad 3 AM Page as a Production Bug
Tag every monitor with owning team and alert ID so overnight wake-ups are reviewed during the [weekly operational review](../operational_priority/non_on_call_engineer_routine.md): *Did it require immediate action? Was the runbook clear? If not, tune, downgrade to ticket, or delete it.*

---

## Side-by-Side: 3 AM–Hostile vs. 3 AM–Ready

### 3 AM–Hostile Alert
```text
[CRITICAL] prod-eu-w1: sum(rate(http_requests_total{code=~"5..",app="ord-v2"}[5m])) / sum(rate(http_requests_total{app="ord-v2"}[5m])) > 0.02
Host: ip-10-42-19-88.ec2.internal
Fired: 03:04:12 UTC
Wiki: https://internal.wiki/sre
```

### 3 AM–Ready Alert
```text
[PAGE | P1] prod-eu-west-1 · Checkout API — High Error Rate (14.4x SLO Burn)

Impact:   4.8% of checkout requests returning 5xx over the last 5m (~240 req/min failing)
Started:  03:04 UTC (confirmed on 1h + 5m burn windows)
Owner:    Checkout Platform (Escalation: @checkout-secondary after 15m)

Links:
- Triage Dashboard (pre-scoped): https://dash.internal/checkout?env=prod-eu-west-1&from=now-1h
- Runbook (exact section):       https://runbooks.internal/checkout#high-5xx-burn
- Recent Deploys / Flags (2h):   https://deploy.internal/checkout?env=prod-eu-west-1

First 5 Minutes (Safe Mitigations):
1. Check Recent Deploys — if deployed in last 2h, roll back immediately.
2. Check Payment Provider panel on dashboard — if degraded, enable fallback flag.
3. Do NOT attempt manual DB failover without paging @db-oncall.
```

## See Also

- [The Physiology of 3:00 AM](./physiology_of_3am.md)
- [Designing Dashboards and Runbooks for 3 AM](./dashboards_and_runbooks_for_3am.md)
- [Monitor Threshold Types](../monitors/threshold_types.md)
- [SLO Burn-Rate Monitors](../monitors/slo_burn_rate_monitors.md)
- [Google SRE: Practical Alerting](https://sre.google/sre-book/practical-alerting/)

---

← **Previous:** [11.1 The Physiology of 3:00 AM](./physiology_of_3am.md) | [Chapter 11](./README.md) | [Table of Contents](../README.md) | **Next:** [11.3 Designing Dashboards and Runbooks for 3 AM](./dashboards_and_runbooks_for_3am.md) →
