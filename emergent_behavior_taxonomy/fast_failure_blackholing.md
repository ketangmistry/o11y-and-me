*[Observability & Me](../README.md) › [Chapter 2: Emergent Behavior Taxonomy](./README.md) › Section 2.9*

# Fast-Failure Blackholing

When a misconfigured or broken instance fails immediately—for example returning `HTTP 500` in `1 ms`—while healthy instances take `100 ms` to do real work and return `HTTP 200`, latency-based or least-connections load balancers mistake the broken instance for the fastest and least busy node in the pool. The load balancer then funnels a disproportionate share—sometimes nearly all—of fleet traffic straight into the single broken host.

---

← **Previous:** [2.8 Livelock](./livelock.md) | [Chapter 2](./README.md) | [Table of Contents](../README.md) | **Next:** [2.10 Gray Failures](./gray_failures.md) →
