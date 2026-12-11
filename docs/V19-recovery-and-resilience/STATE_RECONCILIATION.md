# State reconciliation — V19-03

Status: PROPOSED. GOV-002/003/007/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Compare authoritative operation, task, reservation, permit, intent, outcome, guard, exclusion hold and audit versions. Compensating corrections must preserve monotonic fences and epochs, use applicable shared guard writes and retain unresolved exposure; never overwrite authoritative history with a projection. Distinguish missing projection from inconsistent authoritative state. Rebuild projections idempotently; correct authoritative records only via scoped, version-checked compensating transaction with before/after evidence. Provider evidence governs external outcome. No repair may erase unresolved exposure.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Freeze affected scope on contradictory sources; retain evidence and require independent disposition of material discrepancies.

## Acceptance
Duplicate/out-of-order events, mismatched counters and uncertain transaction tests preserve exposure and audit. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

Q07-F: reconstruct post-snapshot operation history using separately qualified independent sources, including unknown commit and delayed effect records. Join by canonical scope, business effect, operation/attempt and provider namespace/key/digest; retain conflicting evidence and prove completeness, not merely matching known records. Rebuild measured usage, unresolved liabilities and exclusion ownership atomically under scoped commands; do not infer absence from a missing restored record. Verify independent high-water bounds and old-writer closure before advancing replay-sensitive generations. Any unbounded exposure, missing scope/history or unresolved material contradiction blocks affected rearm. See [disaster recovery](DISASTER_RECOVERY.md) and [uncertain execution](UNCERTAIN_EXECUTION.md). AC-007.01, AC-008.02 NOT_RUN.
