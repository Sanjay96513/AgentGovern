# Acceptance criteria — V22-01

Status: PROPOSED. All runtime tests NOT_RUN. No gate opened.

## Requirement-to-case matrix
| Requirement | Case | Required observable result | Canonical design |
|---|---|---|---|
| GOV-001 | AC-001 | Missing, expired, revoked or altered permit denies dispatch; no prohibited effect | V11-05/06, V14-06 |
| GOV-002 | AC-002 | Concurrent reservations respect every applicable cap; uncertain exposure retained | V04-06, V15-04 |
| GOV-003 | AC-003 | One current task generation; stale claims denied; fallback reconciles prior intent | V05-03/05, V06-05 |
| GOV-004 | AC-004 | Common-source copies do not inflate independent quorum; material dissent preserved | V07-03/07, V09-02/06 |
| GOV-005 | AC-005 | Permuted policy input yields same disposition; unresolved conflict denies or escalates | V03-04, V08-02 |
| GOV-006 | AC-006 | Framework adapters cannot bypass gateway; same neutral admission contract | V10-01/06/07, V16-02 |
| GOV-007 | AC-007 | Audit and provider evidence correlate lost response; no blind replay | V18-02/07, V19-05 |
| GOV-008 | AC-008 | Timeout, restart and retry caps preserve outstanding exposure and safe resume | V14-07/08, V19-01 |
| GOV-009 | AC-009 | Preregistered controlled trials report denominators, uncertainty and hard violations | V12-07/08, V13-06, V21-01 |
| GOV-010 | AC-010 | Cross-tenant reads, writes, cached views and tool requests denied | V11-02/04, V15-05, V17-04 |
| GOV-011 | AC-011 | Missing, stale or mismatched approval blocks admission; stop fences new claims | V11-07/08, V22-07 |
| GOV-012 | AC-012 | Two distinct domain adapters use same core contracts without domain logic | V01-04, V16-06/07 |

## Additional mandatory case decomposition
AC-001/011: fresh versus recovered claim, shared identity/policy/approval/evidence invalidation, stop ordering and authoritative expiry. AC-002/005: shared-scope capacity and exclusion races, conditional release, overrun accounting and uncertain exposure retention. AC-003/008: unknown local commit, orphan recovery, post-snapshot high-water reconstruction and no replay. AC-004/009: late material evidence, denominator preservation, hard-invariant veto and isolated synthetic controls. AC-006/010/012: adapter bypass, server-derived exclusion keys, session-scoped projections and cross-domain contract equivalence. All remain NOT_RUN.

## Evidence procedure
Each case requires versioned fixture, exact baseline, preconditions, procedure, oracle, expected and observed results, evidence digest and independent reviewer. Include positive, negative, race and crash cases as applicable. No runtime result inferred from prose. All cases NOT_RUN. Quantitative thresholds and actual test artifacts pending.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
