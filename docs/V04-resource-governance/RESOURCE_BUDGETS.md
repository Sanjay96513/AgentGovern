# Budget hierarchy — V04-02

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Budget fields: scope, resource kind, unit, limit, window start/end, committed usage, reserved amount, version and policy reference. Parent cap applies even when child has spare quota. Decimal or integer units; no floating money comparisons. Window rollover does not erase unresolved liabilities.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Freeze new reservations if counters disagree; rebuild from durable events under authorized reconciliation.

## Acceptance
Concurrent parent/child admissions and rollover preserve limits. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
