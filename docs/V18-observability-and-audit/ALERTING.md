# Alerting and incident triage — V18-06

Status: PROPOSED. GOV-007/008/011. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Proposed P1 alerts for unauthorized effect, overspend, isolation breach, inconsistent authority guard and unresolved critical exposure; P2 for sustained degraded telemetry, queue growth or approaching capacity. Thresholds, routing and response targets require owner approval. Alert payload includes scope, correlation, evidence, severity and safe action. Deduplicate and rate-limit notifications, not incident records. Alert does not itself authorize stop or resume. Use separately authenticated scoped emergency commands; unknown stop acknowledgement is not confirmed containment. Preserve in-flight claim and exposure records.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
Persist pending notification on transport failure; route to eligible operator; stop decisions follow authorized emergency protocol. No automatic rearm.

## Acceptance
Test repeated alerts, missing acknowledgement, false positive and unavailable notification channel. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
