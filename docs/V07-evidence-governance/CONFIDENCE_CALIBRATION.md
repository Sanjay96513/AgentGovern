# Confidence calibration — V07-06

Status: PROPOSED. GOV-004/009. Runtime acceptance NOT_RUN.

## L · W
Distinguish model-reported confidence from empirically calibrated probability. Require labeled outcomes, representative samples, calibration method, uncertainty and version before numeric confidence used for decisions. No multiplication of correlated agent scores. Unknown calibration remains qualitative.

## P · S · SM · D
Evidence service owns scoped observation and validation records; producers submit through authenticated API; validator records immutable revision and disposition; aggregation consumes qualified references, not raw peer authority. State SUBMITTED → VALIDATING → QUALIFIED/REJECTED/DEFERRED/ESCALATED; qualification may expire or be superseded. Gateway checks applicable evidence obligations alongside permit. Sensitive source data remains domain-owned; retention and access policy apply. Canonical architecture: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); policy obligations: [policy engine](../V03-policy-governance/POLICY_ENGINE.md).

## R
Drift or insufficient samples disables calibrated thresholds pending review.

## Acceptance
Uncalibrated scores cannot satisfy quantitative evidence gate; calibration protocol reproducible. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
