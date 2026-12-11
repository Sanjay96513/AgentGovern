# Structured logging — V18-03

Status: PROPOSED. GOV-007/010. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Proposed structured event envelope: timestamp, severity, service/version, event name, scoped pseudonymous identifiers, correlation ID, operation ID, safe reason and duration. Allowlist fields; never log credentials, raw prompts, secrets or unnecessary personal data. Bound log size and cardinality. Logs are diagnostic, not proof of effect or authority.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
Redaction failure quarantines export and escalates; sink failure buffers only within approved bounds, drops optional diagnostics with counters, never drops mandatory ledger events.

## Acceptance
Secret canary, malformed event, sink failure and oversized payload tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
