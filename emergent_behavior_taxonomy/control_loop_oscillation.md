*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.6*

# Control-Loop Oscillation (Flapping)

Automated control loops—such as autoscalers, health-check evictors, circuit breakers, or automated failovers—react to delayed or noisy signals and repeatedly overshoot in opposite directions. Instead of settling into a stable operating point, the system swings continuously between states (for example, scaling up too late, scaling down prematurely, or repeatedly ejecting and re-admitting pods), creating constant churn and instability.

---

← **Previous:** [2.5 Thundering Herd & Cache Stampede](./thundering_herd_and_cache_stampede.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.7 Cascading Node Death Spirals](./cascading_node_death_spirals.md) →
