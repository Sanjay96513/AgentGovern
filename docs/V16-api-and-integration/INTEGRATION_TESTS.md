# Integration tests — V16-07

Status: PROPOSED. GOV-001–012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Proposed matrix covers authenticated ingress to policy, atomic reservation/claim, permit issuance, dispatch, settlement, read projections and recovery. Use isolated synthetic provider and test database; verify ledger and external-effect oracle, not response text alone. Include concurrency, malformed schemas, cross-tenant access, revocation/dispatch ordering, unknown commit, idempotency and adapter bypass. Add cross-project shared-scope guard contention, conflicting exclusion keys, conditional release versus claim, evidence/approval invalidation, clock/expiry races, overrun accounting, duplicate claim response and recovered-claim replay denial. Test manifests bind versions, seeds, expected reasons and evidence. No implementation or test execution authorized.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
On failed invariant halt suite, preserve evidence and reset only verified isolated fixture state.

## Acceptance
All cases NOT_RUN; exact case decomposition and independent evidence required before admission. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
