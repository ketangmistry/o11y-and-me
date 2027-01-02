*[Observability & Me](../README.md) › [Appendix A: Glossary of Terms](./README.md)*

# Logs

## Log entry

Strings of data. If you structure this data in a format such as JSON then computers can understand it. However, unstructured data is more close to what humans can read and understand.

## Event

An occurrence which resulted in the change of behavior of IT. The most important attribute of an event is its timestamp i.e. _something_ happened at this time. Secondary is the descripition of what happened. From an OpenTelemetry perspective, an event **must** also have context e.g. trace ID - otherwise its just a log entry.

## See Also

- [Canonical Log Lines and Wide Events](../events/canonical_log_lines_and_wide_events.md)
- [Audit Logging: Proof of Work Attempted](../audit_logging/proof_of_work_attempted.md)
- [Error Grouping and Deduplication](../errors/error_grouping_and_deduplication.md)

---

← **Previous:** [Instrumentation](./instrumentation.md) | [Glossary Index](./README.md) | [Table of Contents](../README.md) | **Next:** [Metrics](./metrics.md) →
