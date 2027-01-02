*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.10*

# Gray Failures

A subtle, asymmetric degradation where a component appears completely healthy to its monitoring system and health checks—passing `/healthz` probes with normal host CPU and memory—while failing or stalling for real callers (for example due to partial packet loss, a degraded disk, or a stale credential on one instance). Because the observer's view disagrees with the application's reality, automated recovery never triggers and the failure lingers silently.

---

← **Previous:** [2.9 Fast-Failure Blackholing](./fast_failure_blackholing.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [Chapter 3: Root Cause, Failure Chains, and Symptoms](../root_cause/README.md) →
