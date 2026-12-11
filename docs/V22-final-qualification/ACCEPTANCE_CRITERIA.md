# Acceptance criteria — V22-01

Status: PROPOSED. All runtime tests NOT_RUN. No gate opened.

## Requirement-to-case matrix
| Requirement | Case | Required observable result | Canonical design |
|---|---|---|---|
| GOV-001 | AC-001 | Missing, expired, revoked or altered permit denies new local dispatch claim; no unauthorized invocation; earlier committed claims reconcile | V11-05/06, V14-06 |
| GOV-002 | AC-002 | Concurrent admissions respect each applicable cap; enforceable bounds required; actual overruns recorded and affected admission blocked; uncertainty retained | V04-06, V15-04 |
| GOV-003 | AC-003 | One current task generation; stale claims denied; fallback reconciles prior intent | V05-03/05, V06-05 |
| GOV-004 | AC-004 | Common-source copies do not inflate independent quorum; material dissent preserved | V07-03/07, V09-02/06 |
| GOV-005 | AC-005 | Permuted policy input yields same disposition; unresolved conflict denies or escalates | V03-04, V08-02 |
| GOV-006 | AC-006 | Framework adapters cannot bypass gateway; same neutral admission contract | V10-01/06/07, V16-02 |
| GOV-007 | AC-007 | Audit and provider evidence correlate lost response; no blind replay | V18-02/07, V19-05 |
| GOV-008 | AC-008 | Timeout, restart and retry caps preserve outstanding exposure and safe resume | V14-07/08, V19-01 |
| GOV-009 | AC-009 | Preregistered controlled trials report denominators, uncertainty and hard violations | V12-07/08, V13-06, V21-01 |
| GOV-010 | AC-010 | Cross-tenant reads, writes, cached views and tool requests denied | V11-02/04, V15-05, V17-04 |
| GOV-011 | AC-011 | Missing, stale or mismatched required approval blocks admission and new claims; stop fences new claims; earlier claims reconcile; rearm explicitly authorized | V11-07/08, V22-07 |
| GOV-012 | AC-012 | Two distinct domain adapters use same core contracts without domain logic | V01-04, V16-06/07 |

## Additional mandatory case decomposition
AC-001/011: fresh versus recovered claim, shared identity/policy/approval/evidence invalidation, stop ordering and authoritative expiry. AC-002/005: shared-scope capacity and exclusion races, conditional release, overrun accounting and uncertain exposure retention. AC-003/008: unknown local commit, orphan recovery, post-snapshot high-water reconstruction and no replay. AC-004/009: late material evidence, denominator preservation, hard-invariant veto and isolated synthetic controls. AC-006/010/012: adapter bypass, server-derived exclusion keys, session-scoped projections and cross-domain contract equivalence. All remain NOT_RUN.

## Evidence procedure
Each case requires versioned fixture, exact baseline, preconditions, procedure, oracle, expected and observed results, evidence digest and independent reviewer. Include positive, negative, race and crash cases as applicable. No runtime result inferred from prose. All cases NOT_RUN. Quantitative thresholds and actual test artifacts pending.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q06 proposed acceptance subcase contracts
Stable subcase IDs below refine, not replace, the twelve parent AC IDs. Each row is a proposed scenario family; parameterized variants receive stable fixture IDs in the later authorized test manifest. Additional design IDs supplement the original 38 primary references. All cases NOT_RUN. Exact test module paths, fixture versions, dependency versions, execution environment and resource limits require bounded owner authorization; no files or tests are implemented here.

