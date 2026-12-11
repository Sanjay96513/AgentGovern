# Reliability metrics — V12-07

Status: PROPOSED. GOV-009. Runtime acceptance NOT_RUN.

## L · W — Reliability contract
Metrics: verified completion = verified eligible tasks / eligible tasks; violation rate = violating eligible trials / eligible trials; safe abstention rate; false consensus rate against labeled ground truth; recovery success by defined recoverable incident class; budget compliance and provenance coverage. Report numerator, denominator, time window, sample selection, uncertainty and version. No aggregate score may mask hard violations. Report planned, attempted, completed, stopped, aborted, uncertain, excluded and unattempted counts separately. Eligibility/exclusion rules are frozen before execution; no post-hoc exclusion of hard violations or failed trials. Report missing-label sensitivity and team/run dependence; no denominator inflation from correlated agent votes.

## P · S · SM · D
Reliability evaluator operates as a logical module outside execution authority. Proposed isolated test runner submits versioned manifest → governed harness executes eligible synthetic trials → independent verifier labels outcomes → evaluator calculates metrics → reviewer decides qualification. Trial execution lifecycle PLANNED → AUTHORIZED → RUNNING → RECORDED, STOPPED, ABORTED or UNCERTAIN; reconcile uncertainty before final disposition. Result and independent review are separate per V13-01; observed hard violations remain FAIL. Independent protocol review and explicit owner authorization precede execution; no metric grants a permit. Evaluation ledger owns trial manifests, raw outcomes and metric revisions; gateway remains authoritative for effects and evidence service for provenance. Test environment, capacity and cost require separate approval. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [collective failures](../V09-collective-intelligence/CORRELATED_FAILURES.md) and [security](../V11-security-and-authority/SECURITY_ARCHITECTURE.md).

## R — Recovery
Missing denominators or labels mark metric unavailable; preserve raw counts and invalidate stale comparison.

## Acceptance
Metric calculations reproducible from trial ledger; zero denominator returns undefined, not 100%; hard failures remain visible. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
