# Token budget management — V04-04

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Reserve a conservative, enforceable upper bound for each admitted invocation including input/output and applicable provider accounting; tool loops and retries require separately bounded admission. Configure provider output ceiling and verify accounting semantics. An estimate alone cannot establish a hard cap; deny workloads without a qualified bound where policy requires one. Record and escalate any observed overrun without suppressing measured usage. Settle measured provider usage once using correlated request ID; distinguish tokens from cost. Streaming interruption does not imply zero usage.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
If usage absent hold conservative reservation and reconcile; insufficient budget denies further generation.

## Acceptance
Concurrent generation and missing usage cannot lead to silent overspend. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
