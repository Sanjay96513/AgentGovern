# Provider adapters — V16-06

Status: PROPOSED. GOV-006/008/012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Neutral adapter contract separates validate, execute approved intent, query outcome and normalize usage/error. Capability matrix records effect semantics, idempotency key support and retention, reconciliation endpoint, timeout behavior, scope constraints and tested version. Unknown effect semantics deny unsafe retries. Credentials only at isolated gateway; adapters must not grant policy exceptions. Bind approved canonical exclusion-key derivation, enforceable resource bounds and authoritative outcome-query semantics to capability version. Adapter executes only fresh confirmed claims; recovery query is separately authorized and never a replay. No concrete vendor interface certified.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Lost response classified uncertain; query qualified authoritative outcome or escalate; never infer cancellation from timeout.

## Acceptance
Synthetic contract fixtures for two domains, duplicate operation, partial outcome and provider unavailable. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-D — Provider capability qualification (proposed)
Each approved capability version binds the provider account/namespace, endpoint/action, canonical business intent digest, effect cardinality and atomicity, deduplication scope, key retention lower bound, request-equivalence rules, concurrent duplicate behavior, timeout/late-send behavior, authoritative status lookup and visibility lag, partial-effect and final-usage semantics, resource ceilings, transport retry/redirect behavior, and evidence provenance. Missing or unverified fields block any operation depending on them. No vendor is certified by this contract.

| Provider class | Required evidence | New invocation after uncertainty |
|---|---|---|
| Qualified durable idempotency | Same namespace/key/digest deduplicated across concurrent and delayed requests; retention covers all possible arrivals and retry horizon; authoritative final outcome available | Blocked while unresolved under initial profile; future continuity extension requires separate approval and atomic exposure/exclusion continuity proof |
| Qualified definitive no-effect oracle | Authoritative terminal no-effect result and proof that all original sends/workers are fenced or cannot arrive later | Fresh scoped admission and claim after safe original disposition |
| Partial effect | Authoritative completed and outstanding components, final or conservatively bounded usage | No replay of original whole intent; separately approved residual intent only after reconciliation |
| Unqualified or ambiguous | Missing retention, namespace, delivery or outcome guarantees | No retry; hold exposure and escalate |

Q07-D adopts the conservative initial profile: even qualified provider idempotency does not permit a replacement invocation while original local commit, remote outcome or exposure remains unresolved. The first row defines prerequisites for a possible later explicitly approved continuity extension, not current permission; no implementation of overlapping attempts or reservation transfer is authorized. Once reconciled, a completed business effect is not retried. A terminal no-effect outcome plus proven absence of delayed original invocation allows fresh admission. If the provider key cannot be safely reused after a definitive no-effect outcome, any new provider key requires a reviewed provider contract and explicit linkage to the original business intent; never rotate a key merely to bypass uncertainty or a retained result.

Provider I/O is limited to the assigned gateway attempt; disable implicit SDK, HTTP client, proxy and queue retries/redelivery or redirects that can repeat effectful sends. Read-only recovery query is a separately scoped capability with its own resource limit and cannot create business effects. Qualified transport and provider behavior are prerequisites, not assumptions. AC-001.02, AC-007.01, AC-008.01, AC-012.02 NOT_RUN.
