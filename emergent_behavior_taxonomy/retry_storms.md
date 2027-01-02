*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.4*

# Retry Storms

When multiple layers of a distributed call chain independently retry failed or timed-out requests, a minor downstream slowdown multiplies load exponentially across hops (for example, three layers each retrying `3×` amplifies a single failing request into `27` backend attempts). What begins as a localized transient fault quickly escalates into a self-inflicted denial-of-service against the very dependency trying to recover.

---

← **Previous:** [2.3 Metastable Failures](./metastable_failures.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.5 Thundering Herd & Cache Stampede](./thundering_herd_and_cache_stampede.md) →
