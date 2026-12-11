# Orphaned task recovery — V19-04

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Detect expired lease or missing worker heartbeat without equating it to failed task. Conditional transition fences old owner; inspect dispatch intent and provider outcome. If authoritative state proves no committed claim or possible effect, conditionally fence further claims and release unused reservations and exclusion holds atomically before requeue through fresh admission. If dispatch claimed or possible, assign recovery role, not a new effectful attempt. Preserve obligation identity and prior generation.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Stale worker cannot regain ownership; if provider status inaccessible keep unresolved intent and hold resources.

## Acceptance
Late worker, lease expiry and lost claim acknowledgement do not create duplicate ownership or execution. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
