# Distributed tracing — V18-04

Status: PROPOSED. GOV-007. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Propagate trace context across authenticated API, admission, storage, gateway, provider adapter and reconciliation. Treat incoming trace metadata as untrusted and never as identity or permission. Link asynchronous work via operation ID and span links; avoid sensitive attributes. Sampling may omit diagnostics but never required audit. Span success does not imply verified effect. Correlate unknown local commits separately from unknown provider outcomes; distinguish fresh claims, recovered claims and invocation evidence.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
On broken propagation preserve correlation using durable IDs; distinguish missing spans from failed operations.

## Acceptance
Verify correlation across timeout, retry and async settlement; sampling does not remove mandatory audit evidence. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
