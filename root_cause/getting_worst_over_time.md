*[Observability & Me](../README.md) › [Chapter 3: Root Cause, Failure Chains, and Symptoms](./README.md) › Section 3.1*

# Getting Worst Over Time

## Root Cause Examples

- Database indexing becomes less effcient
  - Increase in latency of data operations e.g. inserts and reads
    - Load balancer healthcheck fails because the check is expecting a database query result to return within a timeout interval
      - Software applications becomes saturated
        - User experience gets worst
          - Users stop using products

## See Also

- [Cause vs. Symptom and Alerting Options](./cause_vs_symptom_and_alerting.md)

---

← **Previous:** [Chapter 3: Root Cause, Failure Chains, and Symptoms](./README.md) | [Chapter 3](./README.md) | [Table of Contents](../README.md) | **Next:** [3.2 Cause vs. Symptom and Alerting Options](./cause_vs_symptom_and_alerting.md) →
