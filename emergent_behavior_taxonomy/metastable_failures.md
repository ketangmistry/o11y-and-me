*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.3*

# Metastable Failures

A failure mode where a brief, transient trigger—such as a short traffic spike, a garbage-collection pause, or a momentary network blip—pushes a system into a degraded, self-sustaining state (for example, saturated queues, empty caches, or continuous retries). Even after the original trigger disappears completely, the system remains stuck in the broken state until an operator intervenes by shedding load or resetting state.

---

← **Previous:** [2.2 Unwanted Synchronization](./unwanted_synchronization.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.4 Retry Storms](./retry_storms.md) →
