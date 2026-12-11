# Audit evidence and qualification records — V18-07

Status: PROPOSED. GOV-007/009/011. Runtime acceptance NOT_RUN.

## L · W — Observability contract
Evidence package binds exact source/commit, environment, configuration versions, procedure, observed output, ledger references, digest, reviewer, timestamp and disposition. Distinguish PASS, FAIL, NOT_RUN and INCONCLUSIVE; missing evidence cannot pass. Evidence exports scoped and redacted; chain of custody and stronger integrity controls require qualification. Owner approval separately recorded. Bind source blob or artifact digests, exact procedure coverage and limitations; changed artifacts require revalidation. Self-review is not independent acceptance; a partial scan cannot certify exhaustive qualification.

## P · S · SM · D
Proposed telemetry collector outside authoritative dispatch path; governance modules emit redacted diagnostic signals and transactionally persist required audit records. Operation → scoped audit commit → diagnostic export → projection/alert → authorized incident review. Telemetry state HEALTHY/DEGRADED/UNKNOWN is distinct from task or effect state. Audit service owns durable evidence; diagnostics own non-authoritative observations; operators own incident disposition only within granted scope. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [event ledger](../V15-data-and-persistence/EVENT_LEDGER.md), [retention](../V15-data-and-persistence/RETENTION_POLICY.md), [reliability metrics](../V12-agent-reliability/RELIABILITY_METRICS.md).

## R — Recovery
If export incomplete or digest mismatch mark invalid, retain original, request authorized re-export; preserve negative results.

## Acceptance
Independent reviewer reconstructs a test or incident disposition from referenced evidence; altered artifact detected. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
