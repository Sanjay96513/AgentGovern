# Uncertain execution — V19-05

Status: PROPOSED. GOV-002/007/008. Runtime acceptance NOT_RUN.

## L · W — Recovery contract
Distinguish local unknown commit, durable dispatch claim with no confirmed send, lost response and partial external outcome. Resolve local state by stable operation ID using authoritative reads and qualified driver procedure. Query provider only through approved read-only recovery capability; absent provider evidence means UNKNOWN, not failed. Retain reservation/exposure, exclusion holds and idempotency identity; conditional settlement once verified. A recovered committed claim never grants invocation authority. Under the conservative Q07-D profile, a replacement invocation requires resolved local commit and remote outcome, authoritative no-effect proof including no possible delayed original send, reconciled exposure and fresh scoped admission. Provider idempotency alone never permits replacement while uncertainty remains. Unknown local commit and unknown remote outcome remain separate dispositions. No exactly-once guarantee across systems.

## P · S · SM · D
Recovery coordinator is a logical governance module with separately scoped authority; gateway retains credentials and authoritative intent/outcome ownership. Detect → contain → acquire recovery scope → inspect durable state → reconcile provider evidence → conditional settlement or escalation → explicit readmission. Incident state OPEN/CONTAINED/RECONCILING/RESOLVED/ESCALATED is distinct from permit and task states. Recovery records reference original business effect, operation, attempt, provider key/correlation, authority epoch, fence, guard revisions, reservation, exclusion holds, local commit disposition, external outcome and evidence. See [transaction semantics](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [kill switch](../V11-security-and-authority/KILL_SWITCH.md), [execution checkpoints](../V14-agent-harness/EXECUTION_CHECKPOINTS.md), [audit evidence](../V18-observability-and-audit/AUDIT_EVIDENCE.md).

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
 VERIFIED --> SETTLED: confirmed conditional settlement
 VERIFIED --> RECONCILING: unknown settlement commit
 ESCALATED --> RECONCILING: authorized new evidence
 SETTLED --> [*]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-D — Outcome and settlement decision contract
| Authoritative disposition | Recovery action |
|---|---|
| Local claim definitely absent and no possible send | Fence original attempt; conditionally release unused reservation/holds once safe |
| Durable claim but send status unknown | Treat as potentially effectful; query qualified provider oracle; retain all unresolved exposure |
| Terminal no effect | Verify no delayed original send/worker can act, settle actual usage including query/send costs, release safe holds; new attempt requires fresh admission |
| Confirmed complete effect | Settle measured usage exactly once locally; return compatible prior result; no business replay |
| Partial effect with unresolved remainder | Record verified components without finalizing unknown exposure; retain applicable exclusions and unresolved reservation |
| Terminal partial effect | Settle verified usage; release only proven safe holds; any residual work is a separately authorized, distinct intent |
| Unknown or contradictory outcome | Preserve original IDs and holds; bounded read-only reconciliation then escalate |
| Unknown settlement commit | Resolve original settlement operation by authoritative lookup; no repeated accounting, premature release or replacement |

A provider response, absence of status, transport timeout, worker crash, local lease expiry or expired provider key is not definitive no-effect proof. Evidence must bind account/namespace, business digest, provider key/correlation, observed effect and terminality, usage and provenance; contradictory evidence stays unresolved. Escalation changes responsibility/disposition, not exposure. Reopen only through separately authorized recovery with new authoritative evidence and stable original identities. No provider invocation from recovery permission. Q07-D conservative profile and future continuity extension boundaries are in [provider adapters](../V16-api-and-integration/PROVIDER_ADAPTERS.md). AC-002.02, AC-007.01, AC-008.01, AC-012.02 NOT_RUN.
