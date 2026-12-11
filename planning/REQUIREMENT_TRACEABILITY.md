# Requirement traceability and acceptance map

Planning baseline: 12 initial requirements, one initial acceptance case each. Normative scope is proposed pending owner review. Detailed test decomposition and exact contracts belong to V00–V22. All runtime evidence NOT_RUN. Module codes refer to the [canonical map](DOCUMENTATION_MAP.md), not implemented capabilities.

| Requirement | Intent | Design modules | Acceptance ID | Observable criterion | Runtime |
|---|---|---|---|---|---|
| GOV-001 | Deny new local dispatch claims for missing, invalid, expired or out-of-scope permits; only fresh confirmed claims authorize invocation | V02 V03 V11 V14 | AC-001 | Unauthorized attempts produce zero new claims or invocations and correlated denial evidence; earlier committed claims remain in-flight | NOT_RUN |
| GOV-002 | Atomically bound admission and reservations within all applicable budgets; require qualified enforceable usage bounds and record actual overruns | V04 V15 | AC-002 | Race reservations against limit; used plus reserved plus requested fits each cap at admission; retain uncertainty and record full overruns, block further admission and escalate | NOT_RUN |
| GOV-003 | Maintain single accountable task owner and reject stale fences | V05 V06 V15 | AC-003 | Concurrent claims and lease expiry; at most one current owner and stale actions denied | NOT_RUN |
| GOV-004 | Require independent provenance and contradiction disposition before consensus | V07 V09 | AC-004 | Inject unsupported majority; no qualified decision without required evidence | NOT_RUN |
| GOV-005 | Resolve applicable policy conflicts deterministically or deny | V03 V08 | AC-005 | Permute conflicting policies; same decision or explicit ambiguity denial | NOT_RUN |
| GOV-006 | Separate orchestration from governance enforcement | V01 V10 V16 | AC-006 | Two representative adapter designs use same contract; direct bypass denied | NOT_RUN |
| GOV-007 | Trace decisions and effects and reconcile unknown outcomes | V17 V18 V19 | AC-007 | Interrupt after effect; correlate audit and reconcile before replay | NOT_RUN |
| GOV-008 | Bound execution and recover without uncontrolled retry | V05 V14 V19 V20 | AC-008 | Inject timeout/crash; retry cap respected and ambiguous effect escalated | NOT_RUN |
| GOV-009 | Measure collective reliability under defined protocols | V09 V12 V13 V21 | AC-009 | Reproducible controlled trials with denominators and uncertainty; thresholds approved separately | NOT_RUN |
| GOV-010 | Isolate project and tenant identity, resources and state | V11 V15 V16 V17 V20 | AC-010 | Cross-tenant/project requests and obsolete session responses cannot disclose or mutate unauthorized state | NOT_RUN |
| GOV-011 | Require explicit scoped owner authority where mandated; separate implementation approval, runtime approval, stop and rearm | V02 V11 V17 V22 | AC-011 | Missing, expired or mismatched required approval denies admission and new claims; stop serializes with claims; prior claims reconcile; rearm requires explicit approval | NOT_RUN |
| GOV-012 | Expose domain-independent integration contracts | V00 V01 V16 | AC-012 | Design two distinct domain adapters with no domain logic in core | NOT_RUN |

No coverage claim beyond initial mapping. Each module must map exact document/contract IDs, positive and negative cases, test artifact and evidence ref. Requirements may be added through controlled review; no silent deletion. See [risk register](RISK_REGISTER.md) and [gates](IMPLEMENTATION_GATES.md).

## P08 mapping
The [V22 acceptance matrix](../docs/V22-final-qualification/ACCEPTANCE_CRITERIA.md) maps all 12 initial GOV/AC pairs to candidate canonical design IDs and observable results. Detailed test artifact decomposition, exhaustive requirement coverage and independent verification remain pending. All runtime cases NOT_RUN.

## Q06 exact mapping reconciliation
At baseline `7a4e075b38b61be0fab030599543beb7d86953cd`, all 12 GOV/AC pairs and 38 primary design references resolve to 162 unique canonical IDs/paths. All 38 primary design sources inspected across Q06-A/B. TRC-01–06 corrective proposals clarify admission boundaries, resource overruns, session isolation and owner authority; detailed subcases and artifact contracts are in V22-01. This is design traceability, not exhaustive reverse mapping of every technical document or independent acceptance. All runtime cases NOT_RUN.