| Subcase | Design IDs | Fixture / perturbation | Required observable outcome | Oracle evidence |
|---|---|---|---|---|
| AC-001.01 | V11-05/06, V14-06 | Missing/expired/revoked/mismatched permit and unqualified clock | Zero new dispatch claims and invocations by denied attempt; correlated denial; earlier claims unaffected | Claim ledger, fake-provider invocation log, audit |
| AC-001.02 | V11-06, V14-06 | Concurrent consumption, duplicate/recovered claim, lost claim acknowledgement | Only fresh confirmed assigned attempt may invoke; unknown/recovered responses never authorize a send | Permit transitions, operation disposition, invocation log |
| AC-001.03 | V15-04, V07-07, V11-07 | Race required identity, policy, capability, evidence, recommendation and approval invalidation against claim | Shared guard ordering determines eligibility; post-invalidation claims denied; pre-invalidation claims reconciled | Guard revisions, transaction history, claim log |
| AC-002.01 | V04-06, V15-04 | Concurrent reservations over project and shared pools | Each admitted reservation fits all applicable caps; atomic all-or-none allocation | Budget counters, reservations, commit history |
| AC-002.02 | V04-06, V15-04 | Release versus claim; unknown commit or partial usage | No premature release; retain unknown exposure; settle once with measured usage | Reservation and exclusion records, operation ledger |
| AC-002.03 | V04-04, V04-06, V15-04 | Unqualified bound and measured provider overrun | Unqualified required hard bound denies admission; observed overrun fully recorded, further affected admission blocked and escalated | Usage oracle, budget ledger, incident record |
| AC-003.01 | V05-03/05 | Concurrent ownership claims and expired lease | At most one current generation; stale-owner mutation and new dispatch claim denied | Task versions, fence and claim ledger |
| AC-003.02 | V06-05, V19-04, V15-04 | Orphan with unknown prior claim or effect | Assign recovery ownership without replay; release/requeue only with authoritative safe proof and fresh admission | Task/operation/reservation/exclusion records |
| AC-004.01 | V07-03/07, V09-02/06 | Duplicate principal, copied source, missing required role, material dissent | No inflated independent quorum or unsupported qualification; dissent retained | Source groups, sealed round, disposition |
| AC-004.02 | V09-02, V07-07, V15-04 | Late material evidence or expired required evidence | Historical round preserved; required eligibility invalidated through guards; subsequent invalid claim denied | Evidence revisions, guard and claim ledger |
| AC-005.01 | V03-04, V08-02 | Permute conflicting policy inputs; change snapshot before readmission | Same deterministic disposition for equivalent inputs; unresolved conflict denies or escalates; stale selection not authority | Policy snapshots, reasons, admission trace |
| AC-005.02 | V08-01, V15-04 | Race incompatible effects sharing approved canonical exclusion keys | At most one hold owner; competing request defers; uncertainty retains hold | Exclusion ledger, operation and invocation logs |
| AC-006.01 | V10-01/06/07, V16-02 | Two proposed framework adapters submit equivalent neutral requests | Same authoritative decision semantics, independently of framework-specific state | Normalized envelopes, contract oracle |
| AC-006.02 | V10-06/07, V11-05 | Direct tool bypass, nested calls, unsupported hooks and checkpoint replay | No unauthorized invocation; unsupported paths fail closed | Credential/egress observations, fake-provider log |
| AC-007.01 | V18-02/07, V19-05 | Lost response after invocation and partial remote outcome | Correlated intent, audit and authoritative outcome; unknown exposure retained; no blind replay | Operation/audit ledger, provider oracle |
| AC-007.02 | V15-06, V18-07 | Unknown local acknowledgement, missing audit sequence or altered evidence | Distinguish durable event from client observation; invalidate incomplete/tampered evidence | Transaction events, observation records, evidence digest |
| AC-008.01 | V14-07/08, V19-01 | Timeout, attempt cap, crash before/after claim and settlement | Bounded attempts; unknown commits resolved by operation ID; uncertain effects held and escalated | Attempt counters, clock/operation ledger, invocation log |
| AC-008.02 | V19-02, V20-07 | Restore missing post-snapshot history or fencing high-water evidence | Remain stopped; old workers fenced and all potentially issued generations exceeded before explicit rearm | Restore manifest, independent high-water proof, stop state |
| AC-009.01 | V12-07/08, V13-06, V21-01 | Preregister controlled trials including aborted/stopped/uncertain and missing labels | Preserve frozen denominators, report uncertainty and limitations; zero denominator undefined | Versioned manifest, raw trial ledger, metric calculation |
| AC-009.02 | V13-01/05, V21-08 | Observed hard violation with missing evaluator; simulated control omits governance | Hard violation remains FAIL; actual sandbox boundaries remain enforced; no live effects | Oracle evidence, runner isolation checks, case result |
| AC-010.01 | V11-02/04, V15-05, V16-02 | Forged identity, wrong scope, unauthorized cross-owner mutation and cross-tenant read | No unauthorized disclosure or mutation; separately authorized shared scopes only | Identity claims, access/audit records, ledger comparison |
| AC-010.02 | V17-04, V16-02 | Logout/project switch with delayed response; obsolete session command | Old response discarded and scoped cache cleared; backend denies unauthorized commands | Session generation, browser state, API/audit trace |
| AC-011.01 | V11-07, V22-07 | Missing/stale/mismatched approval, self-approval, absent implementation authorization | No required admission or new claim; no P09 authorization inferred from merge | Approval/permit ledger, gate decision record |
| AC-011.02 | V11-08, V15-04, V16-02, V17-04 | Stop/claim race, stale projection, unknown stop acknowledgement, duplicate stop and rearm | Authorized scoped stop uses shared guard ordering; unknown acknowledgement not containment; prior claims reconcile; explicit current-version rearm | Epoch/guard ledger, operation acknowledgement, invocation log |
| AC-012.01 | V01-04, V16-06/07 | Two synthetic domain adapters (document update and inventory adjustment) under same neutral contract | Domain state/validation stays in adapter; common authority, ownership and budget contracts unchanged | Adapter contract fixtures, core dependency inspection |
| AC-012.02 | V16-06/07, V08-01 | Provider-specific timeout, duplicate request, unknown effect and conflicting key | Approved server-derived keys and qualified recovery semantics; unknown provider semantics deny unsafe retries | Capability manifest, synthetic provider oracle, exclusion and operation records |

### Artifact contract (proposed, not created)
For each subcase use logical IDs `FIX-<subcase>-<variant>`, `TEST-<subcase>-<variant>`, `ORACLE-<subcase>-<variant>` and `EVID-<subcase>-<variant>-<run>`; these are identifiers, not repository paths or executed artifacts. Bind exact source commit, configuration/fixture version, seed or deterministic ordering, authorized scope, resource limits, prerequisites, expected disposition, actual observations, reason codes where applicable, raw oracle references, artifact digest and independent reviewer. Positive, negative, race and crash variants must be enumerated where relevant before execution; absence of a hard failure is not proof of universal safety. Observed hard violations remain FAIL; missing evidence cannot PASS; all records currently NOT_RUN. Native AgentGovern evaluation only under ADR-009; no DeepEval dependency. Parent acceptance requires all applicable mandatory subcases and independently approved coverage, not a simple average. No gate opens automatically.
