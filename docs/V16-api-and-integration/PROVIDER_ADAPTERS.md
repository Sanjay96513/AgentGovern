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
