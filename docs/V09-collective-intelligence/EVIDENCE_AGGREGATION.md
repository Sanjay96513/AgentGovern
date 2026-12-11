# Evidence aggregation — V09-03

Status: PROPOSED. GOV-004. Runtime acceptance NOT_RUN.

## L · W
Normalize proposition, entity, time, units and scope. Group observations by common source and transformation lineage. Assess source quality, freshness, contradictions and applicable independence requirements; do not count repeated claims as corroboration. Weighting rules versioned and explainable. No assumed independence or uncalibrated probabilities.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
Invalidate dependent recommendation eligibility on material source correction, revocation or expiry; preserve historical evidence digest. Required recommendation invalidation conflicts with local dispatch claims through applicable shared guards. Expiry is checked using qualified authoritative time.

## Acceptance
Three agents citing one source remain one correlated group; incompatible times cannot be combined without explicit normalization. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
