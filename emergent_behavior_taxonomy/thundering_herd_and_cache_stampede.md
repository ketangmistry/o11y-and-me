*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.5*

# Thundering Herd & Cache Stampede

When a shared hot cache key expires, a lock is released, or a fleet restarts together, large numbers of clients or workers simultaneously miss the cache and rush the origin database or upstream service at the exact same instant. Individually each caller is behaving normally, yet their synchronized arrival overwhelms backend capacity that was sized only for steady-state cache misses.

---

← **Previous:** [2.4 Retry Storms](./retry_storms.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.6 Control-Loop Oscillation (Flapping)](./control_loop_oscillation.md) →
