# Correlated failures — V09-05

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W
Track shared model/version, prompt, source, tool, deployment and evaluator lineage. Evaluate group failure under common-mode faults and independent perturbations. Diversity is a design variable, not a guarantee. Report joint failure rate, false consensus, denominator and uncertainty separately from individual accuracy.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
On common-source or judge failure quarantine affected evaluations; do not substitute consensus for missing independent checks.

## Acceptance
Inject shared corrupted input and verify agreement does not satisfy evidence gate; compare common-mode and independent scenarios. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
