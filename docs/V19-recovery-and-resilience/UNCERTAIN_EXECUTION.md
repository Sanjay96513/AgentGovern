# Uncertain execution — V19-05

Status: PROPOSED. GOV-002/007/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Distinguish local unknown commit, durable dispatch claim with no confirmed send, lost response and partial external outcome. Resolve local state by stable operation ID using authoritative reads and qualified driver procedure. Query provider only through approved read-only recovery capability; absent provider evidence means UNKNOWN, not failed. Retain reservation/exposure, exclusion holds and idempotency identity; conditional settlement once verified. A recovered committed claim never grants invocation authority. A new invocation requires qualified provider idempotency or authoritative proof of no prior effect, reconciled exposure and fresh scoped admission. Unknown local commit and unknown remote outcome remain separate dispositions. No exactly-once guarantee across systems.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original operation, authority epoch, fence, reservation and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

## R — Failure handling
Bound query attempts and elapsed time; escalate unresolved cases with scope, exposure and evidence; no blind replay, arbitrary release or automatic closure.

## Acceptance
Lost commit/response, provider timeout, partial effect and duplicate settlement scenarios; unknown remains held. NOT_RUN.

```mermaid
stateDiagram-v2
 [*] --> UNCERTAIN
 UNCERTAIN --> RECONCILING
 RECONCILING --> VERIFIED: authoritative evidence
 RECONCILING --> ESCALATED: unresolved
 VERIFIED --> SETTLED: conditional commit
 SETTLED --> [*]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
