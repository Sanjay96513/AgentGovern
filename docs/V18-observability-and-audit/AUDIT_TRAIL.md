# Audit trail — V18-02

Status: PROPOSED. GOV-007/010. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Record authenticated actor, scope, operation/correlation IDs, aggregate revision, policy version, authority epoch, fence, reason, intent and outcome references. Persist invariant-changing audit events with the local transaction. Include applicable guard revisions, exclusion ownership and disposition, reservation settlement/overrun, local claim acknowledgement and remote outcome references. Denied and uncertain operations require durable correlated evidence. Separate reported, observed and verified outcomes. Redact sensitive payloads; authorize audit access independently. Append-oriented application semantics do not prove tamper resistance.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
Detect missing aggregate sequence, duplicate or conflicting digest; quarantine affected projection and reconcile authoritative records; preserve evidence and holds.

## Acceptance
Trace one operation end-to-end, including denial and uncertainty; unauthorized cross-tenant audit query denied. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