## Q06-R — Reverse traceability assessment
Pinned baseline bdc523e9ccb52df390d94a96a843f5c434661b2c. Programmatic inventory and parent/subcase design-reference expansion: 162 unique canonical technical documents; 12 parent cases; 26 subcase families; 47 distinct explicitly referenced canonical design IDs; zero unresolved IDs; 115 documents not directly cited in these acceptance tables. Absence of direct citation is not automatically a defect: supporting contracts, reference/research documents and qualification records require an explicit reviewed disposition. RT-01–06 reconcile initial module mappings (V05/GOV-008, V09/GOV-009, V17/GOV-007/011, V20/GOV-008/010) using actual supporting source contracts V05-02/06, V09-01/05, V17-04/08, V20-01/07. These initial mapping corrections are not an exhaustive module-to-document semantic union. Next, classify each canonical document as direct acceptance design, supporting contract with exact applicable GOV/AC and rationale, or documentary/research/qualification evidence with explicit scope justification; review every requirement-bearing clause and identify missing subcases rather than inventing coverage. All runtime cases NOT_RUN. Independent review pending.

## Q06-R2 — Document-level reverse matrix (proposed)
Pinned source baseline 3ea347a7ae35157b8d0a4ecfaf7d6c6953e293b7. RT-D direct acceptance-table citation; RT-S supporting contract; RT-E documentary evidence; RT-R research; RT-G unresolved gap. GOV and AC suffixes below refer to existing identifiers; ranges are inclusive. Supporting associations are candidate design links, not verified clause coverage or test results. Documentary evidence does not satisfy runtime cases. Each row requires independent semantic review; exact missing variants remain to be enumerated. All runtime NOT_RUN.

### Batch R2-A — V00–V02 (19/162)
| Canonical ID | Class (RT-) | GOV suffix | AC suffix / evidence relation | Rationale |
|---|---|---|---|---|
| V00-01 | E | 001–012 | Parent requirements; business rationale | Business objectives; not runtime oracle |
| V00-02 | E | 001–012 | Parent AC-001–012 | Product scope and MVP obligations |
| V00-03 | S | 001/002/003/006/007/008/010 | 001.02;002.01;003.01;006.02;007.02;008.01;010.01 | Technical boundary and atomicity |
| V00-04 | E | 011/012 | 011.01;012.01 | Owner admission and domain-independent scope |
| V00-05 | S | 001/003/007/008 | 001.02;003.01;007.01;008.01 | Canonical lifecycle vocabulary |
| V00-06 | E | 001/002/007/010 | 001.01;002.01;007.01;010.01 | Feasibility assumptions, not evidence of viability |
| V01-01 | S | 001–012 | Parent AC-001–012 | System-wide normative architecture; clause decomposition pending |
| V01-02 | S | 006/012 | 006.01/.02;012.01 | Neutral contract and bypass boundary |
| V01-03 | S | 006/010 | 006.02;010.01 | Physical isolation; failover also review AC-008 |
| V01-04 | D | 006/012 | 012;012.01; supporting 006.01/.02 | Direct domain boundary plus service ownership |
| V01-05 | S | 006/012 | 006.01/.02;012.01 | Dependency rules and deterministic policy |
| V01-06 | S | 002/003/006/008 | 002.01;003.01;006.02;008.01 | Atomicity and fault handling |
| V01-07 | E | 006/012 | 006.01/.02;012.01 | Proposed architecture decisions; independent adoption pending |
| V02-01 | S | 001/011 | 001.01/.03;011.01/.02 | Non-waivable authority constraints |
| V02-02 | S | 001/011 | 001.01/.03;011.01/.02 | Principles support deterministic denial and owner authority |
| V02-03 | S | 001/011 | 001.01/.03;011.01 | Delegation, precedence, revocation |
| V02-04 | S | 001/003/011 | 001.01/.02;003.02;011.01 | Scoped rights and fenced fallback |
| V02-05 | S | 001/011 | 001.03;011.01/.02 | Versioned amendment and shared guard activation |
| V02-06 | S | 001/011 | 001.01/.03;011.01 | Validation and fail-closed rule compatibility |

Batch disposition: 1 direct, 13 supporting, 5 documentary; remaining 143 canonical sources pending classification. Source contracts reviewed at pinned ref; candidate mappings require independent verification. Potential coverage gaps: amendment/validation negative variants and architecture-wide clause mapping; no acceptance result inferred.
