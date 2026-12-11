# API quota management — V04-03

Status: PROPOSED. GOV-002. Runtime acceptance NOT_RUN.

## L · W
Allocate request units per provider, endpoint and shared account window. Enforce provider limits and local headroom; rate-limit signals reduce capacity. Retry attempts consume fresh quota unless provider contract establishes otherwise.

## P · S · SM · D
Resource service owns typed ledgers and reservation state; proposed MongoDB atomic transactions require topology qualification. Admission requests reservation; ledger checks limits and writes durable state; gateway validates reservation/fence before dispatch; settlement follows known outcome. Agent cannot mutate counters. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md) and [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
On throttling defer to eligible reset; no credential rotation to bypass limits. Unknown dispatch counts conservatively.

## Acceptance
Shared-account contention and provider 429 responses respect quota and retry bound. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
