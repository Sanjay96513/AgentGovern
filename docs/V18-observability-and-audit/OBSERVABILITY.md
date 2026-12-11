# Observability architecture — V18-01

Status: PROPOSED. GOV-007/008. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Separate telemetry from authoritative governance records. Collect scoped health, admission/dispatch latency, queue depth, reservation exposure, stale leases, policy denials, unknown effects and reconciliation age. Proposed OpenTelemetry adapter; exact exporters and versions unqualified. Telemetry failure must not silently bypass mandatory transactional audit. Distinguish missing signal from healthy status.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
If telemetry degraded mark visibility unknown and alert; if mandatory intent/audit persistence fails deny new affected local claims. Previously committed claims remain in-flight; reconcile without inventing missing evidence. No telemetry replay triggers effects.

## Acceptance
Simulate collector outage and ledger outage separately; verify correct degraded behavior and no bypass. NOT_RUN.

```mermaid
flowchart TD
 A[Governance operation] --> B[Transactional audit ledger]
 A --> C[Redacted diagnostics]
 C --> D[Telemetry collector]
 D --> E[Metrics logs traces]
 E --> F[Alert and review]
 B --> G[Authoritative evidence]
 G --> F
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
