*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.7*

# Cascading Node Death Spirals

When one overloaded node crashes or fails health checks and is removed from rotation, the load balancer redistributes its traffic across the remaining `N − 1` nodes. If the fleet was running close to capacity, that extra share pushes the next node past its breaking point, triggering a domino effect that knocks out the entire fleet one instance after another.

---

← **Previous:** [2.6 Control-Loop Oscillation (Flapping)](./control_loop_oscillation.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.8 Livelock](./livelock.md) →
