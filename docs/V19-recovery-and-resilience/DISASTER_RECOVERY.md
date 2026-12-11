# Disaster recovery — V19-02

Status: PROPOSED. GOV-007/008/010. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Proposed recovery sequence: isolate failed environment and fence old gateway credentials, restore verified database/configuration snapshot to isolated environment, validate integrity and scope, identify missing post-snapshot operations and reconcile providers, establish an authority epoch and fencing generations strictly beyond all potentially issued values using qualified independent high-water evidence, then obtain owner-approved rearm. If high-water or post-snapshot history cannot be established, keep affected scope stopped. Restore or reconstruct unresolved reservations, exclusion holds, idempotency records and operation identities before rearm. RPO/RTO objectives require workload and owner approval; restored state alone cannot prove external effect history. Prevent split-brain dispatch by verifying old workers and credentials are disabled before enabling new ones. Independent high-water evidence must cover every potentially issued epoch and fence, not merely values visible in the restored snapshot. Exact source and validation mechanism require qualification; missing or contradictory evidence blocks rearm.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
If missing external history cannot be reconstructed retain affected scopes stopped and escalate; do not reset fences or idempotency keys based solely on restored snapshot.

## Acceptance
Synthetic restore, missing post-snapshot intent, stale credential and split-brain scenarios; measured RPO/RTO NOT_RUN. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
