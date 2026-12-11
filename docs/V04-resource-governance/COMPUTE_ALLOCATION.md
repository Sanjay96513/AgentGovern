# Compute allocation — V04-05

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Admission caps concurrent slots, CPU/GPU time and memory by typed units. Use bounded workers and deadline; slot lease cannot authorize a new task after expiry. OS/container limits needed for hard enforcement.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Orphaned worker must be fenced or terminated before capacity reuse where required; otherwise mark unknown.

## Acceptance
Crash, memory pressure and slot exhaustion enforce ceilings. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
