# Exhaustion recovery — V04-08

Status: PROPOSED. GOV-002/008. Runtime acceptance NOT_RUN.

## L · W
When capacity insufficient return DEFER with reason and earliest eligible retry only if known. Pause noncritical dispatch, preserve recovery reserve, reconcile usage, resume through normal admission. Never increase cap automatically.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
On inconsistent ledger stop new effects; manual approved correction with before/after evidence.

## Acceptance
Exhausted provider, stale window and accounting mismatch fail closed and recover without blind retry. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
