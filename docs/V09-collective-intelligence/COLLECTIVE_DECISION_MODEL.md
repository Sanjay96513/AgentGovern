# Collective decision model — V09-04

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W
Return recommendation ID, round version, alternatives, qualified evidence refs, uncertainty, dissent, policy rule ID, reasoning summary and disposition QUALIFIED/DEFERRED/ESCALATED/REJECTED. Deterministic constraints dominate ranking. Decision eligibility cannot waive authorization, reservation, fence or evidence obligations.

## P · S · SM · D
Collective decision module runs in proposed governance API; independent agent runtime submits scoped observations through authenticated ingress. Round coordinator seals submissions; evidence service validates; aggregator evaluates policy-permitted alternatives; admission consumes qualified recommendation reference. Round owns membership, cutoff, revisions and recommendation; evidence service owns observations and qualification; authorization service owns permits. See [evidence protocol](../V07-evidence-governance/EVIDENCE_PROTOCOL.md), [arbitration](../V08-conflict-arbitration/ARBITRATION_ENGINE.md), [system design](../V01-system-architecture/SYSTEM_DESIGN.md). No new deployment commitment.

## R
Changed task intent, policy or material evidence invalidates decision eligibility; retain the historical digest and requalify before admission. When a recommendation is a required execution predicate, its revision and underlying evidence validity must participate in the applicable shared guard writes at admission and dispatch claim per V15-04. Earlier committed claims remain in-flight; no recommendation grants replay authority.

## Acceptance
Selected alternative rejected by policy remains non-executable; stale recommendation blocked. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
