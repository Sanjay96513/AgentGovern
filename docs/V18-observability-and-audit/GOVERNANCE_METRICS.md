# Governance metrics — V18-05

Status: PROPOSED. GOV-002/007/009. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Define counters for decisions by safe reason class, claims, verified outcomes, hard violations, uncertain outcomes, recovery dispositions and bounded retry exhaustion. Gauges include held resources, unresolved exclusion holds, queue depth and reconciliation age; record actual overruns and blocked admission separately. Do not count uncertain exposure twice within reserved amounts; histogram latency with explicit units. Avoid tenant IDs as unbounded metric labels; use scoped authorized drill-down. Report windows, denominators and collection gaps. Reliability rates follow V12, not inferred from telemetry uptime.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
Missing denominator yields unavailable, not zero; reset-aware counter handling and ledger reconciliation required before reporting financial/resource totals.

## Acceptance
Derive metric fixtures from authoritative event counts; detect duplicate delivery, missing data and unit mismatch. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
