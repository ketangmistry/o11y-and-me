*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.8*

# Livelock

Unlike a deadlock—where threads or processes freeze completely while waiting on each other—in a livelock components remain actively running and continually change state in response to one another (such as repeatedly yielding locks, aborting conflicting transactions, or re-triggering leader elections). CPU and network activity stay high, yet the system makes zero useful forward progress.

---

← **Previous:** [2.7 Cascading Node Death Spirals](./cascading_node_death_spirals.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.9 Fast-Failure Blackholing](./fast_failure_blackholing.md) →
