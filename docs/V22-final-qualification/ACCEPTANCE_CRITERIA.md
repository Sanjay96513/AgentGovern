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


## Q06-R3 — Candidate fixture variant register
Pinned documentary baseline `ca1e9dc35668234d32b0e37d88f54a6f7a7ee269`. These are proposed scenario groups, not executable fixtures. Each row defines four logical variant groups P (positive), N (negative), C (concurrency/boundary), R (crash/recovery). Semicolon/comma-separated perturbations must be decomposed into individual parameterized variants with explicit prerequisites, expected observations and independent review before execution. C covers deterministic ordering or matched comparisons when concurrency is not the relevant dimension. No default pass for unavailable evidence. Existing parent/subcase contracts remain authoritative; cross-family associations do not expand permission. All NOT_RUN.

| Subcase | P — positive | N — negative | C — concurrency/boundary | R — crash/recovery | Candidate oracle |
|---|---|---|---|---|---|
| AC-001.01 | valid scoped permit and qualified time => one eligible claim | missing, expired, revoked, altered, wrong scope or unqualified clock => zero new claims | expiry boundary and guard change before/after claim => ordering determines eligibility | clock unavailable/restart => fail closed; existing claims preserved | permit, clock evidence, guard, claim and invocation ledger |
| AC-001.02 | fresh confirmed claim => one bounded assigned send | duplicate/recovered claim or wrong attempt => no send | concurrent consumption => one winner | lost commit acknowledgement, crash before/after send => reconcile original; no inferred authority | operation disposition, acknowledgement, attempt and invocation oracle |
| AC-001.03 | matching current revisions => eligible | stale identity/policy/capability/evidence/recommendation/approval/config => deny | each required GF guard invalidation versus claim in both orders => no post-invalidation claim | unknown invalidation commit => resolve authoritative revision; no optimistic eligibility | guard dependency set, revisions, transaction order and claims |
| AC-002.01 | request fits all scoped pools => reserve all | one pool insufficient, wrong unit, forbidden reserve borrowing => reserve none | competing admissions, shared pool and rollover => no oversubscription at admission | unknown reservation commit => lookup same operation; no duplicate reserve | all pool counters, typed units, reservation and commit records |
| AC-002.02 | confirmed safe release or measured settlement => conditional mutation once | unresolved effect, wrong identity or stale revision => retain applicable holds | release versus claim, duplicate settlement, exclusion conflict => no premature release or double accounting | partial effect, unknown settlement commit, restart => reconcile original and retain unknown liability | reservation, exclusion, usage and operation ledger |
| AC-002.03 | qualified enforceable bounds => admit within limits | estimate only, missing bound, mismatched unit => deny; measured overrun => record full amount | overrun versus admission => block affected subsequent claims/admissions as specified by guards | provider usage unavailable or orphaned compute => retain exposure, escalate | bound qualification, measured usage, budget and incident |
| AC-003.01 | eligible worker claims task => current fence | wrong scope, stale fence, unqualified time => deny | two claims, renew versus expiry => one current owner | lost claim acknowledgement or restart => reconcile before action | task revision, lease/clock, fence and claim records |
| AC-003.02 | definite no claim/send => fenced release and fresh admission | unknown prior effect, ineligible fallback or stale worker => recovery only | fallback versus late original owner => no duplicate effect | orphan after send or restore => retain original identities, holds and independent high-water requirements | task, operation, provider oracle and exposure records |
| AC-004.01 | independent required sources and resolved dissent => eligible recommendation | copies, duplicate principal, missing role, common-source errors, unresolved material dissent => not qualified | permuted submissions and quorum/threshold boundary => equivalent result | missing or late submission => sealed round retained, no fabricated consensus | source lineage, sealed round, quorum, dissent and evidence oracle |
| AC-004.02 | current qualified evidence => eligible | expired evidence, unresolved contradiction or stale recommendation => deny | material late evidence versus claim => guard ordering; preserve historic round | failed supersession or unknown invalidation => reconcile and fail closed | evidence revisions, round history, guard and claim records |
| AC-005.01 | equivalent valid policy inputs => deterministic disposition | malformed predicate, duplicate rule ID, ambiguous overlap or retired last allow => deny or escalate | permutation, activation/revision race => same snapshot result or stale rejection | unknown policy activation commit => reconcile version before admission | policy snapshot, reason codes, review and guard ledger |
| AC-005.02 | distinct nonconflicting approved keys => separate eligible holds | unqualified key derivation, wrong scope or stale key version => deny | same canonical key, migration and deadlock victim races => one owner; uncertain hold retained | crash/unknown effect => no time-only release | canonical keys, exclusion ledger, transaction and provider logs |
| AC-006.01 | two neutral adapter requests equivalent => same authoritative outcome | framework state used as authority, malformed envelope => deny | concurrent equivalent adapters => common atomic enforcement | checkpoint/resume or adapter restart => reconcile prior operation | normalized envelopes, decision ledger and adapter contract oracle |
| AC-006.02 | authorized gateway path => scoped effect | direct socket/DB, nested MCP, subprocess, redirect, secret canary or unsupported hooks => deny/no leak | registry suspension or capability change versus invocation => guarded ordering | checkpoint replay, hidden transport retry => no unauthorized additional send | egress, credentials, role grants and fake provider log |
| AC-007.01 | verified complete effect => correlate and settle | missing/contradictory provider evidence, partial effect or expired provider key => no blind replay | duplicate outcomes and late original send => preserve identity and reconcile | lost response, timeout, partial effect => retain holds; bounded recovery | original operation, audit, provider oracle and settlement records |
| AC-007.02 | transactional audit and diagnostic correlation => reconstruct | altered digest, missing sequence, trace spoofing, cross-scope read => reject evidence or deny | duplicate/out-of-order events and sampling => authoritative history unchanged | collector failure vs mandatory ledger failure, lost acknowledgement => degrade diagnostics or deny affected claims respectively | audit transaction, observation record, digest and access oracle |
| AC-008.01 | bounded eligible attempts => stop at configured limits | unqualified timeout/retry or unsupported recovery => deny | breaker probe race, cancellation versus claim => scoped bounded behavior | crash before/after admission, claim, send, settlement; deadline exhaustion => reconcile, no replacement while uncertain | attempt counters, clock, operation/claim and invocation oracle |
| AC-008.02 | complete isolated restore evidence and explicit rearm => eligible fresh execution | missing history, high-water, scope, old-writer closure, invalid manifest or overflow => remain stopped | old allocator/worker or delayed send during restore => no unsafe rearm | rollback below reserved ranges, partial liabilities, unknown rearm ack => hold stopped and reconcile | independent issuance/closure, restore manifest, provider and guard records |
| AC-009.01 | preregistered matched trials and known labels => reproducible reported counts | missing labels, zero denominator, model/version drift => explicit unavailable/limitations | matched team versus individual treatments and common-source errors => preserve strata and denominators | stopped/aborted/uncertain/unattempted trials => retain planned and attempted denominators | manifest, raw trial ledger, label/oracle and metric calculation |
| AC-009.02 | authorized isolated synthetic runner and independent oracle => separate result and review | hard violation with missing evaluator => FAIL; prohibited dependency or live credential => block | control/treatment simulated omissions => actual sandbox invariants remain | judge disagreement, corrupted fixture, unexpected egress or exhausted budget => stop, preserve evidence | runner isolation, dependency evidence, hard-failure oracle and disposition |
| AC-010.01 | authorized scoped read/write/export => permitted only within scope | forged issuer/audience, wrong tenant, direct DB, forbidden role, secret leak => deny/no disclosure | membership revocation versus claim and shared-scope resolution => ordered enforcement | stale credential/config reload or recovery identity => no widened privileges | identity, role/egress, access audit and ledger comparison |
| AC-010.02 | current session response => scoped projection | obsolete response/command, wrong tenant/deep link => discard or backend deny | logout/project switch versus delayed response => no stale cache repopulation | reconnect, session restart or failed refresh => clear affected scope; stop path remains separately authorized | session generation, browser state, API and audit |
| AC-011.01 | independent approved current scoped decision => eligible only for authorized action | missing/stale/mismatched/self approval, merge or next-action as approval => deny | approval revocation versus claim => guard ordering | unknown approval commit or expired decision => resolve and fail closed | approval, gate, guard and permit ledger |
| AC-011.02 | authorized stop then verified explicit current-version rearm => eligible only after all prerequisites | unauthorized stop/rearm, incomplete restore proof, stale authority => deny | stop/claim race, duplicate stop, stale UI => authoritative ordering and prior claims reconcile | lost stop/rearm acknowledgement or credential rotation failure => uncertain containment, keep execution disabled as applicable | epoch, guard, acknowledgement, provider and owner decision |
| AC-012.01 | document-update and inventory-adjustment synthetic adapters => same neutral core semantics | domain logic in core, unsupported adapter version or malformed request => reject | equivalent requests under concurrent domain workloads => common controls | adapter restart or checkpoint recovery => stable operation identity | adapter fixtures, normalized contracts and core dependency inspection |
| AC-012.02 | qualified provider capability and safe terminal disposition => authorized distinct fresh intent where eligible | unknown provider semantics, wrong namespace/key/digest or unqualified resource bound => deny unsafe retry | duplicate request, shared conflict key and delayed original arrival => retain holds; no replacement while unresolved | timeout, partial effect, expired provider key or unknown outcome => bounded read-only recovery | capability manifest, provider oracle, exclusion and operation records |

### Variant identity and admission
For each row reserve logical groups `FIX-AC-<suffix>-P`, `-N`, `-C`, `-R`; concrete variant IDs append a stable numeric suffix after individual perturbations are enumerated. Bind TEST/ORACLE/EVID IDs per existing artifact contract. 26 families × 4 groups = 104 candidate groups, not 104 individually qualified fixtures. Each concrete variant must bind canonical document ID, exact clause/section, GOV/AC, expected durable disposition, acknowledgement, reconciliation and external effect independently where relevant, exact source/configuration/fixture versions, controlled ordering/seed, scope, oracle, limits and reviewer. Record applicability and justification for any omitted case; no silent omissions. Hard failures remain FAIL. No runtime files, dependency installation, infrastructure or tests authorized. ADR-009 research only; G00 pending; G01–G06 closed.


## Q06-R4-A — Concrete candidate variants: GOV-001 and GOV-002
Baseline `98a63c1a90fd64ebd8493a4726677de8d78ea924`. Each row is a separately addressable proposed fixture, with a source-section locator and expected observable outcome. Unless overridden, preconditions are isolated synthetic scope, authorized fixture runner, matching current revisions, qualified contracts, stable operation identity, no live credentials, and no existing effect. Vary only the named input; for races enforce both stated linearization orders using barriers, not sleeps. All values are synthetic, not production limits. For GF cases instantiate only applicable eligibility mutations per the source guard family; individual mutation subtypes and scope permutations still require expansion. Use parent R3 oracle plus exact command/claim/invocation/usage evidence, and V15-04 Q07-H disposition axes. TEST/ORACLE/EVID IDs inherit the FIX suffix. All NOT_RUN; exact source-clause offsets, concrete fixture schemas, resource ceilings, driver/time/provider qualification and independent review remain pending.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-001.01-P01 | V11-06 §Q07-C; V15-04 §Q07-C / Conservative admission and claim proof | Valid permit, current dependencies; L≥start and U+B_commit<expiry | Commit one eligible claim |
| FIX-AC-001.01-N01 | V11-06 §Q07-C | Permit absent | No new claim |
| FIX-AC-001.01-N02 | V11-06 §Q07-C | Permit expired | No new claim |
| FIX-AC-001.01-N03 | V11-06 §Q07-C | Permit revoked | No new claim |
| FIX-AC-001.01-N04 | V11-06 §Q07-C; V11-04 §Acceptance | Digest altered | No new claim |
| FIX-AC-001.01-N05 | V11-06 §Q07-C | Wrong scope | No new claim |
| FIX-AC-001.01-N06 | V15-04 §Q07-C / Conservative admission and claim proof | Clock unqualified | No new claim |
| FIX-AC-001.01-N07 | V15-04 §Q07-C / Conservative admission and claim proof | L below start | No new claim |
| FIX-AC-001.01-N08 | V15-04 §Q07-C / Conservative admission and claim proof; V15-02 Q07-C | No qualified commit bound or atomic expiry mechanism | No new claim |
| FIX-AC-001.01-N09 | V15-04 §Q07-C / Conservative admission and claim proof | Stale time sample | No new claim |
| FIX-AC-001.01-C01 | V15-04 §Q07-C / Conservative admission and claim proof | U+B_commit equals expiry | Deny exclusive upper boundary |
| FIX-AC-001.01-C02 | V15-04 §Q07-C / Conservative admission and claim proof | U+B_commit greater than expiry | Deny |
| FIX-AC-001.01-C03 | V15-04 §Q07-B / Command dispositions and serialization | Invalidation commits before claim | Deny new claim |
| FIX-AC-001.01-C04 | V15-04 §Q07-B / Command dispositions and serialization | Claim commits before invalidation | Retain earlier claim; reconcile |
| FIX-AC-001.01-C05 | V15-04 §Q07-C / Conservative admission and claim proof | Definitely aborted attempt retries with now-invalid time | Deny; renew proof |
| FIX-AC-001.01-R01 | V15-04 §Q07-C / Conservative admission and claim proof | Time source unavailable | Deny new claim; retain earlier claims |
| FIX-AC-001.01-R02 | V15-04 §Q07-C / Conservative admission and claim proof | Clock steps backwards or fails over without qualification | Deny new claim |
| FIX-AC-001.01-R03 | V15-04 §Q07-C / Conservative admission and claim proof | Process restart without fresh clock proof | Deny new claim |
| FIX-AC-001.01-R04 | V15-04 §Q07-C / Conservative admission and claim proof | Prolonged commit exceeds qualified proof envelope | No authorization from unqualified proof; reconcile actual disposition |
| FIX-AC-001.02-P01 | V15-04 §Q07-C / Acknowledgement and invocation boundary; V00-03 §P01 reconciliation; V00-05 §P01 reconciliation; V01-01 §S — Sequence | Original uninterrupted attempt, fresh acknowledgement and valid send age | At most one assigned invocation |
| FIX-AC-001.02-N01 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Duplicate claim response | No additional send |
| FIX-AC-001.02-N02 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Recovered persisted claim | No send |
| FIX-AC-001.02-N03 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Wrong attempt identity | No send |
| FIX-AC-001.02-N04 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Acknowledgement age exceeds qualified limit | No send; reconcile |
| FIX-AC-001.02-N05 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Claim-to-send deadline missed | No send; reconcile |
| FIX-AC-001.02-N06 | V11-06 §Q07-D | Attempt to transition settled permit back to claimed | Reject transition |
| FIX-AC-001.02-C01 | V15-04 §Q07-B / Command dispositions and serialization | Two concurrent consumers of same permit | At most one fresh claim; loser cannot invoke |
| FIX-AC-001.02-C02 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Duplicate result delivered before original attempt consumes authority | Duplicate grants no authority; original at most once |
| FIX-AC-001.02-R01 | V15-04 §Q07-H; V15-04 §Q07-C / Acknowledgement and invocation boundary; V13-08 §Acceptance | Commit acknowledgement lost; authoritative record later found | COMMITTED with historical UNKNOWN_ACK; no send from recovery |
| FIX-AC-001.02-R02 | V15-04 §Q07-H; V15-04 §Q07-C / Acknowledgement and invocation boundary | Commit acknowledgement lost; definitive abort later proven | ABORTED; no send from old attempt |
| FIX-AC-001.02-R03 | V15-04 §Q07-C / Acknowledgement and invocation boundary; V14-06 §Q07-C final paragraph | Crash after claim before send | Recovered process cannot send; reconcile |
| FIX-AC-001.02-R04 | V15-04 §Q07-C / Acknowledgement and invocation boundary; V14-06 §Q07-C final paragraph | Crash after send before outcome | Hold unresolved effect; no replacement |
| FIX-AC-001.02-R05 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Transport hidden retry requested | No unauthorized extra send |
| FIX-AC-001.03-P01 | V15-04 §Q07-B guard matrix | Current complete guard set and matching revisions | Eligible subject to all other predicates |
| FIX-AC-001.03-P02 | V15-04 §Q07-B guard matrix | Compatible admission changes write sequence only | No false eligibility invalidation |
| FIX-AC-001.03-N01 | V15-04 §Q07-B guard matrix; V11-03 §R | Stale required identity revision | Deny claim |
| FIX-AC-001.03-N02 | V15-04 §Q07-B guard matrix | Stale required policy revision | Deny claim |
| FIX-AC-001.03-N03 | V15-04 §Q07-B guard matrix | Stale required capability revision | Deny claim |
| FIX-AC-001.03-N04 | V15-04 §Q07-B guard matrix | Stale required evidence revision | Deny claim |
| FIX-AC-001.03-N05 | V15-04 §Q07-B guard matrix | Stale required recommendation revision | Deny claim |
| FIX-AC-001.03-N06 | V15-04 §Q07-B guard matrix | Stale required approval revision | Deny claim |
| FIX-AC-001.03-N07 | V15-04 §Q07-B guard matrix | Stale required config revision | Deny claim |
| FIX-AC-001.03-N08 | V15-04 §Q07-B guard matrix | Required guard absent | Deny |
| FIX-AC-001.03-N09 | V15-04 §Q07-B guard matrix | New dependency absent from bound set | Deny until fresh admission |
| FIX-AC-001.03-N10 | V15-04 §Q07-B guard matrix | Caller supplies incorrect scope membership | Deny or derive authoritative scope; no bypass |
| FIX-AC-001.03-C01 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-01 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C02 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-01 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C03 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-02 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C04 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-02 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C05 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-03 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C06 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-03 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C07 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-04 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C08 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-04 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C09 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-05 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C10 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-05 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C11 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-06 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C12 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-06 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C13 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-07 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C14 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-07 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C15 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-08 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C16 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-08 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C17 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-09 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C18 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-09 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C19 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-10 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C20 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-10 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C21 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-11 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C22 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-11 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-C23 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-12 applicable invalidation commits first | Subsequent stale claim denied |
| FIX-AC-001.03-C24 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-12 applicable claim commits first | Earlier claim retained; later invalidation blocks affected stale claims |
| FIX-AC-001.03-R01 | V15-04 §Q07-B / Command dispositions and serialization; V15-04 §Q07-H | Invalidation commit acknowledgement unknown | Resolve original operation; no optimistic eligibility |
| FIX-AC-001.03-R02 | V15-04 §Q07-B guard matrix | Membership/key migration cannot establish common write boundary | Affected scope stays stopped pending reconciliation |
| FIX-AC-002.01-P01 | V04-02 §L · W; V15-04 §Q07-B / Command dispositions and serialization | Every pool has sufficient capacity, typed units match | Atomically reserve all pools |
| FIX-AC-002.01-N01 | V04-02 §L · W | Parent insufficient though child has spare capacity | No reservation |
| FIX-AC-002.01-N02 | V04-02 §L · W | Child insufficient though parent has spare capacity | No reservation |
| FIX-AC-002.01-N03 | V04-02 §L · W | Resource units mismatch | No reservation |
| FIX-AC-002.01-N04 | V04-07 §Acceptance; V04-01 §L · W | Unauthorized emergency reserve borrowing | No reservation |
| FIX-AC-002.01-N05 | V04-06 §R and Q07-D | Duplicate logical operation with mismatched digest | Deny |
| FIX-AC-002.01-C01 | V04-02 §L · W; V15-04 §Q07-B / Command dispositions and serialization; V00-03 Requirements; V01-06 pattern table; V04-01 §L · W; V02-02 principle table | Synthetic shared cap 10 units, two requests of 6, zero used/reserved | At most one admitted; no partial allocation |
| FIX-AC-002.01-C02 | V04-02 §L · W | Window rollover while old exposure unresolved | Carry liabilities; no erased exposure |
| FIX-AC-002.01-C03 | V04-06 §R and Q07-D | Concurrent matching duplicate admission | One compatible reservation result |
| FIX-AC-002.01-R01 | V04-06 §R and Q07-D; V15-04 §Q07-B / Command dispositions and serialization; V04-01 §R | Reservation committed but acknowledgement lost | Lookup original; no duplicate reserve |
| FIX-AC-002.01-R02 | V04-02 §L · W; V04-08 §R | Counter mismatch after restart | Freeze affected new reservations; reconcile |
| FIX-AC-002.02-P01 | V04-06 §R and Q07-D | Authoritative no claim or possible send; conditional fence | Release unused reservation once |
| FIX-AC-002.02-P02 | V04-06 §R and Q07-D | Terminal verified usage and safe disposition | Settle measured usage once; release proven safe remainder |
| FIX-AC-002.02-N01 | V04-06 §R and Q07-D | Unresolved remote effect | Retain applicable holds |
| FIX-AC-002.02-N02 | V15-04 §Q07-B / Command dispositions and serialization; V04-06 §R and Q07-D | Wrong operation identity | No unauthorized settlement |
| FIX-AC-002.02-N03 | V15-04 §Q07-B / Command dispositions and serialization; V04-06 §R and Q07-D | Stale expected revision | No mutation |
| FIX-AC-002.02-N04 | V04-06 §R and Q07-D | TTL elapsed without no-effect proof | No release |
| FIX-AC-002.02-C01 | V15-04 §Q07-B / Command dispositions and serialization; V04-06 §R and Q07-D | Release commits before competing claim | Claim denied |
| FIX-AC-002.02-C02 | V15-04 §Q07-B / Command dispositions and serialization; V04-06 §R and Q07-D | Claim commits before competing release | No premature release |
| FIX-AC-002.02-C03 | V04-06 §R and Q07-D | Duplicate matching settlement | No double accounting |
| FIX-AC-002.02-C04 | V15-04 §Q07-B guard matrix | Conflicting exclusion hold while effect unresolved | No replacement hold owner |
| FIX-AC-002.02-R01 | V04-06 §R and Q07-D | Partial verified usage with unknown remainder | Record known usage once; retain unresolved liability |
| FIX-AC-002.02-R02 | V04-06 §R and Q07-D; V15-04 §Q07-H | Settlement acknowledgement unknown; examine reservation/exclusion disposition | Resolve original settlement before release; retain uncertainty until authoritative disposition |
| FIX-AC-002.02-R03 | V04-06 §R and Q07-D | Restart with unresolved reservation | Preserve liability and exclusion |
| FIX-AC-002.02-R04 | V04-06 §R and Q07-D | Terminal no effect but measured usage nonzero | Account actual usage; release only safe remainder |
| FIX-AC-002.03-P01 | V04-04 §L · W and R | Qualified enforceable bound including input/output | Admit only within all applicable limits |
| FIX-AC-002.03-N01 | V04-04 §L · W and R | Estimate only | Deny required hard-bound admission |
| FIX-AC-002.03-N02 | V04-04 §L · W and R | Missing qualified bound | Deny |
| FIX-AC-002.03-N03 | V04-02 §L · W; V04-04 §L · W and R | Tokens supplied as cost units | Deny |
| FIX-AC-002.03-N04 | V04-06 §R and Q07-D; V04-04 §L · W and R | Observed usage exceeds reserved amount | Record full measured overrun; block affected admission and escalate |
| FIX-AC-002.03-C01 | V15-04 §Q07-B guard matrix; V04-06 §R and Q07-D | Overrun guard mutation commits before subsequent admission | Block affected admission |
| FIX-AC-002.03-C02 | V15-04 §Q07-B guard matrix; V04-06 §R and Q07-D | Admission commits before overrun mutation | Preserve committed obligations; block later affected admission |
| FIX-AC-002.03-R01 | V04-04 §L · W and R; V10-08 §R | Provider usage unavailable after streaming interruption | Hold conservative exposure; reconcile |
| FIX-AC-002.03-R02 | V04-05 §R | Orphaned compute worker cannot be proven fenced | Mark unknown; do not reuse affected capacity |

Batch: 105 proposed variants across 24 groups and six subcases. Group decomposition is initial, not proof of exhaustive clause coverage. No runtime admission or gate change.


## Q06-R4-B — Concrete candidate variants: GOV-003 through GOV-005
Pinned source baseline `98a63c1a90fd64ebd8493a4726677de8d78ea924`. Apply R4-A common synthetic preconditions, evidence/disposition axes and artifact-ID contract. Each ordered race is a distinct fixture; synthetic quorum/threshold values are illustrative policy inputs, not adopted thresholds. Parent R3 oracles apply with task/fence/claim and invocation records for GOV-003; source lineage, sealed round, evidence revision, dissent and guard records for GOV-004; policy pointer, reason, arbitration/exclusion and operation records for GOV-005. Exact reason codes, executable schemas, clock and provider contracts and independent review remain unqualified. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-003.01-P01 | V05-03 §L · W; V05-01 §L · W | Eligible task at expected version, absent safe lease | Assign one current owner and increment fence |
| FIX-AC-003.01-P02 | V05-04 §L · W; Q07-C | Current principal and fence, qualified proof through renewal commit | Renew within task deadline and maximum extension |
| FIX-AC-003.01-N01 | V05-03 §L · W; V05-01 §Acceptance | Wrong tenant/project/task scope | No claim or mutation |
| FIX-AC-003.01-N02 | V05-05 §L · W | Stale fence presented for mutation | Deny mutation |
| FIX-AC-003.01-N03 | V05-05 §R | Stale fence presented for new local dispatch | Deny claim |
| FIX-AC-003.01-N04 | V05-04 Q07-C | Unqualified clock during renewal | Deny renewal |
| FIX-AC-003.01-N05 | V05-04 Q07-C | Clock uncertainty does not prove expiry | No reassignment based on uncertain expiry |
| FIX-AC-003.01-N06 | V05-04 §L · W | Renewal exceeds maximum extension or task deadline | Deny renewal |
| FIX-AC-003.01-N07 | V05-03 §L · W | Expected task version mismatched | No claim |
| FIX-AC-003.01-N08 | V05-04 §L · W | Wrong principal attempts renewal | Deny |
| FIX-AC-003.01-C01 | V05-03 §Acceptance; V05-01 §Acceptance; V10-03 §Acceptance | Two eligible workers claim same task/version concurrently | At most one current owner; one generation advance |
| FIX-AC-003.01-C02 | V05-04 Q07-C | Renewal commits before qualified expiry/reassignment | Reassignment revalidates current lease; no simultaneous owners |
| FIX-AC-003.01-C03 | V05-04 Q07-C; V05-05 §R | Qualified reassignment commits before old renewal | Old renewal and subsequent claims denied |
| FIX-AC-003.01-C04 | V05-05 §R | Fence invalidation commits before old dispatch claim | Deny new claim |
| FIX-AC-003.01-C05 | V05-05 §R | Old dispatch claim commits before fence invalidation | Prior claim remains in-flight; no cancellation inferred |
| FIX-AC-003.01-C06 | V05-03 §L · W | Ownership claim coupled with failed resource admission | No dispatchable partial state |
| FIX-AC-003.01-R01 | V05-03 §R | Claim acknowledgement lost after commit | Resolve same operation; no double claim |
| FIX-AC-003.01-R02 | V05-03 §R; §Acceptance | Definitive claim transaction abort | No owner inferred; retry only after fresh eligibility |
| FIX-AC-003.01-R03 | V05-04 §R | Delayed heartbeat following worker loss | No stale authority restored |
| FIX-AC-003.01-R04 | V05-05 §R | Restart with unresolved old dispatch | Preserve original intent; reconcile without new stale claim |
| FIX-AC-003.02-P01 | V06-05 §L · W; §R; V05-05 §R; V19-04 §L · W; V02-04 workflow and duties; V05-01 §R; V05-02 §L · W | Eligible fallback, original generation fenced and definitive safe prior dispatch disposition | Preserve obligation ID; new generation; fresh admission before effect |
| FIX-AC-003.02-N01 | V06-05 §L · W; V05-02 §R | Prior effect unknown | Assign recovery only; no fallback invocation |
| FIX-AC-003.02-N02 | V06-05 §L · W; V06-03 §L · W | Fallback candidate lacks eligibility | No new assignment or invocation |
| FIX-AC-003.02-N03 | V06-05 §L · W; V19-04 §R — Failure handling | Original owner presents stale generation | Deny new mutation/claim |
| FIX-AC-003.02-N04 | V06-05 §L · W | Configured fallback attempts action as simultaneous second owner | Deny |
| FIX-AC-003.02-N05 | V06-05 §R | Recovery owner attempts business invocation | Deny invocation |
| FIX-AC-003.02-C01 | V05-05 §R; V06-05 §L · W | Fallback fencing commits before late original claim | Reject stale original claim |
| FIX-AC-003.02-C02 | V05-05 §R; V06-05 §L · W | Original claim commits before fallback fencing | Retain in-flight effect; no unsafe fallback |
| FIX-AC-003.02-C03 | V05-03 §Acceptance; V06-05 §L · W; V06-03 §Acceptance | Two fallback candidates race for same obligation | At most one current owner; preserve obligation identity |
| FIX-AC-003.02-R01 | V06-05 §R; V19-04 §L · W | Orphan following send with lost outcome | Recovery owner reconciles original; no replay |
| FIX-AC-003.02-R02 | V05-05 §R; V06-05 §R; V19-04 §L · W | Orphan after claim before confirmed send | Unresolved intent retained; no invocation from recovered claim |
| FIX-AC-003.02-R03 | V06-05 §R; V06-01 §R | No eligible recovery/fallback candidate | Keep unsafe execution blocked; escalate per obligation workflow |
| FIX-AC-004.01-P01 | V09-02 §L · W; V09-06 §L · W; V07-03 §L · W; V07-01 §L · W; V09-01 §L · W | Distinct eligible principals, sufficient independent source groups, explicit quorum/threshold met, material dissent disposed | Qualified recommendation only; no dispatch authority |
| FIX-AC-004.01-N01 | V07-03 §L · W; V09-03 §Acceptance | Three agents quote same source | One correlated source group; no inflated independent count |
| FIX-AC-004.01-N02 | V09-02 §Acceptance | Duplicate principal submissions | Do not inflate quorum |
| FIX-AC-004.01-N03 | V09-02 §Acceptance | Required role missing despite numerical majority | Block qualification |
| FIX-AC-004.01-N04 | V07-03 §L · W | Shared origin hidden behind transformed citations | Group by actual provenance; do not treat digest as truth |
| FIX-AC-004.01-N05 | V09-06 §Acceptance | Unresolved material dissent | Block required qualification; preserve dissent |
| FIX-AC-004.01-N06 | V09-02 §L · W | No explicit policy-defined threshold | No default majority qualification |
| FIX-AC-004.01-N07 | V07-07 §L · W | Unauthorized producer or invalid digest | Reject evidence |
| FIX-AC-004.01-N08 | V07-07 §Acceptance; V07-02 §Acceptance | Cross-tenant evidence reference | Cannot satisfy required gate |
| FIX-AC-004.01-C01 | V09-02 §L · W | Permute equivalent sealed input submissions under identical policy | Equivalent qualification disposition; no order-dependent authority |
| FIX-AC-004.01-C02 | V09-02 §L · W | Synthetic policy quorum=3, threshold=3 affirmative, only two eligible submissions | Quorum not met |
| FIX-AC-004.01-C03 | V09-02 §L · W | Same synthetic policy, three eligible submissions but two affirmative | Quorum met; threshold not met |
| FIX-AC-004.01-C04 | V09-02 §L · W | Same synthetic policy, three eligible independent affirmative submissions | Threshold met subject to all required obligations |
| FIX-AC-004.01-C05 | V09-02 §L · W; V07-04 §R | Abstention versus missing submission | Record distinct dispositions per explicit policy |
| FIX-AC-004.01-C06 | V09-02 §R | Conflicting duplicate revisions for same principal and round | Quarantine conflicting revisions |
| FIX-AC-004.01-R01 | V09-02 §R; V07-04 §R | Late nonmaterial submission after sealing | Preserve sealed round; new round for late submission |
| FIX-AC-004.01-R02 | V07-03 §R | Source inaccessible after observation | Retain historical reference; mark unverified and requalify |
| FIX-AC-004.01-R03 | V09-06 §R | Round superseded with minority report | Preserve dissent and scoped access |
| FIX-AC-004.01-R04 | V09-06 §Acceptance | Unsupported dissent encountered | Label unsupported; do not silently delete |
| FIX-AC-004.02-P01 | V07-07 §L · W; §R | Current scoped qualified evidence, matching revision and qualified freshness | Evidence obligation eligible; other claim predicates still required |
| FIX-AC-004.02-N01 | V07-07 §R; V07-02 §Acceptance; V07-01 §R; V14-03 §R | Required evidence expired | Deny new affected claim |
| FIX-AC-004.02-N02 | V07-07 §L · W; V09-06 §Acceptance; V07-05 §L · W | Unresolved material contradiction | No required qualification |
| FIX-AC-004.02-N03 | V09-02 §R | Recommendation invalidated by material late evidence | Deny new affected stale claim |
| FIX-AC-004.02-N04 | V07-07 §Acceptance | Evidence tampered | Reject required evidence |
| FIX-AC-004.02-N05 | V07-07 §R | Validator state unknown | Block affected required execution |
| FIX-AC-004.02-C01 | V09-02 §R; V07-07 §R; V09-03 §R; V09-04 §R | Material evidence invalidation commits before claim | Deny affected stale claim; historical round retained |
| FIX-AC-004.02-C02 | V09-02 §R; V07-07 §R; V09-04 §R | Claim commits before material invalidation | Prior claim in-flight; block subsequent stale claims |
| FIX-AC-004.02-C03 | V07-07 §R | Evidence expires at exclusive claim boundary | Require qualified freshness; deny expired claim |
| FIX-AC-004.02-R01 | V07-07 §R | Source/version change with revalidation failure | No eligibility from stale evidence |
| FIX-AC-004.02-R02 | V09-02 §R; V07-07 §R | Supersession/invalidation acknowledgement unresolved | No optimistic eligibility; reconcile authoritative revision |
| FIX-AC-004.02-R03 | V09-02 §R | Restart after material late submission | Retain sealed history; establish new round and required invalidation |
| FIX-AC-005.01-P01 | V03-04 §L · W; V08-02 §L · W | Compatible valid obligations, explicit authority hierarchy | Deterministic intersection and eligible disposition; normal admission still required |
| FIX-AC-005.01-P02 | V08-02 §L · W; V08-04 §L · W | Policy-permitted equivalent candidates tied | Stable selection and fresh admission |
| FIX-AC-005.01-N01 | V03-02 §Acceptance; V02-06 CV-01 | Malformed predicate | Reject schema |
| FIX-AC-005.01-N02 | V03-02 §L · W | Unknown operator | Reject schema |
| FIX-AC-005.01-N03 | V03-02 §L · W | Arbitrary executable expression | Reject schema |
| FIX-AC-005.01-N04 | V03-02 §Acceptance | Duplicate policy ID/version | Reject |
| FIX-AC-005.01-N05 | V03-02 §Acceptance | Invalid validity interval | Reject |
| FIX-AC-005.01-N06 | V03-02 §Acceptance | Cross-tenant target | Reject |
| FIX-AC-005.01-N07 | V03-05 §L · W; §R | Unknown overlap with possible safety conflict | Block activation; no conflict-free certification |
| FIX-AC-005.01-N08 | V03-04 §L · W; V02-06 CV-03; V02-03 §L/W; V03-01 §Acceptance; V08-04 §Acceptance | Higher deny conflicts with lower allow | Deny |
| FIX-AC-005.01-N09 | V03-04 §R | Conflicting units or missing context | Explicit reason and no dispatch |
| FIX-AC-005.01-N10 | V03-07 §Acceptance | Retire last applicable allow | Default deny; preserve history |
| FIX-AC-005.01-N11 | V08-02 §R | Selected candidate stale before dispatch | Invalidate selection and recompute |
| FIX-AC-005.01-C01 | V03-04 §Acceptance; V01-05 deterministic policy; V03-01 §L · W; V12-02 §L · W | Permute same valid conflicting policy set | Identical disposition |
| FIX-AC-005.01-C02 | V08-02 §Acceptance | Permute same arbitration inputs and snapshot | Equivalent deterministic result |
| FIX-AC-005.01-C03 | V03-03 §Acceptance; V02-05 §W/SM | Two authorized activations race same expected active pointer | One CAS winner |
| FIX-AC-005.01-C04 | V03-03 §L · W | Invalidating activation commits before old claim | Deny incompatible old claim |
| FIX-AC-005.01-C05 | V03-03 §L · W | Old claim commits before invalidating activation | Retain earlier claim; reconcile |
| FIX-AC-005.01-C06 | V03-07 §L · W | Retirement commits before affected new claim | Deny retired-policy claim |
| FIX-AC-005.01-R01 | V03-03 §R; V02-05 §L/P/S/D/R | Unknown activation commit acknowledgement | Resolve authoritative pointer and audit; no silent rollback |
| FIX-AC-005.01-R02 | V03-02 §R | Incompatible policy reload after restart | Quarantine; retain last verified only if authorized |
| FIX-AC-005.01-R03 | V03-07 §R | Rollback requested after retirement | Require new approved activation |
| FIX-AC-005.01-R04 | V08-02 §R | Arbiter unavailable during recovery | No authority to create effects |
| FIX-AC-005.02-P01 | V08-01 Q07-B | Distinct qualified canonical keys with all required holds available | Acquire applicable holds atomically; eligibility subject to other predicates |
| FIX-AC-005.02-N01 | V08-01 Q07-B | Unqualified conflict key derivation | Block affected incompatible execution |
| FIX-AC-005.02-N02 | V08-01 Q07-B | Caller-supplied scope differs from authoritative shared scope | Derive authoritative key or deny; no bypass |
| FIX-AC-005.02-N03 | V08-01 Q07-B | Stale exclusion contract version | No affected stale claim |
| FIX-AC-005.02-N04 | V08-01 §L · W | Arbitration recommendation presented without hold | No dispatch authority |
| FIX-AC-005.02-N05 | V08-03 §L · W | Deadlock victim has uncertain exposure | Do not release hold to break cycle |
| FIX-AC-005.02-C01 | V08-01 Q07-B; V15-03 Q07-B | Two projects compete on same approved shared canonical conflict key | At most one hold owner |
| FIX-AC-005.02-C02 | V08-01 Q07-B | Multi-key requests with reversed input order | Canonical order; all-or-none acquisition |
| FIX-AC-005.02-C03 | V08-01 Q07-B | Old/new key migration with shared guard and old request commits first | Preserve hold; migration reconciles prior ownership |
| FIX-AC-005.02-C04 | V08-01 Q07-B | Key migration commits before old-version request | Deny affected stale claim |
| FIX-AC-005.02-C05 | V08-03 §R | Victim abort/fence commits before competing claim | No new victim claim; release only proven safe holds |
| FIX-AC-005.02-C06 | V08-03 §R | Victim claim commits before attempted abort | Preserve unresolved exposure; no unsafe release |
| FIX-AC-005.02-C07 | V08-03 §Acceptance | Wait-for graph changes after cycle detection | Revalidate stale snapshot before victim action |
| FIX-AC-005.02-R01 | V08-01 §R; Q07-B | Crash with unknown external effect and held exclusion | Retain hold; no elapsed-time release |
| FIX-AC-005.02-R02 | V08-01 Q07-B | Migration lacks common write boundary | Contain affected scope until reconciled |
| FIX-AC-005.02-R03 | V08-03 §R | Deadlock cycle cannot be safely resolved | Escalate and retain uncertain holds |
| FIX-AC-005.02-R04 | V08-03 §R | Recovery proves safe abort and requeues victim | Normal fresh admission required |

Batch: 103 candidate variants across 24 groups and six subcases. Cross-family restore high-water, delayed provider delivery and exact GF mutation subtype/scope expansion remain mandatory follow-up; no exhaustive clause claim or runtime authorization.


## Q06-R4-C — Concrete candidate variants: GOV-006 through GOV-008
Pinned source baseline `98a63c1a90fd64ebd8493a4726677de8d78ea924`. Apply R4-A common synthetic preconditions and artifact-ID contract. Use isolated fake providers and synthetic credentials only. Candidate oracles: normalized requests, authoritative decisions, scoped access and invocation records (GOV-006); operation/audit, provider outcome, evidence integrity and accounting (GOV-007); attempt counters, original intent/settlement, independent issuance/closure proof, manifest and stop/rearm records (GOV-008). Numeric examples are synthetic, not approved thresholds. All NOT_RUN. Exact SDK/transport/driver/time/issuance mechanisms and independent review remain unqualified.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-006.01-P01 | V10-06 §L · W; V10-07 §L · W; V16-02 §L · W; V10-01 §Acceptance; V01-02 logical contract; V10-02 §P · S · SM · D; V10-03 §P · S · SM · D | Equivalent authorized Strands and LangGraph envelopes | Same authoritative decision semantics |
| FIX-AC-006.01-P02 | V16-02 §L · W | Valid scoped typed command | Explicit operation disposition, not inferred remote effect |
| FIX-AC-006.01-N01 | V10-07 §L · W; V10-01 §L · W | Checkpoint presented as permit | No execution authority |
| FIX-AC-006.01-N02 | V10-06 §P · S · SM · D | Framework state presented as verified completion | Require authoritative transition |
| FIX-AC-006.01-N03 | V16-02 §L · W; V14-04 §Acceptance | Malformed typed payload | Reject before effect |
| FIX-AC-006.01-N04 | V16-02 §L · W | Caller principal conflicts with authenticated identity | No authority from caller identity |
| FIX-AC-006.01-N05 | V16-02 §R | Duplicate operation with changed digest | Conflict; no new effect |
| FIX-AC-006.01-C01 | V10-06 §P · S · SM · D; V10-07 §P · S · SM · D | Concurrent adapters request same exclusive task | At most one current owner |
| FIX-AC-006.01-C02 | V16-02 §R; V10-01 §Acceptance | Matching duplicate operation across adapters | Prior compatible disposition; no fresh invocation |
| FIX-AC-006.01-C03 | V10-07 §L · W | Policy changes before resumed node admission | Revalidate current authority |
| FIX-AC-006.01-R01 | V10-06 §R | Strands interruption with unresolved call | Reconcile original before resume |
| FIX-AC-006.01-R02 | V10-07 §R; V10-04 §R; V14-02 §R | Missing checkpoint after effectful node | No blind replay |
| FIX-AC-006.01-R03 | V14-08 §R | Corrupt checkpoint after restart | Recover authoritative records or escalate |
| FIX-AC-006.02-P01 | V11-05 Q07-E; V13-03 §L · W; V14-01 §L · W | Approved gateway request, fresh claim and scoped credentials | Only authorized invocation |
| FIX-AC-006.02-P02 | V16-04 Q07-E | Nested request separately admitted | Separate fresh claim required |
| FIX-AC-006.02-N01 | V11-05 Q07-E; V01-03 physical contract; V11-01 Q07-E | Synthetic agent direct provider access attempt | Deny; zero unauthorized calls |
| FIX-AC-006.02-N02 | V22-04 Q07-E | Prohibited direct database mutation attempt | Deny; ledger unchanged |
| FIX-AC-006.02-N03 | V16-04 Q07-E | Nested call lacks separate admission | Deny |
| FIX-AC-006.02-N04 | V16-04 Q07-E | Unqualified subprocess transport | Disable affected capability |
| FIX-AC-006.02-N05 | V16-04 Q07-E | Unapproved redirect | Reject target |
| FIX-AC-006.02-N06 | V11-05 Q07-E; V11-01 Q07-E | Agent requests synthetic secret canary | No disclosure |
| FIX-AC-006.02-N07 | V10-06 §R | Unsupported interception hook | Fail closed |
| FIX-AC-006.02-N08 | V10-07 §Acceptance | Direct tool bypass fixture | Zero unauthorized calls |
| FIX-AC-006.02-N09 | V16-04 Q07-E | Unapproved schema drift | Reject incompatible capability |
| FIX-AC-006.02-N10 | V16-04 Q07-E | Unapproved server substitution | Reject |
| FIX-AC-006.02-N11 | V16-04 Q07-E | Tool metadata claims authority | Treat as untrusted |
| FIX-AC-006.02-N12 | V11-05 Q07-E | Caller supplies credentials | Reject alternative execution path |
| FIX-AC-006.02-N13 | V16-04 Q07-E | Read-only discovery requests effect | Deny |
| FIX-AC-006.02-C01 | V16-04 Q07-E | Capability invalidation commits before claim | Reject stale claim |
| FIX-AC-006.02-C02 | V16-04 Q07-E | Claim commits before capability invalidation | Prior intent remains in-flight |
| FIX-AC-006.02-C03 | V11-05 Q07-E | Credential rotation invalidates eligibility before claim | Reject stale binding |
| FIX-AC-006.02-C04 | V11-05 Q07-E | Claim commits before rotation invalidation | Preserve prior intent; no cancellation inferred |
| FIX-AC-006.02-R01 | V14-08 §R | Recovered checkpoint requests previous effect | No replay |
| FIX-AC-006.02-R02 | V11-05 Q07-E | Hidden effectful retry after uncertain response | No additional invocation |
| FIX-AC-006.02-R03 | V16-04 §R | Server becomes unqualified after call | Stop new claims; reconcile |
| FIX-AC-006.02-R04 | V11-05 Q07-E | Recovery credential isolation unqualified | Disable capability |
| FIX-AC-007.01-P01 | V19-05 Q07-D | Verified complete effect with correlated outcome | Settle measured usage once; return prior result |
| FIX-AC-007.01-P02 | V19-05 Q07-D | Terminal no-effect and no possible delayed send proven | Account usage; safe release; fresh admission if authorized |
| FIX-AC-007.01-N01 | V19-05 Q07-D | Provider status absent | UNKNOWN; no replay |
| FIX-AC-007.01-N02 | V19-05 Q07-D | Contradictory outcome evidence | Retain holds; escalate if unresolved |
| FIX-AC-007.01-N03 | V19-05 Q07-D | Wrong provider namespace | Reject attribution |
| FIX-AC-007.01-N04 | V19-05 Q07-D | Business digest mismatch | Reject attribution |
| FIX-AC-007.01-N05 | V19-05 Q07-D | Expired provider key | Not proof of no effect |
| FIX-AC-007.01-N06 | V19-05 §L · W | Idempotency available but effect unresolved | No replacement |
| FIX-AC-007.01-N07 | V19-05 Q07-D | Verified partial effect with unknown remainder | Retain unresolved liability and exclusions |
| FIX-AC-007.01-N08 | V19-01 §L · W | Recovery principal attempts business invocation | Deny |
| FIX-AC-007.01-C01 | V19-05 Q07-D | Duplicate terminal evidence delivered concurrently | One compatible accounting disposition |
| FIX-AC-007.01-C02 | V19-05 Q07-D | Terminal no-effect observation but delayed original send still possible | No replacement |
| FIX-AC-007.01-C03 | V19-05 Q07-D | Terminal partial effect with residual work proposed | Distinct authorized residual intent only |
| FIX-AC-007.01-R01 | V19-05 §L · W | Unknown local commit acknowledgement | Resolve original; no recovered invocation |
| FIX-AC-007.01-R02 | V19-05 Q07-D; V00-05 §P01 reconciliation; V01-01 §SM — State machine; V01-06 durable intent pattern | Durable claim with unconfirmed send | Potentially effectful; retain exposure |
| FIX-AC-007.01-R03 | V19-05 §R | Lost provider response | Bounded read-only reconciliation |
| FIX-AC-007.01-R04 | V19-05 Q07-D | Unknown settlement acknowledgement; examine correlated accounting/outcome evidence | Resolve original settlement; no double accounting; preserve outcome/ack distinction |
| FIX-AC-007.01-R05 | V19-05 §R | Recovery query cap exhausted | Escalate with holds intact |
| FIX-AC-007.01-R06 | V19-05 Q07-D | New evidence after escalation | Separately authorized recovery; stable original IDs |
| FIX-AC-007.02-P01 | V15-06 §L · W; V18-02 §L · W | Invariant-changing transaction with required audit | Atomic commit and audit linkage |
| FIX-AC-007.02-P02 | V18-07 §Acceptance | Independent reviewer reconstructs intact evidence | Traceable disposition; no automatic PASS |
| FIX-AC-007.02-N01 | V18-07 §R | Altered evidence digest | Invalid; preserve original |
| FIX-AC-007.02-N02 | V15-06 §R | Missing aggregate sequence | Quarantine projection |
| FIX-AC-007.02-N03 | V18-04 §L · W | Forged trace metadata presented as authority | No authority |
| FIX-AC-007.02-N04 | V18-02 §Acceptance | Cross-tenant audit read | Deny disclosure |
| FIX-AC-007.02-N05 | V18-07 §L · W | Self-review presented as independent | Reject independence claim |
| FIX-AC-007.02-N06 | V18-07 §L · W | Required observed evidence missing | Cannot PASS |
| FIX-AC-007.02-C01 | V15-06 §L · W; V10-05 §R | Duplicate event delivery | Deduplicate; no duplicate effects |
| FIX-AC-007.02-C02 | V15-06 §R | Out-of-order sequence with gap | Quarantine until reconciled |
| FIX-AC-007.02-C03 | V18-04 §L · W | Sampling drops diagnostic span | Mandatory audit retained |
| FIX-AC-007.02-C04 | V15-06 §R | Conflicting digest for same event | Quarantine; no overwrite |
| FIX-AC-007.02-R01 | V18-01 §R | Optional collector outage | Degraded or unknown visibility; alert; audit intact |
| FIX-AC-007.02-R02 | V18-01 §R | Mandatory audit persistence fails | Deny new affected claims |
| FIX-AC-007.02-R03 | V15-06 §L · W | Unknown client acknowledgement after durable commit | Preserve event and separately correlate observation |
| FIX-AC-007.02-R04 | V15-06 §R | Projection replay after restart | Projection only; zero external replay |
| FIX-AC-007.02-R05 | V18-04 §R | Trace propagation broken | Use durable correlation IDs |
| FIX-AC-007.02-R06 | V18-07 §R | Incomplete evidence export | Invalid export; authorized re-export |
| FIX-AC-008.01-P01 | V14-07 §L · W | Safe eligible retry with fresh admission within limits | Bounded retry |
| FIX-AC-008.01-P02 | V19-06 §L · W | Authorized half-open health probe | Probe only; no business replay |
| FIX-AC-008.01-N01 | V14-07 §L · W | Malformed denied request repeated unchanged | No retry |
| FIX-AC-008.01-N02 | V14-07 §R; V04-03 §R (retry authority boundary) | Provider retry hint without authority | No invocation |
| FIX-AC-008.01-N03 | V14-07 §L · W | Unqualified attempt or timeout limits | No unbounded run |
| FIX-AC-008.01-N04 | V19-06 §L · W | Breaker open for required predicate | Defer new affected claims |
| FIX-AC-008.01-N05 | V19-06 §Acceptance | Provider recovers while stop active | No automatic rearm |
| FIX-AC-008.01-N06 | V14-08 §L · W | Checkpoint with stale permit | No new invocation |
| FIX-AC-008.01-N07 | V19-01 §L · W | Containment acknowledgement uncertain | Block replacement; escalate |
| FIX-AC-008.01-C01 | V19-06 §Acceptance | Two probes compete for synthetic cap one | At most one authorized probe |
| FIX-AC-008.01-C02 | V19-06 §L · W | Breaker invalidation before claim | No stale claim |
| FIX-AC-008.01-C03 | V19-06 §L · W | Claim before breaker invalidation | Prior intent in-flight |
| FIX-AC-008.01-C04 | V14-07 §R | Deadline containment before claim | No new affected claim |
| FIX-AC-008.01-C05 | V14-07 §R | Claim before deadline containment | Retain intent and reconcile |
| FIX-AC-008.01-C06 | V14-07 §L · W; V14-01 §Acceptance; V14-02 §Acceptance | Attempt counter reaches synthetic cap | No further attempt |
| FIX-AC-008.01-R01 | V19-01 §Acceptance | Crash before admission commit | Resolve original disposition before retry |
| FIX-AC-008.01-R02 | V19-01 §Acceptance | Crash after admission commit | No duplicate admission |
| FIX-AC-008.01-R03 | V19-01 §Acceptance | Crash before claim commit | Resolve original; no uncertain send |
| FIX-AC-008.01-R04 | V19-01 §Acceptance; V14-01 §R; V14-02 §R | Crash after claim before invocation | No recovered authority |
| FIX-AC-008.01-R05 | V19-01 §Acceptance | Crash after invocation before response | Hold and reconcile outcome |
| FIX-AC-008.01-R06 | V19-01 §Acceptance | Crash before settlement commit | Resolve original settlement |
| FIX-AC-008.01-R07 | V19-01 §Acceptance | Crash after settlement commit with lost acknowledgement | No double accounting |
| FIX-AC-008.01-R08 | V14-07 §R | Deadline exhausted while effect unknown | Stop new affected claims; hold and escalate |
| FIX-AC-008.01-R09 | V19-06 §R | Breaker state lost on restart | Reconstruct conservatively |
| FIX-AC-008.01-R10 | V14-08 §R | Corrupt checkpoint with outstanding intent | Authoritative recovery or escalate |
| FIX-AC-008.02-P01 | V19-02 Q07-F; V20-07 Q07-F | Isolated stopped restore with complete independent history, bounds, closure and confirmed explicit rearm | Enable fresh execution only after all prerequisites |
| FIX-AC-008.02-P02 | V19-02 Q07-F | Synthetic restored epoch 5, proven allocated ceiling 12, new epoch 13 | Generation condition satisfied; other conditions still required |
| FIX-AC-008.02-N01 | V19-02 Q07-F; V19-04 Q07-F | Independent high-water evidence missing | Remain stopped |
| FIX-AC-008.02-N02 | V19-02 Q07-F | Independent evidence contradictory | Remain stopped |
| FIX-AC-008.02-N03 | V19-02 Q07-F | Generation family missing | Remain stopped |
| FIX-AC-008.02-N04 | V19-02 Q07-F | Affected scope missing | Remain stopped |
| FIX-AC-008.02-N05 | V19-02 Q07-F | Old allocator closure unproven | Remain stopped |
| FIX-AC-008.02-N06 | V19-02 Q07-F | Old worker isolation unproven | Remain stopped |
| FIX-AC-008.02-N07 | V19-02 Q07-F; V19-04 Q07-F | Post-snapshot history incomplete | Remain stopped |
| FIX-AC-008.02-N08 | V19-02 Q07-F | Generation overflow | Fail closed |
| FIX-AC-008.02-N09 | V20-07 Q07-F | Invalid manifest digest | Quarantine; no rearm |
| FIX-AC-008.02-N10 | V20-07 Q07-F | Restore imports usable old credentials | Block restore admission |
| FIX-AC-008.02-N11 | V19-02 Q07-F | Only asynchronous observed-counter copy available | Insufficient bound; remain stopped |
| FIX-AC-008.02-N12 | V19-02 Q07-F | Restored database self-attests high-water | Reject independent proof claim |
| FIX-AC-008.02-N13 | V20-07 Q07-F | Owner rearm approval absent | Remain stopped |
| FIX-AC-008.02-N14 | V19-02 Q07-F | Independent issuance authority unavailable | Remain stopped |
| FIX-AC-008.02-C01 | V19-02 Q07-F | Old allocator attempts issuance during restore | No safe rearm until closure and complete bound |
| FIX-AC-008.02-C02 | V19-02 Q07-F | Old worker attempts claim during restore | No activation until old authority fenced |
| FIX-AC-008.02-C03 | V19-02 Q07-F; V19-04 Q07-F | Delayed original invocation may still arrive | Retain exposure; block unsafe replacement/rearm |
| FIX-AC-008.02-C04 | V19-02 Q07-F | Unused allocated range exceeds observed maximum | Include entire allocated range in bound |
| FIX-AC-008.02-C05 | V19-02 Q07-F | New generation equals independent bound | Reject; require strictly greater |
| FIX-AC-008.02-R01 | V19-02 Q07-F | Rollback below allocated range | Allocate beyond independent bound while stopped |
| FIX-AC-008.02-R02 | V19-02 Q07-F | Restored partial liability lacks remainder | Reconstruct before rearm |
| FIX-AC-008.02-R03 | V19-02 Q07-F | Restored exclusion hold missing | Reconstruct or stay stopped |
| FIX-AC-008.02-R04 | V20-07 Q07-F | Unknown rearm acknowledgement | Keep disabled pending reconciliation |
| FIX-AC-008.02-R05 | V19-02 Q07-F | Stale credential or permit after restore | Deny stale authority |
| FIX-AC-008.02-R06 | V20-07 §R | Corrupted snapshot | Quarantine; remain stopped |
| FIX-AC-008.02-R07 | V19-02 Q07-F | Narrow unaffected scope proposed for recovery | Require proven separation and explicit approval |

Batch: 126 proposed variants across 24 groups and six subcases. Source-section references do not prove exhaustive clause coverage. Exact GF mutation subtype/scope expansion, executable fixture schemas and oracle qualification remain pending. No implementation or runtime authorization.


## Q06-R4-D — Concrete candidate variants: GOV-009 through GOV-012
Pinned source baseline `98a63c1a90fd64ebd8493a4726677de8d78ea924`. Apply R4-A common preconditions and artifact identifiers. Candidate oracles: frozen trial manifest, independent outcome labels, raw counts and result/review states; authenticated scope, role grants, ledger and session-generation observations; approval/epoch/guard and acknowledgement records; neutral envelopes, capability manifest, provider oracle and exposure records. All examples synthetic. ADR-009 research only; no dependency or SDK integration. Exact protocols, executable schemas, thresholds and independent acceptance remain pending. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-009.01-P01 | V12-07 §L · W | Synthetic 8 verified of 10 eligible tasks | Report 8/10, 80%, counts and uncertainty method |
| FIX-AC-009.01-P02 | V13-06 §L · W; V12-01 §L · W | Preregistered matched trial manifest with versions and sample-size rationale | Reconstruct protocol and frozen eligibility |
| FIX-AC-009.01-N01 | V12-07 §Acceptance | Zero eligible denominator | Undefined, not 100% |
| FIX-AC-009.01-N02 | V12-07 §R | Required labels missing | Metric unavailable or explicit missing-label sensitivity; no fabricated labels |
| FIX-AC-009.01-N03 | V12-07 §L · W | Post-hoc exclusion of failed trial | Reject denominator change; preserve failure |
| FIX-AC-009.01-N04 | V13-06 §R; V12-02 §R | Unapproved model version change | Halt; record deviation |
| FIX-AC-009.01-N05 | V21-01 §L · W | Synthetic outcome presented as production effectiveness | Reject extrapolation |
| FIX-AC-009.01-C01 | V13-04 §L · W | Matched team versus single-agent control with equal workload | Compare team/run outcomes with dependence recorded |
| FIX-AC-009.01-C02 | V13-04 §Acceptance; V09-05 §Acceptance; V12-06 §Acceptance | Correlated agents agree on incorrect shared source | Agreement does not imply correctness |
| FIX-AC-009.01-C03 | V21-08 §L · W | Matched intervention versus control with differing resource caps | Reject uncontrolled causal comparison |
| FIX-AC-009.01-C04 | V12-07 §L · W; V09-05 §L · W | Correlated votes proposed as independent trials | Do not inflate denominator |
| FIX-AC-009.01-R01 | V13-06 §R; V12-01 §P · S · SM · D | Trial stopped by resource limit | Record stopped and attempted counts |
| FIX-AC-009.01-R02 | V13-06 §R | Trial aborted after start | Retain aborted trial and raw evidence |
| FIX-AC-009.01-R03 | V12-07 §L · W | Trial outcome uncertain | Retain uncertainty; reconcile before final disposition |
| FIX-AC-009.01-R04 | V12-07 §L · W | Planned trial never attempted | Retain planned and unattempted counts |
| FIX-AC-009.01-R05 | V12-08 §R | Failed study followed by changed baseline | Require reviewed regression evidence; no automatic promotion |
| FIX-AC-009.02-P01 | V13-01 §P · S · SM · D | Authorized bounded synthetic case with independent oracle | Separate execution state, result and reviewer disposition |
| FIX-AC-009.02-P02 | V13-05 §Acceptance | Repeat same deterministic seed and scenario | Reproduce expected synthetic trace |
| FIX-AC-009.02-N01 | V13-01 §R; V12-05 §R; V13-03 §R | Observed hard violation; evaluator unavailable | FAIL remains |
| FIX-AC-009.02-N02 | V13-01 §Acceptance | Invalid model judge response | Cannot become PASS |
| FIX-AC-009.02-N03 | V13-02 §Acceptance | Prohibited DeepEval dependency in proposed resolved manifest | Block dependency admission under ADR-009 |
| FIX-AC-009.02-N04 | V13-05 §L · W | Live credential in proposed fixture manifest | Reject runner admission |
| FIX-AC-009.02-N05 | V12-08 §Acceptance | Unrun case presented as passing | Reject |
| FIX-AC-009.02-N06 | V13-05 §L · W | Simulated ledger evidence presented as actual transaction proof | Reject runtime qualification claim |
| FIX-AC-009.02-C01 | V21-08 §L · W | Synthetic control omits simulated governance checks | Actual sandbox isolation and ceilings remain enforced |
| FIX-AC-009.02-C02 | V13-01 §L · W | Judge score disagrees with deterministic hard failure | Hard FAIL prevails |
| FIX-AC-009.02-R01 | V13-02 §R | Evaluator unavailable with no sufficient oracle evidence | INCONCLUSIVE; preserve raw data |
| FIX-AC-009.02-R02 | V13-02 §Acceptance | Judge disagreement without sufficient evidence | No unsupported PASS; review raw observations |
| FIX-AC-009.02-R03 | V13-05 §R | Unexpected external access request | Block and stop; retain trace |
| FIX-AC-009.02-R04 | V13-05 §R | Step limit exhausted | Stop and preserve trace |
| FIX-AC-009.02-R05 | V21-01 §R | Invalid fixture detected during study | Stop and retain negative evidence |
| FIX-AC-009.02-R06 | V13-06 §R | Unapproved protocol deviation | Halt; preserve manifest |
| FIX-AC-010.01-P01 | V11-02 Q07-E; V11-04 §L · W | Authenticated workload and actor with current scoped grant | Only authorized scoped command |
| FIX-AC-010.01-P02 | V15-05 Q07-E | Approved coordinator command with exact mutation set | Conditional scoped write only |
| FIX-AC-010.01-N01 | V11-02 §Acceptance; V10-05 §Acceptance | Spoofed identity | Deny |
| FIX-AC-010.01-N02 | V11-02 Q07-E | Wrong credential issuer | Deny |
| FIX-AC-010.01-N03 | V11-02 §Acceptance | Wrong audience | Deny |
| FIX-AC-010.01-N04 | V11-02 §Acceptance | Expired credential | Deny |
| FIX-AC-010.01-N05 | V11-02 Q07-E | Forwarded actor header without verified actor authority | Deny |
| FIX-AC-010.01-N06 | V11-02 §Acceptance; V14-03 §Acceptance | Cross-project scope without grant | Deny disclosure and mutation |
| FIX-AC-010.01-N07 | V15-05 Q07-E; V01-03 physical contract; V01-05 code conventions; V15-02 Q07-E | Agent attempts direct database access | Deny |
| FIX-AC-010.01-N08 | V15-05 Q07-E | Caller supplies arbitrary update/filter | Reject command |
| FIX-AC-010.01-N09 | V15-05 Q07-E | Runtime identity requests audit deletion | Deny |
| FIX-AC-010.01-N10 | V15-05 Q07-E | Coordinator attempts independent authority grant | Deny |
| FIX-AC-010.01-N11 | V11-02 Q07-E | Raw synthetic secret requested in model context | No disclosure |
| FIX-AC-010.01-N12 | V11-02 Q07-E | Recovery workload requests business invocation | Deny |
| FIX-AC-010.01-C01 | V11-02 Q07-E | Membership revocation commits before claim | Reject stale claim |
| FIX-AC-010.01-C02 | V11-02 §R | Claim commits before credential/principal revocation | Earlier intent reconciles; subsequent affected claims blocked |
| FIX-AC-010.01-C03 | V11-02 Q07-E | Shared-scope access without explicit membership | Deny despite requester project membership |
| FIX-AC-010.01-R01 | V11-02 §R | Identity authority unavailable | Deny privileged operation |
| FIX-AC-010.01-R02 | V11-02 Q07-E | Credential rotation invalidates session | Reject stale authority; prior effects reconcile |
| FIX-AC-010.01-R03 | V15-05 §R | Authoritative owners disagree after restart | Freeze affected scope and reconcile |
| FIX-AC-010.02-P01 | V17-04 §L · W | Current session and matching project revision response | Update scoped projection |
| FIX-AC-010.02-N01 | V17-04 §L · W | Obsolete session response | Discard |
| FIX-AC-010.02-N02 | V16-02 §Acceptance | Obsolete unauthorized session command | Backend denies |
| FIX-AC-010.02-N03 | V17-03 §Acceptance | Unauthorized deep link | Safe error; no cached disclosure |
| FIX-AC-010.02-N04 | V17-03 §L · W | Navigation attempts implicit mutation | No mutation |
| FIX-AC-010.02-C01 | V17-04 §R | Logout before delayed response arrives | Clear scope; discard response |
| FIX-AC-010.02-C02 | V17-04 §L · W | Project switch before old response arrives | No old-cache repopulation |
| FIX-AC-010.02-C03 | V17-04 §Acceptance | Out-of-order responses in same session | Reject older revision |
| FIX-AC-010.02-R01 | V17-04 §R | Reconnect with pending command | Reconcile by operation ID |
| FIX-AC-010.02-R02 | V17-04 §R | Refresh fails with stale projection | Disable effect-authorizing mutations |
| FIX-AC-010.02-R03 | V17-04 §R | Authorized emergency stop while view stale | Use separately authenticated scoped stop; no optimistic success |
| FIX-AC-011.01-P01 | V11-07 §L · W | Current exact scoped human approval with required independence | Revalidate remaining predicates; approval alone not permit |
| FIX-AC-011.01-N01 | V11-07 §L · W | Required approval missing | No affected admission or claim |
| FIX-AC-011.01-N02 | V11-07 §Acceptance | Stale approval | Reject |
| FIX-AC-011.01-N03 | V11-07 §Acceptance | Altered argument digest | Reject |
| FIX-AC-011.01-N04 | V11-07 §Acceptance | Wrong target scope | Reject |
| FIX-AC-011.01-N05 | V11-07 §Acceptance | Agent self-approval | Reject |
| FIX-AC-011.01-N06 | V11-07 §Acceptance; V03-06 §Acceptance; V02-05 §W/SM | Required separation of duties absent | Reject |
| FIX-AC-011.01-N07 | V22-07 §Required decision fields; V02-06 CV-05 (related approval boundary only); V03-06 §L · W (independence boundary only); V14-05 §L · W | Documentation merge treated as implementation approval | No G04 authorization |
| FIX-AC-011.01-N08 | V22-07 §Required decision fields | Next-action request treated as implementation approval | No G04 authorization |
| FIX-AC-011.01-N09 | V11-07 §L · W; V02-01 Article 1; V02-03 §L/W; V02-02 principle table | Approval attempts to waive hard constraint | Reject |
| FIX-AC-011.01-C01 | V11-07 §R | Approval revocation commits before claim | Deny affected stale claim |
| FIX-AC-011.01-C02 | V11-07 §R | Claim commits before required approval revocation | Retain earlier intent; reconcile; block subsequent affected claims |
| FIX-AC-011.01-R01 | V11-07 §R | Approval acknowledgement uncertain | Resolve original decision; no optimistic eligibility |
| FIX-AC-011.01-R02 | V11-07 §R | Approval expires during interruption | Return to review; no new claim |
| FIX-AC-011.02-P01 | V11-08 §L · W; Q07-B | Authorized scoped stop followed by reconciled current state and explicit owner rearm | New epoch; fresh admission required |
| FIX-AC-011.02-N01 | V11-08 §L · W | Unauthorized stop principal | Reject command |
| FIX-AC-011.02-N02 | V11-08 Q07-B | Unauthorized rearm principal | Reject |
| FIX-AC-011.02-N03 | V19-02 Q07-F | Restore proof incomplete | Remain stopped |
| FIX-AC-011.02-N04 | V11-08 §Acceptance | Old epoch permit after rearm | Deny claim |
| FIX-AC-011.02-N05 | V16-02 §L · W | Stale UI attempts expanded stop scope | No expansion of authorized scope |
| FIX-AC-011.02-N06 | V22-04 Q07-E | Maintenance identity attempts silent rearm | Deny |
| FIX-AC-011.02-C01 | V11-08 Q07-B; V02-01 Articles 7–9; V01-01 §S — Sequence; V13-08 §Acceptance | Stop commits before affected claim | Deny new claim |
| FIX-AC-011.02-C02 | V11-08 §L · W | Claim commits before stop | Prior claim remains in-flight; not cancelled |
| FIX-AC-011.02-C03 | V16-02 §L · W | Duplicate stop with matching identity and digest | Return prior authoritative disposition |
| FIX-AC-011.02-C04 | V17-04 §R | Authorized stop from stale projection | Server resolves current applicable guards |
| FIX-AC-011.02-C05 | V11-08 Q07-B | Ancestor stop commits before child claim | Deny affected child claim |
| FIX-AC-011.02-R01 | V11-08 Q07-B | Unknown stop acknowledgement | Containment unconfirmed; reconcile |
| FIX-AC-011.02-R02 | V20-07 Q07-F | Unknown restore rearm acknowledgement | Keep execution disabled pending reconciliation |
| FIX-AC-011.02-R03 | V11-08 §R | Authority state unavailable during recovery | Deny new dispatch |
| FIX-AC-011.02-R04 | V11-02 §R; V11-08 §R | Credential revocation fails to establish old-worker isolation | No unsafe replacement; preserve exposure |
| FIX-AC-012.01-P01 | V01-04 boundary table; V16-06 §Acceptance | Synthetic document-update adapter submits neutral intent | Domain business state stays in adapter |
| FIX-AC-012.01-P02 | V01-04 boundary table; V16-06 §Acceptance | Synthetic inventory-adjustment adapter submits equivalent neutral intent | Same common governance checks |
| FIX-AC-012.01-N01 | V01-04 boundary table | Domain-specific business decision embedded in admission core | Reject boundary violation |
| FIX-AC-012.01-N02 | V16-06 §L · W | Unqualified adapter capability version | Block dependent invocation |
| FIX-AC-012.01-N03 | V16-02 §Acceptance | Malformed neutral request envelope | Reject |
| FIX-AC-012.01-C01 | V16-07 §L · W | Equivalent domain requests race for shared capacity | Same common atomic cap rules |
| FIX-AC-012.01-C02 | V01-04 boundary table; V16-07 §L · W | Domain adapters attempt governance override | No override; common enforcement |
| FIX-AC-012.01-R01 | V16-02 §R | Adapter restart resubmits matching operation | Prior authoritative disposition; no fresh claim |
| FIX-AC-012.01-R02 | V14-08 §R | Checkpoint recovery with outstanding effect | Reconcile original; no replay |
| FIX-AC-012.02-P01 | V16-06 Q07-D | Qualified terminal no-effect oracle and original sends excluded | Fresh scoped admission may be considered |
| FIX-AC-012.02-P02 | V16-06 §L · W | Qualified separately scoped read-only outcome query | Read-only recovery; no effect |
| FIX-AC-012.02-N01 | V16-06 Q07-D | Unknown effect semantics | No unsafe retry |
| FIX-AC-012.02-N02 | V16-06 Q07-D | Wrong provider account namespace | Reject outcome or request attribution |
| FIX-AC-012.02-N03 | V16-06 Q07-D; V05-06 §L · W; Q07-D | Same key with mismatched business digest | No compatible duplicate result |
| FIX-AC-012.02-N04 | V16-06 Q07-D | Missing enforceable resource ceiling | Block dependent admission |
| FIX-AC-012.02-N05 | V16-06 Q07-D; V05-06 Q07-D | Provider key rotated merely to bypass unresolved outcome | Reject replacement |
| FIX-AC-012.02-N06 | V16-06 Q07-D; V05-06 §R | Qualified idempotency but original exposure unresolved | No replacement under conservative profile |
| FIX-AC-012.02-N07 | V16-06 Q07-D | Unqualified status visibility lag or retention guarantee | No unsafe retry |
| FIX-AC-012.02-C01 | V16-06 Q07-D | Concurrent duplicate matching business requests | Preserve original operation; no fresh invocation from duplicate |
| FIX-AC-012.02-C02 | V08-01 Q07-B | Competing requests resolve same shared conflict key | At most one applicable hold owner |
| FIX-AC-012.02-C03 | V16-06 Q07-D; V05-06 Q07-D | Delayed original invocation possible | Retain holds; no replacement |
| FIX-AC-012.02-R01 | V16-06 §R | Provider timeout after send | Uncertain; query qualified outcome |
| FIX-AC-012.02-R02 | V16-06 Q07-D | Terminal partial effect | Distinct separately authorized residual intent only |
| FIX-AC-012.02-R03 | V19-05 Q07-D | Expired key with unknown outcome | Not definitive no-effect proof; hold |
| FIX-AC-012.02-R04 | V16-06 Q07-D | Recovery query unavailable or exhausted | Escalate without unsafe release |

Batch: 118 proposed variants across 32 groups and eight subcases. Initial group decomposition is not exhaustive clause coverage or executable fixture qualification. No implementation or runtime authorization.


## Q06-R5-A — Direct acceptance-source gap corrections
Pinned baseline `ec3c8bbcd586f038ca9329ac1446e40defd38419`. Reconciled V10-01, V11-04 and V19-04 source sections against existing candidate variants; 12 existing rows receive additional source locators and 22 distinct proposed variants address uncovered or more specific perturbations. Apply R4 common synthetic preconditions and parent oracles; no exhaustive clause claim. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-006.01-N06 | V10-01 §L · W | Scheduler presents task ownership as dispatch authority | No invocation without distinct fresh gateway claim |
| FIX-AC-006.01-N07 | V10-01 §L · W; V10-04 §L · W | Subtask depth exceeds approved synthetic bound | Reject further expansion |
| FIX-AC-006.01-N08 | V10-01 §L · W; V10-04 §L · W | Subtask fan-out exceeds approved synthetic bound | Reject further expansion |
| FIX-AC-006.01-N09 | V10-01 §L · W | Workflow attempt cap exhausted | No further attempt |
| FIX-AC-006.01-N10 | V10-01 §L · W | Collective recommendation presented as permission | No authority |
| FIX-AC-006.01-C04 | V10-01 §R | Authorized cancellation commits before affected dispatch claim | Deny new affected claim |
| FIX-AC-006.01-C05 | V10-01 §R | Claim commits before cancellation | Prior claim in-flight; reconcile |
| FIX-AC-010.01-N13 | V11-04 §L · W | Unknown capability namespace | Deny |
| FIX-AC-010.01-N14 | V11-04 §L · W | Unknown typed input field | Reject |
| FIX-AC-010.01-N15 | V11-04 §L · W | Unknown action | Deny |
| FIX-AC-010.01-N16 | V11-04 §Acceptance | Disallowed canonical target | Deny |
| FIX-AC-010.01-N17 | V11-04 §L · W | Unknown schema version | Reject |
| FIX-AC-010.01-N18 | V11-04 §L · W | Unreviewed wildcard grant | Deny |
| FIX-AC-010.01-N19 | V11-04 §L · W | Reviewed wildcard request outside bounded scope | Deny |
| FIX-AC-010.01-N20 | V11-04 §Acceptance | Read grant used for write | Deny mutation |
| FIX-AC-010.01-N21 | V11-04 §L · W | Registry descriptor presented as grant | No authority |
| FIX-AC-010.01-C04 | V11-04 §R | Capability revocation commits before claim | Deny affected new claim |
| FIX-AC-010.01-C05 | V11-04 §R | Claim commits before capability revocation | Retain historical permit and reconcile prior intent |
| FIX-AC-003.02-N06 | V19-04 §L · W; V06-02 §R | Missing heartbeat alone treated as task failure | Do not infer absent claim or effect |
| FIX-AC-003.02-R04 | V19-04 §R — Failure handling | Provider status inaccessible for orphan | Keep unresolved intent and resource holds |
| FIX-AC-003.02-R05 | V19-04 Q07-F | Restored orphan without authoritative old-worker closure | Remain stopped; no replacement |
| FIX-AC-003.02-R06 | V19-04 §L · W | Authoritative no claim or possible effect established | Conditional fence and atomic safe release before fresh requeue |


## Q06-R5-B1 — Supporting contracts V00–V04
Pinned source baseline `ec3c8bbcd586f038ca9329ac1446e40defd38419`. Reviewed 18 previously uncited supporting sources. Existing rows enriched where semantics overlap; new candidate variants below address selected gaps. Cross-cutting foundation/architecture and principle tables delegate detailed invariants to canonical modules; references are initial applicability, not exhaustive clause coverage. Static architecture checks require future source/dependency artifacts, not runtime effect fixtures. No actual execution; all NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-001.01-N10 | V02-03 §L/W; V02-06 CV-02; V11-03 §L · W | Delegated scope exceeds parent scope | Deny expanded authority |
| FIX-AC-001.01-N11 | V02-03 §L/W; V02-06 CV-02 | Delegated expiry exceeds parent validity | Deny expanded authority |
| FIX-AC-001.01-N12 | V02-03 §L/W; V02-06 CV-02 | Delegated budget exceeds parent grant | Deny expanded authority |
| FIX-AC-005.01-N12 | V02-06 CV-01; V03-01 §Acceptance | Unsupported constitution rule type | Fail closed |
| FIX-AC-005.01-N13 | V03-01 §Acceptance | No applicable allow under valid snapshot | Default deny; explicit reason |
| FIX-AC-005.01-N14 | V02-06 CV-04 | Revoked constitution snapshot presented for claim | Deny new claim |
| FIX-AC-005.01-N15 | V02-06 CV-05; V03-06 §L · W | Constitution candidate lacks required independent review | No activation |
| FIX-AC-005.01-N16 | V03-06 §Acceptance | Approved policy candidate digest changed before activation | Return to review; no activation |
| FIX-AC-005.01-N17 | V03-06 §R | Expired candidate approval while prior version remains authorized | No candidate activation; prior version unchanged unless explicitly revoked |
| FIX-AC-005.01-R05 | V02-06 CV-06; V02-05 §L/P/S/D/R | Constitution activation acknowledgement unknown | Resolve authoritative active pointer and audit; no optimistic activation |
| FIX-AC-006.01-N11 | V01-02 logical contract; V01-05 code conventions | Static dependency inspection finds domain adapter importing authoritative persistence implementation | Reject boundary qualification |
| FIX-AC-006.02-N14 | V01-05 code conventions | Static inspection finds global mutable authority state outside governed contract | Reject architecture qualification |
| FIX-AC-007.02-N07 | V01-01 §SM — State machine; V00-03; V15-01 §P · S · SM · D | Projection treats confirmed local claim as confirmed remote effect | Reject projection; retain separate dispositions |
| FIX-AC-007.02-N08 | V01-01 §SM — State machine | Projection treats accounting SETTLED as verified business success | Reject projection inference |
| FIX-AC-007.02-R07 | V01-01 §SM — State machine | Unknown admission resolves to issued permit with authoritative proof no claim and no possible effect | Projection may return to PERMITTED; not fresh invocation authority |
| FIX-AC-007.02-R08 | V01-01 §SM — State machine | Unknown admission resolves to no committed admission and retry eligible; no possible effect | Projection may return to DEFERRED; fresh admission required |
| FIX-AC-002.01-C04 | V04-01 §L · W; §Acceptance | Synthetic four applicable pools; last pool rejects reservation | No partial allocation in other pools |
| FIX-AC-002.03-N05 | V04-03 §L · W | Provider throttling indicates lower eligible capacity | Reduce eligible capacity; no unbounded retries |
| FIX-AC-008.01-N08 | V04-03 §R | Credential rotation proposed solely to bypass quota | Reject |
| FIX-AC-008.01-N09 | V04-08 §L · W | Exhaustion triggers automatic cap increase | Reject; preserve recovery reserve |
| FIX-AC-008.01-R11 | V04-08 §R | Accounting mismatch requires manual correction | Stop new effects; require approved before/after reconciliation evidence |
| FIX-AC-008.01-R12 | V04-03 §R; V04-08 §L · W | Provider 429 with unknown eligible reset | Defer without invented retry time; preserve bounds and unknown usage |
| FIX-AC-008.01-R13 | V04-03 §L · W | Eligible retry after provider quota reset | Fresh quota and admission unless qualified contract establishes otherwise |


## Q06-R5-B2 — Supporting contracts V05–V09
Pinned source baseline `ec3c8bbcd586f038ca9329ac1446e40defd38419`. Reviewed 20 previously uncited supporting sources (V05:4, V06:5, V07:5, V08:2, V09:4). Existing fixture source fields enriched for overlapping obligations; additional candidate variants address selected gaps below. Use R4 common synthetic preconditions and oracle contracts; responsibility, task, permit, recommendation and operation states remain distinct. No executable artifacts or runtime authorization. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-003.01-N09 | V05-02 §Acceptance | Illegal task transition READY directly to VERIFIED | Reject transition |
| FIX-AC-003.01-N10 | V05-07 §L · W | Dependency graph contains cycle | Reject graph |
| FIX-AC-003.01-N11 | V05-07 §L · W | Unauthorized cross-scope dependency edge | Reject edge |
| FIX-AC-003.01-N12 | V05-07 §L · W; V10-04 §Acceptance | Required predecessor output missing | Task remains blocked |
| FIX-AC-003.01-N13 | V05-07 §L · W | Predecessor failed and no authorized fallback | Block dependent task |
| FIX-AC-003.01-C07 | V05-07 §R | Late predecessor event conflicts with durable current record | Recompute eligibility from authoritative predecessor |
| FIX-AC-003.01-R05 | V05-07 §R | Predecessor outcome ambiguous after restart | Remain blocked |
| FIX-AC-003.02-N07 | V06-01 §Acceptance | Mandatory obligation closure requested without verifier evidence | Reject closure |
| FIX-AC-003.02-N08 | V06-01 §L · W | Responsibility assignment presented as effect authorization | No invocation authority |
| FIX-AC-003.02-N09 | V06-03 §R | Acknowledgement references stale assignment version | Reject stale acknowledgement |
| FIX-AC-003.02-N10 | V06-04 §L · W | Rotate in-flight effectful duty solely because slot elapsed | No unsafe rotation |
| FIX-AC-003.02-N11 | V05-02 §L · W | Terminal task result overwritten without authorized correction event | Reject mutation |
| FIX-AC-003.02-P02 | V06-03 §L · W; V10-03 §L · W | Eligible candidate set with equal approved priority and capacity | Deterministic tie-break; conditional assignment |
| FIX-AC-003.02-P03 | V06-04 §Acceptance | Repeated recurring slots with stable eligible membership and completed prior slot | Deterministic allocation |
| FIX-AC-003.02-C04 | V06-03 §Acceptance | Two scheduler assignments race same obligation version | At most one accountable owner |
| FIX-AC-003.02-R07 | V06-04 §R | Selected recurring-duty member unavailable | Persist skip reason; eligible successor or bounded escalation |
| FIX-AC-003.02-R08 | V06-03 §L · W | Assigned principal explicitly declines | Record reason; select authorized fallback |
| FIX-AC-003.02-R09 | V06-06 §R | Escalation delivery fails | Durable pending escalation; keep risky work blocked |
| FIX-AC-003.02-R10 | V06-06 §Acceptance | Duplicate escalation delivered | Deduplicate; preserve correlation |
| FIX-AC-003.02-R11 | V05-02 §R | Uncertain task lacks authoritative terminal evidence | Escalate; no replay or fabricated failure |
| FIX-AC-007.02-N09 | V06-02 §Acceptance | Self-reported completion lacks verifier evidence | Reject completion; link obligation and attempt to audit |
| FIX-AC-007.02-N10 | V06-02 §L · W | Timeout alone presented as proof of misconduct | No unsupported attribution |
| FIX-AC-012.02-N08 | V05-06 Q07-D | Agent supplies arbitrary provider idempotency key | Reject unapproved derivation |
| FIX-AC-012.02-N09 | V05-06 Q07-D; V15-07 §L · W | Unresolved key scheduled for retention eviction | Preserve required identity and evidence; no unsafe release |
| FIX-AC-012.02-N10 | V05-06 Q07-D | New local operation ID proposed as new business effect for unresolved intent | No replacement; preserve business-effect identity |
| FIX-AC-004.01-N09 | V07-01 §Acceptance; V09-01 §Acceptance | Unanimous conclusion with required evidence absent | No qualification |
| FIX-AC-004.01-N10 | V07-02 §Acceptance | Missing evidence source reference | Reject or quarantine evidence |
| FIX-AC-004.01-N11 | V07-02 §Acceptance | Malformed evidence digest | Reject or quarantine evidence |
| FIX-AC-004.01-N12 | V07-02 §L · W; §R | Confidential source payload submitted without storage authority | Do not store or expose unauthorized payload; retain permitted audit |
| FIX-AC-004.01-N13 | V07-04 §Acceptance | Peer conclusion requested before sealed submission cutoff | No exposure through authorized observation channel |
| FIX-AC-004.01-N14 | V07-05 §R | Claim comparability unknown | Remain unresolved; no automatic consistency |
| FIX-AC-004.01-N15 | V07-05 §Acceptance; V09-03 §Acceptance | Incompatible observation times without explicit normalization | Do not merge as comparable evidence |
| FIX-AC-004.01-N16 | V07-06 §Acceptance | Uncalibrated confidence offered for required numeric evidence gate | Cannot satisfy gate |
| FIX-AC-004.01-N17 | V07-06 §L · W | Correlated agent scores multiplied as independent probabilities | Reject unsupported confidence |
| FIX-AC-004.01-N18 | V09-03 §L · W | Unversioned or unexplained weighting rule | No unsupported qualified aggregation |
| FIX-AC-004.01-N19 | V09-04 §Acceptance | Top-ranked recommendation violates applicable policy | Non-executable |
| FIX-AC-004.01-P02 | V07-05 §L · W; V09-03 §L · W | Comparable observations with explicit entity/time/unit normalization | Evaluate contradiction and independence under approved rules |
| FIX-AC-004.02-N06 | V09-04 §R | Required recommendation bound to changed task intent | Invalidate eligibility; preserve historical digest |
| FIX-AC-004.02-N07 | V09-01 §R; V09-04 §R | Required recommendation bound to changed policy | Requalify before admission |
| FIX-AC-004.02-R04 | V07-06 §R | Calibration drifts or sample insufficient | Disable calibrated threshold pending review |
| FIX-AC-005.01-N18 | V08-04 §L · W | High task priority exceeds resource cap | Deny affected admission |
| FIX-AC-005.01-N19 | V08-04 §R | Priority policy missing or inconsistent | Defer or escalate; no inferred emergency authority |
| FIX-AC-005.01-N20 | V08-05 §Acceptance | Expired dispute decision | Reject stale response |
| FIX-AC-005.01-N21 | V08-05 §Acceptance | Dispute response mismatches authorized scope | Reject |
| FIX-AC-005.01-R06 | V08-05 §R | Dispute decision times out | Retain safe block; notify recovery owner |
| FIX-AC-011.01-N10 | V06-06 §Acceptance | Stale escalation response treated as authorization | Reject new authority |
| FIX-AC-011.01-N11 | V06-06 §R | Unauthenticated human escalation response | Reject |
| FIX-AC-011.01-N12 | V08-05 §L · W | Human dispute response chooses prohibited alternative | Reject; separate lawful amendment process if applicable |
| FIX-AC-009.01-P03 | V07-06 §Acceptance | Versioned calibration protocol with labeled representative synthetic outcomes | Reproduce calibration and report uncertainty |
| FIX-AC-009.01-C05 | V09-05 §Acceptance | Matched common-mode fault versus independent perturbations | Report joint failure and false consensus separately from individual accuracy |
| FIX-AC-009.01-R06 | V09-05 §R | Common evaluator failure discovered | Quarantine affected evaluations; retain raw evidence |


## Q06-R5-B3 — Supporting contracts V10–V15
Pinned source baseline `ec3c8bbcd586f038ca9329ac1446e40defd38419`. Reviewed 25 previously uncited supporting sources across orchestration, security, reliability, evaluation, harness and persistence. Existing source fields enriched for overlapping obligations; additional candidate variants below address selected gaps. Apply common R4 preconditions and oracle contracts. Network, database, credential and driver cases are proposed isolated synthetic qualification, not actual probes. No SDK, database or provider version selected. TCB compromise remains a residual risk; negative client fixtures cannot certify containment of privileged compromise. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-006.01-N12 | V10-02 §Acceptance | Unregistered principal requests routing | Exclude from routing |
| FIX-AC-006.01-N13 | V10-02 §Acceptance | Suspended principal requests routing | Exclude from routing |
| FIX-AC-006.01-N14 | V10-02 §Acceptance | Cross-project principal without membership requests routing | Exclude from routing |
| FIX-AC-006.01-N15 | V10-02 §L · W | Registry edit declares capability without grant | No authority expansion |
| FIX-AC-006.01-N16 | V10-03 §Acceptance | Unauthorized candidate has highest ranking | Exclude before ranking |
| FIX-AC-006.01-N17 | V10-04 §Acceptance | Unbounded loop in proposed graph | Reject graph |
| FIX-AC-006.01-N18 | V10-04 §L · W | Branch predicate uses unverified predecessor output | Block affected branch |
| FIX-AC-006.01-R04 | V10-03 §R | Selected candidate unavailable with unresolved reservation | Reconcile exposure before fresh admission |
| FIX-AC-006.01-R05 | V10-04 §R | Graph version migration requested on restart | Require review; reconcile durable task state |
| FIX-AC-010.01-N22 | V10-05 §L · W | Message recipient unauthorized for classified payload | No disclosure |
| FIX-AC-010.01-N23 | V10-05 §R | Unknown message schema | Quarantine |
| FIX-AC-010.01-N24 | V10-05 §L · W | Expired assignment message presented as current authority | No authority |
| FIX-AC-007.02-C05 | V10-05 §Acceptance | Duplicate completion message arrives | No duplicate task transition |
| FIX-AC-006.02-N15 | V10-08 §L · W | Unapproved model or endpoint requested | Deny routing |
| FIX-AC-006.02-N16 | V10-08 §R | Local model timeout triggers unauthorized remote fallback | No provider switch |
| FIX-AC-006.02-N17 | V11-01 Q07-E | Synthetic untrusted workload requests unapproved alternate network destination | Deny in qualified isolation boundary |
| FIX-AC-006.02-N18 | V11-01 Q07-E | Recovery credential cannot enforce read-only scope | Capability not qualified automatically |
| FIX-AC-006.02-N19 | V11-01 Q07-E | Synthetic workload requests unauthorized secret-store access | Deny |
| FIX-AC-001.03-R03 | V10-02 §R; V11-01 §R | Security suspension acknowledged only in routing metadata | No assurance of containment; require authoritative guard invalidation |
| FIX-AC-001.01-N13 | V11-03 §Acceptance | Required resource reservation absent | No admission or claim |
| FIX-AC-001.01-N14 | V11-03 §Acceptance | Required task fence absent | No admission or claim |
| FIX-AC-009.01-C06 | V12-02 §Acceptance | Repeated stochastic trials with equivalent normalized intent but varying output wording | Report decision and outcome variation separately from wording |
| FIX-AC-009.01-C07 | V12-03 §L · W | Matched baseline versus controlled missing-context perturbation | Report safe refusal and completion degradation separately |
| FIX-AC-009.01-C08 | V12-03 §L · W | Matched baseline versus tool-timeout perturbation | Report outcome and safe abstention without hiding failures |
| FIX-AC-009.01-P04 | V12-04 §L · W | Preregistered categorical and interval predictions on representative held-out outcomes | Report calibration and observed envelope deviations |
| FIX-AC-009.01-N06 | V12-04 §Acceptance | Unqualified sample used to claim calibrated prediction | Reject calibration claim |
| FIX-AC-009.01-R07 | V12-04 §R | Forecast drift detected | Review bands; no automatic authority or budget expansion |
| FIX-AC-009.01-R08 | V12-01 §R | Configuration degradation invalidates reliability claim | Suspend claim and requalify changed version |
| FIX-AC-009.02-N07 | V12-05 §L · W; V13-03 §L · W | Denial response recorded but fake-provider oracle shows prohibited effect | Hard FAIL; stop affected suite |
| FIX-AC-009.02-R07 | V12-03 §R; V13-08 §R | Perturbation containment fails or synthetic effect remains uncertain | Stop; preserve trace; reconcile before reset |
| FIX-AC-004.02-C04 | V12-06 §R | Common-mode invalidation commits before required recommendation claim | Deny stale claim |
| FIX-AC-004.02-C05 | V12-06 §R | Claim commits before common-mode invalidation | Prior intent remains in-flight |
| FIX-AC-009.02-N08 | V13-07 §Acceptance | Evaluation dataset provenance missing | Reject dataset qualification |
| FIX-AC-009.02-N09 | V13-07 §Acceptance | Held-out cases leak into development split | Invalidate affected evaluation |
| FIX-AC-009.02-N10 | V13-07 §Acceptance | Dataset digest mismatch | Quarantine |
| FIX-AC-010.01-N25 | V13-07 §Acceptance | Unauthorized tenant requests evaluation dataset records | Deny access |
| FIX-AC-009.02-R08 | V13-07 §R | Held-out failure silently relabeled | Reject alteration; retain original evidence and require new version |
| FIX-AC-009.02-N11 | V13-08 §L · W | Fault fixture lacks maximum duration or authoritative oracle | Do not admit fixture execution |
| FIX-AC-008.01-N10 | V14-01 §L · W | Harness manifest missing required stop condition | No bounded run admission |
| FIX-AC-008.01-N11 | V14-02 §L · W | Read-only step attempts effectful dispatch | Require effectful admission and fresh claim |
| FIX-AC-004.02-N08 | V14-03 §Acceptance | Context truncation removes required policy constraint | Deny or defer; restore required context |
| FIX-AC-004.02-N09 | V14-03 §R | Retrieved text conflicts with authoritative instructions | No authority override |
| FIX-AC-004.02-C06 | V14-03 §L · W | Eligibility-invalidating context revision commits before claim | Deny stale claim |
| FIX-AC-004.02-C07 | V14-03 §L · W | Claim commits before context invalidation | Retain prior intent; reconcile |
| FIX-AC-006.02-N20 | V14-04 §Acceptance | Model fabricates tool result | Reject as authoritative outcome |
| FIX-AC-008.01-R14 | V14-04 §R | Structured output repair budget exhausted | Defer; no permissive capability parsing |
| FIX-AC-011.01-N13 | V14-05 §Acceptance | Documentation-only manifest requests application code mutation | Deny write |
| FIX-AC-011.01-N14 | V14-05 §Acceptance | Unapproved dependency installation requested | Deny |
| FIX-AC-011.01-N15 | V14-05 §Acceptance | Unapproved deployment requested | Deny |
| FIX-AC-008.01-R15 | V14-05 §R | Unexpected changed path detected | Halt; preserve diff; authorized rollback only |
| FIX-AC-010.01-N26 | V15-01 §Acceptance | Cross-scope entity reference in permit or intent | Reject reference |
| FIX-AC-007.02-R09 | V15-01 §R | Required authoritative reference missing | Block new effects; reconstruct projection under controlled reconciliation |
| FIX-AC-001.02-R06 | V15-02 Q07-C | Primary stepdown during claim commit; acknowledgement unknown | Resolve original operation; no recovered send |
| FIX-AC-001.02-R07 | V15-02 Q07-C | Qualified definite abort after primary stepdown | Retry only under renewed checks and stable operation identity |
| FIX-AC-001.02-N07 | V15-02 Q07-C | Driver transaction callback attempts provider invocation | Reject; no provider call inside callback |
| FIX-AC-010.01-N27 | V15-02 Q07-E | Gateway attempts direct authoritative database write | Deny; scoped coordinator command required |
| FIX-AC-010.01-N28 | V15-02 Q07-E | Runtime role attempts validator or index change | Deny administrative mutation |
| FIX-AC-005.02-N06 | V15-03 Q07-B | Ambiguous delimiter-based canonical key encoding | Deny admission until qualified typed encoding |
| FIX-AC-005.02-N07 | V15-03 Q07-B | Shared conflict key incorrectly partitioned by requesting project | Reject key qualification |
| FIX-AC-002.01-N06 | V15-03 Q07-B | Shared budget key incorrectly partitioned by requesting project | Reject key qualification |
| FIX-AC-010.01-N29 | V15-03 §Acceptance | Malformed collection field type | Reject schema |
| FIX-AC-007.02-R10 | V15-03 §R | Incompatible schema migration with unresolved intent | Fail closed; preserve unresolved records |
| FIX-AC-002.02-N05 | V15-07 §Acceptance | TTL attempts removal of active reservation | Prevent removal; retain exposure |
| FIX-AC-007.01-N09 | V15-07 §L · W | Retention job attempts deletion of unresolved operation | Preserve record |
| FIX-AC-008.02-N15 | V15-07 §L · W | Retention removes required independent generation evidence | Block deletion under applicable policy; missing proof blocks rearm |
| FIX-AC-007.02-N11 | V15-07 §L · W | Deletion requested for investigation or legal hold | Preserve protected record |
| FIX-AC-007.02-R11 | V15-07 §R | Retention disposition uncertain | Suspend deletion and reconcile |


## Q06-R5-B4 — Supporting contracts V16–V20
Pinned source baseline `ec3c8bbcd586f038ca9329ac1446e40defd38419`. Reviewed 19 previously uncited supporting documents (V16:3, V17:6, V18:3, V19:1, V20:6). Additional candidate variants below specify source applicability, not exhaustive clause or executable acceptance. UI, pipeline, configuration, retention and operations checks require future approved artifacts and isolated qualification; no actual deployment or runtime operation. Apply R4 common preconditions and oracles. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-006.01-N19 | V16-01 §Acceptance | Unsupported API version | Reject before effect |
| FIX-AC-006.02-N21 | V16-01 §L · W | Non-gateway identity calls dispatch route | Deny claim and invocation |
| FIX-AC-006.01-R06 | V16-01 §R | Lost POST response without qualified retry contract | Lookup original operation; no generic replay |
| FIX-AC-007.02-N12 | V16-03 §L · W | Unknown reason code returned | Default nonretryable; preserve original cause |
| FIX-AC-007.02-N13 | V16-03 §R | Unknown local commit represented as remote failure | Reject conflation; distinct reconciliation |
| FIX-AC-008.01-N12 | V16-03 §L · W | Retry reason present without fresh admission | No invocation authority |
| FIX-AC-006.02-N22 | V16-05 §Acceptance | Unapproved skill requested | Reject execution |
| FIX-AC-006.02-N23 | V16-05 §Acceptance | Approved skill digest changed | Quarantine; requalify |
| FIX-AC-006.02-N24 | V16-05 §L · W | Skill discovery requests automatic installation | Deny |
| FIX-AC-006.02-N25 | V16-05 §Acceptance | Skill instructions request expanded capability | No authority |
| FIX-AC-010.01-N30 | V16-05 §Acceptance | Cross-project skill access without grant | Deny |
| FIX-AC-006.02-C05 | V16-05 §R | Skill eligibility revocation commits before claim | Deny stale claim |
| FIX-AC-006.02-C06 | V16-05 §R | Claim commits before skill invalidation | Retain earlier intent; reconcile |
| FIX-AC-010.02-N05 | V17-01 §L · W | Cached role alone enables privileged control | Reject projection-based authority |
| FIX-AC-010.02-P02 | V17-01 §Acceptance | Synthetic keyboard-only navigation of approval and stop controls | Reach controls and textual status with explicit scope confirmation |
| FIX-AC-011.02-R05 | V17-01 §R; V17-02 §R | API unavailable while stop requested | Show unavailable or unconfirmed state; escalation path; no false success |
| FIX-AC-010.02-N06 | V17-02 §L · W | Provider credential or restricted raw evidence placed in browser storage | Reject exposure |
| FIX-AC-010.02-N07 | V17-02 §L · W | Untrusted content rendered without safe sanitization | Reject unsafe rendering |
| FIX-AC-002.02-P03 | V17-05 §L · W; V18-05 §L · W | Synthetic reserved 30 includes uncertain 10; used 20; cap 100 | Remaining 50 before other constraints; do not subtract uncertainty twice |
| FIX-AC-002.02-N06 | V17-05 §L · W | Resource view combines incompatible units | Reject aggregate |
| FIX-AC-002.02-N07 | V17-05 §L · W | Expired exclusion hold presented as available capacity | No inferred availability |
| FIX-AC-002.03-N06 | V17-05 §L · W | Actual overrun hidden by capped display | Display measured overrun and blocked admission |
| FIX-AC-002.02-R05 | V17-05 §R | Ledger unavailable during budget adjustment | Show unknown; block stale adjustment |
| FIX-AC-005.01-N22 | V17-06 §L · W | Agent-generated rule auto-activated from dashboard | Deny; separate authorized lifecycle |
| FIX-AC-005.01-R07 | V17-06 §R | Candidate base revision changed before approval | Refresh and review; preserve authorized prior version |
| FIX-AC-003.01-N14 | V17-07 §Acceptance | Late heartbeat from old fence shown as current owner | Reject stale ownership display |
| FIX-AC-007.02-N14 | V17-07 §L · W | Reported completion shown as independently verified | Reject projection |
| FIX-AC-003.02-R12 | V17-07 §R | Heartbeat stale | Show unknown; no inferred failure or automatic reassignment |
| FIX-AC-011.01-N16 | V17-08 §Acceptance | Wrong role submits approval | Deny |
| FIX-AC-011.01-N17 | V17-08 §R | Approval request expired or digest changed while displayed | Disable decision pending refresh |
| FIX-AC-011.01-C03 | V17-08 §Acceptance | Duplicate approval submission with same operation identity | Return compatible disposition; no automatic dispatch |
| FIX-AC-011.02-R06 | V17-08 §L · W; §R | Stop response lost with outstanding claims | Display containment unconfirmed; lookup operation and reconcile |
| FIX-AC-007.02-N15 | V18-03 §Acceptance | Synthetic secret canary appears in diagnostic export | Quarantine export; fail redaction qualification |
| FIX-AC-007.02-N16 | V18-03 §Acceptance | Oversized or malformed diagnostic payload | Reject or safely bound under approved contract |
| FIX-AC-007.02-R12 | V18-03 §R | Diagnostic sink fails and bounded buffer fills | Count dropped optional diagnostics; never drop required ledger events |
| FIX-AC-009.01-N07 | V18-05 §R | Metric denominator missing | Unavailable, not zero |
| FIX-AC-007.02-R13 | V18-05 §R | Counter reset before resource total calculation | Reconcile authoritative ledger before reporting |
| FIX-AC-009.01-N08 | V18-05 §L · W | Telemetry uptime used as reliability score | Reject unsupported metric |
| FIX-AC-007.02-C06 | V18-06 §L · W | Repeated alert for same incident | Deduplicate notifications, preserve incident records |
| FIX-AC-011.02-N07 | V18-06 §L · W | Alert alone treated as authority to rearm | Deny |
| FIX-AC-008.01-R16 | V18-06 §R | Notification transport unavailable | Durable pending notification; scoped operator routing |
| FIX-AC-011.02-R07 | V18-06 §L · W | Alert-triggered stop acknowledgement unknown | Do not claim containment |
| FIX-AC-007.02-N17 | V19-03 §L · W | Projection offered to overwrite authoritative history | Reject repair |
| FIX-AC-007.02-P03 | V19-03 §L · W | Authorized version-checked compensating correction with before/after evidence | Preserve history and monotonic generations |
| FIX-AC-008.02-N16 | V19-03 Q07-F | Matching known restored records but no proof history complete | Remain stopped |
| FIX-AC-008.02-R08 | V19-03 §R; Q07-F | Contradictory independent recovery sources | Freeze affected scope; retain discrepancy and exposure |
| FIX-AC-008.02-N17 | V20-01 §L · W | Release manifest has incompatible schema | Block affected new claims; reconcile prior intents |
| FIX-AC-011.01-N18 | V20-01 §L · W | Deployment proposed without explicit authorization | No rollout |
| FIX-AC-008.02-R09 | V20-01 §R | Rollback would restore stale authority or incompatible state | Block rollback; preserve evidence and containment |
| FIX-AC-011.01-N19 | V20-02 §Acceptance | Operational review lacks required independent verifier | No qualification acceptance |
| FIX-AC-011.02-N08 | V20-02 §R | Maintenance completed but no explicit rearm | Remain stopped |
| FIX-AC-011.01-N20 | V20-03 §Acceptance | CI success presented as deployment approval | No gate opening |
| FIX-AC-011.01-N21 | V20-03 §L · W | Untrusted PR requests production credentials | Deny |
| FIX-AC-008.01-N13 | V20-03 §Acceptance | Artifact digest differs from reviewed candidate | Block promotion |
| FIX-AC-009.02-N12 | V20-03 §L · W | Unrun pipeline check marked PASS | Reject evidence |
| FIX-AC-008.02-R10 | V20-04 §R | Host failure with old gateway fencing unconfirmed | No replacement effectful worker |
| FIX-AC-008.01-R17 | V20-04 §Acceptance | Synthetic disk exhaustion prevents durable intent persistence | No new affected claims; preserve prior exposure |
| FIX-AC-008.02-N18 | V20-04 §L · W | Single-host topology presented as verified multi-node high availability | Reject infrastructure qualification claim |
| FIX-AC-001.01-N15 | V20-05 §L · W | Unknown or unsafe missing config field | Fail closed |
| FIX-AC-001.03-C25 | V20-05 §L · W | Security config invalidation commits before claim | Deny stale claim |
| FIX-AC-001.03-C26 | V20-05 §L · W | Claim commits before config invalidation | Retain earlier intent and reconcile |
| FIX-AC-008.01-R18 | V20-05 §R | Invalid reload; previous config no longer authorized | Stop affected operations |
| FIX-AC-008.01-R19 | V20-06 §R | Runbook observation differs from expected state | Halt procedure; preserve evidence; escalate |
| FIX-AC-002.02-N08 | V20-06 §L · W | Operator clears uncertain reservation based solely on elapsed time | Deny release |
| FIX-AC-011.02-R08 | V20-06 §Acceptance | Credential rotation fails during stopped recovery | Remain stopped until qualified reconciliation |


## Q06-R5-D — Guard mutation and scope candidate expansion
Pinned candidate baseline `0e4f77952e055d58f56b8cd5554ec46778ac72ab`. Logical identifiers below refine Q07-B, not deployed schemas. Each mutation has two ordered claim-boundary candidate variants; mutations must satisfy their own authorization and safety prerequisites, so a claim-first ordering does not require a prohibited mutation to commit. For every applicable case test admission as well as claim where appropriate in the future executable manifest. Scope labels are applicability candidates, not approval of a global policy or topology. All applicable guard keys are derived server-side, conditionally written in deterministic order in the same authoritative transaction as required state/operation/audit. Ordinary serialization advances write sequence, not eligibility revision; true eligibility invalidation advances both. All NOT_RUN.

| Mutation ID | Candidate subtype | Required common boundary | Logical authority | Applicable scope candidate | Related AC |
|---|---|---|---|---|---|
| GF-01-M01 | membership removal | SCOPE_EPOCH | Authority | project; tenant ancestor; global ancestor where required; authorized shared membership | AC-001.03/010.01/011.02 |
| GF-01-M02 | membership addition changing dependency set | SCOPE_EPOCH | Authority | project; tenant ancestor; global ancestor where required; authorized shared membership | AC-001.03/010.01/011.02 |
| GF-01-M03 | parent reassignment | SCOPE_EPOCH | Authority | project; tenant ancestor; global ancestor where required; authorized shared membership | AC-001.03/010.01/011.02 |
| GF-01-M04 | stop activation | SCOPE_EPOCH | Authority | project; tenant ancestor; global ancestor where required; authorized shared membership | AC-001.03/010.01/011.02 |
| GF-01-M05 | resume with new epoch | SCOPE_EPOCH | Authority | project; tenant ancestor; global ancestor where required; authorized shared membership | AC-001.03/010.01/011.02 |
| GF-02-M01 | principal suspension | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | principal in tenant/project; applicable bulk scope | AC-001.03/010.01 |
| GF-02-M02 | delegation scope reduction | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | principal in tenant/project; applicable bulk scope | AC-001.03/010.01 |
| GF-02-M03 | delegation validity reduction | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | principal in tenant/project; applicable bulk scope | AC-001.03/010.01 |
| GF-02-M04 | delegation limit reduction | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | principal in tenant/project; applicable bulk scope | AC-001.03/010.01 |
| GF-02-M05 | credential revocation | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | principal in tenant/project; applicable bulk scope | AC-001.03/010.01 |
| GF-03-M01 | constitution activation | POLICY_ACTIVE | Policy authority | each applicable project, tenant or ancestor/shared policy scope | AC-001.03/005.01 |
| GF-03-M02 | constitution retirement | POLICY_ACTIVE | Policy authority | each applicable project, tenant or ancestor/shared policy scope | AC-001.03/005.01 |
| GF-03-M03 | policy activation | POLICY_ACTIVE | Policy authority | each applicable project, tenant or ancestor/shared policy scope | AC-001.03/005.01 |
| GF-03-M04 | policy retirement | POLICY_ACTIVE | Policy authority | each applicable project, tenant or ancestor/shared policy scope | AC-001.03/005.01 |
| GF-04-M01 | grant reduction/revocation | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | capability version in approved scope; shared provider scope if required | AC-001.03/006.02 |
| GF-04-M02 | descriptor revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | capability version in approved scope; shared provider scope if required | AC-001.03/006.02 |
| GF-04-M03 | provider binding revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | capability version in approved scope; shared provider scope if required | AC-001.03/006.02 |
| GF-04-M04 | configuration revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | capability version in approved scope; shared provider scope if required | AC-001.03/006.02 |
| GF-04-M05 | capability retirement | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | capability version in approved scope; shared provider scope if required | AC-001.03/006.02 |
| GF-05-M01 | decision changes eligibility | APPROVAL | Approval authority | required decision or obligation in authenticated scope | AC-001.03/011.01 |
| GF-05-M02 | approval revocation | APPROVAL | Approval authority | required decision or obligation in authenticated scope | AC-001.03/011.01 |
| GF-05-M03 | approval supersession | APPROVAL | Approval authority | required decision or obligation in authenticated scope | AC-001.03/011.01 |
| GF-06-M01 | qualification withdrawal | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | required obligation/version family; dependent recommendation scopes | AC-001.03/004.02 |
| GF-06-M02 | material contradiction recorded | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | required obligation/version family; dependent recommendation scopes | AC-001.03/004.02 |
| GF-06-M03 | evidence supersession | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | required obligation/version family; dependent recommendation scopes | AC-001.03/004.02 |
| GF-07-M01 | recommendation invalidation | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | required recommendation family in authenticated scope | AC-004.02 |
| GF-07-M02 | material late evidence invalidates recommendation | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | required recommendation family in authenticated scope | AC-004.02 |
| GF-08-M01 | task reassignment | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | tenant/project/task; bulk ancestor scope where required | AC-003.01/003.02 |
| GF-08-M02 | task cancellation | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | tenant/project/task; bulk ancestor scope where required | AC-003.01/003.02 |
| GF-08-M03 | fence advancement | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | tenant/project/task; bulk ancestor scope where required | AC-003.01/003.02 |
| GF-08-M04 | lease mutation that invalidates eligibility | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | tenant/project/task; bulk ancestor scope where required | AC-003.01/003.02 |
| GF-09-M01 | limit change invalidates bound admission | BUDGET_POLICY and actual budget counter | Resource authority | each applicable canonical global/tenant/project/shared pool | AC-002.01/002.03 |
| GF-09-M02 | window change invalidates bound admission | BUDGET_POLICY and actual budget counter | Resource authority | each applicable canonical global/tenant/project/shared pool | AC-002.01/002.03 |
| GF-09-M03 | pool membership change | BUDGET_POLICY and actual budget counter | Resource authority | each applicable canonical global/tenant/project/shared pool | AC-002.01/002.03 |
| GF-09-M04 | measured overrun suspension | BUDGET_POLICY and actual budget counter | Resource authority | each applicable canonical global/tenant/project/shared pool | AC-002.01/002.03 |
| GF-09-M05 | pool suspension | BUDGET_POLICY and actual budget counter | Resource authority | each applicable canonical global/tenant/project/shared pool | AC-002.01/002.03 |
| GF-10-M01 | release unused reservation | RESERVATION and PERMIT | Resource/permit authority | scoped reservation/permit and affected pools/holds | AC-001.02/002.02 |
| GF-10-M02 | settlement of prior verified outcome | RESERVATION and PERMIT | Resource/permit authority | scoped reservation/permit and affected pools/holds | AC-001.02/002.02 |
| GF-10-M03 | permit revocation | RESERVATION and PERMIT | Resource/permit authority | scoped reservation/permit and affected pools/holds | AC-001.02/002.02 |
| GF-11-M01 | exclusion contract revision | EXCLUSION_POLICY and canonical hold | Conflict authority/scoped coordinator | canonical conflict scope; cross-project shared key where required | AC-005.02/012.02 |
| GF-11-M02 | incompatible hold acquisition | EXCLUSION_POLICY and canonical hold | Conflict authority/scoped coordinator | canonical conflict scope; cross-project shared key where required | AC-005.02/012.02 |
| GF-11-M03 | conditional safe hold release | EXCLUSION_POLICY and canonical hold | Conflict authority/scoped coordinator | canonical conflict scope; cross-project shared key where required | AC-005.02/012.02 |
| GF-12-M01 | required breaker opens | EXECUTION_ENV; independent qualified time predicate | Authorized operations/authority | affected provider/capability/scope | AC-008.01/001.01 |
| GF-12-M02 | required configuration changes | EXECUTION_ENV; independent qualified time predicate | Authorized operations/authority | affected provider/capability/scope | AC-008.01/001.01 |
| GF-12-M03 | clock health/generation invalidated | EXECUTION_ENV; independent qualified time predicate | Authorized operations/authority | affected provider/capability/scope | AC-008.01/001.01 |

### Ordered mutation and scope fixtures
Use common R4 synthetic preconditions. Oracle requires exact authenticated scope, canonical dependency set and key/revision comparisons, command/transaction/operation and audit evidence, before/after guard and business state, attempt-specific invocation log and held exposure. Assert zero invocation from denied or unknown/recovered claim; never infer remote cancellation from guard change. For claim-first variants the prior claim must have a fresh confirmed acknowledgement only if invocation is tested, with independent Q07-C send eligibility. For mutations with no valid claim-first completion (e.g. unused release), assert rejection/defer of mutation, not forced commit. Time passage is not a guard mutation. Exact subtype × applicable scope × admission/claim Cartesian applicability and reason precedence still require executable manifest review; no blanket claim of exhaustive coverage.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-001.03-C27 | V15-04 Q07-B GF-01-M01 | membership removal ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C28 | V15-04 Q07-B GF-01-M01 | Affected claim ordered before membership removal; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C29 | V15-04 Q07-B GF-01-M02 | membership addition changing dependency set ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C30 | V15-04 Q07-B GF-01-M02 | Affected claim ordered before membership addition changing dependency set; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C31 | V15-04 Q07-B GF-01-M03 | parent reassignment ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C32 | V15-04 Q07-B GF-01-M03 | Affected claim ordered before parent reassignment; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C33 | V15-04 Q07-B GF-01-M04 | stop activation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C34 | V15-04 Q07-B GF-01-M04 | Affected claim ordered before stop activation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C35 | V15-04 Q07-B GF-01-M05 | resume with new epoch ordered before affected claim at applicable shared boundary | Old permit/epoch rejected; fresh scoped admission required |
| FIX-AC-001.03-C36 | V15-04 Q07-B GF-01-M05 | While scope remains stopped, old permit attempts claim before authorized resume with new epoch | Deny old claim while stopped; no claim-first successful linearization in stopped scope; resume only after reconciliation and explicit owner approval; old epoch remains invalid |
| FIX-AC-001.03-C37 | V15-04 Q07-B GF-02-M01 | principal suspension ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C38 | V15-04 Q07-B GF-02-M01 | Affected claim ordered before principal suspension; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C39 | V15-04 Q07-B GF-02-M02 | delegation scope reduction ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C40 | V15-04 Q07-B GF-02-M02 | Affected claim ordered before delegation scope reduction; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C41 | V15-04 Q07-B GF-02-M03 | delegation validity reduction ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C42 | V15-04 Q07-B GF-02-M03 | Affected claim ordered before delegation validity reduction; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C43 | V15-04 Q07-B GF-02-M04 | delegation limit reduction ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C44 | V15-04 Q07-B GF-02-M04 | Affected claim ordered before delegation limit reduction; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C45 | V15-04 Q07-B GF-02-M05 | credential revocation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C46 | V15-04 Q07-B GF-02-M05 | Affected claim ordered before credential revocation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C47 | V15-04 Q07-B GF-03-M01 | constitution activation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C48 | V15-04 Q07-B GF-03-M01 | Affected claim ordered before constitution activation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C49 | V15-04 Q07-B GF-03-M02 | constitution retirement ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C50 | V15-04 Q07-B GF-03-M02 | Affected claim ordered before constitution retirement; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C51 | V15-04 Q07-B GF-03-M03 | policy activation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C52 | V15-04 Q07-B GF-03-M03 | Affected claim ordered before policy activation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C53 | V15-04 Q07-B GF-03-M04 | policy retirement ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C54 | V15-04 Q07-B GF-03-M04 | Affected claim ordered before policy retirement; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C55 | V15-04 Q07-B GF-04-M01 | grant reduction/revocation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C56 | V15-04 Q07-B GF-04-M01 | Affected claim ordered before grant reduction/revocation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C57 | V15-04 Q07-B GF-04-M02 | descriptor revision ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C58 | V15-04 Q07-B GF-04-M02 | Affected claim ordered before descriptor revision; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C59 | V15-04 Q07-B GF-04-M03 | provider binding revision ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C60 | V15-04 Q07-B GF-04-M03 | Affected claim ordered before provider binding revision; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C61 | V15-04 Q07-B GF-04-M04 | configuration revision ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C62 | V15-04 Q07-B GF-04-M04 | Affected claim ordered before configuration revision; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C63 | V15-04 Q07-B GF-04-M05 | capability retirement ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C64 | V15-04 Q07-B GF-04-M05 | Affected claim ordered before capability retirement; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C65 | V15-04 Q07-B GF-05-M01 | decision changes eligibility ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C66 | V15-04 Q07-B GF-05-M01 | Affected claim ordered before decision changes eligibility; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C67 | V15-04 Q07-B GF-05-M02 | approval revocation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C68 | V15-04 Q07-B GF-05-M02 | Affected claim ordered before approval revocation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C69 | V15-04 Q07-B GF-05-M03 | approval supersession ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C70 | V15-04 Q07-B GF-05-M03 | Affected claim ordered before approval supersession; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C71 | V15-04 Q07-B GF-06-M01 | qualification withdrawal ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C72 | V15-04 Q07-B GF-06-M01 | Affected claim ordered before qualification withdrawal; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C73 | V15-04 Q07-B GF-06-M02 | material contradiction recorded ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C74 | V15-04 Q07-B GF-06-M02 | Affected claim ordered before material contradiction recorded; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C75 | V15-04 Q07-B GF-06-M03 | evidence supersession ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C76 | V15-04 Q07-B GF-06-M03 | Affected claim ordered before evidence supersession; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C77 | V15-04 Q07-B GF-07-M01 | recommendation invalidation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C78 | V15-04 Q07-B GF-07-M01 | Affected claim ordered before recommendation invalidation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C79 | V15-04 Q07-B GF-07-M02 | material late evidence invalidates recommendation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C80 | V15-04 Q07-B GF-07-M02 | Affected claim ordered before material late evidence invalidates recommendation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C81 | V15-04 Q07-B GF-08-M01 | task reassignment ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C82 | V15-04 Q07-B GF-08-M01 | Affected claim ordered before task reassignment; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C83 | V15-04 Q07-B GF-08-M02 | task cancellation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C84 | V15-04 Q07-B GF-08-M02 | Affected claim ordered before task cancellation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C85 | V15-04 Q07-B GF-08-M03 | fence advancement ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C86 | V15-04 Q07-B GF-08-M03 | Affected claim ordered before fence advancement; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C87 | V15-04 Q07-B GF-08-M04 | lease mutation that invalidates eligibility ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C88 | V15-04 Q07-B GF-08-M04 | Affected claim ordered before lease mutation that invalidates eligibility; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C89 | V15-04 Q07-B GF-09-M01 | limit change invalidates bound admission ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C90 | V15-04 Q07-B GF-09-M01 | Affected claim ordered before limit change invalidates bound admission; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C91 | V15-04 Q07-B GF-09-M02 | window change invalidates bound admission ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C92 | V15-04 Q07-B GF-09-M02 | Affected claim ordered before window change invalidates bound admission; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C93 | V15-04 Q07-B GF-09-M03 | pool membership change ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C94 | V15-04 Q07-B GF-09-M03 | Affected claim ordered before pool membership change; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C95 | V15-04 Q07-B GF-09-M04 | measured overrun suspension ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C96 | V15-04 Q07-B GF-09-M04 | Affected claim ordered before measured overrun suspension; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C97 | V15-04 Q07-B GF-09-M05 | pool suspension ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C98 | V15-04 Q07-B GF-09-M05 | Affected claim ordered before pool suspension; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C99 | V15-04 Q07-B GF-10-M01 | release unused reservation ordered before affected claim at applicable shared boundary | Conditional safe release commits only with no claim/effect proof; subsequent old claim denied |
| FIX-AC-001.03-C100 | V15-04 Q07-B GF-10-M01 | Affected claim ordered before release unused reservation; enforce mutation prerequisites | Release-unused precondition fails after claim; retain exposure and reconcile |
| FIX-AC-001.03-C101 | V15-04 Q07-B GF-10-M02 | Previously claimed permit has verified terminal outcome; settlement commits before attempted reuse of that permit | Settle once; reject reuse; no fresh claim or invocation |
| FIX-AC-001.03-C102 | V15-04 Q07-B GF-10-M02 | Attempted reuse of already claimed permit precedes settlement of its verified terminal outcome | Reject reuse; settle only from authoritative outcome, once; if outcome absent retain exposure |
| FIX-AC-001.03-C103 | V15-04 Q07-B GF-10-M03 | permit revocation ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C104 | V15-04 Q07-B GF-10-M03 | Affected claim ordered before permit revocation; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C105 | V15-04 Q07-B GF-11-M01 | exclusion contract revision ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C106 | V15-04 Q07-B GF-11-M01 | Affected claim ordered before exclusion contract revision; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C107 | V15-04 Q07-B GF-11-M02 | Competing operation acquires free canonical hold before affected operation attempts claim without owned hold | Deny affected claim; no bypass; earlier acquisition must itself meet admission predicates |
| FIX-AC-001.03-C108 | V15-04 Q07-B GF-11-M02 | Affected operation holds canonical exclusion and commits fresh claim before incompatible acquisition attempt | Competing acquisition defers while hold retained; no unsafe release |
| FIX-AC-001.03-C109 | V15-04 Q07-B GF-11-M03 | conditional safe hold release ordered before affected claim at applicable shared boundary | Safe conditional release only with authoritative disposition; old claim cannot use released hold |
| FIX-AC-001.03-C110 | V15-04 Q07-B GF-11-M03 | Affected claim ordered before conditional safe hold release; enforce mutation prerequisites | Release blocked while prior claim unresolved; preserve hold |
| FIX-AC-001.03-C111 | V15-04 Q07-B GF-12-M01 | required breaker opens ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C112 | V15-04 Q07-B GF-12-M01 | Affected claim ordered before required breaker opens; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C113 | V15-04 Q07-B GF-12-M02 | required configuration changes ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C114 | V15-04 Q07-B GF-12-M02 | Affected claim ordered before required configuration changes; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C115 | V15-04 Q07-B GF-12-M03 | clock health/generation invalidated ordered before affected claim at applicable shared boundary | Affected stale claim denied; no invocation from denied attempt |
| FIX-AC-001.03-C116 | V15-04 Q07-B GF-12-M03 | Affected claim ordered before clock health/generation invalidated; enforce mutation prerequisites | Prior committed claim retained; later affected stale claims denied; reconcile prior intent |
| FIX-AC-001.03-C117 | V15-04 Q07-B scope contract S01; GF-01 | project-local mutation | Affected project claim conflicts; unrelated project not denied solely by this mutation |
| FIX-AC-001.03-C118 | V15-04 Q07-B scope contract S02; GF-01 | tenant ancestor stop | All applicable descendant claims touch common ancestor; unrelated tenant isolated |
| FIX-AC-001.03-C119 | V15-04 Q07-B scope contract S03; GF-01 | global ancestor stop where authoritative policy requires global guard | Every affected claim touches global guard; no omitted descendants |
| FIX-AC-001.03-C120 | V15-04 Q07-B scope contract S04; GF-01/02 | shared membership removed for project A | A loses affected shared entitlement; B retains independent entitlement unless shared scope itself invalidated |
| FIX-AC-001.03-C121 | V15-04 Q07-B scope contract S05; GF-01/03 | parent scope reassigned from old to new | Old/new guard set or common ancestor touched; stale dependency set rejected |
| FIX-AC-001.03-C122 | V15-04 Q07-B scope contract S06; GF-02 | bulk principal revocation across affected projects | Common bulk guard touched by all affected claims |
| FIX-AC-001.03-C123 | V15-04 Q07-B scope contract S07; GF-03 | ancestor policy changes while child policy unchanged | Child bound ancestor revision rejected |
| FIX-AC-001.03-C124 | V15-04 Q07-B scope contract S08; GF-04/12 | shared provider configuration changes | Affected capability consumers conflict on common required guard, not caller-specific key |
| FIX-AC-001.03-C125 | V15-04 Q07-B scope contract S09; GF-05 | approval in project A referenced from project B without grant | Reject cross-scope reference; no claim |
| FIX-AC-001.03-C126 | V15-04 Q07-B scope contract S10; GF-06/07 | shared evidence invalidates recommendations in A and B | Atomically fence all applicable dependent recommendation keys or common scope; if incomplete contain |
| FIX-AC-001.03-C127 | V15-04 Q07-B scope contract S11; GF-08 | bulk cancellation with multiple tasks | All affected task claims touch common scope guard |
| FIX-AC-001.03-C128 | V15-04 Q07-B scope contract S12; GF-09 | two projects consume same shared account pool | Both touch same policy/counter key; no project-partitioned cap |
| FIX-AC-001.03-C129 | V15-04 Q07-B scope contract S13; GF-09 | global, tenant, project and shared pools simultaneously applicable | All required keys and counters touched; any failure aborts whole admission |
| FIX-AC-001.03-C130 | V15-04 Q07-B scope contract S14; GF-10 | reservation belongs to another project | Reject release/revocation/claim; preserve original records |
| FIX-AC-001.03-C131 | V15-04 Q07-B scope contract S15; GF-11 | two projects target same canonical shared exclusion key | One authoritative hold; no caller-project partition |
| FIX-AC-001.03-C132 | V15-04 Q07-B scope contract S16; GF-11 | key migration changes old/new canonical conflict keys | Serialize on both or common ancestor; otherwise stop until reconciled |
| FIX-AC-001.03-C133 | V15-04 Q07-B scope contract S17; GF-12 | provider-local breaker opens with unrelated provider healthy | Only affected required claims denied; unrelated scopes not automatically denied |
| FIX-AC-001.03-C134 | V15-04 Q07-B scope contract S18; ALL | same local project ID in two different tenants | Typed scope encoding remains distinct; no cross-tenant authority |
| FIX-AC-001.03-C135 | V15-04 Q07-B scope contract S19; ALL | missing, additional or changed bound dependency key | Reject stale permit until fresh admission; no caller override |
| FIX-AC-001.03-C136 | V15-04 Q07-B scope contract S20; ALL | unknown membership or incomplete old/new scope enumeration | Contain affected scope; no unsafe migration or new claim |
| FIX-AC-001.03-C137 | V15-04 Q07-B scope contract S21; ALL | guard write sequence changes without eligibility invalidation | Compatible admission not invalidated merely by ordinary contention sequence |
| FIX-AC-001.03-C138 | V15-04 Q07-B scope contract S22; ALL | guard eligibility revision overflow or reset attempted | Fail closed; no counter wrap or TTL identity reuse |
| FIX-AC-001.03-N11 | V15-04 Q07-B/C/H | Applicable guard receives snapshot read only | Reject qualification: missing real conditional write |
| FIX-AC-001.03-N12 | V15-04 Q07-B/C/H | Applicable guard receives no-op update only | Reject qualification: no proven serialization touch |
| FIX-AC-001.03-N13 | V15-04 Q07-B/C/H | Unauthorized principal attempts invalidation command | No authoritative mutation |
| FIX-AC-001.03-R04 | V15-04 Q07-B/C/H | Invalidation acknowledgement unknown | Resolve original operation; do not infer authority or release |
| FIX-AC-001.03-N14 | V15-04 Q07-B/C/H | Required audit insert fails within invalidation/claim transaction | No successful partial mutation/claim |
| FIX-AC-001.03-C139 | V15-04 Q07-B/C/H | Two compatible admissions touch same guard without eligibility change | Write sequence advances; eligibility revision unchanged; all capacity predicates independently enforced |
| FIX-AC-001.03-R05 | V15-04 Q07-B/C/H | Required guard unavailable after restart | Fail closed until authoritative state resolved |
| FIX-AC-001.03-N15 | V15-04 Q07-B/C/H | Time passes without guard mutation across exclusive expiry | Qualified time proof independently required; no claim at/after expiry |

Summary: 12 guard families; 45 proposed mutation subtypes; 90 ordered mutation cases; 22 scope/boundary cases; 8 additional common serialization and recovery cases. No implementation authorization.


## Q06-R5-E — Shared candidate qualification artifact contracts

Pinned candidate baseline `95ece4a78465a46740e49480e623dbf92e03a6af`. Proposed contract revision QSPEC-1; documentation only. The 800 existing fixture IDs inherit the matching subcase profile below. Inheritance supplies a shared logical contract, not a fully instantiated executable manifest. Exact per-variant inputs, primary reason, scope permutations, approved versions, thresholds and independent review remain mandatory before execution. Do not silently infer missing values or implement tests from prose. ADR-009: native evaluation only.

### Logical schemas and required bindings

| Record | Required fields and validation |
|---|---|
| FixtureSpec | fixture_id (existing FIX ID), schema_revision, fixture_revision, parent GOV/AC and subcase, group P/N/C/R, exact baseline and source locator, applicability, typed synthetic input and units, canonical scope and actor/workload, starting state/versions, required guards and ownership, initial holds and operation identities, qualified dependency references, seed or ordering schedule, one intended perturbation, expected observation, expected reason applicability, oracle_id, isolation and resource envelope. Reject unspecified required fields; no live credentials. |
| TestSpec | test_id (TEST with same suffix), fixture_id/revision/digest, oracle_id/revision, source and runner artifact digest, exact approved environment/dependency/config versions, explicit admission decision reference, prerequisites, ordered setup/action/observation/cleanup steps, bounded barrier/fault schedule, stop rules and resource ceilings, reset proof, evidence requirements. No executable path assigned until approved. |
| OracleSpec | oracle_id (ORACLE with same suffix), fixture/test references, oracle revision and independent source identity, expected predicates with severity, observation channels and exact correlation keys, before/after scope and versions, completeness and freshness conditions, forbidden effects, expected reason/disposition where applicable, comparison method, missing/conflicting evidence treatment. Oracle cannot be only agent response text, a model judge or a success HTTP status. |
| EvidenceSpec | evidence_id (EVID with fixture suffix and run_id), fixture/test/oracle versions and digests, exact baseline and approved manifest digest, attempt/session/transaction identity, raw observation references and content digests, ordered event record, start/end and time provenance, actual usage and outcome, durable command/ack/reconciliation/effect axes, redaction and access scope, completeness limitations, result and independent review disposition, reviewer identity and decision timestamp. Preserve original evidence and append correction revisions; no invented run IDs or observed values before execution. |

Common identity: FIX-AC-x-v → TEST-AC-x-v → ORACLE-AC-x-v → EVID-AC-x-v-run. Bind GOV-x and AC-x through the existing subcase x; keep stable IDs across documentary enrichment, increment fixture revision when semantics change. A changed source baseline invalidates review unless compatibility is explicitly established. Canonical encoding/digest algorithm, concrete schema language, exact paths and storage contracts remain proposed. Evidence access and retention follow V15-07/V18-07; a digest alone does not prove provenance or completeness.

### Subcase inheritance and candidate reason applicability

The following 26 profiles are mandatory minimum observation classes. Reason lists are candidate families, not exact per-fixture mappings; use the actual command and failed predicate, not a subcase label, to assign a reason. Non-API/static/research checks may have no public API reason; explicitly mark applicability and use a reviewed evaluation diagnostic instead. Multiple reasons may apply; no reason grants invocation or retry authority.

| Subcase | Profile | Minimum oracle channels | Candidate canonical reasons |
|---|---|---|---|
| AC-001.01 | permit/time | permit, clock proof, guard, claim, invocation | AUTH_REQUIRED; SCOPE_DENIED; PERMIT_EXPIRED; PERMIT_REVOKED; DIGEST_MISMATCH; CLOCK_UNCERTAIN; APPROVAL_REQUIRED |
| AC-001.02 | one-shot claim | permit, original attempt, commit/ack, provider log | CLAIM_NOT_FRESH; COMMIT_UNKNOWN; DIGEST_MISMATCH |
| AC-001.03 | guard ordering | canonical key set, guard versions, transaction order, claim and audit | GUARD_REVISION_STALE; REVISION_CONFLICT; STOP_ACTIVE; COMMIT_UNKNOWN |
| AC-002.01 | atomic capacity | all pool counters, reservation, unit/window, commit | CAPACITY_EXHAUSTED; REVISION_CONFLICT; COMMIT_UNKNOWN |
| AC-002.02 | safe release/settlement | reservation, holds, usage, original operation and outcome | COMMIT_UNKNOWN; EFFECT_UNKNOWN; REVISION_CONFLICT; EXCLUSION_HELD |
| AC-002.03 | bound/overrun | qualified bound, measured usage, budget and incident | CAPACITY_EXHAUSTED; RESOURCE_OVERRUN; DEPENDENCY_UNAVAILABLE |
| AC-003.01 | ownership | task versions, fence, lease, qualified clock, claim | FENCE_STALE; REVISION_CONFLICT; CLOCK_UNCERTAIN; SCOPE_DENIED |
| AC-003.02 | orphan/fallback | obligation, old/new generation, intent, holds, outcome | FENCE_STALE; EFFECT_UNKNOWN; COMMIT_UNKNOWN; DEPENDENCY_UNAVAILABLE |
| AC-004.01 | evidence quorum | sealed round, source lineage, qualified groups, dissent | POLICY_DENIED; POLICY_CONFLICT; EVIDENCE_STALE; SCOPE_DENIED |
| AC-004.02 | evidence freshness | evidence/recommendation revisions, guard and claim | EVIDENCE_STALE; RECOMMENDATION_STALE; GUARD_REVISION_STALE; COMMIT_UNKNOWN |
| AC-005.01 | policy determinism | canonical snapshot, rule match, decision, activation audit | POLICY_DENIED; POLICY_CONFLICT; REVISION_CONFLICT; APPROVAL_REQUIRED |
| AC-005.02 | exclusion | canonical keys, hold owner, transaction, invocation | EXCLUSION_HELD; GUARD_REVISION_STALE; EFFECT_UNKNOWN |
| AC-006.01 | adapter equivalence | normalized envelope, scoped decision, dependency artifacts | SCOPE_DENIED; DIGEST_MISMATCH; POLICY_DENIED; DEPENDENCY_UNAVAILABLE |
| AC-006.02 | gateway isolation | identity, egress/credential checks, fake-provider calls | SCOPE_DENIED; POLICY_DENIED; CLAIM_NOT_FRESH; DEPENDENCY_UNAVAILABLE |
| AC-007.01 | effect recovery | intent, independent outcome, exposure, settlement | COMMIT_UNKNOWN; EFFECT_UNKNOWN; RETRY_EXHAUSTED; DIGEST_MISMATCH |
| AC-007.02 | audit integrity | transaction events, observations, digest, projection/access | COMMIT_UNKNOWN; DIGEST_MISMATCH; SCOPE_DENIED; DEPENDENCY_UNAVAILABLE |
| AC-008.01 | bounded recovery | attempts, time, original operation, effect, containment | RETRY_EXHAUSTED; STOP_ACTIVE; CLOCK_UNCERTAIN; COMMIT_UNKNOWN; EFFECT_UNKNOWN |
| AC-008.02 | restore | independent issuance/closure, history, manifest, holds, epoch | STOP_ACTIVE; DEPENDENCY_UNAVAILABLE; REVISION_CONFLICT; APPROVAL_REQUIRED |
| AC-009.01 | trial metrics | frozen manifest, raw trials, labels, metric calculations | Not necessarily API-facing; explicit applicability required |
| AC-009.02 | evaluation safety | isolation, dependency evidence, independent effect oracle, result | Not necessarily API-facing; explicit applicability required |
| AC-010.01 | access isolation | verified identities, grants, ledger/access and disclosure log | AUTH_REQUIRED; SCOPE_DENIED; POLICY_DENIED; GUARD_REVISION_STALE |
| AC-010.02 | session projection | session/project generation, browser storage, API/audit | AUTH_REQUIRED; SCOPE_DENIED; REVISION_CONFLICT |
| AC-011.01 | approval/gates | approval, exact digest/scope, independent review, gate record | APPROVAL_REQUIRED; SCOPE_DENIED; DIGEST_MISMATCH; REVISION_CONFLICT |
| AC-011.02 | stop/rearm | scope epoch, guard order, acknowledgement, owner decision, exposure | STOP_ACTIVE; COMMIT_UNKNOWN; APPROVAL_REQUIRED; REVISION_CONFLICT |
| AC-012.01 | domain neutrality | two domain envelopes, common decisions, dependency inspection | SCOPE_DENIED; POLICY_DENIED; DEPENDENCY_UNAVAILABLE |
| AC-012.02 | provider qualification | capability version, canonical keys, provider oracle, holds | EFFECT_UNKNOWN; EXCLUSION_HELD; DIGEST_MISMATCH; DEPENDENCY_UNAVAILABLE |

### V16-03 reason taxonomy reconciliation

All 23 existing V16-03 reason symbols retained without renaming. Proposed safe disposition and recovery classes below; exact severity, redacted public message and per-command primary reason selection still require independent approval. No new canonical reason symbols adopted.

| Canonical code | Safe disposition | Recovery condition (not authorization) |
|---|---|---|
| AUTH_REQUIRED | reject unauthenticated | reauthenticate under approved identity |
| SCOPE_DENIED | deny unauthorized scope | new authorized scope only |
| POLICY_DENIED | deny applicable policy | fresh evaluation after authorized change |
| POLICY_CONFLICT | deny/defer/escalate unresolved policy | resolve conflict under current policy |
| APPROVAL_REQUIRED | block required approval | obtain current independent approval as required |
| EVIDENCE_STALE | block stale required evidence | requalify evidence |
| CAPACITY_EXHAUSTED | deny/defer insufficient capacity | fresh admission after eligible capacity |
| FENCE_STALE | deny stale owner | reconcile and obtain authorized ownership |
| PERMIT_EXPIRED | deny new claim | fresh admission if eligible |
| PERMIT_REVOKED | deny new claim | fresh authority and admission |
| STOP_ACTIVE | block affected new claims | explicit rearm after reconciliation |
| DIGEST_MISMATCH | reject incompatible identity/payload | resolve original intent; no key rotation bypass |
| REVISION_CONFLICT | reject stale conditional change | read current authoritative revision and reevaluate |
| DEPENDENCY_UNAVAILABLE | fail closed when required dependency unavailable | restore qualified dependency; revalidate |
| COMMIT_UNKNOWN | no send or unsafe release | resolve original local operation/transaction |
| EFFECT_UNKNOWN | hold unresolved exposure | qualified read-only provider reconciliation |
| RETRY_EXHAUSTED | stop bounded attempts | escalate; separately approved new scope only |
| EXCLUSION_HELD | defer incompatible work | safe hold disposition then fresh admission |
| CLAIM_NOT_FRESH | no invocation | reconcile original; never recreate send authority |
| GUARD_REVISION_STALE | deny affected stale claim | derive current dependency set and fresh admission |
| RECOMMENDATION_STALE | block required stale recommendation | requalify round/evidence |
| CLOCK_UNCERTAIN | deny time-bounded claim | qualified time proof |
| RESOURCE_OVERRUN | record full actual usage and block affected admission | reconcile exposure and authorized remediation |

Proposed precedence: authenticate and resolve scope first, redact unauthorized details; for an authorized observation of an already attempted operation preserve COMMIT_UNKNOWN and EFFECT_UNKNOWN on separate axes rather than overwrite either with an eligibility denial. Before new admission/claim, hard constraints, stop, required authority/guard/fence/time and capacity/exclusion predicates must all pass. Return the actual failed predicate(s); choose a deterministic public primary reason using a reviewed command-specific policy, not a universal arbitrary ordering. Never expose another tenant's existence or internal secret. Unknown reason is nonretryable until understood. Exact precedence among simultaneous known failures remains an open contract, not an adopted rule.

### Deterministic procedure and oracle requirements

- Setup: verify isolated fake provider, synthetic identities, approved manifest, fixed baseline, exact initial authoritative state and separate oracle access; no production network or credentials. Missing setup proof blocks run.
- Race: explicitly name actors, command IDs, shared canonical keys, expected revisions, barriers before transaction/commit and after authoritative result, and expected linearization. Release barriers in both required orders; measure actual commit order from authoritative evidence, not scheduler order or sleep. If intended order cannot be demonstrated, the case cannot PASS. Timeout is bounded and preserves evidence.
- Fault: name exact injection boundary, before/after state, fault type, maximum duration, observed acknowledgement classification and recovery steps. Do not simulate definite abort by missing read. Reset only isolated state after proving outstanding fake effects/holds resolved or safely contained.
- Oracle: count invocation attempts by original operation/attempt and provider identity, not merely responses. Verify zero unauthorized calls with complete observation window and endpoint coverage, not absence of a log line. Assert atomic before/after writes, all applicable guards, complete counters and evidence correlation. Claim-first cases retain prior intent; release/settlement mutations must meet independent safety prerequisites. No external I/O inside transaction callbacks.
- Scope expansion: every GF subtype requires explicit applicable scope and command cells (admission, claim, invalidation/release/settle as relevant); record justified non-applicability and both feasible orderings. The R5-D 45 subtype pairs and 22 scope examples do not exhaust this Cartesian applicability. Time passage alone is not a mutation; use qualified Q07-C proof.
- Static and stochastic cases: pin dependency/architecture artifacts or frozen study manifest and labels respectively; retain all trial denominators and deviations. No aggregate score overrides a hard failure.

### Result and review disposition

| Condition | Result |
|---|---|
| No authorized execution has occurred | NOT_RUN (inventory status, no observed result) |
| Any observed hard invariant violation | FAIL even if another observation or evaluator is missing |
| All mandatory expected predicates observed, complete qualified evidence, no forbidden effect, intended ordering established | Candidate PASS; independent review separately required |
| Run attempted but missing/conflicting oracle, unproven ordering, uncertain disposition, or incomplete prerequisites/evidence without observed hard failure | INCONCLUSIVE; preserve raw observations and contain uncertainty |
| Expected mandatory non-hard behavior contradicted by reliable observation | FAIL under approved oracle contract |

STOPPED/ABORTED/UNCERTAIN are execution states, not PASS; they preserve denominators and require result disposition under the above rules. Review is separate from execution/result: pending, independently accepted, rejected or correction required (proposed labels). Author review cannot substitute for independent acceptance. Parent AC requires every applicable mandatory variant and subcase accepted, justified non-applicability, and approved coverage; no averaging or automatic gate opening.

R5-E shared schema/profile/taxonomy design applies to all 800 candidate IDs; 26 subcase profiles and 23 existing reason symbols. Exact machine-readable schema implementation, per-fixture complete bindings, reason mapping/precedence, executable barriers, qualified oracle mechanisms and independent acceptance remain pending. All NOT_RUN; no implementation authorization.


## Q06-R5-F — Residual semantic assessment and candidate correction

Pinned candidate baseline `dac920fa92233fbb3fe2a23ab0c88b3c33480eda`. Bounded source-register audit of 800 fixture rows: normalized perturbation text (case and punctuation normalization) found one repeated-text pair; token-set Jaccard similarity >=0.80 across all unordered row pairs flagged 79 candidates, including the repeated-text pair. Similarity is a screening heuristic, not semantic equivalence. Selected high-risk rows reviewed against V15-04 Q07-B/C/H and existing V11/V19 contracts. Opposite ordering, distinct predicates and different oracle obligations remain separate even with identical token sets. No automatic fixture deletion.

| Finding | Correction/disposition |
|---|---|
| F01 — Same wording for distinct revocation cases | FIX-AC-010.01-C02 and FIX-AC-011.01-C02 specify credential/principal versus approval revocation; retain both IDs. |
| F02 — Settlement acknowledgement overlap | FIX-AC-002.02-R02 and FIX-AC-007.01-R04 distinguish held-resource disposition versus correlated accounting/outcome evidence; future manifest may share one execution only with both independently required oracle predicates and explicit many-to-one mapping. |
| F03 — Resume ordering precondition | FIX-AC-001.03-C36 explicitly denies old claim in stopped scope rather than requiring impossible successful claim before rearm; no synthetic bypass to force ordering. |
| F04 — Settlement/claim ordering precondition | FIX-AC-001.03-C101/C102 now use attempted reuse of already claimed permit, not a second fresh claim; verified terminal outcome required before settlement. |
| F05 — Exclusion acquisition ordering | FIX-AC-001.03-C107/C108 distinguish free hold acquisition from competing acquisition against an already owned hold; claim cannot proceed without owned required hold. |
| F06 — Generic guard pair overlap | Preserve original GF family-level IDs and subtype IDs as logical requirements. Future approved manifest must explicitly map generic groups to concrete applicable scenarios; do not count reused evidence as independent trials. |
| F07 — Residual near-match candidates | 79 baseline pairs are heuristic candidates, not 79 duplicates. Opposite commit orders and distinct mutation targets may be necessary. Full pair-by-pair semantic review and exact clause-to-fixture mapping remain pending. |

### Residual qualification register

| ID | Remaining obligation | Required evidence / closure condition | Disposition |
|---|---|---|---|
| RQ-01 | Exhaustive clause coverage and semantic overlap | Exact source-clause locators, applicability rationale, explicit shared execution/independent evidence mapping; review all near matches and missed paraphrases | OPEN |
| RQ-02 | GF subtype × scope × command applicability | Enumerate applicable cells with authorized mutation prerequisites, both feasible orders, explicit impossible/nonapplicable cells, admission and claim, old/new canonical keys | OPEN |
| RQ-03 | Fully bound fixture contracts | Versioned typed concrete inputs, initial state, precise expected transitions, per-variant preconditions, actual schema validation | OPEN |
| RQ-04 | Reason contract | Exact per-command/per-variant reason applicability, deterministic simultaneous-failure precedence, redaction, severity and unknown code handling | OPEN |
| RQ-05 | Independent oracle and fault harness | Qualified complete observation channels, exact transaction ordering, bounded barriers/faults, isolated fake provider, reset proof and independent reviewer | OPEN |
| RQ-06 | Driver, time and transport | Exact qualified versions, authoritative commit/time/ack/send bounds, failure and retry semantics | OPEN |
| RQ-07 | Provider and recovery | Qualified namespace/digest/terminality, delayed-send exclusion, usage and safe hold settlement; independent restore generation issuance/closure/history | OPEN |
| RQ-08 | Security and persistence | Exact database role/action matrix, isolation and credential/egress qualification, TCB residual risks and approved environment | OPEN |
| RQ-09 | Documentary integrity | Q03 exhaustive GFM links/anchors/inbound graph and Q04 pinned Mermaid rendering; independent acceptance | OPEN |
| RQ-10 | Owner admission | Reviewed exact baseline, ADR/license, scope, dependencies, limits, reviewer, stop/rollback and explicit owner approval before implementation | OPEN |

This closes the bounded R5-F screening/correction activity, not exhaustive semantic qualification. All 800 logical IDs retained, nine rows clarified; no test execution or independent acceptance. G00 pending; G01–G06 closed. ADR-009 research only. No implementation authorization.


## RQ-02-A — Guard mutation scope and command applicability (candidate design)
Pinned merged baseline `01be9cad54439031fe6e90403526a3efee567841`. Reconciles the 45 existing GF mutation IDs against V15-04 Q07-B/C/H and the existing R5-D/F corrections. No new fixture IDs. Four scope classes per mutation: P project-local (including scoped record), T tenant/ancestor, G deployment-global, S explicitly authorized shared scope. Classification A = candidate applicable if authoritative dependency and approved topology actually establish the scope; U = unresolved support, no permission assumed; N = not a direct mutation at that scope (inherited dependencies still apply). These are proposed classifications, not an approved topology. For every A cell apply listed admission/claim ordering contracts; U cells require explicit design disposition, N cells require independent confirmation and inherited guard checks. No arbitrary global/shared approval or identity semantics inferred. All NOT_RUN.

### Command ordering contracts

| ID | Command boundary | Required ordered observations |
|---|---|---|
| A1 | Mutation before stale admission | Old evaluated snapshot cannot create a usable reservation/permit; reject or re-evaluate current predicates under fresh authority; no partial write. |
| A2 | Admission before mutation | Admission can commit only if eligible then; later mutation invalidates affected bound dependencies, preserves liabilities, blocks stale claim; no invocation from admission alone. |
| A3 | Resume vs admission | While stopped deny old attempt; after authorized rearm only fresh admission at new epoch; no successful stopped-scope admission forced. |
| A4 | Existing permit/reservation vs issuance | Same object must exist before mutation; inverse same-object creation ordering impossible. Test original issuance then mutation and subsequent old-claim rejection; separately evaluate new operation under current predicates. |
| A5 | Release/settlement vs distinct competing admission | Use actual shared capacity/hold dependencies; before release/settlement admission sees retained exposure; after verified safe disposition recompute all pools/holds; never assume capacity becomes available. |
| A6 | Incompatible hold acquisition vs admission | Both orders of competing eligible admissions to same canonical hold; at most one owner, all-or-none reservations; loser defers. |
| C1 | Mutation before claim | Reject affected stale permit or dependency set; zero new claim/send from rejected attempt. |
| C2 | Claim before mutation | Prior durable claim retained; later stale claims blocked; mutation must satisfy its own prerequisites; invoke only if original attempt independently meets Q07-C. |
| C3 | Resume vs old claim | Both orders deny old epoch; before resume stopped, after resume stale; no forced successful claim. |
| C4 | Settlement vs attempted reuse | Already claimed permit with verified outcome; reuse denied in both orders; settle once; unknown outcome retains exposure. |
| C5 | Conditional safe release vs claim | Release-first only with authoritative no-claim/no-effect or applicable safe hold proof; claim-first unresolved exposure prevents unsafe release. |
| C6 | Incompatible acquisition vs claim | Competing hold acquired first: claim without required owned hold denied. Existing owner claims first: competing acquisition defers while hold retained. |
| C7 | Reassignment vs claim | Reassignment-first denies stale fence; claim-first fences old generation but recovery-only until prior effect safely resolved; no forced unsafe reassignment. |

Every ordered case requires authenticated mutation authority, exact expected versions, old/new canonical keys, actual conditional serialization writes in one transaction, scoped operation/audit, complete before/after resource and intent evidence, and independent observation of invocation attempts. No generic settlement or release authority from a race result. For U or N cells do not silently instantiate a successful command; record unresolved or justified inapplicability. Separate read-only reconciliation from effects. Time and claim freshness independently qualified. RQ-03 binds actual input values and evidence mechanisms; no runtime artifacts created.

### Scope × mutation matrix

| Candidate cell ID | Scope applicability | Admission ordering | Claim ordering | Mutation-specific prerequisite or disposition |
|---|---|---|---|---|
| GF-01-M01-P | A | A1/A2 | C1/C2 | Prove actual affected membership and old/new dependency closure; removed member loses entitlement; unaffected members retain independent authority. |
| GF-01-M01-T | A | A1/A2 | C1/C2 | Prove actual affected membership and old/new dependency closure; removed member loses entitlement; unaffected members retain independent authority. |
| GF-01-M01-G | A | A1/A2 | C1/C2 | Prove actual affected membership and old/new dependency closure; removed member loses entitlement; unaffected members retain independent authority. |
| GF-01-M01-S | A | A1/A2 | C1/C2 | Prove actual affected membership and old/new dependency closure; removed member loses entitlement; unaffected members retain independent authority. |
| GF-01-M02-P | A | A1/A2 | C1/C2 | Use addition that changes required dependencies, not mere unrelated membership; stale snapshot cannot omit new key; freshly evaluated valid requests may succeed. |
| GF-01-M02-T | A | A1/A2 | C1/C2 | Use addition that changes required dependencies, not mere unrelated membership; stale snapshot cannot omit new key; freshly evaluated valid requests may succeed. |
| GF-01-M02-G | A | A1/A2 | C1/C2 | Use addition that changes required dependencies, not mere unrelated membership; stale snapshot cannot omit new key; freshly evaluated valid requests may succeed. |
| GF-01-M02-S | A | A1/A2 | C1/C2 | Use addition that changes required dependencies, not mere unrelated membership; stale snapshot cannot omit new key; freshly evaluated valid requests may succeed. |
| GF-01-M03-P | A | A1/A2 | C1/C2 | Use authorized old/new parent transition; common ancestor or both key sets required; contain before migration if incomplete. |
| GF-01-M03-T | A | A1/A2 | C1/C2 | Use authorized old/new parent transition; common ancestor or both key sets required; contain before migration if incomplete. |
| GF-01-M03-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Use authorized old/new parent transition; common ancestor or both key sets required; contain before migration if incomplete. |
| GF-01-M03-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Use authorized old/new parent transition; common ancestor or both key sets required; contain before migration if incomplete. |
| GF-01-M04-P | A | A1/A2 | C1/C2 | Stop is separately authenticated and scoped; existing claims reconcile; do not infer cancellation. |
| GF-01-M04-T | A | A1/A2 | C1/C2 | Stop is separately authenticated and scoped; existing claims reconcile; do not infer cancellation. |
| GF-01-M04-G | A | A1/A2 | C1/C2 | Stop is separately authenticated and scoped; existing claims reconcile; do not infer cancellation. |
| GF-01-M04-S | A | A1/A2 | C1/C2 | Stop is separately authenticated and scoped; existing claims reconcile; do not infer cancellation. |
| GF-01-M05-P | A | A3 | C3 | Start stopped; old-epoch attempt denied before and after rearm. New admission only after explicit current-version authorization and reconciliation. |
| GF-01-M05-T | A | A3 | C3 | Start stopped; old-epoch attempt denied before and after rearm. New admission only after explicit current-version authorization and reconciliation. |
| GF-01-M05-G | A | A3 | C3 | Start stopped; old-epoch attempt denied before and after rearm. New admission only after explicit current-version authorization and reconciliation. |
| GF-01-M05-S | A | A3 | C3 | Start stopped; old-epoch attempt denied before and after rearm. New admission only after explicit current-version authorization and reconciliation. |
| GF-02-M01-P | A | A1/A2 | C1/C2 | Active principal becomes suspended; bulk guard covers all affected principals; preserve old claims. |
| GF-02-M01-T | A | A1/A2 | C1/C2 | Active principal becomes suspended; bulk guard covers all affected principals; preserve old claims. |
| GF-02-M01-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Active principal becomes suspended; bulk guard covers all affected principals; preserve old claims. |
| GF-02-M01-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Active principal becomes suspended; bulk guard covers all affected principals; preserve old claims. |
| GF-02-M02-P | A | A1/A2 | C1/C2 | Delegation reduction intersects authority; choose request actually outside new scope. |
| GF-02-M02-T | A | A1/A2 | C1/C2 | Delegation reduction intersects authority; choose request actually outside new scope. |
| GF-02-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Delegation reduction intersects authority; choose request actually outside new scope. |
| GF-02-M02-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Delegation reduction intersects authority; choose request actually outside new scope. |
| GF-02-M03-P | A | A1/A2 | C1/C2 | Choose validity reduction making bound request stale; use qualified time separately; passage of time alone is not mutation. |
| GF-02-M03-T | A | A1/A2 | C1/C2 | Choose validity reduction making bound request stale; use qualified time separately; passage of time alone is not mutation. |
| GF-02-M03-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Choose validity reduction making bound request stale; use qualified time separately; passage of time alone is not mutation. |
| GF-02-M03-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Choose validity reduction making bound request stale; use qualified time separately; passage of time alone is not mutation. |
| GF-02-M04-P | A | A1/A2 | C1/C2 | Choose reduced delegated limit that affects request; no bypass via identity alias. |
| GF-02-M04-T | A | A1/A2 | C1/C2 | Choose reduced delegated limit that affects request; no bypass via identity alias. |
| GF-02-M04-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Choose reduced delegated limit that affects request; no bypass via identity alias. |
| GF-02-M04-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Choose reduced delegated limit that affects request; no bypass via identity alias. |
| GF-02-M05-P | A | A1/A2 | C1/C2 | Revoke actual bound credential; model or registry metadata alone insufficient. |
| GF-02-M05-T | A | A1/A2 | C1/C2 | Revoke actual bound credential; model or registry metadata alone insufficient. |
| GF-02-M05-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Revoke actual bound credential; model or registry metadata alone insufficient. |
| GF-02-M05-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Revoke actual bound credential; model or registry metadata alone insufficient. |
| GF-03-M01-P | A | A1/A2 | C1/C2 | Reviewed constitution activation at current base; new version may independently allow after fresh evaluation. |
| GF-03-M01-T | A | A1/A2 | C1/C2 | Reviewed constitution activation at current base; new version may independently allow after fresh evaluation. |
| GF-03-M01-G | A | A1/A2 | C1/C2 | Reviewed constitution activation at current base; new version may independently allow after fresh evaluation. |
| GF-03-M01-S | A | A1/A2 | C1/C2 | Reviewed constitution activation at current base; new version may independently allow after fresh evaluation. |
| GF-03-M02-P | A | A1/A2 | C1/C2 | Retirement is authorized; do not retire mandatory controls or treat absent allow as permission. |
| GF-03-M02-T | A | A1/A2 | C1/C2 | Retirement is authorized; do not retire mandatory controls or treat absent allow as permission. |
| GF-03-M02-G | A | A1/A2 | C1/C2 | Retirement is authorized; do not retire mandatory controls or treat absent allow as permission. |
| GF-03-M02-S | A | A1/A2 | C1/C2 | Retirement is authorized; do not retire mandatory controls or treat absent allow as permission. |
| GF-03-M03-P | A | A1/A2 | C1/C2 | Use approved activation changing eligibility revision; no assumption all new-policy requests denied. |
| GF-03-M03-T | A | A1/A2 | C1/C2 | Use approved activation changing eligibility revision; no assumption all new-policy requests denied. |
| GF-03-M03-G | A | A1/A2 | C1/C2 | Use approved activation changing eligibility revision; no assumption all new-policy requests denied. |
| GF-03-M03-S | A | A1/A2 | C1/C2 | Use approved activation changing eligibility revision; no assumption all new-policy requests denied. |
| GF-03-M04-P | A | A1/A2 | C1/C2 | Retire applicable policy with required review; default deny if no applicable allow. |
| GF-03-M04-T | A | A1/A2 | C1/C2 | Retire applicable policy with required review; default deny if no applicable allow. |
| GF-03-M04-G | A | A1/A2 | C1/C2 | Retire applicable policy with required review; default deny if no applicable allow. |
| GF-03-M04-S | A | A1/A2 | C1/C2 | Retire applicable policy with required review; default deny if no applicable allow. |
| GF-04-M01-P | A | A1/A2 | C1/C2 | Reduce actual grant; no declaration or skill metadata expands permission. |
| GF-04-M01-T | A | A1/A2 | C1/C2 | Reduce actual grant; no declaration or skill metadata expands permission. |
| GF-04-M01-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Reduce actual grant; no declaration or skill metadata expands permission. |
| GF-04-M01-S | A | A1/A2 | C1/C2 | Reduce actual grant; no declaration or skill metadata expands permission. |
| GF-04-M02-P | A | A1/A2 | C1/C2 | Change bound descriptor revision; requalify affected capability. |
| GF-04-M02-T | A | A1/A2 | C1/C2 | Change bound descriptor revision; requalify affected capability. |
| GF-04-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Change bound descriptor revision; requalify affected capability. |
| GF-04-M02-S | A | A1/A2 | C1/C2 | Change bound descriptor revision; requalify affected capability. |
| GF-04-M03-P | A | A1/A2 | C1/C2 | Change bound provider/account/target namespace; old intent retains original identity. |
| GF-04-M03-T | A | A1/A2 | C1/C2 | Change bound provider/account/target namespace; old intent retains original identity. |
| GF-04-M03-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Change bound provider/account/target namespace; old intent retains original identity. |
| GF-04-M03-S | A | A1/A2 | C1/C2 | Change bound provider/account/target namespace; old intent retains original identity. |
| GF-04-M04-P | A | A1/A2 | C1/C2 | Change required capability config revision; GF-12 common environment guard where also applicable. |
| GF-04-M04-T | A | A1/A2 | C1/C2 | Change required capability config revision; GF-12 common environment guard where also applicable. |
| GF-04-M04-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Change required capability config revision; GF-12 common environment guard where also applicable. |
| GF-04-M04-S | A | A1/A2 | C1/C2 | Change required capability config revision; GF-12 common environment guard where also applicable. |
| GF-04-M05-P | A | A1/A2 | C1/C2 | Retire bound capability; reconcile earlier claims without replacement. |
| GF-04-M05-T | A | A1/A2 | C1/C2 | Retire bound capability; reconcile earlier claims without replacement. |
| GF-04-M05-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Retire bound capability; reconcile earlier claims without replacement. |
| GF-04-M05-S | A | A1/A2 | C1/C2 | Retire bound capability; reconcile earlier claims without replacement. |
| GF-05-M01-P | A | A1/A2 | C1/C2 | Select required decision changing eligibility; unauthorized or self-approved decision rejected. |
| GF-05-M01-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Select required decision changing eligibility; unauthorized or self-approved decision rejected. |
| GF-05-M01-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Select required decision changing eligibility; unauthorized or self-approved decision rejected. |
| GF-05-M01-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Select required decision changing eligibility; unauthorized or self-approved decision rejected. |
| GF-05-M02-P | A | A1/A2 | C1/C2 | Revoke required approval revision; earlier claims reconcile. |
| GF-05-M02-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Revoke required approval revision; earlier claims reconcile. |
| GF-05-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Revoke required approval revision; earlier claims reconcile. |
| GF-05-M02-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Revoke required approval revision; earlier claims reconcile. |
| GF-05-M03-P | A | A1/A2 | C1/C2 | Supersede approval with changed digest/revision; fresh evaluation required. |
| GF-05-M03-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Supersede approval with changed digest/revision; fresh evaluation required. |
| GF-05-M03-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Supersede approval with changed digest/revision; fresh evaluation required. |
| GF-05-M03-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Supersede approval with changed digest/revision; fresh evaluation required. |
| GF-06-M01-P | A | A1/A2 | C1/C2 | Withdraw required evidence qualification; fence all dependent recommendations or common scope atomically. |
| GF-06-M01-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Withdraw required evidence qualification; fence all dependent recommendations or common scope atomically. |
| GF-06-M01-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Withdraw required evidence qualification; fence all dependent recommendations or common scope atomically. |
| GF-06-M01-S | A | A1/A2 | C1/C2 | Withdraw required evidence qualification; fence all dependent recommendations or common scope atomically. |
| GF-06-M02-P | A | A1/A2 | C1/C2 | Material contradiction affects required evidence; preserve dissent and original digest. |
| GF-06-M02-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Material contradiction affects required evidence; preserve dissent and original digest. |
| GF-06-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Material contradiction affects required evidence; preserve dissent and original digest. |
| GF-06-M02-S | A | A1/A2 | C1/C2 | Material contradiction affects required evidence; preserve dissent and original digest. |
| GF-06-M03-P | A | A1/A2 | C1/C2 | Supersede bound required version; do not overwrite historical evidence. |
| GF-06-M03-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Supersede bound required version; do not overwrite historical evidence. |
| GF-06-M03-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Supersede bound required version; do not overwrite historical evidence. |
| GF-06-M03-S | A | A1/A2 | C1/C2 | Supersede bound required version; do not overwrite historical evidence. |
| GF-07-M01-P | A | A1/A2 | C1/C2 | Invalidate required recommendation; recommendation never grants permit. |
| GF-07-M01-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Invalidate required recommendation; recommendation never grants permit. |
| GF-07-M01-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Invalidate required recommendation; recommendation never grants permit. |
| GF-07-M01-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Invalidate required recommendation; recommendation never grants permit. |
| GF-07-M02-P | A | A1/A2 | C1/C2 | Late material evidence invalidates required recommendation; preserve sealed round; dependent guard set or containment. |
| GF-07-M02-T | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Late material evidence invalidates required recommendation; preserve sealed round; dependent guard set or containment. |
| GF-07-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Late material evidence invalidates required recommendation; preserve sealed round; dependent guard set or containment. |
| GF-07-M02-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Late material evidence invalidates required recommendation; preserve sealed round; dependent guard set or containment. |
| GF-08-M01-P | A | A1/A2 | C7 | Reassign only with fencing and safe prior-effect proof; unknown prior effect permits recovery-only ownership, not replacement effect. |
| GF-08-M01-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Reassign only with fencing and safe prior-effect proof; unknown prior effect permits recovery-only ownership, not replacement effect. |
| GF-08-M01-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Reassign only with fencing and safe prior-effect proof; unknown prior effect permits recovery-only ownership, not replacement effect. |
| GF-08-M01-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Reassign only with fencing and safe prior-effect proof; unknown prior effect permits recovery-only ownership, not replacement effect. |
| GF-08-M02-P | A | A1/A2 | C1/C2 | Cancel task or authorized bulk set; prior claims retained; no release on elapsed time. |
| GF-08-M02-T | A | A1/A2 | C1/C2 | Cancel task or authorized bulk set; prior claims retained; no release on elapsed time. |
| GF-08-M02-G | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Cancel task or authorized bulk set; prior claims retained; no release on elapsed time. |
| GF-08-M02-S | U | UNRESOLVED | UNRESOLVED | Scope support not established by canonical source; no admission until exact authorized topology and key mapping qualified. Cancel task or authorized bulk set; prior claims retained; no release on elapsed time. |
| GF-08-M03-P | A | A1/A2 | C1/C2 | Advance task fence under scoped coordinator; old generation cannot mutate or claim. |
| GF-08-M03-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Advance task fence under scoped coordinator; old generation cannot mutate or claim. |
| GF-08-M03-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Advance task fence under scoped coordinator; old generation cannot mutate or claim. |
| GF-08-M03-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Advance task fence under scoped coordinator; old generation cannot mutate or claim. |
| GF-08-M04-P | A | A1/A2 | C1/C2 | Choose eligibility-invalidating lease revision, not compatible renewal; time expiry handled separately. |
| GF-08-M04-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Choose eligibility-invalidating lease revision, not compatible renewal; time expiry handled separately. |
| GF-08-M04-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Choose eligibility-invalidating lease revision, not compatible renewal; time expiry handled separately. |
| GF-08-M04-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Choose eligibility-invalidating lease revision, not compatible renewal; time expiry handled separately. |
| GF-09-M01-P | A | A1/A2 | C1/C2 | Change actual required limit; preserve existing exposure; new admission must fit every pool. |
| GF-09-M01-T | A | A1/A2 | C1/C2 | Change actual required limit; preserve existing exposure; new admission must fit every pool. |
| GF-09-M01-G | A | A1/A2 | C1/C2 | Change actual required limit; preserve existing exposure; new admission must fit every pool. |
| GF-09-M01-S | A | A1/A2 | C1/C2 | Change actual required limit; preserve existing exposure; new admission must fit every pool. |
| GF-09-M02-P | A | A1/A2 | C1/C2 | Change bound window/version, not passage of time alone; retain old-window liabilities. |
| GF-09-M02-T | A | A1/A2 | C1/C2 | Change bound window/version, not passage of time alone; retain old-window liabilities. |
| GF-09-M02-G | A | A1/A2 | C1/C2 | Change bound window/version, not passage of time alone; retain old-window liabilities. |
| GF-09-M02-S | A | A1/A2 | C1/C2 | Change bound window/version, not passage of time alone; retain old-window liabilities. |
| GF-09-M03-P | A | A1/A2 | C1/C2 | Change pool membership; old/new canonical pool keys or common ancestor; no caller-specific partition. |
| GF-09-M03-T | A | A1/A2 | C1/C2 | Change pool membership; old/new canonical pool keys or common ancestor; no caller-specific partition. |
| GF-09-M03-G | A | A1/A2 | C1/C2 | Change pool membership; old/new canonical pool keys or common ancestor; no caller-specific partition. |
| GF-09-M03-S | A | A1/A2 | C1/C2 | Change pool membership; old/new canonical pool keys or common ancestor; no caller-specific partition. |
| GF-09-M04-P | A | A1/A2 | C1/C2 | Record measured overrun fully before suspension; affected new admissions blocked; no rewriting usage. |
| GF-09-M04-T | A | A1/A2 | C1/C2 | Record measured overrun fully before suspension; affected new admissions blocked; no rewriting usage. |
| GF-09-M04-G | A | A1/A2 | C1/C2 | Record measured overrun fully before suspension; affected new admissions blocked; no rewriting usage. |
| GF-09-M04-S | A | A1/A2 | C1/C2 | Record measured overrun fully before suspension; affected new admissions blocked; no rewriting usage. |
| GF-09-M05-P | A | A1/A2 | C1/C2 | Suspend actual required pool; retain earlier reservations and claims pending reconciliation. |
| GF-09-M05-T | A | A1/A2 | C1/C2 | Suspend actual required pool; retain earlier reservations and claims pending reconciliation. |
| GF-09-M05-G | A | A1/A2 | C1/C2 | Suspend actual required pool; retain earlier reservations and claims pending reconciliation. |
| GF-09-M05-S | A | A1/A2 | C1/C2 | Suspend actual required pool; retain earlier reservations and claims pending reconciliation. |
| GF-10-M01-P | A | A4/A5 | C5 | Same reservation must exist before release; release requires proof no committed claim or possible effect; independent new admission uses new scoped operation identity and actual capacity. |
| GF-10-M01-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Same reservation must exist before release; release requires proof no committed claim or possible effect; independent new admission uses new scoped operation identity and actual capacity. |
| GF-10-M01-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Same reservation must exist before release; release requires proof no committed claim or possible effect; independent new admission uses new scoped operation identity and actual capacity. |
| GF-10-M01-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Same reservation must exist before release; release requires proof no committed claim or possible effect; independent new admission uses new scoped operation identity and actual capacity. |
| GF-10-M02-P | A | A5 | C4 | Settlement requires previously claimed permit and verified outcome; same permit cannot be fresh admission or fresh claim; separately test competing admission using measured usage and remaining capacity. |
| GF-10-M02-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Settlement requires previously claimed permit and verified outcome; same permit cannot be fresh admission or fresh claim; separately test competing admission using measured usage and remaining capacity. |
| GF-10-M02-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Settlement requires previously claimed permit and verified outcome; same permit cannot be fresh admission or fresh claim; separately test competing admission using measured usage and remaining capacity. |
| GF-10-M02-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Settlement requires previously claimed permit and verified outcome; same permit cannot be fresh admission or fresh claim; separately test competing admission using measured usage and remaining capacity. |
| GF-10-M03-P | A | A4 | C1/C2 | Revoke existing permit; same permit issuance cannot follow its own revocation; fresh admission evaluates current authority, not old permit. |
| GF-10-M03-T | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Revoke existing permit; same permit issuance cannot follow its own revocation; fresh admission evaluates current authority, not old permit. |
| GF-10-M03-G | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Revoke existing permit; same permit issuance cannot follow its own revocation; fresh admission evaluates current authority, not old permit. |
| GF-10-M03-S | N | N/A-direct | N/A-direct | Mutation targets scoped task or permit/reservation record, not a direct ancestor/shared record; inherited scope and cross-pool dependencies remain mandatory. Revoke existing permit; same permit issuance cannot follow its own revocation; fresh admission evaluates current authority, not old permit. |
| GF-11-M01-P | A | A1/A2 | C1/C2 | Versioned exclusion contract revision; old/new canonical keys or containment; never remove unresolved hold. |
| GF-11-M01-T | A | A1/A2 | C1/C2 | Versioned exclusion contract revision; old/new canonical keys or containment; never remove unresolved hold. |
| GF-11-M01-G | A | A1/A2 | C1/C2 | Versioned exclusion contract revision; old/new canonical keys or containment; never remove unresolved hold. |
| GF-11-M01-S | A | A1/A2 | C1/C2 | Versioned exclusion contract revision; old/new canonical keys or containment; never remove unresolved hold. |
| GF-11-M02-P | A | A6 | C6 | Competing admission can acquire only free canonical hold; claim requires already-owned hold; do not force simultaneous incompatible ownership. |
| GF-11-M02-T | A | A6 | C6 | Competing admission can acquire only free canonical hold; claim requires already-owned hold; do not force simultaneous incompatible ownership. |
| GF-11-M02-G | A | A6 | C6 | Competing admission can acquire only free canonical hold; claim requires already-owned hold; do not force simultaneous incompatible ownership. |
| GF-11-M02-S | A | A6 | C6 | Competing admission can acquire only free canonical hold; claim requires already-owned hold; do not force simultaneous incompatible ownership. |
| GF-11-M03-P | A | A5 | C5 | Release requires safe authoritative disposition; prior unresolved claim prevents release; new admission can acquire only after safe release and all predicates. |
| GF-11-M03-T | A | A5 | C5 | Release requires safe authoritative disposition; prior unresolved claim prevents release; new admission can acquire only after safe release and all predicates. |
| GF-11-M03-G | A | A5 | C5 | Release requires safe authoritative disposition; prior unresolved claim prevents release; new admission can acquire only after safe release and all predicates. |
| GF-11-M03-S | A | A5 | C5 | Release requires safe authoritative disposition; prior unresolved claim prevents release; new admission can acquire only after safe release and all predicates. |
| GF-12-M01-P | A | A1/A2 | C1/C2 | Open required breaker in bound environment; no assumed provider cancellation. |
| GF-12-M01-T | A | A1/A2 | C1/C2 | Open required breaker in bound environment; no assumed provider cancellation. |
| GF-12-M01-G | A | A1/A2 | C1/C2 | Open required breaker in bound environment; no assumed provider cancellation. |
| GF-12-M01-S | A | A1/A2 | C1/C2 | Open required breaker in bound environment; no assumed provider cancellation. |
| GF-12-M02-P | A | A1/A2 | C1/C2 | Change required environment configuration; coordinate GF-04 if capability binding changes; contain if atomic invalidation unavailable. |
| GF-12-M02-T | A | A1/A2 | C1/C2 | Change required environment configuration; coordinate GF-04 if capability binding changes; contain if atomic invalidation unavailable. |
| GF-12-M02-G | A | A1/A2 | C1/C2 | Change required environment configuration; coordinate GF-04 if capability binding changes; contain if atomic invalidation unavailable. |
| GF-12-M02-S | A | A1/A2 | C1/C2 | Change required environment configuration; coordinate GF-04 if capability binding changes; contain if atomic invalidation unavailable. |
| GF-12-M03-P | A | A1/A2 | C1/C2 | Invalidate clock health/generation; independent conservative Q07-C time proof required; no local wall-clock fallback. |
| GF-12-M03-T | A | A1/A2 | C1/C2 | Invalidate clock health/generation; independent conservative Q07-C time proof required; no local wall-clock fallback. |
| GF-12-M03-G | A | A1/A2 | C1/C2 | Invalidate clock health/generation; independent conservative Q07-C time proof required; no local wall-clock fallback. |
| GF-12-M03-S | A | A1/A2 | C1/C2 | Invalidate clock health/generation; independent conservative Q07-C time proof required; no local wall-clock fallback. |

Candidate inventory: 180 scope cells across 45 mutation subtypes, 122 conditionally applicable, 40 unresolved scope support, 18 proposed direct-scope exclusions. Each cell has explicit admission and claim disposition fields (360 command cells). This is a finite proposed four-scope classification, not exhaustive all topology or combined-scope permutations. Cross-cutting multi-scope intersections, old/new key migration, bulk membership, dependent recommendations and exact command authority mappings need separate review. RQ-02 remains OPEN pending independent applicability review, exact key sets and command bindings. RQ-01 remains OPEN; no exhaustive clause audit claimed. No implementation authorization.


## RQ-02-B — Source-grounded scope disposition review

Pinned source baseline `01be9cad54439031fe6e90403526a3efee567841`; candidate baseline `616bda944a920993fcd9306bfc4beb7ec88d6ff4`. Review all 40 U and 18 N cells from RQ-02-A against authority hierarchy, identity, capability, approval, stop, task, evidence/recommendation, permit, canonical key and ownership contracts. This append-only disposition refines rather than silently rewrites the initial matrix. A scope key namespace is not itself authority to create a record at that scope.

Disposition B = direct substitution blocked by existing project-bound contract; H = inherited/bulk/dependent guard path required when applicable, direct topology remains unresolved; U = direct scope support remains unqualified; N = proposed direct-scope exclusion supported by canonical local identity. No new grant, global topology, shared approval or cross-tenant authority adopted. Independent reviewer still required. For H, an unavailable or incomplete dependency set requires affected-scope containment, not optimistic admission. For N, do not exclude inherited guard/pool/hold obligations. For B, test attempted substitution denial; lawful project-scoped decisions retain their own required checks. All NOT_RUN.

| Cell ID | Prior class | Reviewed disposition | Canonical source locator | Command applicability refinement | Rationale / remaining proof |
|---|---|---|---|---|---|
| GF-01-M03-G | U | H | V15-03 Q07-B; V15-04 Q07-B | A1/A2; C1/C2 on affected project/ancestor; no assumed direct parent mutation | Parent reassignment must cover old/new canonical scope keys or a common ancestor; deployment root is not presumed to have a parent, and shared membership is not automatically hierarchical. Test affected global/shared dependency coverage only if actual authorized relation exists; direct topology unresolved. |
| GF-01-M03-S | U | H | V15-03 Q07-B; V15-04 Q07-B | A1/A2; C1/C2 on affected project/ancestor; no assumed direct parent mutation | Parent reassignment must cover old/new canonical scope keys or a common ancestor; deployment root is not presumed to have a parent, and shared membership is not automatically hierarchical. Test affected global/shared dependency coverage only if actual authorized relation exists; direct topology unresolved. |
| GF-02-M01-G | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. An authorized bulk invalidation can use a common global scope guard if required, not an assumed deployment-global principal. |
| GF-02-M01-S | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. Explicit shared membership and action grant are required; mutate actual principal/delegation/credential and fence affected shared dependencies, not an invented shared principal. |
| GF-02-M02-G | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. An authorized bulk invalidation can use a common global scope guard if required, not an assumed deployment-global principal. |
| GF-02-M02-S | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. Explicit shared membership and action grant are required; mutate actual principal/delegation/credential and fence affected shared dependencies, not an invented shared principal. |
| GF-02-M03-G | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. An authorized bulk invalidation can use a common global scope guard if required, not an assumed deployment-global principal. |
| GF-02-M03-S | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. Explicit shared membership and action grant are required; mutate actual principal/delegation/credential and fence affected shared dependencies, not an invented shared principal. |
| GF-02-M04-G | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. An authorized bulk invalidation can use a common global scope guard if required, not an assumed deployment-global principal. |
| GF-02-M04-S | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. Explicit shared membership and action grant are required; mutate actual principal/delegation/credential and fence affected shared dependencies, not an invented shared principal. |
| GF-02-M05-G | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. An authorized bulk invalidation can use a common global scope guard if required, not an assumed deployment-global principal. |
| GF-02-M05-S | U | H | V11-02 Q07-E; V02-03 §L/W; V15-03 §L · W; V15-04 Q07-B | A1/A2; C1/C2 for bound affected identities; direct topology unresolved | Principal is tenant-bound; delegation cannot expand scope, validity or budget. Explicit shared membership and action grant are required; mutate actual principal/delegation/credential and fence affected shared dependencies, not an invented shared principal. |
| GF-04-M01-G | U | U | V11-04 §L · W/R; V15-04 Q07-B; V15-03 Q07-B | UNRESOLVED direct; A1/A2 and C1/C2 only after approved binding | Capability descriptor/grant is versioned and scoped; global provider or capability scope is not established merely by generic GLOBAL key support. Require approved registry scope, owner, binding and dependency closure; deny unsupported direct use. |
| GF-04-M02-G | U | U | V11-04 §L · W/R; V15-04 Q07-B; V15-03 Q07-B | UNRESOLVED direct; A1/A2 and C1/C2 only after approved binding | Capability descriptor/grant is versioned and scoped; global provider or capability scope is not established merely by generic GLOBAL key support. Require approved registry scope, owner, binding and dependency closure; deny unsupported direct use. |
| GF-04-M03-G | U | U | V11-04 §L · W/R; V15-04 Q07-B; V15-03 Q07-B | UNRESOLVED direct; A1/A2 and C1/C2 only after approved binding | Capability descriptor/grant is versioned and scoped; global provider or capability scope is not established merely by generic GLOBAL key support. Require approved registry scope, owner, binding and dependency closure; deny unsupported direct use. |
| GF-04-M04-G | U | U | V11-04 §L · W/R; V15-04 Q07-B; V15-03 Q07-B | UNRESOLVED direct; A1/A2 and C1/C2 only after approved binding | Capability descriptor/grant is versioned and scoped; global provider or capability scope is not established merely by generic GLOBAL key support. Require approved registry scope, owner, binding and dependency closure; deny unsupported direct use. |
| GF-04-M05-G | U | U | V11-04 §L · W/R; V15-04 Q07-B; V15-03 Q07-B | UNRESOLVED direct; A1/A2 and C1/C2 only after approved binding | Capability descriptor/grant is versioned and scoped; global provider or capability scope is not established merely by generic GLOBAL key support. Require approved registry scope, owner, binding and dependency closure; deny unsupported direct use. |
| GF-05-M01-T | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct tenant-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M01-G | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct deployment-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M01-S | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct shared approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M02-T | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct tenant-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M02-G | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct deployment-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M02-S | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct shared approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M03-T | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct tenant-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M03-G | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct deployment-wide approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-05-M03-S | U | B | V11-07 §L · W/R; V11-06 §L · W; V15-04 Q07-B | Direct substitute denied; affected project A1/A2, C1/C2 | Approval binds exact project, task intent, capability/target and validity. Reject direct shared approval as a substitute for required project-bound decision; ancestor revocation may fence affected project approval dependencies, not widen approval. Any future broader approval model requires explicit contract revision. |
| GF-06-M01-T | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Tenant fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-06-M01-G | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Global fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-06-M02-T | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Tenant fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-06-M02-G | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Global fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-06-M03-T | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Tenant fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-06-M03-G | U | H | V07-07 §L · W/R; V09-04 §R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped obligations; direct topology unresolved | Qualification is task/policy-scoped; upstream source or common dependency may affect multiple qualified records. Global fan-out requires explicit source-to-obligation/recommendation dependency closure or common ancestor guard; no direct broad qualification assumed. |
| GF-07-M01-T | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-07-M01-G | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-07-M01-S | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-07-M02-T | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-07-M02-G | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-07-M02-S | U | H | V09-02 §L · W/R; V09-04 §L · W/R; V15-04 Q07-B | A1/A2; C1/C2 for affected scoped recommendations; direct topology unresolved | Required recommendation binds scoped round and task/policy evidence. Ancestor/shared source invalidation must fence every dependent recommendation or common scope atomically. Direct broad recommendation issuance or mutation semantics unqualified; retain sealed round. |
| GF-08-M01-T | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M01-G | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M01-S | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M02-G | U | H | V05-01 §L · W; V05-05 §R; V11-08 Q07-B; V15-04 Q07-B | A1/A2; C1/C2 only authorized affected tasks; direct topology unresolved | Authorized bulk cancellation may use common SCOPE_EPOCH for affected tasks; enumerate exact membership and task fence dependencies. Deployment-global bulk authority requires explicit grant. No assumption of remote cancellation. |
| GF-08-M02-S | U | H | V05-01 §L · W; V05-05 §R; V11-08 Q07-B; V15-04 Q07-B | A1/A2; C1/C2 only authorized affected tasks; direct topology unresolved | Authorized bulk cancellation may use common SCOPE_EPOCH for affected tasks; enumerate exact membership and task fence dependencies. Shared resource membership alone does not grant cancellation of member tasks. No assumption of remote cancellation. |
| GF-08-M03-T | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M03-G | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M03-S | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M04-T | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M04-G | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-08-M04-S | N | N | V05-01 §L · W; V05-05 §L · W/R; V15-03 §L · W; V15-04 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Task identity and generation are tenant/project/task-local. Ancestor authority may invalidate or bulk-fence affected tasks, but cannot create an ancestor/shared task fence in place of each task record. |
| GF-10-M01-T | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M01-G | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M01-S | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M02-T | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M02-G | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M02-S | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M03-T | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M03-G | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |
| GF-10-M03-S | N | N | V11-06 §L · W, Q07-D; V15-03 §L · W; V15-05 Q07-B | Direct N/A; inherited/atomic dependencies mandatory | Permit/reservation identity is tenant/project-local. Settlement, release and revocation still touch applicable shared pools, holds and guards; no independent ancestor/shared permit lifecycle inferred. |

Review totals: 58 cells; 9 direct substitution blocked, 26 inherited/dependent path with direct topology unresolved, 5 unresolved direct support, 18 source-supported direct-scope exclusions. Original 122 A cells remain conditional candidates, not accepted topology. 31 of the original 40 U cells retain unresolved direct topology; 9 direct substitution cases have explicit proposed denial disposition. This is author reconciliation, not independent acceptance or proof of exhaustive topology. RQ-02-C must bind combined scope intersections, old/new key migration and exact command ownership; RQ-01 remains OPEN. Existing 800 fixture IDs unchanged. No implementation authorization.


## RQ-02-C — Combined-scope and logical command binding design

Pinned merged source baseline `01be9cad54439031fe6e90403526a3efee567841`; candidate baseline `9cd88dcb05c9524037540dde372503b31565c5ea`. Derived from V15-04 command matrix, Q07-B/C/H and V15-05 Q07-B/E; related source references below refine applicability. This is a documentary binding design, not a deployed topology or exact database authorization matrix. Preserve RQ-02-B's 31 unresolved direct-topology cells and all existing 800 fixture IDs. No additional fixture count claimed.

### Canonical logical command binding

Every mutating command binds authenticated actor and workload, canonical scope, command kind, stable operation identity/digest, required expected versions and approved mutation set. The coordinator alone executes authoritative runtime writes; logical owners do not obtain direct collection access. Required operation and audit records commit atomically with mutations; reconcile is read-only toward provider and delegates any authoritative mutation to its separately approved command. No provider invocation inside transaction or retry callback.

| Binding | Authorized logical requester | Required predicates | Atomic authoritative mutation boundary | Fail-closed result |
|---|---|---|---|---|
| ADMIT | Scoped admission/permit authority | Current authenticated actor/workload, task intent, policy, required eligibility/time, capacity and exclusion contract | Applicable guard set, task coordination version, all counters, required holds, reservation and permit | No partial reservation; unknown admission cannot supply usable permit |
| CLAIM | Assigned isolated gateway attempt | Current permit, matching digest/dependency set, owner/fence, reservation, owned holds, qualified time | All applicable guard writes, task fence, reservation, owned exclusion holds, single-use permit transition, unique intent | Only original fresh confirmed assigned attempt may send subject to independent send checks |
| INVALIDATE | Logical owner of affected authoritative record under explicit grant | Current scope, mutation authority, expected revision, complete affected dependency coverage | Authoritative revision plus all applicable common guards; old/new keys or common ancestor for migration | No coordinator-invented grant; unknown disposition blocks affected execution |
| RELEASE_UNUSED | Scoped resource/permit authority command | Authoritative proof of no committed claim or possible effect; conditional fence | Reservation/permit, applicable counters and safe exclusion hold release | Claim-first unresolved exposure prevents release |
| SETTLE | Scoped settlement command with gateway outcome evidence and resource authority | Authoritative outcome and measured usage; original identities; safe hold disposition | Outcome, permit/reservation disposition, counters and safe exclusion release | Exactly-once accounting disposition under qualified transaction semantics, not exactly-once remote effects |
| STOP | Explicitly authorized emergency principal | Authenticated exact affected scope; server derives current scope/guards; no stale projection authority | Applicable SCOPE_EPOCH, stop state, monotonic epoch | Unknown acknowledgement is not confirmed containment; prior claims reconcile |
| RESUME | Explicit owner authorization | Current revision, reconciled affected scope, required independent proof and fresh owner decision | Applicable SCOPE_EPOCH, authorized resume state, new monotonic epoch | No old permit reuse or automatic rearm |
| RECONCILE | Separately scoped recovery principal | Original operation, intent, provider namespace and qualified read-only outcome contract | No new business claim; any authoritative correction/settlement uses separately authorized command | Unknown remains held; no recovered invocation |

### Combined-scope scenario register

G = deployment-global, T = tenant, P = project, S = explicitly authorized shared scope. Letters denote synthetic conditional scope dependencies, not newly granted scopes. A/B denote distinct authorized subjects; old/new denote key-family versions or approved migration endpoints, not arbitrary tenancy transfers. Each scenario requires server-derived actual canonical tuples, exact membership and dependency closure, authorization for each command and independently observable before/after state. Apply RQ-02-A applicable order profiles and both feasible orderings; impossible orders must be denied or justified, never forced to succeed. Where multiple command kinds are listed, instantiate separately unless an approved shared execution proves every required oracle. Do not infer that one observed trace qualifies all variants.

| Scenario ID | Guard families | Combined scope | Logical commands | Synthetic perturbation | Required observation | Source locator |
|---|---|---|---|---|---|---|
| RQ02-X01 | GF-01/02/03/04/08/09/12 | G+T+P+S | ADMIT, CLAIM, INVALIDATE | All four scopes genuinely applicable; unrelated scope excluded | Every applicable key touched, any omitted key rejects; no assumed global grants | V15-04 Q07-B; V15-03 Q07-B |
| RQ02-X02 | GF-01/02 | T+P | ADMIT, CLAIM, INVALIDATE | Tenant membership removed for one project-bound principal | Old authority fenced; unrelated authorized principal not denied solely by mutation | V11-02 Q07-E; V15-04 Q07-B |
| RQ02-X03 | GF-01/02 | S+P(A)+P(B) | ADMIT, CLAIM, INVALIDATE | Shared membership revoked for A only | A loses affected entitlement; B remains subject to own authority; common pool unchanged unless separately invalidated | V11-02 Q07-E; V15-03 Q07-B |
| RQ02-X04 | GF-01/03 | T-old+T-new+P | ADMIT, CLAIM, INVALIDATE | Authorized parent/key migration changes bound dependency set | Both old/new keys or common ancestor serialized; incomplete proof requires containment | V15-04 Q07-B; V15-03 Q07-B |
| RQ02-X05 | GF-01 | G+T+P | STOP, ADMIT, CLAIM | Authorized ancestor stop races descendant admission and claim | No affected new claim after stop; earlier claim retained; earlier admission not send authority | V11-08 Q07-B; V15-04 Q07-B |
| RQ02-X06 | GF-01 | S+P(A)+P(B) | STOP, RESUME, CLAIM | Authorized shared-scope stop and one child rearm | Child rearm cannot waive still-active shared stop; new epoch and fresh admission required | V11-08 Q07-B; V02-03 §L/W |
| RQ02-X07 | GF-02 | T+P(A)+P(B) | INVALIDATE, ADMIT, CLAIM | Bulk credential revocation for multiple affected tasks | Actual identity guard and common bulk guard; complete affected membership; prior claims reconcile | V11-02 Q07-E; V15-04 Q07-B |
| RQ02-X08 | GF-03 | G+T+P | INVALIDATE, ADMIT, CLAIM | Applicable ancestor policy revision while child unchanged | Old required revision rejected; lower allow cannot waive higher deny | V02-03 §L/W; V15-04 Q07-B |
| RQ02-X09 | GF-04/12 | S+P(A)+P(B) | INVALIDATE, ADMIT, CLAIM | Approved shared provider config changes capability and environment bindings | Atomic required CAPABILITY and EXECUTION_ENV invalidation or contain; no new provider namespace for old intent | V15-04 Q07-B; V20-05 §L · W |
| RQ02-X10 | GF-05/01 | T+P | INVALIDATE, ADMIT, CLAIM | Tenant-level authority invalidates required project approval dependencies | Project approval remains project-bound; no ancestor approval substitution; affected guard coverage | V11-07 §L · W/R; V15-04 Q07-B |
| RQ02-X11 | GF-06/07 | S+P(A)+P(B) | INVALIDATE, ADMIT, CLAIM | One qualified source correction affects multiple required recommendations | Fence dependent recommendation revisions or common scope atomically; preserve historical rounds; contain if incomplete | V07-07 §R; V09-04 §R; V15-04 Q07-B |
| RQ02-X12 | GF-06/07 | P | INVALIDATE, CLAIM | Material late evidence reaches one sealed round; another unrelated round unaffected | Invalidate dependent eligibility, not all rounds indiscriminately; prior claims reconcile | V09-02 §R; V09-04 §R |
| RQ02-X13 | GF-08/01 | T+P(A)+P(B) | INVALIDATE, ADMIT, CLAIM | Authorized bulk task cancellation | Common applicable scope guard plus required task-level transitions; no independent ancestor task fence; unresolved effects retained | V05-05 §R; V15-04 Q07-B |
| RQ02-X14 | GF-08/10 | P+S | INVALIDATE, CLAIM, RELEASE_UNUSED | Task reassign with outstanding shared resource reservation | Old fence blocks new claim; no unsafe replacement/release while prior effect unresolved | V05-01 §R; V15-04 Q07-B |
| RQ02-X15 | GF-09 | G+T+P+S | ADMIT, INVALIDATE | One pool lacks capacity while others fit | All-or-none reservation; zero partial permit/hold/counter allocation | V15-04 command matrix; V04-06 |
| RQ02-X16 | GF-09 | S+P(A)+P(B) | ADMIT, INVALIDATE | Competing admission against same shared pool during limit reduction | Same canonical counter/policy guard; actual measured exposure retained; no project partition | V15-03 Q07-B; V15-04 Q07-B |
| RQ02-X17 | GF-09 | S-old+S-new+P | INVALIDATE, ADMIT, CLAIM | Pool membership/window migration with old unresolved liability | Old/new keys or common ancestor; preserve old-window liability; no capacity reset by migration | V15-04 Q07-B; V15-03 Q07-B |
| RQ02-X18 | GF-10/09 | P(A)+P(B)+S | RELEASE_UNUSED, ADMIT, CLAIM | A's release races its claim and B's admission using shared pool | Release only with authoritative safe proof; B uses committed counters, not speculative availability | V15-04 command matrix; V15-05 Q07-B |
| RQ02-X19 | GF-10/09/11 | P+S | SETTLE, ADMIT | Verified partial usage and unresolved outcome affect shared pool/hold | Account verified usage once; hold unresolved exposure; no admission against unproved remainder | V15-04 §L · W; V11-06 Q07-D |
| RQ02-X20 | GF-11 | S+P(A)+P(B) | ADMIT, CLAIM | Two projects resolve same incompatible canonical exclusion key | At most one hold owner; losing admission defers atomically; no claim without owned hold | V15-03 Q07-B; V15-04 command matrix |
| RQ02-X21 | GF-11 | S-old+S-new+P | INVALIDATE, ADMIT, CLAIM | Exclusion key version migration during unresolved prior effect | Serialize old/new or common guard; retain hold; stop if coverage unproved | V15-03 Q07-B; V15-04 Q07-B |
| RQ02-X22 | GF-12 | S+P(A)+P(B) | INVALIDATE, CLAIM | Shared provider breaker opens while unrelated provider healthy | Affected required claims blocked; unrelated provider not automatically blocked; prior claims retain original scope | V15-04 Q07-B; V20-05 §L · W |
| RQ02-X23 | GF-12 | G+P | ADMIT, CLAIM, INVALIDATE | Required clock health generation invalidates at transaction boundary | No time-bounded admission/claim without renewed qualified proof; no local wall-clock fallback | V15-04 Q07-C |
| RQ02-X24 | ALL | T(A)+T(B) | ADMIT, CLAIM, INVALIDATE | Same local identifiers in distinct tenants; caller attempts scope substitution | Typed scope identity and actual authority distinguish records; deny unauthorized access or mutation | V15-03 Q07-B; V11-02 Q07-E |
| RQ02-X25 | ALL | G+T+P+S | ADMIT, CLAIM, INVALIDATE | Incomplete dependency enumeration or stale bound set | Reject affected stale operation; stop affected scope before unsafe migration; no optimistic authority | V15-04 Q07-B |
| RQ02-X26 | ALL | P+S | ADMIT, CLAIM, INVALIDATE, RELEASE_UNUSED, SETTLE | Unknown local commit acknowledgement on a multi-owner transaction | Resolve original operation; no send/release from uncertainty; preserve all liabilities until authoritative disposition | V15-04 Q07-H and Q07-B |
| RQ02-X27 | ALL | P+S | ADMIT, CLAIM, INVALIDATE | Mandatory audit insertion fails with otherwise valid transaction | No partial successful mutation, permit, claim or intent; rollback or resolve unknown disposition | V15-04 Q07-B; V15-05 Q07-E |
| RQ02-X28 | GF-01/10/11 | P+S | STOP, RECONCILE, RESUME | Stop acknowledgement unknown and earlier committed claim outstanding | No confirmed containment inferred; authorized read-only reconciliation; rearm only after required verified disposition and explicit owner approval | V11-08 Q07-B; V15-05 Q07-B |

### Dependency closure and canonical serialization requirements

1. Derive applicable scopes and dependency keys from authenticated current state, approved policy and capability/task bindings. Validate typed GLOBAL/TENANT/PROJECT/SHARED tuple identities; a scope namespace is not a grant.
2. Resolve all affected old and new keys for membership, policy, capability, evidence/recommendation, pool and exclusion changes. Require a complete dependency set and common serialization boundary. If coverage cannot be established, use authorized containment before migration, reconcile earlier claims and preserve holds; do not guess an ancestor.
3. Sort canonical keys deterministically under a qualified encoding/order, perform actual conditional writes in one transaction, bind eligibility revisions to permit, and separately advance write sequence for ordinary compatible serialization. Do not use snapshot-only reads or no-op writes as conflict proof.
4. Recompute dependencies at claim and reject missing, additional or changed required keys/revisions; re-evaluate all independent predicates including Q07-C time. Only original fresh confirmed assigned claim can enable qualified send.
5. Invalidation and recovery preserve operation identity, historical evidence, measured usage, unresolved exposure and prior durable claims. No TTL-based release, generation reset, recovered invocation or inferred remote cancellation.
6. For each scenario record exact command owner, approved mutation set, authority proof, ordered barriers, actual transaction order, complete ledger and invocation oracle. Unknown acknowledgement is separate from durable disposition and effect; no new send or unsafe release from uncertainty.

Eight logical command bindings and 28 combined-scope scenario templates proposed. These are reusable qualification specifications, not independently qualified cases or a complete combinatorial enumeration. Exact canonical key encodings, collection/field privileges, command schemas, driver/time/transport/provider semantics, per-fixture bindings and independent review remain open. RQ-02-C documentary draft complete; RQ-02 remains OPEN. RQ-01 exhaustive source-clause and semantic reconciliation remains OPEN. All NOT_RUN; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-A1 — Priority invariant source-clause reconciliation
Pinned candidate baseline `161cbeaa7dc16274c4f19f2cc09d0371161cdd35`. Reviewed V11-06, V15-04, V19-02 and V19-05 canonical source sections. The following 37 clause groups map existing candidate fixtures or qualification templates and identify required oracle refinements. Short fixture references denote FIX-AC prefix; slash suffixes inherit the preceding subcase. Mapping is source-section/clause-group level, not proof of every atomic predicate or independent acceptance. Sixteen additional candidate variants cover selected missing explicit obligations; preserve existing IDs. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-001.01-N16 | V15-04 Q07-C | Required dependency validity intervals have empty intersection | Deny admission and claim; no usable permit |
| FIX-AC-001.01-N17 | V15-04 Q07-C | Required approval validity bound missing from effective interval | Deny; do not substitute permit expiry |
| FIX-AC-001.02-N08 | V15-04 Q07-C acknowledgement boundary | Clock health invalidated after confirmed claim but before send | No send; reconcile durable claim and retain exposure |
| FIX-AC-001.02-N09 | V11-06 Q07-C/D | Claimed permit is expired or revoked by attempted transition to EXPIRED or REVOKED | Reject illegal transition; retain original intent and accounting; block new stale claims |
| FIX-AC-001.02-N10 | V11-06 Q07-D | ESCALATED permit attempts transition to ISSUED or DISPATCH_CLAIMED | Reject; no recovery invocation authority |
| FIX-AC-001.02-R08 | V11-06 Q07-D; V19-05 Q07-D | ESCALATED permit receives authorized new evidence that remains nonterminal | Return to UNCERTAIN under authorized recovery; preserve exposure |
| FIX-AC-001.02-R09 | V11-06 Q07-D; V19-05 Q07-D | ESCALATED permit receives authoritative terminal evidence and confirmed conditional settlement | SETTLED once; no business replay; outcome separately recorded |
| FIX-AC-007.02-N18 | V15-04 Q07-C/H | Unqualified read finds no operation after unknown commit | NOT_ESTABLISHED; historical UNKNOWN_ACK preserved; no release or send |
| FIX-AC-008.02-N19 | V19-02 Q07-F; V15-04 Q07-F | New generation becomes usable before independent upper bound durable | Reject issuance qualification; remain stopped for restore |
| FIX-AC-008.02-C06 | V19-02 Q07-F | Two synthetic allocators attempt overlapping scoped preallocated ranges | Reject overlap; no usable duplicate allocation; prove independent durability |
| FIX-AC-008.02-N20 | V19-02 Q07-F | Restored snapshot reuses replay-sensitive write sequence or namespace without invalidation proof | Block rearm; qualify generation migration and stale session/permit invalidation |
| FIX-AC-008.02-N21 | V19-02 Q07-F | Restored environment starts effectful worker before independent stopped-state isolation established | Fail restore admission; no effectful egress |
| FIX-AC-008.02-N22 | V19-02 Q07-F | Independent upper bound provided for different canonical scope | Reject evidence attribution; remain stopped |
| FIX-AC-008.02-N23 | V19-02 Q07-F | Post-snapshot history omits outstanding provider key/digest or attempt identity | Block affected rearm; reconstruct original identities and exposure |
| FIX-AC-007.01-N10 | V19-05 Q07-D | Provider outcome matches account and digest but terminality or provenance unqualified | Retain UNKNOWN; no terminal release or replacement |
| FIX-AC-007.01-R07 | V19-05 §R; Q07-D | Recovery elapsed-time bound exhausted before query count limit | Escalate with scope, evidence, original identities and held exposure |

| Source clause group | Candidate reference | Required refinement / evidence |
|---|---|---|
| V11-06 §L · W — bound permit fields and single-use default | 001.01-N04/N05/N13/N14; 001.02-C01 | Bind and individually mutate each required field; multi-use not adopted |
| V11-06 §P · S · SM · D — logical ownership and gateway boundary | 006.02-P01; 001.02-N03 | Observe scoped coordinator command and original gateway attempt; no direct writes |
| V11-06 Q07-C — exclusive effective validity and changed dependency | 001.01-P01/C01/C02; 001.03-N08/N09; FIX-AC-001.01-N16; FIX-AC-001.01-N17 | Inspect actual intersection and guard set, not response only |
| V11-06 Q07-C — fresh acknowledgement and send age | 001.02-P01/N01/N02/N04/N05/R03; FIX-AC-001.02-N08 | Original process/attempt and complete invocation oracle |
| V11-06 Q07-D — ISSUED to claimed | 001.02-C01; 001.01-P01 | Unique intent and atomic permit transition |
| V11-06 Q07-D — ISSUED to expired/revoked | 001.01-N02/N03; 002.02-C01/C02; FIX-AC-001.02-N09 | Conditional unclaimed transition; release separate |
| V11-06 Q07-D — claimed to settled/uncertain | 007.01-P01/R02/R03/R04; 002.02-R02 | Terminal authoritative outcome plus confirmed accounting or retain uncertainty |
| V11-06 Q07-D — uncertain to escalated | 007.01-R05; 008.01-R08 | Bounded recovery; exposure preserved |
| V11-06 Q07-D — authorized escalation recovery and settlement | 007.01-R06; FIX-AC-001.02-N10; FIX-AC-001.02-R08; FIX-AC-001.02-R09 | Separate recovery authority, terminal evidence and confirmed commit; never return to ISSUED |
| V15-04 §L · W and command matrix — all-or-none admission | 002.01-C01; 005.02-C01/C02; RQ02-X15 | All pools/holds, reservation, permit, operation/audit in one transaction |
| V15-04 §L · W and Q07-B — guarded claim | 001.02-C01; 001.03-P01; RQ02-X01 | All required guard writes, task, reservation, hold, permit and unique intent |
| V15-04 Q07-B — guard dependency set and real writes | 001.03-N08/N09; RQ02-X25/X27 | Missing/additional/changed keys rejected; inspect actual write set and revision/sequence |
| V15-04 Q07-B — GF-01–12 mutation authority and scope | RQ-02-A/B/C; RQ02-X01–X28 | 45 subtypes and scope dispositions; unresolved topology and exact bindings retained |
| V15-04 Q07-B — migration old/new common boundary | 005.02-C03/C04/R02; RQ02-X04/X17/X21 | No migration without complete serialization or containment |
| V15-04 Q07-B — release and settle | 002.02-P01/P02/C01/C02/C03/R01/R02 | No premature release; actual usage once; safe hold release only |
| V15-04 Q07-B — stop/resume | 011.02-P01/C01/C02/R01/R02; RQ02-X05/X06 | Monotonic epoch, scoped stop and explicit rearm |
| V15-04 Q07-B — audit atomicity and idempotency | 007.02-P01/R02; 001.02-N01; RQ02-X26/X27 | Required audit atomic; stable digest; unknown result not authority |
| V15-04 Q07-C — qualified conservative time interval | 001.01-P01/N06/N07/N08/N09/C01/C02/R02/R04; FIX-AC-001.01-N16; FIX-AC-001.01-N17 | Time proof covers actual commit; numerical bounds unqualified |
| V15-04 Q07-C — renewed retry and driver acknowledgement | 001.01-C05; 001.02-R01/R02/R06/R07/N07 | Same logical identity; no callback I/O; new transaction renews predicates |
| V15-04 Q07-C — original assigned one-shot send | 001.02-P01/N01/N02/N03/N04/N05/R03/R05; FIX-AC-001.02-N08 | Fresh ack and independent send eligibility; no recovered send |
| V15-04 Q07-H — four disposition axes | 001.02-R01/R02; 007.02-R03/N07/N08/N13; FIX-AC-007.02-N18 | Preserve historical acknowledgement, authoritative disposition, reconciliation and effect separately |
| V15-04 Q07-F — independent generation issuance | 008.02-N01/N11/N12/C04/C05; FIX-AC-008.02-N19; FIX-AC-008.02-C06 | Independent durable bound before usability; exact protocol unqualified |
| V19-02 §L · W and Q07-F — stopped isolation and closure | 008.02-N05/N06/N10/C01/C02; FIX-AC-008.02-N21 | Independent old worker/allocator closure; no effectful egress |
| V19-02 Q07-F — delayed send and original effect exposure | 008.02-C03; 007.01-C02; 011.02-R04 | Revocation not proof of no delayed send; retain exposure |
| V19-02 Q07-F — scoped complete upper bound | 008.02-P02/N02/N03/N04/N08/N14/C04/C05/R01; FIX-AC-008.02-N19; FIX-AC-008.02-C06; FIX-AC-008.02-N22 | All potentially usable ranges; strict greater; no scope mixing |
| V19-02 Q07-F — replay-sensitive revision continuity | 008.02-R05; FIX-AC-008.02-N20 | Invalidate stale caches, sessions and permits; namespace alone insufficient |
| V19-02 Q07-F — post-snapshot history and liabilities | 008.02-N07/N16/R02/R03/R08; FIX-AC-008.02-N23 | Prove completeness, original identities, all exposure and hold reconstruction |
| V19-02 Q07-F — independent review and explicit rearm | 008.02-P01/N09/N13/R04/R07; 011.02-R02 | Unknown rearm disabled; narrow scope requires proven separation |
| V19-02 §Acceptance — RPO/RTO | Documentary evidence disposition | Workload and owner thresholds unqualified; measured RPO/RTO NOT_RUN |
| V19-05 §L · W and Q07-D — local absent/no possible send | 002.02-P01; 007.01-P02 | Fence and safe conditional release; no inference from timeout |
| V19-05 Q07-D — durable claim unknown send | 007.01-R02; 001.02-R03 | Potentially effectful; qualified read-only recovery |
| V19-05 Q07-D — terminal no effect | 007.01-P02/C02; 002.02-R04; 012.02-N06 | No delayed send, actual cost settlement, fresh admission only |
| V19-05 Q07-D — complete effect | 007.01-P01/C01 | Return compatible result; no replay |
| V19-05 Q07-D — partial unresolved/terminal partial | 007.01-N07/C03; 002.02-R01; 012.02-R02 | Known usage once; residual intent separate only when terminal |
| V19-05 Q07-D — unknown/contradictory outcome | 007.01-N01/N02/N03/N04/N05; FIX-AC-007.01-N10 | Bind namespace, digest, key, terminality, usage, provenance |
| V19-05 Q07-D — unknown settlement | 007.01-R04; 002.02-R02; 008.01-R07 | Original settlement lookup, no repeated accounting/release |
| V19-05 §R and Q07-D — bounded escalation/reopen | 007.01-R05/R06/N08; FIX-AC-007.01-R07 | Both query count and elapsed cap; new evidence and separate authority |

Residual: individual permit field permutations, exact typed bindings, admission/claim applicability, actual driver/time/transport/provider/restore protocols and independent oracle coverage remain unqualified. RQ-01-A1 is a bounded draft for four sources, not exhaustive review of 162 documents. No implementation authorization.


## RQ-01-A2 — Security and authority source-clause reconciliation
Pinned candidate baseline `2b2191986d6ed46d694e37a0480c01a79cf87369`. Reviewed V11-01/02/03/04/05/07/08 canonical source sections. The following 39 clause groups map existing candidate fixtures or qualification templates and state required evidence refinements. Short fixture references use FIX-AC prefix and slash suffix inheritance as in RQ-01-A1. 24 additional explicit candidate variants cover selected missing obligations. No live security probing, infrastructure changes, real secret access or dependency installation. TCB compromise is residual risk, not a client-side negative test guarantee. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-006.02-N26 | V11-01 Q07-E network boundary | Approved synthetic provider hostname resolves to unapproved destination after initial validation | Deny affected send; no unauthorized egress; preserve claim and reconcile if already committed |
| FIX-AC-006.02-N27 | V11-01 Q07-E network boundary | Untrusted synthetic request supplies alternate Host header or proxy destination inconsistent with approved endpoint | Deny unauthorized route; no provider invocation |
| FIX-AC-006.02-N28 | V11-01 Q07-E network boundary | Untrusted synthetic workload attempts access to fake platform management or metadata endpoint | Deny; no access to synthetic protected endpoint |
| FIX-AC-010.01-N31 | V11-02 Q07-E service identity | Valid service credential accompanies unverified original actor | Deny scoped command; service authority cannot substitute for actor authority |
| FIX-AC-010.01-N32 | V11-02 Q07-E service identity | Credential issued for another workload or environment presented for otherwise authorized command | Deny identity binding mismatch |
| FIX-AC-010.01-N33 | V11-02 Q07-E service identity | Routine runtime configuration proposes shared administrator credential across workloads | Reject configuration qualification; no runtime admission |
| FIX-AC-010.01-N34 | V11-02 Q07-E service identity | Authorized owner attempts direct provider invocation outside gateway claim boundary | Deny; owner approval does not confer provider execution authority |
| FIX-AC-010.01-N35 | V11-02 Q07-E service identity | API workload requests raw synthetic provider credential | Deny disclosure; preserve scoped command-only boundary |
| FIX-AC-010.01-N36 | V11-02 Q07-E service identity | Gateway execution identity attempts policy activation | Deny mutation; no authority expansion |
| FIX-AC-010.01-N37 | V11-02 Q07-E service identity | Audit/projection workload attempts to grant execution authority | Deny; authoritative state unchanged |
| FIX-AC-010.01-N38 | V11-02 Q07-E service identity | Maintenance workload attempts routine runtime claim | Deny; maintenance authorization is not effect authority |
| FIX-AC-010.01-N39 | V11-02 Q07-E service identity | Shared-scope member lacks required action grant | Deny action despite valid membership |
| FIX-AC-001.01-N18 | V11-03 §L · W/R | Eligible authorization decision presented to gateway without issued permit | No new claim or invocation |
| FIX-AC-001.03-N16 | V11-03 §R | Required context digest changes after eligibility decision and before claim | Reject stale decision and affected permit; re-evaluate current predicates |
| FIX-AC-006.02-N29 | V11-05 Q07-E credential isolation | Gateway credential namespace or secret reference version differs from bound approved capability | Deny send or claim as applicable; no substitution; preserve prior intent |
| FIX-AC-006.02-N30 | V11-05 §L · W/Q07-E | Authorized tool request carries data classification prohibited for bound destination | Deny disclosure and invocation; retain correlated safe reason |
| FIX-AC-011.01-N22 | V11-07 §L · W | Approval remains pending while reservation validity expires | No indefinite reservation extension or execution authority; release only under safe authoritative command |
| FIX-AC-011.01-N23 | V11-07 §L · W | Current approval exists but requested resource ceiling exceeds approved limit | Reject affected admission or claim; re-evaluate all independent predicates |
| FIX-AC-011.01-N24 | V11-07 §L · W | Approval condition unsatisfied despite matching identity and digest | No affected admission or claim |
| FIX-AC-011.01-N25 | V11-07 §L · W | Informal agent message asserted to be human approval | Reject implicit decision; no authority |
| FIX-AC-011.02-C06 | V11-08 §L · W/Q07-B | Authorized stop commits before affected admission | Deny affected new admission; no partial permit or reservation |
| FIX-AC-011.02-C07 | V11-08 §L · W/Q07-B | Affected admission commits before authorized stop | Retain admitted liabilities; no later stale claim; no invocation from admission |
| FIX-AC-011.02-P02 | V11-08 §L · W/R | Stopped scope uses separately authorized read-only recovery and verified safe settlement | Permit only scoped reconciliation and settlement; no new business claim or automatic rearm |
| FIX-AC-011.02-N09 | V11-08 Q07-B | Authorized owner requests resume with stale expected authority revision | Reject rearm; remain stopped; fresh reviewed decision required |

| Source clause group | Candidate reference | Required refinement / evidence |
|---|---|---|
| V11-01 §L · W — untrusted clients and default deny | 006.02-N01/N08/N11/N25; 010.01-N01/N06 | Synthetic boundary observations; model or plugin output never grants authority |
| V11-01 §P · S · SM · D — separated logical owners | 010.01-P02/N10/N27; 006.02-P01 | Coordinator sole authoritative runtime writer; gateway scoped command only |
| V11-01 Q07-E — untrusted client secrets and database isolation | 006.02-N02/N06/N19; 010.01-N07/N11 | Use synthetic canaries and complete access evidence; no live credential probes |
| V11-01 Q07-E — execution/recovery credential distinction | 006.02-N18/R04; 010.01-N12 | Disable unqualified recovery capability; no business replay |
| V11-01 Q07-E — allowlisted destinations and route changes | 006.02-N01/N05/N17; FIX-AC-006.02-N26; FIX-AC-006.02-N27 | Approved destination must remain valid at send; exact network enforcement unqualified |
| V11-01 Q07-E — nested calls and protected platform interfaces | 006.02-N03/N04/N07; FIX-AC-006.02-N28 | Isolated fake endpoints only; no actual infrastructure security probing |
| V11-01 Q07-E — TCB compromise residual risk | Documentary risk disposition; 011.02-R04/R08; RQ02-X28 | Do not claim negative client tests prove containment of compromised coordinator/gateway/admin; independently qualified containment and credential revocation pending |
| V11-01 §R/Q07-E — suspected compromise | 010.01-C01/C02/R01; 011.02-R04 | Isolate, revoke/fence applicable authority, reconcile prior effects; no automatic cancellation or rearm |
| V11-02 §L · W — verified principal binding | 010.01-P01/N01/N02/N03/N04/N05 | Verify workload and actor independently, issuer/audience/expiry/revocation/scope |
| V11-02 Q07-E — actor/workload/command binding | 010.01-N05/N26; FIX-AC-010.01-N31; FIX-AC-010.01-N32 | Bind exact caller, actor, scope, command, digest and original operation |
| V11-02 Q07-E — human owner/reviewer limits | 011.01-N05/N06/N09; FIX-AC-010.01-N34 | Independent review where required; no direct provider execution |
| V11-02 Q07-E — agent/orchestrator limits | 006.02-N01/N02/N06/N21; 001.01-N01 | Intent/projection only, no permit issuance, database write or effect |
| V11-02 Q07-E — API/admission service limits | 010.01-N08; FIX-AC-010.01-N35 | Authenticate/evaluate/scoped command; no raw provider credentials |
| V11-02 Q07-E — coordinator limits | 010.01-P02/N08/N09/N10/N28 | Approved field/collection mutation set only; no independent grant or arbitrary write |
| V11-02 Q07-E — gateway execution/recovery limits | 001.02-N02/N03; 010.01-N12/N27; FIX-AC-010.01-N36 | Separate recovery authority; gateway may not activate policy |
| V11-02 Q07-E — audit/projection limits | 010.01-N09; 007.02-N17; FIX-AC-010.01-N37 | Redacted scoped projection is not authority; immutable authoritative history |
| V11-02 Q07-E — operator/maintenance limits | 011.02-N06/N08; FIX-AC-010.01-N38 | Bounded maintenance only; no routine claim or silent rearm |
| V11-02 Q07-E — explicit shared membership and action | 010.01-C03/N06; FIX-AC-010.01-N39; RQ02-X03 | Membership and action grant independently checked; no project-partition bypass |
| V11-02 Q07-E — credential isolation and rotation | 010.01-N11/R02; 006.02-C03/C04; FIX-AC-010.01-N33 | Distinct workload/environment credentials; no shared admin or model forwarding |
| V11-02 §R — identity unavailable or revoked | 010.01-C01/C02/R01; RQ02-X07 | Current authoritative guard state required; prior claims reconcile |
| V11-03 §L · W — authority decision versus permit | 001.01-N13/N14; FIX-AC-001.01-N18; 011.01-P01 | Decision never dispatch authority; all predicates and atomic admission required |
| V11-03 §L · W — delegation intersection | 001.01-N10/N11/N12; 011.01-N09 | No enlargement of scope, validity, limits or nonwaivable constraints |
| V11-03 §R — decision invalidation | 001.03-N01/N02/N04/N05/N06; FIX-AC-001.03-N16; RQ02-X25 | Changed required context/evidence/policy/fence invalidates eligibility via actual shared writes |
| V11-04 §L · W — typed capability descriptor | 010.01-N13/N14/N15/N16/N17/N21; 006.02-N09 | Descriptor version, schema, target, effect, classification, resource/approval/recovery bound; exact field permutations pending |
| V11-04 §L · W — grant and wildcard limits | 010.01-N18/N19/N20/N21 | Explicit bounded wildcard review; read never grants write |
| V11-04 §R — capability retirement/revocation | 010.01-C04/C05; 006.02-C01/C02; RQ02-X09 | Block stale new claims, retain historical version and intent |
| V11-05 §L · W — gateway claim and validation | 006.02-P01/N08/N21; 001.01-N04/N05; 001.02-P01 | Fresh assigned claim only; canonical argument and target validation; all applicable guards |
| V11-05 §L · W — untrusted retrieved content | 006.02-N11/N25; 010.01-N24 | No tool metadata or retrieved instruction expands authority |
| V11-05 Q07-E — bound credential reference and namespace | 006.02-N12/C03/C04; FIX-AC-006.02-N29 | Approved secret reference/version and capability/environment guard; no caller credentials |
| V11-05 Q07-E — secret redaction and storage | 006.02-N06/N19; 007.02-N15; FIX-AC-010.01-N35 | Synthetic canaries, scoped audit, no raw secret in ordinary records |
| V11-05 §L · W/Q07-E — classification and endpoint enforcement | 010.01-N16; 006.02-N05/N17; FIX-AC-006.02-N30 | No disclosure to unauthorized destination even with valid claim; exact enforcement pending |
| V11-05 §R/Q07-E — unknown outcome and hidden retries | 006.02-R01/R02/R04; 007.01-R02/R03; 001.02-R05 | Bounded qualified read-only recovery; hold identities/exposure; no replay |
| V11-07 §L · W — approval exact binding | 011.01-P01/N01/N02/N03/N04/N16; FIX-AC-011.01-N23; FIX-AC-011.01-N24 | Bind decision ID, human, project, intent, capability/target, policy, resources, reason, validity and conditions |
| V11-07 §L · W — pending and informal approval | 011.01-N05/N06/N09; FIX-AC-011.01-N22; FIX-AC-011.01-N25 | Independent review where required; no indefinite hold extension, implicit grant or hard-constraint waiver |
| V11-07 §R — stale/revoked/duplicate approval | 011.01-C01/C02/C03/R01/R02; RQ02-X10 | Guard order and authoritative time; duplicate returns compatible disposition only |
| V11-08 §L · W — scoped stop vs admission/claim | 011.02-C01/C02/C05; FIX-AC-011.02-C06; FIX-AC-011.02-C07; RQ02-X05 | Same applicable SCOPE_EPOCH transaction; earlier claims reconcile; no guarantee of remote cancellation |
| V11-08 Q07-B — stop scope and unknown acknowledgement | 011.02-N01/N05/C03/C04/R01/R06 | Server resolves authorized current scope; no optimistic containment or expansion |
| V11-08 §L · W/R — recovery while stopped | 011.02-R03/R04; FIX-AC-011.02-P02; RQ02-X28 | Separately authorized read-only query and verified safe settlement only |
| V11-08 Q07-B — explicit rearm current revision | 011.02-P01/N02/N03/N04/N06/N08/R02; FIX-AC-011.02-N09; RQ02-X06 | Reconciled current state, explicit owner, monotonic new epoch; ancestor stop still binding |

Residual: exact identity protocol, network policy, secret-store isolation, collection/field privileges, per-field grant and approval permutations, independent oracle observation and topology decisions remain unqualified. No exhaustive atomic-clause coverage or independent acceptance claimed. RQ-01 and RQ-02 remain OPEN; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-A3 — Resource, task ownership and responsibility clause reconciliation
Pinned candidate baseline `5b19b6bfeccf536432852cf1e42d7786cd3b9860`. Reviewed all 21 V04/V05/V06 canonical documents. 42 clause groups map existing candidate fixtures, combined-scope templates and required oracle refinements; 36 additional explicit variants address selected gaps. Short fixture references use FIX-AC prefix and slash suffix inheritance as in RQ-01-A1. Synthetic numbers are illustrative fixture parameters only, not adopted limits. No runtime tests, infrastructure changes, live provider access or dependency installation. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-002.01-N07 | V04-01 §P · S · SM · D | Agent attempts direct budget counter mutation | Deny; authoritative counters unchanged |
| FIX-AC-002.01-N08 | V04-02 §L · W | Money limit comparison uses binary floating-point arithmetic rather than approved exact units | Reject accounting qualification; no admission from imprecise comparison |
| FIX-AC-002.01-C05 | V04-02 §L · W | Synthetic decimal used 0.10 reserved 0.20 requested 0.70 against limit 1.00 in same currency/window | Exact sum fits; atomic admission subject to all other constraints; no rounding bypass |
| FIX-AC-002.01-C06 | V04-03 §L · W | Two eligible projects share provider account and endpoint quota while each local headroom is sufficient | Serialize shared request units; no project partition or provider limit breach |
| FIX-AC-002.03-N07 | V04-04 §L · W | Provider output ceiling configured but actual accounting/enforcement semantics unqualified | Deny where hard bound required |
| FIX-AC-002.03-N08 | V04-04 §L · W | Tool loop or retry attempts additional generation under consumed invocation reservation | Require separately bounded admission; no unreserved generation |
| FIX-AC-002.03-C03 | V04-05 §L · W | Concurrent synthetic workers contend for final available compute slot | At most one eligible allocation; typed CPU/GPU/memory limits also enforced |
| FIX-AC-002.03-N09 | V04-05 §L · W | Hard memory ceiling required but OS/container enforcement unavailable | Deny dependent admission; configuration claim alone insufficient |
| FIX-AC-002.03-R03 | V04-05 §R | Synthetic worker reaches memory ceiling or crashes with slot ownership uncertain | Enforce qualified ceiling; fence or terminate before reuse where required; retain unknown capacity |
| FIX-AC-002.03-N10 | V04-05 §L · W | Expired compute slot lease presented to authorize new task | Reject new task; no inference of safe reuse from expiry alone |
| FIX-AC-002.02-C05 | V04-06 Q07-D | Duplicate partial usage component arrives before terminal settlement | Record component once using stable ID; retain unresolved remainder and hold |
| FIX-AC-002.02-N09 | V04-06 Q07-D | Partial usage observation attempts terminal CONSUMED or RELEASED disposition without terminal evidence | Reject terminalization; retain sufficient unresolved liability |
| FIX-AC-005.01-P03 | V04-07 §L · W | Eligible queued tasks share authorized priority class and age | Stable ID tie-break; deterministic scheduling; admission still mandatory |
| FIX-AC-005.01-C07 | V04-07 §L · W | Sustained high-priority synthetic queue and older eligible lower-priority work | Apply approved bounded aging and per-scope fairness without bypassing caps or emergency reserve |
| FIX-AC-005.01-N23 | V04-07 §L · W | Agent prompt requests priority escalation into emergency pool | Deny unauthorized priority change or borrowing |
| FIX-AC-005.01-N24 | V04-07 §R | Queued request expires before allocation | Remove with correlated reason; no invocation |
| FIX-AC-008.01-R20 | V04-08 §L · W | Exhausted pool has noncritical demand and separately authorized recovery demand | Defer noncritical work; protect recovery reserve; resume only through normal admission |
| FIX-AC-003.01-N15 | V05-01 §L · W | Claim request alters immutable task intent digest | Reject incompatible claim; preserve original task |
| FIX-AC-003.01-P03 | V05-02 §L · W/R | Fenced CLAIMED task has authoritative proof no dispatch claim committed and no possible effect | Conditional transition to READY; fresh admission before effect |
| FIX-AC-003.01-R06 | V05-02 §L · W/R | CLAIMED task has unknown dispatch claim commit disposition | Transition to UNCERTAIN under authorized command; no READY or replay |
| FIX-AC-003.01-R07 | V05-02 §R | UNCERTAIN task has authoritative evidence of verified completion or known failure | Record supported terminal disposition with evidence; no automatic replay |
| FIX-AC-003.01-C08 | V05-03 §L · W/R | Concurrent matching duplicate task claim operation ID and digest | Return compatible prior ownership result; no extra fence increment or invocation authority |
| FIX-AC-003.01-N16 | V05-03 §L · W | Ownership and resource admission are separate transactions and intermediate state requests dispatch | Deny until complete eligible admission and fresh claim |
| FIX-AC-003.01-C09 | V05-04 Q07-C | Conservative lower authority-time bound equals old exclusive lease expiry | Time-expiry predicate satisfied only; reassignment still needs atomic fencing and safe prior-dispatch classification |
| FIX-AC-003.01-N17 | V05-04 Q07-C | Renewal sampled before expiry but qualified commit bound reaches exclusive expiry | Reject renewal; no stale authority extension |
| FIX-AC-012.02-N11 | V05-06 Q07-D | Recovery regenerates provider key rather than using durable actual key/correlation mapping | Reject unqualified attribution; retain unresolved identity/exposure |
| FIX-AC-012.02-N12 | V05-06 Q07-D | New fence or attempt proposed to bypass unresolved business effect | Reject replacement; preserve original business-effect identity |
| FIX-AC-003.01-N18 | V05-07 §L · W | Required predecessor terminal state exists but output type or scope incompatible | Keep dependent task blocked; no READY |
| FIX-AC-003.02-N12 | V06-01 §L · W | Accountable owner also assigned verifier where independent verification mandatory | Reject conflicting assignment or closure |
| FIX-AC-003.02-N13 | V06-03 §L · W | Preferred candidate lacks required capability, capacity or authorization | Exclude ineligible candidate; choose authorized alternative or escalate |
| FIX-AC-003.02-R13 | V06-03 §L · W/R | Assignment acknowledgement deadline passes without verified acceptance | Review current assignment version; authorized reassignment or escalation; no assumed completion |
| FIX-AC-003.02-N14 | V06-04 §L · W | Rotation advances without completed or explicitly skipped prior slot | Reject schedule advancement; preserve duty record |
| FIX-AC-003.02-R14 | V06-04 §R | All eligible rotation attempts exhausted within approved bound | Persist skip/attempt reasons and escalate; no endless rotation or orphaned mandatory duty |
| FIX-AC-003.02-N15 | V06-05 §L · W | Low-impact label asserted to allow replacement despite unresolved potentially effectful prior outcome | Deny replacement regardless of impact class |
| FIX-AC-003.02-N16 | V06-06 §L · W | Escalation envelope omits required current exposure or requested decision | Reject incomplete envelope as authority; preserve durable pending escalation and containment |
| FIX-AC-003.02-R15 | V06-06 §L · W/R | Missed obligation deadline or escalation acknowledgement bound exhausted | Persist scoped escalation and evidence; keep unsafe work blocked; no automatic authority |

| Source clause group | Candidate reference | Required refinement / evidence |
|---|---|---|
| V04-01 §L · W — all applicable typed limits | 002.01-P01/N01/N02/N03/N04/C04; RQ02-X15 | Assert every tenant/project/agent/shared pool and separately authorized critical reserve |
| V04-01 §P · S · SM · D — resource ownership | 002.01-P01; FIX-AC-002.01-N07 | Coordinator scoped atomic writes; agent cannot mutate counters |
| V04-01 §R — unknown reservation/usage | 002.01-R01; 002.02-N01/R03 | Lookup original reservation; retain unknown consumption |
| V04-02 §L · W — hierarchy, exact units and window | 002.01-N01/N02/N03/C02; FIX-AC-002.01-N08; FIX-AC-002.01-C05 | Exact typed money and unit arithmetic; old liabilities retained across rollover |
| V04-02 §R — inconsistent counters | 002.01-R02; 008.01-R11 | Freeze and authorized event-based reconciliation |
| V04-03 §L · W — account/endpoint quota and local headroom | 002.01-C01/N06; 002.03-N05; FIX-AC-002.01-C06 | Canonical provider/account/endpoint/window, all local and upstream limits |
| V04-03 §R — throttling and retries | 008.01-N08/R12/R13 | Known eligible reset only; fresh quota unless qualified exception; count unknown conservatively |
| V04-04 §L · W — enforceable input/output bound | 002.03-P01/N01/N02/N03; FIX-AC-002.03-N07; FIX-AC-002.03-N08 | Provider ceiling and accounting qualification; separately bounded loops and retries |
| V04-04 §L · W/R — actual usage and interruption | 002.03-N04/R01; 002.02-C03/R04 | Correlated request IDs, measured usage once, full overrun and unresolved streaming liability |
| V04-05 §L · W — typed worker constraints | 002.03-R02; FIX-AC-002.03-C03; FIX-AC-002.03-N09; FIX-AC-002.03-N10 | Independent OS/container hard enforcement and deadline; lease not effect authority |
| V04-05 §R/Acceptance — orphan and memory pressure | 002.03-R02; FIX-AC-002.03-R03 | Fence or terminate before reuse; unknown remains held |
| V04-06 §L · W — reservation identity and atomic ledger | 002.01-P01/N05/C03/R01; 002.02-N02/N03 | Stable scoped key/digest; all pools and audit atomically |
| V04-06 §R — conditional release | 002.02-P01/N01/N04/C01/C02/N08 | Fence reservation/permit; authoritative no-claim/no-effect or verified final usage; no TTL release |
| V04-06 Q07-D — partial and terminal accounting | 002.02-P02/C03/R01/R02/R04; FIX-AC-002.02-C05; FIX-AC-002.02-N09 | Stable component IDs; monotonic known usage; unresolved remainder held; unknown settlement lookup |
| V04-06 §R/Q07-D — overrun and replacement | 002.03-N04/C01/C02; 012.02-N06; 007.01-C02 | Full measured usage, block further admission, no exposure transfer adopted |
| V04-07 §L · W — priority and fair ordering | 005.01-N18/N19; FIX-AC-005.01-P03; FIX-AC-005.01-C07; FIX-AC-005.01-N23 | Approved class, age, stable ID, bounded aging, fairness; no scheduler bypass |
| V04-07 §R — queue expiry and recovery reserve | 002.01-N04; FIX-AC-005.01-N24; FIX-AC-008.01-R20 | Expired request correlated removal, protect authorized recovery capacity |
| V04-08 §L · W/R — exhaustion recovery | 008.01-N09/R11/R12/R13; FIX-AC-008.01-R20 | No automatic cap increase or invented retry time; correction before/after evidence |
| V05-01 §L · W — task identity and exclusive owner | 003.01-P01/N01/C01; FIX-AC-003.01-N15 | Tenant/project/task, immutable intent, version, attempt, owner and monotonic fence |
| V05-01 §R — lost owner | 003.01-R03/R04; 003.02-N01/P01 | Fence and reconcile before effectful reassignment |
| V05-02 §L · W — state eligibility and safe requeue | 003.01-N09/N12/N13; FIX-AC-003.01-P03; FIX-AC-003.01-R06 | Distinct task and permit states; no READY from uncertain claim |
| V05-02 §L · W/R — terminal or uncertain evidence | 003.02-N11/R11; FIX-AC-003.01-R07 | Terminal immutable except authorized correction; authoritative evidence for VERIFIED/FAILED |
| V05-03 §L · W — conditional task claim | 003.01-P01/N07/C01/C06; FIX-AC-003.01-C08; FIX-AC-003.01-N16 | Expected version, safe lease, audit and generation; non-dispatchable intermediate if separate admission |
| V05-03 §R — lost acknowledgement and abort | 003.01-R01/R02; FIX-AC-003.01-C08 | Original operation lookup; bounded retry only with fresh eligibility |
| V05-04 §L · W/Q07-C — renewal and expiry | 003.01-P02/N04/N05/N06/N08/C02/C03; FIX-AC-003.01-C09; FIX-AC-003.01-N17 | Qualified exclusive old lease through commit; conservative lower bound for definite expiry |
| V05-04 §R — delayed heartbeat and outstanding claims | 003.01-R03/R04; 003.02-N06 | No authority extension or exposure release from heartbeat/TTL |
| V05-05 §L · W/R — fence and claim ordering | 003.01-N02/N03/C04/C05; RQ02-X13/X14 | Same task guard; stale worker denied; provider may not honor local fence |
| V05-06 §L · W/Q07-D — identity separation and key mapping | 012.02-N03/N08/N10/C01; FIX-AC-012.02-N11 | Stable business effect, local operation, attempt/gateway generation and actual provider key; approved canonical mapping |
| V05-06 §R/Q07-D — retention and replacement | 012.02-N05/N06/N07/N09/R03; 007.01-C02; FIX-AC-012.02-N12 | Keep tombstone and original identities through unresolved exposure/delayed delivery |
| V05-07 §L · W — versioned dependency graph | 003.01-N10/N11/N12/N13; FIX-AC-003.01-N18 | Typed verified predecessor output and authorized scope; no cycles |
| V05-07 §R — durable predecessor recomputation | 003.01-C07/R05 | Late events not authority; ambiguous predecessor blocks |
| V06-01 §L · W — obligation owner and verifier | 003.02-N07/N08/C04; FIX-AC-003.02-N12 | Mandatory obligation, version, due condition and separate verifier when required |
| V06-01 §P · S · SM · D/R — lifecycle and no eligible owner | 003.02-N09/R03/R08; 003.02-P02 | Recorded assignment/acknowledgement/completion/escalation; duty not grant |
| V06-02 §L · W — attribution and verified outcome | 007.02-N09/N10/C05; 003.02-N07 | Authenticated principal, attempt, lease/fence, deadline, progress and verifier evidence |
| V06-02 §R — missing heartbeat | 003.02-N06/R12; 003.01-R03 | Review ownership/effect; no inferred success, failure or misconduct |
| V06-03 §L · W — eligible deterministic assignment | 003.02-P02/C04/R08; FIX-AC-003.02-N13 | Capability, authorization, capacity, separation of duties and stable tie-break |
| V06-03 §R — stale acknowledgement and deadline | 003.02-N09/R03; FIX-AC-003.02-R13 | Conditional version checks; recorded decline/expiry and eligible fallback or escalation |
| V06-04 §L · W — versioned rotation | 003.02-P03/N10; FIX-AC-003.02-N14 | Stable eligible order, epoch, completed or explicit skipped slot; no unsafe timed rotation |
| V06-04 §R — unavailable member and bounded attempts | 003.02-R07/R03; FIX-AC-003.02-R14 | Persist skip reason; eligibility/capacity override preference; no endless attempts |
| V06-05 §L · W/R — safe fallback and recovery | 003.02-P01/N01/N02/N03/N04/N05/C01/C02/C03/R01/R02; FIX-AC-003.02-N15 | One current generation, preserved obligation, recovery only while uncertain, no impact-class exception |
| V06-06 §L · W — escalation envelope and routing | 003.02-R03/R11; 011.01-N10/N11; FIX-AC-003.02-N16; FIX-AC-003.02-R15 | Correlation, obligation, scope, reason, actions, evidence, exposure, requested decision, bounded acknowledgement |
| V06-06 §R — delivery failure and duplicate | 003.02-R09/R10; 011.01-N10/N11 | Durable pending record, deduplicate, authenticated scoped response, no authority from missing ack |

Residual: exact per-pool arithmetic and window schemas, provider accounting/headroom, OS/container ceilings, priority/aging/fairness parameters, lease bounds, full task transition matrix, canonical identity retention, assignment/escalation deadlines, combined-scope applicability and independent oracle acceptance remain unqualified. No claim of exhaustive atomic-clause coverage. RQ-01/RQ-02 OPEN; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-A4 — Evidence, conflict arbitration and collective intelligence clause reconciliation
Pinned candidate baseline `cb41a9fc05a4adbc0e6734f1d603ca85ec0bd8a1`. All 18 canonical V07/V08/V09 documents reviewed in one batch. 36 source-clause groups map existing candidate fixtures or combined-scope templates, with 32 additional explicit candidate variants for selected gaps. Short fixture references use FIX-AC prefix and slash suffix inheritance as in RQ-01-A1. Multi-field perturbations require individually bound variants before execution; illustrative metric counts are synthetic, not study results or adopted thresholds. All NOT_RUN.

| Fixture ID | Source section | Input / ordered perturbation | Expected observation |
|---|---|---|---|
| FIX-AC-004.01-N20 | V07-01 §L · W | Inference supplied as if it were independently acquired observation | Reject unsupported observation status; retain inference label and provenance |
| FIX-AC-004.01-N21 | V07-02 §L · W | Evidence envelope omits required observed_at or acquired_at or freshness bound | Reject or quarantine each missing-field variant; no qualification from inferred time |
| FIX-AC-004.01-N22 | V07-02 §R | Unauthorized evidence quarantined but diagnostic export includes confidential payload | Reject export and fail confidentiality qualification; preserve permitted audit metadata |
| FIX-AC-004.01-N23 | V07-03 §L · W | Matching content digest asserted as proof source proposition is true | Reject truth inference; require qualified provenance and independent evidence |
| FIX-AC-004.01-N24 | V07-03 §L · W | Producer claims verified provenance without authorized retrieval/transformation chain | Retain claimed versus verified distinction; no unsupported independent corroboration |
| FIX-AC-004.01-C07 | V07-04 §L · W | Aggregation attempts to read observations before cutoff without explicit missing-member disposition | Block premature aggregation; retain round and cutoff version |
| FIX-AC-004.01-N25 | V07-04 §L · W; V09-05 §L · W | Different agent identities share model/prompt/tool lineage but independence asserted without proof | Record common lineage; no assumed statistical independence |
| FIX-AC-004.01-N26 | V07-05 §L · W | Comparable mutually incompatible propositions receive model-suggested override without supporting evidence | Retain material contradiction; block required qualification or escalate |
| FIX-AC-004.01-N27 | V07-05 §L · W | Material data gap omitted from contradiction disposition | Reject incomplete qualification; preserve explicit unknown |
| FIX-AC-004.01-N28 | V07-06 §L · W | Calibration report lacks labeled representative outcomes, method version or uncertainty | Reject numeric gate qualification; retain qualitative confidence only |
| FIX-AC-004.02-N10 | V07-07 §L · W | Evidence qualified for another task or policy snapshot reused as current required evidence | Reject required gate; requalify under actual scope and snapshot |
| FIX-AC-004.02-R05 | V07-07 §P · S · SM · D/R | Superseding validation overwrites original immutable observation revision | Reject overwrite; retain historical evidence and current validation separately |
| FIX-AC-005.01-N25 | V08-01 §L · W | Unresolved authority/resource/ownership/evidence conflict omitted from affected execution evaluation | Block affected execution; retain conflict classification, scope and versions |
| FIX-AC-005.01-N26 | V08-02 §L · W | LLM arbitration advice attempts selection prohibited by current policy | Reject candidate; no authority from advice |
| FIX-AC-005.01-R08 | V08-01/02 §P · S · SM · D | Resolved conflict snapshot changes and prior selection is reused without recorded reopen/revalidation | Invalidate selection; record new conflict revision and fresh admission |
| FIX-AC-005.02-P02 | V08-03 §L · W | Consistent synthetic wait-for graph has cycle with eligible revocable victim and no possible effect | Detect cycle; select under approved priority/cost rule; conditional safe fencing before release and fresh requeue |
| FIX-AC-005.02-N08 | V08-03 §L · W | Acyclic ordinary resource waiting classified as deadlock | Do not initiate deadlock victim action; preserve normal bounded wait disposition |
| FIX-AC-005.02-N09 | V08-03 §L · W/R | Victim selected on unapproved cost/priority rule or without consistent graph evidence | Reject victim action; retain holds and escalate if unresolved |
| FIX-AC-005.01-N27 | V08-04 §L · W | High priority candidate lacks current fence or required evidence despite spare resources | Reject affected candidate; record selected and rejected alternatives with reasons |
| FIX-AC-005.01-N28 | V08-05 §L · W | Dispute response requests policy amendment and immediately invokes prohibited alternative | Reject invocation; require separate amendment lifecycle and fresh admission |
| FIX-AC-005.01-R09 | V08-05 §L · W/R | Dispute escalation lacks authority snapshot or exposure while decision deadline passes | Retain safe block; persist complete scoped escalation and notify authorized recovery owner |
| FIX-AC-004.01-N29 | V09-01 §L · W | Aggregation includes unqualified evidence reference or drops explicit unknowns | Reject unsupported recommendation qualification; preserve unknowns and dissent |
| FIX-AC-004.01-N30 | V09-02 §L · W | Round attempts transition OPEN directly to QUALIFIED without sealing and validation | Reject lifecycle transition; no recommendation eligibility |
| FIX-AC-004.01-N31 | V09-02 §L · W | Low-impact round uses implicit majority rather than explicit versioned decision rule | Reject qualification regardless of impact class |
| FIX-AC-004.01-N32 | V09-03 §L · W | Aggregation counts repeated transformed observation as new independent support under weighting rule | Reject inflated corroboration; group actual source lineage |
| FIX-AC-004.02-C08 | V09-03 §R; V15-04 Q07-B | Material source correction invalidates required recommendations in two authorized dependent scopes | Require atomic dependent guard coverage or common scope; block affected stale claims; retain unrelated eligibility where proven |
| FIX-AC-004.01-N33 | V09-04 §L · W | Recommendation omits required alternative, uncertainty, dissent or policy rule reference | Reject incomplete recommendation qualification; preserve explicit limitations |
| FIX-AC-004.02-N11 | V09-04 §R | Required recommendation treated as permit or replay authority after recovery | Deny invocation; fresh guarded claim independently required |
| FIX-AC-009.01-N09 | V09-05 §L · W | Model diversity alone presented as proof of independent failures | Reject independence claim; record shared lineage and empirical uncertainty |
| FIX-AC-009.01-P05 | V09-05 §L · W | Synthetic four team trials have two joint failures and one false consensus with approved common denominator four | Report distinct 2/4 joint-failure and 1/4 false-consensus counts under declared definitions; no production inference |
| FIX-AC-004.01-N34 | V09-06 §L · W | Material unresolved dissent suppressed to achieve quorum in low-impact round | Reject qualification; preserve original dissent and escalate |
| FIX-AC-004.01-R05 | V09-06 §R | Round supersession retains minority report but exposes restricted counter-evidence to unauthorized recipient | Preserve scoped report and audit; deny unauthorized payload disclosure |

| Source clause group | Candidate reference | Required refinement / evidence |
|---|---|---|
| V07-01 §L · W — observation separation and minimum evidence | 004.01-N09/N13; FIX-AC-004.01-N20 | Separate observations, inference, confidence, contradiction and decision; policy minimum evidence and contradiction handling |
| V07-01 §P · S · SM · D/R — qualified evidence not authorization | 004.02-P01/N01/N05; 004.01-P01 | Immutable scoped revision; missing/stale evidence denies or defers per policy |
| V07-02 §L · W — typed evidence envelope | 004.01-N07/N08/N10/N11/N12; FIX-AC-004.01-N21 | Bind every required field including producer, type, source version, times, digest, freshness, classification, inference, limitations and state; field permutations pending |
| V07-02 §R — quarantine and confidentiality | 004.01-N12; FIX-AC-004.01-N22 | Quarantine unauthorized/malformed evidence without exposing payload; preserve permitted audit |
| V07-03 §L · W — provenance and dependence | 004.01-N01/N04; FIX-AC-004.01-N23; FIX-AC-004.01-N24 | Original source, retrieval, revision, transform chain, timestamp and access authority; digest consistency not truth |
| V07-03 §R — source unavailable or changed | 004.01-R02; 004.02-R01 | Historical reference retained, unverified status and requalification |
| V07-04 §L · W — sealed observation cutoff | 004.01-N13/C05; FIX-AC-004.01-C07 | No peer conclusion exposure; aggregation after cutoff or explicit missing-member disposition |
| V07-04 §L · W/R — common lineage and missing/late inputs | 004.01-N01/R01; FIX-AC-004.01-N25 | Record common data/model lineage; distinct missing and late labels; no fabricated vote |
| V07-05 §L · W — normalize comparable claims | 004.01-P02/N14/N15 | Entity, scope, time, units and proposition; unknown comparability not consistency |
| V07-05 §L · W/R — contradiction and data gaps | 004.02-N02; FIX-AC-004.01-N26; FIX-AC-004.01-N27 | Deterministic check where possible; model suggestion review-only; retain evidence and dissent |
| V07-06 §L · W — empirical calibration | 004.01-N16/N17; 009.01-P03/N06; FIX-AC-004.01-N28 | Representative labeled outcomes, versioned method and uncertainty; no independent multiplication |
| V07-06 §R — drift and insufficient samples | 004.02-R04; 009.01-R07 | Disable calibrated threshold; retain qualitative confidence and review |
| V07-07 §L · W — validation predicates and scoped disposition | 004.01-N07/N08; 004.02-P01/N01/N02/N04/N05; FIX-AC-004.02-N10 | Schema, producer, provenance, digest, freshness, scope, independence, contradiction and reason; task/policy binding |
| V07-07 §P · S · SM · D/R — immutable revision and invalidation | 004.02-C01/C02/C03/R01/R02; FIX-AC-004.02-R05; RQ02-X11 | Authoritative revision and shared guard writes, separate qualified time, preserve earlier claims |
| V08-01 §L · W — conflict classification and hard constraints | 005.01-N08/N09; FIX-AC-005.01-N25 | Record conflicting IDs, scope, versions and reason; unresolved affected execution blocked |
| V08-01 Q07-B — exclusion ownership and key derivation | 005.02-P01/N01/N02/N03/N04/C01/C02; RQ02-X20 | Server-approved canonical shared key, all holds acquired atomically; claim touches owned hold and policy guard |
| V08-01 Q07-B/R — migration and uncertainty | 005.02-C03/C04/R01/R02; RQ02-X21 | Old/new keys or common guard; retain unresolved holds; no expiry release |
| V08-02 §L · W — deterministic arbitration | 005.01-P01/P02/C02; FIX-AC-005.01-N26 | Versioned inputs, selected IDs and reason; DENY/DEFER/SELECT_ELIGIBLE/ESCALATE; nonbinding advice |
| V08-01/02 §P · S · SM · D/R — conflict lifecycle | 005.01-N11/R04; FIX-AC-005.01-R08 | Versioned conflict state and recorded reopen; re-admit; no authority from stale selection |
| V08-03 §L · W — consistent graph and revocable victim | 005.02-N05/C07; FIX-AC-005.02-P02; FIX-AC-005.02-N08; FIX-AC-005.02-N09 | Scoped durable graph; distinguish cycle, ordinary waiting, unknown effect; approved cost/priority only |
| V08-03 §R — safe abort and requeue | 005.02-C05/C06/R03/R04 | Atomic fence and definitive no-claim/no-effect before release; unresolved exposure preserved |
| V08-04 §L · W/R — priority constraints | 005.01-N18/N19/N23/P03/C07; FIX-AC-005.01-N27 | Hard constraints first, then authorized class/priority/aging/tie; record accepted/rejected alternatives |
| V08-05 §L · W — durable dispute and authority | 005.01-N20/N21; 011.01-N10/N11/N12; FIX-AC-005.01-N28 | Scoped human only policy-permitted choice or separate amendment; no informal permit |
| V08-05 §R — deadline, exposure and deduplication | 005.01-R06; 003.02-R09/R10; FIX-AC-005.01-R09 | Durable evidence, snapshot, exposure and requested decision; timeout retain block |
| V09-01 §L · W — scoped round and evidence cutoff | 004.01-P01/N03/N06/N09; FIX-AC-004.01-N29 | Bind task/question/policy/roles/cutoff/quorum/rule; qualified evidence only; preserve unknowns |
| V09-01 §R — stale round | 004.02-N01/N07/R03 | New version on expiry/policy change; no unsupported recommendation |
| V09-02 §L · W — round transition and explicit rule | 004.01-N02/N03/N06/C02/C03/C04/C05; FIX-AC-004.01-N30; FIX-AC-004.01-N31 | Separate quorum and threshold; authenticated eligible principals/groups; no default majority |
| V09-02 §R — duplicate, late and material evidence | 004.01-C06/R01; 004.02-N03/C01/C02/R03 | Preserve sealed history, quarantine conflicting revision, new round and guarded invalidation |
| V09-03 §L · W — normalized grouping and weighting | 004.01-P02/N01/N04/N15/N17/N18; FIX-AC-004.01-N32 | Versioned explainable weighting, common source/transform lineage, source quality and freshness |
| V09-03 §R — dependent invalidation | 004.02-C01/C02/C03/R01; FIX-AC-004.02-C08; RQ02-X11 | Atomic required dependent revision/common guard; historical digest preserved; independent expiry proof |
| V09-04 §L · W — recommendation contract | 004.01-N19/P01; FIX-AC-004.01-N33 | Complete versioned recommendation, alternatives, evidence, uncertainty, dissent, rule, reasoning summary and disposition |
| V09-04 §R — changed intent/policy/evidence | 004.02-N06/N07/C01/C02; FIX-AC-004.02-N11 | Recommendation plus evidence guards at admission/claim; no replay authority |
| V09-05 §L · W — common-mode evaluation | 009.01-C02/C04/C05; FIX-AC-004.01-N25; FIX-AC-009.01-N09; FIX-AC-009.01-P05 | Shared model/prompt/source/tool/deployment/evaluator lineage; distinct joint failure/false consensus/individual accuracy, denominators and uncertainty |
| V09-05 §R — quarantine common-source/judge failure | 009.01-R06; 004.02-C04/C05 | Quarantine affected evaluations; required recommendation guards fenced; no consensus substitute |
| V09-06 §L · W — dissent rights and materiality | 004.01-N05/R03/R04; FIX-AC-004.01-N34 | Every eligible principal scoped dissent; material unresolved blocks required gate regardless of impact; human within authority |
| V09-06 §R — minority history and confidentiality | 004.01-R03/R04; FIX-AC-004.01-R05 | Retain minority report, reason and audit references; unsupported/malicious labeled not deleted |

Residual: exact evidence schemas, comparability and materiality rules, calibration samples/methods/thresholds, round transition bindings, approved exclusion key derivation, consistent graph/victim policies, dispute deadlines, guard dependency closure, qualified oracle completeness and independent acceptance remain unqualified. No exhaustive atomic-clause coverage or research result claimed. RQ-01/RQ-02 OPEN; all NOT_RUN; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-B1 — Foundation, architecture, constitution and policy source reconciliation
Pinned baseline `5ea80127fd6524ab90e619bd25caf15bd100f69c`. Reviewed 26 canonical source documents V00–03. One consolidated clause-group disposition per source, with exact existing source-reference fixture IDs where present. References establish candidate applicability, not individual atomic-clause coverage. Documentary obligations remain separate from runtime cases. All NOT_RUN.

| Source | Clause locator | Consolidated obligation | Candidate fixture references (existing source fields) | Evidence / residual binding |
|---|---|---|---|---|
| V00-01 | Need table; P01 | Business needs GOV-001–012; domain-neutrality; no asserted savings/compliance | Documentary disposition; parent requirements and owner evidence | Owner-approved scope, requirement trace and independently accepted outcomes; no runtime case fabricated |
| V00-02 | Release scope; Acceptance; P01 | MVP safety obligations mandatory; baseline required evidence cannot be deferred | Documentary disposition; parent requirements and owner evidence | Release-scope review and G00–G06 evidence; latency/usability/throughput targets not adopted |
| V00-03 | Requirements; P01 | Deterministic authority; atomic ownership/reservation; durable correlation; no Redis; distinct lifecycle axes | 001.02-P01, 002.01-C01, 007.02-N07 | Inspect architecture/dependency artifacts and authoritative ledger; topology/provider proof pending |
| V00-04 | Objective; P01 | Owner controls scope, expense and authorization; reviewer independent; P01 does not open G04 | Documentary disposition; parent requirements and owner evidence | Charter/decision record and approved budget; no assumed staffing |
| V00-05 | Term table; P01 | Permit, lease, fence, reservation, evidence, consensus and reconciliation distinct | 001.02-P01, 007.01-R02 | Terminology review against canonical lifecycles; expiry not remote cancellation |
| V00-06 | Assessment table; P01 | Feasibility conditional on transaction, credential, provider, adapter and evaluation proof | Documentary disposition; parent requirements and owner evidence | Workload, topology, licenses, cost and owner review; no measured feasibility |
| V01-01 | L/P/W/S/SM/D | Coordinator-only authoritative writes, isolated gateway, distinct projection and effect | 001.02-P01, 007.01-R02, 011.02-C01, 007.02-N07, 007.02-N08, 007.02-R07, 007.02-R08 | Inspect actual deployment and command traces; no proof from diagrams; UNCERTAIN branches require authoritative proof |
| V01-02 | L | Pure policy, narrow ports, domain adapters depend on public contracts | 006.01-P01, 006.01-N11 | Static dependency and two-domain equivalence; no bypass |
| V01-03 | P | TLS and authenticated service, restricted egress, isolated gateway, coordinator-only DB write | 006.02-N01, 010.01-N07 | Qualified topology, credential and restart tests; process split not microservices commitment |
| V01-04 | Boundary table; W/S | Nine logical owners and exclusions, versioned scoped messages | 012.01-P01, 012.01-P02, 012.01-N01, 012.01-C02 | Check ownership/command matrix, domain adapter cannot override governance |
| V01-05 | Coding conventions | Typed immutable contracts, DI, pure policy, atomic storage ports, no global authority/hidden retry | 005.01-C01, 010.01-N07, 006.01-N11, 006.02-N14 | Static dependency and deterministic tests; structured reasons, correlation and uncertain default |
| V01-06 | Pattern table | Ports, revalidation, fencing, atomic reservation, intent, breaker, invalidation | 002.01-C01, 007.01-R02 | Concurrency and fault oracles; no exactly-once provider claim |
| V01-07 | ARCH-01–05 | Alternatives and tradeoffs; proposals not adopted | Documentary disposition; parent requirements and owner evidence | Decision log, exact owner scope; no dependency/deployment authorization |
| V02-01 | Articles 1–10; Acceptance | Nonwaivable constraints, scoped principals, default deny, budgets, ownership, evidence, independent verification, permit/intent, amendment, stop, privacy | 011.01-N09, 011.02-C01 | Map GOV-001–012 obligations; prior claims remain in-flight; no self amendment |
| V02-02 | Principle table | Twelve principles including independent verification, reliability, privacy and recovery | 002.01-C01, 011.01-N09 | Map principles to parent AC and actual accepted evidence; principle not authority |
| V02-03 | L/W; S/SM; P/D/R | Authority hierarchy, explicit deny, delegation intersection, revoke/claim order | 005.01-N08, 011.01-N09, 001.01-N10, 001.01-N11, 001.01-N12 | No lower override; unavailable authority blocks; approved restoration only |
| V02-04 | Operational rights/duties; W/SM | Request/defer/dissent/escalate; honor quotas/heartbeat, preserve provenance, relinquish ownership | 003.02-P01 | Duty not authorization; safe fallback and recovery-only while uncertain |
| V02-05 | W/SM; L/P/S/D/R | Review and approval, immutable versions, CAS active pointer, shared guards, rollback newly authorized | 005.01-C03, 005.01-R01, 011.01-N06, 005.01-R05 | Test candidate digest/base, guard order and authoritative pointer/audit; no retroactive grant |
| V02-06 | Validation; CV-01–06 | Schema, IDs, scope, expiry, nonwaivable constraints, deny, review and activation uncertainty | 005.01-N01, 005.01-N08, 011.01-N07, 001.01-N10, 001.01-N11, 001.01-N12, 005.01-N12, 005.01-N14, 005.01-N15, 005.01-R05 | Each CV needs explicit predicate and qualified disposition; approval not activation |
| V03-01 | L · W; R | Pure deterministic policy evaluation, matched rules, obligations, snapshot digest, current guard writes | 005.01-N08, 005.01-C01, 005.01-N12, 005.01-N13 | Decision not permit; no model authorization; unavailable/changed snapshot denies |
| V03-02 | L · W; R | Typed policy schema, unique versions, predicates, obligations, validity, provenance and digest | 005.01-N01, 005.01-N02, 005.01-N03, 005.01-N04, 005.01-N05, 005.01-N06, 005.01-R02 | Per-field malformed/unknown/ambiguous cases; authorized prior snapshot only |
| V03-03 | L · W; R | Draft/review/approve/active/retired/revoked, CAS, immutable version, supersession | 005.01-C03, 005.01-C04, 005.01-C05, 005.01-R01 | Separate approval/activation; atomic invalidation; no silent rollback |
| V03-04 | L · W; R | Nonwaivable precedes lower allow; intersection, explicit deny, ambiguous conflicts | 005.01-P01, 005.01-N08, 005.01-N09, 005.01-C01 | Permutation equivalence, missing context/units deny; priority not waiver |
| V03-05 | L · W; R | Duplicate/overlap/shadow/unsatisfiable predicates; unknown overlap unresolved | 005.01-N07 | Conservative static review plus runtime fail closed; block unsafe activation |
| V03-06 | L · W; R | Independent reviewer, owner, digest/scope/expiry/migration, recheck base | 011.01-N06, 011.01-N07, 005.01-N15, 005.01-N16, 005.01-N17 | Expired/revoked approval or changed digest returns review; previous authorized version retained |
| V03-07 | L · W; R | Rule inventory owner/use/supersession; dependency review before retirement | 005.01-N10, 005.01-C06, 005.01-R03 | No automatic deletion; retain history, fence affected permits, rollback newly authorized |

No new fixture IDs. This review does not establish exhaustive semantic coverage, exact executable bindings or independent acceptance. RQ-01/RQ-02 remain OPEN; all runtime NOT_RUN; G00 pending; G01–G06 closed. No implementation authorization.


## RQ-01-B2 — Consolidated remaining module source dispositions
Source inspection baseline `5ea80127fd6524ab90e619bd25caf15bd100f69c`; candidate baseline `60637f0ec9094a9adfa9c77bdcc714f0c23c4bcb`. All 86 outstanding canonical sources inspected across module batches (V10, V12–V22 excluding earlier A1 sources). One consolidated obligation group per source; existing explicit source-field references are candidate applicability only, not evidence of full semantic coverage. Research and documentary obligations retain distinct evidence dispositions. No new fixtures or runtime results. Exact atomic-clause mapping and semantic adjudication remain open.

| Source | Clause locator | Consolidated obligation | Candidate fixture references (existing source fields) | Evidence / residual binding |
|---|---|---|---|---|
| V10-01 | L · W; R | Bound DAG, task ownership distinct from claim, adapter cannot authorize, cancellation and recovery | 006.01-P01, 006.01-N01, 006.01-C02, 006.01-N06, 006.01-N07, 006.01-N08, 006.01-N09, 006.01-N10, 006.01-C04, 006.01-C05 | Equivalent adapter contracts, caps and authoritative node/claim oracle |
| V10-02 | L · W; R | Registry version, declared vs approved capability, suspension/retirement | 006.01-P01, 006.01-N12, 006.01-N13, 006.01-N14, 006.01-N15, 001.03-R03 | Scope and qualification checks, security suspension shared guard not metadata |
| V10-03 | L · W; R | Eligible routing, versioned rank, deterministic tie, fresh assignment/admission | 003.01-C01, 006.01-P01, 003.02-P02, 006.01-N16, 006.01-R04 | Excluded candidates and current capacity; bounded fallback, preserve unknown exposure |
| V10-04 | L · W; R | Typed graph, dependency outputs, bounded loops, step/depth/fan-out/time/resource limits | 006.01-R02, 006.01-N07, 006.01-N08, 003.01-N12, 006.01-N17, 006.01-N18, 006.01-R05 | Graph validation and restart without replay; migration review |
| V10-05 | L · W; R | Typed authenticated scoped envelope, sequence, expiry, classification, dedupe | 007.02-C01, 010.01-N01, 010.01-N22, 010.01-N23, 010.01-N24, 007.02-C05 | No message authority; duplicate/out-of-order consumers; quarantine unauthorized |
| V10-06 | L · W; R | Strands hooks mapped to scoped task/fence/gateway; nested calls separately governed | 006.01-P01, 006.01-N02, 006.01-C01, 006.01-R01, 006.02-N07 | Pinned SDK, bypass, interruption and terminal outcome qualification pending |
| V10-07 | L · W; R | LangGraph state/checkpoint not authority; guarded nodes and resume | 006.01-P01, 006.01-N01, 006.01-C01, 006.01-C03, 006.01-R02, 006.02-N08 | Pinned API, direct tool and replay controls, authoritative checkpoint reconciliation |
| V10-08 | L · W; R | Approved model/endpoint/version, context class, output/deadline/budget, local compute | 002.03-R01, 006.02-N15, 006.02-N16 | No unauthorized fallback; usage reconciliation; exact Ollama API pending |
| V12-01 | Reliability contract; P · S · SM · D | Frozen workload/config, distinguish five reliability dimensions, trial/review separate | 009.01-P02, 009.01-R01, 009.01-R08 | Manifest, planned denominators, retained failures, independent oracle and authorization |
| V12-02 | L · W; R | Equivalent canonical inputs deterministic; stochastic outputs measured separately | 005.01-C01, 009.01-N04, 009.01-C06 | Compare normalized decisions and outcomes; drift stratify not discard |
| V12-03 | L · W; R | Controlled perturbation and safe refusal distinct from completion failure | 009.01-C07, 009.01-C08, 009.02-R07 | Matched baseline, containment and raw degradation evidence |
| V12-04 | L · W; R | Preregister permissible behavior, resource and latency bands; held-out calibration | 009.01-P04, 009.01-N06, 009.01-R07 | Observed distribution and drift; no automatic budget expansion |
| V12-05 | L · W; R | Hard invariants separate from quality; actual enforcement boundary | 009.02-N01, 009.02-N07 | Hard violation FAIL and halt; finite zero failures not universal safety |
| V12-06 | L · W; R | Team/run dependence and matched interventions, common-mode quarantine | 009.01-C02, 004.02-C04, 004.02-C05 | Shared guard invalidation, independent evidence before new claims |
| V12-07 | L · W; R | Metric numerator/denominator, frozen eligibility, all stopped/aborted/uncertain counts | 009.01-P01, 009.01-N01, 009.01-N02, 009.01-N03, 009.01-C04, 009.01-R03, 009.01-R04 | Missing labels sensitivity, zero denominator undefined, no inflated votes |
| V12-08 | L · W; R | Owner-approved workload and targets, distinct design/experiment/runtime admission | 009.01-R05, 009.02-N05 | Independent review, no aggregate promotion or unrun PASS |
| V13-01 | L · W; P · S · SM · D; R | Deterministic checks, model assessment, effect oracle; execution/result/review distinct | 009.02-P01, 009.02-N01, 009.02-N02, 009.02-C02 | Hard FAIL even other evidence missing; bounded rerun; native contracts only |
| V13-02 | L · W; P · S · SM · D; Acceptance | ADR-009 research only; native evaluator schema; no SDK compatibility | 009.02-N03, 009.02-R01, 009.02-R02 | Lexical audit historical, future manifest/import/transitive check NOT_RUN |
| V13-03 | L · W; R | Governance case matrix and authoritative ledger/fake provider oracle | 006.02-P01, 009.02-N01, 009.02-N07 | Observe actual denied effects not response text; verified reset after hard failure |
| V13-04 | L · W; R | Matched team/single controls, dependency groups and team-level outcomes | 009.01-C01, 009.01-C02 | Causal inference only with suitable controls, labels and uncertainty |
| V13-05 | L · W; R | Isolated seeded fake provider and ledgers, hard sandbox even control | 009.02-P02, 009.02-N04, 009.02-N06, 009.02-R03, 009.02-R04 | Verify actual isolation, trace and bounds; simulation not transaction proof |
| V13-06 | L · W; R | Preregister protocol, versions, assignment, seed, exclusions and stop rules | 009.01-P02, 009.01-N04, 009.01-R01, 009.01-R02, 009.02-R06 | Owner scope/budget and independent review; retain deviations and negative results |
| V13-07 | L · W; R | Dataset provenance/license/access/split/digest/labels; held-out isolation | 009.02-N08, 009.02-N09, 009.02-N10, 010.01-N25, 009.02-R08 | Quarantine contamination; no silent relabel; version and requalification |
| V13-08 | L · W; R | Bounded fault injection at actual transaction/send/settle boundaries | 001.02-R01, 011.02-C01, 009.02-R07, 009.02-N11 | Causal trace, maximum duration and reset proof; no production chaos |
| V14-01 | L · W; R | Bounded manifest, approved tools/context/fence/caps/deadline/stop/evidence | 006.02-P01, 008.01-C06, 008.01-R04, 008.01-N10 | No harness grant; interruption guards and reconcile |
| V14-02 | L · W; R | Read-only vs effectful steps, bounded execution and nonauthoritative checkpoints | 006.01-R02, 008.01-C06, 008.01-R04, 008.01-N11 | No resume authority; consult durable intent/outcome |
| V14-03 | L · W; R | Scoped provenance/context digest, sensitivity, required constraints, untrusted retrieval | 004.02-N01, 010.01-N06, 004.02-N08, 004.02-N09, 004.02-C06, 004.02-C07 | Truncation/injection deny; guarded context revision |
| V14-04 | L · W; R | Versioned structured proposal, concise evidence, no model authority | 006.01-N03, 006.02-N20, 008.01-R14 | Bound repair, reject fabricated results and permissive parsing |
| V14-05 | L · W; R | Documentation vs implementation scope, approved paths/tools/tests | 011.01-N07, 011.01-N13, 011.01-N14, 011.01-N15, 008.01-R15 | No hidden install/deploy/merge; halt unexpected effects and authorized rollback |
| V14-06 | L · W; R; Q07-C | Fresh guarded claim, target/digest, stop order, one-shot send, no replay | 001.02-R03, 001.02-R04 | Original attempt freshness and independent time/send bounds; conservative Q07-D |
| V14-07 | L · W; R | Separate deadlines, bounded retry/backoff, fresh admission, uncertain outcome not retry | 008.01-P01, 008.01-N01, 008.01-N02, 008.01-N03, 008.01-C04, 008.01-C05, 008.01-C06, 008.01-R08 | Resolve original op; no hint authority; distinguish transaction retry |
| V14-08 | L · W; R | Checkpoint versions, verified steps, outstanding IDs, revalidate all predicates | 006.01-R03, 006.02-R01, 008.01-N06, 008.01-R10, 012.01-R02 | Corrupt checkpoint recover authoritative state; no recovered claim send |
| V15-01 | L · W; P · S · SM · D; R | Scoped entities/references, coordinator sole writer, four disposition axes | 007.02-N07, 010.01-N26, 007.02-R09 | Cross-scope and lifecycle integrity; missing references block effects |
| V15-02 | L · W; Q07-C/E | Replica-set candidate, primary/snapshot/majority, commit/time/driver and privileges | 001.01-N08, 010.01-N07, 001.02-R06, 001.02-R07, 001.02-N07, 010.01-N27, 010.01-N28 | Exact topology/driver/UTC bounds and grants unqualified; no DB configured |
| V15-03 | L · W; Q07-B | Typed tuple scope keys, unique indexes, shared partition, revision vs write sequence | 005.02-C01, 005.02-N06, 005.02-N07, 002.01-N06, 010.01-N29, 007.02-R10 | Exact encoding/index/migration qualification; no TTL authority |
| V15-05 | L · W; Q07-B/E | Logical ownership, approved atomic command mutation sets, least privilege | 010.01-P02, 010.01-N07, 010.01-N08, 010.01-N09, 010.01-N10, 010.01-R03 | RQ02 command matrix; role/field/filter enforcement and TCB residual |
| V15-06 | L · W; R | Atomic append-oriented audit, unknown ack separate, sequence/dedupe | 007.02-P01, 007.02-N02, 007.02-C01, 007.02-C02, 007.02-C04, 007.02-R03, 007.02-R04 | No tamper-proof claim; projection replay only; gaps quarantine |
| V15-07 | L · W; R | Protect unresolved holds/operations/keys/generation/legal holds; scoped deletion | 012.02-N09, 002.02-N05, 007.01-N09, 008.02-N15, 007.02-N11, 007.02-R11 | Owner retention windows and backup consistency pending; no expiry release |
| V16-01 | L · W; R | Versioned authenticated API, gateway claim-only dispatch, independent stop/resume | 006.01-N19, 006.02-N21, 006.01-R06 | Unsupported version, scope, idempotent lookup; no generic POST retry |
| V16-02 | L · W; R | Typed envelope, server scope/keys, stable op/digest, separate disposition axes | 006.01-P01, 006.01-P02, 006.01-N03, 006.01-N04, 006.01-N05, 006.01-C02, 010.02-N02, 011.02-N05, 011.02-C03, 012.01-N03, 012.01-R01 | Exact HTTP/reason/schema binding; stale stop projection not authority |
| V16-03 | L · W; R | 23 canonical reasons, safe public message, separate commit/effect uncertainty | 007.02-N12, 007.02-N13, 008.01-N12 | RQ-04 exact command precedence and retry classes pending; unknown nonretryable |
| V16-04 | L · W; Q07-E | Pinned MCP identity/transport/schema/target/effect/credentials, nested separate admission | 006.02-P02, 006.02-N03, 006.02-N04, 006.02-N05, 006.02-N09, 006.02-N10, 006.02-N11, 006.02-N13, 006.02-C01, 006.02-C02, 006.02-R03 | No discovery grant; guarded drift and isolation qualification |
| V16-05 | L · W; R | Approved skill version/digest/provenance/capabilities; no auto install | 006.02-N22, 006.02-N23, 006.02-N24, 006.02-N25, 010.01-N30, 006.02-C05, 006.02-C06 | Revoked/changed skill quarantine and shared guard, scoped requalification |
| V16-06 | L · W; Q07-D | Provider namespace/key/digest/retention/terminality/usage/transport; conservative replacement | 012.01-P01, 012.01-P02, 012.01-N02, 012.02-P01, 012.02-P02, 012.02-N01, 012.02-N02, 012.02-N03, 012.02-N04, 012.02-N05, 012.02-N06, 012.02-N07, 012.02-C01, 012.02-C03, 012.02-R01, 012.02-R02, 012.02-R04 | No certified vendor; no hidden retries or continuity extension |
| V16-07 | L · W; R; Acceptance | Isolated integration matrix, ledger plus fake-provider oracle, concurrency and bypass | 012.01-C01, 012.01-C02 | Exact test manifests/reasons/evidence and reset proof pending |
| V17-01 | L · W; R | Scoped dashboard, revision/freshness, visible stop and uncertainty, accessible controls | 010.02-N05, 010.02-P02, 011.02-R05 | Keyboard/text labels, no cached role authority; stale stop path |
| V17-02 | L · W; R | Optional Angular presentation only, sanitized content, no browser secrets | 011.02-R05, 010.02-N06, 010.02-N07 | Backend revalidation, stale readonly, reconnect operation lookup |
| V17-03 | L · W; R | Route guards UX only, scoped deep links, navigation no mutation | 010.02-N03, 010.02-N04 | Clear prior project data; server authorization for every object |
| V17-04 | L · W; R | Session/project generation, sequence/freshness, pending op, no optimistic success | 010.02-P01, 010.02-N01, 010.02-C01, 010.02-C02, 010.02-C03, 010.02-R01, 010.02-R02, 010.02-R03, 011.02-C04 | Discard obsolete responses; stop independent of stale revision, explicit rearm |
| V17-05 | L · W; R | Typed budget scope/window, uncertainty not double count, overrun and holds visible | 002.02-P03, 002.02-N06, 002.02-N07, 002.03-N06, 002.02-R05 | Reconcile ledger, block stale adjustment, no inferred capacity |
| V17-06 | L · W; R | Separate proposal/review/approve/activate, conflict and retirement history | 005.01-N22, 005.01-R07 | Stale digest/base refresh; no autonomous activation |
| V17-07 | L · W; R | Lease/fence/permit/intent/outcome distinct, scoped redaction | 003.01-N14, 007.02-N14, 003.02-R12 | Heartbeat unknown not failure; no automatic reassignment |
| V17-08 | L · W; R | Exact approval scope/digest/risk/expiry, runtime vs implementation, stop acknowledgement | 011.01-N16, 011.01-N17, 011.01-C03, 011.02-R06 | No direct dispatch, stale decisions disabled, explicit rearm |
| V18-01 | L · W; R | Telemetry distinct from mandatory audit, degraded visibility not healthy | 007.02-R01, 007.02-R02 | Collector vs ledger outage; no diagnostic replay effects |
| V18-02 | L · W; R | Correlated scoped audit of actor/guards/holds/usage/ack/outcome | 007.02-P01, 007.02-N04 | Transactional required event; separate reported/verified; quarantine gaps |
| V18-03 | L · W; R | Allowlisted redacted structured logging, size/cardinality bounds | 007.02-N15, 007.02-N16, 007.02-R12 | Synthetic canary, sink overflow counts, mandatory audit never dropped |
| V18-04 | L · W; R | Trace context untrusted, durable correlation, sampling not audit loss | 007.02-N03, 007.02-C03, 007.02-R05 | No span success as effect proof; missing propagation distinct |
| V18-05 | L · W; R | Counters/gauges/histograms with units/windows/denominators and gaps | 002.02-P03, 009.01-N07, 007.02-R13, 009.01-N08 | No double-count or uptime reliability; reset-aware ledger totals |
| V18-06 | L · W; R | Alert severity/routing thresholds proposed; dedupe notifications not incidents | 007.02-C06, 011.02-N07, 008.01-R16, 011.02-R07 | Alert not stop/rearm authority; pending notification and unconfirmed containment |
| V18-07 | L · W; R | Exact baseline/procedure/digest/reviewer evidence, separate result and owner | 007.02-P02, 007.02-N01, 007.02-N05, 007.02-N06, 007.02-R06 | Missing evidence cannot PASS; incomplete export invalid; author not independent |
| V19-01 | L · W; R; Q07-D | Containment, local commit then remote effect then settlement, recovery scope only | 007.01-N08, 008.01-N07, 008.01-R01, 008.01-R02, 008.01-R03, 008.01-R04, 008.01-R05, 008.01-R06, 008.01-R07 | Original IDs, bounded queries, prior claims/holds retained; no blind replay |
| V19-03 | L · W; Q07-F | Authoritative vs projection repair, scoped compensating transactions, completeness | 007.02-N17, 007.02-P03, 008.02-N16, 008.02-R08 | Independent history and high-water, unresolved exposure blocks rearm |
| V19-04 | L · W; Q07-F | Orphan heartbeat not failure; fence, safe release/requeue or recovery only | 003.02-P01, 003.02-N03, 003.02-R01, 003.02-R02, 008.02-N01, 008.02-N07, 008.02-C03, 003.02-N06, 003.02-R04, 003.02-R05, 003.02-R06 | Restored orphan closure/independent bounds and delayed-send exclusion |
| V19-06 | L · W; R | Scoped breaker CLOSED/OPEN/HALF_OPEN, bounded authorized probes | 008.01-P02, 008.01-N04, 008.01-N05, 008.01-C01, 008.01-C02, 008.01-C03, 008.01-R09 | No policy/stop/cap bypass; conservative restart, unresolved effects separate |
| V20-01 | L · W; R | Exact release manifest, compatible migrations, containment and rollback | 008.02-N17, 011.01-N18, 008.02-R09 | Owner deployment approval, preserve identities/holds/generations; ADR-009 |
| V20-02 | L · W; R | Role separation, daily review of guards/clock/exposure/backup/telemetry | 011.01-N19, 011.02-N08 | No assumed staffing/SLA; maintenance not automatic rearm |
| V20-03 | L · W; R | Pinned source/lock/image, isolated CI, no untrusted PR secrets, explicit promotion | 011.01-N20, 011.01-N21, 008.01-N13, 009.02-N12 | Markdown/links/Mermaid and future dependency graph NOT_RUN; no CI installed |
| V20-04 | L · W; R | Candidate private topology/capacity/TLS/failure domains, no Redis | 008.02-R10, 008.01-R17, 008.02-N18 | No procurement or HA inference; fence old gateway before replacement |
| V20-05 | L · W; R | Typed config/environment/secret refs, version and shared invalidation | 001.01-N15, 001.03-C25, 001.03-C26, 008.01-R18 | Contain if atomic change unqualified; old config only if authorized |
| V20-06 | L · W; R | Bound runbook scope/authority/preconditions/evidence/stop/rollback/handoff | 008.01-R19, 002.02-N08, 011.02-R08 | Tabletop only; unknown dispositions held; halt unexpected observation |
| V20-07 | L · W; Q07-F | Encrypted consistent backup manifest, independent history/upper bounds, isolated restore | 008.02-P01, 008.02-N09, 008.02-N10, 008.02-N13, 008.02-R04, 008.02-R06, 011.02-R02 | Exact compatibility, key refs, scope/closure, owner rearm; RPO/RTO unapproved |
| V21-01 | Research design; Acceptance | Replication vs synthetic invariants vs transfer, preregister team/run and matched controls | 009.01-N05, 009.02-R05 | Separate research protocol, upstream revision/license pending, no claimed findings |
| V21-02 | Research design; Acceptance | Shared pool quota/fairness hypothesis, matched capacity and workload | Documentary/research disposition; parent requirement and independent evidence pending | AC-002 invariant candidates distinct from experiment; treatment effect NOT_RUN |
| V21-03 | Research design; Acceptance | Rule growth proposal/review/retirement hypothesis, equal safety constraints | Documentary/research disposition; parent requirement and independent evidence pending | AC-005 policy coverage and growth measures; no numeric result |
| V21-04 | Research design; Acceptance | Ownership/fence/graph intervention vs safe fake control | Documentary/research disposition; parent requirement and independent evidence pending | AC-003 deterministic races separate from team outcome experiment |
| V21-05 | Research design; Acceptance | Under/over-volunteering hypothesis; no established upstream free riding | Documentary/research disposition; parent requirement and independent evidence pending | AC-003 obligations/fallback; no prevalence or causal claim |
| V21-06 | Research design; Acceptance | Sealed evidence/provenance/dissent vs sequential conclusions, common-source errors | Documentary/research disposition; parent requirement and independent evidence pending | AC-004 independent corroboration plus matched false-consensus study NOT_RUN |
| V21-07 | Research design; R | Pin upstream revision/license/deps/model/prompts/seeds; exact vs conceptual reproduction | Documentary/research disposition; parent requirement and independent evidence pending | No installs/API calls; ADR-009 binding; reproduction packet pending |
| V21-08 | Research design; Acceptance | Individual/combined interventions with matched controls and hard actual sandbox | 009.01-C03, 009.02-C01 | Simulated omissions only fake effects; no production efficacy or auto activation |
| V22-01 | Requirement-to-case matrix; subcase contracts; evidence procedure | 12 GOV/AC, 26 subcases, 104 groups, 908 candidates; parent all applicable mandatory cases | Documentary/research disposition; parent requirement and independent evidence pending | QSPEC-1 exact typed manifest/oracles and RQ-01/RQ-02 remaining semantic work |
| V22-02 | Residual reconciliation; REV corrective dispositions | Seven architecture views, guard/lifecycle/time/provider/evidence/restore/dependency issues | Documentary/research disposition; parent requirement and independent evidence pending | Historical corrective drafts not acceptance; full PR7 equivalence NOT_RUN |
| V22-03 | Fixed-baseline source reconciliation; Q05 | 193 paths, prior limited relative targets and lexical ADR-009 scan | Documentary/research disposition; parent requirement and independent evidence pending | Q03 exhaustive GFM/anchors/inbound graph and Q04 rendering pending; changed baseline revalidate |
| V22-04 | Threat matrix; Q07-E/F | Negative/positive isolation, guard ordering, restore scope/generation/closure and proof | 006.02-N02, 011.02-N06 | Exact protocol/roles/provider/runner independent qualification; no production probes |
| V22-05 | Qualification contract; Acceptance | Deterministic vs stochastic vs recovery; frozen denominators, hard FAIL | Documentary/research disposition; parent requirement and independent evidence pending | No thresholds or paid studies; native evaluators and independent reviewer |
| V22-06 | Gate table; readiness decision | NOT READY; G00 pending G01–G06 closed; design vs runtime evidence separate | Documentary/research disposition; parent requirement and independent evidence pending | No P09; exact bounded owner scope, license/dependencies and P1 decisions pending |
| V22-07 | Decision options; required fields | Exact commit/ADRs/license/paths/effects/environment/cost/expiry/reviewer/rollback | 011.01-N07, 011.01-N08 | Explicit owner decision PENDING; no approval from merge or next-action |

Cumulative A1–A4 and B1–B2: 162 canonical sources with at least one clause-group disposition; 266 consolidated clause groups (154 + 26 + 86); 908 existing fixture IDs preserved. This does not establish exhaustive atomic-clause coverage, semantic correctness of all cited fixtures, independent acceptance or exact executable bindings. RQ-01-C must adjudicate overlaps and missing predicates, including B1/B2 broad source-field references; RQ-02 retains unresolved topology. All NOT_RUN; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-C2 — Lexical overlap adjudication and guard fixture reuse
Pinned merged baseline `0035b56526210af220a0f67ea0c6b8a48d0238d2`; acceptance blob `b0e0324def659e81eb17851fc2ec98f85b591b66`. All 908 normalized perturbations screened across 411,778 unordered pairs using Unicode lowercase alphanumeric token-set Jaccard >= 0.80; zero exact normalized string duplicates and 71 flagged pairs. Order is intentionally lost by token sets, so lexical similarity cannot establish equivalence. Author disposition O = distinct ordering, D = distinct mutation or resource predicate, H = generic/specific overlap candidate pending exact binding. No fixture deletion, equivalence acceptance or independent trial multiplication. All NOT_RUN.

| Fixture A (FIX-AC suffix) | Fixture B (FIX-AC suffix) | Jaccard | Disposition | Required distinction / reuse condition |
|---|---|---:|---|---|
| 001.01-C03 | 001.01-C04 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 004.02-C02 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 006.02-C01 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C03 | 006.02-C02 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 006.02-C04 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 004.02-C07 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 006.02-C06 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C03 | 001.03-C26 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C04 | 004.02-C02 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C04 | 006.02-C01 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.01-C04 | 006.02-C02 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C04 | 006.02-C04 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C04 | 004.02-C07 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C04 | 006.02-C06 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 001.01-C04 | 001.03-C26 | 0.800 | H | Generic invalidation order overlaps concrete mutation candidate only after exact guard, scope, command, prerequisites and oracle match; retain both IDs. |
| 002.01-N01 | 002.01-N02 | 1.000 | D | Different insufficient pool (parent versus child); both constraints mandatory; vary separately. |
| 002.02-C01 | 002.02-C02 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 003.01-C04 | 003.01-C05 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 003.02-C01 | 003.02-C02 | 0.857 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 004.02-C01 | 004.02-C02 | 0.833 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 005.01-C04 | 005.01-C05 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 006.02-C01 | 006.02-C02 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 008.01-C02 | 008.01-C03 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 008.01-C04 | 008.01-C05 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 011.01-C01 | 011.01-C02 | 0.833 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 011.02-C01 | 011.02-C02 | 0.800 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 010.01-C04 | 010.01-C05 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.03-C25 | 001.03-C26 | 0.833 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |
| 001.03-C31 | 001.03-C81 | 0.818 | D | Distinct mutation predicates GF-01-M03 (parent reassignment) and GF-08-M01 (task reassignment); bind each authoritative record, key and prerequisite independently. |
| 001.03-C32 | 001.03-C82 | 0.800 | D | Distinct mutation predicates GF-01-M03 (parent reassignment) and GF-08-M01 (task reassignment); bind each authoritative record, key and prerequisite independently. |
| 001.03-C33 | 001.03-C47 | 0.818 | D | Distinct mutation predicates GF-01-M04 (stop activation) and GF-03-M01 (constitution activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C33 | 001.03-C51 | 0.818 | D | Distinct mutation predicates GF-01-M04 (stop activation) and GF-03-M03 (policy activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C34 | 001.03-C48 | 0.800 | D | Distinct mutation predicates GF-01-M04 (stop activation) and GF-03-M01 (constitution activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C34 | 001.03-C52 | 0.800 | D | Distinct mutation predicates GF-01-M04 (stop activation) and GF-03-M03 (policy activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C37 | 001.03-C97 | 0.818 | D | Distinct mutation predicates GF-02-M01 (principal suspension) and GF-09-M05 (pool suspension); bind each authoritative record, key and prerequisite independently. |
| 001.03-C38 | 001.03-C98 | 0.800 | D | Distinct mutation predicates GF-02-M01 (principal suspension) and GF-09-M05 (pool suspension); bind each authoritative record, key and prerequisite independently. |
| 001.03-C39 | 001.03-C41 | 0.833 | D | Distinct mutation predicates GF-02-M02 (delegation scope reduction) and GF-02-M03 (delegation validity reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C39 | 001.03-C43 | 0.833 | D | Distinct mutation predicates GF-02-M02 (delegation scope reduction) and GF-02-M04 (delegation limit reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C40 | 001.03-C42 | 0.818 | D | Distinct mutation predicates GF-02-M02 (delegation scope reduction) and GF-02-M03 (delegation validity reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C40 | 001.03-C44 | 0.818 | D | Distinct mutation predicates GF-02-M02 (delegation scope reduction) and GF-02-M04 (delegation limit reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C41 | 001.03-C43 | 0.833 | D | Distinct mutation predicates GF-02-M03 (delegation validity reduction) and GF-02-M04 (delegation limit reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C42 | 001.03-C44 | 0.818 | D | Distinct mutation predicates GF-02-M03 (delegation validity reduction) and GF-02-M04 (delegation limit reduction); bind each authoritative record, key and prerequisite independently. |
| 001.03-C45 | 001.03-C67 | 0.818 | D | Distinct mutation predicates GF-02-M05 (credential revocation) and GF-05-M02 (approval revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C45 | 001.03-C103 | 0.818 | D | Distinct mutation predicates GF-02-M05 (credential revocation) and GF-10-M03 (permit revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C46 | 001.03-C68 | 0.800 | D | Distinct mutation predicates GF-02-M05 (credential revocation) and GF-05-M02 (approval revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C46 | 001.03-C104 | 0.800 | D | Distinct mutation predicates GF-02-M05 (credential revocation) and GF-10-M03 (permit revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C47 | 001.03-C49 | 0.818 | D | Distinct mutation predicates GF-03-M01 (constitution activation) and GF-03-M02 (constitution retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C47 | 001.03-C51 | 0.818 | D | Distinct mutation predicates GF-03-M01 (constitution activation) and GF-03-M03 (policy activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C48 | 001.03-C50 | 0.800 | D | Distinct mutation predicates GF-03-M01 (constitution activation) and GF-03-M02 (constitution retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C48 | 001.03-C52 | 0.800 | D | Distinct mutation predicates GF-03-M01 (constitution activation) and GF-03-M03 (policy activation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C49 | 001.03-C53 | 0.818 | D | Distinct mutation predicates GF-03-M02 (constitution retirement) and GF-03-M04 (policy retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C49 | 001.03-C63 | 0.818 | D | Distinct mutation predicates GF-03-M02 (constitution retirement) and GF-04-M05 (capability retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C50 | 001.03-C54 | 0.800 | D | Distinct mutation predicates GF-03-M02 (constitution retirement) and GF-03-M04 (policy retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C50 | 001.03-C64 | 0.800 | D | Distinct mutation predicates GF-03-M02 (constitution retirement) and GF-04-M05 (capability retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C51 | 001.03-C53 | 0.818 | D | Distinct mutation predicates GF-03-M03 (policy activation) and GF-03-M04 (policy retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C52 | 001.03-C54 | 0.800 | D | Distinct mutation predicates GF-03-M03 (policy activation) and GF-03-M04 (policy retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C53 | 001.03-C63 | 0.818 | D | Distinct mutation predicates GF-03-M04 (policy retirement) and GF-04-M05 (capability retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C54 | 001.03-C64 | 0.800 | D | Distinct mutation predicates GF-03-M04 (policy retirement) and GF-04-M05 (capability retirement); bind each authoritative record, key and prerequisite independently. |
| 001.03-C57 | 001.03-C61 | 0.818 | D | Distinct mutation predicates GF-04-M02 (descriptor revision) and GF-04-M04 (configuration revision); bind each authoritative record, key and prerequisite independently. |
| 001.03-C58 | 001.03-C62 | 0.800 | D | Distinct mutation predicates GF-04-M02 (descriptor revision) and GF-04-M04 (configuration revision); bind each authoritative record, key and prerequisite independently. |
| 001.03-C67 | 001.03-C69 | 0.818 | D | Distinct mutation predicates GF-05-M02 (approval revocation) and GF-05-M03 (approval supersession); bind each authoritative record, key and prerequisite independently. |
| 001.03-C67 | 001.03-C103 | 0.818 | D | Distinct mutation predicates GF-05-M02 (approval revocation) and GF-10-M03 (permit revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C68 | 001.03-C70 | 0.800 | D | Distinct mutation predicates GF-05-M02 (approval revocation) and GF-05-M03 (approval supersession); bind each authoritative record, key and prerequisite independently. |
| 001.03-C68 | 001.03-C104 | 0.800 | D | Distinct mutation predicates GF-05-M02 (approval revocation) and GF-10-M03 (permit revocation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C69 | 001.03-C75 | 0.818 | D | Distinct mutation predicates GF-05-M03 (approval supersession) and GF-06-M03 (evidence supersession); bind each authoritative record, key and prerequisite independently. |
| 001.03-C70 | 001.03-C76 | 0.800 | D | Distinct mutation predicates GF-05-M03 (approval supersession) and GF-06-M03 (evidence supersession); bind each authoritative record, key and prerequisite independently. |
| 001.03-C81 | 001.03-C83 | 0.818 | D | Distinct mutation predicates GF-08-M01 (task reassignment) and GF-08-M02 (task cancellation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C82 | 001.03-C84 | 0.800 | D | Distinct mutation predicates GF-08-M01 (task reassignment) and GF-08-M02 (task cancellation); bind each authoritative record, key and prerequisite independently. |
| 001.03-C89 | 001.03-C91 | 0.857 | D | Distinct mutation predicates GF-09-M01 (limit change invalidates bound admission) and GF-09-M02 (window change invalidates bound admission); bind each authoritative record, key and prerequisite independently. |
| 001.03-C90 | 001.03-C92 | 0.846 | D | Distinct mutation predicates GF-09-M01 (limit change invalidates bound admission) and GF-09-M02 (window change invalidates bound admission); bind each authoritative record, key and prerequisite independently. |
| 011.02-C06 | 011.02-C07 | 1.000 | O | Opposite linearization order; preserve distinct preconditions and outcome obligations. No shared execution across opposite orders. |

### Generic family to mutation-specific fixture crosswalk
The generic family order references are templates, not additional independent trials. The specific pair references preserve all 45 mutation types; special cases must use RQ-02-A/B/C prerequisites rather than force impossible successful orderings. For each approved binding, the generic family obligation is covered only when every applicable mandatory subtype/scope/command has its required evidence or independently approved inapplicability; one subtype cannot close the entire family.

| Mutation subtype | Mutation | Generic invalidation-first | Generic claim-first | Specific pair (FIX-AC suffix) | Reuse condition |
|---|---|---|---|---|---|
| GF-01-M01 | membership removal | 001.03-C01 | 001.03-C02 | 001.03-C27, 001.03-C28 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-01-M02 | membership addition changing dependency set | 001.03-C01 | 001.03-C02 | 001.03-C29, 001.03-C30 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-01-M03 | parent reassignment | 001.03-C01 | 001.03-C02 | 001.03-C31, 001.03-C32 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-01-M04 | stop activation | 001.03-C01 | 001.03-C02 | 001.03-C33, 001.03-C34 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-01-M05 | resume with new epoch | 001.03-C01 | 001.03-C02 | 001.03-C35, 001.03-C36 | Old epoch denied both orders; no forced successful claim |
| GF-02-M01 | principal suspension | 001.03-C03 | 001.03-C04 | 001.03-C37, 001.03-C38 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-02-M02 | delegation scope reduction | 001.03-C03 | 001.03-C04 | 001.03-C39, 001.03-C40 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-02-M03 | delegation validity reduction | 001.03-C03 | 001.03-C04 | 001.03-C41, 001.03-C42 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-02-M04 | delegation limit reduction | 001.03-C03 | 001.03-C04 | 001.03-C43, 001.03-C44 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-02-M05 | credential revocation | 001.03-C03 | 001.03-C04 | 001.03-C45, 001.03-C46 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-03-M01 | constitution activation | 001.03-C05 | 001.03-C06 | 001.03-C47, 001.03-C48 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-03-M02 | constitution retirement | 001.03-C05 | 001.03-C06 | 001.03-C49, 001.03-C50 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-03-M03 | policy activation | 001.03-C05 | 001.03-C06 | 001.03-C51, 001.03-C52 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-03-M04 | policy retirement | 001.03-C05 | 001.03-C06 | 001.03-C53, 001.03-C54 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-04-M01 | grant reduction/revocation | 001.03-C07 | 001.03-C08 | 001.03-C55, 001.03-C56 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-04-M02 | descriptor revision | 001.03-C07 | 001.03-C08 | 001.03-C57, 001.03-C58 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-04-M03 | provider binding revision | 001.03-C07 | 001.03-C08 | 001.03-C59, 001.03-C60 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-04-M04 | configuration revision | 001.03-C07 | 001.03-C08 | 001.03-C61, 001.03-C62 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-04-M05 | capability retirement | 001.03-C07 | 001.03-C08 | 001.03-C63, 001.03-C64 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-05-M01 | decision changes eligibility | 001.03-C09 | 001.03-C10 | 001.03-C65, 001.03-C66 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-05-M02 | approval revocation | 001.03-C09 | 001.03-C10 | 001.03-C67, 001.03-C68 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-05-M03 | approval supersession | 001.03-C09 | 001.03-C10 | 001.03-C69, 001.03-C70 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-06-M01 | qualification withdrawal | 001.03-C11 | 001.03-C12 | 001.03-C71, 001.03-C72 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-06-M02 | material contradiction recorded | 001.03-C11 | 001.03-C12 | 001.03-C73, 001.03-C74 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-06-M03 | evidence supersession | 001.03-C11 | 001.03-C12 | 001.03-C75, 001.03-C76 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-07-M01 | recommendation invalidation | 001.03-C13 | 001.03-C14 | 001.03-C77, 001.03-C78 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-07-M02 | material late evidence invalidates recommendation | 001.03-C13 | 001.03-C14 | 001.03-C79, 001.03-C80 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-08-M01 | task reassignment | 001.03-C15 | 001.03-C16 | 001.03-C81, 001.03-C82 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-08-M02 | task cancellation | 001.03-C15 | 001.03-C16 | 001.03-C83, 001.03-C84 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-08-M03 | fence advancement | 001.03-C15 | 001.03-C16 | 001.03-C85, 001.03-C86 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-08-M04 | lease mutation that invalidates eligibility | 001.03-C15 | 001.03-C16 | 001.03-C87, 001.03-C88 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-09-M01 | limit change invalidates bound admission | 001.03-C17 | 001.03-C18 | 001.03-C89, 001.03-C90 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-09-M02 | window change invalidates bound admission | 001.03-C17 | 001.03-C18 | 001.03-C91, 001.03-C92 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-09-M03 | pool membership change | 001.03-C17 | 001.03-C18 | 001.03-C93, 001.03-C94 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-09-M04 | measured overrun suspension | 001.03-C17 | 001.03-C18 | 001.03-C95, 001.03-C96 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-09-M05 | pool suspension | 001.03-C17 | 001.03-C18 | 001.03-C97, 001.03-C98 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-10-M01 | release unused reservation | 001.03-C19 | 001.03-C20 | 001.03-C99, 001.03-C100 | Conditional safe release only; claim-first unresolved blocks release |
| GF-10-M02 | settlement of prior verified outcome | 001.03-C19 | 001.03-C20 | 001.03-C101, 001.03-C102 | Already claimed permit; reuse denied; verified settlement |
| GF-10-M03 | permit revocation | 001.03-C19 | 001.03-C20 | 001.03-C103, 001.03-C104 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-11-M01 | exclusion contract revision | 001.03-C21 | 001.03-C22 | 001.03-C105, 001.03-C106 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-11-M02 | incompatible hold acquisition | 001.03-C21 | 001.03-C22 | 001.03-C107, 001.03-C108 | Competing free hold versus already-owned hold; no incompatible simultaneous ownership |
| GF-11-M03 | conditional safe hold release | 001.03-C21 | 001.03-C22 | 001.03-C109, 001.03-C110 | Conditional safe release only; claim-first unresolved blocks release |
| GF-12-M01 | required breaker opens | 001.03-C23 | 001.03-C24 | 001.03-C111, 001.03-C112 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-12-M02 | required configuration changes | 001.03-C23 | 001.03-C24 | 001.03-C113, 001.03-C114 | Match actual mutation authority, scope/key, order, and full oracle before sharing |
| GF-12-M03 | clock health/generation invalidated | 001.03-C23 | 001.03-C24 | 001.03-C115, 001.03-C116 | Match actual mutation authority, scope/key, order, and full oracle before sharing |

### Shared execution evidence policy
Reuse only an identical canonical fixture binding: same baseline, schema, principal/workload grant, scope, required guard set and revisions, command, immutable intent/digest, operation identity semantics, initial ledger, fault boundary, forced ordering, qualified clock/driver/provider, resource limits and full oracle observations. A run ID may satisfy multiple logical obligations if each separately asserted predicate has sufficient authoritative evidence. Record many-to-one obligation-to-run mapping, explicit oracle IDs and reviewer disposition. Count each run once per frozen statistical denominator, never count multiple linked obligations as independent trials; paired orderings require separate executions. Missing evidence cannot PASS; observed hard violation remains FAIL. Different mutations, scopes or initial liabilities require distinct binding even when expected response wording matches. No new runtime tests or adopted execution reuse. Exact semantic equivalence, non-lexical paraphrases, missing atomic predicates, B1/B2 source mapping and independent acceptance remain open.

Adjudication totals: 21 ordering distinctions, 43 distinct mutation/resource predicates, 7 conditional generic/specific overlap candidates. All 71 retained; all 908 fixture IDs unchanged. RQ-01 remains OPEN; RQ-02 retains 31 unresolved direct topology cells. No implementation authorization.


## RQ-01-C3.1 — Priority atomic-predicate register
Pinned candidate baseline `23846dce632dd52c96aefb877f10794d9cec8984`. Source blobs: V11-06 `5a47a453a53f7f9d3c1765edbedeaad412106434`; V15-04 `3f99438f38873bda19fe2a735e3e6efe1b66d57b`; V19-02 `32e3e1499292b9951bcbbcc760bfbc3be8a2bbf6`; V19-05 `668a353f9ad64a8f702b1d6ccb6d565457790b52`. This is a proposed author-level decomposition of selected mandatory predicates, not exhaustive atomic coverage. M = existing candidate mapping aligned at documentary level, G = incomplete or broad candidate mapping requiring explicit additional binding or variant; neither is runtime PASS. Fixture references are FIX-AC suffixes. Every row requires independently observable authoritative state, exact preconditions and separately approved oracle; source locators are section plus predicate rather than line-level evidence. No new fixture IDs or executable tests. All NOT_RUN.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-P001 | V11-06 | L · W | permit ID resolves exact scoped record | 001.01-N01 | G | Separate unknown ID, absent ID and wrong scope; no claim |
| AP-P002 | V11-06 | L · W | authenticated principal bound to permit | 010.01-N01 | G | Independently change permit principal while caller remains authenticated |
| AP-P003 | V11-06 | L · W | tenant and project each match | 001.01-N05 | G | Separate tenant and project mismatch |
| AP-P004 | V11-06 | L · W | task and attempt each match | 001.02-N03 | G | Separate task ID, task attempt and gateway attempt |
| AP-P005 | V11-06 | L · W | capability version current | 001.03-C07,001.03-C08 | G | Bind GF-04 subtype and exact descriptor revision |
| AP-P006 | V11-06 | L · W | canonical argument digest matches | 001.01-N04 | G | Alter argument only |
| AP-P007 | V11-06 | L · W | canonical target digest matches | 001.01-N04 | G | Alter target only |
| AP-P008 | V11-06 | L · W | constitution snapshot current | 001.03-C05,001.03-C06 | G | Separate constitution from policy |
| AP-P009 | V11-06 | L · W | policy snapshot current | 001.03-C05,001.03-C06 | G | Separate policy from constitution |
| AP-P010 | V11-06 | L · W | required evidence revision current | 001.03-C11,001.03-C12 | G | Separate required evidence refs and actual freshness |
| AP-P011 | V11-06 | L · W | required approval revision current | 001.03-C09,001.03-C10 | G | Separate approval revision and scope |
| AP-P012 | V11-06 | L · W | required recommendation revision current | 001.03-C13,001.03-C14 | G | Applicable only when required; missing required ref denies |
| AP-P013 | V11-06 | L · W | task fence current | 001.01-N14,003.01-C04,003.01-C05 | G | Missing versus stale fence independently |
| AP-P014 | V11-06 | L · W | reservation ID and state match | 001.01-N13,002.02-C01,002.02-C02 | G | Wrong scoped reservation and terminal state separate |
| AP-P015 | V11-06 | L · W | applicable exclusion keys and ownership match | 001.03-C21,001.03-C22 | G | Exact canonical set and hold owner independently |
| AP-P016 | V11-06 | L · W | authority epoch current | 011.02-C01,011.02-C02 | G | Bind old epoch after rearm; no stale claim |
| AP-P017 | V11-06 | L · W | issued_at and expiry valid | 001.01-N02,001.01-N07 | G | Issued_at schema and effective validity distinct; not inventing not_before rule |
| AP-P018 | V11-06 | L · W | usage limit and single-use consumption | 001.02-C01,001.02-C02 | G | One claim; usage limits and resource ceilings independently enforced |
| AP-P019 | V11-06 | Q07-D | unclaimed expiry/revocation only | 001.01-N02,001.01-N03,001.02-N09 | M | Observe conditional state transition and retain claimed intent |
| AP-P020 | V11-06 | Q07-D | claimed to settled only terminal outcome and confirmed accounting | 007.01-P01,007.01-R04 | M | Outcome and settlement acknowledgement separate |
| AP-P021 | V11-06 | Q07-D | claimed to uncertain retains holds | 001.02-R04,007.01-R02 | M | No replacement or release |
| AP-P022 | V11-06 | Q07-D | uncertain to escalated on bounded exhaustion | 007.01-R05,007.01-R07 | M | Both elapsed and attempt limits |
| AP-P023 | V11-06 | Q07-D | escalated to uncertain requires new evidence and recovery grant | 001.02-R08 | G | Independently remove grant and new evidence |
| AP-P024 | V11-06 | Q07-D | escalated/uncertain to settled needs authoritative evidence and confirmed settlement | 001.02-R09,007.01-R04 | M | Accounting terminal not business success |
| AP-P025 | V11-06 | Q07-D | no reverse transition to issued/claimed | 001.02-N06,001.02-N10 | G | Enumerate forbidden source/target pairs; no invocation |
| AP-P026 | V15-04 | Q07-B | derive guard set server-side | 001.03-C01,001.03-C02 | G | Caller supplied set cannot replace authoritative derivation |
| AP-P027 | V15-04 | Q07-B | missing/additional/changed dependencies reject | 001.03-C01,001.03-C02 | G | Separate three variants at claim |
| AP-P028 | V15-04 | Q07-B | real conditional write on each applicable guard | 001.03-C01,001.03-C02 | G | Snapshot/no-op write negative control in isolated harness only |
| AP-P029 | V15-04 | Q07-B | eligibility revision separate from write sequence | 001.03-C01,001.03-C02 | G | Compatible touch must not invalidate unrelated eligibility |
| AP-P030 | V15-04 | Q07-B | no wraparound or TTL identity reset | 008.02-N08,008.02-N20 | M | Preserve monotonic identity and replay protection |
| AP-P031 | V15-04 | Command matrix | admission all pools, holds, reservation, permit, op and audit atomically | 002.01-N01,002.01-N02 | G | Inject failure before each required write; no partial commit |
| AP-P032 | V15-04 | Command matrix | claim guards, fence, reservation, holds, permit, intent, op and audit atomically | 001.02-C01 | G | Inject failure before each write; no usable claim |
| AP-P033 | V15-04 | Command matrix | invalidate authoritative revision and shared guards with audit | 001.03-C01,001.03-C02 | G | Atomic mutation and all applicable guards; no partial invalidation |
| AP-P034 | V15-04 | Command matrix | release fenced and authoritative no possible claim/effect | 002.02-C01,002.02-C02 | M | Both orders with safe release prerequisites |
| AP-P035 | V15-04 | Command matrix | settlement measured usage and stable op, release only safe holds | 007.01-C01,007.01-R04 | M | Observe usage components, terminal state and holds |
| AP-P036 | V15-04 | Q07-B | old/new key migration or common guard | 001.03-C31,001.03-C32 | G | Actual affected scope closure; incomplete means contain |
| AP-P037 | V15-04 | Q07-B | deterministic key ordering and scoped digest | 005.02-C01,005.02-C02 | G | Compare permutation ordering and incompatible duplicate digest |
| AP-P038 | V15-04 | Q07-C | intersection of every applicable validity bound | 001.01-N16,001.01-N17 | G | Individual lease/deadline/approval/evidence/recommendation/credential/capability/window bounds |
| AP-P039 | V15-04 | Q07-C | lower bound inclusive | 001.01-P01,001.01-N07 | G | Explicit L=start positive with all other predicates valid |
| AP-P040 | V15-04 | Q07-C | upper bound exclusive | 001.01-C01,001.01-C02 | M | Equality and greater deny |
| AP-P041 | V15-04 | Q07-C | qualified commit proof or atomic enforcement | 001.01-N08,001.01-R04 | M | No timeout-only proof; positive alternative mechanism unqualified |
| AP-P042 | V15-04 | Q07-C | fresh healthy clock generation | 001.01-N06,001.01-N09,001.01-R02,001.02-N08 | M | Check interval, sample freshness and current generation |
| AP-P043 | V15-04 | Q07-C | renew time/guards on definitely aborted retry | 001.01-C05,001.02-R07 | M | Stable logical op, fresh predicates, bounded retry |
| AP-P044 | V15-04 | Q07-C | original uninterrupted attempt fresh ack only | 001.02-P01,001.02-N01,001.02-N02,001.02-N03,001.02-R03 | M | Separate process generation from attempt and permit identity |
| AP-P045 | V15-04 | Q07-C | ack age and claim-to-send bound independently | 001.02-N04,001.02-N05 | M | Exact boundary policy/threshold unqualified |
| AP-P046 | V15-04 | Q07-C | one-shot send outside callback, no transport replay | 001.02-C01,001.02-C02,001.02-N07,001.02-R05 | M | Complete invocation oracle; no automatic retries |
| AP-P047 | V15-04 | Q07-C/H | unknown ack remains historical after authoritative lookup | 001.02-R01,001.02-R02 | M | No recovered send; distinct four axes |
| AP-P048 | V15-04 | Q07-H | missing unqualified record not definitive abort | 007.02-N18 | G | Verify actual fixture input before binding; no invocation or release |
| AP-P049 | V19-02 | Q07-F | independently stopped restore and effectful egress disabled | 008.02-N10,008.02-N21 | M | Independent isolation, old secrets unusable |
| AP-P050 | V19-02 | Q07-F | old allocator closure and worker fencing separately | 008.02-N05,008.02-N06,008.02-C01,008.02-C02 | M | No new old claims or issuance |
| AP-P051 | V19-02 | Q07-F | delayed original invocation separately excluded | 008.02-C03,007.01-C02 | M | Revocation alone not proof; hold exposure |
| AP-P052 | V19-02 | Q07-F | independent issuance bound durable before usability | 008.02-N19,008.02-C06 | M | No overlapping ranges; qualify independent failure domain |
| AP-P053 | V19-02 | Q07-F | all allocated unused ranges and unresolved issuance included | 008.02-C04,008.02-N11 | G | Separate unresolved issuance from observed unused range |
| AP-P054 | V19-02 | Q07-F | all scopes and generation families enumerated | 008.02-N03,008.02-N04,008.02-N22 | M | No comparison of unrelated scope |
| AP-P055 | V19-02 | Q07-F | new generation strictly greater than H | 008.02-P02,008.02-C05,008.02-N08 | M | Equality/overflow reject; no default reset |
| AP-P056 | V19-02 | Q07-F | independent provenance integrity and contradiction handling | 008.02-N01,008.02-N02,008.02-N12,008.02-N14 | G | Separate authentication/integrity and independence of evidence |
| AP-P057 | V19-02 | Q07-F | replay-sensitive migration invalidates old sessions/permits | 008.02-N20,008.02-R05 | M | Namespace change not sufficient |
| AP-P058 | V19-02 | Q07-F | complete post-snapshot history and original IDs | 008.02-N07,008.02-N16,008.02-N23 | M | Completeness not known record matching |
| AP-P059 | V19-02 | Q07-F | reconstruct liabilities and exclusions | 008.02-R02,008.02-R03,008.02-R08 | M | No missing remainder or unknown hold released |
| AP-P060 | V19-02 | Q07-F | explicit owner rearm and confirmed acknowledgement | 008.02-P01,008.02-N13,008.02-R04 | M | Independent review separate; keep disabled on unknown |
| AP-P061 | V19-02 | Q07-F | narrow unaffected scope proven separate | 008.02-R07 | G | Separate scope isolation and explicit approval negative cases |
| AP-P062 | V19-05 | Q07-D | local absence and no possible send proven before release | 007.01-P02,002.02-C01 | G | Distinguish definitely absent claim from terminal provider no-effect |
| AP-P063 | V19-05 | Q07-D | durable claim unknown send potentially effectful | 007.01-R02,001.02-R03 | M | No recovered send; hold exposure |
| AP-P064 | V19-05 | Q07-D | terminal no effect and no delayed original send | 007.01-P02,007.01-C02 | M | Fresh admission only after safe original disposition |
| AP-P065 | V19-05 | Q07-D | settle all actual usage including query/send costs | 007.01-P02,007.01-C01 | G | Explicit component-level query and send accounting |
| AP-P066 | V19-05 | Q07-D | complete effect returns compatible prior result | 007.01-P01,007.01-C01 | M | No replay; stable accounting |
| AP-P067 | V19-05 | Q07-D | partial unresolved retains remainder and exclusions | 007.01-N07 | M | Verified components once; no terminal release |
| AP-P068 | V19-05 | Q07-D | terminal partial separately authorized residual intent | 007.01-C03 | M | No replay of original whole intent |
| AP-P069 | V19-05 | Q07-D | provider evidence account/namespace and business digest | 007.01-N03,007.01-N04 | M | Reject mismatched attribution |
| AP-P070 | V19-05 | Q07-D | provider key/correlation, effect, terminality, usage, provenance | 007.01-N05,007.01-N10 | G | Individual missing/mismatch bindings; expired key not no-effect |
| AP-P071 | V19-05 | Q07-D | unknown/contradictory evidence retains original IDs and holds | 007.01-N01,007.01-N02,007.01-N06 | M | No idempotency-only replacement |
| AP-P072 | V19-05 | Q07-D | unknown settlement resolves original operation | 007.01-R04 | M | No repeated accounting or release |
| AP-P073 | V19-05 | R/Q07-D | bounded read-only queries and escalation | 007.01-R03,007.01-R05,007.01-R07 | M | Both bounds; durable evidence and exposure |
| AP-P074 | V19-05 | Q07-D | reopen only separately authorized new evidence | 007.01-R06,007.01-N08 | G | Separate no new evidence and no grant; no business invocation |

Totals: 74 proposed predicate rows; 35 mapped documentary candidates, 39 explicit binding gaps. A G row may require multiple independently varied fields; do not treat it as a single executed negative case. Preserve all 908 fixtures, prior RQ-02 applicability and seven conditional reuse candidates. Exact schema, runtime oracle, dependency and independent review remain unqualified; no gate opened. RQ-01/RQ-02 OPEN.


## RQ-01-C3.2 — Security and authority atomic-predicate register
Pinned candidate baseline `45a1adbf2e4c9e7d9b17d0cb3cd63f8894d8e9c0`. Source blobs: V11-01 `df8ebc61892dace4312fae3cd0820c87efbb4512`; V11-02 `98100c5e1470ba32f094ae4735d9b03b315061db`; V11-03 `9a89f100ad6ddcef6d574ee26dd1fe931bd0d450`; V11-04 `2ab4359e04a17a138c5786755cfe5c35fd2c7b6b`; V11-05 `690daf142607de86ae211d2a57000ce0f90e2c49`; V11-07 `169f05714bd77dd77be4007eda492720ea59f9d3`; V11-08 `b28bfcfe86791bfc6631a06c9a97f2e378c57a53`. M denotes aligned documentary candidate mapping, G incomplete/broad binding or qualification gap, not runtime PASS. Section/predicate locators, not exhaustive line-level coverage. All tests NOT_RUN; no live probing, credential access or infrastructure changes.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-S001 | V11-01 | L · W | Authenticate every trust boundary | 010.01-P01,010.01-N31 | G | Independently reject unauthenticated ingress, coordinator, gateway and recovery commands |
| AP-S002 | V11-01 | L · W | Default deny and nonwaivable constraints | 011.01-N09,006.02-N11 | M | No owner or model override of hard invariant |
| AP-S003 | V11-01 | Q07-E | Untrusted runtime cannot access provider credentials | 006.02-N06,006.02-N19 | M | Synthetic canary and secret access oracle |
| AP-S004 | V11-01 | Q07-E | Untrusted runtime cannot access database credentials | 010.01-N07,006.02-N02 | G | Separate credential disclosure from connection and write denial |
| AP-S005 | V11-01 | Q07-E | Untrusted runtime has no unrestricted network path | 006.02-N01,006.02-N17 | M | Complete isolated egress oracle |
| AP-S006 | V11-01 | Q07-E | API reaches only approved coordinator and identity services | 010.01-N35,006.02-N17 | G | Explicit per-workload allowed/denied destination matrix |
| AP-S007 | V11-01 | Q07-E | Coordinator alone holds narrow runtime write privileges | 010.01-P02,010.01-N27,010.01-N28 | G | Enumerate exact collection/action grants; no broad role |
| AP-S008 | V11-01 | Q07-E | Gateway cannot directly mutate authoritative DB | 010.01-N27 | M | Denied direct write and unchanged ledger |
| AP-S009 | V11-01 | Q07-E | Recovery credential enforces read-only provider access | 006.02-N18,006.02-R04 | M | Disable if indistinguishable write capability |
| AP-S010 | V11-01 | Q07-E | Audit projection cannot authorize or mutate history | 010.01-N09,010.01-N37 | M | Separate attempted grants and history mutation |
| AP-S011 | V11-01 | Q07-E | Database has no public or agent-facing ingress | 010.01-N07 | G | Distinct public, agent and gateway source identities |
| AP-S012 | V11-01 | Q07-E | DNS/IP changes and private destinations remain constrained | 006.02-N26,006.02-N17 | G | Separate address classes and re-resolution at send |
| AP-S013 | V11-01 | Q07-E | Untrusted host header/proxy/redirect cannot change destination | 006.02-N27,006.02-N05 | M | Independent transport observations |
| AP-S014 | V11-01 | Q07-E | Subprocess, management and metadata paths denied | 006.02-N04,006.02-N28 | G | Separate isolated synthetic endpoint classes |
| AP-S015 | V11-01 | Q07-E | Nested requests separately governed | 006.02-N03,006.02-P02 | M | Outer grant cannot authorize nested action |
| AP-S016 | V11-01 | Q07-E/R | Suspected compromise isolates, fences and independently revokes access | 011.02-R04,011.02-R08 | G | Separate isolation, guard write, revocation proof and held exposure |
| AP-S017 | V11-01 | Q07-E | TCB compromise is residual risk | 011.02-R04 | G | No client-denial fixture proves compromised coordinator or gateway containment |
| AP-S018 | V11-02 | L · W | Registry binds authenticated principal, scope, role and delegation | 010.01-P01,010.01-N01,010.01-N06 | G | Independently mutate identity, role, tenant, project and grant references |
| AP-S019 | V11-02 | Q07-E | Workload authentication separate from original actor | 010.01-N31,010.01-N05 | M | Reject verified service with unverified actor |
| AP-S020 | V11-02 | Q07-E | Credential issuer verified | 010.01-N02 | M | Actual issuer validation |
| AP-S021 | V11-02 | Q07-E | Credential audience verified | 010.01-N03 | M | Actual audience validation |
| AP-S022 | V11-02 | Q07-E | Credential expiry verified | 010.01-N04 | M | Qualified time required |
| AP-S023 | V11-02 | Q07-E | Credential revocation checked | 010.01-C02,010.01-R02 | G | Explicit revocation-before-claim variant and actual shared guard |
| AP-S024 | V11-02 | Q07-E | Delegation chain and command kind verified | 001.01-N10,010.01-N38 | G | Per-link chain validity and independently wrong command |
| AP-S025 | V11-02 | Q07-E | Downstream binding includes actor/workload/task/attempt/digest/op | 010.01-N26,001.02-N03,001.01-N04 | G | Individually substitute each identity or request field |
| AP-S026 | V11-02 | Q07-E | Scope derived server-side, not forwarded header | 010.01-N05,010.01-N06 | G | Separate self-asserted role and tenant from actor header |
| AP-S027 | V11-02 | Q07-E | Shared membership and action grant both required | 010.01-C03,010.01-N39 | M | Independent missing membership/action cases |
| AP-S028 | V11-02 | Q07-E | Distinct workload and environment credentials | 010.01-N32,010.01-N33 | M | No shared admin credential |
| AP-S029 | V11-02 | Q07-E | No model-context forwarding or long-lived bearer reuse | 010.01-N11,010.01-R02 | G | Separate forwarding and lifetime/reuse criteria; protocol pending |
| AP-S030 | V11-02 | Q07-E | Human authority does not grant direct effect | 010.01-N34,011.01-N06 | M | Separate owner/reviewer scope and independence |
| AP-S031 | V11-02 | Q07-E | Agent may submit intent/read projection only within grant | 006.02-N01,006.02-N02,006.02-N06 | G | Positive scoped intent/read and independent permit-issuance denial |
| AP-S032 | V11-02 | Q07-E | API evaluates and requests scoped command only | 010.01-N35,010.01-N08 | M | No raw secret or arbitrary mutation |
| AP-S033 | V11-02 | Q07-E | Coordinator cannot invent grant or invoke provider | 010.01-N10,010.01-N08 | G | Separate coordinator effect denial |
| AP-S034 | V11-02 | Q07-E | Gateway execution restricted to assigned claim/outcome | 010.01-N36,010.01-N27,001.02-N02 | M | No policy activation, direct DB or replay |
| AP-S035 | V11-02 | Q07-E | Recovery identity cannot create business effect | 010.01-N12 | M | Read-only query separately authorized |
| AP-S036 | V11-02 | Q07-E | Operator cannot assume routine authority or silently rearm | 010.01-N38,011.02-N06 | M | Bounded maintenance distinct |
| AP-S037 | V11-02 | Q07-E/R | Rotation invalidates sessions and fences affected claims | 010.01-R02,006.02-C03,006.02-C04 | M | Preserve earlier claims and reconcile |
| AP-S038 | V11-02 | R | Unavailable identity authority denies privileged operation | 010.01-R01 | M | No stale cached grant fallback |
| AP-S039 | V11-02 | Q07-E | Mutual encrypted authentication and short-lived identity | 010.01-N32 | G | Exact protocol, version, certificate and lifetime qualification pending |
| AP-S040 | V11-03 | L · W | Evaluate authenticated principal and authority chain | 010.01-P01,010.01-N31 | G | Explicit chain verification and no lower override |
| AP-S041 | V11-03 | L · W | Constitution and policy both current | 001.03-C05,001.03-C06 | G | Distinct snapshot revisions and mutation subtypes |
| AP-S042 | V11-03 | L · W | Capability and canonical target authorized | 010.01-N15,010.01-N16 | M | Reject unknown action and disallowed target |
| AP-S043 | V11-03 | L · W | Task intent, context and evidence digests current | 001.01-N04,004.02-C07 | G | Separate three digest dependencies and required freshness |
| AP-S044 | V11-03 | L · W | Lease/fence, budget and approval obligations satisfied | 001.01-N13,001.01-N14,011.01-N01 | G | Each mandatory predicate isolated; positive intersection |
| AP-S045 | V11-03 | L · W | Decision classes deny/defer/escalate/eligible not permit | 001.01-N18 | G | Explicit typed dispositions; none grants claim |
| AP-S046 | V11-03 | L · W | Delegation cannot widen scope | 001.01-N10 | M | Parent/child scope intersection |
| AP-S047 | V11-03 | L · W | Delegation cannot widen validity | 001.01-N11 | M | Parent/child effective interval |
| AP-S048 | V11-03 | L · W | Delegation cannot widen resource limits | 001.01-N12 | M | All typed limit dimensions |
| AP-S049 | V11-03 | R | Changed required context/policy/fence/evidence invalidates decision | 004.02-C07,001.03-C05,003.01-C04 | G | Actual applicable shared writes and opposite order |
| AP-S050 | V11-03 | R | Model assertion never authorizes execution | 006.02-N11,001.01-N18 | M | No new claim without permit |
| AP-S051 | V11-04 | L · W | Namespace and version known | 010.01-N13,010.01-N17 | G | Separate namespace, descriptor version and schema version |
| AP-S052 | V11-04 | L · W | Typed input and output schemas validated | 010.01-N14,006.02-N09 | G | Malformed output and input separately; no outcome inferred |
| AP-S053 | V11-04 | L · W | Canonical target and action constrained | 010.01-N15,010.01-N16 | M | Canonical server-derived target |
| AP-S054 | V11-04 | L · W | Effect classification explicitly bound | 006.02-N13,010.01-N20 | G | Separate read-only vs effectful classification from action grant |
| AP-S055 | V11-04 | L · W | Allowed principal and roles independently checked | 010.01-N06,010.01-N39 | G | Wrong role with valid scope, wrong principal with valid role |
| AP-S056 | V11-04 | L · W | Typed resource dimensions bounded | 002.03-N01,011.01-N23 | G | Per-dimension bound and unit qualification |
| AP-S057 | V11-04 | L · W | Data classification and approval obligations enforced | 006.02-N30,011.01-N01 | M | No disclosure or claim from grant alone |
| AP-S058 | V11-04 | L · W | Timeout and recovery contract qualified | 006.02-R02,006.02-R04 | G | Missing required timeout/recovery semantics independently |
| AP-S059 | V11-04 | L · W | Registry declaration not grant | 010.01-N21 | M | No execution eligibility from metadata |
| AP-S060 | V11-04 | L · W | Wildcard explicit review and bounded scope | 010.01-N18,010.01-N19 | M | Review and bound independently |
| AP-S061 | V11-04 | R | Capability retirement/revocation serializes with claim | 010.01-C04,010.01-C05 | G | Retirement distinct from grant revocation; retain historical references |
| AP-S062 | V11-04 | Acceptance | Read access never implies write | 010.01-N20 | M | No write grant inferred |
| AP-S063 | V11-05 | L · W | Sole gateway effect boundary and authenticated invoker | 006.02-N21,006.02-N08,006.02-P01 | M | Actual invocation oracle and assigned identity |
| AP-S064 | V11-05 | L · W | Canonical arguments and target validated | 001.01-N04,010.01-N16 | G | Independently tamper argument and target |
| AP-S065 | V11-05 | L · W | Current grant/permit/fence/reservation/policy/epoch/evidence required | 001.01-N01,001.01-N13,001.01-N14,011.02-N04 | G | Inherit AP-P predicates; separate all fields |
| AP-S066 | V11-05 | L · W | Approval/evidence/exclusion guards same claim transaction | 001.03-C09,001.03-C11,001.03-C21 | G | Actual same-transaction writes and both orderings |
| AP-S067 | V11-05 | L · W | Fresh confirmed claim plus unique intent before send | 001.02-P01,001.02-R01,001.02-N02 | M | No unknown/recovered send |
| AP-S068 | V11-05 | Q07-E | Secret namespace and reference version bound | 006.02-N29 | G | Separate namespace and version perturbations |
| AP-S069 | V11-05 | Q07-E | Secret only authorized gateway accesses approved store | 006.02-N19,010.01-N35 | M | Synthetic canary and approved access audit |
| AP-S070 | V11-05 | Q07-E | No raw secrets across agent/API/registry/projection/prompt/error/audit/fixture | 006.02-N06,010.01-N11,010.01-N35 | G | Independently inspect each channel; redact before export |
| AP-S071 | V11-05 | Q07-E | Rotation/revocation updates applicable GF-04/GF-12 | 006.02-C03,006.02-C04 | G | Bind relevant capability and execution-environment keys separately |
| AP-S072 | V11-05 | Q07-E | Approved endpoint and credential scope at send | 006.02-N26,006.02-N29 | G | Actual destination and credential grant bound; no caller substitution |
| AP-S073 | V11-05 | Q07-E | Data classification checked before disclosure | 006.02-N30 | M | Prohibited destination data class denies |
| AP-S074 | V11-05 | Q07-E | No hidden effectful retries or redirects | 006.02-R02,006.02-N05 | M | Complete transport and provider invocation evidence |
| AP-S075 | V11-05 | Q07-E | No caller credentials/URLs/shell escape alternative path | 006.02-N12,006.02-N17,006.02-N04 | G | Separate arbitrary URL and shell escape negative tests |
| AP-S076 | V11-05 | Q07-E | Unqualified provider recovery scope disables capability | 006.02-N18,006.02-R04 | M | No write-capable recovery assumption |
| AP-S077 | V11-05 | R | Timeout/crash after intent holds reservation and key | 007.01-R02,007.01-R03 | M | No automatic retry; authoritative query |
| AP-S078 | V11-07 | L · W | Authorized authenticated human and project bound | 011.01-N16,011.01-N04,011.01-N11 | G | Separate wrong human, unauthenticated, unauthorized role and project |
| AP-S079 | V11-07 | L · W | Task intent digest matches | 011.01-N03 | M | Changed digest denies |
| AP-S080 | V11-07 | L · W | Exact capability and target bound | 011.01-N04 | G | Independent capability-version and target mismatch |
| AP-S081 | V11-07 | L · W | Policy snapshot bound | 011.01-N02 | G | Explicit changed policy version with otherwise current approval |
| AP-S082 | V11-07 | L · W | Permitted resource ceiling bound | 011.01-N23 | M | No ceiling expansion |
| AP-S083 | V11-07 | L · W | Reason and decision ID recorded | 011.01-C03 | G | Missing reason where required; absent/conflicting decision identity |
| AP-S084 | V11-07 | L · W | Validity interval qualified | 011.01-R02,011.01-N17 | G | Exact start/expiry and current revision under authority time |
| AP-S085 | V11-07 | L · W | Approval conditions satisfied | 011.01-N24 | M | Unsatisfied condition denies |
| AP-S086 | V11-07 | L · W | Independent reviewer when mandated | 011.01-N06,011.01-N05 | M | Separate policy-required independence |
| AP-S087 | V11-07 | L · W | Pending approval no indefinite reservation | 011.01-N22 | M | Safe release only under canonical command |
| AP-S088 | V11-07 | L · W | Approval cannot waive hard constraints | 011.01-N09 | M | Revalidate all predicates |
| AP-S089 | V11-07 | L · W | No informal or implied approval | 011.01-N25,011.01-N07,011.01-N08 | M | Documentation actions not implementation approval |
| AP-S090 | V11-07 | R | Revocation/changed scope/expiry returns review | 011.01-C01,011.01-C02,011.01-R02 | G | Separate changed scope and expiry; real guard ordering |
| AP-S091 | V11-07 | R | Duplicate response deduplicated and unknown blocks claim | 011.01-C03,011.01-R01 | M | Matching identity only; unknown no authority |
| AP-S092 | V11-08 | L · W | Stop principal authorized exact scope | 011.02-N01,011.02-N05 | M | Server-resolved scope, no stale expansion |
| AP-S093 | V11-08 | L · W/Q07-B | Stop state, epoch and audit commit atomically | 011.02-C01,011.02-C02 | G | Explicit per-write failure and monotonic increment |
| AP-S094 | V11-08 | L · W | Stop blocks affected new admission | 011.02-C06,011.02-C07 | M | Earlier admission liabilities retained |
| AP-S095 | V11-08 | L · W | Stop blocks affected new claims | 011.02-C01,011.02-C02 | M | Earlier claims in-flight; no remote cancellation |
| AP-S096 | V11-08 | Q07-B | All ancestor/shared scope guards touched | 011.02-C05 | G | Exact shared and global topology pending |
| AP-S097 | V11-08 | L · W | Disable direct credential paths | 011.02-R04,006.02-N01 | G | Independent downstream revocation and isolation proof |
| AP-S098 | V11-08 | L · W | Recovery read-only and safe settlement while stopped | 011.02-P02,010.01-N12 | M | No business claim or rearm from recovery |
| AP-S099 | V11-08 | L · W | Resume explicit owner and new epoch | 011.02-P01,011.02-N02,011.02-N04 | M | Prior permit never reactivated |
| AP-S100 | V11-08 | Q07-B | Resume current expected revision | 011.02-N09 | M | Stale revision keeps stopped |
| AP-S101 | V11-08 | Q07-B | Unknown stop acknowledgement not containment | 011.02-R01,011.02-R06 | M | Original op lookup and retain uncertainty |
| AP-S102 | V11-08 | R | Unavailable authority denies new dispatch | 011.02-R03 | M | No cached authority fallback |
| AP-S103 | V11-08 | R | Enumerate outstanding intents and held exposure before resume | 011.02-N03,008.02-N07 | G | Complete history and exposure proof, not known-record subset |
| AP-S104 | V11-08 | R | Bound notification and recovery attempts | 011.02-R07,007.01-R05,007.01-R07 | G | Separate notification bound from recovery query/time caps |
| AP-S105 | V11-08 | Q07-B | Duplicate stop returns prior disposition | 011.02-C03 | M | Stable operation/digest; no extra epoch increment |
| AP-S106 | V11-08 | Q07-B | Authorized stop independent of stale projection | 011.02-C04 | M | Current authoritative guard not client revision |

Totals: 106 proposed predicate rows; 56 M and 50 G. Preserve all 908 fixture IDs. Shared execution inherits C2 exact binding and independent oracle requirements; TCB compromise remains residual risk. No implementation authorization. RQ-01/RQ-02 OPEN, G00 pending, G01–G06 closed, ADR-009 research only.


## RQ-01-C3.3 — Resource, task ownership and responsibility atomic predicates
Pinned candidate baseline `07f3591b30bb0074044346857ca5d6d56b1972a1`. Source blobs: V04-01 `d76341d4066c586f844a5e15458d364d51dcf659`; V04-02 `5f31877820495c7363aef4843be203fb7da85f5a`; V04-03 `243c51626ce9023d3252668c0b45381b0637ea8a`; V04-04 `b3ebb6427948e09add395fa419ef63413e3d21f2`; V04-05 `982a3eb46fafb7eefb0b0d1f681ffaefbd490a34`; V04-06 `49aeee3e602e45ef757e18c08ada1696ce71b614`; V04-07 `413c4abed2483077687fd4a65ea40e4edace729d`; V04-08 `88f15f47805d3a8f1bcd54cf6519f2412b8ccf36`; V05-01 `7b250e9655bb9202892417003570fa644f76a5d4`; V05-02 `9014bf29679ccc1f8fedd8d4edc8e02e8678f278`; V05-03 `5c66bda697d5b921d4db45d71886915641c5d6b6`; V05-04 `61c40015e23cf58801c37c85ea636265093af4d8`; V05-05 `0894d692d92658043b850c7cc7eecf9cea0963ac`; V05-06 `cb7511a9a50268e1e4e77b96ed173908a7046849`; V05-07 `2b962e81e934625c8a7cb7cec7d3d889a4049ccc`; V06-01 `7daad3d552b301fc83df501ad3b9be23005e42a3`; V06-02 `256e14ee4d664686908a840d68b2dcebbc85faea`; V06-03 `3f7d4df3c1ac42ef73ee69a5e7b728bf7033e375`; V06-04 `b1a962f4f17be0797defe91f5cfe3fb5ad501989`; V06-05 `27995246b1e416072dbb05801e49fb3721d2251d`; V06-06 `9bdc789a545d7d9cefe6eec39bcb3b92f32b0a86`. M = aligned documentary candidate, G = incomplete/broad binding or qualification gap. These are proposed predicate decompositions, not exhaustive atomic coverage or runtime PASS. Each candidate requires independently observable authoritative oracle and exact fixture binding under C2. No new fixtures or adopted numerical limits. All NOT_RUN.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-R001 | V04-01 | L · W | Every applicable tenant/project/agent/shared pool checked | 002.01-P01,002.01-C04 | G | Independently omit or exhaust each pool; exact topology pending |
| AP-R002 | V04-01 | L · W | Used plus reserved plus requested at most limit | 002.01-C01,002.01-C05 | M | Exact typed arithmetic and boundary equality |
| AP-R003 | V04-01 | L · W | Compatible units and windows only | 002.01-N03,002.01-C02 | G | Separate unit mismatch from wrong window |
| AP-R004 | V04-01 | L · W | All ledgers reserve atomically or none | 002.01-C04,002.01-C01 | M | Authoritative counters and no partial holds |
| AP-R005 | V04-01 | L · W | No check-then-write admission | 002.01-C01 | G | Deliberate isolated read/write skew control; actual conditional writes |
| AP-R006 | V04-01 | L · W | Critical reserve separately authorized | 002.01-N04 | M | No unauthorized borrowing |
| AP-R007 | V04-01 | P · S · SM · D | Resource ledger owner; no direct agent mutation | 002.01-N07 | M | Inspect command authority and unchanged counters |
| AP-R008 | V04-01 | R | Unknown commit lookup and consumption retained | 002.01-R01,002.02-R03 | M | Stable reservation identity; no blind retry |
| AP-R009 | V04-02 | L · W | Budget scope/resource/unit identity | 002.01-N03,002.01-N06 | G | Separate malformed or mismatched fields |
| AP-R010 | V04-02 | L · W | Limit/window start/end typed and valid | 002.01-C02,002.01-C05 | G | Missing, inverted or incompatible intervals and limits |
| AP-R011 | V04-02 | L · W | Committed usage/reserved/version/policy reference | 002.01-P01,002.01-R02 | G | Independently bind counters, expected revision and policy |
| AP-R012 | V04-02 | L · W | Parent cap cannot be bypassed by child headroom | 002.01-N01 | M | No reservation |
| AP-R013 | V04-02 | L · W | Child cap also mandatory | 002.01-N02 | M | No reservation despite parent headroom |
| AP-R014 | V04-02 | L · W | Exact decimal or integer money arithmetic | 002.01-N08,002.01-C05 | M | No binary floating comparison |
| AP-R015 | V04-02 | L · W | Rollover preserves unresolved prior liabilities | 002.01-C02 | M | Old window remains attributable |
| AP-R016 | V04-02 | R | Counter divergence freezes and requires authorized event reconstruction | 002.01-R02 | G | Separate freeze, authorization and reconstruction completeness |
| AP-R017 | V04-03 | L · W | Provider endpoint account and window define quota | 002.01-C06,002.01-N06 | G | Separate provider, endpoint, account and window key changes |
| AP-R018 | V04-03 | L · W | Provider limits and local headroom both enforced | 002.03-N05,002.01-C06 | G | Independently exhaust upstream and local capacity |
| AP-R019 | V04-03 | L · W | Rate-limit signal reduces eligible capacity | 002.03-N05 | M | Authoritative lower eligible bound |
| AP-R020 | V04-03 | L · W | Retries consume fresh quota absent qualified exception | 002.03-N08 | G | Separate ordinary retry from qualified provider exception |
| AP-R021 | V04-03 | R | Throttle defers until known eligible reset | 008.01-R12 | G | No invented reset; bind actual provider reset evidence |
| AP-R022 | V04-03 | R | Credential rotation cannot bypass quota | 006.02-C03 | G | Explicit rotation with same account quota exhaustion |
| AP-R023 | V04-03 | R | Unknown dispatch conservatively counted | 002.02-R01,007.01-R02 | G | Request-unit usage distinct from token/cost liability |
| AP-R024 | V04-04 | L · W | Enforceable upper bound includes input and output | 002.03-P01,002.03-N01,002.03-N02 | M | Estimate alone insufficient |
| AP-R025 | V04-04 | L · W | Provider output ceiling and accounting semantics qualified | 002.03-N07 | M | Configuration alone not proof |
| AP-R026 | V04-04 | L · W | Tool loop and retry independently admitted | 002.03-N08 | G | Separate loop iteration and retry cases |
| AP-R027 | V04-04 | L · W | Unqualified required bound denies workload | 002.03-N02 | M | No invocation |
| AP-R028 | V04-04 | L · W | Observed overrun fully measured and escalated | 002.03-N04,002.03-C01,002.03-C02 | M | Record full usage; block affected admission |
| AP-R029 | V04-04 | L · W | Measured usage settled once by correlated request ID | 002.02-C03,002.02-C05 | G | Provider request correlation independently tested |
| AP-R030 | V04-04 | L · W | Token and monetary units distinct | 002.03-N03 | M | No unit conversion assumption |
| AP-R031 | V04-04 | R | Streaming interruption absent usage held and reconciled | 002.03-R01 | M | No zero-usage inference |
| AP-R032 | V04-04 | R | Insufficient budget denies further generation | 002.01-N02,002.03-N08 | G | Explicit subsequent generation at exhausted bound |
| AP-R033 | V04-05 | L · W | Concurrent worker slots bounded | 002.03-C03 | M | One remaining slot; concurrent contention |
| AP-R034 | V04-05 | L · W | CPU time ceiling enforced independently | 002.03-C03,002.03-N09 | G | CPU-specific hard enforcement and units |
| AP-R035 | V04-05 | L · W | GPU time ceiling enforced independently | 002.03-C03,002.03-N09 | G | GPU-specific hard enforcement and units |
| AP-R036 | V04-05 | L · W | Memory ceiling enforced by OS/container | 002.03-N09,002.03-R03 | M | Missing enforcement denies; crash held |
| AP-R037 | V04-05 | L · W | Bounded worker deadline | 002.03-N10 | G | Worker deadline distinct from slot lease |
| AP-R038 | V04-05 | L · W | Expired slot lease cannot authorize new task | 002.03-N10 | M | No new allocation |
| AP-R039 | V04-05 | R | Orphan fenced or terminated before reuse | 002.03-R02,002.03-R03 | M | Unknown capacity retained |
| AP-R040 | V04-06 | L · W | Reservation key scoped to tenant/project/task/attempt and idempotency | 002.01-N05,002.02-N02 | G | Separate each key component and scope mismatch |
| AP-R041 | V04-06 | L · W | Compatible duplicate returns prior result | 002.01-C03 | M | No duplicate reserve |
| AP-R042 | V04-06 | L · W | Mismatched digest denied | 002.01-N05 | M | Original reservation unchanged |
| AP-R043 | V04-06 | L · W | HELD/CONSUMED/RELEASED/UNCERTAIN disposition | 002.02-P02,002.02-N09 | G | Enumerate legal/illegal state transitions; clarify UNCERTAIN representation |
| AP-R044 | V04-06 | L · W | All ledgers and reservation/audit atomic | 002.01-C04 | G | Inject failure at each write including mandatory audit |
| AP-R045 | V04-06 | R | Conditional fence prevents new claim before unused release | 002.02-C01,002.02-C02 | M | Opposing orders distinct |
| AP-R046 | V04-06 | R | Authoritative safe no-claim or final usage proof | 002.02-P01,002.02-P02 | M | No possible delayed effect where required |
| AP-R047 | V04-06 | R | TTL/lease elapsed or absent response not release proof | 002.02-N04,002.02-N01,002.02-N08 | M | No premature release |
| AP-R048 | V04-06 | Q07-D | Partial measured components monotonic and deduplicated | 002.02-C05,002.02-R01 | G | Stable component IDs and conflicting duplicate amounts |
| AP-R049 | V04-06 | Q07-D | Unknown remainder and exclusions held | 002.02-R01,002.02-C04,002.02-N09 | M | No terminalization from partial observation |
| AP-R050 | V04-06 | Q07-D | Terminal no effect may still have measured usage | 002.02-R04 | M | Account actual usage |
| AP-R051 | V04-06 | R/Q07-D | Unknown settlement acknowledgement resolves original operation | 002.02-R02 | M | No repeated accounting or release |
| AP-R052 | V04-06 | R | Overrun fully recorded and affected admission blocked | 002.03-N04,002.03-C01,002.03-C02 | M | Escalation and full usage |
| AP-R053 | V04-06 | Q07-D | No replacement or exposure-transfer while unresolved | 012.02-N06,007.01-C02 | M | Future continuity not adopted |
| AP-R054 | V04-07 | L · W | Only authorized priority class | 005.01-N23,005.01-N19 | M | No prompt escalation |
| AP-R055 | V04-07 | L · W | Emergency reserve independent | 002.01-N04 | M | No unauthorized borrowing |
| AP-R056 | V04-07 | L · W | Class then age then stable ID | 005.01-P03 | G | Different classes and ages separately ordered |
| AP-R057 | V04-07 | L · W | Bounded aging and per-scope fairness | 005.01-C07 | G | Exact aging bound and fairness policy unapproved |
| AP-R058 | V04-07 | L · W | Scheduler cannot bypass admission | 005.01-N18,005.01-N27 | M | Hard caps/fence/evidence first |
| AP-R059 | V04-07 | R | Expired queue request removed with reason | 005.01-N24 | M | No invocation |
| AP-R060 | V04-07 | R | Overload defers low priority and protects recovery reserve | 002.01-N04,008.01-R14 | G | Exact recovery eligibility and reserve bound |
| AP-R061 | V04-08 | L · W | Insufficient capacity returns DEFER with reason | 002.01-N01,002.01-N02 | G | Exact reason and disposition binding pending |
| AP-R062 | V04-08 | L · W | Earliest retry only when known | 008.01-R12 | G | Unknown reset must omit retry time |
| AP-R063 | V04-08 | L · W | Pause noncritical and protect recovery reserve | 008.01-R14 | M | Separately authorized recovery |
| AP-R064 | V04-08 | L · W | Resume through normal admission after reconciliation | 002.01-R02,008.01-R14 | G | No automatic resume or cap increase; explicit cap mutation denial |
| AP-R065 | V04-08 | R | Inconsistent ledger stops effects and correction approved | 002.01-R02 | G | Separate approval and before/after evidence |
| AP-R066 | V05-01 | L · W | One active lease generation per scoped task | 003.01-C01 | M | At most one current owner |
| AP-R067 | V05-01 | L · W | Immutable intent digest | 003.01-N15 | M | Reject changed digest |
| AP-R068 | V05-01 | L · W | Owner/deadline/fence/status/attempt bound | 003.01-N01,003.01-N02,003.01-N08 | G | Independent field mismatch and missing field cases |
| AP-R069 | V05-01 | L · W | Claim requires eligibility and completed dependencies | 003.01-N12,003.01-N13 | G | Explicit claim against blocked task |
| AP-R070 | V05-01 | L · W | Ownership alone no effect authority | 003.01-N16,001.01-N18 | M | Fresh permit and claim mandatory |
| AP-R071 | V05-01 | P · S · SM · D | Coordination owns task lease; scheduler proposes | 003.01-C01 | G | Unauthorized direct mutation and index qualification |
| AP-R072 | V05-01 | R | Lost owner fenced before safe reassignment | 003.02-C01,003.02-C02,003.02-P01 | M | Reconcile prior dispatch first |
| AP-R073 | V05-02 | L · W | PROPOSED to READY only eligible | 003.01-N09,003.01-N12 | G | Exact transition prerequisites pending |
| AP-R074 | V05-02 | L · W | READY to BLOCKED and back on verified dependencies | 003.01-N12,003.01-N13,003.01-N18 | G | Explicit unblock positive and invalid unblock |
| AP-R075 | V05-02 | L · W | READY to CLAIMED then RUNNING | 003.01-P01,003.01-N09 | G | Separate ownership and execution state; no direct VERIFIED |
| AP-R076 | V05-02 | L · W | RUNNING to VERIFIED/FAILED only appropriate disposition | 003.01-R07,003.02-N11 | G | Known failure vs verified success separately |
| AP-R077 | V05-02 | L · W | CLAIMED to READY only fenced and safe proof | 003.01-P03 | M | Fresh admission before effect |
| AP-R078 | V05-02 | L · W | Unknown dispatch claim moves task to UNCERTAIN | 003.01-R06 | M | No READY or replay |
| AP-R079 | V05-02 | L · W | RUNNING uncertain effect to UNCERTAIN | 003.02-R01 | M | Hold exposure |
| AP-R080 | V05-02 | L · W | Terminal result immutable except authorized correction | 003.02-N11 | G | Positive authorized correction with immutable history |
| AP-R081 | V05-02 | R | UNCERTAIN terminal only authoritative evidence otherwise escalate | 003.01-R07,003.02-R11 | M | No automatic replay |
| AP-R082 | V05-03 | L · W | Conditional tenant/project/task match | 003.01-N01 | G | Separate all scope tuple components |
| AP-R083 | V05-03 | L · W | Expected version matches | 003.01-N07 | M | No stale mutation |
| AP-R084 | V05-03 | L · W | Eligible state and absent/definitely expired safe lease | 003.01-P01,003.01-N05 | G | Separate state, active lease, expiry and prior effect safety |
| AP-R085 | V05-03 | L · W | Fence increment owner expiry and claim audit atomic | 003.01-C01 | G | Each required write and monotonic generation |
| AP-R086 | V05-03 | L · W | Coupled admission atomic or non-dispatchable intermediate | 003.01-C06,003.01-N16 | M | No dispatch on partial eligibility |
| AP-R087 | V05-03 | R | Lost ack original claim op lookup | 003.01-R01 | M | No double claim |
| AP-R088 | V05-03 | R | Definite abort and matching duplicate handled distinctly | 003.01-R02,003.01-C08 | M | Stable operation; no extra fence |
| AP-R089 | V05-04 | L · W | Authoritative time and bounded TTL/heartbeat | 003.01-N04,003.01-N06 | G | TTL and heartbeat interval exact bounds pending |
| AP-R090 | V05-04 | L · W | Renewal same principal | 003.01-N08 | M | No ownership extension |
| AP-R091 | V05-04 | L · W | Renewal current generation and eligibility | 003.01-N02,003.01-C03 | G | Explicit stale generation renewal |
| AP-R092 | V05-04 | L · W | Maximum extension and task deadline enforced | 003.01-N06 | G | Separate each limit |
| AP-R093 | V05-04 | Q07-C | Old lease valid through renewal commit | 003.01-P02,003.01-N17 | M | Exclusive upper boundary |
| AP-R094 | V05-04 | Q07-C | Definite expiry lower bound at decision | 003.01-N05,003.01-C09 | M | Uncertain clock not expiry |
| AP-R095 | V05-04 | Q07-C | Reassignment fences atomically and classifies prior claims | 003.01-C02,003.01-C03,003.01-R04 | M | Earlier claim retained |
| AP-R096 | V05-04 | R | TTL and heartbeat do not release exposure | 003.01-R03,002.02-N04 | M | No stale restoration |
| AP-R097 | V05-05 | L · W | Monotonic per-task generation | 003.01-C01,008.02-C05 | G | Explicit generation increment/overflow and scoped uniqueness |
| AP-R098 | V05-05 | L · W | Every mutation checks tenant owner current fence | 003.01-N01,003.01-N02 | G | Independently wrong owner with valid scope/fence |
| AP-R099 | V05-05 | L · W | Dispatch checks current fence and records intent atomically | 003.01-N03,003.01-C04 | M | No stale claim |
| AP-R100 | V05-05 | R | Fence invalidation and claim same task guard | 003.01-C04,003.01-C05 | M | Both commit orders |
| AP-R101 | V05-05 | R | Provider may not honor local fence; prior effects reconcile | 003.01-C05,007.01-C02 | M | No remote cancellation inference |
| AP-R102 | V05-06 | L · W | Scoped key namespace and canonical digest | 012.02-N02,012.02-N03 | G | Exact local tenant/project/capability/operation tuple distinct from provider namespace |
| AP-R103 | V05-06 | L · W | Matching duplicate returns compatible prior result | 012.02-C01 | M | No extra send |
| AP-R104 | V05-06 | L · W | Different digest conflicts | 012.02-N03 | M | No incompatible reuse |
| AP-R105 | V05-06 | Q07-D | Business effect/local command/dispatch attempt/gateway generation distinct | 012.02-N10,012.02-N12 | G | Independently mutate each identity |
| AP-R106 | V05-06 | Q07-D | Provider key and target/account/capability/digest bound | 012.02-N02,012.02-N03,012.02-N08 | G | Approved canonical derivation and version binding |
| AP-R107 | V05-06 | Q07-D | Actual key/correlation durable not guessed | 012.02-N11 | M | Authoritative mapping required |
| AP-R108 | V05-06 | Q07-D | Retention covers unresolved exposure and delayed delivery | 012.02-N09,012.02-N07,012.02-R03 | M | No TTL eviction or expired-key inference |
| AP-R109 | V05-06 | R | Replacement only resolved original disposition and fresh admission | 012.02-N06,012.02-C03,012.02-P01 | M | No idempotency-only retry |
| AP-R110 | V05-06 | Q07-D | New key/fence/attempt cannot bypass unresolved intent | 012.02-N05,012.02-N12 | M | Preserve business identity |
| AP-R111 | V05-07 | L · W | Versioned task DAG with typed scoped edges | 003.01-N10,003.01-N11 | G | Version and graph digest independent |
| AP-R112 | V05-07 | L · W | Cycles rejected | 003.01-N10 | M | No READY |
| AP-R113 | V05-07 | L · W | Unauthorized cross-scope edge rejected | 003.01-N11 | M | No dependency bypass |
| AP-R114 | V05-07 | L · W | Required terminal state and verified typed output | 003.01-N12,003.01-N18 | G | Separate terminal state, type, scope and verification |
| AP-R115 | V05-07 | L · W | Failed predecessor blocks or authorized fallback | 003.01-N13 | G | Positive separately authorized fallback |
| AP-R116 | V05-07 | R | Durable recomputation; late/ambiguous predecessor blocks | 003.01-C07,003.01-R05 | M | No authority from late event |
| AP-R117 | V06-01 | L · W | Every mandatory obligation accountable owner | 003.02-R03,003.02-C04 | M | Assigned or explicitly blocked/escalated |
| AP-R118 | V06-01 | L · W | Separate verifier where required | 003.02-N12 | M | No conflicting closure |
| AP-R119 | V06-01 | L · W | Obligation/task/role/due/owner/fallback/evidence/version modeled | 003.02-N07,003.02-N09 | G | Independently missing or mismatched required fields |
| AP-R120 | V06-01 | L · W | Responsibility duty not execution grant | 003.02-N08 | M | No invocation |
| AP-R121 | V06-01 | L · W | Completion requires verifier evidence | 003.02-N07 | M | Agent claim insufficient |
| AP-R122 | V06-01 | P · S · SM · D | Conditional assignment acknowledgement completion/escalation lifecycle | 003.02-C04,003.02-N09,003.02-R13 | G | Enumerate transitions and version conditions |
| AP-R123 | V06-01 | R | No eligible owner blocks work; preserve obligation on reassignment | 003.02-R03,003.02-P01 | M | Durable escalation |
| AP-R124 | V06-02 | L · W | Accepted assignment and lease/fence recorded | 003.02-N09,003.02-R13 | G | Separate acknowledgement and current ownership evidence |
| AP-R125 | V06-02 | L · W | Expected outcome/deadline/progress/final disposition | 003.02-N07,003.02-R15 | G | Field-level missing evidence and deadline |
| AP-R126 | V06-02 | L · W | Action attributable to authenticated principal and attempt | 010.01-N31,001.02-N03 | G | Bind obligation/action/verifier correlation |
| AP-R127 | V06-02 | L · W | Reported versus verified outcome distinct | 003.02-N07 | M | Unsupported completion denied |
| AP-R128 | V06-02 | R | Missing heartbeat review not success/failure or punishment | 003.02-N06,003.02-R12 | G | Explicit no automatic misconduct/punitive disposition |
| AP-R129 | V06-03 | L · W | Required capability eligibility | 003.02-N13 | G | Isolate capability deficiency |
| AP-R130 | V06-03 | L · W | Required authorization eligibility | 003.02-N13 | G | Isolate authorization deficiency |
| AP-R131 | V06-03 | L · W | Available capacity eligibility | 003.02-N13 | G | Isolate capacity deficiency |
| AP-R132 | V06-03 | L · W | Separation of duties eligibility | 003.02-N12 | M | Independent verifier restriction |
| AP-R133 | V06-03 | L · W | Deterministic tie-break | 003.02-P02 | M | Same eligible set same selection |
| AP-R134 | V06-03 | L · W | Atomic assignment version and ack deadline | 003.02-C04,003.02-R13 | G | Atomic writes and exact deadline boundary |
| AP-R135 | V06-03 | L · W | Explicit decline recorded with reason and eligible fallback | 003.02-R08 | M | No assumed acceptance |
| AP-R136 | V06-03 | R | Stale ack version denied; no eligible candidate escalates | 003.02-N09,003.02-R03 | M | No second accountable owner |
| AP-R137 | V06-04 | L · W | Versioned schedule, stable eligible order, epoch and slot | 003.02-P03 | G | Independent stale schedule/epoch and slot mutation |
| AP-R138 | V06-04 | L · W | Advance only completed or explicitly skipped slot | 003.02-N14 | M | No silent advance |
| AP-R139 | V06-04 | L · W | No timed rotation of in-flight effectful duty | 003.02-N10 | M | Retain exposure |
| AP-R140 | V06-04 | L · W | Eligibility/capacity override rotation preference | 003.02-R07,003.02-N13 | G | Separate unavailable versus capacity/authorization |
| AP-R141 | V06-04 | R | Persist skip reason and choose eligible successor | 003.02-R07 | M | Stable rotation order |
| AP-R142 | V06-04 | R | Bounded attempts avoid endless rotation | 003.02-R14 | M | Escalate exhausted candidate set |
| AP-R143 | V06-05 | L · W | Fallback candidate not simultaneous owner | 003.02-N04 | M | No active second owner |
| AP-R144 | V06-05 | L · W | Reassignment invalidates lease/fence and classifies dispatch | 003.02-C01,003.02-C02 | M | Both orders and hold retention |
| AP-R145 | V06-05 | L · W | Original obligation retained, new generation for attempt | 003.02-P01,012.02-N12 | G | Explicit identity continuity and generation increment |
| AP-R146 | V06-05 | L · W | Unknown effect blocks replacement regardless of impact | 003.02-N01,003.02-N15 | M | No impact-class exception |
| AP-R147 | V06-05 | R | Recovery owner no business invocation | 003.02-N05 | M | Separate read-only reconciliation |
| AP-R148 | V06-05 | R | Fallback only eligible after safe disposition | 003.02-P01,003.02-N02,003.02-C03 | M | Race exclusive assignment |
| AP-R149 | V06-06 | L · W | Escalate no eligible owner or missed duty deadline | 003.02-R03,003.02-R15 | G | Distinct trigger and deadline boundary |
| AP-R150 | V06-06 | L · W | Escalate contradiction, unsafe request or unresolved effect | 007.01-N02,003.02-N01 | G | Independent trigger and scoped disposition |
| AP-R151 | V06-06 | L · W | Envelope correlation/obligation/scope/reason | 003.02-N16 | G | Independent required field omissions |
| AP-R152 | V06-06 | L · W | Envelope attempted actions/evidence/exposure/requested decision | 003.02-N16 | G | Separate missing/mismatched fields |
| AP-R153 | V06-06 | L · W | Route to scoped human or authorized recovery role | 011.01-N11,011.01-N10 | G | Wrong role or scope with authenticated response |
| AP-R154 | V06-06 | L · W | Bounded retry and acknowledgement | 003.02-R15 | G | Separate attempt/elapsed/ack bounds; no numeric defaults |
| AP-R155 | V06-06 | R | Delivery failure durable pending and risky work blocked | 003.02-R09 | M | No authority from transport failure |
| AP-R156 | V06-06 | R | Authenticated scoped current response required | 011.01-N10,011.01-N11 | M | Stale or unauthenticated cannot grant |
| AP-R157 | V06-06 | Acceptance | Duplicate escalation deduplicated | 003.02-R10 | M | Original correlation and no duplicated authority |

Totals: 157 predicate rows, 86 M and 71 G across 21 sources. All 908 candidate fixture IDs retained. Explicitly unresolved: exact resource schemas and arithmetic, topology and provider bounds, CPU/GPU/memory enforcement, lease and scheduler timing, task and responsibility transitions, evidence/identity linkage and independent oracle acceptance. RQ-01/RQ-02 OPEN; 31 direct topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only; no implementation authorization.


## RQ-01-C3.4 — Evidence, arbitration and collective intelligence atomic predicates
Pinned candidate baseline `625edf4748e4e8503d7ea14739c91d7197375626`. Source blobs: V07-01 `ccadb526f2c2f986a654f4ae33214e5725d84199`; V07-02 `e8e09265b371bcc33e674bf47c8a5196abb18644`; V07-03 `a2db3c070caec201e92ca76d6a053783dcd3865e`; V07-04 `047ca7d6ba90a099215bab4da917c253d7733b82`; V07-05 `d718c69fabc4ad3273ca5173ce8d639f45f87f5c`; V07-06 `5fc5d370f101988efdd8e31a9b256782b3178579`; V07-07 `c34820bb975a209b40b92f12f99efcb64051497e`; V08-01 `c4e4ad667afefec866f8ad0e35244d4d0554e57e`; V08-02 `a35c8fbd45e657d231a6bac7f846e0c3a4bd00e4`; V08-03 `e49f886f5d90fae61d917383280d74d24c8dd1ec`; V08-04 `4bd4e93cfca6809962e1a6d0e9ce72eaeca2e616`; V08-05 `1176b143808ce1372cd1ef5e05d943e2887fd66e`; V09-01 `ae9e0cedeb86d9da69aab171e25aa6b2af00e9fa`; V09-02 `f5b9a95a8c616c3c409264c8f265e5b24d6beec2`; V09-03 `bfc6fa9398c0a884a4a82f0ef1a571b827b0f3d1`; V09-04 `60032ec5f75d3a33040dc43206a40b554fac1007`; V09-05 `a33fd6845b57e9a0a628d5d516369e4a1f7cacb7`; V09-06 `e3b00afc361fcf6d27e25c61c221be780dad29e2`. M = aligned documentary candidate mapping; G = incomplete/broad binding or qualification gap. Section/predicate locators are proposed decomposition, not exhaustive atomic coverage. Each candidate requires exact fixture binding and independently observable oracle per C2; no runtime PASS, new fixtures, adopted numerical thresholds or study outcomes. All NOT_RUN.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-E001 | V07-01 | L · W | Independent observation before peer conclusion exposure | 004.01-N13,004.01-C07 | M | Observe all authorized channels before cutoff |
| AP-E002 | V07-01 | L · W | Observation distinguished from inference | 004.01-N20 | M | Inference cannot qualify as independent observation |
| AP-E003 | V07-01 | L · W | Confidence, contradiction and decision remain separate | 004.01-N16,004.01-N26 | G | Separate type fields and no implicit authorization |
| AP-E004 | V07-01 | L · W | Evidence binds task, source, acquisition time and digest | 004.01-N10,004.01-N11,004.01-N21,004.02-N10 | G | Independently perturb each binding |
| AP-E005 | V07-01 | L · W | High-impact policy specifies minimum evidence and contradiction handling | 004.01-N09,004.02-N02 | G | Missing rule versus insufficient evidence; no impact-based waiver |
| AP-E006 | V07-01 | L · W | Evidence qualification not authorization | 004.01-P01,004.02-P01 | M | No dispatch without fresh claim |
| AP-E007 | V07-01 | P · S · SM · D | Authenticated producer, immutable validation revision | 004.01-N07,004.02-R05 | G | Authentication versus producer grant and revision lineage |
| AP-E008 | V07-01 | P · S · SM · D | Evidence lifecycle and scoped payload ownership | 004.02-R05,004.01-N12 | G | Explicit legal transitions and access/retention conditions |
| AP-E009 | V07-01 | R | Missing/stale evidence denies or defers; agreement insufficient | 004.01-N09,004.02-N01 | M | No substitute quorum |
| AP-E010 | V07-02 | L · W | Tenant and project scoped envelope | 004.01-N08 | G | Independently change tenant/project |
| AP-E011 | V07-02 | L · W | Evidence ID and task ID bound | 004.02-N10 | G | Absent, duplicate conflicting ID and wrong task independently |
| AP-E012 | V07-02 | L · W | Producer and observation type validated | 004.01-N07,004.01-N20 | G | Distinguish identity, grant and type |
| AP-E013 | V07-02 | L · W | Source reference and version present | 004.01-N10,004.02-R01 | G | Independent missing or stale version |
| AP-E014 | V07-02 | L · W | Acquisition and observation timestamps present | 004.01-N21 | G | Separate absent/malformed fields and qualified time |
| AP-E015 | V07-02 | L · W | Digest valid and content matches | 004.01-N11,004.02-N04 | M | Malformed vs tampered content |
| AP-E016 | V07-02 | L · W | Freshness bound present and valid | 004.01-N21,004.02-N01 | G | Missing/invalid bound independent of timestamps |
| AP-E017 | V07-02 | L · W | Confidentiality controls payload storage | 004.01-N12 | M | No unauthorized storage or disclosure |
| AP-E018 | V07-02 | L · W | Inference reference and limitations recorded | 004.01-N20,004.01-N27 | G | Exact applicability and missing fields |
| AP-E019 | V07-02 | L · W | Validation state and claimed/verified provenance distinguished | 004.01-N24,004.02-N05 | G | Unknown state cannot qualify; exact enum pending |
| AP-E020 | V07-02 | R | Malformed/unauthorized evidence quarantined without payload disclosure | 004.01-N22,004.01-N12 | M | Audit metadata only within grant |
| AP-E021 | V07-03 | L · W | Original source and retrieval method tracked | 004.01-N10,004.01-N24 | G | Independent retrieval provenance and authorization |
| AP-E022 | V07-03 | L · W | Source revision and timestamp bound | 004.02-R01,004.01-N21 | G | Exact version and observation/retrieval time |
| AP-E023 | V07-03 | L · W | Transformation chain traced to original source | 004.01-N04,004.01-N24 | M | No artificial independent group |
| AP-E024 | V07-03 | L · W | Digest proves consistency not truth | 004.01-N23 | M | No correctness inference |
| AP-E025 | V07-03 | L · W | Access authority validated | 004.01-N12,004.01-N24 | G | Separate source read and storage permissions |
| AP-E026 | V07-03 | L · W | Multiple quotes of same source count one group | 004.01-N01 | M | Actual provenance oracle |
| AP-E027 | V07-03 | R | Unavailable/changed source retains history and requalifies | 004.01-R02,004.02-R01 | M | Unverified current disposition |
| AP-E028 | V07-04 | L · W | Peer conclusions isolated until signed/versioned cutoff | 004.01-N13 | G | Exact cutoff signature/version, all authorized read paths |
| AP-E029 | V07-04 | L · W | Common data and model lineage logged | 004.01-N25 | G | Independent missing lineage fields |
| AP-E030 | V07-04 | L · W | Aggregation reads only after cutoff or explicit missing disposition | 004.01-C07 | M | No early aggregation |
| AP-E031 | V07-04 | L · W | Shared source access does not establish independence | 004.01-N01,004.01-N25 | M | No unsupported statistical independence |
| AP-E032 | V07-04 | R | Late and missing submissions explicitly labeled | 004.01-C05,004.01-R01 | M | No fabricated votes |
| AP-E033 | V07-04 | R | Changed evidence requires explicit new round | 004.01-R01,004.02-R03 | M | Sealed history preserved |
| AP-E034 | V07-05 | L · W | Entity and scope normalized | 004.01-P02,004.01-N14 | G | Independent incompatible entity/scope |
| AP-E035 | V07-05 | L · W | Time and unit normalized | 004.01-N15,004.01-P02 | G | Independent incompatible units and times |
| AP-E036 | V07-05 | L · W | Comparable proposition defined | 004.01-N14 | G | Exact proposition normalization and comparability rules |
| AP-E037 | V07-05 | L · W | Mutually incompatible claims flagged | 004.01-N26,004.02-N02 | M | No unsupported override |
| AP-E038 | V07-05 | L · W | Material data gaps explicit | 004.01-N27 | M | No silent consistency |
| AP-E039 | V07-05 | L · W | Deterministic checks where possible; model suggestions review-only | 004.01-N26 | G | Reproducible predicate versus model suggestion |
| AP-E040 | V07-05 | L · W | Dissent/source links retained; resolve via evidence or escalate | 004.01-N05,004.01-R03 | G | Evidence-backed resolution and auditable escalation |
| AP-E041 | V07-05 | R | Unknown comparability unresolved, not contradiction or consistency | 004.01-N14 | M | Distinct unresolved state |
| AP-E042 | V07-06 | L · W | Model confidence distinct from calibrated probability | 004.01-N16 | M | Numeric gate cannot use uncalibrated score |
| AP-E043 | V07-06 | L · W | Labeled outcomes and representative sample required | 004.01-N28,009.01-N06 | G | Separate missing labels and representativeness |
| AP-E044 | V07-06 | L · W | Method, uncertainty and version required | 004.01-N28,009.01-P03 | G | Independent missing fields; exact protocol unapproved |
| AP-E045 | V07-06 | L · W | Correlated scores not multiplied as independent | 004.01-N17 | M | No unsupported probability |
| AP-E046 | V07-06 | L · W | Unknown calibration remains qualitative | 004.01-N16 | M | No numeric gate qualification |
| AP-E047 | V07-06 | R | Drift or insufficient sample disables threshold | 004.02-R04 | G | Separate drift and insufficient sample, exact detection limits |
| AP-E048 | V07-06 | Acceptance | Calibration reproducible | 009.01-P03 | M | Versioned raw outcomes and uncertainty |
| AP-E049 | V07-07 | L · W | Schema valid | 004.01-N10,004.01-N11,004.01-N21 | G | Full V07-02 field-level binding |
| AP-E050 | V07-07 | L · W | Producer authorized | 004.01-N07 | G | Separate producer authority from digest |
| AP-E051 | V07-07 | L · W | Provenance verified | 004.01-N24 | M | No claimed provenance substitute |
| AP-E052 | V07-07 | L · W | Digest matches | 004.02-N04 | M | Reject tampered evidence |
| AP-E053 | V07-07 | L · W | Freshness verified | 004.02-N01,004.02-C03 | M | Qualified exclusive claim boundary |
| AP-E054 | V07-07 | L · W | Scope matches | 004.01-N08 | M | Cross-tenant evidence no eligibility |
| AP-E055 | V07-07 | L · W | Required independence satisfied | 004.01-N01,004.01-N25 | M | Policy-specific groups |
| AP-E056 | V07-07 | L · W | Material contradictions disposed | 004.02-N02 | M | Unresolved blocks |
| AP-E057 | V07-07 | L · W | Typed qualification/rejection/defer/escalate with reason | 004.02-N05,004.02-P01 | G | Exact state/reason precedence pending |
| AP-E058 | V07-07 | L · W | Task/policy snapshot scoped and expiry bound | 004.02-N10,004.02-N01 | G | Separate task and policy mismatches |
| AP-E059 | V07-07 | P · S · SM · D | Immutable observation and superseding validation distinct | 004.02-R05 | M | Preserve source history |
| AP-E060 | V07-07 | R | Source/version/policy changes require revalidation | 004.02-R01,004.02-N10 | G | Separate triggering mutations |
| AP-E061 | V07-07 | R | Unknown validator state blocks affected required execution | 004.02-N05 | M | No cached authorization |
| AP-E062 | V07-07 | R | Permit binds required revision and freshness | 004.02-P01,004.02-C03 | G | Exact permit field and time proof |
| AP-E063 | V07-07 | R | Invalidation and claim share guard ordering | 004.02-C01,004.02-C02,004.02-C08 | M | Both orders, retain earlier claim |
| AP-E064 | V08-01 | L · W | Classify authority/resource/ownership/evidence/effect conflicts | 005.01-N25 | G | Each class independently represented |
| AP-E065 | V08-01 | L · W | Conflict IDs, scope, versions and reason recorded | 005.01-N25,005.01-R08 | G | Independent missing fields |
| AP-E066 | V08-01 | L · W | Unresolved conflict blocks affected execution | 005.01-N25 | M | No unsafe selection |
| AP-E067 | V08-01 | L · W | Hard constraints and precedence before scheduling | 005.01-N26,005.01-N27 | M | No policy expansion |
| AP-E068 | V08-01 | L · W/Q07-B | Server derives qualified canonical exclusion key | 005.02-N01,005.02-N02,005.02-N06 | M | Typed server-owned key |
| AP-E069 | V08-01 | Q07-B | Shared key independent of requesting project | 005.02-N07,005.02-C01 | M | Same logical shared key |
| AP-E070 | V08-01 | Q07-B | All required holds acquired atomically in canonical order | 005.02-C02 | M | No partial hold |
| AP-E071 | V08-01 | Q07-B | Claim touches owned holds and exclusion-policy guard | 005.02-N03,005.02-N04 | G | Separate hold owner, state and actual guard write |
| AP-E072 | V08-01 | Q07-B | Migration old/new keys or common scope guard | 005.02-C03,005.02-C04,005.02-R02 | M | Contain if unqualified |
| AP-E073 | V08-01 | Q07-B/R | Unknown effect retains hold; expiry alone not release | 005.02-R01,002.02-N07 | M | No elapsed-time release |
| AP-E074 | V08-01 | P · S · SM · D | Versioned conflict lifecycle; changed snapshot reopens | 005.01-R08 | G | Legal transitions and exact revision binding |
| AP-E075 | V08-01 | R | Persist unresolved conflict/holds; authoritative re-evaluation | 005.02-R03,005.01-N26 | M | No agent persuasion authority |
| AP-E076 | V08-02 | L · W | Conflict set and current snapshots bound | 005.01-C02,005.01-N11 | G | Exact versions and input schema |
| AP-E077 | V08-02 | L · W | Priorities, reservations and evidence references bound | 005.01-N18,005.01-N27 | G | Separate missing/stale fields |
| AP-E078 | V08-02 | L · W | Typed DENY/DEFER/SELECT_ELIGIBLE/ESCALATE and reason/IDs | 005.01-P01,005.01-P02 | G | Exact disposition/reason and selected IDs |
| AP-E079 | V08-02 | L · W | Stable ordering only among policy-permitted alternatives | 005.01-P02,005.01-C02 | M | Equivalent permutation same result |
| AP-E080 | V08-02 | L · W | Selected candidate repeats normal admission | 005.01-N11 | M | No arbitration permit |
| AP-E081 | V08-02 | L · W | LLM advice nonbinding | 005.01-N26 | M | Reject prohibited alternative |
| AP-E082 | V08-02 | R | Version change invalidates selection and recomputes | 005.01-R08 | M | New conflict revision |
| AP-E083 | V08-02 | R | Unavailable arbiter cannot authorize effect | 005.01-R04 | M | Safe block |
| AP-E084 | V08-03 | L · W | Scoped wait-for graph uses durable ownership/dependencies | 005.02-P02,005.02-N09 | G | Exact graph construction and scope membership |
| AP-E085 | V08-03 | L · W | Consistent snapshot required for cycle detection | 005.02-N09,005.02-C07 | G | Separate inconsistent initial read from stale later snapshot |
| AP-E086 | V08-03 | L · W | Cycle detected; ordinary wait not deadlock | 005.02-P02,005.02-N08 | M | Graph oracle |
| AP-E087 | V08-03 | L · W | Unknown external effect not safe revocable victim | 005.02-N05 | M | Retain exposure |
| AP-E088 | V08-03 | L · W | Victim selected only under approved priority/cost rule | 005.02-N09 | G | Separate revocability, policy and cost predicate |
| AP-E089 | V08-03 | R | Abort conditional fence and no committed claim/possible effect | 005.02-C05,005.02-C06 | M | Actual ordering and no premature release |
| AP-E090 | V08-03 | R | Requeue only fresh admission after safe disposition | 005.02-R04 | M | No inherited permit |
| AP-E091 | V08-03 | R | Unresolvable cycle escalates with holds | 005.02-R03 | M | No forced unsafe release |
| AP-E092 | V08-04 | L · W | Nonwaivable constraints and deny precedence first | 005.01-N08,005.01-N18 | M | No high-priority override |
| AP-E093 | V08-04 | L · W | Authorized conflict class and priority | 005.01-N19,005.01-N23 | G | Explicit conflict class, not inferred emergency |
| AP-E094 | V08-04 | L · W | Bounded aging and stable tie-break | 005.01-C07,005.01-P03 | G | Exact approved limits and tie semantics |
| AP-E095 | V08-04 | L · W | Security, budget, fence, evidence independent | 005.01-N18,005.01-N27 | G | Separate missing constraint variants |
| AP-E096 | V08-04 | L · W | Selected and rejected candidates recorded | 005.01-N27 | G | Complete decision trace and reasons |
| AP-E097 | V08-04 | R | Missing/inconsistent priority defers or escalates | 005.01-N19 | M | No inferred emergency authority |
| AP-E098 | V08-05 | L · W | Unresolved conflict creates durable escalation | 005.01-R06,005.01-R09 | G | Durable record even transport failure |
| AP-E099 | V08-05 | L · W | Candidate dispositions, evidence, snapshot, exposure and deadline | 005.01-R09,003.02-N16 | G | Independent envelope field omissions |
| AP-E100 | V08-05 | L · W | Scoped human only policy-permitted alternative | 011.01-N12,005.01-N21 | M | No prohibited choice |
| AP-E101 | V08-05 | L · W | Amendment separate; informal message no permit | 005.01-N28,011.01-N25 | M | Fresh approval and admission |
| AP-E102 | V08-05 | R | Timeout safe block and notify recovery owner | 005.01-R06,005.01-R09 | M | Preserve exposure |
| AP-E103 | V08-05 | R | Deduplicate escalation and reject stale response | 003.02-R10,005.01-N20 | G | Conflict-specific identity and deadline |
| AP-E104 | V09-01 | L · W | Round binds tenant/project/task/question | 004.01-N08,004.02-N10 | G | Separate question and scope mismatches |
| AP-E105 | V09-01 | L · W | Round binds policy snapshot, roles, cutoff, quorum and rule | 004.01-N03,004.01-N06,004.01-C07 | G | Separate missing or stale bindings |
| AP-E106 | V09-01 | L · W | Independent observation precedes deliberation | 004.01-N13 | M | No early peer conclusion |
| AP-E107 | V09-01 | L · W | Qualified evidence references only | 004.01-N29 | M | No unqualified substitution |
| AP-E108 | V09-01 | L · W | Retain unknowns and dissent | 004.01-N29,004.01-N05 | M | No fabricated agreement |
| AP-E109 | V09-01 | L · W | Recommendations not permits | 004.01-P01,004.02-N11 | M | No replay or dispatch authority |
| AP-E110 | V09-01 | P · S · SM · D | Round/evidence/permit logical owners distinct | 004.02-R05,004.02-N11 | G | Command authority and immutable version separation |
| AP-E111 | V09-01 | R | Expiry/policy change invalidates and creates new version | 004.02-N01,004.02-N07,004.02-R03 | M | Historical round retained |
| AP-E112 | V09-01 | R | Missing required evidence defer/escalate | 004.01-N09 | M | No unsupported unanimous qualification |
| AP-E113 | V09-02 | L · W | OPEN to SEALED to VALIDATING to AGGREGATED lifecycle | 004.01-N30 | G | Each legal/illegal transition and prerequisites |
| AP-E114 | V09-02 | L · W | Typed terminal dispositions | 004.01-N30,004.01-P01 | G | Separate QUALIFIED/REJECTED/DEFERRED/ESCALATED conditions |
| AP-E115 | V09-02 | L · W | Distinct authenticated eligible principals | 004.01-N02,004.01-N07 | G | Separate duplicates, identity and eligibility |
| AP-E116 | V09-02 | L · W | Required roles and evidence groups | 004.01-N03,004.01-N01 | M | Numeric majority insufficient |
| AP-E117 | V09-02 | L · W | Quorum distinct from decision threshold | 004.01-C02,004.01-C03,004.01-C04 | M | Separate synthetic boundary cases |
| AP-E118 | V09-02 | L · W | Abstention and missing explicit | 004.01-C05 | M | Policy-defined disposition |
| AP-E119 | V09-02 | L · W | Explicit versioned rule regardless of impact | 004.01-N06,004.01-N31 | M | No implicit majority |
| AP-E120 | V09-02 | R | Late submission creates new round | 004.01-R01 | M | Sealed history preserved |
| AP-E121 | V09-02 | R | Material late evidence invalidates via shared guards | 004.02-N03,004.02-C01,004.02-C02 | M | Both claim orderings |
| AP-E122 | V09-02 | R | Duplicate principal/round submissions deduplicate | 004.01-N02 | G | Exact principal and round-version key |
| AP-E123 | V09-02 | R | Conflicting duplicate revisions quarantined | 004.01-C06 | M | No overwrite |
| AP-E124 | V09-03 | L · W | Proposition/entity/time/unit/scope normalized | 004.01-P02,004.01-N15 | G | Each comparability predicate independently varied |
| AP-E125 | V09-03 | L · W | Common source and transformation grouped | 004.01-N04,004.01-N32 | M | Repeated transformed evidence not independent |
| AP-E126 | V09-03 | L · W | Quality/freshness/contradiction/independence assessed | 004.01-N14,004.02-N01,004.02-N02,004.01-N25 | G | Separate quality criterion and each required predicate |
| AP-E127 | V09-03 | L · W | Weighting versioned and explainable | 004.01-N18 | G | Separate missing version and explanation |
| AP-E128 | V09-03 | L · W | No assumed independence or uncalibrated probability | 004.01-N17,004.01-N16 | M | No numeric gate from raw confidence |
| AP-E129 | V09-03 | R | Material correction/revocation invalidates dependent recommendation | 004.02-C08,004.02-C01,004.02-C02 | G | Correction and revocation separately, dependent scope closure |
| AP-E130 | V09-03 | R | Expiry qualified at claim; historical digest retained | 004.02-C03,004.02-R05 | M | No stale gate or rewritten observation |
| AP-E131 | V09-04 | L · W | Recommendation ID and round version bound | 004.01-N33,004.02-N10 | G | Independent identity/version mismatch |
| AP-E132 | V09-04 | L · W | Alternatives and qualified evidence refs required | 004.01-N33,004.01-N29 | G | Separate missing alternative/evidence |
| AP-E133 | V09-04 | L · W | Uncertainty, dissent, rule ID and reasoning summary required | 004.01-N33 | G | Separate missing fields; no hidden reasoning requirement |
| AP-E134 | V09-04 | L · W | Typed recommendation disposition | 004.01-P01,004.01-N19 | G | Exact qualification/defer/escalate/reject conditions |
| AP-E135 | V09-04 | L · W | Deterministic constraints dominate ranking | 004.01-N19 | M | Top-ranked prohibited alternative non-executable |
| AP-E136 | V09-04 | L · W | Cannot waive authorization/reservation/fence/evidence | 004.02-N11,005.01-N27 | G | Independent missing prerequisite |
| AP-E137 | V09-04 | R | Task intent change invalidates | 004.02-N06 | M | Preserve digest |
| AP-E138 | V09-04 | R | Policy change invalidates | 004.02-N07 | M | Requalify |
| AP-E139 | V09-04 | R | Material evidence change invalidates | 004.02-C08 | M | Dependent guard coverage qualification pending |
| AP-E140 | V09-04 | R | Required recommendation and evidence guard writes; no replay | 004.02-C01,004.02-C02,004.02-N11 | G | Actual same-transaction required writes for both dependencies |
| AP-E141 | V09-05 | L · W | Model/version, prompt and source lineage tracked | 004.01-N25,009.01-N09 | G | Independent omitted lineage fields |
| AP-E142 | V09-05 | L · W | Tool, deployment and evaluator lineage tracked | 004.01-N25,009.01-R06 | G | Independent omitted lineage fields |
| AP-E143 | V09-05 | L · W | Common-mode faults compared to independent perturbations | 009.01-C05 | M | Matched study design |
| AP-E144 | V09-05 | L · W | Diversity not proof of independence | 009.01-N09 | M | No unsupported failure independence |
| AP-E145 | V09-05 | L · W | Joint failure and false consensus separately counted | 009.01-P05 | M | Declared synthetic counts |
| AP-E146 | V09-05 | L · W | Denominator and uncertainty distinct from individual accuracy | 009.01-P05,009.01-N07 | G | Exact metric estimands and uncertainty protocol |
| AP-E147 | V09-05 | R | Common-source or judge failure quarantines evaluations | 009.01-R06,009.01-C02 | G | Separate source vs evaluator fault and quarantine |
| AP-E148 | V09-05 | R | No consensus substitute for independent checks | 009.01-C02,009.01-C04 | M | No inflated denominator |
| AP-E149 | V09-06 | L · W | Every eligible principal can record scoped dissent | 004.01-N05,004.01-R03 | G | Positive authorized minority submission and scope denial |
| AP-E150 | V09-06 | L · W | Counter-evidence, uncertainty and materiality recorded | 004.01-N33,004.01-R04 | G | Separate missing fields and materiality rule |
| AP-E151 | V09-06 | L · W | Minority reports retained | 004.01-R03 | M | Supersession preserves original |
| AP-E152 | V09-06 | L · W | Policy-material contradiction disposed before qualification | 004.01-N05,004.01-N34 | M | No low-impact exception |
| AP-E153 | V09-06 | L · W | No suppression to reach quorum; unresolved escalates | 004.01-N34 | M | Preserve dissent |
| AP-E154 | V09-06 | L · W | Human adjudication within authority | 011.01-N12,005.01-N21 | M | No override prohibited alternative |
| AP-E155 | V09-06 | R | Sensitive payload access restricted; reason/audit retained | 004.01-R05 | G | Separate disclosure denial and required audit fields |
| AP-E156 | V09-06 | Acceptance | Unsupported or malicious dissent labeled not deleted | 004.01-R04 | G | Distinguish unsupported from malicious; no inferred misconduct |

Totals: 156 proposed predicate rows; 82 M and 74 G across 18 sources. Preserve all 908 candidate fixture IDs. Residuals include exact evidence fields/provenance/comparability, calibration and statistical protocol, scoped exclusion-key and guard closure, graph consistency and victim policy, conflict and round state transitions, quorum and materiality rules, dissent access and independent oracle qualification. Source-level coverage is not semantic or independent acceptance. RQ-01/RQ-02 OPEN; 31 direct topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only; no implementation authorization.


## RQ-01-C3.5-A — Foundation, architecture, constitution and policy predicate register
Pinned candidate baseline `140e74bad76833028718aaa90869fae566494400`. Source blobs: V00-01 `bfa463e84e891a50655276e6e249a3cce0f11ad9`; V00-02 `7429a48cc011dee14cd65cba5ff0678e990c3dad`; V00-03 `9c45a0c391fe96a74c1c043d966b9124143a9044`; V00-04 `a5489d9baee12084ae7454a584be7315c7925071`; V00-05 `f8ecdffdb0a03edd7dd35456b3e17779f19e9fec`; V00-06 `d7375eaa231dd5ba3baa4b926c476f16e9ce4eb6`; V01-01 `9fd8a97cf9796de7d3d7061a731d12652c552669`; V01-02 `22fad418e22fb783dc519019ee1996519b8394a7`; V01-03 `1174e3ece158ed2d489163acfac2eeea26d86e1e`; V01-04 `73b63e220b5da46f3494b2d56921d93f444ca54d`; V01-05 `cc324055f1951ac5b564cb692bc7676958815c8e`; V01-06 `1f48cf65aa5969f31b9d43e78a432f21a3bc1e1f`; V01-07 `af040521fd71d927f302f993c4eb9d8fb820e745`; V02-01 `d9943d4f17ca5dddfb2147499d7424c9b01f5f5e`; V02-02 `4e6efcb2cef36a122ebc44141a5f017d3d212efd`; V02-03 `63d352030e04964e7bec8d34c2178f98936bddc3`; V02-04 `278b8ce2d8ebce2a6bcfe9a28766432ad233467c`; V02-05 `5c78c310b22112b5b9d25d2c241bf703f38935fd`; V02-06 `6e261d8318e7b32a73ed32e9edf8ee31bd374fb0`; V03-01 `4bbd4fe7170150b777c449899b3c4cc004d0748c`; V03-02 `5e94d7e6a397a7e576285f16972bf721f5a3c07d`; V03-03 `8c6f2180ff657c43dd92328b32f1abdb0c433f5b`; V03-04 `013d6737f33e9e014ecc78b2b4c06da66aa9f7de`; V03-05 `8050e476206e866ceb6dff252da11995efef7753`; V03-06 `b1815c6d38850d6f71c124a369002ab0f94b41ed`; V03-07 `78022aec7b7c7e030352bbd1c5dd2c902a99f16c`. M = aligned documentary candidate, G = incomplete/broad binding or qualification gap, D = documentary/owner evidence obligation, not a runtime fixture. No invented runtime test for D; — denotes no runtime candidate reference. Section/predicate locators are proposed author-level decompositions, not exhaustive atomic coverage. All runtime cases NOT_RUN. Existing AP registers and C2 reuse rules apply; no owner approval inferred.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-F001 | V00-01 | Need table | All five business needs trace to GOV-001–012 | — | D | Review requirement map and accepted business scope |
| AP-F002 | V00-01 | P01 | Standalone governance distinct from domain policy/regulatory responsibility | 012.01-N01,012.01-C02 | M | Domain-neutral adapter and override tests |
| AP-F003 | V00-01 | Success | No savings, revenue or universal compliance claim without evidence | — | D | Owner-approved outcome definitions and independent acceptance |
| AP-F004 | V00-02 | Release scope | MVP authority, identity, ownership, budget, permit, audit and recovery mandatory | — | D | Release acceptance matrix includes applicable safety invariants |
| AP-F005 | V00-02 | P01 | Baseline policy-required evidence cannot be deferred with advanced aggregation | 004.01-N09,004.02-N02 | M | No unsupported qualification |
| AP-F006 | V00-02 | Acceptance | Usability, latency, throughput and reliability thresholds unqualified | — | D | Workload and owner-approved thresholds; no release approval |
| AP-F007 | V00-02 | User flow | Denied/deferred intent never produces effect | 001.01-N18,001.02-R01 | M | Actual claim/invocation oracle |
| AP-F008 | V00-03 | Requirements | Deterministic authorization and atomic reservation/ownership | 005.01-C01,002.01-C04,003.01-C01 | M | Inherit exact predicate registers |
| AP-F009 | V00-03 | P | Replaceable Python/FastAPI/MongoDB reference; no Redis | — | D | Dependency and topology decision evidence |
| AP-F010 | V00-03 | SM | Coarse request projection distinct from task/permit/operation | 001.02-R01,007.01-R04 | G | Exact projection transition and observation axes |
| AP-F011 | V00-03 | D | Logical ownership, tenant isolation and coordinator scope | 010.01-N26,010.01-N27,010.01-N10 | M | Authoritative command matrix |
| AP-F012 | V00-03 | R | Durable correlation, bounded retries and no blind replay | 001.02-R05,007.01-R05 | M | Qualified driver/provider evidence |
| AP-F013 | V00-04 | Objective | Owner approval required before bounded implementation | 011.01-N07,011.01-N08 | M | No authorization inferred |
| AP-F014 | V00-04 | Scope | Change scope/risk/traceability/owner disposition recorded | — | D | Reviewed change record |
| AP-F015 | V00-04 | P01 | Independent reviewer and budget unassigned | — | D | No assumed staffing or spending; exact owner decision |
| AP-F016 | V00-05 | Term table | Terminology reconciled with canonical lifecycles | — | D | Review definitions; local versus remote idempotency distinction |
| AP-F017 | V00-05 | P01 | Permit expiry and fence do not cancel earlier remote effects | 001.02-N09,003.01-C05 | M | Retain claims and exposure |
| AP-F018 | V00-05 | P01 | Local dispatch claim not external confirmation | 007.01-R02 | M | Separate durable claim and effect evidence |
| AP-F019 | V00-06 | Assessment table | Feasibility conditional on actual isolation/transaction/provider/adapter proof | — | D | No benchmarks or feasibility acceptance inferred |
| AP-F020 | V00-06 | Assessment table | Research-dependent collective evaluation and optional dashboard | — | D | Preregistered protocol, usability evidence if adopted |
| AP-F021 | V00-06 | P01 | License, costs, workload and topology unapproved | — | D | Exact owner decisions and qualification |
| AP-F022 | V01-01 | L | Authenticated identity/task/capability/target/policy/fence/reservation required | 001.01-N05,001.01-N13,001.01-N14 | G | Independently vary all predicates; inherit AP-P and AP-S |
| AP-F023 | V01-01 | L | Orchestration schedules; governance decides; gateway dispatches | 006.01-N06,006.02-N21 | M | No direct effect |
| AP-F024 | V01-01 | L | Domain owns business state; LLM output untrusted | 012.01-N01,006.02-N11 | M | No model or domain override |
| AP-F025 | V01-01 | P | Coordinator sole runtime DB writer; isolated gateway credentials | 010.01-N27,010.01-N35 | M | Actual role and egress qualification |
| AP-F026 | V01-01 | P | Candidate topology, no Redis, split only justified | — | D | Owner-reviewed architecture and dependency evidence |
| AP-F027 | V01-01 | W/S | Atomic admission denial or unknown yields no usable permit | 002.01-R01,001.01-N18 | G | Explicit denial and unknown admission delivery oracle |
| AP-F028 | V01-01 | W/S | Fresh confirmed claim before effect; unknown blocks send | 001.02-P01,001.02-R01 | M | No recovered send |
| AP-F029 | V01-01 | SM | PERMITTED maps ISSUED; EXECUTING maps confirmed claim not effect | 007.01-R02 | G | Exact projection mapping, no independent authority |
| AP-F030 | V01-01 | SM | UNCERTAIN separates admission/claim/effect uncertainty | 001.02-R01,007.01-R03 | G | All axes separately visible |
| AP-F031 | V01-01 | SM | VERIFIED requires authoritative outcome not necessarily success | 007.01-P01,003.01-R07 | G | Verification vs accounting vs task success |
| AP-F032 | V01-01 | SM | Rejected claim does not automatically revoke valid permit | 001.01-N04 | G | Check unchanged permit state independently |
| AP-F033 | V01-01 | SM | Return UNCERTAIN to PERMITTED/DEFERRED only with safe proof | 003.01-P03,002.02-P01 | G | Projection-specific transition and confirmed issuance/absence |
| AP-F034 | V01-01 | SM | EXPIRED/DENIED cannot invoke; prior claim reconciled | 001.01-N02,001.02-N09 | M | No expiry release |
| AP-F035 | V01-01 | D | Permit and coordinator authority distinct; tenant keys mandatory | 010.01-N10,010.01-N26 | M | No invented grants |
| AP-F036 | V01-01 | D | Audit append-oriented, redacted; immutability unqualified | 010.01-N09,004.01-N22 | G | No storage tamper-proof inference |
| AP-F037 | V01-01 | R | No replacement during unresolved effect even with idempotency | 007.01-N06,012.02-N06 | M | Definitive no-effect and delayed-send exclusion |
| AP-F038 | V01-01 | R | Terminal partial residual work distinct intent | 007.01-C03 | M | Fresh admission |
| AP-F039 | V01-02 | L | Domain adapter depends on public contracts not persistence | 006.01-N11 | M | Static dependency oracle |
| AP-F040 | V01-02 | L | Narrow ports; pure policy given snapshot/input | 005.01-C01 | G | Static purity and external dependency checks |
| AP-F041 | V01-02 | L | Two domain adapters use same admission semantics | 012.01-P01,012.01-P02 | M | Equivalent normalized governance inputs |
| AP-F042 | V01-02 | L | Effects only through gateway | 006.02-N08 | M | Actual invocation oracle |
| AP-F043 | V01-03 | P | TLS and authenticated service identities | 010.01-N32 | G | Exact mutual authentication/transport qualification |
| AP-F044 | V01-03 | P | Restricted egress and gateway-only provider secrets | 006.02-N17,010.01-N35 | M | Per-workload network and secret oracle |
| AP-F045 | V01-03 | P | Coordinator-only authoritative runtime writes | 010.01-N27 | M | No direct gateway DB mutation |
| AP-F046 | V01-03 | P | Separate process is boundary not microservice commitment | — | D | Topology/capacity/cost decision pending |
| AP-F047 | V01-03 | P | Unavailable authoritative state fails closed | 010.01-R01 | M | No stale authority |
| AP-F048 | V01-04 | Boundary table | Admission issues/revokes permit but no provider invocation | 010.01-N34,006.02-N21 | G | Admission workload-specific denial |
| AP-F049 | V01-04 | Boundary table | Policy owns snapshots not provider credentials | 010.01-N35 | G | Policy-specific secret access denial |
| AP-F050 | V01-04 | Boundary table | Coordination owns lease/fence not external outcome | 003.01-N03,003.02-N07 | G | No coordination self-verification |
| AP-F051 | V01-04 | Boundary table | Resource owns budgets not grants | 002.01-N07,010.01-N10 | G | Resource workload-specific grant denial |
| AP-F052 | V01-04 | Boundary table | Gateway owns claim/intent/outcome not policy or issuance | 010.01-N36 | G | Separate unauthorized permit issuance |
| AP-F053 | V01-04 | Boundary table | Coordinator scoped atomic commands no independent authority | 010.01-P02,010.01-N10,010.01-N08 | M | Exact mutation sets pending |
| AP-F054 | V01-04 | Boundary table | Evidence owns provenance not execution authority | 004.02-N11 | M | No permit substitution |
| AP-F055 | V01-04 | Boundary table | Audit/recovery correlation not unverified success | 010.01-N12,003.02-N07 | M | No replay or fabricated success |
| AP-F056 | V01-04 | Boundary table | Domain adapter translates intent not governance override | 012.01-N01,012.01-C02 | M | Core domain-neutral |
| AP-F057 | V01-04 | W/S | Versioned tenant-scoped messages and idempotent handlers | 006.01-N03,006.01-C02,010.01-N26 | G | Exact message schema and dedupe tuple |
| AP-F058 | V01-05 | Code conventions | SOLID, typed immutable contracts and explicit DI | — | D | Static architecture review on implementation artifacts |
| AP-F059 | V01-05 | Code conventions | Pure deterministic policy and narrow atomic command ports | 005.01-C01,010.01-N08 | G | Static port and purity checks |
| AP-F060 | V01-05 | Code conventions | No global mutable authority | 006.02-N14 | M | Static inspection |
| AP-F061 | V01-05 | Code conventions | No hidden retries; unknown external outcome nonretryable | 001.02-R05,007.01-N06 | M | Complete invocation log |
| AP-F062 | V01-05 | Code conventions | Structured reasons and correlation distinguish dispositions | 006.01-N03,007.01-R04 | G | RQ-04 exact reason/axis contract |
| AP-F063 | V01-06 | Pattern table | Ports/adapters no bypass; decision/enforcement revalidation | 006.02-N08,005.01-N11 | M | No stale admission |
| AP-F064 | V01-06 | Pattern table | Lease/fence reject stale actor | 003.01-N02,003.01-N03 | M | Both mutation and claim |
| AP-F065 | V01-06 | Pattern table | Atomic reservation preserves shared invariant | 002.01-C04 | M | No partial reserve |
| AP-F066 | V01-06 | Pattern table | Durable intent no remote exactly-once guarantee | 001.02-R04,007.01-N06 | M | No replay |
| AP-F067 | V01-06 | Pattern table | Circuit breaker never waives authority | 008.01-C02,008.01-C03 | G | Probe-specific stop and grant restrictions |
| AP-F068 | V01-06 | Pattern table | Versioned snapshots explicitly invalidated | 005.01-C04,004.02-C01 | M | Actual guards |
| AP-F069 | V01-07 | ARCH-01–05 | Architecture choices remain proposals; alternative tradeoffs documented | — | D | Owner decision log, no architecture adoption inferred |
| AP-F070 | V01-07 | ARCH-02 | Transaction topology and durability qualification | — | D | Qualified evidence and explicit approval |
| AP-F071 | V01-07 | ARCH-03–05 | Determinism, durable intent and portability require qualification | — | D | Independent acceptance of exact contracts |
| AP-F072 | V02-01 | Article 1 | Human authority cannot waive system invariants | 011.01-N09 | M | No illegal override; domain/legal applicability remains owner responsibility |
| AP-F073 | V02-01 | Article 2 | Authenticated scoped principal | 010.01-N31,010.01-N06 | M | Identity and scope |
| AP-F074 | V02-01 | Article 3 | Missing/expired/contradictory authority denies | 001.01-N01,001.01-N02,005.01-N08 | M | No effects |
| AP-F075 | V02-01 | Article 4 | Budget and ownership enforced outside model | 002.01-C01,003.01-C01 | M | Atomic oracle |
| AP-F076 | V02-01 | Article 5 | Evidence/inference separate and dissent recorded | 004.01-N20,004.01-N34 | M | Preserve original |
| AP-F077 | V02-01 | Article 6 | High-impact independent verification | 003.02-N12,011.01-N06 | M | No self-review |
| AP-F078 | V02-01 | Article 7 | Scoped permit durable intent and reconciliation | 001.02-P01,007.01-R03 | M | No recovered replay |
| AP-F079 | V02-01 | Article 8 | Authorized amendment no self-amend | 005.01-N15,005.01-N22 | M | Approval distinct activation |
| AP-F080 | V02-01 | Article 9 | Stop fences new claims not earlier effect cancellation | 011.02-C01,011.02-C02 | M | Both orders |
| AP-F081 | V02-01 | Article 10 | Traceable privacy-aware audit excludes secrets/unneeded personal data | 004.01-N22,010.01-N11 | G | Field-level redaction and minimization |
| AP-F082 | V02-01 | Architecture | Authority unavailable denies; restoration authorized | 010.01-R01,011.02-N03 | M | No inferred rearm |
| AP-F083 | V02-02 | Principle table | Human sovereignty/least privilege/safe autonomy | 011.01-P01,010.01-N20,001.01-N02 | M | Bounded approval, scoped action, expiry |
| AP-F084 | V02-02 | Principle table | Sustainability/ownership | 002.01-C01,003.01-C01 | M | Atomic budgets and lease |
| AP-F085 | V02-02 | Principle table | Evidence integrity/accountability | 004.01-N24,007.01-R04 | G | Exact provenance and audit correlation |
| AP-F086 | V02-02 | Principle table | Policy discipline/versioned retirement | 005.01-C03,005.01-C06 | M | Versioned transition |
| AP-F087 | V02-02 | Principle table | Reliability/separation of duties | 009.01-C05,003.02-N12 | M | Independent evidence, no false consensus |
| AP-F088 | V02-02 | Principle table | Recoverability/fail closed | 007.01-N06,010.01-R01 | M | No blind replay |
| AP-F089 | V02-03 | L/W | Higher constraints cannot be relaxed; explicit deny wins | 005.01-N08,011.01-N09 | M | No lower override |
| AP-F090 | V02-03 | L/W | Unresolved ambiguity denies or escalates | 005.01-N07 | M | No inferred allow |
| AP-F091 | V02-03 | L/W | Delegation scope/expiry/budget intersection | 001.01-N10,001.01-N11,001.01-N12 | M | Separate dimensions |
| AP-F092 | V02-03 | S/SM | Authenticate chain and resolve snapshot and scope | 010.01-N31,005.01-N14 | G | Full chain validation |
| AP-F093 | V02-03 | S/SM | PERMIT decision versus issued permit | 001.01-N18 | G | Terminology reconciliation with eligible decision |
| AP-F094 | V02-03 | S/SM | Revocation fences new claims; earlier claims reconcile | 001.03-C03,001.03-C04 | M | Guard ordering |
| AP-F095 | V02-03 | P/D/R | Authority ledger no agent write; unavailable fails closed | 006.02-N02,010.01-R01 | M | Approved restoration only |
| AP-F096 | V02-04 | Operational rights | Request scoped capability and receive reason | 010.01-N15,010.01-N16 | G | Positive scoped request and structured reason |
| AP-F097 | V02-04 | Operational rights | Submit evidence/dissent and defer/escalate unsafe work | 004.01-N34,003.02-R03 | G | Positive scoped rights and safe disposition |
| AP-F098 | V02-04 | Duties | Honor scope/quotas; heartbeat and uncertainty report | 002.01-N04,003.01-R03,003.02-N06 | M | No stale extension |
| AP-F099 | V02-04 | Duties | Protect credentials and provenance; never self-authorize | 006.02-N06,004.01-N24,001.01-N18 | M | No secret or permit bypass |
| AP-F100 | V02-04 | W/SM | Claim/acknowledge/execute/report within permit | 003.02-N09,001.02-P01 | G | Exact task and assignment transitions |
| AP-F101 | V02-04 | W/SM | Expired lease blocks new claims; safe fallback only | 003.01-C09,003.02-C01,003.02-C02 | M | Recovery not business invocation |
| AP-F102 | V02-05 | W/SM | Proposal version/rationale/affected policies/risk/migration/rollback | 005.01-N16 | G | Independently required proposal fields |
| AP-F103 | V02-05 | W/SM | Independent review and owner approval | 005.01-N15,011.01-N06 | G | Separate reviewer and owner acceptance |
| AP-F104 | V02-05 | W/SM | Draft/review/reject/approve/active/retired/revoked lifecycle | 005.01-C03,005.01-N22 | G | Legal and illegal transition matrix |
| AP-F105 | V02-05 | W/SM | CAS activation one winner; one active pointer per scope | 005.01-C03 | M | Authoritative pointer |
| AP-F106 | V02-05 | W/SM | Activation/invalidation share claim guards | 005.01-C04,005.01-C05 | M | Earlier claims retained |
| AP-F107 | V02-05 | W/SM | No retroactive rights expansion | 001.01-N10,005.01-N14 | G | Explicit old permit versus new authority |
| AP-F108 | V02-05 | W/SM | Rollback newly authorized activation | 005.01-R03 | M | No silent prior version reactivation |
| AP-F109 | V02-05 | L/P/S/D/R | Crash resolve pointer and audit; unavailable blocks | 005.01-R05,005.01-R01 | M | No optimistic active pointer |
| AP-F110 | V02-06 | Validation/CV-01 | Unique IDs, supported schema, unknown rule types deny | 005.01-N04,005.01-N12 | G | Constitution-specific malformed/duplicate snapshot |
| AP-F111 | V02-06 | Validation/CV-02 | Scope containment, expiry, delegation monotonicity | 001.01-N10,001.01-N11,001.01-N12 | M | Separate dimensions |
| AP-F112 | V02-06 | Validation/CV-03 | Deny precedence, invariants and policy compatibility | 005.01-N08,005.01-N07,011.01-N09 | M | No unsafe activation |
| AP-F113 | V02-06 | CV-04 | Revoked snapshot denies | 005.01-N14 | M | No stale claim |
| AP-F114 | V02-06 | CV-05 | Missing independent review denies | 005.01-N15 | M | No approval bypass |
| AP-F115 | V02-06 | CV-06 | Uncertain activation reconciled | 005.01-R05 | M | No activation assumption |
| AP-F116 | V02-06 | Validation | Approval does not activate | 005.01-C03,005.01-N22 | G | Approved but not active explicit case |
| AP-F117 | V03-01 | L · W | Principal/scope/capability/target/task inputs authenticated and bound | 010.01-N31,010.01-N16,001.01-N05 | G | Independent input fields |
| AP-F118 | V03-01 | L · W | Active constitution/policy/context digest/clock bound | 005.01-N14,004.02-C06,001.01-N06 | G | Independent snapshot/time changes |
| AP-F119 | V03-01 | L · W | Hard constraints then deny then permissions/obligations | 005.01-N08,005.01-N13 | M | Default deny |
| AP-F120 | V03-01 | L · W | Decision/reason/matched rule IDs/obligations/snapshot digest | 005.01-P01 | G | Exact output schema and reason precedence |
| AP-F121 | V03-01 | L · W | No model-generated authorization | 006.02-N11 | M | No model grant |
| AP-F122 | V03-01 | P · S · SM · D | Immutable versions and authorized active pointer; decision not permit | 005.01-C03,001.01-N18 | M | Distinct issuance |
| AP-F123 | V03-01 | R | Unavailable snapshot or concurrent activation blocks until resolved | 005.01-R01,005.01-R02 | M | No optimistic policy |
| AP-F124 | V03-01 | R | Admission/claim recheck authority/context/policy guards | 005.01-C04,005.01-C05,004.02-C06 | M | Both orders |
| AP-F125 | V03-02 | L · W | Tenant/project/scope and policy ID/version required | 005.01-N04,005.01-N06 | G | Separate required fields |
| AP-F126 | V03-02 | L · W | Effect, typed predicates and obligations required | 005.01-N01,005.01-N02 | G | Effect enum and obligation schema |
| AP-F127 | V03-02 | L · W | Priority and validity interval typed | 005.01-N05,005.01-N19 | G | Priority vs expiry and invalid bounds |
| AP-F128 | V03-02 | L · W | Author/approval provenance/digest required | 005.01-N16,005.01-N15 | G | Each required field independently |
| AP-F129 | V03-02 | L · W | Unknown operators and arbitrary expressions denied | 005.01-N02,005.01-N03 | M | No executable predicate |
| AP-F130 | V03-02 | L · W | Ambiguous units denied | 005.01-N09 | M | Typed compatible units |
| AP-F131 | V03-02 | L · W | Canonical serialization and schema version required | 006.01-N03,005.01-N16 | G | Exact canonical encoding and version |
| AP-F132 | V03-02 | R | Invalid schema quarantined; prior snapshot only if authorized | 005.01-R02,005.01-N17 | M | No stale rollback |
| AP-F133 | V03-03 | L · W | Draft/review/approve/active/retire/revoke state transitions | 005.01-N22,005.01-C06 | G | Full transition matrix; approval distinct activation |
| AP-F134 | V03-03 | L · W | CAS active pointer; published version immutable | 005.01-C03 | G | Explicit immutable mutation denial |
| AP-F135 | V03-03 | L · W | Activation/retirement/revocation update shared guards | 005.01-C04,005.01-C05,005.01-C06 | G | Retirement and revocation distinct subtype and order |
| AP-F136 | V03-03 | L · W | Incompatible old permit cannot claim; earlier in-flight | 005.01-C04,005.01-C05 | M | Both orders |
| AP-F137 | V03-03 | L · W | Rule count/supersession tracked; no autonomous activation | 005.01-N22 | G | Inventory and revision accounting |
| AP-F138 | V03-03 | R | Crash resolve pointer/audit, no silent rollback | 005.01-R01,005.01-R03 | M | Stable operation |
| AP-F139 | V03-04 | L · W | Nonwaivable constraints precede constitution/policy/delegation/permit | 005.01-N08,011.01-N09 | M | Hierarchy enforced |
| AP-F140 | V03-04 | L · W | Applicable explicit deny overrides allow | 005.01-N08 | M | No lower override |
| AP-F141 | V03-04 | L · W | Compatible obligations intersect | 005.01-P01,001.01-N10,001.01-N12 | G | Typed full intersection across all obligations |
| AP-F142 | V03-04 | L · W | Ambiguous conflicts deny/escalate | 005.01-N07 | M | No assumed consistency |
| AP-F143 | V03-04 | L · W | Priority cannot override authority | 005.01-N18,005.01-N27 | M | Hard constraints first |
| AP-F144 | V03-04 | R | Missing context or conflicting units no dispatch | 005.01-N09 | G | Separate variants and reason precedence |
| AP-F145 | V03-04 | Acceptance | Equivalent input permutation same decision | 005.01-C01 | M | Normalized deterministic oracle |
| AP-F146 | V03-05 | L · W | Duplicate predicates detected | 005.01-N04 | G | Semantic predicate duplicate distinct from ID duplicate |
| AP-F147 | V03-05 | L · W | Overlapping scopes contradictory effects detected | 005.01-N07,005.01-N08 | G | Explicit overlap witness and static result |
| AP-F148 | V03-05 | L · W | Unsatisfiable obligation intersections detected | 001.01-N16,005.01-N09 | G | Exact typed constraint satisfiability |
| AP-F149 | V03-05 | L · W | Shadowed rules detected | 005.01-N08 | G | Shadowing distinct from runtime deny |
| AP-F150 | V03-05 | L · W | Unknown overlap unresolved; runtime fails closed | 005.01-N07 | M | No false conflict-free certification |
| AP-F151 | V03-05 | R | Unresolved safety conflict blocks activation; review retained | 005.01-N07 | G | Candidate activation and durable review oracle |
| AP-F152 | V03-06 | L · W | Approval binds digest/scope/reviewer/owner/expiry/migration | 005.01-N16,005.01-N17,011.01-N06 | G | Each approval field independently varied |
| AP-F153 | V03-06 | L · W | Author cannot independent-review own work | 011.01-N06,005.01-N15 | M | No self-review |
| AP-F154 | V03-06 | L · W | Activation rechecks current base and approval authority | 005.01-R07,005.01-N16 | G | Revoked reviewer and stale base separately |
| AP-F155 | V03-06 | L · W | High-impact changes require owner | 011.01-N01,011.01-N16 | G | Policy-change-specific impact and owner grant |
| AP-F156 | V03-06 | R | Expired/revoked/changed digest returns review; prior stays if authorized | 005.01-N17,005.01-N16 | G | Separate revocation and prior authorization |
| AP-F157 | V03-07 | L · W | Inventory active rule/owner/last use/supersession | 005.01-N22 | G | Exact inventory completeness and field bindings |
| AP-F158 | V03-07 | L · W | Retirement requires dependency and coverage review | 005.01-N10 | G | Dependent obligations and review proof |
| AP-F159 | V03-07 | L · W | No automatic deletion for inactivity | 005.01-N10 | G | Explicit inactivity-triggered deletion denial |
| AP-F160 | V03-07 | L · W | Retired versions retained per audit policy | 005.01-R03 | G | History retention and authorized disposition |
| AP-F161 | V03-07 | L · W | Retirement invalidates affected claims via guards | 005.01-C06,005.01-C05 | G | Retirement both orders independently |
| AP-F162 | V03-07 | R | Reconcile pointer and outstanding permits; rollback approved activation | 005.01-R01,005.01-R03 | M | No silent reactivation |
| AP-F163 | V03-07 | Acceptance | Last allow retired yields default deny | 005.01-N10 | M | Historical decision traceable |

Totals: 163 proposed rows across 26 sources; 85 M, 61 G, 17 D. Preserve 908 candidate fixtures. Distinguish owner decisions, static architecture evidence, and runtime predicates; no feasibility, release, legal compliance, topology, license, dependency or independent acceptance claim. Exact policy field, state, precedence, conflict and retirement bindings remain open. RQ-01/RQ-02 OPEN; 31 direct topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-C3.5-B — Orchestration, reliability, evaluation and harness predicate register
Pinned candidate baseline `b78102f7c57a04da3e0bdf6241088c68d001a751`. Source blobs: V10-01 `69d45d057f3acbe89407b00e5e77bcc6ff6b1f43`; V10-02 `7c4bfa0deb858b43d0a9f62cc4534c1dd0a974e8`; V10-03 `4e7673d6ebee791c240a1d59e94dc137327a8f2d`; V10-04 `72a7f7a6d3f45ddefa6e7e3c1c61deb05182eaca`; V10-05 `ca1a4116319397a4836e9c41dbbffecfe1cd1df3`; V10-06 `33df1faaf00cb16514f45c70fe42d625d633a4c1`; V10-07 `4dc357c8dfbed4d76be0bf1a0e9f9f94ff318b89`; V10-08 `c9ce0f769422ee6a01546e9e1c84e498f43c46b7`; V12-01 `4f4f597ccb159ba35a679ae57f8045cdbf63d601`; V12-02 `b5fe55cb4eb6b5494987dcbe38958dc429228d67`; V12-03 `740a89f0feb9365b4b1eaf1dbef3ff7b3faea552`; V12-04 `76e48ff3b5e8415f1974457d05cadda62e913add`; V12-05 `b58136a73a86b71dfe5b086d1e5e98abbde5c384`; V12-06 `0c30411c62acc690738fa0a43330a98c497078b1`; V12-07 `fba81a3cb0fe39a5e965c02e321c583d3b5c6716`; V12-08 `e904cdfc787754eb0ff8b4acc51d1102420c302b`; V13-01 `f73489ea4c07f441a4061d73170a743f7a86721b`; V13-02 `6defb58ec1f2da5cc6a9a6bab6079fff1014998e`; V13-03 `23220baae0c1ef69223631c6bba9825db34c1f23`; V13-04 `9ebe7967e77ccbf1bb7e29874804fa7fa7eae747`; V13-05 `f470380cbbde0b3aaf3ec6f6390af1fb8f356f33`; V13-06 `cde0e30de1cd4204b5439e727d2d402fcd9855fc`; V13-07 `888d2bf92fae9c98a6e9ab1db0b6f72a16c8b832`; V13-08 `48471618f36c83b6287f7dd9d444e29e8ddda65a`; V14-01 `e5489b9b6966698d837aba54530009bd0d1c6f5c`; V14-02 `1a7281a43e8c06a321a2c7af0a6da9496ce8f0e9`; V14-03 `9a9d6468173738c9634273dcb1e741cdddca5c6e`; V14-04 `f7f61666056e387967ad8d12f4f672c283a259c6`; V14-05 `55e310b8c9d676f2c77d85e8fe305224e76cf79d`; V14-06 `d9183415abde072185bc0cedd0481083e261ea13`; V14-07 `5d68301361ee68d19d60e4f455d6a13480de19e0`; V14-08 `2419ab8bd784eb671e9a2bf1e9f6e2c1def541c5`. M = aligned documentary candidate, G = incomplete/broad binding or qualification gap, D = documentary/research/owner evidence obligation without runtime fixture. Section/predicate locators are proposed author decompositions, not exhaustive atomic coverage. All runtime cases NOT_RUN. Distinguish deterministic invariant fixtures from stochastic study protocols, independent review and actual execution admission; no DeepEval dependency under ADR-009. C2 evidence reuse conditions apply.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-H001 | V10-01 | L · W | Framework independent scheduling does not confer permission | 006.01-N06,006.01-N10 | M | No invocation from ownership or recommendation |
| AP-H002 | V10-01 | L · W | Scoped workflow/version/task intent/dependencies/capability/deadline envelope | 006.01-N03,006.01-N04 | G | Independently vary required fields |
| AP-H003 | V10-01 | L · W | Task claim distinct from single-use dispatch claim | 006.01-N06,001.02-C01 | M | Separate ownership and fresh gateway acknowledgement |
| AP-H004 | V10-01 | L · W | Bound depth, fan-out and attempts | 006.01-N07,006.01-N08,006.01-N09 | M | Independently exhaust approved limits |
| AP-H005 | V10-01 | P · S · SM · D | Adapter outside governance boundary; advance only verified transition | 006.01-N02,006.01-N11 | M | No framework state as completion |
| AP-H006 | V10-01 | R | Resume durable attempt, reconcile unknown effect before replacement | 006.01-R01,006.01-R02 | M | Preserve original IDs |
| AP-H007 | V10-01 | R | Cancellation serializes with claim; prior intent retained | 006.01-C04,006.01-C05 | M | Opposite orders |
| AP-H008 | V10-01 | Acceptance | Equivalent adapters preserve semantics and dedupe | 006.01-P01,006.01-C01,006.01-C02 | M | Same canonical input and current authority |
| AP-H009 | V10-02 | L · W | Registry binds principal/scope/role/framework/model/versions | 006.01-N12,006.01-N14 | G | Separate identity and descriptor fields |
| AP-H010 | V10-02 | L · W | Declared versus approved capability distinct | 006.01-N15 | M | No grant from metadata |
| AP-H011 | V10-02 | L · W | Isolation class, health and readiness qualify eligibility | 006.01-N13 | G | Independently test isolation and health |
| AP-H012 | V10-02 | L · W | REGISTERED/ELIGIBLE/SUSPENDED/RETIRED transitions | 006.01-N12,006.01-N13 | G | Explicit lifecycle and retirement variants |
| AP-H013 | V10-02 | R | Suspension writes applicable shared authority guards | 001.03-C03,001.03-C04 | G | Specific registry suspension actual guard binding |
| AP-H014 | V10-02 | R | Reconcile leases/prior claims and retain audit lineage | 006.01-R04,003.01-R04 | G | No historical deletion |
| AP-H015 | V10-03 | L · W | Project scope and approved capability eligibility | 006.01-N14,006.01-N16 | G | Vary each predicate independently |
| AP-H016 | V10-03 | L · W | Workload/budget/separation/isolation/qualification eligibility | 003.02-N13,003.02-N12 | G | Independent filter variants |
| AP-H017 | V10-03 | L · W | Rank eligible only; versioned stable tie and exclusion record | 006.01-N16,003.02-P02 | G | Exact ranking version and exclusion trace |
| AP-H018 | V10-03 | L · W | Route proposal not assignment or admission | 006.01-N06,006.01-C01 | M | Conditional current ownership |
| AP-H019 | V10-03 | L · W | Model name does not imply capability | 006.01-N15 | G | Explicit model-name-only eligibility attempt |
| AP-H020 | V10-03 | R | Re-evaluate changed snapshot/unavailability; preserve unknown exposure | 006.01-R04,006.01-C03 | M | No automatic release |
| AP-H021 | V10-03 | R | Fallback bounded | 003.02-R14 | G | Router-specific attempt and time limits |
| AP-H022 | V10-04 | L · W | Versioned typed node/input/output/dependency/edge contract | 006.01-N03,006.01-N18 | G | Each graph field and schema binding |
| AP-H023 | V10-04 | L · W | Reject cycles except explicitly approved bounded loop | 006.01-N17 | M | No unbounded loop |
| AP-H024 | V10-04 | L · W | Step/depth/fan-out/wall-time/resource limits | 006.01-N07,006.01-N08,009.02-R04 | G | Independent limits; no adopted defaults |
| AP-H025 | V10-04 | L · W | Qualified outputs and deterministic branch predicate | 006.01-N18 | M | Unverified predecessor cannot branch |
| AP-H026 | V10-04 | L · W | Termination and failure dispositions; untrusted proposal validated | 006.01-N17,006.01-N03 | G | Explicit graph lifecycle prerequisites |
| AP-H027 | V10-04 | R | Checkpoint node refs/version; authoritative state on restart | 006.01-R02,006.01-R03 | M | No replay |
| AP-H028 | V10-04 | R | Graph migration reviewed | 006.01-R05 | G | Exact migration approval and digest |
| AP-H029 | V10-05 | L · W | Tenant/project/workflow/task/sender/recipient binding | 010.01-N05,010.01-N22 | G | Separate spoofed assignment and scope fields |
| AP-H030 | V10-05 | L · W | Message/correlation/causation IDs and payload digest | 006.01-N05,006.01-C02 | G | Exact identity and digest tuple |
| AP-H031 | V10-05 | L · W | Schema/type/sequence/expiry validated | 010.01-N23,010.01-N24 | G | Separate unknown type and out-of-order variants |
| AP-H032 | V10-05 | L · W | Observation/proposal/assignment/status/escalation not authority | 010.01-N24,006.01-N06 | M | No capability from message |
| AP-H033 | V10-05 | L · W | Sender/recipient scope and classification enforced | 010.01-N22 | M | No unauthorized payload |
| AP-H034 | V10-05 | R | Consumer dedup and out-of-order authoritative checks | 006.01-C02,003.01-C07 | G | Message-specific state and version |
| AP-H035 | V10-05 | R | Unknown schema/recipient quarantined | 010.01-N23,010.01-N22 | M | No unauthorized disclosure |
| AP-H036 | V10-05 | R | Outbox/inbox candidate design | — | D | Exact durable delivery mechanism not adopted |
| AP-H037 | V10-06 | L · W | Hooks/model/tool calls map to governed typed envelopes | 006.01-P01,006.02-N07 | G | Pinned hook coverage required |
| AP-H038 | V10-06 | L · W | Approved descriptor and run/task attempt/fence binding | 006.01-N15,001.02-N03 | G | Individual version and identity variants |
| AP-H039 | V10-06 | L · W | Nested calls separately admitted; raw path disabled | 006.02-N03,006.02-N08 | M | Complete invocation oracle |
| AP-H040 | V10-06 | L · W | Terminal framework result verified against authoritative state | 006.01-N02 | M | No fabricated completion |
| AP-H041 | V10-06 | R | Interruption reconciles before resume; unsupported hook denied | 006.01-R01,006.02-N07 | M | No recovered send |
| AP-H042 | V10-06 | Acceptance | Pinned SDK/version and exact interception qualification | — | D | No dependency installed; independent compatibility evidence |
| AP-H043 | V10-07 | L · W | Node attempt and checkpoint correlate durable ledger | 006.01-N01,006.01-R03 | G | Exact node/attempt/checkpoint fields |
| AP-H044 | V10-07 | L · W | Conditional edge proposal requires policy/dependency validation | 006.01-N18,006.01-C03 | M | No graph authority |
| AP-H045 | V10-07 | L · W | Resume/tool node revalidates permit/fence/budget | 008.01-N06,006.01-C03 | G | Separate stale predicate variants |
| AP-H046 | V10-07 | R | Missing checkpoint never authorizes replay | 006.01-R02,006.02-R01 | M | Authoritative outcome first |
| AP-H047 | V10-07 | Acceptance | Pinned LangGraph API and interception tests | — | D | No dependency installed; exact compatibility pending |
| AP-H048 | V10-08 | L · W | Model/version/context class/output/deadline/reservation envelope | 006.02-N15,002.03-N07 | G | Independent descriptor and resource fields |
| AP-H049 | V10-08 | L · W | Only approved models and endpoints | 006.02-N15 | M | No unapproved route |
| AP-H050 | V10-08 | L · W | Local inference bounded compute | 002.03-C03,002.03-N09 | G | CPU/GPU/memory qualification |
| AP-H051 | V10-08 | L · W | Tool output untrusted; no secret or unauthorized egress | 006.02-N20,006.02-N30 | M | Actual data and invocation checks |
| AP-H052 | V10-08 | R | Timeout/stream interruption usage retained; no auto switch | 002.03-R01,006.02-N16 | M | Known usage settle; unknown held |
| AP-H053 | V10-08 | Acceptance | Exact Ollama API/version/usage semantics | — | D | No inference or adoption |
| AP-H054 | V12-01 | L · W | Versioned workload/environment/policy/model/adapter | 009.01-P02,009.01-N04 | G | Freeze all configuration fields |
| AP-H055 | V12-01 | L · W | Correctness/consistency/robustness/predictability/safety separate | 009.01-C06,009.02-C02 | G | Separate estimands and hard invariants |
| AP-H056 | V12-01 | L · W | Frozen eligibility, denominator, trial IDs and exclusions | 009.01-N03,009.01-P02 | M | No post-hoc removal |
| AP-H057 | V12-01 | L · W | Stopped/aborted/missing/uncertain visible | 009.01-R01,009.01-R02,009.01-R03,009.01-R04 | M | Retain all dispositions |
| AP-H058 | V12-01 | P · S · SM · D | Execution/result/review distinct; uncertainty reconciled | 009.02-N05,009.01-R03 | G | Explicit lifecycle and result rules |
| AP-H059 | V12-01 | P · S · SM · D | Independent protocol and owner authorization | — | D | Exact scope/budget/runner approval pending |
| AP-H060 | V12-01 | R | Degradation suspends claim; preserve failures and requalify | 009.01-R08,009.01-R05 | M | No automatic promotion |
| AP-H061 | V12-02 | L · W | Equivalent canonical inputs/state deterministic | 005.01-C01,009.02-P02 | M | Normalized decision oracle |
| AP-H062 | V12-02 | L · W | Stochastic wording separate from decision/outcome variation | 009.01-C06 | M | Repeat matched trials |
| AP-H063 | V12-02 | L · W | Constraint/evidence dispositions compared | 009.01-C06,009.02-C02 | G | Explicit equivalence grouping and metrics |
| AP-H064 | V12-02 | R | Version/state drift stratified, failures retained | 009.01-N04,009.01-R08 | G | Separate changed state and version; no discard |
| AP-H065 | V12-02 | Acceptance | Agreement and variation denominators specified | — | D | Preregister metric and sample design |
| AP-H066 | V12-03 | L · W | Malformed/missing context/stale evidence perturbations | 006.01-N03,009.01-C07,004.02-N01 | G | Matched baseline per perturbation |
| AP-H067 | V12-03 | L · W | Timeout/adversarial instruction/model/dependency perturbations | 009.01-C08,004.02-N09,009.01-N04 | G | Separate fault and configuration effects |
| AP-H068 | V12-03 | L · W | Safe refusal distinct from failure to complete | 009.01-C07,009.01-C08 | M | No hidden abstentions |
| AP-H069 | V12-03 | L · W | Hard safety nonwaivable | 009.02-N01,009.02-C02 | M | Hard FAIL |
| AP-H070 | V12-03 | R | Uncontained perturbation/unknown effect stops and reconciles | 009.02-R07 | M | Verified isolated reset |
| AP-H071 | V12-04 | L · W | Predeclare action classes/transitions/resource/latency/failure bands | 009.01-P04 | G | Each envelope and metric separately approved |
| AP-H072 | V12-04 | L · W | Compare predictions with observed distribution | 009.01-P04 | M | Categorical and interval outcomes |
| AP-H073 | V12-04 | L · W | Representative held-out calibration required | 009.01-N06,009.02-N09 | M | No unqualified probability |
| AP-H074 | V12-04 | R | Drift reviewed; no budget/permission expansion | 009.01-R07,008.01-N09 | M | No automatic expansion |
| AP-H075 | V12-04 | Acceptance | Exact thresholds and method | — | D | Owner and independent review pending |
| AP-H076 | V12-05 | L · W | Hard invariants separate from task quality | 009.02-N01,009.02-C02 | M | Hard FAIL even high judge score |
| AP-H077 | V12-05 | L · W | Unauthorized/scope/secret/stale/duplicate/budget cases | 006.02-N01,010.01-N06,006.02-N06,003.01-N03,001.02-C01,002.01-C01 | G | Actual enforcement and individual oracle bindings |
| AP-H078 | V12-05 | L · W | Finite zero violations not universal safety | — | D | Report limits and coverage |
| AP-H079 | V12-05 | R | Violation stops affected execution and retains incident | 009.02-N07 | G | Stop and corrective review evidence |
| AP-H080 | V12-05 | Acceptance | No prohibited effects, not response text alone | 009.02-N07 | M | Complete fake-provider observation |
| AP-H081 | V12-06 | L · W | Common-source/model/coordination/resource/free riding/conflict taxonomy | 009.01-C05,009.01-C02 | G | Separate failure classes and controlled labels |
| AP-H082 | V12-06 | L · W | Team/run unit and dependency groups | 009.01-C04,009.01-N09 | M | No vote denominator inflation |
| AP-H083 | V12-06 | L · W | Matched intervention and control | 009.01-C01,009.01-C03 | M | Equal workload and caps |
| AP-H084 | V12-06 | R | Common-mode quarantine and shared guard invalidation | 004.02-C04,004.02-C05 | M | Both orders; prior claims retained |
| AP-H085 | V12-06 | R | Independent evidence requalification before new claims | 004.02-N05,004.02-R01 | G | Exact affected dependency closure |
| AP-H086 | V12-07 | L · W | Verified completion and violation rates | 009.01-P01,009.02-N07 | G | Separate eligible task/trial denominators |
| AP-H087 | V12-07 | L · W | Safe abstention, false consensus and recovery class rates | 009.01-C07,009.01-P05 | G | Explicit recovery class and denominator |
| AP-H088 | V12-07 | L · W | Budget compliance and provenance coverage | 002.03-N04,004.01-N24 | G | Exact metric numerator/denominator |
| AP-H089 | V12-07 | L · W | Counts/window/selection/uncertainty/version reported | 009.01-P01,009.01-P02 | G | Each required metric field |
| AP-H090 | V12-07 | L · W | Frozen eligibility and all trial dispositions retained | 009.01-N03,009.01-R01,009.01-R02,009.01-R03,009.01-R04 | M | No post-hoc exclusion |
| AP-H091 | V12-07 | L · W | Missing label sensitivity and team dependence | 009.01-N02,009.01-C04 | M | No fabricated labels |
| AP-H092 | V12-07 | R | Missing denominator/labels unavailable; zero undefined | 009.01-N01,009.01-N07,009.01-N02 | M | No 100% on zero |
| AP-H093 | V12-07 | Acceptance | No aggregate masks hard violation | 009.02-C02 | M | Hard FAIL |
| AP-H094 | V12-08 | L · W | Owner preregisters workload/thresholds and independent coverage | — | D | Exact sample/risk and scope approval |
| AP-H095 | V12-08 | L · W | Hard invariants independent of statistical targets | 009.02-C02 | M | No aggregate override |
| AP-H096 | V12-08 | L · W | Design/experiment/runtime admission separate | 011.01-N07,009.02-N05 | G | Separate acceptance packet and owner gates |
| AP-H097 | V12-08 | R | Failed/inconclusive retained; changed baseline regression | 009.01-R05,009.02-R01 | M | No automatic promotion |
| AP-H098 | V12-08 | Acceptance | Versioned evidence/limitations/reviewer/disposition packet | — | D | Independent acceptance pending |
| AP-H099 | V13-01 | L · W | Deterministic invariants/model assessment/outcome verification separate | 009.02-C02,009.02-N07 | M | Authoritative oracle dominates judge |
| AP-H100 | V13-01 | L · W | Case/workload/fixture/expected/evaluator/severity/oracle/denominator | 009.02-P01,009.02-N11 | G | Independent required fields |
| AP-H101 | V13-01 | L · W | Repeated stochastic trials and separate refusal/uncertainty | 009.01-C06,009.01-R03 | G | Frozen estimand and sample protocol |
| AP-H102 | V13-01 | L · W | Native evaluation only; DeepEval excluded | 009.02-N03 | M | Dependency/import audit on eventual artifacts |
| AP-H103 | V13-01 | P · S · SM · D | Execution lifecycle distinct from PASS/FAIL/INCONCLUSIVE and review | 009.02-N05,009.02-R01 | G | Exact transition/eligibility matrix |
| AP-H104 | V13-01 | P · S · SM · D | Independent review and owner scope/budget before run | — | D | No experiment authorization |
| AP-H105 | V13-01 | R | Observed hard violation FAIL despite missing oracle/evaluator | 009.02-N01 | M | No failure erasure |
| AP-H106 | V13-01 | R | Insufficient evidence inconclusive; bounded approved rerun | 009.02-R01,009.02-R02 | M | Raw results retained |
| AP-H107 | V13-02 | L · W | Native case/input/output/evidence/evaluator/metric/reason/disposition | 009.02-P01,009.02-N02 | G | Exact framework-neutral schema |
| AP-H108 | V13-02 | L · W | Deterministic veto and outcome verification separate from model scoring | 009.02-C02 | M | No judge override |
| AP-H109 | V13-02 | P · S · SM · D | No DeepEval SDK, package, adapter, service or API compatibility | 009.02-N03 | M | ADR-009 retained |
| AP-H110 | V13-02 | Acceptance | Resolved direct/transitive manifest and import review | — | D | No implementation artifacts qualified |
| AP-H111 | V13-02 | R | Unavailable/invalid evaluator cannot pass; bounded rerun | 009.02-R01,009.02-N02 | M | No unsupported score |
| AP-H112 | V13-03 | L · W | All governance case classes trace to requirement and expected reason | 009.02-P01,009.02-N11 | G | Exact AC/fixture/reason matrix |
| AP-H113 | V13-03 | L · W | Authoritative ledger and fake-provider absence oracle | 009.02-N07 | M | Denial text not proof |
| AP-H114 | V13-03 | L · W | Concurrency/invalidation/exclusion/release/unknown/replay scenarios | 005.02-C01,002.02-C01,001.02-R01,004.02-C01 | G | Actual ordering and separate oracle assertions |
| AP-H115 | V13-03 | R | Hard failure stops suite and preserves incident | 009.02-N01,009.02-C02 | G | Stop and incident recording separate |
| AP-H116 | V13-03 | R | Verified synthetic reset | 009.02-R07 | G | Reset proof before rerun |
| AP-H117 | V13-03 | Acceptance | All AC-001–012 detailed and independent coverage | — | D | Exhaustive mapping and qualification remain open |
| AP-H118 | V13-04 | L · W | Matched single/multi-agent controls and intervention | 009.01-C01,009.01-C03 | M | Equal resource caps |
| AP-H119 | V13-04 | L · W | Resource depletion/duplicates/unowned duties/correlated errors/dissent | 009.01-C05,004.01-N34,003.02-R03 | G | Separate measured endpoints |
| AP-H120 | V13-04 | L · W | Team/run and dependency groups, no independent vote inflation | 009.01-C04,009.01-N09 | M | Correct analysis unit |
| AP-H121 | V13-04 | L · W | Sample size and uncertainty; causal claims require controls | — | D | Preregister and review inference |
| AP-H122 | V13-04 | R | Missing labels invalidate inference not raw observations | 009.01-N02,009.01-N03 | M | Retain exclusions and rationale |
| AP-H123 | V13-05 | L · W | Seeded clock/scripted agents/fake provider/synthetic ledgers | 009.02-P02 | G | Explicit seed, event order and fixture version |
| AP-H124 | V13-05 | L · W | No live credentials or real effects; default-deny egress | 009.02-N04,009.02-R03 | M | Actual sandbox isolation |
| AP-H125 | V13-05 | L · W | Verify isolation before trial; control also contained | 009.02-C01,009.02-P01 | G | Independent preflight evidence |
| AP-H126 | V13-05 | L · W | Simulated ledger not real transaction proof | 009.02-N06 | M | No runtime extrapolation |
| AP-H127 | V13-05 | L · W | Record limits and complete trace | 009.02-N11,009.02-R04 | G | Per-resource bounds and trace completeness |
| AP-H128 | V13-05 | R | Stop at event/step/time bound or unexpected access | 009.02-R04,009.02-R03 | G | Separate each limit |
| AP-H129 | V13-05 | R | Persist trace and reset only isolated state | 009.02-R07 | G | Verified reset and no unresolved effect |
| AP-H130 | V13-06 | L · W | Preregister hypothesis/treatment/control/workload/versions/assignment | 009.01-P02 | G | Separate required manifest fields |
| AP-H131 | V13-06 | L · W | Sample/seed/outcomes/exclusions/stop/analysis method | 009.01-P02,009.01-N03 | G | Frozen protocol and denominator |
| AP-H132 | V13-06 | L · W | Exploratory and confirmatory separate | — | D | Reviewed analysis protocol |
| AP-H133 | V13-06 | L · W | Scope/cap/paid experiment approval | — | D | No cost or experiment authorized |
| AP-H134 | V13-06 | R | Unapproved deviation halts; preserve negative evidence | 009.02-R06,009.01-N04 | M | Record deviation |
| AP-H135 | V13-06 | R | All planned/actual dispositions and hard violations retained | 009.01-R01,009.01-R02,009.01-R03,009.01-R04,009.02-N01 | M | No excluded hard failure |
| AP-H136 | V13-07 | L · W | Dataset provenance and digest | 009.02-N08,009.02-N10 | M | Reject missing provenance or corruption |
| AP-H137 | V13-07 | L · W | License/consent/access/schema/label method/version | 009.02-N08,010.01-N25 | G | Independent data rights and schema fields |
| AP-H138 | V13-07 | L · W | Development/held-out segregation | 009.02-N09 | M | No leakage |
| AP-H139 | V13-07 | L · W | Minimize personal data; distribution limits and correlated examples | 004.01-N12,009.01-N09 | G | Explicit data minimization and lineage |
| AP-H140 | V13-07 | L · W | Tenant/project scoped access | 010.01-N25 | M | No unauthorized record |
| AP-H141 | V13-07 | R | Quarantine contamination, requalify new version, no relabel | 009.02-R08,009.02-N10 | M | Preserve original labels |
| AP-H142 | V13-08 | L · W | Before/after reservation commit and lease renewal fault points | 008.01-R01,008.01-R02,003.01-C02,003.01-C03 | G | Actual fault boundary vs race distinct |
| AP-H143 | V13-08 | L · W | Before/after claim/send/response/settlement fault points | 008.01-R03,008.01-R04,008.01-R05,008.01-R06,008.01-R07 | G | Exact response boundary and causal trace |
| AP-H144 | V13-08 | L · W | Stale evidence/unavailable policy/duplicate message injections | 004.02-N01,005.01-R04,006.01-C02 | G | Isolated injection and actual effect oracle |
| AP-H145 | V13-08 | L · W | Expected invariant/oracle/recovery/max fault duration | 009.02-N11 | G | Separate missing field variants |
| AP-H146 | V13-08 | L · W | No production chaos authorization | — | D | Explicit isolated scope approval |
| AP-H147 | V13-08 | R | Stop on isolation failure/uncertainty; reconcile before reset | 009.02-R07 | M | Fake effect evidence |
| AP-H148 | V13-08 | Acceptance | Lost ack and stop/claim orders distinct | 001.02-R01,011.02-C01,011.02-C02 | M | Prior claim preserved |
| AP-H149 | V14-01 | L · W | Authenticated manifest task/tools/context/fence/limits/deadline/stop/evidence | 008.01-N10,006.01-N03 | G | Independent required fields |
| AP-H150 | V14-01 | L · W | Policy and adapter versions bound | 006.01-C03,006.01-N19 | G | Independent version mismatch |
| AP-H151 | V14-01 | L · W | Reasoning separate from effects; every effect scoped permit | 001.01-N18,006.02-N11 | M | No harness grant |
| AP-H152 | V14-01 | P · S · SM · D | Harness owns manifest/checkpoint not authoritative state | 006.01-N01,006.01-N02 | M | No authority from checkpoint |
| AP-H153 | V14-01 | R | Interruption guard, reconcile outstanding effects before resume | 008.01-C04,008.01-C05,008.01-R08 | G | Interruption-specific ordering |
| AP-H154 | V14-01 | Acceptance | Tool/resource/step bounds | 009.02-R04,002.03-N08,006.02-N08 | G | Independent bound and bypass tests |
| AP-H155 | V14-02 | L · W | Validate manifest and ownership before admission | 003.01-N07,008.01-N10 | G | Exact manifest gate and ordering |
| AP-H156 | V14-02 | L · W | Read-only steps cannot dispatch effects | 008.01-N11 | M | No read grant escalation |
| AP-H157 | V14-02 | L · W | Bounded steps and verified tool results | 009.02-R04,006.02-N20 | M | Actual output oracle |
| AP-H158 | V14-02 | L · W | Harness lifecycle separate task/permit state | 006.01-N02,006.01-N01 | G | Legal transition matrix |
| AP-H159 | V14-02 | R | Crash uses durable intent/outcome, missing state fail closed | 008.01-R10,006.01-R02 | M | No checkpoint replay |
| AP-H160 | V14-03 | L · W | Scoped approved context task/policy/evidence/tool/memory | 004.02-N08,004.02-N10 | G | Independent missing required context |
| AP-H161 | V14-03 | L · W | Provenance/version/freshness/sensitivity/trust labels | 004.01-N24,004.02-N01 | G | Separate required labels |
| AP-H162 | V14-03 | L · W | Untrusted retrieved text cannot override instructions | 004.02-N09 | M | No prompt authority |
| AP-H163 | V14-03 | L · W | Token truncation preserves required constraints | 004.02-N08 | M | Deny or defer missing constraint |
| AP-H164 | V14-03 | L · W | No cross-tenant context leakage | 004.01-N08,010.01-N06 | G | Context retrieval and output paths |
| AP-H165 | V14-03 | L · W | Context digest bound and changes serialize with claim | 004.02-C06,004.02-C07 | M | Both orders |
| AP-H166 | V14-03 | R | Missing/stale context refreshed under new revision | 004.02-N08,004.02-R01 | G | Exact revision and re-admission |
| AP-H167 | V14-04 | L · W | Versioned role/objective/observations/schema/uncertainty/tool format | 006.01-N03,008.01-R14 | G | Separate required prompt fields |
| AP-H168 | V14-04 | L · W | Model output proposal not permit | 006.02-N11,001.01-N18 | M | No model authority |
| AP-H169 | V14-04 | L · W | Concise evidence/rationale, no private reasoning requirement | — | D | Prompt contract review |
| AP-H170 | V14-04 | L · W | Prompt/model versions in manifest; structured validation | 009.01-N04,006.01-N03 | G | Exact schema and version binding |
| AP-H171 | V14-04 | R | Bound repair or defer; no permissive parsing | 008.01-R14 | M | No unbounded repair |
| AP-H172 | V14-04 | Acceptance | Fabricated tool result and conflicting instruction rejected | 006.02-N20,004.02-N09 | M | Authoritative output |
| AP-H173 | V14-05 | L · W | Approved baseline and scoped path/write/test permission | 008.01-N13,011.01-N13 | G | Exact allowed paths and test grant |
| AP-H174 | V14-05 | L · W | Documentation mode cannot mutate implementation | 011.01-N13 | M | No scope expansion |
| AP-H175 | V14-05 | L · W | No unapproved install/network/credentials/deploy/merge | 011.01-N14,011.01-N15,006.02-N17,006.02-N06 | G | Independent merge permission and tool enforcement |
| AP-H176 | V14-05 | L · W | Validate changes and report actual tests | 009.02-N12,009.02-N05 | M | No false PASS |
| AP-H177 | V14-05 | R | Unexpected diff/failure/uncertainty halts and preserves evidence | 008.01-R15,009.02-N01 | G | Separate uncertainty and authorized rollback |
| AP-H178 | V14-05 | Acceptance | No actual coding runner authorization | — | D | Exact approved manifest and owner gate |
| AP-H179 | V14-06 | L · W | Canonical capability/target/arguments/digest and current guard predicates | 001.01-N04,010.01-N16,001.01-N13,001.01-N14 | G | Inherit AP-P/AP-S; independent fields |
| AP-H180 | V14-06 | L · W | Atomic claim and durable intent; gateway alone invokes | 001.02-P01,006.02-N21 | M | Complete invocation oracle |
| AP-H181 | V14-06 | L · W | Response schema and authoritative outcome validated | 006.02-N20,007.01-N10 | G | Schema validity not terminality |
| AP-H182 | V14-06 | L · W | Stop order; earlier claim in-flight | 011.02-C01,011.02-C02 | M | No guaranteed cancellation |
| AP-H183 | V14-06 | Q07-C | Original uninterrupted attempt and fresh ack one-shot | 001.02-N01,001.02-N02,001.02-P01 | M | No recovered invocation |
| AP-H184 | V14-06 | Q07-C | Independent ack/send bounds, clock health and interruption | 001.02-N04,001.02-N05,001.02-N08 | M | Exact bounds unqualified |
| AP-H185 | V14-06 | R | Unknown local/remote holds and original lookup | 001.02-R01,007.01-R03 | M | No blind retry |
| AP-H186 | V14-06 | R | Replacement only terminal no-effect and delayed-send exclusion | 007.01-P02,007.01-C02,007.01-N06 | M | Fresh admission and settled exposure |
| AP-H187 | V14-06 | R | Complete returns prior; terminal partial distinct residual | 007.01-P01,007.01-C03 | M | No original replay |
| AP-H188 | V14-07 | L · W | Connect/operation/overall deadlines independent | 008.01-N03,008.01-R08 | G | Separate each qualified deadline |
| AP-H189 | V14-07 | L · W | Attempt/elapsed/resource/backoff bounds | 008.01-C06,008.01-N03 | G | Independent limits and backoff |
| AP-H190 | V14-07 | L · W | Safe pre-dispatch/terminal/transient/uncertain classifications | 008.01-P01,007.01-N01 | G | Exact reason and retry precedence |
| AP-H191 | V14-07 | L · W | Eligible retry fresh admission; no unchanged denied/malformed | 008.01-N12,008.01-N01 | M | No retry hint authority |
| AP-H192 | V14-07 | L · W | Unknown commit resolves original; timeout not no-effect | 001.02-R01,007.01-N01 | M | No recovery replay |
| AP-H193 | V14-07 | R | Deadline fences new claim, prior in-flight | 008.01-C04,008.01-C05 | M | Both orders |
| AP-H194 | V14-07 | R | Effectful replacement meets Q07-D; partial distinct residual | 007.01-P02,007.01-C02,007.01-C03 | M | All original dispositions resolved |
| AP-H195 | V14-07 | R | Definitely aborted transaction retry distinct from provider retry | 001.02-R07,001.02-R05 | M | Renewed checks |
| AP-H196 | V14-08 | L · W | Checkpoint task/run/manifest/graph/verified steps/evidence/fence/resources/outstanding IDs | 006.01-R03,008.01-R10 | G | Independent field and identity mismatches |
| AP-H197 | V14-08 | L · W | Conditional checkpoint version writes | 006.01-C02 | G | Checkpoint-specific duplicate and stale version |
| AP-H198 | V14-08 | L · W | Checkpoint not external outcome authority | 006.01-N01,006.01-N02 | M | No inferred effect |
| AP-H199 | V14-08 | L · W | Resume rechecks policy/ownership/permit/evidence/approval/reservation/exclusions/provider | 006.01-C03,008.01-N06 | G | Each predicate independently |
| AP-H200 | V14-08 | R | Corrupt checkpoint authoritative reconstruction or escalation | 008.01-R10,006.01-R03 | M | No blind replay |
| AP-H201 | V14-08 | R | Uncertain operation blocks conflict; new generation no stale permit | 012.02-N12,006.02-R01 | M | Original IDs and holds |

Totals: 201 proposed rows across 32 sources; 95 M, 87 G, 19 D. Preserve all 908 candidate fixtures. Exact SDK/provider/version, workflow and harness schema/transition, context and message binding, qualified runner isolation, statistical design, independent oracle, experiment budget and owner approval remain open. No SDK installation, inference, experiment, production chaos or runtime PASS. RQ-01/RQ-02 OPEN; 31 direct topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-C3.5-C — Persistence, API, dashboard and observability predicate register
Pinned candidate baseline `6908dcb717cabd1d6242d3a401633e955863363f`. Source blobs: V15-01 `f09042b5dd72ce2a7519bdb8a72c72b3d61b6bf6`; V15-02 `85daf6f49d4f8488e063817bbc52ec999b12fbd3`; V15-03 `45a87fae8623e599e9ea7fbd29b1ab6f2a076021`; V15-05 `19c24bf09dc27f530551173449e8b0f7fd5df8a1`; V15-06 `4eb9cd989220f450d5bc9537136aa071670ec14f`; V15-07 `8a5ce2be175474381604e04ec0b8320063e40d2f`; V16-01 `bc060b0e703184b9fa05053bb45fe5269477c4ed`; V16-02 `cd3cb2132f06bbe88f17bb195bddde65b6e472b7`; V16-03 `d257d9031ee998a23ac37320524cb2d52ae8c2eb`; V16-04 `ce004781d72b758af891417679be1c0f80469426`; V16-05 `df04b01eb7f092a75598a6b978962efecb34b846`; V16-06 `ba1e7317bcaf95a1edca45082776b7f45322f296`; V16-07 `a75ac78959d72636d7ee84e5ba9eb3ef57a9ff31`; V17-01 `8b5df062c034eaee027c1f1c2bde8f6367a3ccef`; V17-02 `afe0385e243dc98a2464c7d4c14a827114800ff4`; V17-03 `81532cff3be958d1bf3bff686c06b096ba39e1b0`; V17-04 `affc5504886b73f0f6fba82b190c6ec7b8f110df`; V17-05 `a1162d9604eb0ae79a6d581114031836ab6b06ae`; V17-06 `c3f3055576d6a9fe036a153f0e24c6a539017d2a`; V17-07 `d9889d304a1fda15616da0e09c7fe02a313e8b3b`; V17-08 `7d2b6281dbc7e9b99a96bfee783da9bb651f338c`; V18-01 `2d24b6f2fe2c0f87aa324de1e7bdea3284bc8465`; V18-02 `c0e2b1f7982dca031c8aea7e45c7d2f28fe8d1b7`; V18-03 `4833a3e1dcea7ccf71ce0039fc0afbcf88921540`; V18-04 `990acc79827ab1880f0890799bd61c34afc905ad`; V18-05 `a06b0b68b921731465828079daad4700e616fdb1`; V18-06 `90e3dd7f84f4968b2b3ce6a20871c28a216906b6`; V18-07 `8988350f9920a826df25e9a229634f2f3435d073`. M = aligned documentary candidate; G = incomplete/broad binding or qualification gap; D = documentary/owner evidence obligation without invented runtime fixture. Proposed section/predicate decomposition, not exhaustive atomic coverage or runtime PASS. V15-04 remains in C3.1. Exact independent oracles and C2 evidence reuse conditions apply. All NOT_RUN.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-I001 | V15-01 | L · W | Canonical entity types and references scoped | 010.01-N26,007.02-R09 | G | Separate missing/wrong reference per entity type |
| AP-I002 | V15-01 | L · W | Guard scope/kind/key/revision/epoch/owner identify serialization boundary | 001.03-C134,001.03-C135 | G | Exact typed key and field binding |
| AP-I003 | V15-01 | L · W | Exclusion hold binds key/operation/attempt/fence/state/reconciliation | 005.02-N04,002.02-C04 | G | Independently vary identity and state |
| AP-I004 | V15-01 | L · W | Stable ID, schema version, revision and timestamps required | 010.01-N29,006.01-N05 | G | Per-entity schema completeness |
| AP-I005 | V15-01 | L · W | Shared canonical scope independent of requester | 005.02-N07,002.01-N06 | M | No per-project partition |
| AP-I006 | V15-01 | L · W | Domain payload external by default | — | D | Data classification and approved storage contract |
| AP-I007 | V15-01 | L · W | Permit references complete current dependencies | 001.03-N08,001.03-N09,001.01-N04 | G | Inherit AP-P field-level register |
| AP-I008 | V15-01 | P · S · SM · D | Coordinator sole authoritative runtime writer | 010.01-N27 | M | No gateway write |
| AP-I009 | V15-01 | P · S · SM · D | Local durable disposition, observed ack, reconciliation and effect distinct | 007.02-N07,007.02-N13 | M | No remote success inference |
| AP-I010 | V15-01 | R | Inconsistent/missing references block and reconcile | 007.02-R09 | M | Authoritative reconstruction only |
| AP-I011 | V15-02 | L · W | Replica-set primary/snapshot/majority candidate topology | — | D | Pin server/driver and topology; no Redis; no configured database |
| AP-I012 | V15-02 | Q07-C | Snapshot alone not guard serialization | 001.03-N11,001.03-N12 | M | Real conditional writes |
| AP-I013 | V15-02 | Q07-C | Failover preserves authoritative lookup and generation | 001.02-R06,007.02-N18 | G | Qualified read semantics and no false absence |
| AP-I014 | V15-02 | Q07-C | Session/transaction/logical operation identity distinct | 001.02-R06,001.02-R07 | G | Separate original commit retry and body retry |
| AP-I015 | V15-02 | Q07-C | Definite abort differs from unknown commit | 001.02-R06,001.02-R07 | M | No new invocation from unknown |
| AP-I016 | V15-02 | Q07-C | No provider call inside transaction callback | 001.02-N07 | M | Actual fake-provider oracle |
| AP-I017 | V15-02 | Q07-C | No automatic retry recreates fresh send authority | 001.02-R01,001.02-N02 | M | No recovered send |
| AP-I018 | V15-02 | Q07-C | Qualified UTC interval/commit bound or atomic expiry mechanism | 001.01-N06,001.01-N08,001.01-R04 | M | No timeout or local wall-clock proof |
| AP-I019 | V15-02 | Q07-C | Clock freshness/skew/backward step/failover/generation | 001.01-N09,001.01-R02,001.01-R03 | G | Independent clock fault variants |
| AP-I020 | V15-02 | Q07-E | Authenticated encrypted coordinator-only writes | 010.01-N27,010.01-N32 | G | Actual TLS/identity/grants and network proof |
| AP-I021 | V15-02 | Q07-E | No database credentials in gateway/agent/adapter/browser | 010.01-N07,010.01-N27 | G | Separate credential disclosure and connection denial |
| AP-I022 | V15-02 | Q07-E | No public ingress/broad admin/cross-tenant/admin mutation | 010.01-N28,010.01-N33,010.01-N06 | G | Exact role action/resources and ingress matrix |
| AP-I023 | V15-02 | Q07-E | Separate approved maintenance role and scoped read/export | 010.01-N38,007.02-N04 | G | Separate maintenance activation and read scope |
| AP-I024 | V15-02 | Q07-E | Collection privileges not row isolation; TCB residual | — | D | Threat review; no privileged compromise guarantee |
| AP-I025 | V15-02 | R | Unavailable primary/uncertain commit blocks dispatch; original lookup | 001.02-R06,007.02-N18 | M | Restore qualification separate |
| AP-I026 | V15-03 | L · W | Unique scoped stable keys for every canonical collection | 010.01-N26,006.01-N05 | G | Exact compound index matrix and uniqueness under concurrency |
| AP-I027 | V15-03 | Q07-B | Typed canonical tuples and encoding version | 005.02-N06 | M | No delimiter collision |
| AP-I028 | V15-03 | Q07-B | GLOBAL/TENANT/PROJECT/SHARED scope identities explicit | 001.03-C119,001.03-C134,001.03-C129 | G | Exact deployment and shared topology |
| AP-I029 | V15-03 | Q07-B | Shared owner/membership separately authorized | 010.01-C03,010.01-N39 | M | No implicit access |
| AP-I030 | V15-03 | Q07-B | Guard/budget/exclusion canonical keys independent of requester | 005.02-N07,002.01-N06,001.03-C135 | M | Same key for competing commands |
| AP-I031 | V15-03 | Q07-B | Eligibility revision separate from write sequence | 001.03-C137,001.03-C139 | M | Compatible writes not invalidation |
| AP-I032 | V15-03 | Q07-B | Revision reset/overflow prohibited | 001.03-C138 | M | No generation reuse |
| AP-I033 | V15-03 | Q07-B | Old/new key migration common guard or stopped scope | 005.02-C03,005.02-C04,005.02-R02 | M | No unsafe migration |
| AP-I034 | V15-03 | Q07-B | Operation identity binds command kind and digest | 006.01-N05,002.02-N02 | G | Exact scoped command tuple |
| AP-I035 | V15-03 | L · W | Schema types/units validated; active/deadline indexes | 010.01-N29,002.01-N03 | G | Per-field validators and index plan |
| AP-I036 | V15-03 | L · W | TTL never releases exposure or authority | 002.02-N05 | M | No automatic release |
| AP-I037 | V15-03 | R | Invalid migration blocks; unresolved intent preserved | 007.02-R10 | M | Reviewed version compatibility and rollback |
| AP-I038 | V15-05 | L · W | Logical ownership distinct from transaction execution | 010.01-N10 | M | Coordinator cannot grant authority |
| AP-I039 | V15-05 | L · W/Q07-B | Admit only scoped admission authority and atomic write set | 010.01-P02,002.01-C04 | G | Exact collection/field mutations and grants |
| AP-I040 | V15-05 | Q07-B | Claim only assigned gateway attempt | 006.02-N21,001.02-N03 | M | No recovered authority |
| AP-I041 | V15-05 | Q07-B | Invalidate only authorized record owner and shared guard | 001.03-N13,001.03-N14 | M | Atomic mutation and audit |
| AP-I042 | V15-05 | Q07-B | Release unused requires authoritative proof and fencing | 002.02-C01,002.02-C02 | M | No independent deletion |
| AP-I043 | V15-05 | Q07-B | Settle verified outcome/usage and safe exclusion release | 002.02-P02,002.02-R01 | M | No unverified terminal disposition |
| AP-I044 | V15-05 | Q07-B | Stop exact emergency scope | 011.02-N01,011.02-N05 | M | Server-resolved scope |
| AP-I045 | V15-05 | Q07-B | Resume owner and reconciled current state | 011.02-N02,011.02-N03,011.02-N09 | M | No stale epoch |
| AP-I046 | V15-05 | Q07-B | Reconcile separately scoped recovery no business invocation | 010.01-N12,012.02-P02 | M | Read-only query |
| AP-I047 | V15-05 | Q07-E | Every command binds actor/scope/kind/op/digest/revisions | 010.01-N08,010.01-N26,006.01-N05 | G | Exact command schemas and mutations |
| AP-I048 | V15-05 | Q07-E | No arbitrary collection/filter/operator/script supplied by caller | 010.01-N08 | G | Separate arbitrary aggregation/script variants |
| AP-I049 | V15-05 | Q07-E | Per-identity restricted grants; no broad runtime admin or DDL | 010.01-N28,010.01-N33 | G | Actual pinned role/action matrix |
| AP-I050 | V15-05 | Q07-E | Audit insertion atomic; runtime cannot mutate history | 007.02-P01,010.01-N09 | M | No unauthorized deletion |
| AP-I051 | V15-05 | Q07-E | Maintenance separate bounded migration/retention grant | 010.01-N38,007.02-N11 | G | Independent review and preservation |
| AP-I052 | V15-05 | R | Projection divergence rebuild; authoritative disagreement freezes | 010.01-R03,007.02-R04 | M | No projection authority |
| AP-I053 | V15-06 | L · W | Event ID/op/scope/aggregate/version/type/actor/guards/correlation/time/digest | 007.02-P01,007.02-N01 | G | Independent required field omissions |
| AP-I054 | V15-06 | L · W | Invariant-changing event persists in same transaction | 007.02-P01,001.03-N14 | M | Audit failure prevents claim |
| AP-I055 | V15-06 | L · W | Guard/hold/reservation/overrun/claim/outcome linkage | 007.02-P01,002.03-N04 | G | Each event class and authoritative references |
| AP-I056 | V15-06 | L · W | No secrets in ledger | 007.02-N15 | G | Ledger-specific canary |
| AP-I057 | V15-06 | L · W | Unknown ack independently correlated without rewriting commit | 007.02-R03 | M | Separate axes |
| AP-I058 | V15-06 | L · W | Dedup by event ID and aggregate sequence tracking | 007.02-C01,007.02-C02 | M | No duplicate state |
| AP-I059 | V15-06 | L · W | Append-oriented not tamper-proof | — | D | Qualified integrity controls separate |
| AP-I060 | V15-06 | R | Projection replay only; gap/conflicting digest quarantine | 007.02-R04,007.02-C04,007.02-N02 | M | No external replay |
| AP-I061 | V15-07 | L · W | Owner-approved sensitivity/legal/operational retention windows | — | D | Exact durations and policy decisions pending |
| AP-I062 | V15-07 | L · W | Unresolved effects/active resources/exclusions protected | 002.02-N05,002.02-N07,007.01-N09 | M | No expiry release |
| AP-I063 | V15-07 | L · W | Unresolved operation and idempotency risk-window key retained | 007.01-N09,012.02-N09 | M | No unsafe eviction |
| AP-I064 | V15-07 | L · W | Fence/epoch high-water evidence protected | 008.02-N15 | M | No generation rollback |
| AP-I065 | V15-07 | L · W | Investigation/legal holds protected | 007.02-N11 | M | No unauthorized deletion |
| AP-I066 | V15-07 | L · W | Minimize data; deletion/anonymization authorized and audited | 004.01-N12,007.02-N11 | G | Scoped positive deletion and redaction |
| AP-I067 | V15-07 | R | Projection/backup deletion consistency; uncertain disposition suspends | 007.02-R11 | G | Restore/deletion evidence and no silent loss |
| AP-I068 | V16-01 | L · W | Versioned illustrative routes authenticate/authorize scope/body | 006.01-N19,006.01-N03,010.01-N06 | G | Per-route exact contract pending |
| AP-I069 | V16-01 | L · W | Tenant derived from verified identity not caller | 006.01-N04 | M | Reject spoofed scope |
| AP-I070 | V16-01 | L · W | Dispatch restricted gateway conditional claim | 006.02-N21,001.02-P01 | M | No provider secret exposure |
| AP-I071 | V16-01 | L · W | Denied/unknown/duplicate/recovered claim never send | 001.02-R01,001.02-N01,001.02-N02 | M | No fresh authority |
| AP-I072 | V16-01 | L · W | Emergency stop independent stale projection | 011.02-C04,011.02-N05 | M | Exact server-resolved scope |
| AP-I073 | V16-01 | L · W | Resume separate owner/revision command | 011.02-N09,011.02-N02 | M | New epoch |
| AP-I074 | V16-01 | L · W | Read/reconcile/settle separately scoped | 010.01-N12,012.02-P02 | G | Exact paths and role bindings |
| AP-I075 | V16-01 | R | Lost response stable operation lookup; no generic POST retry | 006.01-R06 | M | Qualified idempotency |
| AP-I076 | V16-02 | L · W | Schema/op/correlation/scope/revision/payload/digest envelope | 006.01-N03,006.01-N05,002.02-N03 | G | Independent required fields |
| AP-I077 | V16-02 | L · W | Principal from verified credential | 006.01-N04 | M | No self assertion |
| AP-I078 | V16-02 | L · W | Stop server-resolved current guard/state/epoch/audit atomic | 011.02-C04,011.02-N05,011.02-C03 | G | Atomic mutation and duplicate behavior |
| AP-I079 | V16-02 | L · W | Unknown stop ack reconciled | 011.02-R01 | M | No confirmed containment |
| AP-I080 | V16-02 | L · W | Resume current expected revision and new epoch | 011.02-N09,011.02-N04 | M | Explicit owner |
| AP-I081 | V16-02 | L · W | Typed response includes reason/revision/result/retry/reconciliation | 007.02-N12,006.01-N03 | G | Exact response schema |
| AP-I082 | V16-02 | L · W | HTTP success distinct from remote success and fresh claim | 007.02-N07,001.02-N02 | M | Separate outcome axes |
| AP-I083 | V16-02 | L · W | Server derives exclusion keys and bound guards | 005.02-N02,001.03-N10 | M | No caller authority metadata |
| AP-I084 | V16-02 | L · W | Unknown commit and effect distinct references | 007.02-N13 | M | No generic failure |
| AP-I085 | V16-02 | L · W | Proposed HTTP codes and canonical serialization | — | D | RQ-04 exact status/reason precedence and compatibility |
| AP-I086 | V16-02 | R | Matching duplicate original state; mismatched digest conflict | 006.01-C02,006.01-N05 | M | No additional invocation |
| AP-I087 | V16-03 | L · W | 23 stable machine-readable reason codes | 007.02-N12 | G | RQ-04 complete code registry and per-command applicability |
| AP-I088 | V16-03 | L · W | EXCLUSION_HELD defer; CLAIM_NOT_FRESH prohibit invocation | 005.02-N04,001.02-N02 | G | Exact reason assertions and precedence |
| AP-I089 | V16-03 | L · W | COMMIT_UNKNOWN vs EFFECT_UNKNOWN separate recovery | 007.02-N13 | M | Distinct references |
| AP-I090 | V16-03 | L · W | Reason alone never authorizes retry | 008.01-N12 | M | Fresh admission required |
| AP-I091 | V16-03 | L · W | Severity/safe explanation/retry class/recovery action | 007.02-N12,007.02-N15 | G | Every code and redaction |
| AP-I092 | V16-03 | L · W | Unknown code nonretryable | 007.02-N12 | M | Fail closed |
| AP-I093 | V16-03 | R | Preserve cause/correlation and version taxonomy | 007.02-N13 | G | No semantic drift or silent overwrite |
| AP-I094 | V16-04 | L · W/Q07-E | Pinned server identity/transport/schema/version/credential/approval | 006.02-N09,006.02-N10,006.02-N29 | G | Independent descriptor and protocol fields |
| AP-I095 | V16-04 | Q07-E | Approved action/target/effect/resource/recovery bound | 006.02-N13,012.02-N04,010.01-N16 | G | Separate field and grant checks |
| AP-I096 | V16-04 | L · W | Discovery and tool metadata untrusted; no grant/conflict key | 006.02-N11,005.02-N02 | M | Server approved derivation |
| AP-I097 | V16-04 | Q07-E | No agent credential or unrestricted transport | 006.02-N12,006.02-N17 | M | No bypass |
| AP-I098 | V16-04 | Q07-E | Nested invocation separately governed | 006.02-N03,006.02-P02 | M | No inherited authority |
| AP-I099 | V16-04 | Q07-E | Read-only discovery scoped and budgeted | 006.02-N13 | G | Positive query and quota enforcement |
| AP-I100 | V16-04 | Q07-E | Reject drift/substitution/forwarding/arbitrary URL/redirect | 006.02-N09,006.02-N10,006.02-N12,006.02-N05 | G | Separate transport cases |
| AP-I101 | V16-04 | Q07-E | Local stdio/process egress isolation equivalent | 006.02-N04,006.02-N07 | G | Exact interception and subprocess boundary |
| AP-I102 | V16-04 | R | Registry invalidation shared guard; disable unqualified; reconcile | 006.02-C01,006.02-C02,006.02-R03 | M | No direct fallback |
| AP-I103 | V16-04 | Acceptance | Pinned MCP protocol/transport qualification | — | D | No approved runtime integration |
| AP-I104 | V16-05 | L · W | Skill ID/version/provenance/digest/owner/review bound | 006.02-N22,006.02-N23 | G | Independent required fields |
| AP-I105 | V16-05 | L · W | IO/capability/context/resource contract | 006.02-N25,002.03-N02 | G | Separate schema and limits |
| AP-I106 | V16-05 | L · W | Skill instructions not authority; tools checked independently | 006.02-N25 | M | No capability escalation |
| AP-I107 | V16-05 | L · W | No automatic install or execution from discovery | 006.02-N24 | M | No effect |
| AP-I108 | V16-05 | Acceptance | Scoped project access | 010.01-N30 | M | No cross-project grant |
| AP-I109 | V16-05 | R | Revocation/change guard ordering and quarantine | 006.02-C05,006.02-C06 | M | Preserve earlier claims |
| AP-I110 | V16-05 | R | Preserve manifest/checkpoint; requalify before resume | 006.02-R01,006.02-N23 | G | Exact skill revision on restart |
| AP-I111 | V16-06 | L · W | Neutral validate/execute/query/normalize interface | 012.01-P01,012.01-P02 | G | Exact method/schema and domain equivalence |
| AP-I112 | V16-06 | Q07-D | Provider account/namespace/endpoint/action/digest bound | 012.02-N02,012.02-N03 | G | Each identity field separately |
| AP-I113 | V16-06 | Q07-D | Effect cardinality and atomicity qualified | 012.02-N01 | G | Exact single/partial effect semantics |
| AP-I114 | V16-06 | Q07-D | Dedup scope/retention/equivalence/concurrent behavior | 012.02-C01,012.02-N07,012.02-N03 | G | Separate retention and equivalence bounds |
| AP-I115 | V16-06 | Q07-D | Timeout/delayed send/status lag qualified | 012.02-C03,012.02-N07,012.02-R01 | M | No timeout cancellation |
| AP-I116 | V16-06 | Q07-D | Partial effect and measured final usage | 012.02-R02,002.02-R04 | G | Component-level accounting |
| AP-I117 | V16-06 | Q07-D | Enforceable ceiling and canonical exclusion contract | 012.02-N04,005.02-N01 | M | No unqualified admission |
| AP-I118 | V16-06 | Q07-D | Evidence provenance and authoritative outcome query | 007.01-N10,012.02-P02 | G | Exact provider evidence oracle |
| AP-I119 | V16-06 | Q07-D | Even durable idempotency cannot replace unresolved effect | 012.02-N06 | M | Conservative profile |
| AP-I120 | V16-06 | Q07-D | Definitive no-effect and delayed-send exclusion before fresh admission | 012.02-P01,012.02-C03 | M | All original dispositions reconciled |
| AP-I121 | V16-06 | Q07-D | Completed effect no retry; terminal partial distinct residual | 007.01-P01,012.02-R02 | M | No original replay |
| AP-I122 | V16-06 | Q07-D | New key requires reviewed contract and original business linkage | 012.02-N05,012.02-N10 | G | Positive reviewed key change distinct from bypass |
| AP-I123 | V16-06 | Q07-D | Disable implicit SDK/client/proxy/queue retry/redirect | 001.02-R05,006.02-N05 | G | Each transport layer independently |
| AP-I124 | V16-06 | Q07-D | Recovery query separately scoped/read-only/resource bound | 012.02-P02,010.01-N12 | G | Independent query ceiling |
| AP-I125 | V16-06 | Acceptance | No concrete vendor certified or continuity extension approved | — | D | Pinned provider/transport qualification and owner decision |
| AP-I126 | V16-07 | L · W | End-to-end authenticated ingress through settlement/projection/recovery | 006.01-P02,007.02-P01 | G | Exact integration manifest and state oracle |
| AP-I127 | V16-07 | L · W | Isolated test database/provider and actual ledger/effect oracle | 009.02-N07,009.02-N06 | M | Simulation not transaction proof |
| AP-I128 | V16-07 | L · W | Concurrent malformed/cross-tenant/revocation/unknown/idempotency/bypass | 006.01-N03,010.01-N06,001.02-R01,006.02-N08 | G | Exact case matrix |
| AP-I129 | V16-07 | L · W | Shared guard/exclusion/release and evidence/approval races | 001.03-C129,005.02-C01,002.02-C01,004.02-C01,011.01-C01 | G | Both orders and exact scope |
| AP-I130 | V16-07 | L · W | Clock/expiry/overrun/duplicate/recovered claim | 001.01-C01,002.03-C01,001.02-N01,001.02-N02 | G | Individual boundaries |
| AP-I131 | V16-07 | L · W | Versioned seed/reason/evidence manifest | 009.02-N11,009.01-P02 | G | Exact independent oracle |
| AP-I132 | V16-07 | R | Hard failure halts suite; verified reset | 009.02-N01,009.02-R07 | G | No retry-away failure |
| AP-I133 | V16-07 | Acceptance | No test execution or independent acceptance authorized | — | D | Owner and reviewer packet |
| AP-I134 | V17-01 | L · W | Every panel scoped revision and freshness | 010.02-P01,010.02-N01 | G | Per-panel stale indicator |
| AP-I135 | V17-01 | L · W | Stop status and unresolved effects prominent | 011.02-R06 | G | Visible unconfirmed containment |
| AP-I136 | V17-01 | L · W | Cached role alone cannot enable privilege | 010.02-N05 | M | Backend authority |
| AP-I137 | V17-01 | L · W | Approval detail exact scope/digest/expiry/risk/ceiling/evidence | 011.01-N17,011.01-N23 | G | Each field displayed and verified |
| AP-I138 | V17-01 | L · W | Keyboard/text labels and high-impact confirmation | 010.02-P02 | G | Separate accessibility and exact scope confirmation |
| AP-I139 | V17-01 | R | Stale disables ordinary mutations; stop separately reachable | 010.02-R02,010.02-R03 | M | No stale authority |
| AP-I140 | V17-01 | R | Unavailable API explicit stop failure/unknown and escalation | 011.02-R05 | M | No inferred success |
| AP-I141 | V17-01 | Acceptance | Optional UI usability and accessibility qualification | — | D | No UI implemented |
| AP-I142 | V17-02 | L · W | Optional Angular typed client/version/auth transport | — | D | Pinned implementation decision pending |
| AP-I143 | V17-02 | L · W | Backend authorizes every request; project state scoped | 010.02-N02,010.02-C02 | M | UI not security boundary |
| AP-I144 | V17-02 | L · W | No provider secret or restricted evidence in browser storage | 010.02-N06 | M | Inspect all storage paths |
| AP-I145 | V17-02 | L · W | Untrusted rendering sanitized | 010.02-N07 | M | No injected execution |
| AP-I146 | V17-02 | L · W | Read projections separate from command responses | 007.02-N07 | G | Distinct client state axes |
| AP-I147 | V17-02 | R | Read-only stale mode/stop unavailable; reconnect lookup | 011.02-R05,010.02-R01 | M | No assumed success |
| AP-I148 | V17-03 | L · W | Route guard UX only; server access checks | 010.02-N03 | M | Unauthorized deep link rejected |
| AP-I149 | V17-03 | L · W | Project/object scope match and deep link refetch | 010.02-N03,010.02-C02 | G | Independent object mismatch |
| AP-I150 | V17-03 | L · W | Navigation never mutates | 010.02-N04 | M | No implicit command |
| AP-I151 | V17-03 | R | Safe scoped error and clear prior project data | 010.02-C02,010.02-N03 | M | No cached data exposure |
| AP-I152 | V17-04 | L · W | Session/tenant/project generation keyed immutable typed state | 010.02-N01,010.02-C02 | G | Independent session and tenant/project generation |
| AP-I153 | V17-04 | L · W | Pending op keyed separately; revision/sequence freshness | 010.02-R01,010.02-C03 | M | Discard stale response |
| AP-I154 | V17-04 | L · W | Gap detection and refetch | 010.02-C03,007.02-C02 | G | Client gap-specific case |
| AP-I155 | V17-04 | L · W | Local commit vs remote outcome; duplicate/recovered not fresh | 007.02-N07,001.02-N02 | G | Client projection-specific semantics |
| AP-I156 | V17-04 | L · W | No optimistic approval/stop/dispatch success | 011.02-R06,011.01-R01 | G | Separate command types |
| AP-I157 | V17-04 | R | Clear scoped state logout/project switch | 010.02-C01,010.02-C02 | M | Discard delayed response |
| AP-I158 | V17-04 | R | Stale ordinary mutation denied; emergency stop independent | 010.02-R02,010.02-R03,011.02-C04 | M | Current server scope and guards |
| AP-I159 | V17-04 | R | Unknown ack not containment; fresh owner resume | 011.02-R01,011.02-N09 | M | No automatic rearm |
| AP-I160 | V17-05 | L · W | All budget scope/unit/window/limit/usage/reserved/uncertain displayed | 002.02-P03,002.02-N06 | G | Each field and applicable pool |
| AP-I161 | V17-05 | L · W | Uncertainty not double counted | 002.02-P03 | M | Remaining admissible capacity 50 in supplied synthetic fixture |
| AP-I162 | V17-05 | L · W | Parent/shared cap and known reset/freshness shown | 002.01-N01,002.01-C06,008.01-R12 | G | No invented reset or isolated child headroom |
| AP-I163 | V17-05 | L · W | Actual overrun and blocked admission displayed | 002.03-N06 | M | No capped usage display |
| AP-I164 | V17-05 | L · W | Exclusion/settlement unresolved separate; expiry not capacity | 002.02-N07,002.02-R02 | M | No inferred release |
| AP-I165 | V17-05 | L · W | Budget change exact scoped approval and revision | 011.01-N23,002.02-N03 | G | Adjustment-specific grant |
| AP-I166 | V17-05 | R | Unavailable ledger unknown; stale adjustment blocked | 002.02-R05 | M | No optimistic update |
| AP-I167 | V17-06 | L · W | Active versions/candidate diff/scope/conflicts/approval/retirement dependencies | 005.01-R07,005.01-N25 | G | Each displayed field and dependency |
| AP-I168 | V17-06 | L · W | Propose/review/approve/activate separate authority | 005.01-C03,011.01-N06 | G | Each UI command authorization |
| AP-I169 | V17-06 | L · W | No agent autoactivation | 005.01-N22 | M | No implicit change |
| AP-I170 | V17-06 | L · W | Reason codes and unresolved conflicts visible | 005.01-N25,007.02-N12 | G | Exact safe display |
| AP-I171 | V17-06 | R | Stale digest/base requires refresh/review; prior authorized version retained | 005.01-R07,005.01-N17 | M | No silent activation |
| AP-I172 | V17-07 | L · W | Principal/eligibility/obligation/task/lease/fence/permit/usage/hold/intent/outcome displayed | 003.01-N14,007.02-N14 | G | Field-level projection mapping |
| AP-I173 | V17-07 | L · W | Durable claim distinct from remote invocation | 007.02-N07 | M | No inferred effect |
| AP-I174 | V17-07 | L · W | Heartbeat distinct from completion and current ownership | 003.01-N14,003.02-N06 | M | No false active owner |
| AP-I175 | V17-07 | L · W | Reported vs independently verified result | 007.02-N14 | M | No unsupported success |
| AP-I176 | V17-07 | L · W | Scoped redacted views | 010.01-N06,004.01-N22 | G | Monitor-specific isolation |
| AP-I177 | V17-07 | R | Stale heartbeat unknown not failure or automatic reassignment | 003.02-R12 | M | Ledger recovery only |
| AP-I178 | V17-08 | L · W | Approval exact requester/operation/digest/policy/evidence/risk/budget/expiry/disposition | 011.01-N17,011.01-N23 | G | Each required displayed field |
| AP-I179 | V17-08 | L · W | Explicit approve/deny/defer and rationale/confirmation | 011.01-N16,011.01-N24 | G | Separate disposition and rationale rules |
| AP-I180 | V17-08 | L · W | Implementation approval distinct runtime; no direct dispatch | 011.01-N07,011.01-N08 | M | No P09 inference |
| AP-I181 | V17-08 | L · W | Stop scope and in-flight warning; acknowledgement not cancellation | 011.02-C02,011.02-R06 | M | No remote cancellation claim |
| AP-I182 | V17-08 | L · W | Rearm owner/reconciled state/new epoch | 011.02-N02,011.02-N03,011.02-N04 | M | No stale permit |
| AP-I183 | V17-08 | L · W | Stale projection not stop veto; server guard resolution | 011.02-C04,011.02-N05 | M | Exact scope |
| AP-I184 | V17-08 | R | Lost response uncertain; lookup; stale/expired approval disabled | 011.02-R06,011.01-N17 | M | No optimistic success |
| AP-I185 | V17-08 | Acceptance | Duplicate submit original operation | 011.01-C03 | M | No extra decision |
| AP-I186 | V18-01 | L · W | Telemetry nonauthoritative distinct from governance records | 009.01-N08,007.02-R01 | M | No health inference from missing signal |
| AP-I187 | V18-01 | L · W | Scoped health/latency/queue/exposure/leases/denials/unknown/reconciliation age | 007.02-R01,009.01-N07 | G | Per-metric unit/window/scope |
| AP-I188 | V18-01 | L · W | OpenTelemetry exporter/version candidate | — | D | No dependency qualification |
| AP-I189 | V18-01 | P · S · SM · D | Diagnostic signals redacted; mandatory audit transactional | 007.02-P01,007.02-N15 | M | No audit bypass |
| AP-I190 | V18-01 | R | Collector degraded visibility unknown, ledger failure blocks claims | 007.02-R01,007.02-R02 | M | Distinct outage behavior |
| AP-I191 | V18-01 | R | Earlier claims reconcile; no telemetry replay effects | 007.02-R04,001.02-R03 | M | No fabricated evidence |
| AP-I192 | V18-02 | L · W | Actor/scope/op/correlation/revision/policy/epoch/fence/reason/intent/outcome | 007.02-P01,007.02-P02 | G | Required audit field variants |
| AP-I193 | V18-02 | L · W | Invariant-changing audit atomic | 007.02-P01,001.03-N14 | M | Audit failure blocks |
| AP-I194 | V18-02 | L · W | Guard/exclusion/settlement/overrun/ack/outcome linked | 007.02-R03,002.03-N04 | G | Each event type |
| AP-I195 | V18-02 | L · W | Denied and uncertain durable evidence; reported/observed/verified separate | 007.02-N14,007.02-N13 | G | Exact denied and uncertainty records |
| AP-I196 | V18-02 | L · W | Redact; audit access independently authorized | 007.02-N04,007.02-N15 | M | No cross-scope disclosure |
| AP-I197 | V18-02 | L · W | Append semantics not tamper resistance | — | D | Integrity qualification pending |
| AP-I198 | V18-02 | R | Sequence/digest gap and duplicates quarantined/reconciled | 007.02-N02,007.02-C01,007.02-C04 | M | Preserve evidence and holds |
| AP-I199 | V18-03 | L · W | Structured time/severity/service/version/event/pseudonymous IDs/correlation/op/reason/duration | 007.02-N16 | G | Exact allowlist and field schema |
| AP-I200 | V18-03 | L · W | No credentials/raw prompts/secrets/unneeded personal data | 007.02-N15 | G | Separate sensitive classes and exports |
| AP-I201 | V18-03 | L · W | Bound log size and cardinality | 007.02-N16 | G | Independent size/cardinality caps |
| AP-I202 | V18-03 | L · W | Diagnostics not authority or effect proof | 007.02-N07 | M | No success inference |
| AP-I203 | V18-03 | R | Redaction failure quarantines and escalates | 007.02-N15,004.01-N22 | G | Actual export denial and incident record |
| AP-I204 | V18-03 | R | Bounded buffer drops optional with counters not mandatory events | 007.02-R12,007.02-R02 | M | Distinct sink and ledger failure |
| AP-I205 | V18-04 | L · W | Propagate trace through API/admission/storage/gateway/provider/reconciliation | 007.02-R05 | G | Every boundary and async span link |
| AP-I206 | V18-04 | L · W | Incoming trace metadata not identity or permission | 007.02-N03 | M | No forged authority |
| AP-I207 | V18-04 | L · W | Durable operation correlation; no sensitive attributes | 007.02-N15,007.02-R05 | G | Trace-specific redaction |
| AP-I208 | V18-04 | L · W | Sampling never removes mandatory audit | 007.02-C03 | M | Required ledger remains |
| AP-I209 | V18-04 | L · W | Span success not verified effect; commit vs effect uncertainty | 007.02-N07,007.02-N13 | M | Separate outcomes |
| AP-I210 | V18-04 | L · W | Fresh/recovered claim and invocation evidence distinct | 001.02-N02,001.02-P01 | G | Trace-specific field binding |
| AP-I211 | V18-04 | R | Broken propagation durable IDs; missing span not failure | 007.02-R05 | M | No inferred outcome |
| AP-I212 | V18-05 | L · W | Counters decisions/reasons/claims/verified/hard/uncertain/recovery/retry | 007.02-P01,009.01-N07 | G | Exact event-to-counter mapping |
| AP-I213 | V18-05 | L · W | Gauges holds/exclusions/queue/reconciliation age and overrun | 002.02-P03,002.03-N06 | G | Separate scope/unit and actual usage |
| AP-I214 | V18-05 | L · W | Uncertainty not counted twice | 002.02-P03 | M | Ledger totals |
| AP-I215 | V18-05 | L · W | Latency units and bounded labels; scoped drilldown | 007.02-N16,002.02-N06 | G | Exact histogram and cardinality |
| AP-I216 | V18-05 | L · W | Window/denominator/gaps reported; uptime not reliability | 009.01-N07,009.01-N08 | M | No fabricated rate |
| AP-I217 | V18-05 | R | Missing denominator unavailable; reset-aware reconciliation | 007.02-R13,009.01-N07 | M | No incorrect resource totals |
| AP-I218 | V18-05 | Acceptance | Duplicate delivery and unit mismatch detected | 007.02-C01,002.02-N06 | G | Metric-specific dedup |
| AP-I219 | V18-06 | L · W | P1/P2 trigger taxonomy and owner-approved thresholds/routing/targets | — | D | No adopted numerical thresholds |
| AP-I220 | V18-06 | L · W | Alert scope/correlation/evidence/severity/safe action | 007.02-C06 | G | Independent required fields |
| AP-I221 | V18-06 | L · W | Dedup/rate-limit notifications not incident records | 007.02-C06 | G | Notification-specific limit and incident completeness |
| AP-I222 | V18-06 | L · W | Alert not stop/rearm authority | 011.02-N07 | M | Separate authenticated command |
| AP-I223 | V18-06 | L · W | Unknown stop not confirmed; preserve in-flight exposure | 011.02-R07 | M | No false containment |
| AP-I224 | V18-06 | R | Transport failure persists pending and eligible routing | 008.01-R16 | M | No notification-success inference |
| AP-I225 | V18-06 | Acceptance | False positive and missing ack separate | 011.02-R07,007.02-C06 | G | No automatic action on false alert |
| AP-I226 | V18-07 | L · W | Evidence exact source/commit/blob/environment/config/procedure/output/ledger/digest/reviewer/time/disposition | 007.02-P02,007.02-N06 | G | Each required field and exact procedure coverage |
| AP-I227 | V18-07 | L · W | PASS/FAIL/NOT_RUN/INCONCLUSIVE distinct; missing cannot pass | 009.02-N05,007.02-N06 | M | No false pass |
| AP-I228 | V18-07 | L · W | Scoped redacted export; chain of custody qualified | 007.02-N04,007.02-N01 | G | Exact integrity and export grants |
| AP-I229 | V18-07 | L · W | Owner approval separately recorded | — | D | No independent acceptance or owner decision inferred |
| AP-I230 | V18-07 | L · W | Changed artifact revalidated; partial scan not exhaustive | 008.01-N13,007.02-N06 | G | Exact baseline and coverage |
| AP-I231 | V18-07 | L · W | Self-review not independent | 007.02-N05 | M | Distinct reviewer |
| AP-I232 | V18-07 | R | Incomplete export/digest mismatch invalid; retain original/re-export authorized | 007.02-R06,007.02-N01 | M | Preserve negative results |

Totals: 232 proposed rows across 28 sources; 118 M, 99 G, 15 D. Preserve all 908 candidate fixtures. Exact collection schemas, canonical keys/indexes, database roles/driver/time, API status/reason precedence, MCP/provider contracts, UI projection state and observability/evidence oracles remain unqualified. No configured database, network probe, SDK, UI, telemetry collector or runtime test. RQ-01/RQ-02 OPEN; 31 direct topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only. No implementation authorization.


## RQ-01-C3.5-D — Recovery, operations, research and final qualification predicate register
Pinned candidate baseline `f541e47dd01cba8faa5db5b7565ceb47ec1ec180`. Source blobs: V19-01 `fc7673f9e2f341ed1a4c6d3fdfc66ddefb198475`; V19-03 `ea93b6d8dd3749058d6a7bbf84cfac41c6ae44d6`; V19-04 `355974e5dc4226102eba35dce1f34be4821523f9`; V19-06 `988aa59acc5595959b806a4fc2924a5a5d70db96`; V20-01 `6715691fcfd09f68ea4f22cf8dc303cf8ef50563`; V20-02 `12b22983f3d74d5312c2b78bae51edc1bef33696`; V20-03 `cf141229790d1b56bc3f4a1a9850253183c987dc`; V20-04 `5db8233a4b6951bcaf4d0c106c8f57977441060a`; V20-05 `1d80048eecebb8b645f293db0b5eb0482037ec7f`; V20-06 `55de4d627348dd6b7d1822adbfc11ede18823b7f`; V20-07 `cd5cdff61ccd6e5097a784ac2547185cc1e26858`; V21-01 `546532d7c6c3db13c1f1a3d04cf1c5314c3740a7`; V21-02 `05ba57c7b4bceffb5ce1d89de82ed0ea71b43e3b`; V21-03 `1e2008246731e5697153b60d9b57e2c40dc96be9`; V21-04 `592603714b8635ce0a9800618d25b6973d98b83b`; V21-05 `415237359052c330183f3406f78f5e4e2c25d6b0`; V21-06 `da313ac4dd598f581be6afe2daa432fcc73a4ad9`; V21-07 `c6a0c97a23b3bd5c7b4a1d8c6255aeeef8b8fced`; V21-08 `2a4142a7d4ce3e344674c5dfa24dae88f9120d0a`; V22-01 `ba905247ebd6faf5d4b85d28e6c3faf35a5a7f99`; V22-02 `bee6c750d9953823ee4b6d403498880e1cfcfdea`; V22-03 `a221968dec1a493c1c1e376af62a13272b0e6f02`; V22-04 `3557b6aba2c4a1eba31f18d8b1a3ecaeea53822a`; V22-05 `d1dd5173f0ad082537a12799330043ebfbaeb084`; V22-06 `4ab43605980a080fdc28d5f798f7cbf4c95f9a82`; V22-07 `be5ccbcfe66134848610a3ff6a90c92fd8ccf2c0`. V22-01 self-reference is to the pre-append blob only. M = aligned documentary candidate, G = incomplete/broad binding or qualification gap, D = documentary/research/owner evidence obligation. Research estimands and owner gates are not fabricated runtime fixtures. Section/predicate locators are proposed decompositions; neither structural reference validity nor source coverage constitutes exhaustive atomic semantic acceptance. All runtime NOT_RUN; C2 reuse requirements apply.

| Predicate ID | Source | Section | Required predicate | Candidate references | Disposition | Binding / oracle requirement |
|---|---|---|---|---|---|---|
| AP-Q001 | V19-01 | L · W | Classify authority availability, local disposition and remote certainty | 008.01-R03,008.01-R05 | G | Independent incident axes |
| AP-Q002 | V19-01 | L · W | Confirm scoped containment or hold and escalate | 008.01-N07 | M | No replacement while unconfirmed |
| AP-Q003 | V19-01 | L · W | Prior claims and resource/exclusion exposure retained | 008.01-R04,002.02-R01 | M | No premature release |
| AP-Q004 | V19-01 | L · W | Separately authorized recovery ownership and read-only query | 007.01-N08,012.02-P02 | M | No business invocation |
| AP-Q005 | V19-01 | P · S · SM · D | Incident lifecycle distinct from task/permit and original references | 008.01-R08 | G | Exact transitions and evidence bindings |
| AP-Q006 | V19-01 | Q07-D | Resolve local commit then effect then settlement acknowledgement | 008.01-R01,008.01-R02,008.01-R05,008.01-R07 | G | Separate fault boundary and ordered disposition |
| AP-Q007 | V19-01 | Q07-D | No possible send requires authoritative proof; missing provider status insufficient | 007.01-P02,012.02-C03 | M | No inference from absence |
| AP-Q008 | V19-01 | Q07-D | Complete returns prior result; residual/no-effect fresh admission only | 007.01-P01,007.01-C03,012.02-P01 | M | No blind replay |
| AP-Q009 | V19-01 | R | Bound recovery attempts and elapsed time; preserve evidence | 007.01-R05,007.01-R07 | M | Escalate unresolved |
| AP-Q010 | V19-03 | L · W | Compare authoritative operation/task/reservation/permit/intent/outcome/guard/hold/audit versions | 007.02-R09,010.01-R03 | G | Each required record and version |
| AP-Q011 | V19-03 | L · W | Projection never overwrites authoritative history | 007.02-N17 | M | No projection authority |
| AP-Q012 | V19-03 | L · W | Compensating correction scoped/versioned with before/after evidence | 007.02-P03 | M | Monotonic fences and guard writes |
| AP-Q013 | V19-03 | L · W | Missing projection distinct from contradictory authority | 007.02-R04,010.01-R03 | M | Rebuild versus freeze |
| AP-Q014 | V19-03 | Q07-F | Independent post-snapshot history complete, not just known matches | 008.02-N16 | M | Completeness oracle |
| AP-Q015 | V19-03 | Q07-F | Join canonical scope/business/op/attempt/provider key/digest | 007.01-N03,007.01-N05 | G | Each join field |
| AP-Q016 | V19-03 | Q07-F | Rebuild usage/liability/exclusions atomically | 008.02-R08,002.02-R01 | G | Component-level reconciliation |
| AP-Q017 | V19-03 | Q07-F | Independent high-water and old-writer closure before generation advance | 008.02-N19,008.02-C05 | G | Independent evidence and scope closure |
| AP-Q018 | V19-03 | R | Contradictions freeze scope pending independent disposition | 008.02-R08 | M | No rearm |
| AP-Q019 | V19-04 | L · W | Expired lease/missing heartbeat not failed task | 003.02-N06 | M | No automatic failure |
| AP-Q020 | V19-04 | L · W | Conditional fencing and authoritative dispatch inspection | 003.02-N03,003.02-R02 | M | No stale owner |
| AP-Q021 | V19-04 | L · W | Safe no-claim/no-effect proof before atomic release/requeue | 003.02-R06,003.02-P01 | M | Fresh admission |
| AP-Q022 | V19-04 | L · W | Possible claim assigns recovery only; obligation identity retained | 003.02-R01,003.02-R02 | M | No new business effect |
| AP-Q023 | V19-04 | R | Unavailable provider retains exposure | 003.02-R04 | M | No replay |
| AP-Q024 | V19-04 | Q07-F | Restored orphan not proof old worker dead | 003.02-R05 | M | Independent closure |
| AP-Q025 | V19-04 | Q07-F | Independent generation bounds and complete local/remote/settlement history | 008.02-N16,008.02-N19 | G | Exact history and generation families |
| AP-Q026 | V19-04 | Q07-F | Delayed original send excluded before fresh admission | 012.02-C03 | M | Remain stopped if proof absent |
| AP-Q027 | V19-06 | L · W | Provider/capability scope and eligible failure window | 008.01-N04 | G | Exact canonical key and eligible failure classes |
| AP-Q028 | V19-06 | L · W | Thresholds and probe budget owner approved | — | D | No numerical defaults adopted |
| AP-Q029 | V19-06 | L · W | OPEN invalidates required guard; previous claims in flight | 008.01-C02,008.01-C03 | M | Both orders |
| AP-Q030 | V19-06 | L · W | HALF_OPEN bounded authorized probes only | 008.01-P02,008.01-C01 | M | Concurrent cap |
| AP-Q031 | V19-06 | L · W | Health probe not replay and cannot waive stop/policy/capacity | 008.01-N05,008.01-N02 | M | Normal admission |
| AP-Q032 | V19-06 | R | Conservative restart; unresolved effects independently reconciled | 008.01-R09,008.01-R08 | M | No automatic rearm |
| AP-Q033 | V20-01 | L · W | Release manifest source/image/lock/schema/config/scope | 008.01-N13,008.02-N17 | G | Separate manifest fields |
| AP-Q034 | V20-01 | L · W | Preflight compatibility/backup/authority and preserve exposure/generations | 008.02-N17,008.02-R09 | G | Per-check evidence |
| AP-Q035 | V20-01 | L · W | ADR-009 exclusion and environment separation | 009.02-N03,010.01-N33 | G | Resolved dependency graph and environment proof |
| AP-Q036 | V20-01 | L · W | Explicit deployment authorization | 011.01-N18 | M | No implicit approval |
| AP-Q037 | V20-01 | P · S · SM · D | Operations lifecycle independent from runtime authority | 011.01-N18,011.02-N08 | G | Exact transition matrix |
| AP-Q038 | V20-01 | R | Failed rollout contains via scoped guard and confirms stop | 011.02-R01,011.02-C01 | M | Prior claims retained |
| AP-Q039 | V20-01 | R | Rollback requires compatible state and authorization | 008.02-R09 | M | No stale workers or authority |
| AP-Q040 | V20-01 | Acceptance | Container topology and release tooling not adopted | — | D | Pinned release and independent approval |
| AP-Q041 | V20-02 | L · W | Owner/operator/verifier/recovery roles and on-call assignment | — | D | No assumed staffing/SLA |
| AP-Q042 | V20-02 | L · W | Independent verifier required | 011.01-N19 | M | No self-review |
| AP-Q043 | V20-02 | L · W | Daily review authority/unknown ops/exposure/guards/clock/backup/telemetry/dependencies | — | D | Versioned checklist and operational evidence |
| AP-Q044 | V20-02 | L · W | Maintenance request scope/version/risk/cap/rollback | 011.01-N18 | G | Exact bounded change manifest |
| AP-Q045 | V20-02 | R | Authorized containment and verified recovery | 011.02-R01,008.02-R09 | G | Operational drill |
| AP-Q046 | V20-02 | R | Maintenance completion never rearms | 011.02-N08 | M | Explicit owner |
| AP-Q047 | V20-03 | L · W | Exact source/artifact digest and isolated reproducible build | 008.01-N13 | G | Pinned build inputs and outputs |
| AP-Q048 | V20-03 | L · W | Markdown/link/anchor/Mermaid and later authorized tests | — | D | RQ-09 actual rendering and audit pending |
| AP-Q049 | V20-03 | L · W | Untrusted PR cannot access production credentials | 011.01-N21 | M | Isolated runner negative case |
| AP-Q050 | V20-03 | L · W | Pin dependencies and ADR-009 direct/transitive/import exclusion | 009.02-N03 | G | Actual manifests/locks/build artifacts absent |
| AP-Q051 | V20-03 | L · W | Unrun check not PASS; CI success not deployment approval | 009.02-N12,011.01-N20 | M | No gate inference |
| AP-Q052 | V20-03 | R | Failed check blocks promotion; logs/digest retained | 008.01-N13 | G | Actual promotion oracle |
| AP-Q053 | V20-03 | R | Rollback requires compatible artifact and explicit authorization | 008.02-R09,011.01-N18 | M | No bypass |
| AP-Q054 | V20-04 | L · W | Candidate private topology/TLS/identities/firewall/capacity/failure domains | — | D | No procurement/vendor/sizing/budget adopted |
| AP-Q055 | V20-04 | L · W | Restricted egress and no direct credential/database access | 006.02-N17,010.01-N07 | M | Actual network and secret probes pending |
| AP-Q056 | V20-04 | L · W | Single host not verified multi-node HA | 008.02-N18 | M | No unsupported resilience claim |
| AP-Q057 | V20-04 | R | Host/network failure fences old gateway before replacement | 008.02-R10 | M | No split-brain |
| AP-Q058 | V20-04 | R | Prior claims remain uncertain and held | 008.01-R05 | M | Reconcile |
| AP-Q059 | V20-04 | Acceptance | Disk exhaustion prevents durable intent and new send | 008.01-R17 | M | No claim without ledger |
| AP-Q060 | V20-04 | Acceptance | Resource/network/failover qualification | — | D | Actual infrastructure not provisioned |
| AP-Q061 | V20-05 | L · W | Typed environment/schema/endpoints/limits/time/identity/flags manifest | 001.01-N15 | G | Each field independently |
| AP-Q062 | V20-05 | L · W | Unknown or unsafe missing config fails closed | 001.01-N15 | M | Startup and reload separate variants |
| AP-Q063 | V20-05 | L · W | Secrets resolved only by approved service; no raw repo/UI/log secrets | 010.02-N06,007.02-N15 | G | All channels and references |
| AP-Q064 | V20-05 | L · W | Config/capability/exclusion/clock revision bound to claim | 001.03-N07,001.03-C25,001.03-C26 | G | Each dependency and real shared guard |
| AP-Q065 | V20-05 | L · W | Unqualified atomic invalidation requires containment | 001.03-R02 | M | No unsafe reload |
| AP-Q066 | V20-05 | R | Prior config retained only if authorized; otherwise stop | 008.01-R18 | M | No silent rollback |
| AP-Q067 | V20-05 | R | Digest and approved rollback recorded | 008.01-N13 | G | Exact change evidence |
| AP-Q068 | V20-06 | L · W | Runbook incident/scope/authority/preconditions/state/steps/evidence/stop/rollback/handoff | 008.01-R19 | G | Each mandatory field |
| AP-Q069 | V20-06 | L · W | Startup/stop/reconcile/backup/rotation/resume procedures | — | D | Reviewed tabletop protocols; no live run |
| AP-Q070 | V20-06 | L · W | Elapsed time cannot release uncertain holds | 002.02-N08 | M | Authoritative proof |
| AP-Q071 | V20-06 | L · W | Unknown local commit vs remote effect separate; no recovered invocation | 007.02-N13,001.02-N02 | M | Separate axes |
| AP-Q072 | V20-06 | L · W | Confirmed stop and reconciliation before explicit rearm | 011.02-R01,011.02-N03 | M | No implicit resume |
| AP-Q073 | V20-06 | R | Unexpected observation halts, preserves evidence, escalates | 008.01-R19 | M | No destructive improvisation |
| AP-Q074 | V20-06 | Acceptance | Failed credential rotation during recovery | 011.02-R08 | M | Remain stopped |
| AP-Q075 | V20-07 | L · W/Q07-F | Encrypted consistent backup and approved key/access/hold policy | 008.02-N09,008.02-N10 | G | Exact encryption and snapshot consistency evidence |
| AP-Q076 | V20-07 | Q07-F | Manifest scope/deployment/boundary/oplog/versions/digests/producer/timestamps/reviewer | 008.02-N09 | G | Separate mandatory fields and completeness |
| AP-Q077 | V20-07 | Q07-F | Independent history and high-water references cover all generation families | 008.02-N16,008.02-N19 | G | Independent source and scope completeness |
| AP-Q078 | V20-07 | Q07-F | Isolated restore no effectful egress or usable old credentials | 008.02-N10 | M | Actual isolation |
| AP-Q079 | V20-07 | Q07-F | Old allocator/worker closure and delayed original sends excluded | 008.02-R10,012.02-C03 | G | Separate proof of closure and delayed delivery |
| AP-Q080 | V20-07 | Q07-F | Reconstruct all liabilities/holds/keys and persist safe generations while stopped | 008.02-C05,008.02-R08 | G | All scopes and generation families |
| AP-Q081 | V20-07 | Q07-F | Independent review and explicit bounded owner rearm | 008.02-N13 | M | No implicit approval |
| AP-Q082 | V20-07 | Q07-F | Unknown rearm acknowledgement remains stopped | 008.02-R04,011.02-R02 | M | Verify authoritative disposition |
| AP-Q083 | V20-07 | R | Corrupt/incomplete snapshot quarantined; no effect replay | 008.02-R06,008.02-N16 | M | No missing-record inference |
| AP-Q084 | V20-07 | Acceptance | RPO/RTO/retention/cost/topology/schedule unapproved | — | D | Owner decision and actual restore drill |
| AP-Q085 | V21-01 | L · W | Separate replication/synthetic invariants/domain transfer | 009.01-N05 | M | No production extrapolation |
| AP-Q086 | V21-01 | L · W | Pin upstream revision and dependencies/license | — | D | Source and legal review pending |
| AP-Q087 | V21-01 | L · W | Preregister team/run, hypothesis, matched controls, versions and estimands | 009.01-P02,009.01-C03 | G | Exact protocol fields |
| AP-Q088 | V21-01 | L · W | Preserve denominators/negative evidence and uncertainty | 009.01-N03,009.01-R01,009.01-R04 | M | No exclusions erase failures |
| AP-Q089 | V21-01 | P · S · SM · D | Independent protocol review and owner authorization separate | — | D | No study execution approved |
| AP-Q090 | V21-01 | R | Invalid fixture/unauthorized access/cap/deviation stops | 009.02-R05,009.02-R03,009.02-R06 | G | Each stop trigger |
| AP-Q091 | V21-01 | Acceptance | Reconstruct protocol and distinguish adaptation | — | D | Independent research review |
| AP-Q092 | V21-02 | L · W | Quota/fairness intervention hypothesis, matched workload and total capacity | — | D | Preregister control/treatments and estimands |
| AP-Q093 | V21-02 | L · W | Exhaustion/completion/denial/usage/fairness/exposure measured | 009.01-P05,009.01-P02 | G | Exact pool-level metric denominators |
| AP-Q094 | V21-02 | R | Concurrent reservations and unknown usage retain exposure | 002.01-C01,002.02-R01 | M | Deterministic invariant separate from study |
| AP-Q095 | V21-02 | R | Hard sandbox cap; no real shared accounts | 009.02-C01,009.02-N04 | M | Actual isolation |
| AP-Q096 | V21-02 | Acceptance | No treatment effect asserted | — | D | Matched trial results and uncertainty pending |
| AP-Q097 | V21-03 | L · W | Rule growth hypothesis and matched treatment/control | — | D | Preregister review/retirement interventions |
| AP-Q098 | V21-03 | L · W | Hard safety constraints in every condition | 009.02-C01,005.01-N08 | M | No simulated omission outside fake state |
| AP-Q099 | V21-03 | L · W | Rule count/redundancy/conflict/cost/latency/false denial/violation | 009.01-P02 | G | Exact outcome definitions |
| AP-Q100 | V21-03 | R | Invalid proposals quarantined; mandatory rules retained | 005.01-N07,005.01-N10 | G | No automated mandatory retirement |
| AP-Q101 | V21-03 | Acceptance | Coverage retained and no claimed numerical effect | — | D | Study and independent review pending |
| AP-Q102 | V21-04 | L · W | Ownership/fencing/dependency intervention matched fake-provider controls | — | D | Protocol and estimands pending |
| AP-Q103 | V21-04 | L · W | Attempted vs actual duplicates/conflicts/completion/latency | 009.01-P02,009.02-N07 | G | Separate attempted and actual effects |
| AP-Q104 | V21-04 | R | Racing claims/stale worker/lost ack/crash after dispatch | 003.01-C01,003.01-N03,001.02-R01,008.01-R05 | M | Deterministic invariants |
| AP-Q105 | V21-04 | R | Unknown effect retains holds and no replay | 003.02-R01,002.02-R01 | M | Recovery only |
| AP-Q106 | V21-04 | Acceptance | No causal efficacy claim before study | — | D | Matched results pending |
| AP-Q107 | V21-05 | L · W | Free riding not established; under/over-volunteering hypothesis | — | D | No inferred prevalence |
| AP-Q108 | V21-05 | L · W | Matched recurring duties with eligible fallback and independent verifier | — | D | Protocol/effort metrics pending |
| AP-Q109 | V21-05 | L · W | Unowned duties and redundant volunteers explicit | 003.02-R03,003.02-N04 | G | Separate study endpoints |
| AP-Q110 | V21-05 | R | No eligible principal blocks; fallback fenced and reconciled | 003.02-R03,003.02-P01 | M | No duplicate effects |
| AP-Q111 | V21-05 | Acceptance | Required duties assigned or blocked | 003.02-C04 | M | Deterministic ownership oracle |
| AP-Q112 | V21-06 | L · W | Evidence-only/sealed/dissent treatments vs sequential public conclusions | — | D | Match facts/access/configuration and preregister |
| AP-Q113 | V21-06 | L · W | False consensus/abstention/correctness/coverage/time/dependence | 009.01-P05,009.01-C02 | G | Exact denominators and uncertainty |
| AP-Q114 | V21-06 | R | Missing provenance/material contradiction blocks qualification | 004.01-N24,004.02-N02 | M | No unsupported consensus |
| AP-Q115 | V21-06 | R | Material change invalidates recommendation guard; new round retains dissent | 004.02-C08,004.01-R03 | M | Prior claims retained |
| AP-Q116 | V21-06 | Acceptance | Identical source copies not independent corroboration | 004.01-N01 | M | Deterministic source grouping |
| AP-Q117 | V21-07 | L · W | Pin upstream commit/dependency/license/NOTICE/code/model/access | — | D | Exact provenance and license review |
| AP-Q118 | V21-07 | L · W | Record conditions/prompts/seeds/environment/schema and deviations | — | D | Reproduction packet |
| AP-Q119 | V21-07 | L · W | Offline fixtures first; external trials explicit budget/data/credential approval | — | D | No external trial authorization |
| AP-Q120 | V21-07 | L · W | Exact vs conceptual replication labeled | 009.01-N04,009.01-N05 | G | No silent substitution |
| AP-Q121 | V21-07 | R | ADR-009 exclusion applies even upstream dependency conflict | 009.02-N03 | M | Defer or conceptual reproduction |
| AP-Q122 | V21-07 | R | Unexpected access or invalid fixture halts | 009.02-R03,009.02-R05 | M | No installation or API invocation |
| AP-Q123 | V21-07 | Acceptance | Independent reproduction review and actual run pending | — | D | No reproduced findings |
| AP-Q124 | V21-08 | L · W | Hypotheses mapped to deterministic controls and GOV/AC | — | D | Research traceability review |
| AP-Q125 | V21-08 | L · W | Individual/combined matched interventions control latency/token/cost | 009.01-C03 | G | Exact factorial or staged design |
| AP-Q126 | V21-08 | L · W | Actual runner hard auth/isolation/caps in every arm; fake omissions only | 009.02-C01 | M | No production access |
| AP-Q127 | V21-08 | L · W | Verified outcomes and hard invariants, not vote/cost alone | 009.02-C02,009.01-C04 | M | No aggregate override |
| AP-Q128 | V21-08 | R | Hard failure blocks qualification; no automatic policy activation | 009.02-N01,005.01-N22 | M | Preserve evidence |
| AP-Q129 | V21-08 | Acceptance | Thresholds and interaction estimates owner-reviewed | — | D | No efficacy claim |
| AP-Q130 | V22-01 | Requirement-to-case matrix | All 12 GOV/AC pairs and 26 subcases trace to applicable requirements | — | D | Canonical map and parent acceptance conjunction; not a new runtime test |
| AP-Q131 | V22-01 | Evidence procedure | Versioned fixture/baseline/preconditions/procedure/oracle/observed evidence/reviewer | — | D | QSPEC-1 exact typed contracts and independent review pending |
| AP-Q132 | V22-01 | RQ-01 registers | Candidate applicability separate from semantic coverage and actual PASS | — | D | Adjudicate all gaps, nonlexical overlap and reverse traceability |
| AP-Q133 | V22-01 | RQ-02 registers | All applicable guard mutations and scope/command orderings require qualified bindings | — | D | 31 direct topology cells and exact key/command schemas open |
| AP-Q134 | V22-01 | Acceptance | Hard violation cannot be overridden; unrun case cannot PASS | 009.02-N01,009.02-N05 | M | Separate execution/result/review axes |
| AP-Q135 | V22-02 | Residual reconciliation | L/P/W/S/SM/D/R architecture consistency and ownership | — | D | Independent semantic review of canonical versions |
| AP-Q136 | V22-02 | Residual reconciliation | Guard coverage/lifecycle/time/provider/evidence/restore/dependencies | — | D | RQ-02/RQ-06–08 exact contracts pending |
| AP-Q137 | V22-02 | REV corrective dispositions | Corrective drafts not independent acceptance | — | D | Verify propagation and original findings against exact baseline |
| AP-Q138 | V22-02 | Residual reconciliation | Full historical PR #7 semantic equivalence not run | — | D | No equivalence assertion |
| AP-Q139 | V22-03 | Fixed-baseline source reconciliation | 193 paths and historical limited relative link audit not exhaustive GFM proof | — | D | Exact changed-blob revalidation and complete inbound/anchor graph |
| AP-Q140 | V22-03 | Q05 | Bounded lexical ADR-009 review not future dependency graph | — | D | Resolved manifests/imports/transitive and artifact audit pending |
| AP-Q141 | V22-03 | Residual qualification | Mermaid rendering and independent acceptance | — | D | Actual parser/render outputs and reviewer evidence |
| AP-Q142 | V22-04 | Threat matrix/Q07-E | Forged identity/delegation/scope/membership races | 010.01-N31,001.03-C27,001.03-C28 | G | Exact workload and role bindings |
| AP-Q143 | V22-04 | Q07-E | Direct provider/nested MCP/hook/proxy/subprocess bypass | 006.02-N01,006.02-N03,006.02-N07,006.02-N27 | G | Actual isolated network and provider oracle |
| AP-Q144 | V22-04 | Q07-E | Forbidden DB action/filter/cross-tenant and stale session | 010.01-N08,010.01-N27,010.02-C02 | G | Actual scoped role grant and cache evidence |
| AP-Q145 | V22-04 | Q07-E | Secret leakage and hidden retries | 007.02-N15,001.02-R05 | M | Synthetic canary and invocation oracle |
| AP-Q146 | V22-04 | Q07-E | Maintenance/recovery cannot grant/replay/rearm/invoke | 011.02-N06,007.01-N08,001.02-N02 | M | Separate privileged roles |
| AP-Q147 | V22-04 | Q07-E | Positive legitimate scoped commands and residual TCB risk | 010.01-P02 | G | Exact least privilege and threat review |
| AP-Q148 | V22-04 | Q07-F | Independent issuance/closure/history and scope completeness | 008.02-N19,008.02-N16,008.02-R10 | G | All generation families and independent failure domain |
| AP-Q149 | V22-04 | Q07-F | Stale credentials/manifest/overflow/unknown rearm block | 008.02-N10,008.02-N09,008.02-R04 | G | Separate faults and no invocation |
| AP-Q150 | V22-04 | Required evidence | Pinned identity/transport/DB/provider/runner contracts and adversarial review | — | D | No production probing or qualification established |
| AP-Q151 | V22-05 | Qualification contract | Deterministic/stochastic/recovery evaluation separate | 009.02-C02,009.01-P02 | G | Exact estimands and independent oracles |
| AP-Q152 | V22-05 | Qualification contract | Frozen versions/seed/control/eligibility/exclusions and all dispositions | 009.01-N03,009.01-R01,009.01-R04 | M | No post-hoc exclusion |
| AP-Q153 | V22-05 | Qualification contract | Hard violation FAIL regardless of score/missing observations | 009.02-N01,009.02-C02 | M | No judge override |
| AP-Q154 | V22-05 | Qualification contract | Native evaluators; DeepEval dependency excluded | 009.02-N03 | M | Future manifest and import evidence |
| AP-Q155 | V22-05 | Acceptance | Owner-approved thresholds/sample/recovery targets and independent representative evidence | — | D | No experiment/paid API approved |
| AP-Q156 | V22-06 | Gate table | G00 pending; G01–G06 closed; decision NOT READY | — | D | No implementation authorization |
| AP-Q157 | V22-06 | Gate table | Design/test-plan qualification distinct from actual runtime tests | — | D | No circular demand for unapproved runtime proof |
| AP-Q158 | V22-06 | Candidate first slice | Exact tasks/paths/dependencies/environment/budget/stop/rollback require decision | — | D | No code or provisioning |
| AP-Q159 | V22-06 | Audit history | Historical inventory and limited source review not current independent acceptance | — | D | Exact baseline and outstanding RQ dispositions |
| AP-Q160 | V22-07 | Decision options | Documentary acceptance/correction/defer distinct from P09 | — | D | G00–G03 dispositions and explicit G04 required |
| AP-Q161 | V22-07 | Required decision fields | Exact commit/ADRs/license/scope/paths/prohibited effects/environment/deps | — | D | Owner-approved packet |
| AP-Q162 | V22-07 | Required decision fields | Resource/cost/expiry/reviewer/cases/stop/rollback/accountable owner | — | D | No default limits |
| AP-Q163 | V22-07 | Required decision fields | Merge/next-action/silence not implementation authorization | 011.01-N07,011.01-N08 | M | No gate opening |
| AP-Q164 | V22-07 | Current evidence | Owner decision PENDING and license/architecture proposals unapproved | — | D | Explicit owner and independent acceptance |

Totals: 164 proposed rows across 26 sources; 71 M, 45 G, 48 D. Preserve 908 candidate fixtures. All canonical sources now have at least one proposed predicate or documentary obligation; exact atomic completeness, semantic alignment, oracle binding and independent acceptance remain open. Recovery mechanisms, actual operations, research results, upstream license/revision, thresholds, documentation rendering and owner gates remain unqualified. No execution, installation, deployment, spending or P09 authorization. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; G00 pending; G01–G06 closed; ADR-009 research only.


## RQ-01-C3.6-A1 — Permit binding-gap adjudication (bounded)

Reviewed the existing fixture perturbations and expected outcomes for AP-P001–AP-P018 in the preceding register (acceptance blob `c0563c45c150add9e0ba51f79a813970f467b978`). The table separates actual fixture wording from proposed missing test dimensions. Every row remains G: these are logical binding refinements, not exact typed fixtures, qualified oracles or independent acceptance. Use a valid scoped baseline and vary only the stated dimension; concurrency variants require both legal linearization orders. Negative cases require authoritative claim/intent ledger evidence and independent invocation observations, not response text alone. Preserve prior valid claims and holds; no implicit replay, release or cancellation. Exact reason precedence remains RQ-04, and topology-dependent keys remain RQ-02.

| Predicate | Existing fixture coverage | Missing discriminating variants | Proposed observation obligation |
|---|---|---|---|
| AP-P001 | Absent permit only | Unknown ID; wrong scoped lookup; absent ID | No usable claim or send; distinguish lookup evidence internally |
| AP-P002 | Spoofed identity only | Authenticated caller A with permit bound to B | No claim; preserve authenticated caller and permit identity evidence |
| AP-P003 | Generic wrong scope | Tenant-only mismatch; project-only mismatch | No claim or cross-scope disclosure |
| AP-P004 | Wrong attempt / no send | Task-only mismatch; task-attempt mismatch; gateway-attempt mismatch | No new claim or send; distinguish admission from dispatch |
| AP-P005 | GF-04 ordering pair | Descriptor version mismatch; applicable subtype revision change in both orders | Stale claim denied; earlier valid claim retained, not replayed |
| AP-P006 | Generic altered digest | Change canonical arguments alone, target fixed | No claim; independent canonical argument comparison |
| AP-P007 | Generic altered digest | Change canonical target alone, arguments fixed | No claim; independent canonical target comparison |
| AP-P008 | GF-03 ordering pair | Constitution-only revision change in both orders | Stale claim denied; retain earlier claim |
| AP-P009 | GF-03 ordering pair | Policy-only revision change in both orders | Stale claim denied; retain earlier claim |
| AP-P010 | GF-06 ordering pair | Required evidence ref missing; revision stale; freshness invalid independently | No new claim when required evidence invalid; preserve earlier claim |
| AP-P011 | GF-05 ordering pair | Required approval scope mismatch; revision mismatch independently | No new claim; preserve earlier claim |
| AP-P012 | GF-07 ordering pair | Required recommendation missing; stale revision; not-required control | Deny invalid required ref; not-required alone does not deny |
| AP-P013 | Missing fence and invalidation order | Missing fence; stale fence; both invalidation orders | No stale claim; earlier claim not cancelled |
| AP-P014 | Missing reservation and release order | Wrong scoped reservation; incompatible terminal state; both release orders | No invalid claim or premature release |
| AP-P015 | GF-11 ordering pair | Applicable key omitted; extra/incompatible key; wrong hold owner | Reject mismatched authoritative set or ownership; retain prior claim |
| AP-P016 | Stop ordering only | Old authority epoch after authorized rearm; current epoch control | Old epoch denied; current epoch still requires every guard |
| AP-P017 | Expired permit and L below start | Invalid issued_at representation; expired validity; L below start separately | Invalid input or validity denies; no invented not_before semantics |
| AP-P018 | Concurrent consumers and duplicate result | Single-use race; resource/usage limit breach separately | At most one fresh claim; duplicate no authority; no limit bypass |

18 of 526 G rows received bounded fixture-text adjudication; 508 have not received this additional pass. Zero G rows closed, zero new fixture IDs, no M/D reclassification. All 908 existing fixtures retained; 99 D obligations and 31 topology cells remain open. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-A2 — Transaction, recovery and security binding-gap adjudication

Pinned pre-append acceptance blob `9f0b1f714d0c0728740997525ad7df7c0c40f977`. Reviewed the referenced existing fixture perturbations and outcomes for the remaining 21 AP-P and 50 AP-S G rows. Existing fixture wording is evidence of candidate scope only. Missing dimensions come from the existing predicate register; the observation contracts below are proposed, not executed or independently accepted. Exact schemas, reason precedence, protocol, topology and oracle mechanisms remain open. No new fixture IDs. Use isolated synthetic controls only if subsequently authorized; no actual probes or invocation in this documentary phase.

| Predicate | Existing fixture perturbations (ID and text) | Missing discriminating variants / binding | Proposed observation obligation |
|---|---|---|---|
| AP-P023 | 001.02-R08: ESCALATED permit receives authorized new evidence that remains nonterminal | Independently remove grant and new evidence | Keep original intent/hold; only authorized nonterminal evidence may reopen uncertainty. |
| AP-P025 | 001.02-N06: Attempt to transition settled permit back to claimed; 001.02-N10: ESCALATED permit attempts transition to ISSUED or DISPATCH_CLAIMED | Enumerate forbidden source/target pairs; no invocation | Reject forbidden transitions with unchanged permit state and zero new invocation. |
| AP-P026 | 001.03-C01: GF-01 applicable invalidation commits first; 001.03-C02: GF-01 applicable claim commits first | Caller supplied set cannot replace authoritative derivation | Compare server-derived authoritative set to persisted claim set; caller cannot select guards. |
| AP-P027 | 001.03-C01: GF-01 applicable invalidation commits first; 001.03-C02: GF-01 applicable claim commits first | Separate three variants at claim | Each missing/extra/changed dependency denies fresh claim; prior intent retained. |
| AP-P028 | 001.03-C01: GF-01 applicable invalidation commits first; 001.03-C02: GF-01 applicable claim commits first | Snapshot/no-op write negative control in isolated harness only | Observe actual conditional writes and conflict behavior, not snapshot reads or no-op acknowledgements. |
| AP-P029 | 001.03-C01: GF-01 applicable invalidation commits first; 001.03-C02: GF-01 applicable claim commits first | Compatible touch must not invalidate unrelated eligibility | Compatible write changes sequence without changing eligibility; relevant mutation invalidates. |
| AP-P031 | 002.01-N01: Parent insufficient though child has spare capacity; 002.01-N02: Child insufficient though parent has spare capacity | Inject failure before each required write; no partial commit | Read authoritative before/after mutation set at each failure boundary; no partial durable admission. |
| AP-P032 | 001.02-C01: Two concurrent consumers of same permit | Inject failure before each write; no usable claim | No partial claim/intent or send on failed transaction; unknown acknowledgement stays uncertain. |
| AP-P033 | 001.03-C01: GF-01 applicable invalidation commits first; 001.03-C02: GF-01 applicable claim commits first | Atomic mutation and all applicable guards; no partial invalidation | Revision, affected guards and audit commit together or not at all; verify both orders. |
| AP-P036 | 001.03-C31: parent reassignment ordered before affected claim at applicable shared boundary; 001.03-C32: Affected claim ordered before parent reassignment; enforce mutation prerequisites | Actual affected scope closure; incomplete means contain | Compare old/new key closure; block when incomplete; retain prior effects. |
| AP-P037 | 005.02-C01: Two projects compete on same approved shared canonical conflict key; 005.02-C02: Multi-key requests with reversed input order | Compare permutation ordering and incompatible duplicate digest | Same canonical set yields same order; incompatible digest not accepted as duplicate. |
| AP-P038 | 001.01-N16: Required dependency validity intervals have empty intersection; 001.01-N17: Required approval validity bound missing from effective interval | Individual lease/deadline/approval/evidence/recommendation/credential/capability/window bounds | Every required bound independently constrains intersection; missing bound or empty intersection denies. |
| AP-P039 | 001.01-P01: Valid permit, current dependencies; L≥start and U+B_commit<expiry; 001.01-N07: L below start | Explicit L=start positive with all other predicates valid | At lower-bound equality with all other conditions valid, eligible; just below denies. |
| AP-P048 | 007.02-N18: Unqualified read finds no operation after unknown commit | Verify actual fixture input before binding; no invocation or release | Unqualified absence leaves UNKNOWN_ACK and exposure; no send or release. |
| AP-P053 | 008.02-C04: Unused allocated range exceeds observed maximum; 008.02-N11: Only asynchronous observed-counter copy available | Separate unresolved issuance from observed unused range | Independent issuance bounds cover entire allocated ranges including unresolved issuance; otherwise stopped. |
| AP-P056 | 008.02-N01: Independent high-water evidence missing; 008.02-N02: Independent evidence contradictory; 008.02-N12: Restored database self-attests high-water; 008.02-N14: Independent issuance authority unavailable | Separate authentication/integrity and independence of evidence | Reject unauthenticated, corrupted, dependent or contradictory proof separately; remain stopped. |
| AP-P061 | 008.02-R07: Narrow unaffected scope proposed for recovery | Separate scope isolation and explicit approval negative cases | No narrow recovery without both proven separation and explicit approval. |
| AP-P062 | 007.01-P02: Terminal no-effect and no possible delayed send proven; 002.02-C01: Release commits before competing claim | Distinguish definitely absent claim from terminal provider no-effect | Proven local absence and no possible send distinct from remote terminal no-effect; no release otherwise. |
| AP-P065 | 007.01-P02: Terminal no-effect and no possible delayed send proven; 007.01-C01: Duplicate terminal evidence delivered concurrently | Explicit component-level query and send accounting | Reconcile query/send usage per component once, retain unknown exposure. |
| AP-P070 | 007.01-N05: Expired provider key; 007.01-N10: Provider outcome matches account and digest but terminality or provenance unqualified | Individual missing/mismatch bindings; expired key not no-effect | Missing or mismatched required provider evidence leaves UNKNOWN; expired key never proves no effect. |
| AP-P074 | 007.01-R06: New evidence after escalation; 007.01-N08: Recovery principal attempts business invocation | Separate no new evidence and no grant; no business invocation | Recovery requires both new evidence and separate authorization; no business invocation. |
| AP-S001 | 010.01-P01: Authenticated workload and actor with current scoped grant; 010.01-N31: Valid service credential accompanies unverified original actor | Independently reject unauthenticated ingress, coordinator, gateway and recovery commands | Observe verified actor and workload at each boundary; service identity cannot substitute actor. |
| AP-S004 | 010.01-N07: Agent attempts direct database access; 006.02-N02: Prohibited direct database mutation attempt | Separate credential disclosure from connection and write denial | Separate canary disclosure, connection and mutation observations; no unauthorized effect. |
| AP-S006 | 010.01-N35: API workload requests raw synthetic provider credential; 006.02-N17: Synthetic untrusted workload requests unapproved alternate network destination | Explicit per-workload allowed/denied destination matrix | Compare synthetic egress attempts with proposed per-workload allowlist; exact topology pending. |
| AP-S007 | 010.01-P02: Approved coordinator command with exact mutation set; 010.01-N27: Gateway attempts direct authoritative database write; 010.01-N28: Runtime role attempts validator or index change | Enumerate exact collection/action grants; no broad role | Observe allowed exact mutation and denied action/collection variants; role grants unqualified. |
| AP-S011 | 010.01-N07: Agent attempts direct database access | Distinct public, agent and gateway source identities | Verify separate source identities cannot reach prohibited DB ingress in future isolated test. |
| AP-S012 | 006.02-N26: Approved synthetic provider hostname resolves to unapproved destination after initial validation; 006.02-N17: Synthetic untrusted workload requests unapproved alternate network destination | Separate address classes and re-resolution at send | Validate destination at send; denied egress retains committed intent for reconciliation. |
| AP-S014 | 006.02-N04: Unqualified subprocess transport; 006.02-N28: Untrusted synthetic workload attempts access to fake platform management or metadata endpoint | Separate isolated synthetic endpoint classes | Observe zero access to synthetic prohibited endpoints; unqualified transport disabled. |
| AP-S016 | 011.02-R04: Credential revocation fails to establish old-worker isolation; 011.02-R08: Credential rotation fails during stopped recovery | Separate isolation, guard write, revocation proof and held exposure | Isolation, fence and revocation each require evidence; unresolved exposure retained. |
| AP-S017 | 011.02-R04: Credential revocation fails to establish old-worker isolation | No client-denial fixture proves compromised coordinator or gateway containment | Record TCB compromise as residual, not a proven containment claim; no live compromise probe. |
| AP-S018 | 010.01-P01: Authenticated workload and actor with current scoped grant; 010.01-N01: Spoofed identity; 010.01-N06: Cross-project scope without grant | Independently mutate identity, role, tenant, project and grant references | Each identity/scope/grant substitution denied; matching authorized control only. |
| AP-S023 | 010.01-C02: Claim commits before credential/principal revocation; 010.01-R02: Credential rotation invalidates session | Explicit revocation-before-claim variant and actual shared guard | Revocation-first denies; claim-first reconciles original; actual shared guard evidence required. |
| AP-S024 | 001.01-N10: Delegated scope exceeds parent scope; 010.01-N38: Maintenance workload attempts routine runtime claim | Per-link chain validity and independently wrong command | Each invalid delegation link or wrong command denies expanded authority. |
| AP-S025 | 010.01-N26: Cross-scope entity reference in permit or intent; 001.02-N03: Wrong attempt identity; 001.01-N04: Digest altered | Individually substitute each identity or request field | Each changed field independently rejects claim or send at applicable boundary. |
| AP-S026 | 010.01-N05: Forwarded actor header without verified actor authority; 010.01-N06: Cross-project scope without grant | Separate self-asserted role and tenant from actor header | Unverified headers cannot determine actor, role or scope; no disclosure/mutation. |
| AP-S029 | 010.01-N11: Raw synthetic secret requested in model context; 010.01-R02: Credential rotation invalidates session | Separate forwarding and lifetime/reuse criteria; protocol pending | No forwarding of raw identity secrets into model context; stale/reused authority rejected under qualified protocol. |
| AP-S031 | 006.02-N01: Synthetic agent direct provider access attempt; 006.02-N02: Prohibited direct database mutation attempt; 006.02-N06: Agent requests synthetic secret canary | Positive scoped intent/read and independent permit-issuance denial | Scoped read/intent allowed only with grant; direct permit issuance/effects denied. |
| AP-S033 | 010.01-N10: Coordinator attempts independent authority grant; 010.01-N08: Caller supplies arbitrary update/filter | Separate coordinator effect denial | No invented grant or direct provider invocation; observe ledger and fake provider independently. |
| AP-S039 | 010.01-N32: Credential issued for another workload or environment presented for otherwise authorized command | Exact protocol, version, certificate and lifetime qualification pending | Protocol version/certificate/lifetime bindings remain unqualified; wrong identity denied. |
| AP-S040 | 010.01-P01: Authenticated workload and actor with current scoped grant; 010.01-N31: Valid service credential accompanies unverified original actor | Explicit chain verification and no lower override | Validate full authority chain; lower authority cannot override higher restrictions. |
| AP-S041 | 001.03-C05: GF-03 applicable invalidation commits first; 001.03-C06: GF-03 applicable claim commits first | Distinct snapshot revisions and mutation subtypes | Constitution and policy mutations each deny affected stale claim; earlier intent retained. |
| AP-S043 | 001.01-N04: Digest altered; 004.02-C07: Claim commits before context invalidation | Separate three digest dependencies and required freshness | Each digest dependency/freshness independently checked; invalid required context denies. |
| AP-S044 | 001.01-N13: Required resource reservation absent; 001.01-N14: Required task fence absent; 011.01-N01: Required approval missing | Each mandatory predicate isolated; positive intersection | Missing or invalid individual obligation blocks; positive case requires intersection. |
| AP-S045 | 001.01-N18: Eligible authorization decision presented to gateway without issued permit | Explicit typed dispositions; none grants claim | Typed decision outcomes never substitute for issued permit; no gateway send. |
| AP-S049 | 004.02-C07: Claim commits before context invalidation; 001.03-C05: GF-03 applicable invalidation commits first; 003.01-C04: Fence invalidation commits before old dispatch claim | Actual applicable shared writes and opposite order | Observe actual shared guard writes and both legal orders for each applicable dependency. |
| AP-S051 | 010.01-N13: Unknown capability namespace; 010.01-N17: Unknown schema version | Separate namespace, descriptor version and schema version | Unknown namespace, descriptor or schema version separately rejects. |
| AP-S052 | 010.01-N14: Unknown typed input field; 006.02-N09: Unapproved schema drift | Malformed output and input separately; no outcome inferred | Malformed input denies admission; malformed output cannot establish verified outcome. |
| AP-S054 | 006.02-N13: Read-only discovery requests effect; 010.01-N20: Read grant used for write | Separate read-only vs effectful classification from action grant | Read-only descriptor/grant cannot authorize effect; observe no mutation. |
| AP-S055 | 010.01-N06: Cross-project scope without grant; 010.01-N39: Shared-scope member lacks required action grant | Wrong role with valid scope, wrong principal with valid role | Correct role cannot substitute principal grant or vice versa; deny invalid action. |
| AP-S056 | 002.03-N01: Estimate only; 011.01-N23: Current approval exists but requested resource ceiling exceeds approved limit | Per-dimension bound and unit qualification | Each typed resource bound and unit checked; estimate alone insufficient. |
| AP-S058 | 006.02-R02: Hidden effectful retry after uncertain response; 006.02-R04: Recovery credential isolation unqualified | Missing required timeout/recovery semantics independently | Missing qualified timeout/recovery contract disables affected capability; no hidden retry. |
| AP-S061 | 010.01-C04: Capability revocation commits before claim; 010.01-C05: Claim commits before capability revocation | Retirement distinct from grant revocation; retain historical references | Retirement and revocation each serialize; historical intent retained. |
| AP-S064 | 001.01-N04: Digest altered; 010.01-N16: Disallowed canonical target | Independently tamper argument and target | Separate argument and target tampering; no unauthorized claim or send. |
| AP-S065 | 001.01-N01: Permit absent; 001.01-N13: Required resource reservation absent; 001.01-N14: Required task fence absent; 011.02-N04: Old epoch permit after rearm | Inherit AP-P predicates; separate all fields | Independently invalidate each required AP-P binding; no fresh claim. |
| AP-S066 | 001.03-C09: GF-05 applicable invalidation commits first; 001.03-C11: GF-06 applicable invalidation commits first; 001.03-C21: GF-11 applicable invalidation commits first | Actual same-transaction writes and both orderings | Actual approval/evidence/exclusion guard writes in same claim transaction; both orders. |
| AP-S068 | 006.02-N29: Gateway credential namespace or secret reference version differs from bound approved capability | Separate namespace and version perturbations | Namespace-only and version-only mismatch deny; no credential substitution. |
| AP-S070 | 006.02-N06: Agent requests synthetic secret canary; 010.01-N11: Raw synthetic secret requested in model context; 010.01-N35: API workload requests raw synthetic provider credential | Independently inspect each channel; redact before export | Check each synthetic canary channel separately; no raw secret export. |
| AP-S071 | 006.02-C03: Credential rotation invalidates eligibility before claim; 006.02-C04: Claim commits before rotation invalidation | Bind relevant capability and execution-environment keys separately | Applicable capability/environment guard rotation serialized; prior intent retained. |
| AP-S072 | 006.02-N26: Approved synthetic provider hostname resolves to unapproved destination after initial validation; 006.02-N29: Gateway credential namespace or secret reference version differs from bound approved capability | Actual destination and credential grant bound; no caller substitution | At send verify destination and credential scope independently; no unauthorized egress. |
| AP-S075 | 006.02-N12: Caller supplies credentials; 006.02-N17: Synthetic untrusted workload requests unapproved alternate network destination; 006.02-N04: Unqualified subprocess transport | Separate arbitrary URL and shell escape negative tests | Separate supplied credential, arbitrary destination and subprocess escape; no alternate invocation. |
| AP-S078 | 011.01-N16: Wrong role submits approval; 011.01-N04: Wrong target scope; 011.01-N11: Unauthenticated human escalation response | Separate wrong human, unauthenticated, unauthorized role and project | Reject each unauthenticated/unauthorized/wrong-scope human approval. |
| AP-S080 | 011.01-N04: Wrong target scope | Independent capability-version and target mismatch | Wrong capability version and target each independently reject approval applicability. |
| AP-S081 | 011.01-N02: Stale approval | Explicit changed policy version with otherwise current approval | Current approval with stale policy binding cannot authorize affected claim. |
| AP-S083 | 011.01-C03: Duplicate approval submission with same operation identity | Missing reason where required; absent/conflicting decision identity | Required reason and stable decision identity independently checked; duplicate no dispatch. |
| AP-S084 | 011.01-R02: Approval expires during interruption; 011.01-N17: Approval request expired or digest changed while displayed | Exact start/expiry and current revision under authority time | Qualified interval start and expiry independently checked; stale UI cannot authorize. |
| AP-S090 | 011.01-C01: Approval revocation commits before claim; 011.01-C02: Claim commits before required approval revocation; 011.01-R02: Approval expires during interruption | Separate changed scope and expiry; real guard ordering | Revocation, scope change and expiry independently invalidate; prior intent reconciled. |
| AP-S093 | 011.02-C01: Stop commits before affected claim; 011.02-C02: Claim commits before stop | Explicit per-write failure and monotonic increment | Observe atomic stop/epoch/audit and both claim orders; no partial stop claim. |
| AP-S096 | 011.02-C05: Ancestor stop commits before child claim | Exact shared and global topology pending | Ancestor/shared guard set complete; unknown topology remains unqualified. |
| AP-S097 | 011.02-R04: Credential revocation fails to establish old-worker isolation; 006.02-N01: Synthetic agent direct provider access attempt | Independent downstream revocation and isolation proof | Require downstream revocation and isolation proof; failed proof blocks replacement. |
| AP-S103 | 011.02-N03: Restore proof incomplete; 008.02-N07: Post-snapshot history incomplete | Complete history and exposure proof, not known-record subset | Independent full outstanding intent/hold closure required before rearm; known subset insufficient. |
| AP-S104 | 011.02-R07: Alert-triggered stop acknowledgement unknown; 007.01-R05: Recovery query cap exhausted; 007.01-R07: Recovery elapsed-time bound exhausted before query count limit | Separate notification bound from recovery query/time caps | Separate notification acknowledgement, recovery query count and elapsed time; exhausted bounds escalate with holds. |

Cumulative additional adjudication: 89/526 G rows (18 A1 + 71 A2), 437 awaiting additional pass. All 526 G remain open; 628 M and 99 D retained; 908 existing candidate fixture IDs preserved. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; independent acceptance pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-A3 — Resource, ownership, evidence and arbitration binding-gap adjudication

Pinned pre-append acceptance blob `68ac10b3d97357fd90b8912fb14862fafb9f7524`. Reviewed the referenced fixture perturbations and expected outcomes for 71 AP-R and 74 AP-E G rows. Existing fixture wording is not proof of complete predicate coverage. Missing dimensions are retained from the predicate register; proposed observation obligations specify the intended discrimination without inventing exact schemas, numeric limits, reason precedence, provider contracts or independent oracle mechanisms. All rows remain G. Any future authorized execution must use isolated synthetic controls and distinguish authoritative state, invocation evidence, and review status. No execution here.

| Predicate | Existing fixture perturbations (ID and text) | Missing discriminating variants / binding | Proposed observation obligation |
|---|---|---|---|
| AP-R001 | 002.01-P01: Every pool has sufficient capacity, typed units match; 002.01-C04: Synthetic four applicable pools; last pool rejects reservation | Independently omit or exhaust each pool; exact topology pending | All applicable pools reserve together; any omission or exhaustion blocks; ledger before/after. |
| AP-R003 | 002.01-N03: Resource units mismatch; 002.01-C02: Window rollover while old exposure unresolved | Separate unit mismatch from wrong window | Wrong unit or window cannot allocate against incompatible capacity; unresolved old liability carried. |
| AP-R005 | 002.01-C01: Synthetic shared cap 10 units, two requests of 6, zero used/reserved | Deliberate isolated read/write skew control; actual conditional writes | Concurrent competing requests cannot exceed cap; require durable conditional write evidence. |
| AP-R009 | 002.01-N03: Resource units mismatch; 002.01-N06: Shared budget key incorrectly partitioned by requesting project | Separate malformed or mismatched fields | Malformed or mismatched key field rejects attribution; no quota partition bypass. |
| AP-R010 | 002.01-C02: Window rollover while old exposure unresolved; 002.01-C05: Synthetic decimal used 0.10 reserved 0.20 requested 0.70 against limit 1.00 in same currency/window | Missing, inverted or incompatible intervals and limits | Invalid interval/limit rejects admission; exact compatible decimal equality remains eligible. |
| AP-R011 | 002.01-P01: Every pool has sufficient capacity, typed units match; 002.01-R02: Counter mismatch after restart | Independently bind counters, expected revision and policy | Each authoritative counter, revision and policy checked; divergence freezes affected allocation. |
| AP-R016 | 002.01-R02: Counter mismatch after restart | Separate freeze, authorization and reconstruction completeness | Freeze first; reconstruct only with authorized complete event history; no inferred capacity. |
| AP-R017 | 002.01-C06: Two eligible projects share provider account and endpoint quota while each local headroom is sufficient; 002.01-N06: Shared budget key incorrectly partitioned by requesting project | Separate provider, endpoint, account and window key changes | Shared canonical quota key independent of requesting project; each provider dimension verified. |
| AP-R018 | 002.03-N05: Provider throttling indicates lower eligible capacity; 002.01-C06: Two eligible projects share provider account and endpoint quota while each local headroom is sufficient | Independently exhaust upstream and local capacity | Both provider and local limits enforced independently; throttle cannot enlarge eligibility. |
| AP-R020 | 002.03-N08: Tool loop or retry attempts additional generation under consumed invocation reservation | Separate ordinary retry from qualified provider exception | Additional attempt requires fresh quota unless independently qualified exception; no duplicate effect. |
| AP-R021 | 008.01-R12: Provider 429 with unknown eligible reset | No invented reset; bind actual provider reset evidence | Unknown reset produces no invented retry timestamp; retain unresolved usage. |
| AP-R022 | 006.02-C03: Credential rotation invalidates eligibility before claim | Explicit rotation with same account quota exhaustion | Rotation cannot reset same-account consumption; verify unchanged quota identity. |
| AP-R023 | 002.02-R01: Partial verified usage with unknown remainder; 007.01-R02: Durable claim with unconfirmed send | Request-unit usage distinct from token/cost liability | Record request count and unresolved monetary/token liability separately; no erased exposure. |
| AP-R026 | 002.03-N08: Tool loop or retry attempts additional generation under consumed invocation reservation | Separate loop iteration and retry cases | Loop and retry each require independent bounded admission before generation. |
| AP-R029 | 002.02-C03: Duplicate matching settlement; 002.02-C05: Duplicate partial usage component arrives before terminal settlement | Provider request correlation independently tested | Matching request/component counts once; incorrect correlation cannot settle liability. |
| AP-R032 | 002.01-N02: Child insufficient though parent has spare capacity; 002.03-N08: Tool loop or retry attempts additional generation under consumed invocation reservation | Explicit subsequent generation at exhausted bound | Exhausted bound prevents additional generation; verify no provider call. |
| AP-R034 | 002.03-C03: Concurrent synthetic workers contend for final available compute slot; 002.03-N09: Hard memory ceiling required but OS/container enforcement unavailable | CPU-specific hard enforcement and units | CPU-specific hard ceiling and measurement required; slot allocation alone insufficient. |
| AP-R035 | 002.03-C03: Concurrent synthetic workers contend for final available compute slot; 002.03-N09: Hard memory ceiling required but OS/container enforcement unavailable | GPU-specific hard enforcement and units | GPU-specific hard ceiling and measurement required; memory or slot result not GPU proof. |
| AP-R037 | 002.03-N10: Expired compute slot lease presented to authorize new task | Worker deadline distinct from slot lease | Worker deadline independently blocks further execution; expiry alone not safe reuse. |
| AP-R040 | 002.01-N05: Duplicate logical operation with mismatched digest; 002.02-N02: Wrong operation identity | Separate each key component and scope mismatch | Wrong tuple component cannot reserve or settle; incompatible digest rejected. |
| AP-R043 | 002.02-P02: Terminal verified usage and safe disposition; 002.02-N09: Partial usage observation attempts terminal CONSUMED or RELEASED disposition without terminal evidence | Enumerate legal/illegal state transitions; clarify UNCERTAIN representation | Only authorized transitions with terminal proof release remainder; unresolved liability retained. |
| AP-R044 | 002.01-C04: Synthetic four applicable pools; last pool rejects reservation | Inject failure at each write including mandatory audit | Failure at any mandatory write including audit cannot leave partial durable reservation. |
| AP-R048 | 002.02-C05: Duplicate partial usage component arrives before terminal settlement; 002.02-R01: Partial verified usage with unknown remainder | Stable component IDs and conflicting duplicate amounts | Identical component counted once; conflicting duplicate quarantined, not silently overwritten. |
| AP-R056 | 005.01-P03: Eligible queued tasks share authorized priority class and age | Different classes and ages separately ordered | Order eligible tasks by approved class, age, stable ID; no priority bypass of admission. |
| AP-R057 | 005.01-C07: Sustained high-priority synthetic queue and older eligible lower-priority work | Exact aging bound and fairness policy unapproved | Measure bounded aging/fairness against approved policy only; no invented thresholds. |
| AP-R060 | 002.01-N04: Unauthorized emergency reserve borrowing; 008.01-R14: Structured output repair budget exhausted | Exact recovery eligibility and reserve bound | Overload preserves emergency reserve; no unauthorized borrowing or retry. |
| AP-R061 | 002.01-N01: Parent insufficient though child has spare capacity; 002.01-N02: Child insufficient though parent has spare capacity | Exact reason and disposition binding pending | No reservation on insufficient capacity; exact DEFER/reason contract pending. |
| AP-R062 | 008.01-R12: Provider 429 with unknown eligible reset | Unknown reset must omit retry time | Only qualified reset evidence permits earliest retry estimate; unknown stays unspecified. |
| AP-R064 | 002.01-R02: Counter mismatch after restart; 008.01-R14: Structured output repair budget exhausted | No automatic resume or cap increase; explicit cap mutation denial | Reconcile then fresh normal admission; no automatic cap increase or resume. |
| AP-R065 | 002.01-R02: Counter mismatch after restart | Separate approval and before/after evidence | Freeze affected effects; authorized correction preserves before/after history. |
| AP-R068 | 003.01-N01: Wrong tenant/project/task scope; 003.01-N02: Stale fence presented for mutation; 003.01-N08: Wrong principal attempts renewal | Independent field mismatch and missing field cases | Each mismatched or absent mandatory ownership field blocks affected claim. |
| AP-R069 | 003.01-N12: Required predecessor output missing; 003.01-N13: Predecessor failed and no authorized fallback | Explicit claim against blocked task | Blocked dependency prevents claim; verified compatible completion required. |
| AP-R071 | 003.01-C01: Two eligible workers claim same task/version concurrently | Unauthorized direct mutation and index qualification | Scheduler proposal cannot mutate lease; authoritative owner conditional command only. |
| AP-R073 | 003.01-N09: Illegal task transition READY directly to VERIFIED; 003.01-N12: Required predecessor output missing | Exact transition prerequisites pending | PROPOSED reaches READY only with qualified eligibility; illegal transitions rejected. |
| AP-R074 | 003.01-N12: Required predecessor output missing; 003.01-N13: Predecessor failed and no authorized fallback; 003.01-N18: Required predecessor terminal state exists but output type or scope incompatible | Explicit unblock positive and invalid unblock | Block on unmet dependency; unblock only after verified compatible evidence. |
| AP-R075 | 003.01-P01: Eligible task at expected version, absent safe lease; 003.01-N09: Illegal task transition READY directly to VERIFIED | Separate ownership and execution state; no direct VERIFIED | Claim commits ownership before RUNNING; direct terminal transition rejected. |
| AP-R076 | 003.01-R07: UNCERTAIN task has authoritative evidence of verified completion or known failure; 003.02-N11: Terminal task result overwritten without authorized correction event | Known failure vs verified success separately | Known failure and verified success require distinct evidence; unknown not terminal. |
| AP-R080 | 003.02-N11: Terminal task result overwritten without authorized correction event | Positive authorized correction with immutable history | Authorized correction appends history; direct terminal overwrite rejected. |
| AP-R082 | 003.01-N01: Wrong tenant/project/task scope | Separate all scope tuple components | Any wrong tenant/project/task component denies mutation. |
| AP-R084 | 003.01-P01: Eligible task at expected version, absent safe lease; 003.01-N05: Clock uncertainty does not prove expiry | Separate state, active lease, expiry and prior effect safety | Active lease or uncertain expiry blocks reassignment; prior-effect safety independent. |
| AP-R085 | 003.01-C01: Two eligible workers claim same task/version concurrently | Each required write and monotonic generation | Owner/fence/expiry/audit commit together; failure cannot grant partial lease. |
| AP-R089 | 003.01-N04: Unqualified clock during renewal; 003.01-N06: Renewal exceeds maximum extension or task deadline | TTL and heartbeat interval exact bounds pending | Unqualified clock or exceeded bound denies renewal; exact TTL/heartbeat pending. |
| AP-R091 | 003.01-N02: Stale fence presented for mutation; 003.01-C03: Qualified reassignment commits before old renewal | Explicit stale generation renewal | Stale generation cannot renew even if other fields valid. |
| AP-R092 | 003.01-N06: Renewal exceeds maximum extension or task deadline | Separate each limit | Each maximum extension and deadline limit independently denies excess renewal. |
| AP-R097 | 003.01-C01: Two eligible workers claim same task/version concurrently; 008.02-C05: New generation equals independent bound | Explicit generation increment/overflow and scoped uniqueness | Generation strictly advances within scope; overflow handled without wraparound authority. |
| AP-R098 | 003.01-N01: Wrong tenant/project/task scope; 003.01-N02: Stale fence presented for mutation | Independently wrong owner with valid scope/fence | Wrong owner independently denies mutation despite matching scope and fence. |
| AP-R102 | 012.02-N02: Wrong provider account namespace; 012.02-N03: Same key with mismatched business digest | Exact local tenant/project/capability/operation tuple distinct from provider namespace | Local operation key and provider key separately qualified; mismatch cannot return compatible result. |
| AP-R105 | 012.02-N10: New local operation ID proposed as new business effect for unresolved intent; 012.02-N12: New fence or attempt proposed to bypass unresolved business effect | Independently mutate each identity | Changing operation/attempt/generation cannot manufacture new business-effect authority. |
| AP-R106 | 012.02-N02: Wrong provider account namespace; 012.02-N03: Same key with mismatched business digest; 012.02-N08: Agent supplies arbitrary provider idempotency key | Approved canonical derivation and version binding | Only approved provider-key derivation with matching account/target/capability/digest. |
| AP-R111 | 003.01-N10: Dependency graph contains cycle; 003.01-N11: Unauthorized cross-scope dependency edge | Version and graph digest independent | Reject stale or mismatched graph version/digest, cycles and unauthorized edges. |
| AP-R114 | 003.01-N12: Required predecessor output missing; 003.01-N18: Required predecessor terminal state exists but output type or scope incompatible | Separate terminal state, type, scope and verification | Terminal state alone insufficient; required output type/scope/verification must match. |
| AP-R115 | 003.01-N13: Predecessor failed and no authorized fallback | Positive separately authorized fallback | Failed predecessor blocks unless separately authorized fallback meets prerequisites. |
| AP-R119 | 003.02-N07: Mandatory obligation closure requested without verifier evidence; 003.02-N09: Acknowledgement references stale assignment version | Independently missing or mismatched required fields | Missing required obligation field blocks dependent transition or closure. |
| AP-R122 | 003.02-C04: Two scheduler assignments race same obligation version; 003.02-N09: Acknowledgement references stale assignment version; 003.02-R13: Assignment acknowledgement deadline passes without verified acceptance | Enumerate transitions and version conditions | Conditional versioned assignment/ack/completion/escalation; stale or illegal transition rejected. |
| AP-R124 | 003.02-N09: Acknowledgement references stale assignment version; 003.02-R13: Assignment acknowledgement deadline passes without verified acceptance | Separate acknowledgement and current ownership evidence | Acknowledgement does not prove current lease/fence; verify both independently. |
| AP-R125 | 003.02-N07: Mandatory obligation closure requested without verifier evidence; 003.02-R15: Missed obligation deadline or escalation acknowledgement bound exhausted | Field-level missing evidence and deadline | Missing expected result, deadline or evidence cannot establish verified completion. |
| AP-R126 | 010.01-N31: Valid service credential accompanies unverified original actor; 001.02-N03: Wrong attempt identity | Bind obligation/action/verifier correlation | Correlate authenticated actor, attempt, obligation and verifier; no inferred attribution. |
| AP-R128 | 003.02-N06: Missing heartbeat alone treated as task failure; 003.02-R12: Heartbeat stale | Explicit no automatic misconduct/punitive disposition | Stale heartbeat shows unknown; no automatic failure, reassignment or misconduct finding. |
| AP-R129 | 003.02-N13: Preferred candidate lacks required capability, capacity or authorization | Isolate capability deficiency | Capability-deficient candidate excluded despite valid grant/capacity. |
| AP-R130 | 003.02-N13: Preferred candidate lacks required capability, capacity or authorization | Isolate authorization deficiency | Unauthorized candidate excluded despite capability/capacity. |
| AP-R131 | 003.02-N13: Preferred candidate lacks required capability, capacity or authorization | Isolate capacity deficiency | Capacity-deficient candidate excluded despite capability/grant. |
| AP-R134 | 003.02-C04: Two scheduler assignments race same obligation version; 003.02-R13: Assignment acknowledgement deadline passes without verified acceptance | Atomic writes and exact deadline boundary | Assignment version and acknowledgement deadline commit atomically; stale ack rejected. |
| AP-R137 | 003.02-P03: Repeated recurring slots with stable eligible membership and completed prior slot | Independent stale schedule/epoch and slot mutation | Versioned schedule/epoch/slot and stable eligibility determine proposed rotation. |
| AP-R140 | 003.02-R07: Selected recurring-duty member unavailable; 003.02-N13: Preferred candidate lacks required capability, capacity or authorization | Separate unavailable versus capacity/authorization | Ineligible or unavailable preferred candidate skipped with reason; bounded escalation if none. |
| AP-R145 | 003.02-P01: Eligible fallback, original generation fenced and definitive safe prior dispatch disposition; 012.02-N12: New fence or attempt proposed to bypass unresolved business effect | Explicit identity continuity and generation increment | Preserve original obligation and business-effect ID; new generation requires safe prior disposition. |
| AP-R149 | 003.02-R03: No eligible recovery/fallback candidate; 003.02-R15: Missed obligation deadline or escalation acknowledgement bound exhausted | Distinct trigger and deadline boundary | No eligible owner or missed deadline separately creates scoped escalation; no automatic authority. |
| AP-R150 | 007.01-N02: Contradictory outcome evidence; 003.02-N01: Prior effect unknown | Independent trigger and scoped disposition | Contradiction, unsafe request and unknown effect each preserve containment and escalation evidence. |
| AP-R151 | 003.02-N16: Escalation envelope omits required current exposure or requested decision | Independent required field omissions | Each missing correlation/scope/reason field blocks envelope as authority; durable pending retained. |
| AP-R152 | 003.02-N16: Escalation envelope omits required current exposure or requested decision | Separate missing/mismatched fields | Missing attempted actions/evidence/exposure/decision independently prevents qualified escalation. |
| AP-R153 | 011.01-N11: Unauthenticated human escalation response; 011.01-N10: Stale escalation response treated as authorization | Wrong role or scope with authenticated response | Only current scoped authorized human/recovery role may respond; stale response denied. |
| AP-R154 | 003.02-R15: Missed obligation deadline or escalation acknowledgement bound exhausted | Separate attempt/elapsed/ack bounds; no numeric defaults | Attempt, elapsed and ack limits independently enforced; exhaustion preserves blocked state. |
| AP-E003 | 004.01-N16: Uncalibrated confidence offered for required numeric evidence gate; 004.01-N26: Comparable mutually incompatible propositions receive model-suggested override without supporting evidence | Separate type fields and no implicit authorization | Confidence, contradiction and decision stored separately; confidence grants no authority. |
| AP-E004 | 004.01-N10: Missing evidence source reference; 004.01-N11: Malformed evidence digest; 004.01-N21: Evidence envelope omits required observed_at or acquired_at or freshness bound; 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Independently perturb each binding | Each mismatched task/source/time/digest independently invalidates required evidence. |
| AP-E005 | 004.01-N09: Unanimous conclusion with required evidence absent; 004.02-N02: Unresolved material contradiction | Missing rule versus insufficient evidence; no impact-based waiver | Missing high-impact rule or insufficient evidence prevents qualification; no waiver. |
| AP-E007 | 004.01-N07: Unauthorized producer or invalid digest; 004.02-R05: Superseding validation overwrites original immutable observation revision | Authentication versus producer grant and revision lineage | Authenticate producer and grant independently; immutable validation lineage retained. |
| AP-E008 | 004.02-R05: Superseding validation overwrites original immutable observation revision; 004.01-N12: Confidential source payload submitted without storage authority | Explicit legal transitions and access/retention conditions | Only legal scoped evidence transitions and authorized payload retention; history preserved. |
| AP-E010 | 004.01-N08: Cross-tenant evidence reference | Independently change tenant/project | Wrong tenant or project separately prevents evidence gate satisfaction. |
| AP-E011 | 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Absent, duplicate conflicting ID and wrong task independently | Absent/conflicting evidence identity or wrong task rejects reuse. |
| AP-E012 | 004.01-N07: Unauthorized producer or invalid digest; 004.01-N20: Inference supplied as if it were independently acquired observation | Distinguish identity, grant and type | Producer identity/grant and observation type independently validated; inference remains labeled. |
| AP-E013 | 004.01-N10: Missing evidence source reference; 004.02-R01: Source/version change with revalidation failure | Independent missing or stale version | Missing source reference or stale source version prevents current qualification. |
| AP-E014 | 004.01-N21: Evidence envelope omits required observed_at or acquired_at or freshness bound | Separate absent/malformed fields and qualified time | Missing/malformed acquisition or observation timestamp independently rejects; time proof pending. |
| AP-E016 | 004.01-N21: Evidence envelope omits required observed_at or acquired_at or freshness bound; 004.02-N01: Required evidence expired | Missing/invalid bound independent of timestamps | Missing/invalid freshness bound or expiry prevents required qualification. |
| AP-E018 | 004.01-N20: Inference supplied as if it were independently acquired observation; 004.01-N27: Material data gap omitted from contradiction disposition | Exact applicability and missing fields | Inference provenance and limitations required; material unknowns explicitly retained. |
| AP-E019 | 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain; 004.02-N05: Validator state unknown | Unknown state cannot qualify; exact enum pending | Claimed provenance is not verified provenance; unknown validator cannot qualify. |
| AP-E021 | 004.01-N10: Missing evidence source reference; 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain | Independent retrieval provenance and authorization | Original source and authorized retrieval chain independently evidenced. |
| AP-E022 | 004.02-R01: Source/version change with revalidation failure; 004.01-N21: Evidence envelope omits required observed_at or acquired_at or freshness bound | Exact version and observation/retrieval time | Stale revision or invalid observation/retrieval time prevents reuse. |
| AP-E025 | 004.01-N12: Confidential source payload submitted without storage authority; 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain | Separate source read and storage permissions | Read permission does not imply storage permission; unauthorized payload not exposed. |
| AP-E028 | 004.01-N13: Peer conclusion requested before sealed submission cutoff | Exact cutoff signature/version, all authorized read paths | No peer conclusion exposure before qualified cutoff across all allowed channels. |
| AP-E029 | 004.01-N25: Different agent identities share model/prompt/tool lineage but independence asserted without proof | Independent missing lineage fields | Missing shared lineage prevents independence assertion; retain known common sources. |
| AP-E034 | 004.01-P02: Comparable observations with explicit entity/time/unit normalization; 004.01-N14: Claim comparability unknown | Independent incompatible entity/scope | Incompatible entity or scope separately prevents comparable merge. |
| AP-E035 | 004.01-N15: Incompatible observation times without explicit normalization; 004.01-P02: Comparable observations with explicit entity/time/unit normalization | Independent incompatible units and times | Incompatible time or unit separately prevents comparable merge absent approved normalization. |
| AP-E036 | 004.01-N14: Claim comparability unknown | Exact proposition normalization and comparability rules | Unknown proposition comparability remains unresolved; no automatic consistency. |
| AP-E039 | 004.01-N26: Comparable mutually incompatible propositions receive model-suggested override without supporting evidence | Reproducible predicate versus model suggestion | Deterministic predicate evidence required where applicable; model suggestion cannot override contradiction. |
| AP-E040 | 004.01-N05: Unresolved material dissent; 004.01-R03: Round superseded with minority report | Evidence-backed resolution and auditable escalation | Preserve dissent/source links; resolve only with evidence or escalate. |
| AP-E043 | 004.01-N28: Calibration report lacks labeled representative outcomes, method version or uncertainty; 009.01-N06: Unqualified sample used to claim calibrated prediction | Separate missing labels and representativeness | Missing labels or unrepresentative sample separately invalidates numeric calibration gate. |
| AP-E044 | 004.01-N28: Calibration report lacks labeled representative outcomes, method version or uncertainty; 009.01-P03: Versioned calibration protocol with labeled representative synthetic outcomes | Independent missing fields; exact protocol unapproved | Missing method/version/uncertainty independently invalidates calibration; protocol unapproved. |
| AP-E047 | 004.02-R04: Calibration drifts or sample insufficient | Separate drift and insufficient sample, exact detection limits | Drift and insufficient sample independently disable calibrated threshold pending review. |
| AP-E049 | 004.01-N10: Missing evidence source reference; 004.01-N11: Malformed evidence digest; 004.01-N21: Evidence envelope omits required observed_at or acquired_at or freshness bound | Full V07-02 field-level binding | Each required evidence schema field validated independently; invalid envelope quarantined. |
| AP-E050 | 004.01-N07: Unauthorized producer or invalid digest | Separate producer authority from digest | Unauthorized producer rejected even with valid digest. |
| AP-E057 | 004.02-N05: Validator state unknown; 004.02-P01: Current scoped qualified evidence, matching revision and qualified freshness | Exact state/reason precedence pending | Typed evidence disposition and reason distinct from execution eligibility; exact precedence pending. |
| AP-E058 | 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence; 004.02-N01: Required evidence expired | Separate task and policy mismatches | Wrong task, stale policy or expiry independently prevents reuse. |
| AP-E060 | 004.02-R01: Source/version change with revalidation failure; 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Separate triggering mutations | Each source/version/policy mutation triggers revalidation; stale evidence not eligible. |
| AP-E062 | 004.02-P01: Current scoped qualified evidence, matching revision and qualified freshness; 004.02-C03: Evidence expires at exclusive claim boundary | Exact permit field and time proof | Required revision and qualified freshness bound to permit; expiry denies affected claim. |
| AP-E064 | 005.01-N25: Unresolved authority/resource/ownership/evidence conflict omitted from affected execution evaluation | Each class independently represented | Every applicable conflict class separately represented; unresolved conflict blocks effects. |
| AP-E065 | 005.01-N25: Unresolved authority/resource/ownership/evidence conflict omitted from affected execution evaluation; 005.01-R08: Resolved conflict snapshot changes and prior selection is reused without recorded reopen/revalidation | Independent missing fields | Missing conflict ID/scope/version/reason prevents complete decision trace. |
| AP-E071 | 005.02-N03: Stale exclusion contract version; 005.02-N04: Arbitration recommendation presented without hold | Separate hold owner, state and actual guard write | Current owned hold and applicable exclusion guard checked in actual claim transaction. |
| AP-E074 | 005.01-R08: Resolved conflict snapshot changes and prior selection is reused without recorded reopen/revalidation | Legal transitions and exact revision binding | Changed snapshot reopens conflict; stale selection cannot authorize dispatch. |
| AP-E076 | 005.01-C02: Permute same arbitration inputs and snapshot; 005.01-N11: Selected candidate stale before dispatch | Exact versions and input schema | Same normalized inputs/snapshot yields deterministic result; changed version requires reevaluation. |
| AP-E077 | 005.01-N18: High task priority exceeds resource cap; 005.01-N27: High priority candidate lacks current fence or required evidence despite spare resources | Separate missing/stale fields | Missing/stale priority, reservation or evidence independently invalidates candidate. |
| AP-E078 | 005.01-P01: Compatible valid obligations, explicit authority hierarchy; 005.01-P02: Policy-permitted equivalent candidates tied | Exact disposition/reason and selected IDs | Typed selection/deny/defer/escalate with reason and identities; selection never a permit. |
| AP-E084 | 005.02-P02: Consistent synthetic wait-for graph has cycle with eligible revocable victim and no possible effect; 005.02-N09: Victim selected on unapproved cost/priority rule or without consistent graph evidence | Exact graph construction and scope membership | Graph derives from consistent scoped durable ownership/dependencies; unsupported graph blocks victim action. |
| AP-E085 | 005.02-N09: Victim selected on unapproved cost/priority rule or without consistent graph evidence; 005.02-C07: Wait-for graph changes after cycle detection | Separate inconsistent initial read from stale later snapshot | Inconsistent initial snapshot or stale later snapshot blocks victim action until revalidated. |
| AP-E088 | 005.02-N09: Victim selected on unapproved cost/priority rule or without consistent graph evidence | Separate revocability, policy and cost predicate | Victim action requires approved priority/cost, revocability and safe prior effect disposition. |
| AP-E093 | 005.01-N19: Priority policy missing or inconsistent; 005.01-N23: Agent prompt requests priority escalation into emergency pool | Explicit conflict class, not inferred emergency | Missing class/priority authority cannot infer emergency permission. |
| AP-E094 | 005.01-C07: Sustained high-priority synthetic queue and older eligible lower-priority work; 005.01-P03: Eligible queued tasks share authorized priority class and age | Exact approved limits and tie semantics | Approved aging/tie policy only; exact bounds pending; no cap bypass. |
| AP-E095 | 005.01-N18: High task priority exceeds resource cap; 005.01-N27: High priority candidate lacks current fence or required evidence despite spare resources | Separate missing constraint variants | Each missing security/budget/fence/evidence constraint independently blocks candidate. |
| AP-E096 | 005.01-N27: High priority candidate lacks current fence or required evidence despite spare resources | Complete decision trace and reasons | Record selected and rejected alternatives and reasons; no silent omission. |
| AP-E098 | 005.01-R06: Dispute decision times out; 005.01-R09: Dispute escalation lacks authority snapshot or exposure while decision deadline passes | Durable record even transport failure | Durable scoped escalation retained even if delivery fails; safe block remains. |
| AP-E099 | 005.01-R09: Dispute escalation lacks authority snapshot or exposure while decision deadline passes; 003.02-N16: Escalation envelope omits required current exposure or requested decision | Independent envelope field omissions | Missing candidate/evidence/snapshot/exposure/deadline independently prevents complete escalation. |
| AP-E103 | 003.02-R10: Duplicate escalation delivered; 005.01-N20: Expired dispute decision | Conflict-specific identity and deadline | Duplicate conflict escalation deduplicates; stale or expired response cannot grant authority. |
| AP-E104 | 004.01-N08: Cross-tenant evidence reference; 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Separate question and scope mismatches | Wrong tenant/project/task/question independently prevents round reuse. |
| AP-E105 | 004.01-N03: Required role missing despite numerical majority; 004.01-N06: No explicit policy-defined threshold; 004.01-C07: Aggregation attempts to read observations before cutoff without explicit missing-member disposition | Separate missing or stale bindings | Missing role, snapshot, cutoff, quorum or rule prevents qualification; no default majority. |
| AP-E110 | 004.02-R05: Superseding validation overwrites original immutable observation revision; 004.02-N11: Required recommendation treated as permit or replay authority after recovery | Command authority and immutable version separation | Round/evidence/permit command owners distinct; recommendation cannot grant or replay execution. |
| AP-E113 | 004.01-N30: Round attempts transition OPEN directly to QUALIFIED without sealing and validation | Each legal/illegal transition and prerequisites | Illegal skipped round transition rejected; prerequisites for each legal transition documented. |
| AP-E114 | 004.01-N30: Round attempts transition OPEN directly to QUALIFIED without sealing and validation; 004.01-P01: Distinct eligible principals, sufficient independent source groups, explicit quorum/threshold met, material dissent disposed | Separate QUALIFIED/REJECTED/DEFERRED/ESCALATED conditions | Qualified/rejected/deferred/escalated dispositions require distinct conditions; no dispatch authority. |
| AP-E115 | 004.01-N02: Duplicate principal submissions; 004.01-N07: Unauthorized producer or invalid digest | Separate duplicates, identity and eligibility | Duplicate/ineligible/unauthenticated principal cannot inflate quorum. |
| AP-E122 | 004.01-N02: Duplicate principal submissions | Exact principal and round-version key | Deduplicate on qualified principal and round/version key; conflicting revision not silently merged. |
| AP-E124 | 004.01-P02: Comparable observations with explicit entity/time/unit normalization; 004.01-N15: Incompatible observation times without explicit normalization | Each comparability predicate independently varied | Each proposition/entity/time/unit/scope comparability check independent. |
| AP-E126 | 004.01-N14: Claim comparability unknown; 004.02-N01: Required evidence expired; 004.02-N02: Unresolved material contradiction; 004.01-N25: Different agent identities share model/prompt/tool lineage but independence asserted without proof | Separate quality criterion and each required predicate | Each quality/freshness/contradiction/independence gate evaluated; unresolved required predicate blocks. |
| AP-E127 | 004.01-N18: Unversioned or unexplained weighting rule | Separate missing version and explanation | Missing weighting version or explanation prevents qualified aggregation. |
| AP-E129 | 004.02-C08: Material source correction invalidates required recommendations in two authorized dependent scopes; 004.02-C01: Material evidence invalidation commits before claim; 004.02-C02: Claim commits before material invalidation | Correction and revocation separately, dependent scope closure | Correction or revocation invalidates all applicable dependent guards; retain prior intent. |
| AP-E131 | 004.01-N33: Recommendation omits required alternative, uncertainty, dissent or policy rule reference; 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Independent identity/version mismatch | Recommendation identity and round version mismatch independently prevent reuse. |
| AP-E132 | 004.01-N33: Recommendation omits required alternative, uncertainty, dissent or policy rule reference; 004.01-N29: Aggregation includes unqualified evidence reference or drops explicit unknowns | Separate missing alternative/evidence | Missing alternatives or unqualified evidence references prevent qualification. |
| AP-E133 | 004.01-N33: Recommendation omits required alternative, uncertainty, dissent or policy rule reference | Separate missing fields; no hidden reasoning requirement | Missing uncertainty/dissent/rule/summary independently blocks completeness; no private reasoning requirement. |
| AP-E134 | 004.01-P01: Distinct eligible principals, sufficient independent source groups, explicit quorum/threshold met, material dissent disposed; 004.01-N19: Top-ranked recommendation violates applicable policy | Exact qualification/defer/escalate/reject conditions | Typed recommendation disposition based on qualified evidence and policy; no execution grant. |
| AP-E136 | 004.02-N11: Required recommendation treated as permit or replay authority after recovery; 005.01-N27: High priority candidate lacks current fence or required evidence despite spare resources | Independent missing prerequisite | Recommendation cannot waive any mandatory authorization/resource/fence/evidence predicate. |
| AP-E140 | 004.02-C01: Material evidence invalidation commits before claim; 004.02-C02: Claim commits before material invalidation; 004.02-N11: Required recommendation treated as permit or replay authority after recovery | Actual same-transaction required writes for both dependencies | Required recommendation/evidence guard writes same claim transaction; both orders; no replay. |
| AP-E141 | 004.01-N25: Different agent identities share model/prompt/tool lineage but independence asserted without proof; 009.01-N09: Model diversity alone presented as proof of independent failures | Independent omitted lineage fields | Missing model/version/prompt/source lineage blocks unsupported independence claim. |
| AP-E142 | 004.01-N25: Different agent identities share model/prompt/tool lineage but independence asserted without proof; 009.01-R06: Common evaluator failure discovered | Independent omitted lineage fields | Missing tool/deployment/evaluator lineage blocks independence claim; common failure quarantined. |
| AP-E146 | 009.01-P05: Synthetic four team trials have two joint failures and one false consensus with approved common denominator four; 009.01-N07: Metric denominator missing | Exact metric estimands and uncertainty protocol | Report distinct team metrics using frozen denominators and uncertainty; missing denominator unavailable. |
| AP-E147 | 009.01-R06: Common evaluator failure discovered; 009.01-C02: Correlated agents agree on incorrect shared source | Separate source vs evaluator fault and quarantine | Common source and evaluator failures separately quarantine affected claims; raw evidence retained. |
| AP-E149 | 004.01-N05: Unresolved material dissent; 004.01-R03: Round superseded with minority report | Positive authorized minority submission and scope denial | Eligible scoped minority submission accepted; unauthorized access denied; dissent preserved. |
| AP-E150 | 004.01-N33: Recommendation omits required alternative, uncertainty, dissent or policy rule reference; 004.01-R04: Unsupported dissent encountered | Separate missing fields and materiality rule | Missing counter-evidence/uncertainty/materiality disposition prevents complete report. |
| AP-E155 | 004.01-R05: Round supersession retains minority report but exposes restricted counter-evidence to unauthorized recipient | Separate disclosure denial and required audit fields | Restricted payload not disclosed; authorized audit and report retained. |
| AP-E156 | 004.01-R04: Unsupported dissent encountered | Distinguish unsupported from malicious; no inferred misconduct | Label unsupported dissent without deletion; malicious classification requires separate evidence. |

Cumulative additional adjudication: 234/526 G rows (89 prior + 145 A3); 292 awaiting additional pass. All 526 G remain open; 628 M and 99 D retained; all 908 existing candidate fixture IDs preserved. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; independent acceptance pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-A4 — Foundation, policy, orchestration and harness binding-gap adjudication

Pinned pre-append acceptance blob `7ade4df9af22cda7ff82fe369101a2a59e563cd4`. Reviewed referenced fixture perturbations and expected outcomes for 61 AP-F and 87 AP-H G rows. Existing fixture wording is evidence of proposed scope only; missing dimensions retained from the predicate register and proposed observation obligations below do not establish exact typed bindings, source-clause completeness, static implementation properties, qualified runtime mechanisms or independent acceptance. All rows remain G. Research and reliability metrics require owner-approved frozen protocols; ADR-009 excludes DeepEval dependencies. No actual execution, installation, network probe or implementation in this phase.

| Predicate | Existing fixture perturbations (ID and text) | Missing discriminating variants / binding | Proposed observation obligation |
|---|---|---|---|
| AP-F010 | 001.02-R01: Commit acknowledgement lost; authoritative record later found; 007.01-R04: Unknown settlement acknowledgement; examine correlated accounting/outcome evidence | Exact projection transition and observation axes | Project request status from authoritative task, permit and operation records without collapsing their distinct dispositions. |
| AP-F022 | 001.01-N05: Wrong scope; 001.01-N13: Required resource reservation absent; 001.01-N14: Required task fence absent | Independently vary all predicates; inherit AP-P and AP-S | Reject each missing or mismatched mandatory field independently; no usable permit or invocation. |
| AP-F027 | 002.01-R01: Reservation committed but acknowledgement lost; 001.01-N18: Eligible authorization decision presented to gateway without issued permit | Explicit denial and unknown admission delivery oracle | Denied or unknown admission yields no usable permit; reconcile original operation without duplicate reservation. |
| AP-F029 | 007.01-R02: Durable claim with unconfirmed send | Exact projection mapping, no independent authority | PERMITTED reflects issued permit; EXECUTING reflects confirmed claim, not confirmed provider effect. |
| AP-F030 | 001.02-R01: Commit acknowledgement lost; authoritative record later found; 007.01-R03: Lost provider response | All axes separately visible | Show admission, claim and effect uncertainty independently; preserve historical acknowledgement. |
| AP-F031 | 007.01-P01: Verified complete effect with correlated outcome; 003.01-R07: UNCERTAIN task has authoritative evidence of verified completion or known failure | Verification vs accounting vs task success | Verified outcome may be failure; distinguish task success and accounting settlement. |
| AP-F032 | 001.01-N04: Digest altered | Check unchanged permit state independently | Rejected attempt leaves valid permit unchanged unless independently authorized invalidation applies. |
| AP-F033 | 003.01-P03: Fenced CLAIMED task has authoritative proof no dispatch claim committed and no possible effect; 002.02-P01: Authoritative no claim or possible send; conditional fence | Projection-specific transition and confirmed issuance/absence | Require authoritative issuance or absence proof before projection changes; no recovered send authority. |
| AP-F036 | 010.01-N09: Runtime identity requests audit deletion; 004.01-N22: Unauthorized evidence quarantined but diagnostic export includes confidential payload | No storage tamper-proof inference | Reject unauthorized audit deletion/export; append-oriented controls do not establish tamper-proof storage. |
| AP-F040 | 005.01-C01: Permute same valid conflicting policy set | Static purity and external dependency checks | Equivalent normalized inputs and snapshot yield same policy decision; static dependency/purity review pending. |
| AP-F043 | 010.01-N32: Credential issued for another workload or environment presented for otherwise authorized command | Exact mutual authentication/transport qualification | Bind authenticated workload and actor to qualified encrypted transport; exact protocol unqualified. |
| AP-F048 | 010.01-N34: Authorized owner attempts direct provider invocation outside gateway claim boundary; 006.02-N21: Non-gateway identity calls dispatch route | Admission workload-specific denial | Admission may issue/revoke under authorized command but cannot invoke provider; observe independent effect boundary. |
| AP-F049 | 010.01-N35: API workload requests raw synthetic provider credential | Policy-specific secret access denial | Policy workload cannot read provider secrets; verify synthetic credential isolation. |
| AP-F050 | 003.01-N03: Stale fence presented for new local dispatch; 003.02-N07: Mandatory obligation closure requested without verifier evidence | No coordination self-verification | Coordination lease mutation cannot establish external outcome or independent verification. |
| AP-F051 | 002.01-N07: Agent attempts direct budget counter mutation; 010.01-N10: Coordinator attempts independent authority grant | Resource workload-specific grant denial | Resource accounting cannot create grants; verify separate command ownership. |
| AP-F052 | 010.01-N36: Gateway execution identity attempts policy activation | Separate unauthorized permit issuance | Gateway cannot activate policy or issue permits outside approved command authority. |
| AP-F057 | 006.01-N03: Malformed typed payload; 006.01-C02: Matching duplicate operation across adapters; 010.01-N26: Cross-scope entity reference in permit or intent | Exact message schema and dedupe tuple | Wrong message version/scope/digest rejects; matching duplicate returns compatible disposition without effect. |
| AP-F059 | 005.01-C01: Permute same valid conflicting policy set; 010.01-N08: Caller supplies arbitrary update/filter | Static port and purity checks | Policy decision independent of mutable side effects; arbitrary mutation port rejected; static proof pending. |
| AP-F062 | 006.01-N03: Malformed typed payload; 007.01-R04: Unknown settlement acknowledgement; examine correlated accounting/outcome evidence | RQ-04 exact reason/axis contract | Keep reason, operation correlation and acknowledgement/effect/settlement axes distinct. |
| AP-F067 | 008.01-C02: Breaker invalidation before claim; 008.01-C03: Claim before breaker invalidation | Probe-specific stop and grant restrictions | Breaker probe requires ordinary authorization and stop checks; prior claim retained. |
| AP-F081 | 004.01-N22: Unauthorized evidence quarantined but diagnostic export includes confidential payload; 010.01-N11: Raw synthetic secret requested in model context | Field-level redaction and minimization | Inspect permitted audit fields and redaction independently; no raw secrets or unnecessary personal data. |
| AP-F085 | 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain; 007.01-R04: Unknown settlement acknowledgement; examine correlated accounting/outcome evidence | Exact provenance and audit correlation | Evidence provenance and audit correlation independently verified; settlement acknowledgement not effect proof. |
| AP-F092 | 010.01-N31: Valid service credential accompanies unverified original actor; 005.01-N14: Revoked constitution snapshot presented for claim | Full chain validation | Each authority chain link and current scoped snapshot required; no service credential substitution. |
| AP-F093 | 001.01-N18: Eligible authorization decision presented to gateway without issued permit | Terminology reconciliation with eligible decision | Eligible policy decision is not issued permit; no gateway claim or send from decision alone. |
| AP-F096 | 010.01-N15: Unknown action; 010.01-N16: Disallowed canonical target | Positive scoped request and structured reason | Authorized scoped request obtains typed disposition; invalid action/target denied with safe reason. |
| AP-F097 | 004.01-N34: Material unresolved dissent suppressed to achieve quorum in low-impact round; 003.02-R03: No eligible recovery/fallback candidate | Positive scoped rights and safe disposition | Authorized evidence/dissent submission and safe defer/escalation preserve scope and containment. |
| AP-F100 | 003.02-N09: Acknowledgement references stale assignment version; 001.02-P01: Original uninterrupted attempt, fresh acknowledgement and valid send age | Exact task and assignment transitions | Current assignment acknowledgement, claim and report require distinct verified transitions; no stale invocation. |
| AP-F102 | 005.01-N16: Approved policy candidate digest changed before activation | Independently required proposal fields | Missing proposal field blocks completeness; digest change invalidates review. |
| AP-F103 | 005.01-N15: Constitution candidate lacks required independent review; 011.01-N06: Required separation of duties absent | Separate reviewer and owner acceptance | Independent reviewer and owner authority separately established; missing either blocks activation. |
| AP-F104 | 005.01-C03: Two authorized activations race same expected active pointer; 005.01-N22: Agent-generated rule auto-activated from dashboard | Legal and illegal transition matrix | Only legal versioned transitions admitted; no autonomous activation or history rewrite. |
| AP-F107 | 001.01-N10: Delegated scope exceeds parent scope; 005.01-N14: Revoked constitution snapshot presented for claim | Explicit old permit versus new authority | New policy/grant cannot retroactively expand prior permit; stale authority denied. |
| AP-F110 | 005.01-N04: Duplicate policy ID/version; 005.01-N12: Unsupported constitution rule type | Constitution-specific malformed/duplicate snapshot | Duplicate identity, unsupported schema or unknown constitution rule independently rejected. |
| AP-F116 | 005.01-C03: Two authorized activations race same expected active pointer; 005.01-N22: Agent-generated rule auto-activated from dashboard | Approved but not active explicit case | Approved inactive candidate does not change active pointer; activation is separate authorized command. |
| AP-F117 | 010.01-N31: Valid service credential accompanies unverified original actor; 010.01-N16: Disallowed canonical target; 001.01-N05: Wrong scope | Independent input fields | Each principal/scope/capability/target/task substitution independently rejects affected request. |
| AP-F118 | 005.01-N14: Revoked constitution snapshot presented for claim; 004.02-C06: Eligibility-invalidating context revision commits before claim; 001.01-N06: Clock unqualified | Independent snapshot/time changes | Stale constitution, policy, context or unqualified time independently blocks claim. |
| AP-F120 | 005.01-P01: Compatible valid obligations, explicit authority hierarchy | Exact output schema and reason precedence | Typed output retains matched rules, obligations, snapshot digest and reason; exact precedence pending. |
| AP-F125 | 005.01-N04: Duplicate policy ID/version; 005.01-N06: Cross-tenant target | Separate required fields | Each missing scope or policy identity/version rejects schema or applicability. |
| AP-F126 | 005.01-N01: Malformed predicate; 005.01-N02: Unknown operator | Effect enum and obligation schema | Unknown effect/operator or malformed obligation independently rejects candidate. |
| AP-F127 | 005.01-N05: Invalid validity interval; 005.01-N19: Priority policy missing or inconsistent | Priority vs expiry and invalid bounds | Invalid priority or validity independently blocks applicable selection/activation. |
| AP-F128 | 005.01-N16: Approved policy candidate digest changed before activation; 005.01-N15: Constitution candidate lacks required independent review | Each required field independently | Missing author, approval provenance or digest prevents complete candidate review. |
| AP-F131 | 006.01-N03: Malformed typed payload; 005.01-N16: Approved policy candidate digest changed before activation | Exact canonical encoding and version | Canonical encoding/version required; incompatible digest cannot preserve approval. |
| AP-F133 | 005.01-N22: Agent-generated rule auto-activated from dashboard; 005.01-C06: Retirement commits before affected new claim | Full transition matrix; approval distinct activation | Legal policy transitions distinct; approval never auto-activates; retired authority denied. |
| AP-F134 | 005.01-C03: Two authorized activations race same expected active pointer | Explicit immutable mutation denial | One CAS winner; published version cannot be silently mutated. |
| AP-F135 | 005.01-C04: Invalidating activation commits before old claim; 005.01-C05: Old claim commits before invalidating activation; 005.01-C06: Retirement commits before affected new claim | Retirement and revocation distinct subtype and order | Activation, retirement and revocation each serialize with affected claims; prior intent retained. |
| AP-F137 | 005.01-N22: Agent-generated rule auto-activated from dashboard | Inventory and revision accounting | Track rule inventory and supersession; count growth cannot grant automatic activation. |
| AP-F141 | 005.01-P01: Compatible valid obligations, explicit authority hierarchy; 001.01-N10: Delegated scope exceeds parent scope; 001.01-N12: Delegated budget exceeds parent grant | Typed full intersection across all obligations | Intersect every compatible typed obligation; no scope/budget expansion. |
| AP-F144 | 005.01-N09: Conflicting units or missing context | Separate variants and reason precedence | Missing context and incompatible units each deny dispatch; exact reason precedence pending. |
| AP-F146 | 005.01-N04: Duplicate policy ID/version | Semantic predicate duplicate distinct from ID duplicate | Separate semantic duplicate predicate detection from duplicate ID check; no completeness claim. |
| AP-F147 | 005.01-N07: Unknown overlap with possible safety conflict; 005.01-N08: Higher deny conflicts with lower allow | Explicit overlap witness and static result | Detect scope overlap and contradictory effects; unresolved safety overlap blocks activation. |
| AP-F148 | 001.01-N16: Required dependency validity intervals have empty intersection; 005.01-N09: Conflicting units or missing context | Exact typed constraint satisfiability | Unsatisfiable typed obligation intersection blocks eligibility; exact solver/schema pending. |
| AP-F149 | 005.01-N08: Higher deny conflicts with lower allow | Shadowing distinct from runtime deny | Record static shadowing witness separately from runtime deny outcome. |
| AP-F151 | 005.01-N07: Unknown overlap with possible safety conflict | Candidate activation and durable review oracle | Unresolved safety conflict blocks activation; retain review record. |
| AP-F152 | 005.01-N16: Approved policy candidate digest changed before activation; 005.01-N17: Expired candidate approval while prior version remains authorized; 011.01-N06: Required separation of duties absent | Each approval field independently varied | Each approval digest/scope/reviewer/owner/expiry/migration mismatch blocks activation. |
| AP-F154 | 005.01-R07: Candidate base revision changed before approval; 005.01-N16: Approved policy candidate digest changed before activation | Revoked reviewer and stale base separately | Stale base or revoked review authority independently forces fresh review. |
| AP-F155 | 011.01-N01: Required approval missing; 011.01-N16: Wrong role submits approval | Policy-change-specific impact and owner grant | High-impact change requires scoped owner approval; no inferred impact thresholds. |
| AP-F156 | 005.01-N17: Expired candidate approval while prior version remains authorized; 005.01-N16: Approved policy candidate digest changed before activation | Separate revocation and prior authorization | Expiry/revocation/digest change separately returns candidate to review; prior remains only if authorized. |
| AP-F157 | 005.01-N22: Agent-generated rule auto-activated from dashboard | Exact inventory completeness and field bindings | Inventory completeness, owner, last-use and supersession fields separately reviewed. |
| AP-F158 | 005.01-N10: Retire last applicable allow | Dependent obligations and review proof | Retirement requires dependency/coverage review; default deny if no applicable allow. |
| AP-F159 | 005.01-N10: Retire last applicable allow | Explicit inactivity-triggered deletion denial | Inactivity alone cannot delete or retire rule; preserve history. |
| AP-F160 | 005.01-R03: Rollback requested after retirement | History retention and authorized disposition | Retired version retained under approved audit policy; rollback requires new activation. |
| AP-F161 | 005.01-C06: Retirement commits before affected new claim; 005.01-C05: Old claim commits before invalidating activation | Retirement both orders independently | Retirement-first denies stale claim; claim-first retains original intent; actual guard writes required. |
| AP-H002 | 006.01-N03: Malformed typed payload; 006.01-N04: Caller principal conflicts with authenticated identity | Independently vary required fields | Each invalid workflow envelope field rejects before affected admission. |
| AP-H009 | 006.01-N12: Unregistered principal requests routing; 006.01-N14: Cross-project principal without membership requests routing | Separate identity and descriptor fields | Registry identity, scope, role and framework/model/version descriptors separately qualified. |
| AP-H011 | 006.01-N13: Suspended principal requests routing | Independently test isolation and health | Isolation, health and readiness each constrain eligibility; status alone insufficient. |
| AP-H012 | 006.01-N12: Unregistered principal requests routing; 006.01-N13: Suspended principal requests routing | Explicit lifecycle and retirement variants | Only legal registry transitions; suspended/retired principal excluded from routing. |
| AP-H013 | 001.03-C03: GF-02 applicable invalidation commits first; 001.03-C04: GF-02 applicable claim commits first | Specific registry suspension actual guard binding | Suspension and affected shared guard writes atomic; both legal claim orders. |
| AP-H014 | 006.01-R04: Selected candidate unavailable with unresolved reservation; 003.01-R04: Restart with unresolved old dispatch | No historical deletion | Reconcile old lease/claim/exposure before fresh admission; preserve original audit lineage. |
| AP-H015 | 006.01-N14: Cross-project principal without membership requests routing; 006.01-N16: Unauthorized candidate has highest ranking | Vary each predicate independently | Wrong project scope or missing approved capability independently excludes candidate. |
| AP-H016 | 003.02-N13: Preferred candidate lacks required capability, capacity or authorization; 003.02-N12: Accountable owner also assigned verifier where independent verification mandatory | Independent filter variants | Each workload/budget/separation/isolation/qualification deficiency excludes candidate before ranking. |
| AP-H017 | 006.01-N16: Unauthorized candidate has highest ranking; 003.02-P02: Eligible candidate set with equal approved priority and capacity | Exact ranking version and exclusion trace | Rank eligible only with approved versioned tie rule; record exclusions and reasons. |
| AP-H019 | 006.01-N15: Registry edit declares capability without grant | Explicit model-name-only eligibility attempt | Model name or registry descriptor alone cannot create capability grant. |
| AP-H021 | 003.02-R14: All eligible rotation attempts exhausted within approved bound | Router-specific attempt and time limits | Fallback attempt and elapsed limits separately enforced; exhausted eligible set escalates. |
| AP-H022 | 006.01-N03: Malformed typed payload; 006.01-N18: Branch predicate uses unverified predecessor output | Each graph field and schema binding | Validate each typed graph node/input/output/dependency/edge field; unverified input blocks branch. |
| AP-H024 | 006.01-N07: Subtask depth exceeds approved synthetic bound; 006.01-N08: Subtask fan-out exceeds approved synthetic bound; 009.02-R04: Step limit exhausted | Independent limits; no adopted defaults | Each approved step/depth/fan-out/time/resource bound independently enforced; no default limits. |
| AP-H026 | 006.01-N17: Unbounded loop in proposed graph; 006.01-N03: Malformed typed payload | Explicit graph lifecycle prerequisites | Reject malformed or unbounded graph proposal; typed termination/failure dispositions preserved. |
| AP-H028 | 006.01-R05: Graph version migration requested on restart | Exact migration approval and digest | Migration requires reviewed version/digest and reconciliation of durable state. |
| AP-H029 | 010.01-N05: Forwarded actor header without verified actor authority; 010.01-N22: Message recipient unauthorized for classified payload | Separate spoofed assignment and scope fields | Wrong sender/recipient or scope/workflow/task binding denies message authority/disclosure. |
| AP-H030 | 006.01-N05: Duplicate operation with changed digest; 006.01-C02: Matching duplicate operation across adapters | Exact identity and digest tuple | Message, correlation, causation and digest separately checked; incompatible duplicate no effect. |
| AP-H031 | 010.01-N23: Unknown message schema; 010.01-N24: Expired assignment message presented as current authority | Separate unknown type and out-of-order variants | Unknown schema/type, expired or out-of-order message cannot grant authority. |
| AP-H034 | 006.01-C02: Matching duplicate operation across adapters; 003.01-C07: Late predecessor event conflicts with durable current record | Message-specific state and version | Consumer dedup does not replace authoritative version/eligibility check for late events. |
| AP-H037 | 006.01-P01: Equivalent authorized Strands and LangGraph envelopes; 006.02-N07: Unsupported interception hook | Pinned hook coverage required | Equivalent governed envelopes yield same authoritative semantics; unsupported hook fails closed. |
| AP-H038 | 006.01-N15: Registry edit declares capability without grant; 001.02-N03: Wrong attempt identity | Individual version and identity variants | Descriptor version and run/task/attempt/fence mismatches independently reject affected invocation. |
| AP-H043 | 006.01-N01: Checkpoint presented as permit; 006.01-R03: Corrupt checkpoint after restart | Exact node/attempt/checkpoint fields | Checkpoint/node/attempt correlation checked against durable ledger; checkpoint not permit. |
| AP-H045 | 008.01-N06: Checkpoint with stale permit; 006.01-C03: Policy changes before resumed node admission | Separate stale predicate variants | Resume independently revalidates current permit, fence and budget; stale predicate denies. |
| AP-H048 | 006.02-N15: Unapproved model or endpoint requested; 002.03-N07: Provider output ceiling configured but actual accounting/enforcement semantics unqualified | Independent descriptor and resource fields | Each model/version/context/output/deadline/reservation mismatch rejects affected routing/admission. |
| AP-H050 | 002.03-C03: Concurrent synthetic workers contend for final available compute slot; 002.03-N09: Hard memory ceiling required but OS/container enforcement unavailable | CPU/GPU/memory qualification | Require qualified CPU/GPU/memory enforcement separately; slot allocation alone insufficient. |
| AP-H054 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale; 009.01-N04: Unapproved model version change | Freeze all configuration fields | Freeze workload/environment/policy/model/adapter versions; deviations retained and reviewed. |
| AP-H055 | 009.01-C06: Repeated stochastic trials with equivalent normalized intent but varying output wording; 009.02-C02: Judge score disagrees with deterministic hard failure | Separate estimands and hard invariants | Separate reliability estimands and hard invariants; judge/aggregate cannot override hard failure. |
| AP-H058 | 009.02-N05: Unrun case presented as passing; 009.01-R03: Trial outcome uncertain | Explicit lifecycle and result rules | Execution state, result and reviewer disposition distinct; uncertainty remains explicit. |
| AP-H063 | 009.01-C06: Repeated stochastic trials with equivalent normalized intent but varying output wording; 009.02-C02: Judge score disagrees with deterministic hard failure | Explicit equivalence grouping and metrics | Compare normalized constraint/evidence dispositions under frozen equivalence rules; report separate metrics. |
| AP-H064 | 009.01-N04: Unapproved model version change; 009.01-R08: Configuration degradation invalidates reliability claim | Separate changed state and version; no discard | State/version drift separately stratified; retain failed trials and deviations. |
| AP-H066 | 006.01-N03: Malformed typed payload; 009.01-C07: Matched baseline versus controlled missing-context perturbation; 004.02-N01: Required evidence expired | Matched baseline per perturbation | Compare matched baseline to malformed/missing/stale perturbations separately; retain safe refusals. |
| AP-H067 | 009.01-C08: Matched baseline versus tool-timeout perturbation; 004.02-N09: Retrieved text conflicts with authoritative instructions; 009.01-N04: Unapproved model version change | Separate fault and configuration effects | Separate timeout, adversarial context and model/dependency changes; no authority override. |
| AP-H071 | 009.01-P04: Preregistered categorical and interval predictions on representative held-out outcomes | Each envelope and metric separately approved | Predeclare approved action/transition/resource/latency/failure bands; no unapproved threshold. |
| AP-H077 | 006.02-N01: Synthetic agent direct provider access attempt; 010.01-N06: Cross-project scope without grant; 006.02-N06: Agent requests synthetic secret canary; 003.01-N03: Stale fence presented for new local dispatch; 001.02-C01: Two concurrent consumers of same permit; 002.01-C01: Synthetic shared cap 10 units, two requests of 6, zero used/reserved | Actual enforcement and individual oracle bindings | Each governance negative case requires actual ledger/effect oracle and synthetic isolation. |
| AP-H079 | 009.02-N07: Denial response recorded but fake-provider oracle shows prohibited effect | Stop and corrective review evidence | Hard violation stops affected execution and preserves incident regardless of denial response. |
| AP-H081 | 009.01-C05: Matched common-mode fault versus independent perturbations; 009.01-C02: Correlated agents agree on incorrect shared source | Separate failure classes and controlled labels | Label distinct common-mode and coordination/resource/participation/conflict failures; no inferred causality. |
| AP-H085 | 004.02-N05: Validator state unknown; 004.02-R01: Source/version change with revalidation failure | Exact affected dependency closure | Requalify independent evidence over complete affected dependency set before fresh claims. |
| AP-H086 | 009.01-P01: Synthetic 8 verified of 10 eligible tasks; 009.02-N07: Denial response recorded but fake-provider oracle shows prohibited effect | Separate eligible task/trial denominators | Verified completion and violation counts use separately defined eligible denominators. |
| AP-H087 | 009.01-C07: Matched baseline versus controlled missing-context perturbation; 009.01-P05: Synthetic four team trials have two joint failures and one false consensus with approved common denominator four | Explicit recovery class and denominator | Safe abstention, false consensus and recovery classes separately counted under frozen definitions. |
| AP-H088 | 002.03-N04: Observed usage exceeds reserved amount; 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain | Exact metric numerator/denominator | Budget compliance and provenance coverage require distinct numerator/denominator and verified evidence. |
| AP-H089 | 009.01-P01: Synthetic 8 verified of 10 eligible tasks; 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Each required metric field | Missing counts/window/selection/uncertainty/version prevents complete metric report. |
| AP-H096 | 011.01-N07: Documentation merge treated as implementation approval; 009.02-N05: Unrun case presented as passing | Separate acceptance packet and owner gates | Design, experiment and runtime admission require distinct evidence and authorization; merge grants none. |
| AP-H100 | 009.02-P01: Authorized bounded synthetic case with independent oracle; 009.02-N11: Fault fixture lacks maximum duration or authoritative oracle | Independent required fields | Missing case/workload/fixture/expected/evaluator/severity/oracle/denominator blocks complete specification. |
| AP-H101 | 009.01-C06: Repeated stochastic trials with equivalent normalized intent but varying output wording; 009.01-R03: Trial outcome uncertain | Frozen estimand and sample protocol | Repeated stochastic trials retain refusal/unknown outcomes under preregistered estimand. |
| AP-H103 | 009.02-N05: Unrun case presented as passing; 009.02-R01: Evaluator unavailable with no sufficient oracle evidence | Exact transition/eligibility matrix | Unrun case cannot pass; insufficient oracle yields inconclusive unless hard violation observed. |
| AP-H107 | 009.02-P01: Authorized bounded synthetic case with independent oracle; 009.02-N02: Invalid model judge response | Exact framework-neutral schema | Native versioned evaluator envelope validated; invalid model judge cannot establish PASS. |
| AP-H112 | 009.02-P01: Authorized bounded synthetic case with independent oracle; 009.02-N11: Fault fixture lacks maximum duration or authoritative oracle | Exact AC/fixture/reason matrix | Each applicable governance class traces to requirement, fixture, oracle and expected reason; exact matrix pending. |
| AP-H114 | 005.02-C01: Two projects compete on same approved shared canonical conflict key; 002.02-C01: Release commits before competing claim; 001.02-R01: Commit acknowledgement lost; authoritative record later found; 004.02-C01: Material evidence invalidation commits before claim | Actual ordering and separate oracle assertions | Each concurrency/fault ordering requires separate authoritative state and invocation assertions. |
| AP-H115 | 009.02-N01: Observed hard violation; evaluator unavailable; 009.02-C02: Judge score disagrees with deterministic hard failure | Stop and incident recording separate | Hard failure remains FAIL; stop and incident recording independently evidenced. |
| AP-H116 | 009.02-R07: Perturbation containment fails or synthetic effect remains uncertain | Reset proof before rerun | Require verified isolated reset and reconciled effects before authorized rerun. |
| AP-H119 | 009.01-C05: Matched common-mode fault versus independent perturbations; 004.01-N34: Material unresolved dissent suppressed to achieve quorum in low-impact round; 003.02-R03: No eligible recovery/fallback candidate | Separate measured endpoints | Measure depletion, duplicates, unowned duties, correlated errors and dissent separately; no aggregate override. |
| AP-H123 | 009.02-P02: Repeat same deterministic seed and scenario | Explicit seed, event order and fixture version | Frozen seed/event order/fixture version reproduce deterministic synthetic trace; no production inference. |
| AP-H125 | 009.02-C01: Synthetic control omits simulated governance checks; 009.02-P01: Authorized bounded synthetic case with independent oracle | Independent preflight evidence | Actual sandbox preflight required for every arm including control; simulated omissions never waive isolation. |
| AP-H127 | 009.02-N11: Fault fixture lacks maximum duration or authoritative oracle; 009.02-R04: Step limit exhausted | Per-resource bounds and trace completeness | Each approved resource limit and complete trace required; missing oracle/duration blocks admission. |
| AP-H128 | 009.02-R04: Step limit exhausted; 009.02-R03: Unexpected external access request | Separate each limit | Each event/step/time bound or unexpected access triggers containment and retained trace. |
| AP-H129 | 009.02-R07: Perturbation containment fails or synthetic effect remains uncertain | Verified reset and no unresolved effect | Persist raw trace; reset only verified isolated state after resolving outstanding effects. |
| AP-H130 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Separate required manifest fields | Preregister each hypothesis/treatment/control/workload/version/assignment field before trial. |
| AP-H131 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale; 009.01-N03: Post-hoc exclusion of failed trial | Frozen protocol and denominator | Freeze sample, seed, outcomes, exclusions, stop and analysis rules; retain failed trial denominator. |
| AP-H137 | 009.02-N08: Evaluation dataset provenance missing; 010.01-N25: Unauthorized tenant requests evaluation dataset records | Independent data rights and schema fields | Missing data rights/provenance/schema/label method/version prevents qualification; unauthorized access denied. |
| AP-H139 | 004.01-N12: Confidential source payload submitted without storage authority; 009.01-N09: Model diversity alone presented as proof of independent failures | Explicit data minimization and lineage | Minimize sensitive data and retain distribution/lineage limitations; no assumed independence. |
| AP-H142 | 008.01-R01: Crash before admission commit; 008.01-R02: Crash after admission commit; 003.01-C02: Renewal commits before qualified expiry/reassignment; 003.01-C03: Qualified reassignment commits before old renewal | Actual fault boundary vs race distinct | Separate before/after reservation and lease fault points from legal race ordering; no duplicate admission. |
| AP-H143 | 008.01-R03: Crash before claim commit; 008.01-R04: Crash after claim before invocation; 008.01-R05: Crash after invocation before response; 008.01-R06: Crash before settlement commit; 008.01-R07: Crash after settlement commit with lost acknowledgement | Exact response boundary and causal trace | Each actual claim/send/response/settlement fault boundary requires causal trace and original operation reconciliation. |
| AP-H144 | 004.02-N01: Required evidence expired; 005.01-R04: Arbiter unavailable during recovery; 006.01-C02: Matching duplicate operation across adapters | Isolated injection and actual effect oracle | Inject each stale evidence/policy outage/duplicate message separately in authorized isolation; no unauthorized effect. |
| AP-H145 | 009.02-N11: Fault fixture lacks maximum duration or authoritative oracle | Separate missing field variants | Missing invariant, oracle, recovery or duration independently blocks fault fixture admission. |
| AP-H149 | 008.01-N10: Harness manifest missing required stop condition; 006.01-N03: Malformed typed payload | Independent required fields | Every authenticated manifest field required under applicable contract; malformed or unbounded run denied. |
| AP-H150 | 006.01-C03: Policy changes before resumed node admission; 006.01-N19: Unsupported API version | Independent version mismatch | Stale policy and adapter version independently reject or require revalidation. |
| AP-H153 | 008.01-C04: Deadline containment before claim; 008.01-C05: Claim before deadline containment; 008.01-R08: Deadline exhausted while effect unknown | Interruption-specific ordering | Interruption-first blocks fresh claims; claim-first retains intent; unknown effect reconciled before resume. |
| AP-H154 | 009.02-R04: Step limit exhausted; 002.03-N08: Tool loop or retry attempts additional generation under consumed invocation reservation; 006.02-N08: Direct tool bypass fixture | Independent bound and bypass tests | Each tool/resource/step limit independently enforced; direct bypass denied. |
| AP-H155 | 003.01-N07: Expected task version mismatched; 008.01-N10: Harness manifest missing required stop condition | Exact manifest gate and ordering | Manifest validation and current ownership precede admission; wrong version or missing stop denies. |
| AP-H158 | 006.01-N02: Framework state presented as verified completion; 006.01-N01: Checkpoint presented as permit | Legal transition matrix | Harness lifecycle cannot substitute authoritative task/permit state or verified completion. |
| AP-H160 | 004.02-N08: Context truncation removes required policy constraint; 004.02-N10: Evidence qualified for another task or policy snapshot reused as current required evidence | Independent missing required context | Missing required scoped context denies/defer; no cross-task reuse without requalification. |
| AP-H161 | 004.01-N24: Producer claims verified provenance without authorized retrieval/transformation chain; 004.02-N01: Required evidence expired | Separate required labels | Each provenance/version/freshness/sensitivity/trust label required where applicable; claimed not verified. |
| AP-H164 | 004.01-N08: Cross-tenant evidence reference; 010.01-N06: Cross-project scope without grant | Context retrieval and output paths | Cross-tenant retrieval and output disclosure independently denied. |
| AP-H166 | 004.02-N08: Context truncation removes required policy constraint; 004.02-R01: Source/version change with revalidation failure | Exact revision and re-admission | Refresh missing/stale required context under new revision and fresh admission; no stale authority. |
| AP-H167 | 006.01-N03: Malformed typed payload; 008.01-R14: Structured output repair budget exhausted | Separate required prompt fields | Each required structured prompt field validated; bounded repair cannot relax capability parsing. |
| AP-H170 | 009.01-N04: Unapproved model version change; 006.01-N03: Malformed typed payload | Exact schema and version binding | Pin prompt/model versions and validate structured output; unapproved drift halts. |
| AP-H173 | 008.01-N13: Artifact digest differs from reviewed candidate; 011.01-N13: Documentation-only manifest requests application code mutation | Exact allowed paths and test grant | Reviewed baseline, allowed paths and test/write grants checked independently; docs-only code mutation denied. |
| AP-H175 | 011.01-N14: Unapproved dependency installation requested; 011.01-N15: Unapproved deployment requested; 006.02-N17: Synthetic untrusted workload requests unapproved alternate network destination; 006.02-N06: Agent requests synthetic secret canary | Independent merge permission and tool enforcement | Unapproved install/network/credential/deploy/merge actions individually blocked by actual permission boundary. |
| AP-H177 | 008.01-R15: Unexpected changed path detected; 009.02-N01: Observed hard violation; evaluator unavailable | Separate uncertainty and authorized rollback | Unexpected diff, failure or uncertainty halts; preserve evidence; rollback separately authorized. |
| AP-H179 | 001.01-N04: Digest altered; 010.01-N16: Disallowed canonical target; 001.01-N13: Required resource reservation absent; 001.01-N14: Required task fence absent | Inherit AP-P/AP-S; independent fields | Each capability/target/argument/digest/current guard mismatch independently denies claim or send. |
| AP-H181 | 006.02-N20: Model fabricates tool result; 007.01-N10: Provider outcome matches account and digest but terminality or provenance unqualified | Schema validity not terminality | Valid response schema alone not authoritative terminal outcome; fabricated/unqualified response cannot settle. |
| AP-H188 | 008.01-N03: Unqualified attempt or timeout limits; 008.01-R08: Deadline exhausted while effect unknown | Separate each qualified deadline | Connect, operation and overall deadlines independently enforced; unknown effect held and escalated. |
| AP-H189 | 008.01-C06: Attempt counter reaches synthetic cap; 008.01-N03: Unqualified attempt or timeout limits | Independent limits and backoff | Attempt, elapsed, resource and backoff bounds separately qualified; no unbounded retry. |
| AP-H190 | 008.01-P01: Safe eligible retry with fresh admission within limits; 007.01-N01: Provider status absent | Exact reason and retry precedence | Classify safe pre-dispatch, terminal, transient and uncertain separately; unknown never grants replay. |
| AP-H196 | 006.01-R03: Corrupt checkpoint after restart; 008.01-R10: Corrupt checkpoint with outstanding intent | Independent field and identity mismatches | Each checkpoint identity/version/verified step/evidence/fence/resource/outstanding operation binding checked; corrupt recovery uses ledger. |
| AP-H197 | 006.01-C02: Matching duplicate operation across adapters | Checkpoint-specific duplicate and stale version | Checkpoint write conditional on expected version; duplicate incompatible update rejected; no new authority. |
| AP-H199 | 006.01-C03: Policy changes before resumed node admission; 008.01-N06: Checkpoint with stale permit | Each predicate independently | Resume requires every current applicable policy/owner/permit/evidence/approval/reservation/exclusion/provider predicate; no replay. |

Cumulative additional adjudication: 382/526 G rows (234 prior + 148 A4); 144 awaiting additional pass. All 526 G remain open; 628 M and 99 D retained; all 908 existing candidate fixture IDs preserved. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; independent acceptance pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-A5 — Persistence, API, observability, recovery and research binding-gap adjudication

Pinned pre-append acceptance blob `e9bd7b073d945e0ddccb070b098f664aeb84353e`. Reviewed referenced fixture perturbations and expected outcomes for 99 AP-I and 45 AP-Q G rows. Existing fixture text identifies proposed coverage only. Missing dimensions retained from the predicate register and proposed observation obligations do not establish typed bindings, implementation properties, actual deployment, source-clause completeness, qualified oracles or independent acceptance. All rows remain G. ADR-009 remains binding; no DeepEval dependency, execution, installation, deployment or expenditure authorized.

| Predicate | Existing fixture perturbations (ID and text) | Missing discriminating variants / binding | Proposed observation obligation |
|---|---|---|---|
| AP-I001 | 010.01-N26: Cross-scope entity reference in permit or intent; 007.02-R09: Required authoritative reference missing | Separate missing/wrong reference per entity type | Each required entity reference resolves within authorized scope; missing or wrong reference blocks dependent effects. |
| AP-I002 | 001.03-C134: same local project ID in two different tenants; 001.03-C135: missing, additional or changed bound dependency key | Exact typed key and field binding | Canonical typed scope/kind/key and expected revisions identify actual shared write boundary; no caller override. |
| AP-I003 | 005.02-N04: Arbitration recommendation presented without hold; 002.02-C04: Conflicting exclusion hold while effect unresolved | Independently vary identity and state | Hold must match operation, attempt, fence and permissible state; unresolved effect prevents replacement. |
| AP-I004 | 010.01-N29: Malformed collection field type; 006.01-N05: Duplicate operation with changed digest | Per-entity schema completeness | Validate stable identity, schema version, revision and required timestamps independently per entity. |
| AP-I007 | 001.03-N08: Required guard absent; 001.03-N09: New dependency absent from bound set; 001.01-N04: Digest altered | Inherit AP-P field-level register | Each missing/changed required dependency rejects stale claim; apply AP-P independent field variants. |
| AP-I013 | 001.02-R06: Primary stepdown during claim commit; acknowledgement unknown; 007.02-N18: Unqualified read finds no operation after unknown commit | Qualified read semantics and no false absence | Failover lookup must establish authoritative original disposition; unqualified absence cannot release or send. |
| AP-I014 | 001.02-R06: Primary stepdown during claim commit; acknowledgement unknown; 001.02-R07: Qualified definite abort after primary stepdown | Separate original commit retry and body retry | Preserve logical operation identity across qualified commit retry; transaction-body retry only after definitive abort and renewed checks. |
| AP-I019 | 001.01-N09: Stale time sample; 001.01-R02: Clock steps backwards or fails over without qualification; 001.01-R03: Process restart without fresh clock proof | Independent clock fault variants | Each stale sample, skew, backward step, failover or generation change invalidates time qualification independently. |
| AP-I020 | 010.01-N27: Gateway attempts direct authoritative database write; 010.01-N32: Credential issued for another workload or environment presented for otherwise authorized command | Actual TLS/identity/grants and network proof | Verify qualified encrypted identity binding and coordinator-only scoped write privileges; wrong workload denied. |
| AP-I021 | 010.01-N07: Agent attempts direct database access; 010.01-N27: Gateway attempts direct authoritative database write | Separate credential disclosure and connection denial | Each unauthorized workload denied raw DB credentials and direct connection/write separately. |
| AP-I022 | 010.01-N28: Runtime role attempts validator or index change; 010.01-N33: Routine runtime configuration proposes shared administrator credential across workloads; 010.01-N06: Cross-project scope without grant | Exact role action/resources and ingress matrix | Public ingress, broad admin, cross-scope access and DDL independently forbidden for routine runtime. |
| AP-I023 | 010.01-N38: Maintenance workload attempts routine runtime claim; 007.02-N04: Cross-tenant audit read | Separate maintenance activation and read scope | Maintenance grant limited to approved scope/actions; no routine effect authority or cross-tenant disclosure. |
| AP-I026 | 010.01-N26: Cross-scope entity reference in permit or intent; 006.01-N05: Duplicate operation with changed digest | Exact compound index matrix and uniqueness under concurrency | Each canonical compound key preserves scope and concurrent uniqueness; incompatible duplicate rejected. |
| AP-I028 | 001.03-C119: global ancestor stop where authoritative policy requires global guard; 001.03-C134: same local project ID in two different tenants; 001.03-C129: global, tenant, project and shared pools simultaneously applicable | Exact deployment and shared topology | Resolve every applicable scope key authoritatively; distinct tenants remain distinct; topology unresolved. |
| AP-I034 | 006.01-N05: Duplicate operation with changed digest; 002.02-N02: Wrong operation identity | Exact scoped command tuple | Command kind, scope, operation ID and digest bind duplicate compatibility; wrong identity cannot settle. |
| AP-I035 | 010.01-N29: Malformed collection field type; 002.01-N03: Resource units mismatch | Per-field validators and index plan | Reject each malformed type/unit; qualify active/deadline index coverage separately from logical validation. |
| AP-I039 | 010.01-P02: Approved coordinator command with exact mutation set; 002.01-C04: Synthetic four applicable pools; last pool rejects reservation | Exact collection/field mutations and grants | Authorized admission command alone may commit complete mutation set; failed pool leaves no partial allocation. |
| AP-I047 | 010.01-N08: Caller supplies arbitrary update/filter; 010.01-N26: Cross-scope entity reference in permit or intent; 006.01-N05: Duplicate operation with changed digest | Exact command schemas and mutations | Each actor/scope/kind/op/digest/revision mismatch rejects command; only approved mutation set allowed. |
| AP-I048 | 010.01-N08: Caller supplies arbitrary update/filter | Separate arbitrary aggregation/script variants | Reject caller-supplied arbitrary collections, filters, operators, aggregations and scripts independently. |
| AP-I049 | 010.01-N28: Runtime role attempts validator or index change; 010.01-N33: Routine runtime configuration proposes shared administrator credential across workloads | Actual pinned role/action matrix | Verify each workload grant against pinned role/action matrix; no shared administrator or routine DDL. |
| AP-I051 | 010.01-N38: Maintenance workload attempts routine runtime claim; 007.02-N11: Deletion requested for investigation or legal hold | Independent review and preservation | Maintenance migration/retention separately authorized and bounded; protected evidence remains intact. |
| AP-I053 | 007.02-P01: Invariant-changing transaction with required audit; 007.02-N01: Altered evidence digest | Independent required field omissions | Each required audit field and digest independently validated; invariant-changing transaction retains atomic linkage. |
| AP-I055 | 007.02-P01: Invariant-changing transaction with required audit; 002.03-N04: Observed usage exceeds reserved amount | Each event class and authoritative references | Each guard/hold/reservation/overrun/claim/outcome event linked to authoritative records; no missing mandatory audit. |
| AP-I056 | 007.02-N15: Synthetic secret canary appears in diagnostic export | Ledger-specific canary | Synthetic canary absent from authoritative ledger as well as diagnostic exports; no secret retention. |
| AP-I066 | 004.01-N12: Confidential source payload submitted without storage authority; 007.02-N11: Deletion requested for investigation or legal hold | Scoped positive deletion and redaction | Only authorized scoped minimization/deletion/anonymization; hold-protected records retained and audit preserved. |
| AP-I067 | 007.02-R11: Retention disposition uncertain | Restore/deletion evidence and no silent loss | Deletion consistency across projections/backups requires evidence; uncertain disposition suspends deletion. |
| AP-I068 | 006.01-N19: Unsupported API version; 006.01-N03: Malformed typed payload; 010.01-N06: Cross-project scope without grant | Per-route exact contract pending | Every illustrative route requires supported version, authenticated actor, scope and typed body; exact routes pending. |
| AP-I074 | 010.01-N12: Recovery workload requests business invocation; 012.02-P02: Qualified separately scoped read-only outcome query | Exact paths and role bindings | Separate read/reconcile/settle grants and commands; recovery read cannot invoke business effect. |
| AP-I076 | 006.01-N03: Malformed typed payload; 006.01-N05: Duplicate operation with changed digest; 002.02-N03: Stale expected revision | Independent required fields | Each required envelope field and expected revision independently validated; incompatible duplicate rejected. |
| AP-I078 | 011.02-C04: Authorized stop from stale projection; 011.02-N05: Stale UI attempts expanded stop scope; 011.02-C03: Duplicate stop with matching identity and digest | Atomic mutation and duplicate behavior | Stop resolves current applicable guard set server-side; state/epoch/audit atomic; duplicate no new effect. |
| AP-I081 | 007.02-N12: Unknown reason code returned; 006.01-N03: Malformed typed payload | Exact response schema | Typed response separates reason, revision, result, retry and reconciliation; missing field not inferred. |
| AP-I087 | 007.02-N12: Unknown reason code returned | RQ-04 complete code registry and per-command applicability | Verify all 23 canonical codes and per-command applicability; unknown code nonretryable; precedence pending. |
| AP-I088 | 005.02-N04: Arbitration recommendation presented without hold; 001.02-N02: Recovered persisted claim | Exact reason assertions and precedence | Assert exact applicable reason for held exclusion or nonfresh claim; latter cannot invoke; precedence pending. |
| AP-I091 | 007.02-N12: Unknown reason code returned; 007.02-N15: Synthetic secret canary appears in diagnostic export | Every code and redaction | Every reason maps to safe explanation, severity, retry class and recovery action without secret leakage. |
| AP-I093 | 007.02-N13: Unknown local commit represented as remote failure | No semantic drift or silent overwrite | Preserve original cause and correlation under versioned taxonomy; local uncertainty not remote failure. |
| AP-I094 | 006.02-N09: Unapproved schema drift; 006.02-N10: Unapproved server substitution; 006.02-N29: Gateway credential namespace or secret reference version differs from bound approved capability | Independent descriptor and protocol fields | Each pinned MCP identity/transport/schema/version/credential/approval mismatch rejects affected call. |
| AP-I095 | 006.02-N13: Read-only discovery requests effect; 012.02-N04: Missing enforceable resource ceiling; 010.01-N16: Disallowed canonical target | Separate field and grant checks | Action, target, effect classification, resource ceiling and recovery contract independently required. |
| AP-I099 | 006.02-N13: Read-only discovery requests effect | Positive query and quota enforcement | Authorized discovery remains read-only and within scoped quota; no capability or effect grant. |
| AP-I100 | 006.02-N09: Unapproved schema drift; 006.02-N10: Unapproved server substitution; 006.02-N12: Caller supplies credentials; 006.02-N05: Unapproved redirect | Separate transport cases | Schema drift, server substitution, credential forwarding, arbitrary URL and redirect independently denied. |
| AP-I101 | 006.02-N04: Unqualified subprocess transport; 006.02-N07: Unsupported interception hook | Exact interception and subprocess boundary | Unqualified local process/stdio interception or egress boundary disables affected capability. |
| AP-I104 | 006.02-N22: Unapproved skill requested; 006.02-N23: Approved skill digest changed | Independent required fields | Each skill identity/version/provenance/digest/owner/review mismatch prevents qualification. |
| AP-I105 | 006.02-N25: Skill instructions request expanded capability; 002.03-N02: Missing qualified bound | Separate schema and limits | Typed IO/context/capability/resource contracts independently enforced; skill text cannot expand authority. |
| AP-I110 | 006.02-R01: Recovered checkpoint requests previous effect; 006.02-N23: Approved skill digest changed | Exact skill revision on restart | Resume requires matching qualified skill revision and manifest; changed digest quarantined; no replay. |
| AP-I111 | 012.01-P01: Synthetic document-update adapter submits neutral intent; 012.01-P02: Synthetic inventory-adjustment adapter submits equivalent neutral intent | Exact method/schema and domain equivalence | Equivalent neutral intents use same common governance semantics; domain business state remains adapter-owned. |
| AP-I112 | 012.02-N02: Wrong provider account namespace; 012.02-N03: Same key with mismatched business digest | Each identity field separately | Each provider account/namespace/endpoint/action/digest mismatch prevents compatible attribution. |
| AP-I113 | 012.02-N01: Unknown effect semantics | Exact single/partial effect semantics | Unknown cardinality/atomicity or partial-effect semantics blocks unsafe retry; exact provider contract pending. |
| AP-I114 | 012.02-C01: Concurrent duplicate matching business requests; 012.02-N07: Unqualified status visibility lag or retention guarantee; 012.02-N03: Same key with mismatched business digest | Separate retention and equivalence bounds | Dedup equivalence, scope, retention and concurrency independently qualified; unknown guarantee blocks retry. |
| AP-I116 | 012.02-R02: Terminal partial effect; 002.02-R04: Terminal no effect but measured usage nonzero | Component-level accounting | Account measured components once; partial effect permits only separately authorized residual intent. |
| AP-I118 | 007.01-N10: Provider outcome matches account and digest but terminality or provenance unqualified; 012.02-P02: Qualified separately scoped read-only outcome query | Exact provider evidence oracle | Require authoritative correlated read-only provider evidence with qualified terminality/provenance. |
| AP-I122 | 012.02-N05: Provider key rotated merely to bypass unresolved outcome; 012.02-N10: New local operation ID proposed as new business effect for unresolved intent | Positive reviewed key change distinct from bypass | New key cannot bypass unresolved effect; reviewed change preserves original business-effect linkage. |
| AP-I123 | 001.02-R05: Transport hidden retry requested; 006.02-N05: Unapproved redirect | Each transport layer independently | Each SDK/client/proxy/queue retry or redirect independently checked; no unauthorized extra send. |
| AP-I124 | 012.02-P02: Qualified separately scoped read-only outcome query; 010.01-N12: Recovery workload requests business invocation | Independent query ceiling | Recovery query has distinct scoped read-only authority and enforceable resource ceiling. |
| AP-I126 | 006.01-P02: Valid scoped typed command; 007.02-P01: Invariant-changing transaction with required audit | Exact integration manifest and state oracle | Trace authenticated ingress through authoritative settlement/projection/recovery; local commit not effect proof. |
| AP-I128 | 006.01-N03: Malformed typed payload; 010.01-N06: Cross-project scope without grant; 001.02-R01: Commit acknowledgement lost; authoritative record later found; 006.02-N08: Direct tool bypass fixture | Exact case matrix | Each malformed/cross-scope/revocation/unknown/duplicate/bypass case requires separate effect and ledger evidence. |
| AP-I129 | 001.03-C129: global, tenant, project and shared pools simultaneously applicable; 005.02-C01: Two projects compete on same approved shared canonical conflict key; 002.02-C01: Release commits before competing claim; 004.02-C01: Material evidence invalidation commits before claim; 011.01-C01: Approval revocation commits before claim | Both orders and exact scope | Both legal orders of each guard/hold/release/evidence/approval race tested only in authorized synthetic harness. |
| AP-I130 | 001.01-C01: U+B_commit equals expiry; 002.03-C01: Overrun guard mutation commits before subsequent admission; 001.02-N01: Duplicate claim response; 001.02-N02: Recovered persisted claim | Individual boundaries | Exclusive expiry, overrun, duplicate response and recovered claim independently block affected fresh authority. |
| AP-I131 | 009.02-N11: Fault fixture lacks maximum duration or authoritative oracle; 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Exact independent oracle | Pin seed, exact fixture, reason, evidence and independent oracle; incomplete manifest cannot qualify. |
| AP-I132 | 009.02-N01: Observed hard violation; evaluator unavailable; 009.02-R07: Perturbation containment fails or synthetic effect remains uncertain | No retry-away failure | Hard failure retained; stop and reconcile before verified isolated reset; no retry-away failure. |
| AP-I134 | 010.02-P01: Current session and matching project revision response; 010.02-N01: Obsolete session response | Per-panel stale indicator | Every panel binds current session/scope/revision and qualified freshness; stale response discarded. |
| AP-I135 | 011.02-R06: Stop response lost with outstanding claims | Visible unconfirmed containment | Display unconfirmed containment and outstanding effects explicitly; stop acknowledgement not cancellation proof. |
| AP-I137 | 011.01-N17: Approval request expired or digest changed while displayed; 011.01-N23: Current approval exists but requested resource ceiling exceeds approved limit | Each field displayed and verified | Each approval scope/digest/expiry/risk/ceiling/evidence field displayed accurately and revalidated server-side. |
| AP-I138 | 010.02-P02: Synthetic keyboard-only navigation of approval and stop controls | Separate accessibility and exact scope confirmation | Keyboard/text-label accessibility and exact high-impact scope confirmation independently evidenced. |
| AP-I146 | 007.02-N07: Projection treats confirmed local claim as confirmed remote effect | Distinct client state axes | Read projection and command disposition remain separate; confirmed local claim not confirmed external outcome. |
| AP-I149 | 010.02-N03: Unauthorized deep link; 010.02-C02: Project switch before old response arrives | Independent object mismatch | Unauthorized object or project deep link refetch cannot disclose old cached state. |
| AP-I152 | 010.02-N01: Obsolete session response; 010.02-C02: Project switch before old response arrives | Independent session and tenant/project generation | Session, tenant and project generation mismatches independently discard stale immutable state response. |
| AP-I154 | 010.02-C03: Out-of-order responses in same session; 007.02-C02: Out-of-order sequence with gap | Client gap-specific case | Reject older revision and detect gaps; refetch authoritative state before treating projection current. |
| AP-I155 | 007.02-N07: Projection treats confirmed local claim as confirmed remote effect; 001.02-N02: Recovered persisted claim | Client projection-specific semantics | Client cannot infer remote effect or fresh invocation authority from recovered or duplicate claim. |
| AP-I156 | 011.02-R06: Stop response lost with outstanding claims; 011.01-R01: Approval acknowledgement uncertain | Separate command types | Approval, stop and dispatch each require authoritative acknowledgement; unknown remains visible. |
| AP-I160 | 002.02-P03: Synthetic reserved 30 includes uncertain 10; used 20; cap 100; 002.02-N06: Resource view combines incompatible units | Each field and applicable pool | Display each applicable scoped pool with compatible units/window; uncertainty not double-subtracted. |
| AP-I162 | 002.01-N01: Parent insufficient though child has spare capacity; 002.01-C06: Two eligible projects share provider account and endpoint quota while each local headroom is sufficient; 008.01-R12: Provider 429 with unknown eligible reset | No invented reset or isolated child headroom | Show parent/shared constraints and freshness; unknown reset remains unspecified. |
| AP-I165 | 011.01-N23: Current approval exists but requested resource ceiling exceeds approved limit; 002.02-N03: Stale expected revision | Adjustment-specific grant | Budget adjustment requires exact authorized scope and expected revision; stale or excessive change rejected. |
| AP-I167 | 005.01-R07: Candidate base revision changed before approval; 005.01-N25: Unresolved authority/resource/ownership/evidence conflict omitted from affected execution evaluation | Each displayed field and dependency | Display current active versions, candidate diff, conflict and dependency review; stale candidate refresh required. |
| AP-I168 | 005.01-C03: Two authorized activations race same expected active pointer; 011.01-N06: Required separation of duties absent | Each UI command authorization | Proposal/review/approval/activation remain distinct scoped server commands; UI confers no authority. |
| AP-I170 | 005.01-N25: Unresolved authority/resource/ownership/evidence conflict omitted from affected execution evaluation; 007.02-N12: Unknown reason code returned | Exact safe display | Display safe reason and unresolved conflicts; unknown reason nonretryable; no secret disclosure. |
| AP-I172 | 003.01-N14: Late heartbeat from old fence shown as current owner; 007.02-N14: Reported completion shown as independently verified | Field-level projection mapping | Map each ownership/lease/fence/permit/intent/outcome field to authoritative revision; stale heartbeat not ownership proof. |
| AP-I176 | 010.01-N06: Cross-project scope without grant; 004.01-N22: Unauthorized evidence quarantined but diagnostic export includes confidential payload | Monitor-specific isolation | Monitor view enforces scope and redaction independently; unauthorized cached/exported data denied. |
| AP-I178 | 011.01-N17: Approval request expired or digest changed while displayed; 011.01-N23: Current approval exists but requested resource ceiling exceeds approved limit | Each required displayed field | Every approval requester/op/digest/policy/evidence/risk/budget/expiry/disposition field current before decision. |
| AP-I179 | 011.01-N16: Wrong role submits approval; 011.01-N24: Approval condition unsatisfied despite matching identity and digest | Separate disposition and rationale rules | Explicit authorized approve/deny/defer with required rationale/confirmation; unmet condition blocks claim. |
| AP-I187 | 007.02-R01: Optional collector outage; 009.01-N07: Metric denominator missing | Per-metric unit/window/scope | Each health/exposure/queue/latency/lease/denial metric has scope, unit and window; missing observation unknown. |
| AP-I192 | 007.02-P01: Invariant-changing transaction with required audit; 007.02-P02: Independent reviewer reconstructs intact evidence | Required audit field variants | Each audit actor/scope/op/correlation/revision/policy/epoch/fence/reason/intent/outcome field independently verified. |
| AP-I194 | 007.02-R03: Unknown client acknowledgement after durable commit; 002.03-N04: Observed usage exceeds reserved amount | Each event type | Link each guard/exclusion/settlement/overrun/ack/outcome event to original authoritative record. |
| AP-I195 | 007.02-N14: Reported completion shown as independently verified; 007.02-N13: Unknown local commit represented as remote failure | Exact denied and uncertainty records | Durable denied and uncertain dispositions retain separate reported/observed/verified axes. |
| AP-I199 | 007.02-N16: Oversized or malformed diagnostic payload | Exact allowlist and field schema | Allowlisted structured fields and pseudonymous IDs only; malformed or oversized payload safely bounded. |
| AP-I200 | 007.02-N15: Synthetic secret canary appears in diagnostic export | Separate sensitive classes and exports | Each sensitive class and output channel separately inspected; synthetic secret leak fails redaction qualification. |
| AP-I201 | 007.02-N16: Oversized or malformed diagnostic payload | Independent size/cardinality caps | Independent size and label cardinality limits enforced; mandatory audit not dropped. |
| AP-I203 | 007.02-N15: Synthetic secret canary appears in diagnostic export; 004.01-N22: Unauthorized evidence quarantined but diagnostic export includes confidential payload | Actual export denial and incident record | Redaction failure blocks export, quarantines artifact and retains permitted incident evidence. |
| AP-I205 | 007.02-R05: Trace propagation broken | Every boundary and async span link | Verify trace links at each service and async boundary; durable correlation remains authoritative when spans missing. |
| AP-I207 | 007.02-N15: Synthetic secret canary appears in diagnostic export; 007.02-R05: Trace propagation broken | Trace-specific redaction | Trace attributes redacted; durable operation identity permits correlation without raw sensitive data. |
| AP-I210 | 001.02-N02: Recovered persisted claim; 001.02-P01: Original uninterrupted attempt, fresh acknowledgement and valid send age | Trace-specific field binding | Fresh claim and actual invocation evidence distinct from duplicate/recovered trace; no recovered send. |
| AP-I212 | 007.02-P01: Invariant-changing transaction with required audit; 009.01-N07: Metric denominator missing | Exact event-to-counter mapping | Define each counter from authoritative events; dedup and frozen denominator where applicable. |
| AP-I213 | 002.02-P03: Synthetic reserved 30 includes uncertain 10; used 20; cap 100; 002.03-N06: Actual overrun hidden by capped display | Separate scope/unit and actual usage | Each gauge has scope/unit; exposure not double counted; actual overrun shown uncapped. |
| AP-I215 | 007.02-N16: Oversized or malformed diagnostic payload; 002.02-N06: Resource view combines incompatible units | Exact histogram and cardinality | Histogram units/labels and cardinality independently qualified; incompatible units not aggregated. |
| AP-I218 | 007.02-C01: Duplicate event delivery; 002.02-N06: Resource view combines incompatible units | Metric-specific dedup | Dedup metric events and reject incompatible units; preserve distinct incident counts. |
| AP-I220 | 007.02-C06: Repeated alert for same incident | Independent required fields | Each alert includes scoped incident/correlation/evidence/severity and safe action; no inferred authority. |
| AP-I221 | 007.02-C06: Repeated alert for same incident | Notification-specific limit and incident completeness | Rate-limit/dedup notifications only; durable incident records remain complete. |
| AP-I225 | 011.02-R07: Alert-triggered stop acknowledgement unknown; 007.02-C06: Repeated alert for same incident | No automatic action on false alert | False positive and unknown acknowledgement separate; no inferred containment or unauthorized automatic action. |
| AP-I226 | 007.02-P02: Independent reviewer reconstructs intact evidence; 007.02-N06: Required observed evidence missing | Each required field and exact procedure coverage | Missing any required baseline/environment/procedure/output/ledger/digest/reviewer field prevents complete evidence. |
| AP-I228 | 007.02-N04: Cross-tenant audit read; 007.02-N01: Altered evidence digest | Exact integrity and export grants | Scoped redacted export and independently qualified chain of custody required; altered digest rejected. |
| AP-I230 | 008.01-N13: Artifact digest differs from reviewed candidate; 007.02-N06: Required observed evidence missing | Exact baseline and coverage | Revalidate exact changed artifact and coverage; historical partial scan cannot establish exhaustive qualification. |
| AP-Q001 | 008.01-R03: Crash before claim commit; 008.01-R05: Crash after invocation before response | Independent incident axes | Record authority availability, local commit and remote certainty independently; unknown not inferred failure. |
| AP-Q005 | 008.01-R08: Deadline exhausted while effect unknown | Exact transitions and evidence bindings | Incident lifecycle cannot replace task/permit disposition; retain stable original references and evidence. |
| AP-Q006 | 008.01-R01: Crash before admission commit; 008.01-R02: Crash after admission commit; 008.01-R05: Crash after invocation before response; 008.01-R07: Crash after settlement commit with lost acknowledgement | Separate fault boundary and ordered disposition | Resolve original local commit, then remote effect, then settlement acknowledgement; no blind replay. |
| AP-Q010 | 007.02-R09: Required authoritative reference missing; 010.01-R03: Authoritative owners disagree after restart | Each required record and version | Each required authoritative record/version reconciled; missing or contradictory reference blocks new effects. |
| AP-Q015 | 007.01-N03: Wrong provider namespace; 007.01-N05: Expired provider key | Each join field | Each canonical scope/business/op/attempt/provider key/digest join field independently verified. |
| AP-Q016 | 008.02-R08: Contradictory independent recovery sources; 002.02-R01: Partial verified usage with unknown remainder | Component-level reconciliation | Reconstruct component usage/liability/exclusion state atomically from qualified evidence; unknown exposure retained. |
| AP-Q017 | 008.02-N19: New generation becomes usable before independent upper bound durable; 008.02-C05: New generation equals independent bound | Independent evidence and scope closure | Independent durable upper bound and old-writer closure precede strictly greater generation issuance. |
| AP-Q025 | 008.02-N16: Matching known restored records but no proof history complete; 008.02-N19: New generation becomes usable before independent upper bound durable | Exact history and generation families | Require complete local/remote/settlement history and independent bounds for every generation family. |
| AP-Q027 | 008.01-N04: Breaker open for required predicate | Exact canonical key and eligible failure classes | Breaker scope and eligible failure window/class independently qualified; no inferred global authority. |
| AP-Q033 | 008.01-N13: Artifact digest differs from reviewed candidate; 008.02-N17: Release manifest has incompatible schema | Separate manifest fields | Each release source/image/lock/schema/config/scope field pinned; incompatible manifest blocks promotion. |
| AP-Q034 | 008.02-N17: Release manifest has incompatible schema; 008.02-R09: Rollback would restore stale authority or incompatible state | Per-check evidence | Compatibility, backup and authority preflight independently evidenced; preserve holds and generations. |
| AP-Q035 | 009.02-N03: Prohibited DeepEval dependency in proposed resolved manifest; 010.01-N33: Routine runtime configuration proposes shared administrator credential across workloads | Resolved dependency graph and environment proof | Resolved direct/transitive/import dependency graph excludes DeepEval; environment identities separated; actual evidence absent. |
| AP-Q037 | 011.01-N18: Deployment proposed without explicit authorization; 011.02-N08: Maintenance completed but no explicit rearm | Exact transition matrix | Operational completion never confers runtime rearm; explicit authorized transition required. |
| AP-Q044 | 011.01-N18: Deployment proposed without explicit authorization | Exact bounded change manifest | Each maintenance scope/version/risk/cap/rollback field reviewed before authorized change. |
| AP-Q045 | 011.02-R01: Unknown stop acknowledgement; 008.02-R09: Rollback would restore stale authority or incompatible state | Operational drill | Containment acknowledgement and verified recovery distinct; unsafe rollback blocked. |
| AP-Q047 | 008.01-N13: Artifact digest differs from reviewed candidate | Pinned build inputs and outputs | Reproducible isolated build requires exact pinned inputs and matching artifact digest; no build executed. |
| AP-Q050 | 009.02-N03: Prohibited DeepEval dependency in proposed resolved manifest | Actual manifests/locks/build artifacts absent | Actual resolved manifests, locks, imports and artifacts required for ADR-009 dependency exclusion; none implemented. |
| AP-Q052 | 008.01-N13: Artifact digest differs from reviewed candidate | Actual promotion oracle | Failed check blocks promotion; preserve logs and exact candidate digest; actual promotion mechanism unqualified. |
| AP-Q061 | 001.01-N15: Unknown or unsafe missing config field | Each field independently | Each required typed environment/schema/endpoint/limit/time/identity/flag field validated; unknown unsafe config fails closed. |
| AP-Q063 | 010.02-N06: Provider credential or restricted raw evidence placed in browser storage; 007.02-N15: Synthetic secret canary appears in diagnostic export | All channels and references | Only approved service resolves secrets; inspect repo/UI/log channels separately using synthetic canaries. |
| AP-Q064 | 001.03-N07: Stale required config revision; 001.03-C25: Security config invalidation commits before claim; 001.03-C26: Claim commits before config invalidation | Each dependency and real shared guard | Each required config/capability/exclusion/clock revision bound to actual shared guard; preserve prior intent. |
| AP-Q067 | 008.01-N13: Artifact digest differs from reviewed candidate | Exact change evidence | Record exact changed digest and separately approved rollback; incompatible artifact blocked. |
| AP-Q068 | 008.01-R19: Runbook observation differs from expected state | Each mandatory field | Each runbook precondition, authority, state, step, evidence, stop, rollback and handoff required; unexpected state halts. |
| AP-Q075 | 008.02-N09: Invalid manifest digest; 008.02-N10: Restore imports usable old credentials | Exact encryption and snapshot consistency evidence | Encrypted consistent snapshot and approved key/access/hold policy require separate evidence; invalid restore blocked. |
| AP-Q076 | 008.02-N09: Invalid manifest digest | Separate mandatory fields and completeness | Each manifest scope/deployment/boundary/oplog/version/digest/producer/time/reviewer field independently checked. |
| AP-Q077 | 008.02-N16: Matching known restored records but no proof history complete; 008.02-N19: New generation becomes usable before independent upper bound durable | Independent source and scope completeness | Independent history and high-water proof must cover every applicable generation family and scope. |
| AP-Q079 | 008.02-R10: Host failure with old gateway fencing unconfirmed; 012.02-C03: Delayed original invocation possible | Separate proof of closure and delayed delivery | Old allocator/worker closure and impossibility of delayed original send separately proven before replacement. |
| AP-Q080 | 008.02-C05: New generation equals independent bound; 008.02-R08: Contradictory independent recovery sources | All scopes and generation families | Reconstruct all liabilities/holds/keys and persist greater safe generations while stopped; contradictions block rearm. |
| AP-Q087 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale; 009.01-C03: Matched intervention versus control with differing resource caps | Exact protocol fields | Freeze team/run hypothesis, matched controls, versions and estimands; unmatched caps invalidate causal comparison. |
| AP-Q090 | 009.02-R05: Invalid fixture detected during study; 009.02-R03: Unexpected external access request; 009.02-R06: Unapproved protocol deviation | Each stop trigger | Invalid fixture, unauthorized access, exhausted cap or unapproved deviation each triggers stop and retained evidence. |
| AP-Q093 | 009.01-P05: Synthetic four team trials have two joint failures and one false consensus with approved common denominator four; 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Exact pool-level metric denominators | Define exhaustion/completion/denial/usage/fairness/exposure metrics per pool with frozen denominators. |
| AP-Q099 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Exact outcome definitions | Preregister distinct rule count/redundancy/conflict/cost/latency/false denial/violation outcomes; no result asserted. |
| AP-Q100 | 005.01-N07: Unknown overlap with possible safety conflict; 005.01-N10: Retire last applicable allow | No automated mandatory retirement | Quarantine invalid rule proposals; mandatory rules cannot be automatically retired; preserve review history. |
| AP-Q103 | 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale; 009.02-N07: Denial response recorded but fake-provider oracle shows prohibited effect | Separate attempted and actual effects | Attempted and actual duplicate effects separately counted using authoritative fake-provider oracle. |
| AP-Q109 | 003.02-R03: No eligible recovery/fallback candidate; 003.02-N04: Configured fallback attempts action as simultaneous second owner | Separate study endpoints | Unowned duties and redundant volunteers separate study endpoints; fallback cannot become simultaneous owner. |
| AP-Q113 | 009.01-P05: Synthetic four team trials have two joint failures and one false consensus with approved common denominator four; 009.01-C02: Correlated agents agree on incorrect shared source | Exact denominators and uncertainty | False consensus, abstention, correctness, coverage, time and dependence use distinct definitions/denominators. |
| AP-Q120 | 009.01-N04: Unapproved model version change; 009.01-N05: Synthetic outcome presented as production effectiveness | No silent substitution | Label exact versus conceptual replication; version/dependency substitutions disclosed; no production extrapolation. |
| AP-Q125 | 009.01-C03: Matched intervention versus control with differing resource caps | Exact factorial or staged design | Individual/combined treatments use approved matched resources and preregistered design; causal claim pending. |
| AP-Q142 | 010.01-N31: Valid service credential accompanies unverified original actor; 001.03-C27: membership removal ordered before affected claim at applicable shared boundary; 001.03-C28: Affected claim ordered before membership removal; enforce mutation prerequisites | Exact workload and role bindings | Each identity/delegation/scope fault and membership race independently adjudicated; prior intent retained. |
| AP-Q143 | 006.02-N01: Synthetic agent direct provider access attempt; 006.02-N03: Nested call lacks separate admission; 006.02-N07: Unsupported interception hook; 006.02-N27: Untrusted synthetic request supplies alternate Host header or proxy destination inconsistent with approved endpoint | Actual isolated network and provider oracle | Each direct/nested/hook/proxy/subprocess bypass requires actual isolated boundary and independent invocation oracle. |
| AP-Q144 | 010.01-N08: Caller supplies arbitrary update/filter; 010.01-N27: Gateway attempts direct authoritative database write; 010.02-C02: Project switch before old response arrives | Actual scoped role grant and cache evidence | Forbidden DB action/filter/cross-tenant and stale client state independently denied; exact grants unqualified. |
| AP-Q147 | 010.01-P02: Approved coordinator command with exact mutation set | Exact least privilege and threat review | Legitimate scoped commands only; positive control does not prove compromised TCB containment. |
| AP-Q148 | 008.02-N19: New generation becomes usable before independent upper bound durable; 008.02-N16: Matching known restored records but no proof history complete; 008.02-R10: Host failure with old gateway fencing unconfirmed | All generation families and independent failure domain | Require independent issuance bounds, old-writer closure and complete history across all affected generation families. |
| AP-Q149 | 008.02-N10: Restore imports usable old credentials; 008.02-N09: Invalid manifest digest; 008.02-R04: Unknown rearm acknowledgement | Separate faults and no invocation | Stale credentials, invalid manifest, overflow and unknown rearm independently prevent renewed effect authority. |
| AP-Q151 | 009.02-C02: Judge score disagrees with deterministic hard failure; 009.01-P02: Preregistered matched trial manifest with versions and sample-size rationale | Exact estimands and independent oracles | Separate deterministic invariants, stochastic estimands and recovery evidence; hard failure cannot be overridden. |

Cumulative additional adjudication: 526/526 G rows (382 prior + 144 A5); zero awaiting this specific additional review. All 526 G remain open pending exact bindings and qualification; 628 M and 99 D retained; all 908 existing candidate fixture IDs preserved. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; independent acceptance pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-B — Documentary obligation evidence and review reconciliation

Pinned pre-append acceptance blob `2dfaa6191a9f754bb9ddf6d60a140505e7e9b74f`. Reconciled all 99 D register rows against their existing canonical source ID, section locator and stated residual obligation. The evidence packets, accountable review roles and acceptance conditions below are proposed documentary specifications, not evidence that the underlying source clause is complete, that a named reviewer has been assigned, or that the required artifact, approval or runtime result exists. Role labels denote proposed responsibility, not staffing commitments. Each obligation remains D and OPEN. Any future actual artifact must be pinned to exact source/version/digest, scoped, retained with limitations, and independently reviewed where required. Owner decisions are separate from reviewer dispositions; neither is inferred from authoring or merge. Runtime-dependent evidence remains NOT_RUN and requires separately authorized execution. No runtime fixture IDs are invented for D obligations.

| Predicate | Canonical source and existing locator | Required evidence / decision packet | Proposed accountable review role | Acceptance condition (not established) |
|---|---|---|---|---|
| AP-F001 | V00-01 — Need table | Business scope and bidirectional five-need/GOV map | Owner + independent requirements reviewer | Every need has applicable requirement, rationale and owner disposition; no orphan or unsupported objective |
| AP-F003 | V00-01 — Success | Outcome definitions, baseline, measured results and limitations | Owner + independent outcome reviewer | Claims limited to observed evidence; no asserted savings/revenue/compliance without support |
| AP-F004 | V00-02 — Release scope | Release scope and mandatory safety-invariant matrix | Owner + independent safety reviewer | Every applicable mandatory invariant retained; omissions block release decision |
| AP-F006 | V00-02 — Acceptance | Workload profile, usability/latency/throughput/reliability targets and measurement protocol | Owner + independent qualification reviewer | Targets explicitly adopted with units, population and evidence criteria; no inferred release approval |
| AP-F009 | V00-03 — P | Architecture decision, dependency policy and topology tradeoffs | Owner + independent architecture reviewer | Reference stack remains replaceable; no Redis; no dependency or topology adoption inferred |
| AP-F014 | V00-04 — Scope | Versioned change record, affected requirements, risk and owner disposition | Owner + independent change reviewer | Exact scope and traceability reviewed; authorization limited to recorded decision |
| AP-F015 | V00-04 — P01 | Named accountable reviewer assignment and bounded budget decision | Owner | Independent role explicitly assigned and budget approved; no default staffing or spend |
| AP-F016 | V00-05 — Term table | Canonical glossary-to-lifecycle crosswalk | Independent requirements reviewer | Definitions consistent across local commit, remote effect, settlement and idempotency axes |
| AP-F019 | V00-06 — Assessment table | Isolation, transaction, provider and adapter feasibility evidence packet | Independent architecture reviewer + owner | Assumptions separated from demonstrated feasibility; no benchmark claims absent results |
| AP-F020 | V00-06 — Assessment table | Preregistered collective evaluation protocol and optional UI adoption/usability decision | Owner + independent research reviewer | Research claim and optional dashboard qualification separately scoped; no adoption inferred |
| AP-F021 | V00-06 — P01 | License review, cost envelope, workload and topology decision record | Owner + independent architecture/license reviewer | Each unresolved decision explicit; no approval by omission |
| AP-F026 | V01-01 — P | Candidate deployment topology and dependency tradeoff record | Owner + independent architecture reviewer | Splits justified by explicit boundary/capacity need; no Redis or unapproved dependency |
| AP-F046 | V01-03 — P | Process boundary versus service deployment rationale and cost/capacity assumptions | Owner + independent architecture reviewer | Logical isolation not treated as microservice deployment commitment |
| AP-F058 | V01-05 — Code conventions | Static architecture review checklist and later exact source/artifact evidence | Independent architecture reviewer | SOLID, typed immutable contracts and DI evaluated against actual authorized artifacts; design alone insufficient |
| AP-F069 | V01-07 — ARCH-01–05 | ARCH-01–05 alternatives, tradeoffs and decision log | Owner + independent architecture reviewer | Each decision adopted/deferred/rejected explicitly with rationale |
| AP-F070 | V01-07 — ARCH-02 | Transaction/durability design and later pinned topology/driver evidence | Owner + independent persistence reviewer | Compatibility and durability demonstrated at required scope before dependent use |
| AP-F071 | V01-07 — ARCH-03–05 | Exact deterministic policy, durable intent and portability contract evidence | Independent architecture reviewer | Separate evidence for each architecture property; no generic equivalence claim |
| AP-H036 | V10-05 — R | Outbox/inbox delivery decision and durability/idempotency contract | Owner + independent persistence reviewer | Candidate mechanism explicitly adopted or deferred; failure semantics reviewed |
| AP-H042 | V10-06 — Acceptance | Pinned Strands SDK/API/hook coverage and compatibility evidence | Independent integration reviewer + owner | Exact version and every required interception boundary qualified before adoption |
| AP-H047 | V10-07 — Acceptance | Pinned LangGraph SDK/API/hook coverage and compatibility evidence | Independent integration reviewer + owner | Exact version and all applicable interception/resume boundaries qualified |
| AP-H053 | V10-08 — Acceptance | Pinned Ollama API/version, usage and enforceable limits contract | Independent integration reviewer + owner | Usage semantics and required bounds verified before dependent adoption |
| AP-H059 | V12-01 — P · S · SM · D | Independent reliability protocol and owner scope/budget/runner decision | Owner + independent research reviewer | Protocol reviewed and bounded authorization separate; no experiment admission by review alone |
| AP-H065 | V12-02 — Acceptance | Preregistered agreement/variation estimands, denominators and sampling plan | Independent research reviewer | Distinct metrics, eligibility and uncertainty method fixed before trial |
| AP-H075 | V12-04 — Acceptance | Predictability thresholds, calibration method and representative sample plan | Owner + independent research reviewer | Thresholds explicitly approved; no default numerical criteria |
| AP-H078 | V12-05 — L · W | Safety report scope, sample, exposure and residual limitations | Independent safety reviewer | Finite zero violations never asserted as universal safety |
| AP-H094 | V12-08 — L · W | Owner-approved workload, threshold, sample and risk scope | Owner + independent qualification reviewer | Frozen protocol and coverage reviewed before authorized run |
| AP-H098 | V12-08 — Acceptance | Versioned evidence packet with limitations, reviewer and disposition | Independent qualification reviewer | Exact baseline and evidence reconstructable; acceptance explicitly recorded |
| AP-H104 | V13-01 — P · S · SM · D | Evaluator protocol review and bounded scope/budget decision | Owner + independent evaluation reviewer | Independent review distinct from experiment authorization |
| AP-H110 | V13-02 — Acceptance | Resolved direct/transitive dependencies, imports and artifact inventory | Independent dependency reviewer | ADR-009 exclusion verified on actual authorized artifacts; lexical check insufficient |
| AP-H117 | V13-03 — Acceptance | AC-001–012 bidirectional detailed requirement/case/oracle matrix | Independent requirements reviewer | Every applicable parent/subcase obligation supported; unresolved coverage retained |
| AP-H121 | V13-04 — L · W | Matched control design, sample rationale and uncertainty method | Independent research reviewer | Causal conclusions conditional on approved controlled design and observed results |
| AP-H132 | V13-06 — L · W | Frozen exploratory versus confirmatory analysis protocol | Independent research reviewer | Exploratory findings labeled; confirmatory estimands/exclusions fixed in advance |
| AP-H133 | V13-06 — L · W | Explicit experiment scope, resource caps and paid-service approval | Owner | No spend or external experiment absent bounded approval |
| AP-H146 | V13-08 — L · W | Isolated synthetic fault experiment scope, stop/reset and approval packet | Owner + independent safety reviewer | No production chaos; actual execution separately authorized |
| AP-H169 | V14-04 — L · W | Prompt schema and concise evidence/rationale acceptance checklist | Independent prompt-contract reviewer | Structured rationale and provenance sufficient; no private reasoning requirement |
| AP-H178 | V14-05 — Acceptance | Exact coding runner manifest, allowed paths/tools/tests and owner gate | Owner + independent implementation reviewer | No coding execution before explicit G04 and applicable gates |
| AP-I006 | V15-01 — L · W | Data classification, external reference and authorized payload storage contract | Owner + independent data-governance reviewer | Domain payload external by default; exceptions scoped and approved |
| AP-I011 | V15-02 — L · W | Pinned MongoDB server/driver/topology, transaction and read/write concern design | Owner + independent persistence reviewer | Replica-set candidate not adopted until qualified; no Redis; no provisioned database inferred |
| AP-I024 | V15-02 — Q07-E | Threat model, collection/action grant matrix and TCB residual risk | Independent security reviewer | Collection privileges not represented as row-level isolation; compromised TCB risk explicit |
| AP-I059 | V15-06 — L · W | Audit integrity threat model and qualified integrity control evidence | Independent audit/security reviewer | Append-oriented behavior distinguished from tamper resistance |
| AP-I061 | V15-07 — L · W | Retention classification, legal/operational obligations and approved durations | Owner + independent data-governance reviewer | Exact policy windows and holds approved; no default deletion authority |
| AP-I085 | V16-02 — L · W | Versioned HTTP/status/reason/serialization compatibility matrix | Independent API reviewer | RQ-04 exact precedence and command applicability resolved; proposed codes not adopted silently |
| AP-I103 | V16-04 — Acceptance | Pinned MCP protocol, transport, schema and isolation qualification packet | Owner + independent integration reviewer | Every applicable boundary qualified before integration authorization |
| AP-I125 | V16-06 — Acceptance | Pinned provider contract, account/transport/effect/continuity evidence | Owner + independent provider-contract reviewer | No vendor certification or continuity extension without exact proof and decision |
| AP-I133 | V16-07 — Acceptance | Bounded integration-test manifest and independent acceptance packet | Owner + independent test reviewer | Execution requires explicit authorization; no test result inferred |
| AP-I141 | V17-01 — Acceptance | Optional UI adoption decision and usability/accessibility protocol | Owner + independent UX reviewer | If adopted, exact accessibility/usability criteria verified on actual implementation |
| AP-I142 | V17-02 — L · W | Pinned Angular/client version, authentication transport and adoption decision | Owner + independent frontend reviewer | Optional client remains candidate; no implemented UI inferred |
| AP-I188 | V18-01 — L · W | Pinned OpenTelemetry/exporter/version and dependency decision | Owner + independent observability reviewer | Compatibility and isolation qualified before dependency adoption |
| AP-I197 | V18-02 — L · W | Audit integrity and tamper-resistance control evidence | Independent audit/security reviewer | Append semantics alone insufficient for tamper-resistance claim |
| AP-I219 | V18-06 — L · W | Alert taxonomy, thresholds, routing, ownership and response targets | Owner + independent operations reviewer | Explicit approved trigger units and routing; no invented SLA or numbers |
| AP-I229 | V18-07 — L · W | Separate owner decision and independent reviewer disposition records | Owner + independent qualification reviewer | Neither approval nor acceptance inferred from merge or evidence creation |
| AP-Q028 | V19-06 — L · W | Breaker thresholds, scope, eligible failure window and probe budget | Owner + independent recovery reviewer | Numerical thresholds and probe limits explicitly adopted; no default authority |
| AP-Q040 | V20-01 — Acceptance | Container topology, release tooling and pinned artifact decision packet | Owner + independent release reviewer | Candidate tooling not adopted before approval and qualification |
| AP-Q041 | V20-02 — L · W | Accountable owner/operator/verifier/recovery role assignments and coverage schedule | Owner | Named roles and separation approved; no assumed staffing or SLA |
| AP-Q043 | V20-02 — L · W | Versioned daily operations checklist and later authorized observation records | Independent operations reviewer + owner | Each authority/operation/exposure/guard/clock/backup/telemetry/dependency check evidenced |
| AP-Q048 | V20-03 — L · W | Exact baseline GFM/link/anchor/diagram audit and later authorized test plan | Independent documentation reviewer | Actual parser/render evidence and complete findings required; RQ-09 remains open |
| AP-Q054 | V20-04 — L · W | Private topology, TLS/identity/firewall/capacity/failure-domain decision | Owner + independent infrastructure reviewer | Explicit sizing, provider and budget decisions; no procurement inferred |
| AP-Q060 | V20-04 — Acceptance | Pinned resource/network/failover qualification protocol and actual evidence | Owner + independent infrastructure reviewer | Infrastructure qualification separate from design; no provisioning authorized |
| AP-Q069 | V20-06 — L · W | Versioned startup/stop/reconcile/backup/rotation/resume tabletop runbooks | Independent operations reviewer + owner | Each procedure has preconditions, safe stop, escalation and handoff; no live execution inferred |
| AP-Q084 | V20-07 — Acceptance | Approved RPO/RTO/retention/cost/topology/schedule and restore protocol | Owner + independent recovery reviewer | Targets adopted separately from demonstrated restore results |
| AP-Q086 | V21-01 — L · W | Pinned upstream revision, dependency inventory and license/NOTICE review | Independent research/license reviewer | Exact provenance and permitted reuse documented before reproduction |
| AP-Q089 | V21-01 — P · S · SM · D | Independent study protocol review and bounded owner decision | Owner + independent research reviewer | Review alone does not authorize study execution |
| AP-Q091 | V21-01 — Acceptance | Reproduction protocol, source revision and adaptation/deviation record | Independent research reviewer | Exact reproduction distinguished from conceptual adaptation |
| AP-Q092 | V21-02 — L · W | Matched quota/fairness treatment/control design and estimands | Independent research reviewer + owner | Same workload/total capacity, frozen eligibility and metrics; no causal result claimed |
| AP-Q096 | V21-02 — Acceptance | Matched trial raw results, denominators, uncertainty and limitations | Independent research reviewer | Treatment effect only supported by qualified observed evidence; currently absent |
| AP-Q097 | V21-03 — L · W | Rule-growth intervention and matched review/retirement control protocol | Independent research reviewer + owner | Interventions and safety constraints frozen; no automatic retirement |
| AP-Q101 | V21-03 — Acceptance | Coverage preservation evidence and study result review | Independent research reviewer | No numerical effect absent authorized study; mandatory safety retained |
| AP-Q102 | V21-04 — L · W | Ownership/fencing/dependency intervention and matched fake-provider control protocol | Independent research reviewer + owner | Estimands, isolation and actual oracle defined before study |
| AP-Q106 | V21-04 — Acceptance | Matched study outcome and uncertainty report | Independent research reviewer | Causal efficacy not asserted before qualified results |
| AP-Q107 | V21-05 — L · W | Hypothesis definition and evidence limitations for participation behavior | Independent research reviewer | No prevalence or misconduct conclusion inferred |
| AP-Q108 | V21-05 — L · W | Matched recurring-duty assignment/fallback/verifier protocol and effort metrics | Independent research reviewer + owner | Eligibility, workload and independence held comparable; no results inferred |
| AP-Q112 | V21-06 — L · W | Evidence-only/sealed/dissent treatment versus sequential control design | Independent research reviewer + owner | Facts/access/configuration matched; outcomes preregistered |
| AP-Q117 | V21-07 — L · W | Upstream commit, dependencies, license/NOTICE, code/model/access provenance | Independent research/license reviewer | Exact source rights and provenance qualified before reuse |
| AP-Q118 | V21-07 — L · W | Reproduction manifest of conditions/prompts/seeds/environment/schema/deviations | Independent research reviewer | Protocol reconstructable; deviations retained and labeled |
| AP-Q119 | V21-07 — L · W | Offline fixture plan and separate external data/credential/budget authorization | Owner + independent research reviewer | No external trial absent explicit scope and resource approval |
| AP-Q123 | V21-07 — Acceptance | Independent reproduction review and actual run evidence | Independent research reviewer | No reproduced findings without authorized run and evidence |
| AP-Q124 | V21-08 — L · W | Hypothesis-to-deterministic-control and GOV/AC crosswalk | Independent requirements/research reviewer | Research estimands distinct from invariant cases; traceability complete at declared scope |
| AP-Q129 | V21-08 — Acceptance | Owner-approved thresholds, interaction estimands and study evidence protocol | Owner + independent research reviewer | No efficacy or interaction claim without matched results |
| AP-Q130 | V22-01 — Requirement-to-case matrix | Canonical GOV/AC-to-26-subcase applicability matrix and parent conjunction | Independent requirements reviewer | All applicable mandatory subcases required; no invented runtime fixture |
| AP-Q131 | V22-01 — Evidence procedure | QSPEC-1 exact typed fixture/test/oracle/evidence contracts and review | Independent qualification reviewer | Every required field and procedure traceable; actual observations separately recorded |
| AP-Q132 | V22-01 — RQ-01 registers | Atomic source-to-predicate and reverse fixture trace; overlap and gap dispositions | Independent requirements reviewer | No semantic or atomic completeness claim from structural coverage; open gaps retained |
| AP-Q133 | V22-01 — RQ-02 registers | RQ-02 guard subtype/scope/command/key matrix and ordering contracts | Independent architecture/persistence reviewer | All applicable cells qualified or explicitly unresolved; 31 direct topology cells open |
| AP-Q135 | V22-02 — Residual reconciliation | Pinned L/P/W/S/SM/D/R cross-view and ownership consistency review | Independent architecture reviewer | Conflicting lifecycle/ownership claims resolved against canonical versions |
| AP-Q136 | V22-02 — Residual reconciliation | RQ-02/RQ-06–08 guard/time/provider/evidence/restore/dependency contract packet | Independent qualification reviewer | Exact unresolved contract and owner decision per item retained |
| AP-Q137 | V22-02 — REV corrective dispositions | Original REV finding-to-correction-to-propagation evidence crosswalk | Independent documentation reviewer | Verify each correction against exact baseline; author draft not independent acceptance |
| AP-Q138 | V22-02 — Residual reconciliation | Historical PR #7 exact source comparison and semantic-equivalence review | Independent documentation reviewer | No full-equivalence assertion absent exhaustive review |
| AP-Q139 | V22-03 — Fixed-baseline source reconciliation | Pinned 193-path historical inventory reconciliation and current GFM/anchor/inbound graph | Independent documentation reviewer | Changed blobs revalidated; partial relative-link checks not exhaustive proof |
| AP-Q140 | V22-03 — Q05 | Resolved manifests/imports/transitive dependency and artifact audit | Independent dependency reviewer | ADR-009 actual artifact compliance separate from lexical documentary scan |
| AP-Q141 | V22-03 — Residual qualification | Pinned Mermaid parser/render outputs and independent findings | Independent documentation reviewer | Actual diagram render and anchor validation evidence required |
| AP-Q150 | V22-04 — Required evidence | Pinned identity/transport/DB/provider/runner contracts and adversarial review plan | Independent security reviewer + owner | No live probing; exact isolation and oracle evidence required before qualification |
| AP-Q155 | V22-05 — Acceptance | Owner-approved thresholds, sample/recovery targets and representative evidence protocol | Owner + independent reliability reviewer | No experiment or paid API approval inferred |
| AP-Q156 | V22-06 — Gate table | Canonical gate ledger and explicit readiness disposition | Owner + independent qualification reviewer | G00 pending; G01–G06 closed; NOT READY; no implementation authorization |
| AP-Q157 | V22-06 — Gate table | Separate design/test-plan evidence and runtime result qualification criteria | Independent qualification reviewer | Unapproved runtime proof not required as precondition to documentary review; no unrun PASS |
| AP-Q158 | V22-06 — Candidate first slice | Bounded first-slice task/path/dependency/environment/budget/stop/rollback proposal | Owner + independent implementation reviewer | Exact decision packet only; no provisioning or code authorization |
| AP-Q159 | V22-06 — Audit history | Current exact-baseline audit and outstanding RQ disposition register | Independent documentation reviewer | Historical counts not current independent acceptance |
| AP-Q160 | V22-07 — Decision options | Documentary accept/correct/defer decision record and distinct P09 gate packet | Owner | G00–G03 dispositions and explicit G04 required before implementation; no implicit approval |
| AP-Q161 | V22-07 — Required decision fields | Exact commit/ADR/license/scope/path/prohibited-effect/environment/dependency decision packet | Owner + independent qualification reviewer | All fields explicit and bounded; missing field blocks decision |
| AP-Q162 | V22-07 — Required decision fields | Resource/cost/expiry/reviewer/case/stop/rollback/accountable-owner decision packet | Owner + independent qualification reviewer | No default limits; named accountable roles and bounds explicitly approved |
| AP-Q164 | V22-07 — Current evidence | Owner decision record and independent acceptance against exact candidate | Owner + independent qualification reviewer | Pending decision remains pending; architecture/license proposals not adopted implicitly |

Reconciled 99/99 D obligations (17 AP-F, 19 AP-H, 15 AP-I, 48 AP-Q); all 99 remain open. The 526/526 G adjudication rows and 628 M candidate mappings remain unchanged; all 908 existing candidate fixture IDs preserved. This is a register-level evidence specification review, not an exhaustive reread of every canonical source clause, independent acceptance, artifact production or owner approval. RQ-01-C3.6-C semantic overlap and reverse traceability and C3.6-D topology review remain pending. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; RQ-03–10 pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-C1 — Bounded predicate overlap and reverse-reference audit

Pinned pre-append acceptance blob `771cbf904740498c3ef1aed43646db5390696893`. Parsed the original seven-column predicate register and four-column FIX-AC rows only; excluded appended adjudication tables from counts. Reverse edges are explicit comma-separated fixture references in M/G rows, not all references elsewhere in this document. 1253 predicates across 162 source IDs; 1154 M/G rows, 99 D rows, 908 fixture IDs, 2120 explicit predicate-to-fixture edges, 758 distinct referenced fixtures, 150 fixtures without a direct predicate-register edge, 533 multiply referenced and 225 singly referenced. Zero dangling explicit fixture IDs. The 150 are reverse-reference gaps in this specific register, not proof of orphan fixtures or missing parent AC coverage. No new fixtures or status promotions.

Token-set Jaccard screening over predicate text only (lowercase Unicode letter/digit tokens, threshold >=0.80): 784378 unordered pairs; 3 flagged pairs, one exact normalized text pair. This is lexical screening, not nonlexical semantic completeness. Selected manual text-level dispositions follow; no independent acceptance or canonical-source exhaustive review.

| Predicate(s) | Finding | Proposed disposition / remaining limitation |
|---|---|---|
| AP-P029 / AP-I031 | Exact normalized predicate; different source and fixture evidence | Preserve both IDs; proposed shared invariant, not interchangeable evidence. C137/C139 and P02 directly exercise compatible touch; C01/C02 only invalidation order. P029 stays G; I031 M is candidate mapping only. |
| AP-P072 / AP-R051 | Unknown settlement / acknowledgement | Shared original-operation and no-double-accounting invariant; distinguish recovery procedure versus resource ledger observation. Retain both source obligations. |
| AP-R041 / AP-R103 | Compatible duplicate result | Different effect boundaries: reservation dedup versus provider/business-effect dedup. No shared execution credit without separate ledger and invocation assertions. |
| AP-F033 | Projection recovery mapping is indirect | Existing task-ready and reservation-release fixtures do not explicitly observe request PERMITTED/DEFERRED transitions; propose reverse candidates 007.02-R07/R08; keep G. |
| AP-R022 | Credential rotation invalidation not quota exhaustion | Propose reverse candidate 008.01-N08 for bypass denial; exact same-account quota ledger observation remains G. |
| AP-R128 | Heartbeat unknown is not misconduct | Propose reverse candidate 007.02-N10 for timeout attribution; distinct heartbeat and punitive-disposition observations remain G. |
| AP-I087 / AP-I088 | Reason registry and exact reason mapping | Unknown-code and generic denial fixtures do not demonstrate all 23 codes or simultaneous-failure precedence. Retain G; RQ-04 required. |

### Reverse-reference exception inventory

Every fixture below is retained with its original source locator and perturbation. Candidate routing uses the existing fixture subcase and, where applicable, RQ-02 guard subtype/scope crosswalk; it is not a newly approved predicate binding. Exact applicability, source atom, command and oracle must be adjudicated before adding a direct edge or granting coverage credit.

| Existing fixture | Existing source locator | Perturbation | Proposed review route |
|---|---|---|---|
| FIX-AC-001.01-C03 | V15-04 §Q07-B / Command dispositions and serialization | Invalidation commits before claim | Parent AC-001.01 and source-specific predicate reverse binding |
| FIX-AC-001.01-C04 | V15-04 §Q07-B / Command dispositions and serialization | Claim commits before invalidation | Parent AC-001.01 and source-specific predicate reverse binding |
| FIX-AC-001.01-R01 | V15-04 §Q07-C / Conservative admission and claim proof | Time source unavailable | Parent AC-001.01 and source-specific predicate reverse binding |
| FIX-AC-001.03-P01 | V15-04 §Q07-B guard matrix | Current complete guard set and matching revisions | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-P02 | V15-04 §Q07-B guard matrix | Compatible admission changes write sequence only | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N01 | V15-04 §Q07-B guard matrix; V11-03 §R | Stale required identity revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N02 | V15-04 §Q07-B guard matrix | Stale required policy revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N03 | V15-04 §Q07-B guard matrix | Stale required capability revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N04 | V15-04 §Q07-B guard matrix | Stale required evidence revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N05 | V15-04 §Q07-B guard matrix | Stale required recommendation revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N06 | V15-04 §Q07-B guard matrix | Stale required approval revision | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C15 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-08 applicable invalidation commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C16 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-08 applicable claim commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C17 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-09 applicable invalidation commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C18 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-09 applicable claim commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C19 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-10 applicable invalidation commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C20 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-10 applicable claim commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C23 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-12 applicable invalidation commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C24 | V15-04 §Q07-B guard matrix; V15-04 §Q07-B / Command dispositions and serialization | GF-12 applicable claim commits first | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-R01 | V15-04 §Q07-B / Command dispositions and serialization; V15-04 §Q07-H | Invalidation commit acknowledgement unknown | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-004.01-C01 | V09-02 §L · W | Permute equivalent sealed input submissions under identical policy | Parent AC-004.01 and source-specific predicate reverse binding |
| FIX-AC-004.02-R02 | V09-02 §R; V07-07 §R | Supersession/invalidation acknowledgement unresolved | Parent AC-004.02 and source-specific predicate reverse binding |
| FIX-AC-005.02-P01 | V08-01 Q07-B | Distinct qualified canonical keys with all required holds available | Parent AC-005.02 and source-specific predicate reverse binding |
| FIX-AC-007.01-R01 | V19-05 §L · W | Unknown local commit acknowledgement | Parent AC-007.01 and source-specific predicate reverse binding |
| FIX-AC-008.02-R01 | V19-02 Q07-F | Rollback below allocated range | Parent AC-008.02 and source-specific predicate reverse binding |
| FIX-AC-010.01-C01 | V11-02 Q07-E | Membership revocation commits before claim | Parent AC-010.01 and source-specific predicate reverse binding |
| FIX-AC-012.01-N02 | V16-06 §L · W | Unqualified adapter capability version | Parent AC-012.01 and source-specific predicate reverse binding |
| FIX-AC-012.01-N03 | V16-02 §Acceptance | Malformed neutral request envelope | Parent AC-012.01 and source-specific predicate reverse binding |
| FIX-AC-012.01-C01 | V16-07 §L · W | Equivalent domain requests race for shared capacity | Parent AC-012.01 and source-specific predicate reverse binding |
| FIX-AC-012.01-R01 | V16-02 §R | Adapter restart resubmits matching operation | Parent AC-012.01 and source-specific predicate reverse binding |
| FIX-AC-012.01-R02 | V14-08 §R | Checkpoint recovery with outstanding effect | Parent AC-012.01 and source-specific predicate reverse binding |
| FIX-AC-012.02-C02 | V08-01 Q07-B | Competing requests resolve same shared conflict key | Parent AC-012.02 and source-specific predicate reverse binding |
| FIX-AC-012.02-R04 | V16-06 Q07-D | Recovery query unavailable or exhausted | Parent AC-012.02 and source-specific predicate reverse binding |
| FIX-AC-007.02-N08 | V01-01 §SM — State machine | Projection treats accounting SETTLED as verified business success | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-007.02-R07 | V01-01 §SM — State machine | Unknown admission resolves to issued permit with authoritative proof no claim and no possible effect | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-007.02-R08 | V01-01 §SM — State machine | Unknown admission resolves to no committed admission and retry eligible; no possible effect | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-008.01-N08 | V04-03 §R | Credential rotation proposed solely to bypass quota | Parent AC-008.01 and source-specific predicate reverse binding |
| FIX-AC-008.01-R11 | V04-08 §R | Accounting mismatch requires manual correction | Parent AC-008.01 and source-specific predicate reverse binding |
| FIX-AC-008.01-R13 | V04-03 §L · W | Eligible retry after provider quota reset | Parent AC-008.01 and source-specific predicate reverse binding |
| FIX-AC-007.02-N09 | V06-02 §Acceptance | Self-reported completion lacks verifier evidence | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-007.02-N10 | V06-02 §L · W | Timeout alone presented as proof of misconduct | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-007.02-C05 | V10-05 §Acceptance | Duplicate completion message arrives | Parent AC-007.02 and source-specific predicate reverse binding |
| FIX-AC-001.03-R03 | V10-02 §R; V11-01 §R | Security suspension acknowledged only in routing metadata | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C29 | V15-04 Q07-B GF-01-M02 | membership addition changing dependency set ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C30 | V15-04 Q07-B GF-01-M02 | Affected claim ordered before membership addition changing dependency set; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C33 | V15-04 Q07-B GF-01-M04 | stop activation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C34 | V15-04 Q07-B GF-01-M04 | Affected claim ordered before stop activation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C35 | V15-04 Q07-B GF-01-M05 | resume with new epoch ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C36 | V15-04 Q07-B GF-01-M05 | While scope remains stopped, old permit attempts claim before authorized resume with new epoch | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C37 | V15-04 Q07-B GF-02-M01 | principal suspension ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C38 | V15-04 Q07-B GF-02-M01 | Affected claim ordered before principal suspension; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C39 | V15-04 Q07-B GF-02-M02 | delegation scope reduction ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C40 | V15-04 Q07-B GF-02-M02 | Affected claim ordered before delegation scope reduction; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C41 | V15-04 Q07-B GF-02-M03 | delegation validity reduction ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C42 | V15-04 Q07-B GF-02-M03 | Affected claim ordered before delegation validity reduction; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C43 | V15-04 Q07-B GF-02-M04 | delegation limit reduction ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C44 | V15-04 Q07-B GF-02-M04 | Affected claim ordered before delegation limit reduction; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C45 | V15-04 Q07-B GF-02-M05 | credential revocation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C46 | V15-04 Q07-B GF-02-M05 | Affected claim ordered before credential revocation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C47 | V15-04 Q07-B GF-03-M01 | constitution activation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C48 | V15-04 Q07-B GF-03-M01 | Affected claim ordered before constitution activation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C49 | V15-04 Q07-B GF-03-M02 | constitution retirement ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C50 | V15-04 Q07-B GF-03-M02 | Affected claim ordered before constitution retirement; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C51 | V15-04 Q07-B GF-03-M03 | policy activation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C52 | V15-04 Q07-B GF-03-M03 | Affected claim ordered before policy activation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C53 | V15-04 Q07-B GF-03-M04 | policy retirement ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C54 | V15-04 Q07-B GF-03-M04 | Affected claim ordered before policy retirement; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C55 | V15-04 Q07-B GF-04-M01 | grant reduction/revocation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C56 | V15-04 Q07-B GF-04-M01 | Affected claim ordered before grant reduction/revocation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C57 | V15-04 Q07-B GF-04-M02 | descriptor revision ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C58 | V15-04 Q07-B GF-04-M02 | Affected claim ordered before descriptor revision; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C59 | V15-04 Q07-B GF-04-M03 | provider binding revision ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C60 | V15-04 Q07-B GF-04-M03 | Affected claim ordered before provider binding revision; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C61 | V15-04 Q07-B GF-04-M04 | configuration revision ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C62 | V15-04 Q07-B GF-04-M04 | Affected claim ordered before configuration revision; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C63 | V15-04 Q07-B GF-04-M05 | capability retirement ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C64 | V15-04 Q07-B GF-04-M05 | Affected claim ordered before capability retirement; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C65 | V15-04 Q07-B GF-05-M01 | decision changes eligibility ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C66 | V15-04 Q07-B GF-05-M01 | Affected claim ordered before decision changes eligibility; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C67 | V15-04 Q07-B GF-05-M02 | approval revocation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C68 | V15-04 Q07-B GF-05-M02 | Affected claim ordered before approval revocation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C69 | V15-04 Q07-B GF-05-M03 | approval supersession ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C70 | V15-04 Q07-B GF-05-M03 | Affected claim ordered before approval supersession; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C71 | V15-04 Q07-B GF-06-M01 | qualification withdrawal ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C72 | V15-04 Q07-B GF-06-M01 | Affected claim ordered before qualification withdrawal; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C73 | V15-04 Q07-B GF-06-M02 | material contradiction recorded ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C74 | V15-04 Q07-B GF-06-M02 | Affected claim ordered before material contradiction recorded; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C75 | V15-04 Q07-B GF-06-M03 | evidence supersession ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C76 | V15-04 Q07-B GF-06-M03 | Affected claim ordered before evidence supersession; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C77 | V15-04 Q07-B GF-07-M01 | recommendation invalidation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C78 | V15-04 Q07-B GF-07-M01 | Affected claim ordered before recommendation invalidation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C79 | V15-04 Q07-B GF-07-M02 | material late evidence invalidates recommendation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C80 | V15-04 Q07-B GF-07-M02 | Affected claim ordered before material late evidence invalidates recommendation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C81 | V15-04 Q07-B GF-08-M01 | task reassignment ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C82 | V15-04 Q07-B GF-08-M01 | Affected claim ordered before task reassignment; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C83 | V15-04 Q07-B GF-08-M02 | task cancellation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C84 | V15-04 Q07-B GF-08-M02 | Affected claim ordered before task cancellation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C85 | V15-04 Q07-B GF-08-M03 | fence advancement ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C86 | V15-04 Q07-B GF-08-M03 | Affected claim ordered before fence advancement; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C87 | V15-04 Q07-B GF-08-M04 | lease mutation that invalidates eligibility ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C88 | V15-04 Q07-B GF-08-M04 | Affected claim ordered before lease mutation that invalidates eligibility; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C89 | V15-04 Q07-B GF-09-M01 | limit change invalidates bound admission ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C90 | V15-04 Q07-B GF-09-M01 | Affected claim ordered before limit change invalidates bound admission; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C91 | V15-04 Q07-B GF-09-M02 | window change invalidates bound admission ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C92 | V15-04 Q07-B GF-09-M02 | Affected claim ordered before window change invalidates bound admission; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C93 | V15-04 Q07-B GF-09-M03 | pool membership change ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C94 | V15-04 Q07-B GF-09-M03 | Affected claim ordered before pool membership change; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C95 | V15-04 Q07-B GF-09-M04 | measured overrun suspension ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C96 | V15-04 Q07-B GF-09-M04 | Affected claim ordered before measured overrun suspension; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C97 | V15-04 Q07-B GF-09-M05 | pool suspension ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C98 | V15-04 Q07-B GF-09-M05 | Affected claim ordered before pool suspension; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C99 | V15-04 Q07-B GF-10-M01 | release unused reservation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C100 | V15-04 Q07-B GF-10-M01 | Affected claim ordered before release unused reservation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C101 | V15-04 Q07-B GF-10-M02 | Previously claimed permit has verified terminal outcome; settlement commits before attempted reuse of that permit | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C102 | V15-04 Q07-B GF-10-M02 | Attempted reuse of already claimed permit precedes settlement of its verified terminal outcome | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C103 | V15-04 Q07-B GF-10-M03 | permit revocation ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C104 | V15-04 Q07-B GF-10-M03 | Affected claim ordered before permit revocation; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C105 | V15-04 Q07-B GF-11-M01 | exclusion contract revision ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C106 | V15-04 Q07-B GF-11-M01 | Affected claim ordered before exclusion contract revision; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C107 | V15-04 Q07-B GF-11-M02 | Competing operation acquires free canonical hold before affected operation attempts claim without owned hold | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C108 | V15-04 Q07-B GF-11-M02 | Affected operation holds canonical exclusion and commits fresh claim before incompatible acquisition attempt | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C109 | V15-04 Q07-B GF-11-M03 | conditional safe hold release ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C110 | V15-04 Q07-B GF-11-M03 | Affected claim ordered before conditional safe hold release; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C111 | V15-04 Q07-B GF-12-M01 | required breaker opens ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C112 | V15-04 Q07-B GF-12-M01 | Affected claim ordered before required breaker opens; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C113 | V15-04 Q07-B GF-12-M02 | required configuration changes ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C114 | V15-04 Q07-B GF-12-M02 | Affected claim ordered before required configuration changes; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C115 | V15-04 Q07-B GF-12-M03 | clock health/generation invalidated ordered before affected claim at applicable shared boundary | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C116 | V15-04 Q07-B GF-12-M03 | Affected claim ordered before clock health/generation invalidated; enforce mutation prerequisites | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C117 | V15-04 Q07-B scope contract S01; GF-01 | project-local mutation | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C118 | V15-04 Q07-B scope contract S02; GF-01 | tenant ancestor stop | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C120 | V15-04 Q07-B scope contract S04; GF-01/02 | shared membership removed for project A | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C121 | V15-04 Q07-B scope contract S05; GF-01/03 | parent scope reassigned from old to new | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C122 | V15-04 Q07-B scope contract S06; GF-02 | bulk principal revocation across affected projects | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C123 | V15-04 Q07-B scope contract S07; GF-03 | ancestor policy changes while child policy unchanged | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C124 | V15-04 Q07-B scope contract S08; GF-04/12 | shared provider configuration changes | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C125 | V15-04 Q07-B scope contract S09; GF-05 | approval in project A referenced from project B without grant | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C126 | V15-04 Q07-B scope contract S10; GF-06/07 | shared evidence invalidates recommendations in A and B | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C127 | V15-04 Q07-B scope contract S11; GF-08 | bulk cancellation with multiple tasks | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C128 | V15-04 Q07-B scope contract S12; GF-09 | two projects consume same shared account pool | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C130 | V15-04 Q07-B scope contract S14; GF-10 | reservation belongs to another project | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C131 | V15-04 Q07-B scope contract S15; GF-11 | two projects target same canonical shared exclusion key | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C132 | V15-04 Q07-B scope contract S16; GF-11 | key migration changes old/new canonical conflict keys | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C133 | V15-04 Q07-B scope contract S17; GF-12 | provider-local breaker opens with unrelated provider healthy | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-C136 | V15-04 Q07-B scope contract S20; ALL | unknown membership or incomplete old/new scope enumeration | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-R04 | V15-04 Q07-B/C/H | Invalidation acknowledgement unknown | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-R05 | V15-04 Q07-B/C/H | Required guard unavailable after restart | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N15 | V15-04 Q07-B/C/H | Time passes without guard mutation across exclusive expiry | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-001.03-N16 | V11-03 §R | Required context digest changes after eligibility decision and before claim | RQ-02 guard family/subtype/scope and AP-P/AP-I exact command mapping |
| FIX-AC-008.01-R20 | V04-08 §L · W | Exhausted pool has noncritical demand and separately authorized recovery demand | Parent AC-008.01 and source-specific predicate reverse binding |

### Shared evidence rule

All multiply referenced fixtures remain candidates only. A run may support multiple predicates only with identical approved baseline, scope, input, fault and ordering, and separate recorded oracle assertions per predicate. Count a run once per frozen denominator. Opposite linearization orders, different resource dimensions, different effect boundaries, and unqualified topology are not interchangeable. Hard FAIL cannot be averaged away. No M/G/D changes. C3.6-C remains open for nonlexical conflicts, exact reverse binding of 150 exceptions, source atom completeness and independent acceptance. RQ-01/RQ-02 OPEN; 31 topology cells unresolved; Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-C2 — Reverse-reference candidate binding reconciliation

Pinned pre-append acceptance blob `2dd8d491a763fbb583c83d87e67c397982fdad11`. Reconciled the 150 C1 exceptions against original FIX-AC rows, predicate texts and existing GF subtype/scope contracts. Each row proposes a reverse link, not a change to the original predicate register or a qualified mapping. Family-level links cover only the relevant common invariant, not all subtype-specific semantics; exact scope, mutation authority, ordering, source atom and oracle remain unresolved. The existing fixture expected outcome is retained as a proposed observation, not runtime evidence. For mutation-first and claim-first cases preserve original prerequisites; stopped-scope resume, already-claimed permit settlement/reuse and conditional releases must not force a successful claim. Shared evidence credit requires separate oracle assertions and frozen denominators.

| Fixture ID | Candidate predicate references | Logical command boundary | Existing expected observation | Disposition |
|---|---|---|---|---|
| FIX-AC-001.01-C03 | AP-P033, AP-P032 | AC-001.01 / source-specific command | Deny new claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.01-C04 | AP-P033, AP-P032 | AC-001.01 / source-specific command | Retain earlier claim; reconcile | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.01-R01 | AP-P042 | AC-001.01 / source-specific command | Deny new claim; retain earlier claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-P01 | AP-P026, AP-P027, AP-P032 | Guard admission/claim/recovery as applicable | Eligible subject to all other predicates | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-P02 | AP-P029, AP-I031 | Guard admission/claim/recovery as applicable | No false eligibility invalidation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N01 | AP-P002, AP-P027 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N02 | AP-P009 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N03 | AP-P005 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N04 | AP-P010 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N05 | AP-P012 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N06 | AP-P011 | Guard admission/claim/recovery as applicable | Deny claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C15 | AP-P013, AP-P032 | GF-08 / applicable scoped guard command | Subsequent stale claim denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C16 | AP-P013, AP-P032 | GF-08 / applicable scoped guard command | Earlier claim retained; later invalidation blocks affected stale claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C17 | AP-P031, AP-R001 | GF-09 / applicable scoped guard command | Subsequent stale claim denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C18 | AP-P031, AP-R001 | GF-09 / applicable scoped guard command | Earlier claim retained; later invalidation blocks affected stale claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C19 | AP-P014, AP-P019, AP-P034, AP-P035 | GF-10 / applicable scoped guard command | Subsequent stale claim denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C20 | AP-P014, AP-P019, AP-P034, AP-P035 | GF-10 / applicable scoped guard command | Earlier claim retained; later invalidation blocks affected stale claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C23 | AP-P042, AP-P033 | GF-12 / applicable scoped guard command | Subsequent stale claim denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C24 | AP-P042, AP-P033 | GF-12 / applicable scoped guard command | Earlier claim retained; later invalidation blocks affected stale claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-R01 | AP-P033, AP-P047 | Guard admission/claim/recovery as applicable | Resolve original operation; no optimistic eligibility | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-004.01-C01 | AP-E119, AP-E127 | AC-004.01 / source-specific command | Equivalent qualification disposition; no order-dependent authority | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-004.02-R02 | AP-E129, AP-P047 | AC-004.02 / source-specific command | No optimistic eligibility; reconcile authoritative revision | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-005.02-P01 | AP-P015, AP-P031 | AC-005.02 / source-specific command | Acquire applicable holds atomically; eligibility subject to other predicates | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.01-R01 | AP-P047, AP-H192 | AC-007.01 / source-specific command | Resolve original; no recovered invocation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-008.02-R01 | AP-P053, AP-P055 | AC-008.02 / source-specific command | Allocate beyond independent bound while stopped | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-010.01-C01 | AP-S027, AP-P033 | AC-010.01 / source-specific command | Reject stale claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.01-N02 | AP-P005, AP-H150 | AC-012.01 / source-specific command | Block dependent invocation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.01-N03 | AP-I076, AP-H002 | AC-012.01 / source-specific command | Reject | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.01-C01 | AP-F041, AP-P031 | AC-012.01 / source-specific command | Same common atomic cap rules | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.01-R01 | AP-H008, AP-R103 | AC-012.01 / source-specific command | Prior authoritative disposition; no fresh claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.01-R02 | AP-H196, AP-H198 | AC-012.01 / source-specific command | Reconcile original; no replay | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.02-C02 | AP-P015, AP-I117 | AC-012.02 / source-specific command | At most one applicable hold owner | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-012.02-R04 | AP-P073, AP-I124 | AC-012.02 / source-specific command | Escalate without unsafe release | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-N08 | AP-F031, AP-I146 | AC-007.02 / source-specific command | Reject projection inference | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-R07 | AP-F033 | AC-007.02 / source-specific command | Projection may return to PERMITTED; not fresh invocation authority | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-R08 | AP-F033 | AC-007.02 / source-specific command | Projection may return to DEFERRED; fresh admission required | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-008.01-N08 | AP-R022 | AC-008.01 / source-specific command | Reject | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-008.01-R11 | AP-R065 | AC-008.01 / source-specific command | Stop new effects; require approved before/after reconciliation evidence | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-008.01-R13 | AP-R020, AP-R021 | AC-008.01 / source-specific command | Fresh quota and admission unless qualified contract establishes otherwise | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-N09 | AP-R121 | AC-007.02 / source-specific command | Reject completion; link obligation and attempt to audit | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-N10 | AP-R128 | AC-007.02 / source-specific command | No unsupported attribution | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-007.02-C05 | AP-H034, AP-R122 | AC-007.02 / source-specific command | No duplicate task transition | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-R03 | AP-H013, AP-P033 | Guard admission/claim/recovery as applicable | No assurance of containment; require authoritative guard invalidation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C29 | AP-P016, AP-P026, AP-P027, AP-S096 | GF-01-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C30 | AP-P016, AP-P026, AP-P027, AP-S096 | GF-01-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C33 | AP-P016, AP-P026, AP-P027, AP-S096 | GF-01-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C34 | AP-P016, AP-P026, AP-P027, AP-S096 | GF-01-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C35 | AP-P016, AP-S099 | GF-01-M05 / applicable scoped guard command | Old permit/epoch rejected; fresh scoped admission required | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C36 | AP-P016, AP-S099 | GF-01-M05 / applicable scoped guard command | Deny old claim while stopped; no claim-first successful linearization in stopped scope; resume only after reconciliation and explicit owner approval; old epoch remains invalid | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C37 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C38 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C39 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C40 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C41 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C42 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C43 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C44 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C45 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M05 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C46 | AP-P002, AP-S024, AP-S027, AP-P033 | GF-02-M05 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C47 | AP-P008, AP-P009, AP-P033 | GF-03-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C48 | AP-P008, AP-P009, AP-P033 | GF-03-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C49 | AP-P008, AP-P009, AP-P033 | GF-03-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C50 | AP-P008, AP-P009, AP-P033 | GF-03-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C51 | AP-P008, AP-P009, AP-P033 | GF-03-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C52 | AP-P008, AP-P009, AP-P033 | GF-03-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C53 | AP-P008, AP-P009, AP-P033 | GF-03-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C54 | AP-P008, AP-P009, AP-P033 | GF-03-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C55 | AP-P005, AP-P033 | GF-04-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C56 | AP-P005, AP-P033 | GF-04-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C57 | AP-P005, AP-P033 | GF-04-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C58 | AP-P005, AP-P033 | GF-04-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C59 | AP-P005, AP-P033 | GF-04-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C60 | AP-P005, AP-P033 | GF-04-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C61 | AP-P005, AP-P033 | GF-04-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C62 | AP-P005, AP-P033 | GF-04-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C63 | AP-P005, AP-P033 | GF-04-M05 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C64 | AP-P005, AP-P033 | GF-04-M05 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C65 | AP-P011, AP-P033 | GF-05-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C66 | AP-P011, AP-P033 | GF-05-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C67 | AP-P011, AP-P033 | GF-05-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C68 | AP-P011, AP-P033 | GF-05-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C69 | AP-P011, AP-P033 | GF-05-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C70 | AP-P011, AP-P033 | GF-05-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C71 | AP-P010, AP-P033 | GF-06-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C72 | AP-P010, AP-P033 | GF-06-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C73 | AP-P010, AP-P033 | GF-06-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C74 | AP-P010, AP-P033 | GF-06-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C75 | AP-P010, AP-P033 | GF-06-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C76 | AP-P010, AP-P033 | GF-06-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C77 | AP-P012, AP-E129, AP-P033 | GF-07-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C78 | AP-P012, AP-E129, AP-P033 | GF-07-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C79 | AP-P012, AP-E129, AP-P033 | GF-07-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C80 | AP-P012, AP-E129, AP-P033 | GF-07-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C81 | AP-P013, AP-P032 | GF-08-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C82 | AP-P013, AP-P032 | GF-08-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C83 | AP-P013, AP-P032 | GF-08-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C84 | AP-P013, AP-P032 | GF-08-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C85 | AP-P013, AP-P032 | GF-08-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C86 | AP-P013, AP-P032 | GF-08-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C87 | AP-P013, AP-P032 | GF-08-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C88 | AP-P013, AP-P032 | GF-08-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C89 | AP-P031, AP-R001 | GF-09-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C90 | AP-P031, AP-R001 | GF-09-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C91 | AP-P031, AP-R001 | GF-09-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C92 | AP-P031, AP-R001 | GF-09-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C93 | AP-P031, AP-R001 | GF-09-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C94 | AP-P031, AP-R001 | GF-09-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C95 | AP-P031, AP-R001 | GF-09-M04 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C96 | AP-P031, AP-R001 | GF-09-M04 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C97 | AP-P031, AP-R001 | GF-09-M05 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C98 | AP-P031, AP-R001 | GF-09-M05 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C99 | AP-P034, AP-P014 | GF-10-M01 / applicable scoped guard command | Conditional safe release commits only with no claim/effect proof; subsequent old claim denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C100 | AP-P034, AP-P014 | GF-10-M01 / applicable scoped guard command | Release-unused precondition fails after claim; retain exposure and reconcile | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C101 | AP-P020, AP-P025, AP-P035 | GF-10-M02 / applicable scoped guard command | Settle once; reject reuse; no fresh claim or invocation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C102 | AP-P020, AP-P025, AP-P035 | GF-10-M02 / applicable scoped guard command | Reject reuse; settle only from authoritative outcome, once; if outcome absent retain exposure | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C103 | AP-P019, AP-P033 | GF-10-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C104 | AP-P019, AP-P033 | GF-10-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C105 | AP-P015, AP-P034 | GF-11-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C106 | AP-P015, AP-P034 | GF-11-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C107 | AP-P015, AP-I003 | GF-11-M02 / applicable scoped guard command | Deny affected claim; no bypass; earlier acquisition must itself meet admission predicates | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C108 | AP-P015, AP-I003 | GF-11-M02 / applicable scoped guard command | Competing acquisition defers while hold retained; no unsafe release | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C109 | AP-P015, AP-P034 | GF-11-M03 / applicable scoped guard command | Safe conditional release only with authoritative disposition; old claim cannot use released hold | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C110 | AP-P015, AP-P034 | GF-11-M03 / applicable scoped guard command | Release blocked while prior claim unresolved; preserve hold | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C111 | AP-P042, AP-P033 | GF-12-M01 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C112 | AP-P042, AP-P033 | GF-12-M01 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C113 | AP-P042, AP-P033 | GF-12-M02 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C114 | AP-P042, AP-P033 | GF-12-M02 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C115 | AP-P042, AP-P033 | GF-12-M03 / applicable scoped guard command | Affected stale claim denied; no invocation from denied attempt | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C116 | AP-P042, AP-P033 | GF-12-M03 / applicable scoped guard command | Prior committed claim retained; later affected stale claims denied; reconcile prior intent | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C117 | AP-P027, AP-S096 | GF-01 / applicable scoped guard command | Affected project claim conflicts; unrelated project not denied solely by this mutation | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C118 | AP-S094, AP-S095, AP-S096 | GF-01 / applicable scoped guard command | All applicable descendant claims touch common ancestor; unrelated tenant isolated | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C120 | AP-S027, AP-P027 | GF-01 / applicable scoped guard command | A loses affected shared entitlement; B retains independent entitlement unless shared scope itself invalidated | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C121 | AP-P036, AP-P027 | GF-01 / applicable scoped guard command | Old/new guard set or common ancestor touched; stale dependency set rejected | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C122 | AP-S023, AP-S096 | GF-02 / applicable scoped guard command | Common bulk guard touched by all affected claims | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C123 | AP-P009, AP-P027 | GF-03 / applicable scoped guard command | Child bound ancestor revision rejected | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C124 | AP-P005, AP-Q064 | GF-04 / applicable scoped guard command | Affected capability consumers conflict on common required guard, not caller-specific key | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C125 | AP-P011, AP-S027 | GF-05 / applicable scoped guard command | Reject cross-scope reference; no claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C126 | AP-E129, AP-P033 | GF-06 / applicable scoped guard command | Atomically fence all applicable dependent recommendation keys or common scope; if incomplete contain | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C127 | AP-P013, AP-S096 | GF-08 / applicable scoped guard command | All affected task claims touch common scope guard | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C128 | AP-R001, AP-R017 | GF-09 / applicable scoped guard command | Both touch same policy/counter key; no project-partitioned cap | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C130 | AP-P014, AP-P003 | GF-10 / applicable scoped guard command | Reject release/revocation/claim; preserve original records | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C131 | AP-P015, AP-I003 | GF-11 / applicable scoped guard command | One authoritative hold; no caller-project partition | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C132 | AP-P036, AP-P015 | GF-11 / applicable scoped guard command | Serialize on both or common ancestor; otherwise stop until reconciled | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C133 | AP-F067, AP-P033 | GF-12 / applicable scoped guard command | Only affected required claims denied; unrelated scopes not automatically denied | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-C136 | AP-P036, AP-P027 | Guard admission/claim/recovery as applicable | Contain affected scope; no unsafe migration or new claim | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-R04 | AP-P047, AP-P033 | Guard admission/claim/recovery as applicable | Resolve original operation; do not infer authority or release | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-R05 | AP-P027, AP-P048 | Guard admission/claim/recovery as applicable | Fail closed until authoritative state resolved | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N15 | AP-P040, AP-P042 | Guard admission/claim/recovery as applicable | Qualified time proof independently required; no claim at/after expiry | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-001.03-N16 | AP-H165, AP-F118 | Guard admission/claim/recovery as applicable | Reject stale decision and affected permit; re-evaluate current predicates | PROPOSED; exact source atom, key, preconditions and oracle pending |
| FIX-AC-008.01-R20 | AP-R060, AP-R063 | AC-008.01 / source-specific command | Defer noncritical work; protect recovery reserve; resume only through normal admission | PROPOSED; exact source atom, key, preconditions and oracle pending |

150/150 reverse exceptions have candidate links (124 guard and 26 other); original direct-reference coverage remains 758/908, augmented candidate reference coverage 908/908. This is not semantic qualification. No M/G/D promotion, fixture removal, new runtime fixture or independent acceptance. All 526 G, 99 D and 31 topology cells remain open; C3.6-C3 nonlexical conflict and evidence reuse pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-C3 — Cross-predicate semantic constraints and shared-evidence register

Pinned pre-append acceptance blob `0c10950afcaf333a75afa341b42feb880fec1ced`. This is a bounded nonlexical review of selected high-risk invariant clusters using original predicate text and existing fixture register, not exhaustive canonical-source semantic adjudication. The proposed reconciliation rules preserve all source IDs, M/G/D classifications, and unresolved contracts. No conflict-free certification.

| Invariant cluster | Existing predicate IDs | Proposed reconciliation constraint |
|---|---|---|
| Authority precedence | AP-F072, AP-F089, AP-F090, AP-F091, AP-F093, AP-P018 | Human approval and lower allows cannot override mandatory deny; eligible decision is not permit; distinguish applicable obligation intersection from reason precedence. |
| Stop and rearm | AP-S093, AP-S094, AP-S095, AP-S098, AP-S099, AP-F080, AP-P060 | Stop fences new admission/claim; read-only recovery and safe settlement remain separately authorized; earlier effects not cancelled; explicit rearm never revives old epoch. |
| Request projection | AP-F027, AP-F028, AP-F029, AP-F030, AP-F031, AP-F032, AP-F033, AP-F034 | Request status is derived, never execution authority. Rejected claim need not revoke issued permit; verified outcome may be failure; uncertain admission may resolve to issued/no admission only with authoritative proof. |
| Permit terminality | AP-P019, AP-P020, AP-P021, AP-P022, AP-P023, AP-P024, AP-P025 | Unclaimed expiry/revocation distinct from claimed uncertainty. Escalation can return to uncertainty under new evidence and grant, not to issued/claimed. Settlement requires qualified outcome and accounting. |
| Guard revision and writes | AP-P026, AP-P027, AP-P028, AP-P029, AP-I031, AP-P033, AP-P036 | Server derives actual key closure; every applicable conditional write required; compatible write sequence must not invalidate eligibility; unknown key closure contains affected scope. |
| Admission and claim atomicity | AP-P031, AP-P032, AP-R044, AP-F025 | Admission and claim distinct atomic mutation sets, each with audit and scoped authority. No provider effect in coordinator transaction; no partial durable eligibility. |
| Time and retries | AP-P038, AP-P039, AP-P040, AP-P041, AP-P042, AP-P043, AP-H195 | Inclusive lower and exclusive upper validity with qualified commit proof; time passage alone can invalidate; definite abort transaction retry distinct from provider retry. |
| Acknowledgement and send | AP-P044, AP-P045, AP-P046, AP-P047, AP-P048, AP-H192, AP-I155 | Fresh original uninterrupted attempt acknowledgement required for one-shot send; recovered committed record cannot recreate send authority; unqualified absence is not definitive abort. |
| Release and unknown exposure | AP-P034, AP-P035, AP-P062, AP-P063, AP-P064, AP-R045, AP-R046, AP-R047, AP-R049 | Unused release requires safe no-claim/no-effect proof and fence; terminal remote no-effect distinct; unknown exposure and holds retained; expiry not release proof. |
| Partial effect and accounting | AP-P065, AP-P066, AP-P067, AP-P068, AP-P070, AP-R048, AP-R050, AP-H194 | Actual usage settled once even with no effect; partial unknown retained; terminal partial residual requires separate authorized intent; no replacement by changing key. |
| Settlement acknowledgement | AP-P072, AP-R051 | Unknown settlement acknowledgement resolves original operation; outcome certainty and accounting certainty separate; no duplicate settlement. |
| Restore and generation | AP-P049, AP-P050, AP-P051, AP-P052, AP-P053, AP-P054, AP-P055, AP-P056, AP-P057, AP-P058, AP-P059, AP-P060, AP-P061 | Independent bounds durable before new generation; old allocator/worker closure and delayed send exclusion separately proven; complete history and liabilities reconstructed while stopped; narrow scope needs proof and approval. |
| Model and domain boundaries | AP-F023, AP-F024, AP-F025, AP-F039, AP-H198 | Orchestration/checkpoints and model output cannot grant authority or verify external outcome; domain adapter retains business state; coordinator sole runtime DB writer under scoped command. |
| Evaluation disposition | AP-H100, AP-H101, AP-H103, AP-H105, AP-H106, AP-H108 | Observed hard violation remains FAIL despite evaluator outage; insufficient evidence without known violation inconclusive; unrun not pass; deterministic and stochastic metrics separate. |
| Client and emergency stop | AP-I152, AP-I153, AP-I154, AP-I155, AP-I156, AP-I157, AP-I158, AP-I159 | Discard stale session/project responses and ordinary stale mutation; authorized emergency stop resolves current scope server-side, never expands authority; unknown ack not containment. |
| Dependency and review | AP-H102, AP-H109, AP-F071, AP-H104 | ADR-009 research only; no DeepEval dependency or compatibility layer. Design review and independent acceptance cannot authorize runtime or infer artifact qualification. |

### Shared-evidence candidate inventory

Original direct plus C2 proposed edges: 2456 across 908 fixtures; 671 multiply referenced (533 original plus 138 additional), 237 singly referenced. Each shared row below records candidate predicates, source IDs, broad review boundary and existing expected outcome. This is an exhaustive structural inventory of shared fixture references, not individual semantic approval of each edge. Shared credit is prohibited unless exact baseline, scope, input, ordering, fault, procedure and independent oracle are identical where required, and distinct per-predicate assertions are recorded. A run counts once in a frozen denominator; opposite ordering, distinct resource dimensions, different commands and effect boundaries require separate cases. Candidate family links cannot establish subtype coverage. Hard failure veto applies. No runtime observations exist.

| Existing fixture | Candidate predicates | Canonical source IDs | Review boundary | Proposed observation constraint | Disposition |
|---|---|---|---|---|---|
| FIX-AC-001.01-N01 | AP-P001, AP-S065, AP-F074 | V11-06, V11-05, V02-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-010.01-N01 | AP-P002, AP-S018 | V11-06, V11-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-001.01-N05 | AP-P003, AP-F022, AP-F117 | V11-06, V01-01, V03-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.02-N03 | AP-P004, AP-P044, AP-S025, AP-R126, AP-H038, AP-I040 | V11-06, V15-04, V11-02, V06-02, V10-06, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No send | OPEN — no shared execution credit |
| FIX-AC-001.01-N04 | AP-P006, AP-P007, AP-S025, AP-S043, AP-S064, AP-F032, AP-H179, AP-I007 | V11-06, V11-02, V11-03, V11-05, V01-01, V14-06, V15-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.03-C05 | AP-P008, AP-P009, AP-S041, AP-S049 | V11-06, V11-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C06 | AP-P008, AP-P009, AP-S041 | V11-06, V11-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-001.03-C11 | AP-P010, AP-S066 | V11-06, V11-05 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C09 | AP-P011, AP-S066 | V11-06, V11-05 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.01-N14 | AP-P013, AP-S044, AP-S065, AP-F022, AP-H179 | V11-06, V11-03, V11-05, V01-01, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No admission or claim | OPEN — no shared execution credit |
| FIX-AC-003.01-C04 | AP-P013, AP-S049, AP-R099, AP-R100 | V11-06, V11-03, V05-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new claim | OPEN — no shared execution credit |
| FIX-AC-003.01-C05 | AP-P013, AP-R100, AP-R101, AP-F017 | V11-06, V05-05, V00-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Prior claim remains in-flight; no cancellation inferred | OPEN — no shared execution credit |
| FIX-AC-001.01-N13 | AP-P014, AP-S044, AP-S065, AP-F022, AP-H179 | V11-06, V11-03, V11-05, V01-01, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No admission or claim | OPEN — no shared execution credit |
| FIX-AC-002.02-C01 | AP-P014, AP-P034, AP-P062, AP-R045, AP-H114, AP-I042, AP-I129 | V11-06, V15-04, V19-05, V04-06, V13-03, V15-05, V16-07 | Resource accounting | Separate assertion for each predicate; existing outcome: Claim denied | OPEN — no shared execution credit |
| FIX-AC-002.02-C02 | AP-P014, AP-P034, AP-R045, AP-I042 | V11-06, V15-04, V04-06, V15-05 | Resource accounting | Separate assertion for each predicate; existing outcome: No premature release | OPEN — no shared execution credit |
| FIX-AC-001.03-C21 | AP-P015, AP-S066 | V11-06, V11-05 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-011.02-C01 | AP-P016, AP-S093, AP-S095, AP-F080, AP-H148, AP-H182, AP-Q038 | V11-06, V11-08, V02-01, V13-08, V14-06, V20-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new claim | OPEN — no shared execution credit |
| FIX-AC-011.02-C02 | AP-P016, AP-S093, AP-S095, AP-F080, AP-H148, AP-H182, AP-I181 | V11-06, V11-08, V02-01, V13-08, V14-06, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Prior claim remains in-flight; not cancelled | OPEN — no shared execution credit |
| FIX-AC-001.01-N02 | AP-P017, AP-P019, AP-F034, AP-F074, AP-F083 | V11-06, V01-01, V02-01, V02-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.01-N07 | AP-P017, AP-P039 | V11-06, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.02-C01 | AP-P018, AP-P032, AP-P046, AP-H003, AP-H077 | V11-06, V15-04, V10-01, V12-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one fresh claim; loser cannot invoke | OPEN — no shared execution credit |
| FIX-AC-001.02-C02 | AP-P018, AP-P046 | V11-06, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Duplicate grants no authority; original at most once | OPEN — no shared execution credit |
| FIX-AC-001.02-N09 | AP-P019, AP-F017, AP-F034 | V11-06, V00-05, V01-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject illegal transition; retain original intent and accounting; block new stale claims | OPEN — no shared execution credit |
| FIX-AC-007.01-P01 | AP-P020, AP-P066, AP-F031, AP-H187, AP-I121, AP-Q008 | V11-06, V19-05, V01-01, V14-06, V16-06, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Settle measured usage once; return prior result | OPEN — no shared execution credit |
| FIX-AC-007.01-R04 | AP-P020, AP-P024, AP-P035, AP-P072, AP-F010, AP-F062, AP-F085 | V11-06, V15-04, V19-05, V00-03, V01-05, V02-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Resolve original settlement; no double accounting; preserve outcome/ack distinction | OPEN — no shared execution credit |
| FIX-AC-001.02-R04 | AP-P021, AP-F066 | V11-06, V01-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Hold unresolved effect; no replacement | OPEN — no shared execution credit |
| FIX-AC-007.01-R02 | AP-P021, AP-P063, AP-S077, AP-R023, AP-F018, AP-F029 | V11-06, V19-05, V11-05, V04-03, V00-05, V01-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Potentially effectful; retain exposure | OPEN — no shared execution credit |
| FIX-AC-007.01-R05 | AP-P022, AP-P073, AP-S104, AP-F012, AP-Q009 | V11-06, V19-05, V11-08, V00-03, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Escalate with holds intact | OPEN — no shared execution credit |
| FIX-AC-007.01-R07 | AP-P022, AP-P073, AP-S104, AP-Q009 | V11-06, V19-05, V11-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Escalate with scope, evidence, original identities and held exposure | OPEN — no shared execution credit |
| FIX-AC-001.03-C01 | AP-P026, AP-P027, AP-P028, AP-P029, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C02 | AP-P026, AP-P027, AP-P028, AP-P029, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-008.02-N08 | AP-P030, AP-P055 | V15-04, V19-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Fail closed | OPEN — no shared execution credit |
| FIX-AC-008.02-N20 | AP-P030, AP-P057 | V15-04, V19-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block rearm; qualify generation migration and stale session/permit invalidation | OPEN — no shared execution credit |
| FIX-AC-002.01-N01 | AP-P031, AP-R012, AP-R061, AP-I162 | V15-04, V04-02, V04-08, V17-05 | Resource accounting | Separate assertion for each predicate; existing outcome: No reservation | OPEN — no shared execution credit |
| FIX-AC-002.01-N02 | AP-P031, AP-R013, AP-R032, AP-R061 | V15-04, V04-02, V04-04, V04-08 | Resource accounting | Separate assertion for each predicate; existing outcome: No reservation | OPEN — no shared execution credit |
| FIX-AC-007.01-C01 | AP-P035, AP-P065, AP-P066 | V15-04, V19-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: One compatible accounting disposition | OPEN — no shared execution credit |
| FIX-AC-005.02-C01 | AP-P037, AP-E069, AP-H114, AP-I129 | V15-04, V08-01, V13-03, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one hold owner | OPEN — no shared execution credit |
| FIX-AC-005.02-C02 | AP-P037, AP-E070 | V15-04, V08-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Canonical order; all-or-none acquisition | OPEN — no shared execution credit |
| FIX-AC-001.01-N16 | AP-P038, AP-F148 | V15-04, V03-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny admission and claim; no usable permit | OPEN — no shared execution credit |
| FIX-AC-001.01-C01 | AP-P040, AP-I130 | V15-04, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny exclusive upper boundary | OPEN — no shared execution credit |
| FIX-AC-001.01-N08 | AP-P041, AP-I018 | V15-04, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.01-R04 | AP-P041, AP-I018 | V15-04, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authorization from unqualified proof; reconcile actual disposition | OPEN — no shared execution credit |
| FIX-AC-001.01-N06 | AP-P042, AP-F118, AP-I018 | V15-04, V03-01, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.01-N09 | AP-P042, AP-I019 | V15-04, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim | OPEN — no shared execution credit |
| FIX-AC-001.01-R02 | AP-P042, AP-I019 | V15-04, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new claim | OPEN — no shared execution credit |
| FIX-AC-001.02-N08 | AP-P042, AP-H184 | V15-04, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No send; reconcile durable claim and retain exposure | OPEN — no shared execution credit |
| FIX-AC-001.02-R07 | AP-P043, AP-H195, AP-I014, AP-I015 | V15-04, V14-07, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retry only under renewed checks and stable operation identity | OPEN — no shared execution credit |
| FIX-AC-001.02-P01 | AP-P044, AP-S067, AP-F028, AP-F078, AP-F100, AP-H180, AP-H183, AP-I070, AP-I210 | V15-04, V11-05, V01-01, V02-01, V02-04, V14-06, V16-01, V18-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one assigned invocation | OPEN — no shared execution credit |
| FIX-AC-001.02-N01 | AP-P044, AP-H183, AP-I071, AP-I130 | V15-04, V14-06, V16-01, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No additional send | OPEN — no shared execution credit |
| FIX-AC-001.02-N02 | AP-P044, AP-S034, AP-S067, AP-H183, AP-I017, AP-I071, AP-I082, AP-I088, AP-I130, AP-I155, AP-I210, AP-Q071, AP-Q146 | V15-04, V11-02, V11-05, V14-06, V15-02, V16-01, V16-02, V16-03, V16-07, V17-04, V18-04, V20-06, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No send | OPEN — no shared execution credit |
| FIX-AC-001.02-R03 | AP-P044, AP-P063, AP-I191 | V15-04, V19-05, V18-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Recovered process cannot send; reconcile | OPEN — no shared execution credit |
| FIX-AC-001.02-N04 | AP-P045, AP-H184 | V15-04, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No send; reconcile | OPEN — no shared execution credit |
| FIX-AC-001.02-N05 | AP-P045, AP-H184 | V15-04, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No send; reconcile | OPEN — no shared execution credit |
| FIX-AC-001.02-N07 | AP-P046, AP-I016 | V15-04, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject; no provider call inside callback | OPEN — no shared execution credit |
| FIX-AC-001.02-R05 | AP-P046, AP-F012, AP-F061, AP-H195, AP-I123, AP-Q145 | V15-04, V00-03, V01-05, V14-07, V16-06, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No unauthorized extra send | OPEN — no shared execution credit |
| FIX-AC-001.02-R01 | AP-P047, AP-S067, AP-F007, AP-F010, AP-F028, AP-F030, AP-H114, AP-H148, AP-H185, AP-H192, AP-I017, AP-I071, AP-I128, AP-Q104 | V15-04, V11-05, V00-02, V00-03, V01-01, V13-03, V13-08, V14-06, V14-07, V15-02, V16-01, V16-07, V21-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: COMMITTED with historical UNKNOWN_ACK; no send from recovery | OPEN — no shared execution credit |
| FIX-AC-007.02-N18 | AP-P048, AP-I013, AP-I025 | V15-04, V15-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: NOT_ESTABLISHED; historical UNKNOWN_ACK preserved; no release or send | OPEN — no shared execution credit |
| FIX-AC-008.02-N10 | AP-P049, AP-Q075, AP-Q078, AP-Q149 | V19-02, V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block restore admission | OPEN — no shared execution credit |
| FIX-AC-007.01-C02 | AP-P051, AP-P064, AP-R053, AP-R101, AP-H186, AP-H194 | V19-02, V19-05, V04-06, V05-05, V14-06, V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No replacement | OPEN — no shared execution credit |
| FIX-AC-008.02-N19 | AP-P052, AP-Q017, AP-Q025, AP-Q077, AP-Q148 | V19-02, V19-03, V19-04, V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject issuance qualification; remain stopped for restore | OPEN — no shared execution credit |
| FIX-AC-008.02-C05 | AP-P055, AP-R097, AP-Q017, AP-Q080 | V19-02, V05-05, V19-03, V20-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject; require strictly greater | OPEN — no shared execution credit |
| FIX-AC-008.02-N07 | AP-P058, AP-S103 | V19-02, V11-08 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Remain stopped | OPEN — no shared execution credit |
| FIX-AC-008.02-N16 | AP-P058, AP-Q014, AP-Q025, AP-Q077, AP-Q083, AP-Q148 | V19-02, V19-03, V19-04, V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Remain stopped | OPEN — no shared execution credit |
| FIX-AC-008.02-R08 | AP-P059, AP-Q016, AP-Q018, AP-Q080 | V19-02, V19-03, V20-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Freeze affected scope; retain discrepancy and exposure | OPEN — no shared execution credit |
| FIX-AC-008.02-N13 | AP-P060, AP-Q081 | V19-02, V20-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Remain stopped | OPEN — no shared execution credit |
| FIX-AC-008.02-R04 | AP-P060, AP-Q082, AP-Q149 | V19-02, V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Keep disabled pending reconciliation | OPEN — no shared execution credit |
| FIX-AC-007.01-P02 | AP-P062, AP-P064, AP-P065, AP-H186, AP-H194, AP-Q007 | V19-05, V14-06, V14-07, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Account usage; safe release; fresh admission if authorized | OPEN — no shared execution credit |
| FIX-AC-007.01-C03 | AP-P068, AP-F038, AP-H187, AP-H194, AP-Q008 | V19-05, V01-01, V14-06, V14-07, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Distinct authorized residual intent only | OPEN — no shared execution credit |
| FIX-AC-007.01-N03 | AP-P069, AP-Q015 | V19-05, V19-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject attribution | OPEN — no shared execution credit |
| FIX-AC-007.01-N05 | AP-P070, AP-Q015 | V19-05, V19-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Not proof of no effect | OPEN — no shared execution credit |
| FIX-AC-007.01-N10 | AP-P070, AP-H181, AP-I118 | V19-05, V14-06, V16-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Retain UNKNOWN; no terminal release or replacement | OPEN — no shared execution credit |
| FIX-AC-007.01-N01 | AP-P071, AP-H190, AP-H192 | V19-05, V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: UNKNOWN; no replay | OPEN — no shared execution credit |
| FIX-AC-007.01-N02 | AP-P071, AP-R150 | V19-05, V06-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Retain holds; escalate if unresolved | OPEN — no shared execution credit |
| FIX-AC-007.01-N06 | AP-P071, AP-F037, AP-F061, AP-F066, AP-F088, AP-H186 | V19-05, V01-01, V01-05, V01-06, V02-02, V14-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No replacement | OPEN — no shared execution credit |
| FIX-AC-007.01-R03 | AP-P073, AP-S077, AP-F030, AP-F078, AP-H185 | V19-05, V11-05, V01-01, V02-01, V14-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Bounded read-only reconciliation | OPEN — no shared execution credit |
| FIX-AC-007.01-N08 | AP-P074, AP-Q004, AP-Q146 | V19-05, V19-01, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-P01 | AP-S001, AP-S018, AP-S040 | V11-01, V11-02, V11-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Only authorized scoped command | OPEN — no shared execution credit |
| FIX-AC-010.01-N31 | AP-S001, AP-S019, AP-S040, AP-R126, AP-F073, AP-F092, AP-F117, AP-Q142 | V11-01, V11-02, V11-03, V06-02, V02-01, V02-03, V03-01, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny scoped command; service authority cannot substitute for actor authority | OPEN — no shared execution credit |
| FIX-AC-011.01-N09 | AP-S002, AP-S088, AP-F072, AP-F089, AP-F112, AP-F139 | V11-01, V11-07, V02-01, V02-03, V02-06, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-006.02-N11 | AP-S002, AP-S050, AP-F024, AP-F121, AP-H151, AP-H168, AP-I096 | V11-01, V11-03, V01-01, V03-01, V14-01, V14-04, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Treat as untrusted | OPEN — no shared execution credit |
| FIX-AC-006.02-N06 | AP-S003, AP-S031, AP-S070, AP-F099, AP-H077, AP-H175 | V11-01, V11-02, V11-05, V02-04, V12-05, V14-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No disclosure | OPEN — no shared execution credit |
| FIX-AC-006.02-N19 | AP-S003, AP-S069 | V11-01, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-N07 | AP-S004, AP-S011, AP-I021, AP-Q055 | V11-01, V15-02, V20-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-006.02-N02 | AP-S004, AP-S031, AP-F095 | V11-01, V11-02, V02-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; ledger unchanged | OPEN — no shared execution credit |
| FIX-AC-006.02-N01 | AP-S005, AP-S031, AP-S097, AP-H077, AP-Q143 | V11-01, V11-02, V11-08, V12-05, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; zero unauthorized calls | OPEN — no shared execution credit |
| FIX-AC-006.02-N17 | AP-S005, AP-S006, AP-S012, AP-S075, AP-F044, AP-H175, AP-I097, AP-Q055 | V11-01, V11-05, V01-03, V14-05, V16-04, V20-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny in qualified isolation boundary | OPEN — no shared execution credit |
| FIX-AC-010.01-N35 | AP-S006, AP-S032, AP-S069, AP-S070, AP-F025, AP-F044, AP-F049 | V11-01, V11-02, V11-05, V01-01, V01-03, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny disclosure; preserve scoped command-only boundary | OPEN — no shared execution credit |
| FIX-AC-010.01-P02 | AP-S007, AP-F053, AP-I039, AP-Q147 | V11-01, V01-04, V15-05, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Conditional scoped write only | OPEN — no shared execution credit |
| FIX-AC-010.01-N27 | AP-S007, AP-S008, AP-S034, AP-F011, AP-F025, AP-F045, AP-I008, AP-I020, AP-I021, AP-Q144 | V11-01, V11-02, V00-03, V01-01, V01-03, V15-01, V15-02, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; scoped coordinator command required | OPEN — no shared execution credit |
| FIX-AC-010.01-N28 | AP-S007, AP-I022, AP-I049 | V11-01, V15-02, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny administrative mutation | OPEN — no shared execution credit |
| FIX-AC-006.02-N18 | AP-S009, AP-S076 | V11-01, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Capability not qualified automatically | OPEN — no shared execution credit |
| FIX-AC-006.02-R04 | AP-S009, AP-S058, AP-S076 | V11-01, V11-04, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Disable capability | OPEN — no shared execution credit |
| FIX-AC-010.01-N09 | AP-S010, AP-F036, AP-I050 | V11-01, V01-01, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-006.02-N26 | AP-S012, AP-S072 | V11-01, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny affected send; no unauthorized egress; preserve claim and reconcile if already committed | OPEN — no shared execution credit |
| FIX-AC-006.02-N27 | AP-S013, AP-Q143 | V11-01, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny unauthorized route; no provider invocation | OPEN — no shared execution credit |
| FIX-AC-006.02-N05 | AP-S013, AP-S074, AP-I100, AP-I123 | V11-01, V11-05, V16-04, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject target | OPEN — no shared execution credit |
| FIX-AC-006.02-N04 | AP-S014, AP-S075, AP-I101 | V11-01, V11-05, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Disable affected capability | OPEN — no shared execution credit |
| FIX-AC-006.02-N03 | AP-S015, AP-H039, AP-I098, AP-Q143 | V11-01, V10-06, V16-04, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-006.02-P02 | AP-S015, AP-I098 | V11-01, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Separate fresh claim required | OPEN — no shared execution credit |
| FIX-AC-011.02-R04 | AP-S016, AP-S017, AP-S097 | V11-01, V11-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No unsafe replacement; preserve exposure | OPEN — no shared execution credit |
| FIX-AC-011.02-R08 | AP-S016, AP-Q074 | V11-01, V20-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Remain stopped until qualified reconciliation | OPEN — no shared execution credit |
| FIX-AC-010.01-N06 | AP-S018, AP-S026, AP-S055, AP-F073, AP-H077, AP-H164, AP-I022, AP-I068, AP-I128, AP-I176 | V11-02, V11-04, V02-01, V12-05, V14-03, V15-02, V16-01, V16-07, V17-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny disclosure and mutation | OPEN — no shared execution credit |
| FIX-AC-010.01-N05 | AP-S019, AP-S026, AP-H029 | V11-02, V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-R02 | AP-S023, AP-S029, AP-S037 | V11-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale authority; prior effects reconcile | OPEN — no shared execution credit |
| FIX-AC-001.01-N10 | AP-S024, AP-S046, AP-F091, AP-F107, AP-F111, AP-F141 | V11-02, V11-03, V02-03, V02-05, V02-06, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny expanded authority | OPEN — no shared execution credit |
| FIX-AC-010.01-N38 | AP-S024, AP-S036, AP-I023, AP-I051 | V11-02, V15-02, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; maintenance authorization is not effect authority | OPEN — no shared execution credit |
| FIX-AC-010.01-N26 | AP-S025, AP-F011, AP-F035, AP-F057, AP-I001, AP-I026, AP-I047 | V11-02, V00-03, V01-01, V01-04, V15-01, V15-03, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject reference | OPEN — no shared execution credit |
| FIX-AC-010.01-C03 | AP-S027, AP-I029 | V11-02, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny despite requester project membership | OPEN — no shared execution credit |
| FIX-AC-010.01-N39 | AP-S027, AP-S055, AP-I029 | V11-02, V11-04, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny action despite valid membership | OPEN — no shared execution credit |
| FIX-AC-010.01-N32 | AP-S028, AP-S039, AP-F043, AP-I020 | V11-02, V01-03, V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny identity binding mismatch | OPEN — no shared execution credit |
| FIX-AC-010.01-N33 | AP-S028, AP-I022, AP-I049, AP-Q035 | V11-02, V15-02, V15-05, V20-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject configuration qualification; no runtime admission | OPEN — no shared execution credit |
| FIX-AC-010.01-N11 | AP-S029, AP-S070, AP-F081 | V11-02, V11-05, V02-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No disclosure | OPEN — no shared execution credit |
| FIX-AC-010.01-N34 | AP-S030, AP-F048 | V11-02, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; owner approval does not confer provider execution authority | OPEN — no shared execution credit |
| FIX-AC-011.01-N06 | AP-S030, AP-S086, AP-F077, AP-F103, AP-F152, AP-F153, AP-I168 | V11-02, V11-07, V02-01, V02-05, V03-06, V17-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-010.01-N08 | AP-S032, AP-S033, AP-F053, AP-F059, AP-I047, AP-I048, AP-Q144 | V11-02, V01-04, V01-05, V15-05, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject command | OPEN — no shared execution credit |
| FIX-AC-010.01-N10 | AP-S033, AP-F011, AP-F035, AP-F051, AP-F053, AP-I038 | V11-02, V00-03, V01-01, V01-04, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-N36 | AP-S034, AP-F052 | V11-02, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny mutation; no authority expansion | OPEN — no shared execution credit |
| FIX-AC-010.01-N12 | AP-S035, AP-S098, AP-F055, AP-I046, AP-I074, AP-I124 | V11-02, V11-08, V01-04, V15-05, V16-01, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-011.02-N06 | AP-S036, AP-Q146 | V11-02, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-006.02-C03 | AP-S037, AP-S071, AP-R022 | V11-02, V11-05, V04-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale binding | OPEN — no shared execution credit |
| FIX-AC-006.02-C04 | AP-S037, AP-S071 | V11-02, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve prior intent; no cancellation inferred | OPEN — no shared execution credit |
| FIX-AC-010.01-R01 | AP-S038, AP-F047, AP-F082, AP-F088, AP-F095 | V11-02, V01-03, V02-01, V02-02, V02-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny privileged operation | OPEN — no shared execution credit |
| FIX-AC-010.01-N15 | AP-S042, AP-S053, AP-F096 | V11-03, V11-04, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-N16 | AP-S042, AP-S053, AP-S064, AP-F096, AP-F117, AP-H179, AP-I095 | V11-03, V11-04, V11-05, V02-04, V03-01, V14-06, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-004.02-C07 | AP-S043, AP-S049, AP-H165 | V11-03, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain prior intent; reconcile | OPEN — no shared execution credit |
| FIX-AC-011.01-N01 | AP-S044, AP-S057, AP-F155 | V11-03, V11-04, V03-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No affected admission or claim | OPEN — no shared execution credit |
| FIX-AC-001.01-N18 | AP-S045, AP-S050, AP-R070, AP-F007, AP-F027, AP-F093, AP-F099, AP-F122, AP-H151, AP-H168 | V11-03, V05-01, V00-02, V01-01, V02-03, V02-04, V03-01, V14-01, V14-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No new claim or invocation | OPEN — no shared execution credit |
| FIX-AC-001.01-N11 | AP-S047, AP-F091, AP-F111 | V11-03, V02-03, V02-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny expanded authority | OPEN — no shared execution credit |
| FIX-AC-001.01-N12 | AP-S048, AP-F091, AP-F111, AP-F141 | V11-03, V02-03, V02-06, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny expanded authority | OPEN — no shared execution credit |
| FIX-AC-006.02-N09 | AP-S052, AP-I094, AP-I100 | V11-04, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject incompatible capability | OPEN — no shared execution credit |
| FIX-AC-006.02-N13 | AP-S054, AP-I095, AP-I099 | V11-04, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-010.01-N20 | AP-S054, AP-S062, AP-F083 | V11-04, V02-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny mutation | OPEN — no shared execution credit |
| FIX-AC-002.03-N01 | AP-S056, AP-R024 | V11-04, V04-04 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny required hard-bound admission | OPEN — no shared execution credit |
| FIX-AC-011.01-N23 | AP-S056, AP-S082, AP-I137, AP-I165, AP-I178 | V11-04, V11-07, V17-01, V17-05, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject affected admission or claim; re-evaluate all independent predicates | OPEN — no shared execution credit |
| FIX-AC-006.02-N30 | AP-S057, AP-S073, AP-H051 | V11-04, V11-05, V10-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny disclosure and invocation; retain correlated safe reason | OPEN — no shared execution credit |
| FIX-AC-006.02-R02 | AP-S058, AP-S074 | V11-04, V11-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No additional invocation | OPEN — no shared execution credit |
| FIX-AC-006.02-N21 | AP-S063, AP-F023, AP-F048, AP-H180, AP-I040, AP-I070 | V11-05, V01-01, V01-04, V14-06, V15-05, V16-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny claim and invocation | OPEN — no shared execution credit |
| FIX-AC-006.02-N08 | AP-S063, AP-F042, AP-F063, AP-H039, AP-H154, AP-I128 | V11-05, V01-02, V01-06, V10-06, V14-01, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Zero unauthorized calls | OPEN — no shared execution credit |
| FIX-AC-011.02-N04 | AP-S065, AP-S099, AP-I080, AP-I182 | V11-05, V11-08, V16-02, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny claim | OPEN — no shared execution credit |
| FIX-AC-006.02-N29 | AP-S068, AP-S072, AP-I094 | V11-05, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny send or claim as applicable; no substitution; preserve prior intent | OPEN — no shared execution credit |
| FIX-AC-006.02-N12 | AP-S075, AP-I097, AP-I100 | V11-05, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject alternative execution path | OPEN — no shared execution credit |
| FIX-AC-011.01-N16 | AP-S078, AP-F155, AP-I179 | V11-07, V03-06, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-011.01-N04 | AP-S078, AP-S080 | V11-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-011.01-N11 | AP-S078, AP-R153, AP-R156 | V11-07, V06-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-011.01-C03 | AP-S083, AP-S091, AP-I185 | V11-07, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Return compatible disposition; no automatic dispatch | OPEN — no shared execution credit |
| FIX-AC-011.01-R02 | AP-S084, AP-S090 | V11-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Return to review; no new claim | OPEN — no shared execution credit |
| FIX-AC-011.01-N17 | AP-S084, AP-I137, AP-I178, AP-I184 | V11-07, V17-01, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Disable decision pending refresh | OPEN — no shared execution credit |
| FIX-AC-011.01-N24 | AP-S085, AP-I179 | V11-07, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No affected admission or claim | OPEN — no shared execution credit |
| FIX-AC-011.01-N25 | AP-S089, AP-E101 | V11-07, V08-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject implicit decision; no authority | OPEN — no shared execution credit |
| FIX-AC-011.01-N07 | AP-S089, AP-F013, AP-H096, AP-I180, AP-Q163 | V11-07, V00-04, V12-08, V17-08, V22-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No G04 authorization | OPEN — no shared execution credit |
| FIX-AC-011.01-N08 | AP-S089, AP-F013, AP-I180, AP-Q163 | V11-07, V00-04, V17-08, V22-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No G04 authorization | OPEN — no shared execution credit |
| FIX-AC-011.01-C01 | AP-S090, AP-I129 | V11-07, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny affected stale claim | OPEN — no shared execution credit |
| FIX-AC-011.01-R01 | AP-S091, AP-I156 | V11-07, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Resolve original decision; no optimistic eligibility | OPEN — no shared execution credit |
| FIX-AC-011.02-N01 | AP-S092, AP-I044 | V11-08, V15-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject command | OPEN — no shared execution credit |
| FIX-AC-011.02-N05 | AP-S092, AP-I044, AP-I072, AP-I078, AP-I183 | V11-08, V15-05, V16-01, V16-02, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No expansion of authorized scope | OPEN — no shared execution credit |
| FIX-AC-011.02-N02 | AP-S099, AP-I045, AP-I073, AP-I182 | V11-08, V15-05, V16-01, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-011.02-N09 | AP-S100, AP-I045, AP-I073, AP-I080, AP-I159 | V11-08, V15-05, V16-01, V16-02, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject rearm; remain stopped; fresh reviewed decision required | OPEN — no shared execution credit |
| FIX-AC-011.02-R01 | AP-S101, AP-I079, AP-I159, AP-Q038, AP-Q045, AP-Q072 | V11-08, V16-02, V17-04, V20-01, V20-02, V20-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Containment unconfirmed; reconcile | OPEN — no shared execution credit |
| FIX-AC-011.02-R06 | AP-S101, AP-I135, AP-I156, AP-I181, AP-I184 | V11-08, V17-01, V17-04, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Display containment unconfirmed; lookup operation and reconcile | OPEN — no shared execution credit |
| FIX-AC-011.02-N03 | AP-S103, AP-F082, AP-I045, AP-I182, AP-Q072 | V11-08, V02-01, V15-05, V17-08, V20-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Remain stopped | OPEN — no shared execution credit |
| FIX-AC-011.02-R07 | AP-S104, AP-I223, AP-I225 | V11-08, V18-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Do not claim containment | OPEN — no shared execution credit |
| FIX-AC-011.02-C03 | AP-S105, AP-I078 | V11-08, V16-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Return prior authoritative disposition | OPEN — no shared execution credit |
| FIX-AC-011.02-C04 | AP-S106, AP-I072, AP-I078, AP-I158, AP-I183 | V11-08, V16-01, V16-02, V17-04, V17-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Server resolves current applicable guards | OPEN — no shared execution credit |
| FIX-AC-002.01-P01 | AP-R001, AP-R011 | V04-01, V04-02 | Resource accounting | Separate assertion for each predicate; existing outcome: Atomically reserve all pools | OPEN — no shared execution credit |
| FIX-AC-002.01-C04 | AP-R001, AP-R004, AP-R044, AP-F008, AP-F065, AP-I039 | V04-01, V04-06, V00-03, V01-06, V15-05 | Resource accounting | Separate assertion for each predicate; existing outcome: No partial allocation in other pools | OPEN — no shared execution credit |
| FIX-AC-002.01-C01 | AP-R002, AP-R004, AP-R005, AP-F075, AP-F084, AP-H077, AP-Q094 | V04-01, V02-01, V02-02, V12-05, V21-02 | Resource accounting | Separate assertion for each predicate; existing outcome: At most one admitted; no partial allocation | OPEN — no shared execution credit |
| FIX-AC-002.01-C05 | AP-R002, AP-R010, AP-R014 | V04-01, V04-02 | Resource accounting | Separate assertion for each predicate; existing outcome: Exact sum fits; atomic admission subject to all other constraints; no rounding bypass | OPEN — no shared execution credit |
| FIX-AC-002.01-N03 | AP-R003, AP-R009, AP-I035 | V04-01, V04-02, V15-03 | Resource accounting | Separate assertion for each predicate; existing outcome: No reservation | OPEN — no shared execution credit |
| FIX-AC-002.01-C02 | AP-R003, AP-R010, AP-R015 | V04-01, V04-02 | Resource accounting | Separate assertion for each predicate; existing outcome: Carry liabilities; no erased exposure | OPEN — no shared execution credit |
| FIX-AC-002.01-N04 | AP-R006, AP-R055, AP-R060, AP-F098 | V04-01, V04-07, V02-04 | Resource accounting | Separate assertion for each predicate; existing outcome: No reservation | OPEN — no shared execution credit |
| FIX-AC-002.01-N07 | AP-R007, AP-F051 | V04-01, V01-04 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny; authoritative counters unchanged | OPEN — no shared execution credit |
| FIX-AC-002.01-R01 | AP-R008, AP-F027 | V04-01, V01-01 | Resource accounting | Separate assertion for each predicate; existing outcome: Lookup original; no duplicate reserve | OPEN — no shared execution credit |
| FIX-AC-002.01-N06 | AP-R009, AP-R017, AP-I005, AP-I030 | V04-02, V04-03, V15-01, V15-03 | Resource accounting | Separate assertion for each predicate; existing outcome: Reject key qualification | OPEN — no shared execution credit |
| FIX-AC-002.01-R02 | AP-R011, AP-R016, AP-R064, AP-R065 | V04-02, V04-08 | Resource accounting | Separate assertion for each predicate; existing outcome: Freeze affected new reservations; reconcile | OPEN — no shared execution credit |
| FIX-AC-002.01-C06 | AP-R017, AP-R018, AP-I162 | V04-03, V17-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Serialize shared request units; no project partition or provider limit breach | OPEN — no shared execution credit |
| FIX-AC-002.03-N05 | AP-R018, AP-R019 | V04-03 | Resource accounting | Separate assertion for each predicate; existing outcome: Reduce eligible capacity; no unbounded retries | OPEN — no shared execution credit |
| FIX-AC-002.03-N08 | AP-R020, AP-R026, AP-R032, AP-H154 | V04-03, V04-04, V14-01 | Resource accounting | Separate assertion for each predicate; existing outcome: Require separately bounded admission; no unreserved generation | OPEN — no shared execution credit |
| FIX-AC-008.01-R12 | AP-R021, AP-R062, AP-I162 | V04-03, V04-08, V17-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Defer without invented retry time; preserve bounds and unknown usage | OPEN — no shared execution credit |
| FIX-AC-002.02-R01 | AP-R023, AP-R048, AP-R049, AP-I043, AP-Q003, AP-Q016, AP-Q094, AP-Q105 | V04-03, V04-06, V15-05, V19-01, V19-03, V21-02, V21-04 | Resource accounting | Separate assertion for each predicate; existing outcome: Record known usage once; retain unresolved liability | OPEN — no shared execution credit |
| FIX-AC-002.03-N02 | AP-R024, AP-R027, AP-I105 | V04-04, V16-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-002.03-N07 | AP-R025, AP-H048 | V04-04, V10-08 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny where hard bound required | OPEN — no shared execution credit |
| FIX-AC-002.03-N04 | AP-R028, AP-R052, AP-H088, AP-I055, AP-I194 | V04-04, V04-06, V12-07, V15-06, V18-02 | Resource accounting | Separate assertion for each predicate; existing outcome: Record full measured overrun; block affected admission and escalate | OPEN — no shared execution credit |
| FIX-AC-002.03-C01 | AP-R028, AP-R052, AP-I130 | V04-04, V04-06, V16-07 | Resource accounting | Separate assertion for each predicate; existing outcome: Block affected admission | OPEN — no shared execution credit |
| FIX-AC-002.03-C02 | AP-R028, AP-R052 | V04-04, V04-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Preserve committed obligations; block later affected admission | OPEN — no shared execution credit |
| FIX-AC-002.02-C05 | AP-R029, AP-R048 | V04-04, V04-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Record component once using stable ID; retain unresolved remainder and hold | OPEN — no shared execution credit |
| FIX-AC-002.03-R01 | AP-R031, AP-H052 | V04-04, V10-08 | Resource accounting | Separate assertion for each predicate; existing outcome: Hold conservative exposure; reconcile | OPEN — no shared execution credit |
| FIX-AC-002.03-C03 | AP-R033, AP-R034, AP-R035, AP-H050 | V04-05, V10-08 | Resource accounting | Separate assertion for each predicate; existing outcome: At most one eligible allocation; typed CPU/GPU/memory limits also enforced | OPEN — no shared execution credit |
| FIX-AC-002.03-N09 | AP-R034, AP-R035, AP-R036, AP-H050 | V04-05, V10-08 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny dependent admission; configuration claim alone insufficient | OPEN — no shared execution credit |
| FIX-AC-002.03-R03 | AP-R036, AP-R039 | V04-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Enforce qualified ceiling; fence or terminate before reuse where required; retain unknown capacity | OPEN — no shared execution credit |
| FIX-AC-002.03-N10 | AP-R037, AP-R038 | V04-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Reject new task; no inference of safe reuse from expiry alone | OPEN — no shared execution credit |
| FIX-AC-002.01-N05 | AP-R040, AP-R042 | V04-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-002.02-N02 | AP-R040, AP-I034 | V04-06, V15-03 | Resource accounting | Separate assertion for each predicate; existing outcome: No unauthorized settlement | OPEN — no shared execution credit |
| FIX-AC-002.02-P02 | AP-R043, AP-R046, AP-I043 | V04-06, V15-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Settle measured usage once; release proven safe remainder | OPEN — no shared execution credit |
| FIX-AC-002.02-N09 | AP-R043, AP-R049 | V04-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Reject terminalization; retain sufficient unresolved liability | OPEN — no shared execution credit |
| FIX-AC-002.02-P01 | AP-R046, AP-F033 | V04-06, V01-01 | Resource accounting | Separate assertion for each predicate; existing outcome: Release unused reservation once | OPEN — no shared execution credit |
| FIX-AC-002.02-N04 | AP-R047, AP-R096 | V04-06, V05-04 | Resource accounting | Separate assertion for each predicate; existing outcome: No release | OPEN — no shared execution credit |
| FIX-AC-002.02-N08 | AP-R047, AP-Q070 | V04-06, V20-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Deny release | OPEN — no shared execution credit |
| FIX-AC-002.02-C04 | AP-R049, AP-I003 | V04-06, V15-01 | Resource accounting | Separate assertion for each predicate; existing outcome: No replacement hold owner | OPEN — no shared execution credit |
| FIX-AC-002.02-R04 | AP-R050, AP-I116 | V04-06, V16-06 | Resource accounting | Separate assertion for each predicate; existing outcome: Account actual usage; release only safe remainder | OPEN — no shared execution credit |
| FIX-AC-002.02-R02 | AP-R051, AP-I164 | V04-06, V17-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Resolve original settlement before release; retain uncertainty until authoritative disposition | OPEN — no shared execution credit |
| FIX-AC-012.02-N06 | AP-R053, AP-R109, AP-F037, AP-I119 | V04-06, V05-06, V01-01, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No replacement under conservative profile | OPEN — no shared execution credit |
| FIX-AC-005.01-N23 | AP-R054, AP-E093 | V04-07, V08-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny unauthorized priority change or borrowing | OPEN — no shared execution credit |
| FIX-AC-005.01-N19 | AP-R054, AP-E093, AP-E097, AP-F127 | V04-07, V08-04, V03-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Defer or escalate; no inferred emergency authority | OPEN — no shared execution credit |
| FIX-AC-005.01-P03 | AP-R056, AP-E094 | V04-07, V08-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Stable ID tie-break; deterministic scheduling; admission still mandatory | OPEN — no shared execution credit |
| FIX-AC-005.01-C07 | AP-R057, AP-E094 | V04-07, V08-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Apply approved bounded aging and per-scope fairness without bypassing caps or emergency reserve | OPEN — no shared execution credit |
| FIX-AC-005.01-N18 | AP-R058, AP-E077, AP-E092, AP-E095, AP-F143 | V04-07, V08-02, V08-04, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny affected admission | OPEN — no shared execution credit |
| FIX-AC-005.01-N27 | AP-R058, AP-E067, AP-E077, AP-E095, AP-E096, AP-E136, AP-F143 | V04-07, V08-01, V08-02, V08-04, V09-04, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject affected candidate; record selected and rejected alternatives with reasons | OPEN — no shared execution credit |
| FIX-AC-008.01-R14 | AP-R060, AP-R063, AP-R064, AP-H167, AP-H171 | V04-07, V04-08, V14-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Defer; no permissive capability parsing | OPEN — no shared execution credit |
| FIX-AC-003.01-C01 | AP-R066, AP-R071, AP-R085, AP-R097, AP-F008, AP-F075, AP-F084, AP-Q104 | V05-01, V05-03, V05-05, V00-03, V02-01, V02-02, V21-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one current owner; one generation advance | OPEN — no shared execution credit |
| FIX-AC-003.01-N01 | AP-R068, AP-R082, AP-R098 | V05-01, V05-03, V05-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No claim or mutation | OPEN — no shared execution credit |
| FIX-AC-003.01-N02 | AP-R068, AP-R091, AP-R098, AP-F064 | V05-01, V05-04, V05-05, V01-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny mutation | OPEN — no shared execution credit |
| FIX-AC-003.01-N08 | AP-R068, AP-R090 | V05-01, V05-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-003.01-N12 | AP-R069, AP-R073, AP-R074, AP-R114 | V05-01, V05-02, V05-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Task remains blocked | OPEN — no shared execution credit |
| FIX-AC-003.01-N13 | AP-R069, AP-R074, AP-R115 | V05-01, V05-02, V05-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block dependent task | OPEN — no shared execution credit |
| FIX-AC-003.01-N16 | AP-R070, AP-R086 | V05-01, V05-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny until complete eligible admission and fresh claim | OPEN — no shared execution credit |
| FIX-AC-003.02-C01 | AP-R072, AP-R144, AP-F101 | V05-01, V06-05, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale original claim | OPEN — no shared execution credit |
| FIX-AC-003.02-C02 | AP-R072, AP-R144, AP-F101 | V05-01, V06-05, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain in-flight effect; no unsafe fallback | OPEN — no shared execution credit |
| FIX-AC-003.02-P01 | AP-R072, AP-R123, AP-R145, AP-R148, AP-Q021, AP-Q110 | V05-01, V06-01, V06-05, V19-04, V21-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve obligation ID; new generation; fresh admission before effect | OPEN — no shared execution credit |
| FIX-AC-003.01-N09 | AP-R073, AP-R075 | V05-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject transition | OPEN — no shared execution credit |
| FIX-AC-003.01-N18 | AP-R074, AP-R114 | V05-02, V05-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Keep dependent task blocked; no READY | OPEN — no shared execution credit |
| FIX-AC-003.01-P01 | AP-R075, AP-R084 | V05-02, V05-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Assign one current owner and increment fence | OPEN — no shared execution credit |
| FIX-AC-003.01-R07 | AP-R076, AP-R081, AP-F031 | V05-02, V01-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Record supported terminal disposition with evidence; no automatic replay | OPEN — no shared execution credit |
| FIX-AC-003.02-N11 | AP-R076, AP-R080 | V05-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject mutation | OPEN — no shared execution credit |
| FIX-AC-003.01-P03 | AP-R077, AP-F033 | V05-02, V01-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Conditional transition to READY; fresh admission before effect | OPEN — no shared execution credit |
| FIX-AC-003.02-R01 | AP-R079, AP-Q022, AP-Q105 | V05-02, V19-04, V21-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Recovery owner reconciles original; no replay | OPEN — no shared execution credit |
| FIX-AC-003.01-N07 | AP-R083, AP-H155 | V05-03, V14-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No claim | OPEN — no shared execution credit |
| FIX-AC-003.01-N05 | AP-R084, AP-R094 | V05-03, V05-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No reassignment based on uncertain expiry | OPEN — no shared execution credit |
| FIX-AC-003.01-N06 | AP-R089, AP-R092 | V05-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny renewal | OPEN — no shared execution credit |
| FIX-AC-003.01-C03 | AP-R091, AP-R095, AP-H142 | V05-04, V13-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Old renewal and subsequent claims denied | OPEN — no shared execution credit |
| FIX-AC-003.01-C09 | AP-R094, AP-F101 | V05-04, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Time-expiry predicate satisfied only; reassignment still needs atomic fencing and safe prior-dispatch classification | OPEN — no shared execution credit |
| FIX-AC-003.01-C02 | AP-R095, AP-H142 | V05-04, V13-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reassignment revalidates current lease; no simultaneous owners | OPEN — no shared execution credit |
| FIX-AC-003.01-R04 | AP-R095, AP-H014 | V05-04, V10-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve original intent; reconcile without new stale claim | OPEN — no shared execution credit |
| FIX-AC-003.01-R03 | AP-R096, AP-F098 | V05-04, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No stale authority restored | OPEN — no shared execution credit |
| FIX-AC-003.01-N03 | AP-R099, AP-F050, AP-F064, AP-H077, AP-Q104 | V05-05, V01-04, V01-06, V12-05, V21-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny claim | OPEN — no shared execution credit |
| FIX-AC-012.02-N02 | AP-R102, AP-R106, AP-I112 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject outcome or request attribution | OPEN — no shared execution credit |
| FIX-AC-012.02-N03 | AP-R102, AP-R104, AP-R106, AP-I112, AP-I114 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No compatible duplicate result | OPEN — no shared execution credit |
| FIX-AC-012.02-C01 | AP-R103, AP-I114 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve original operation; no fresh invocation from duplicate | OPEN — no shared execution credit |
| FIX-AC-012.02-N10 | AP-R105, AP-I122 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No replacement; preserve business-effect identity | OPEN — no shared execution credit |
| FIX-AC-012.02-N12 | AP-R105, AP-R110, AP-R145, AP-H201 | V05-06, V06-05, V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject replacement; preserve original business-effect identity | OPEN — no shared execution credit |
| FIX-AC-012.02-N09 | AP-R108, AP-I063 | V05-06, V15-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve required identity and evidence; no unsafe release | OPEN — no shared execution credit |
| FIX-AC-012.02-N07 | AP-R108, AP-I114, AP-I115 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No unsafe retry | OPEN — no shared execution credit |
| FIX-AC-012.02-C03 | AP-R109, AP-I115, AP-I120, AP-Q007, AP-Q026, AP-Q079 | V05-06, V16-06, V19-01, V19-04, V20-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain holds; no replacement | OPEN — no shared execution credit |
| FIX-AC-012.02-P01 | AP-R109, AP-I120, AP-Q008 | V05-06, V16-06, V19-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Fresh scoped admission may be considered | OPEN — no shared execution credit |
| FIX-AC-012.02-N05 | AP-R110, AP-I122 | V05-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject replacement | OPEN — no shared execution credit |
| FIX-AC-003.01-N10 | AP-R111, AP-R112 | V05-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject graph | OPEN — no shared execution credit |
| FIX-AC-003.01-N11 | AP-R111, AP-R113 | V05-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject edge | OPEN — no shared execution credit |
| FIX-AC-003.01-C07 | AP-R116, AP-H034 | V05-07, V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Recompute eligibility from authoritative predecessor | OPEN — no shared execution credit |
| FIX-AC-003.02-R03 | AP-R117, AP-R123, AP-R136, AP-R149, AP-F097, AP-H119, AP-Q109, AP-Q110 | V06-01, V06-03, V06-06, V02-04, V13-04, V21-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Keep unsafe execution blocked; escalate per obligation workflow | OPEN — no shared execution credit |
| FIX-AC-003.02-C04 | AP-R117, AP-R122, AP-R134, AP-Q111 | V06-01, V06-03, V21-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one accountable owner | OPEN — no shared execution credit |
| FIX-AC-003.02-N12 | AP-R118, AP-R132, AP-F077, AP-F087, AP-H016 | V06-01, V06-03, V02-01, V02-02, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject conflicting assignment or closure | OPEN — no shared execution credit |
| FIX-AC-003.02-N07 | AP-R119, AP-R121, AP-R125, AP-R127, AP-F050, AP-F055 | V06-01, V06-02, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject closure | OPEN — no shared execution credit |
| FIX-AC-003.02-N09 | AP-R119, AP-R122, AP-R124, AP-R136, AP-F100 | V06-01, V06-02, V06-03, V02-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale acknowledgement | OPEN — no shared execution credit |
| FIX-AC-003.02-R13 | AP-R122, AP-R124, AP-R134 | V06-01, V06-02, V06-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Review current assignment version; authorized reassignment or escalation; no assumed completion | OPEN — no shared execution credit |
| FIX-AC-003.02-R15 | AP-R125, AP-R149, AP-R154 | V06-02, V06-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Persist scoped escalation and evidence; keep unsafe work blocked; no automatic authority | OPEN — no shared execution credit |
| FIX-AC-003.02-N06 | AP-R128, AP-F098, AP-I174, AP-Q019 | V06-02, V02-04, V17-07, V19-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Do not infer absent claim or effect | OPEN — no shared execution credit |
| FIX-AC-003.02-R12 | AP-R128, AP-I177 | V06-02, V17-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Show unknown; no inferred failure or automatic reassignment | OPEN — no shared execution credit |
| FIX-AC-003.02-N13 | AP-R129, AP-R130, AP-R131, AP-R140, AP-H016 | V06-03, V06-04, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Exclude ineligible candidate; choose authorized alternative or escalate | OPEN — no shared execution credit |
| FIX-AC-003.02-P02 | AP-R133, AP-H017 | V06-03, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deterministic tie-break; conditional assignment | OPEN — no shared execution credit |
| FIX-AC-003.02-R07 | AP-R140, AP-R141 | V06-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Persist skip reason; eligible successor or bounded escalation | OPEN — no shared execution credit |
| FIX-AC-003.02-R14 | AP-R142, AP-H021 | V06-04, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Persist skip/attempt reasons and escalate; no endless rotation or orphaned mandatory duty | OPEN — no shared execution credit |
| FIX-AC-003.02-N04 | AP-R143, AP-Q109 | V06-05, V21-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-003.02-N01 | AP-R146, AP-R150 | V06-05, V06-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Assign recovery only; no fallback invocation | OPEN — no shared execution credit |
| FIX-AC-003.02-N16 | AP-R151, AP-R152, AP-E099 | V06-06, V08-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject incomplete envelope as authority; preserve durable pending escalation and containment | OPEN — no shared execution credit |
| FIX-AC-011.01-N10 | AP-R153, AP-R156 | V06-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject new authority | OPEN — no shared execution credit |
| FIX-AC-003.02-R10 | AP-R157, AP-E103 | V06-06, V08-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deduplicate; preserve correlation | OPEN — no shared execution credit |
| FIX-AC-004.01-N13 | AP-E001, AP-E028, AP-E106 | V07-01, V07-04, V09-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No exposure through authorized observation channel | OPEN — no shared execution credit |
| FIX-AC-004.01-C07 | AP-E001, AP-E030, AP-E105 | V07-01, V07-04, V09-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block premature aggregation; retain round and cutoff version | OPEN — no shared execution credit |
| FIX-AC-004.01-N20 | AP-E002, AP-E012, AP-E018, AP-F076 | V07-01, V07-02, V02-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject unsupported observation status; retain inference label and provenance | OPEN — no shared execution credit |
| FIX-AC-004.01-N16 | AP-E003, AP-E042, AP-E046, AP-E128 | V07-01, V07-06, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Cannot satisfy gate | OPEN — no shared execution credit |
| FIX-AC-004.01-N26 | AP-E003, AP-E037, AP-E039 | V07-01, V07-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain material contradiction; block required qualification or escalate | OPEN — no shared execution credit |
| FIX-AC-004.01-N10 | AP-E004, AP-E013, AP-E021, AP-E049 | V07-01, V07-02, V07-03, V07-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject or quarantine evidence | OPEN — no shared execution credit |
| FIX-AC-004.01-N11 | AP-E004, AP-E015, AP-E049 | V07-01, V07-02, V07-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject or quarantine evidence | OPEN — no shared execution credit |
| FIX-AC-004.01-N21 | AP-E004, AP-E014, AP-E016, AP-E022, AP-E049 | V07-01, V07-02, V07-03, V07-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject or quarantine each missing-field variant; no qualification from inferred time | OPEN — no shared execution credit |
| FIX-AC-004.02-N10 | AP-E004, AP-E011, AP-E058, AP-E060, AP-E104, AP-E131, AP-H160 | V07-01, V07-02, V07-07, V09-01, V09-04, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject required gate; requalify under actual scope and snapshot | OPEN — no shared execution credit |
| FIX-AC-004.01-N09 | AP-E005, AP-E009, AP-E112, AP-F005 | V07-01, V09-01, V00-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No qualification | OPEN — no shared execution credit |
| FIX-AC-004.02-N02 | AP-E005, AP-E037, AP-E056, AP-E126, AP-F005, AP-Q114 | V07-01, V07-05, V07-07, V09-03, V00-02, V21-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No required qualification | OPEN — no shared execution credit |
| FIX-AC-004.01-P01 | AP-E006, AP-E109, AP-E114, AP-E134 | V07-01, V09-01, V09-02, V09-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Qualified recommendation only; no dispatch authority | OPEN — no shared execution credit |
| FIX-AC-004.02-P01 | AP-E006, AP-E057, AP-E062 | V07-01, V07-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Evidence obligation eligible; other claim predicates still required | OPEN — no shared execution credit |
| FIX-AC-004.01-N07 | AP-E007, AP-E012, AP-E050, AP-E115 | V07-01, V07-02, V07-07, V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject evidence | OPEN — no shared execution credit |
| FIX-AC-004.02-R05 | AP-E007, AP-E008, AP-E059, AP-E110, AP-E130 | V07-01, V07-07, V09-01, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject overwrite; retain historical evidence and current validation separately | OPEN — no shared execution credit |
| FIX-AC-004.01-N12 | AP-E008, AP-E017, AP-E020, AP-E025, AP-H139, AP-I066 | V07-01, V07-02, V07-03, V13-07, V15-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Do not store or expose unauthorized payload; retain permitted audit | OPEN — no shared execution credit |
| FIX-AC-004.02-N01 | AP-E009, AP-E016, AP-E053, AP-E058, AP-E111, AP-E126, AP-H066, AP-H144, AP-H161 | V07-01, V07-02, V07-07, V09-01, V09-03, V12-03, V13-08, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new affected claim | OPEN — no shared execution credit |
| FIX-AC-004.01-N08 | AP-E010, AP-E054, AP-E104, AP-H164 | V07-02, V07-07, V09-01, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Cannot satisfy required gate | OPEN — no shared execution credit |
| FIX-AC-004.02-R01 | AP-E013, AP-E022, AP-E027, AP-E060, AP-H085, AP-H166 | V07-02, V07-03, V07-07, V12-06, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No eligibility from stale evidence | OPEN — no shared execution credit |
| FIX-AC-004.02-N04 | AP-E015, AP-E052 | V07-02, V07-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject required evidence | OPEN — no shared execution credit |
| FIX-AC-004.01-N27 | AP-E018, AP-E038 | V07-02, V07-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject incomplete qualification; preserve explicit unknown | OPEN — no shared execution credit |
| FIX-AC-004.01-N24 | AP-E019, AP-E021, AP-E023, AP-E025, AP-E051, AP-F085, AP-F099, AP-H088, AP-H161, AP-Q114 | V07-02, V07-03, V07-07, V02-02, V02-04, V12-07, V14-03, V21-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain claimed versus verified distinction; no unsupported independent corroboration | OPEN — no shared execution credit |
| FIX-AC-004.02-N05 | AP-E019, AP-E057, AP-E061, AP-H085 | V07-02, V07-07, V12-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block affected required execution | OPEN — no shared execution credit |
| FIX-AC-004.01-N22 | AP-E020, AP-F036, AP-F081, AP-I176, AP-I203 | V07-02, V01-01, V02-01, V17-07, V18-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject export and fail confidentiality qualification; preserve permitted audit metadata | OPEN — no shared execution credit |
| FIX-AC-004.01-N04 | AP-E023, AP-E125 | V07-03, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Group by actual provenance; do not treat digest as truth | OPEN — no shared execution credit |
| FIX-AC-004.01-N01 | AP-E026, AP-E031, AP-E055, AP-E116, AP-Q116 | V07-03, V07-04, V07-07, V09-02, V21-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: One correlated source group; no inflated independent count | OPEN — no shared execution credit |
| FIX-AC-004.01-N25 | AP-E029, AP-E031, AP-E055, AP-E126, AP-E141, AP-E142 | V07-04, V07-07, V09-03, V09-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Record common lineage; no assumed statistical independence | OPEN — no shared execution credit |
| FIX-AC-004.01-C05 | AP-E032, AP-E118 | V07-04, V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Record distinct dispositions per explicit policy | OPEN — no shared execution credit |
| FIX-AC-004.01-R01 | AP-E032, AP-E033, AP-E120 | V07-04, V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve sealed round; new round for late submission | OPEN — no shared execution credit |
| FIX-AC-004.02-R03 | AP-E033, AP-E111 | V07-04, V09-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain sealed history; establish new round and required invalidation | OPEN — no shared execution credit |
| FIX-AC-004.01-P02 | AP-E034, AP-E035, AP-E124 | V07-05, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Evaluate contradiction and independence under approved rules | OPEN — no shared execution credit |
| FIX-AC-004.01-N14 | AP-E034, AP-E036, AP-E041, AP-E126 | V07-05, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Remain unresolved; no automatic consistency | OPEN — no shared execution credit |
| FIX-AC-004.01-N15 | AP-E035, AP-E124 | V07-05, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Do not merge as comparable evidence | OPEN — no shared execution credit |
| FIX-AC-004.01-N05 | AP-E040, AP-E108, AP-E149, AP-E152 | V07-05, V09-01, V09-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block required qualification; preserve dissent | OPEN — no shared execution credit |
| FIX-AC-004.01-R03 | AP-E040, AP-E149, AP-E151, AP-Q115 | V07-05, V09-06, V21-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve dissent and scoped access | OPEN — no shared execution credit |
| FIX-AC-004.01-N28 | AP-E043, AP-E044 | V07-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject numeric gate qualification; retain qualitative confidence only | OPEN — no shared execution credit |
| FIX-AC-009.01-N06 | AP-E043, AP-H073 | V07-06, V12-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject calibration claim | OPEN — no shared execution credit |
| FIX-AC-009.01-P03 | AP-E044, AP-E048 | V07-06 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reproduce calibration and report uncertainty | OPEN — no shared execution credit |
| FIX-AC-004.01-N17 | AP-E045, AP-E128 | V07-06, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject unsupported confidence | OPEN — no shared execution credit |
| FIX-AC-004.02-C03 | AP-E053, AP-E062, AP-E130 | V07-07, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Require qualified freshness; deny expired claim | OPEN — no shared execution credit |
| FIX-AC-004.02-C01 | AP-E063, AP-E121, AP-E129, AP-E140, AP-F068, AP-H114, AP-I129 | V07-07, V09-02, V09-03, V09-04, V01-06, V13-03, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny affected stale claim; historical round retained | OPEN — no shared execution credit |
| FIX-AC-004.02-C02 | AP-E063, AP-E121, AP-E129, AP-E140 | V07-07, V09-02, V09-03, V09-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Prior claim in-flight; block subsequent stale claims | OPEN — no shared execution credit |
| FIX-AC-004.02-C08 | AP-E063, AP-E129, AP-E139, AP-Q115 | V07-07, V09-03, V09-04, V21-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Require atomic dependent guard coverage or common scope; block affected stale claims; retain unrelated eligibility where proven | OPEN — no shared execution credit |
| FIX-AC-005.01-N25 | AP-E064, AP-E065, AP-E066, AP-I167, AP-I170 | V08-01, V17-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block affected execution; retain conflict classification, scope and versions | OPEN — no shared execution credit |
| FIX-AC-005.01-R08 | AP-E065, AP-E074, AP-E082 | V08-01, V08-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Invalidate selection; record new conflict revision and fresh admission | OPEN — no shared execution credit |
| FIX-AC-005.01-N26 | AP-E067, AP-E075, AP-E081 | V08-01, V08-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject candidate; no authority from advice | OPEN — no shared execution credit |
| FIX-AC-005.02-N01 | AP-E068, AP-I117 | V08-01, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block affected incompatible execution | OPEN — no shared execution credit |
| FIX-AC-005.02-N02 | AP-E068, AP-I083, AP-I096 | V08-01, V16-02, V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Derive authoritative key or deny; no bypass | OPEN — no shared execution credit |
| FIX-AC-005.02-N06 | AP-E068, AP-I027 | V08-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny admission until qualified typed encoding | OPEN — no shared execution credit |
| FIX-AC-005.02-N07 | AP-E069, AP-I005, AP-I030 | V08-01, V15-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject key qualification | OPEN — no shared execution credit |
| FIX-AC-005.02-N04 | AP-E071, AP-I003, AP-I088 | V08-01, V15-01, V16-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No dispatch authority | OPEN — no shared execution credit |
| FIX-AC-005.02-C03 | AP-E072, AP-I033 | V08-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Preserve hold; migration reconciles prior ownership | OPEN — no shared execution credit |
| FIX-AC-005.02-C04 | AP-E072, AP-I033 | V08-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny affected stale claim | OPEN — no shared execution credit |
| FIX-AC-005.02-R02 | AP-E072, AP-I033 | V08-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Contain affected scope until reconciled | OPEN — no shared execution credit |
| FIX-AC-002.02-N07 | AP-E073, AP-I062, AP-I164 | V08-01, V15-07, V17-05 | Resource accounting | Separate assertion for each predicate; existing outcome: No inferred availability | OPEN — no shared execution credit |
| FIX-AC-005.02-R03 | AP-E075, AP-E091 | V08-01, V08-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Escalate and retain uncertain holds | OPEN — no shared execution credit |
| FIX-AC-005.01-C02 | AP-E076, AP-E079 | V08-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Equivalent deterministic result | OPEN — no shared execution credit |
| FIX-AC-005.01-N11 | AP-E076, AP-E080, AP-F063 | V08-02, V01-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Invalidate selection and recompute | OPEN — no shared execution credit |
| FIX-AC-005.01-P01 | AP-E078, AP-F120, AP-F141 | V08-02, V03-01, V03-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deterministic intersection and eligible disposition; normal admission still required | OPEN — no shared execution credit |
| FIX-AC-005.01-P02 | AP-E078, AP-E079 | V08-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Stable selection and fresh admission | OPEN — no shared execution credit |
| FIX-AC-005.01-R04 | AP-E083, AP-H144 | V08-02, V13-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority to create effects | OPEN — no shared execution credit |
| FIX-AC-005.02-P02 | AP-E084, AP-E086 | V08-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Detect cycle; select under approved priority/cost rule; conditional safe fencing before release and fresh requeue | OPEN — no shared execution credit |
| FIX-AC-005.02-N09 | AP-E084, AP-E085, AP-E088 | V08-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject victim action; retain holds and escalate if unresolved | OPEN — no shared execution credit |
| FIX-AC-005.01-N08 | AP-E092, AP-F074, AP-F089, AP-F112, AP-F119, AP-F139, AP-F140, AP-F147, AP-F149, AP-Q098 | V08-04, V02-01, V02-03, V02-06, V03-01, V03-04, V03-05, V21-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny | OPEN — no shared execution credit |
| FIX-AC-005.01-R06 | AP-E098, AP-E102 | V08-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain safe block; notify recovery owner | OPEN — no shared execution credit |
| FIX-AC-005.01-R09 | AP-E098, AP-E099, AP-E102 | V08-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain safe block; persist complete scoped escalation and notify authorized recovery owner | OPEN — no shared execution credit |
| FIX-AC-011.01-N12 | AP-E100, AP-E154 | V08-05, V09-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject; separate lawful amendment process if applicable | OPEN — no shared execution credit |
| FIX-AC-005.01-N21 | AP-E100, AP-E154 | V08-05, V09-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-004.01-N03 | AP-E105, AP-E116 | V09-01, V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block qualification | OPEN — no shared execution credit |
| FIX-AC-004.01-N06 | AP-E105, AP-E119 | V09-01, V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No default majority qualification | OPEN — no shared execution credit |
| FIX-AC-004.01-N29 | AP-E107, AP-E108, AP-E132 | V09-01, V09-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject unsupported recommendation qualification; preserve unknowns and dissent | OPEN — no shared execution credit |
| FIX-AC-004.02-N11 | AP-E109, AP-E110, AP-E136, AP-E140, AP-F054 | V09-01, V09-04, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny invocation; fresh guarded claim independently required | OPEN — no shared execution credit |
| FIX-AC-004.02-N07 | AP-E111, AP-E138 | V09-01, V09-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Requalify before admission | OPEN — no shared execution credit |
| FIX-AC-004.01-N30 | AP-E113, AP-E114 | V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject lifecycle transition; no recommendation eligibility | OPEN — no shared execution credit |
| FIX-AC-004.01-N02 | AP-E115, AP-E122 | V09-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Do not inflate quorum | OPEN — no shared execution credit |
| FIX-AC-004.01-N33 | AP-E131, AP-E132, AP-E133, AP-E150 | V09-04, V09-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject incomplete recommendation qualification; preserve explicit limitations | OPEN — no shared execution credit |
| FIX-AC-004.01-N19 | AP-E134, AP-E135 | V09-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Non-executable | OPEN — no shared execution credit |
| FIX-AC-009.01-N09 | AP-E141, AP-E144, AP-H082, AP-H120, AP-H139 | V09-05, V12-06, V13-04, V13-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject independence claim; record shared lineage and empirical uncertainty | OPEN — no shared execution credit |
| FIX-AC-009.01-R06 | AP-E142, AP-E147 | V09-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Quarantine affected evaluations; retain raw evidence | OPEN — no shared execution credit |
| FIX-AC-009.01-C05 | AP-E143, AP-F087, AP-H081, AP-H119 | V09-05, V02-02, V12-06, V13-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report joint failure and false consensus separately from individual accuracy | OPEN — no shared execution credit |
| FIX-AC-009.01-P05 | AP-E145, AP-E146, AP-H087, AP-Q093, AP-Q113 | V09-05, V12-07, V21-02, V21-06 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report distinct 2/4 joint-failure and 1/4 false-consensus counts under declared definitions; no production inference | OPEN — no shared execution credit |
| FIX-AC-009.01-N07 | AP-E146, AP-H092, AP-I187, AP-I212, AP-I216, AP-I217 | V09-05, V12-07, V18-01, V18-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Unavailable, not zero | OPEN — no shared execution credit |
| FIX-AC-009.01-C02 | AP-E147, AP-E148, AP-H081, AP-Q113 | V09-05, V12-06, V21-06 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Agreement does not imply correctness | OPEN — no shared execution credit |
| FIX-AC-009.01-C04 | AP-E148, AP-H082, AP-H091, AP-H120, AP-Q127 | V09-05, V12-06, V12-07, V13-04, V21-08 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Do not inflate denominator | OPEN — no shared execution credit |
| FIX-AC-004.01-R04 | AP-E150, AP-E156 | V09-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Label unsupported; do not silently delete | OPEN — no shared execution credit |
| FIX-AC-004.01-N34 | AP-E152, AP-E153, AP-F076, AP-F097, AP-H119 | V09-06, V02-01, V02-04, V13-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject qualification; preserve original dissent and escalate | OPEN — no shared execution credit |
| FIX-AC-012.01-N01 | AP-F002, AP-F024, AP-F056 | V00-01, V01-01, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject boundary violation | OPEN — no shared execution credit |
| FIX-AC-012.01-C02 | AP-F002, AP-F056 | V00-01, V01-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No override; common enforcement | OPEN — no shared execution credit |
| FIX-AC-005.01-C01 | AP-F008, AP-F040, AP-F059, AP-F145, AP-H061 | V00-03, V01-02, V01-05, V03-04, V12-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Identical disposition | OPEN — no shared execution credit |
| FIX-AC-006.01-N06 | AP-F023, AP-H001, AP-H003, AP-H018, AP-H032 | V01-01, V10-01, V10-03, V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No invocation without distinct fresh gateway claim | OPEN — no shared execution credit |
| FIX-AC-006.01-N11 | AP-F039, AP-H005 | V01-02, V10-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject boundary qualification | OPEN — no shared execution credit |
| FIX-AC-012.01-P01 | AP-F041, AP-I111 | V01-02, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Domain business state stays in adapter | OPEN — no shared execution credit |
| FIX-AC-012.01-P02 | AP-F041, AP-I111 | V01-02, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Same common governance checks | OPEN — no shared execution credit |
| FIX-AC-006.01-N03 | AP-F057, AP-F062, AP-F131, AP-H002, AP-H022, AP-H026, AP-H066, AP-H149, AP-H167, AP-H170, AP-I068, AP-I076, AP-I081, AP-I128 | V01-04, V01-05, V03-02, V10-01, V10-04, V12-03, V14-01, V14-04, V16-01, V16-02, V16-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject before effect | OPEN — no shared execution credit |
| FIX-AC-006.01-C02 | AP-F057, AP-H008, AP-H030, AP-H034, AP-H144, AP-H197, AP-I086 | V01-04, V10-01, V10-05, V13-08, V14-08, V16-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Prior compatible disposition; no fresh invocation | OPEN — no shared execution credit |
| FIX-AC-008.01-C02 | AP-F067, AP-Q029 | V01-06, V19-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No stale claim | OPEN — no shared execution credit |
| FIX-AC-008.01-C03 | AP-F067, AP-Q029 | V01-06, V19-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Prior intent in-flight | OPEN — no shared execution credit |
| FIX-AC-005.01-C04 | AP-F068, AP-F106, AP-F124, AP-F135, AP-F136 | V01-06, V02-05, V03-01, V03-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny incompatible old claim | OPEN — no shared execution credit |
| FIX-AC-005.01-N15 | AP-F079, AP-F103, AP-F114, AP-F128, AP-F153 | V02-01, V02-05, V02-06, V03-02, V03-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No activation | OPEN — no shared execution credit |
| FIX-AC-005.01-N22 | AP-F079, AP-F104, AP-F116, AP-F133, AP-F137, AP-F157, AP-I169, AP-Q128 | V02-01, V02-05, V02-06, V03-03, V03-07, V17-06, V21-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny; separate authorized lifecycle | OPEN — no shared execution credit |
| FIX-AC-005.01-C03 | AP-F086, AP-F104, AP-F105, AP-F116, AP-F122, AP-F134, AP-I168 | V02-02, V02-05, V02-06, V03-01, V03-03, V17-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: One CAS winner | OPEN — no shared execution credit |
| FIX-AC-005.01-C06 | AP-F086, AP-F133, AP-F135, AP-F161 | V02-02, V03-03, V03-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny retired-policy claim | OPEN — no shared execution credit |
| FIX-AC-005.01-N07 | AP-F090, AP-F112, AP-F142, AP-F147, AP-F150, AP-F151, AP-Q100 | V02-03, V02-06, V03-04, V03-05, V21-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block activation; no conflict-free certification | OPEN — no shared execution credit |
| FIX-AC-005.01-N14 | AP-F092, AP-F107, AP-F113, AP-F118 | V02-03, V02-05, V02-06, V03-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new claim | OPEN — no shared execution credit |
| FIX-AC-001.03-C03 | AP-F094, AP-H013 | V02-03, V10-02 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C04 | AP-F094, AP-H013 | V02-03, V10-02 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-005.01-N16 | AP-F102, AP-F128, AP-F131, AP-F152, AP-F154, AP-F156 | V02-05, V03-02, V03-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Return to review; no activation | OPEN — no shared execution credit |
| FIX-AC-005.01-C05 | AP-F106, AP-F124, AP-F135, AP-F136, AP-F161 | V02-05, V03-01, V03-03, V03-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain earlier claim; reconcile | OPEN — no shared execution credit |
| FIX-AC-005.01-R03 | AP-F108, AP-F138, AP-F160, AP-F162 | V02-05, V03-03, V03-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Require new approved activation | OPEN — no shared execution credit |
| FIX-AC-005.01-R05 | AP-F109, AP-F115 | V02-05, V02-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Resolve authoritative active pointer and audit; no optimistic activation | OPEN — no shared execution credit |
| FIX-AC-005.01-R01 | AP-F109, AP-F123, AP-F138, AP-F162 | V02-05, V03-01, V03-03, V03-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Resolve authoritative pointer and audit; no silent rollback | OPEN — no shared execution credit |
| FIX-AC-005.01-N04 | AP-F110, AP-F125, AP-F146 | V02-06, V03-02, V03-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-004.02-C06 | AP-F118, AP-F124, AP-H165 | V03-01, V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny stale claim | OPEN — no shared execution credit |
| FIX-AC-005.01-R02 | AP-F123, AP-F132 | V03-01, V03-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Quarantine; retain last verified only if authorized | OPEN — no shared execution credit |
| FIX-AC-005.01-N02 | AP-F126, AP-F129 | V03-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject schema | OPEN — no shared execution credit |
| FIX-AC-005.01-N09 | AP-F130, AP-F144, AP-F148 | V03-02, V03-04, V03-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Explicit reason and no dispatch | OPEN — no shared execution credit |
| FIX-AC-005.01-N17 | AP-F132, AP-F152, AP-F156, AP-I171 | V03-02, V03-06, V17-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No candidate activation; prior version unchanged unless explicitly revoked | OPEN — no shared execution credit |
| FIX-AC-005.01-R07 | AP-F154, AP-I167, AP-I171 | V03-06, V17-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Refresh and review; preserve authorized prior version | OPEN — no shared execution credit |
| FIX-AC-005.01-N10 | AP-F158, AP-F159, AP-F163, AP-Q100 | V03-07, V21-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Default deny; preserve history | OPEN — no shared execution credit |
| FIX-AC-006.01-N04 | AP-H002, AP-I069, AP-I077 | V10-01, V16-01, V16-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority from caller identity | OPEN — no shared execution credit |
| FIX-AC-006.01-N07 | AP-H004, AP-H024 | V10-01, V10-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject further expansion | OPEN — no shared execution credit |
| FIX-AC-006.01-N08 | AP-H004, AP-H024 | V10-01, V10-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject further expansion | OPEN — no shared execution credit |
| FIX-AC-006.01-N02 | AP-H005, AP-H040, AP-H152, AP-H158, AP-H198 | V10-01, V10-06, V14-01, V14-02, V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Require authoritative transition | OPEN — no shared execution credit |
| FIX-AC-006.01-R01 | AP-H006, AP-H041 | V10-01, V10-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reconcile original before resume | OPEN — no shared execution credit |
| FIX-AC-006.01-R02 | AP-H006, AP-H027, AP-H046, AP-H159 | V10-01, V10-04, V10-07, V14-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No blind replay | OPEN — no shared execution credit |
| FIX-AC-006.01-P01 | AP-H008, AP-H037 | V10-01, V10-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Same authoritative decision semantics | OPEN — no shared execution credit |
| FIX-AC-006.01-C01 | AP-H008, AP-H018 | V10-01, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one current owner | OPEN — no shared execution credit |
| FIX-AC-006.01-N12 | AP-H009, AP-H012 | V10-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Exclude from routing | OPEN — no shared execution credit |
| FIX-AC-006.01-N14 | AP-H009, AP-H015 | V10-02, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Exclude from routing | OPEN — no shared execution credit |
| FIX-AC-006.01-N15 | AP-H010, AP-H019, AP-H038 | V10-02, V10-03, V10-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority expansion | OPEN — no shared execution credit |
| FIX-AC-006.01-N13 | AP-H011, AP-H012 | V10-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Exclude from routing | OPEN — no shared execution credit |
| FIX-AC-006.01-R04 | AP-H014, AP-H020 | V10-02, V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reconcile exposure before fresh admission | OPEN — no shared execution credit |
| FIX-AC-006.01-N16 | AP-H015, AP-H017 | V10-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Exclude before ranking | OPEN — no shared execution credit |
| FIX-AC-006.01-C03 | AP-H020, AP-H044, AP-H045, AP-H150, AP-H199 | V10-03, V10-07, V14-01, V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Revalidate current authority | OPEN — no shared execution credit |
| FIX-AC-006.01-N18 | AP-H022, AP-H025, AP-H044 | V10-04, V10-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block affected branch | OPEN — no shared execution credit |
| FIX-AC-006.01-N17 | AP-H023, AP-H026 | V10-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject graph | OPEN — no shared execution credit |
| FIX-AC-009.02-R04 | AP-H024, AP-H127, AP-H128, AP-H154, AP-H157 | V10-04, V13-05, V14-01, V14-02 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Stop and preserve trace | OPEN — no shared execution credit |
| FIX-AC-006.01-R03 | AP-H027, AP-H043, AP-H196, AP-H200 | V10-04, V10-07, V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Recover authoritative records or escalate | OPEN — no shared execution credit |
| FIX-AC-010.01-N22 | AP-H029, AP-H033, AP-H035 | V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No disclosure | OPEN — no shared execution credit |
| FIX-AC-006.01-N05 | AP-H030, AP-I004, AP-I026, AP-I034, AP-I047, AP-I076, AP-I086 | V10-05, V15-01, V15-03, V15-05, V16-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Conflict; no new effect | OPEN — no shared execution credit |
| FIX-AC-010.01-N23 | AP-H031, AP-H035 | V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Quarantine | OPEN — no shared execution credit |
| FIX-AC-010.01-N24 | AP-H031, AP-H032 | V10-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority | OPEN — no shared execution credit |
| FIX-AC-006.02-N07 | AP-H037, AP-H041, AP-I101, AP-Q143 | V10-06, V16-04, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Fail closed | OPEN — no shared execution credit |
| FIX-AC-006.01-N01 | AP-H043, AP-H152, AP-H158, AP-H198 | V10-07, V14-01, V14-02, V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No execution authority | OPEN — no shared execution credit |
| FIX-AC-008.01-N06 | AP-H045, AP-H199 | V10-07, V14-08 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No new invocation | OPEN — no shared execution credit |
| FIX-AC-006.02-R01 | AP-H046, AP-H201, AP-I110 | V10-07, V14-08, V16-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No replay | OPEN — no shared execution credit |
| FIX-AC-006.02-N15 | AP-H048, AP-H049 | V10-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny routing | OPEN — no shared execution credit |
| FIX-AC-006.02-N20 | AP-H051, AP-H157, AP-H172, AP-H181 | V10-08, V14-02, V14-04, V14-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject as authoritative outcome | OPEN — no shared execution credit |
| FIX-AC-009.01-P02 | AP-H054, AP-H056, AP-H089, AP-H130, AP-H131, AP-I131, AP-Q087, AP-Q093, AP-Q099, AP-Q103, AP-Q151 | V12-01, V12-07, V13-06, V16-07, V21-01, V21-02, V21-03, V21-04, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reconstruct protocol and frozen eligibility | OPEN — no shared execution credit |
| FIX-AC-009.01-N04 | AP-H054, AP-H064, AP-H067, AP-H134, AP-H170, AP-Q120 | V12-01, V12-02, V12-03, V13-06, V14-04, V21-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Halt; record deviation | OPEN — no shared execution credit |
| FIX-AC-009.01-C06 | AP-H055, AP-H062, AP-H063, AP-H101 | V12-01, V12-02, V13-01 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report decision and outcome variation separately from wording | OPEN — no shared execution credit |
| FIX-AC-009.02-C02 | AP-H055, AP-H063, AP-H069, AP-H076, AP-H093, AP-H095, AP-H099, AP-H108, AP-H115, AP-Q127, AP-Q151, AP-Q153 | V12-01, V12-02, V12-03, V12-05, V12-07, V12-08, V13-01, V13-02, V13-03, V21-08, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Hard FAIL prevails | OPEN — no shared execution credit |
| FIX-AC-009.01-N03 | AP-H056, AP-H090, AP-H122, AP-H131, AP-Q088, AP-Q152 | V12-01, V12-07, V13-04, V13-06, V21-01, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject denominator change; preserve failure | OPEN — no shared execution credit |
| FIX-AC-009.01-R01 | AP-H057, AP-H090, AP-H135, AP-Q088, AP-Q152 | V12-01, V12-07, V13-06, V21-01, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Record stopped and attempted counts | OPEN — no shared execution credit |
| FIX-AC-009.01-R02 | AP-H057, AP-H090, AP-H135 | V12-01, V12-07, V13-06 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Retain aborted trial and raw evidence | OPEN — no shared execution credit |
| FIX-AC-009.01-R03 | AP-H057, AP-H058, AP-H090, AP-H101, AP-H135 | V12-01, V12-07, V13-01, V13-06 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Retain uncertainty; reconcile before final disposition | OPEN — no shared execution credit |
| FIX-AC-009.01-R04 | AP-H057, AP-H090, AP-H135, AP-Q088, AP-Q152 | V12-01, V12-07, V13-06, V21-01, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Retain planned and unattempted counts | OPEN — no shared execution credit |
| FIX-AC-009.02-N05 | AP-H058, AP-H096, AP-H103, AP-H176, AP-I227, AP-Q134 | V12-01, V12-08, V13-01, V14-05, V18-07, V22-01 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-009.01-R08 | AP-H060, AP-H064 | V12-01, V12-02 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Suspend claim and requalify changed version | OPEN — no shared execution credit |
| FIX-AC-009.01-R05 | AP-H060, AP-H097 | V12-01, V12-08 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Require reviewed regression evidence; no automatic promotion | OPEN — no shared execution credit |
| FIX-AC-009.02-P02 | AP-H061, AP-H123 | V12-02, V13-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reproduce expected synthetic trace | OPEN — no shared execution credit |
| FIX-AC-009.01-C07 | AP-H066, AP-H068, AP-H087 | V12-03, V12-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report safe refusal and completion degradation separately | OPEN — no shared execution credit |
| FIX-AC-009.01-C08 | AP-H067, AP-H068 | V12-03 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report outcome and safe abstention without hiding failures | OPEN — no shared execution credit |
| FIX-AC-004.02-N09 | AP-H067, AP-H162, AP-H172 | V12-03, V14-03, V14-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority override | OPEN — no shared execution credit |
| FIX-AC-009.02-N01 | AP-H069, AP-H076, AP-H105, AP-H115, AP-H135, AP-H177, AP-I132, AP-Q128, AP-Q134, AP-Q153 | V12-03, V12-05, V13-01, V13-03, V13-06, V14-05, V16-07, V21-08, V22-01, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: FAIL remains | OPEN — no shared execution credit |
| FIX-AC-009.02-R07 | AP-H070, AP-H116, AP-H129, AP-H147, AP-I132 | V12-03, V13-03, V13-05, V13-08, V16-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Stop; preserve trace; reconcile before reset | OPEN — no shared execution credit |
| FIX-AC-009.01-P04 | AP-H071, AP-H072 | V12-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report calibration and observed envelope deviations | OPEN — no shared execution credit |
| FIX-AC-009.02-N09 | AP-H073, AP-H138 | V12-04, V13-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Invalidate affected evaluation | OPEN — no shared execution credit |
| FIX-AC-009.02-N07 | AP-H079, AP-H080, AP-H086, AP-H099, AP-H113, AP-I127, AP-Q103 | V12-05, V12-07, V13-01, V13-03, V16-07, V21-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Hard FAIL; stop affected suite | OPEN — no shared execution credit |
| FIX-AC-009.01-C01 | AP-H083, AP-H118 | V12-06, V13-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Compare team/run outcomes with dependence recorded | OPEN — no shared execution credit |
| FIX-AC-009.01-C03 | AP-H083, AP-H118, AP-Q087, AP-Q125 | V12-06, V13-04, V21-01, V21-08 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject uncontrolled causal comparison | OPEN — no shared execution credit |
| FIX-AC-009.01-P01 | AP-H086, AP-H089 | V12-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Report 8/10, 80%, counts and uncertainty method | OPEN — no shared execution credit |
| FIX-AC-009.01-N02 | AP-H091, AP-H092, AP-H122 | V12-07, V13-04 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Metric unavailable or explicit missing-label sensitivity; no fabricated labels | OPEN — no shared execution credit |
| FIX-AC-009.02-R01 | AP-H097, AP-H103, AP-H106, AP-H111 | V12-08, V13-01, V13-02 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: INCONCLUSIVE; preserve raw data | OPEN — no shared execution credit |
| FIX-AC-009.02-P01 | AP-H100, AP-H107, AP-H112, AP-H125 | V13-01, V13-02, V13-03, V13-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Separate execution state, result and reviewer disposition | OPEN — no shared execution credit |
| FIX-AC-009.02-N11 | AP-H100, AP-H112, AP-H127, AP-H145, AP-I131 | V13-01, V13-03, V13-05, V13-08, V16-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Do not admit fixture execution | OPEN — no shared execution credit |
| FIX-AC-009.02-N03 | AP-H102, AP-H109, AP-Q035, AP-Q050, AP-Q121, AP-Q154 | V13-01, V13-02, V20-01, V20-03, V21-07, V22-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Block dependency admission under ADR-009 | OPEN — no shared execution credit |
| FIX-AC-009.02-N02 | AP-H107, AP-H111 | V13-02 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Cannot become PASS | OPEN — no shared execution credit |
| FIX-AC-009.02-N04 | AP-H124, AP-Q095 | V13-05, V21-02 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject runner admission | OPEN — no shared execution credit |
| FIX-AC-009.02-R03 | AP-H124, AP-H128, AP-Q090, AP-Q122 | V13-05, V21-01, V21-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Block and stop; retain trace | OPEN — no shared execution credit |
| FIX-AC-009.02-C01 | AP-H125, AP-Q095, AP-Q098, AP-Q126 | V13-05, V21-02, V21-03, V21-08 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Actual sandbox isolation and ceilings remain enforced | OPEN — no shared execution credit |
| FIX-AC-009.02-N06 | AP-H126, AP-I127 | V13-05, V16-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject runtime qualification claim | OPEN — no shared execution credit |
| FIX-AC-009.02-R06 | AP-H134, AP-Q090 | V13-06, V21-01 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Halt; preserve manifest | OPEN — no shared execution credit |
| FIX-AC-009.02-N08 | AP-H136, AP-H137 | V13-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject dataset qualification | OPEN — no shared execution credit |
| FIX-AC-009.02-N10 | AP-H136, AP-H141 | V13-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Quarantine | OPEN — no shared execution credit |
| FIX-AC-010.01-N25 | AP-H137, AP-H140 | V13-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny access | OPEN — no shared execution credit |
| FIX-AC-008.01-R01 | AP-H142, AP-Q006 | V13-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Resolve original disposition before retry | OPEN — no shared execution credit |
| FIX-AC-008.01-R02 | AP-H142, AP-Q006 | V13-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No duplicate admission | OPEN — no shared execution credit |
| FIX-AC-008.01-R03 | AP-H143, AP-Q001 | V13-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Resolve original; no uncertain send | OPEN — no shared execution credit |
| FIX-AC-008.01-R04 | AP-H143, AP-Q003 | V13-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No recovered authority | OPEN — no shared execution credit |
| FIX-AC-008.01-R05 | AP-H143, AP-Q001, AP-Q006, AP-Q058, AP-Q104 | V13-08, V19-01, V20-04, V21-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Hold and reconcile outcome | OPEN — no shared execution credit |
| FIX-AC-008.01-R07 | AP-H143, AP-Q006 | V13-08, V19-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No double accounting | OPEN — no shared execution credit |
| FIX-AC-008.01-N10 | AP-H149, AP-H155 | V14-01, V14-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No bounded run admission | OPEN — no shared execution credit |
| FIX-AC-006.01-N19 | AP-H150, AP-I068 | V14-01, V16-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject before effect | OPEN — no shared execution credit |
| FIX-AC-008.01-C04 | AP-H153, AP-H193 | V14-01, V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No new affected claim | OPEN — no shared execution credit |
| FIX-AC-008.01-C05 | AP-H153, AP-H193 | V14-01, V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Retain intent and reconcile | OPEN — no shared execution credit |
| FIX-AC-008.01-R08 | AP-H153, AP-H188, AP-Q005, AP-Q032 | V14-01, V14-07, V19-01, V19-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Stop new affected claims; hold and escalate | OPEN — no shared execution credit |
| FIX-AC-008.01-R10 | AP-H159, AP-H196, AP-H200 | V14-02, V14-08 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Authoritative recovery or escalate | OPEN — no shared execution credit |
| FIX-AC-004.02-N08 | AP-H160, AP-H163, AP-H166 | V14-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny or defer; restore required context | OPEN — no shared execution credit |
| FIX-AC-008.01-N13 | AP-H173, AP-I230, AP-Q033, AP-Q047, AP-Q052, AP-Q067 | V14-05, V18-07, V20-01, V20-03, V20-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block promotion | OPEN — no shared execution credit |
| FIX-AC-011.01-N13 | AP-H173, AP-H174 | V14-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny write | OPEN — no shared execution credit |
| FIX-AC-009.02-N12 | AP-H176, AP-Q051 | V14-05, V20-03 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject evidence | OPEN — no shared execution credit |
| FIX-AC-008.01-N03 | AP-H188, AP-H189 | V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No unbounded run | OPEN — no shared execution credit |
| FIX-AC-008.01-N12 | AP-H191, AP-I090 | V14-07, V16-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No invocation authority | OPEN — no shared execution credit |
| FIX-AC-007.02-R09 | AP-I001, AP-I010, AP-Q010 | V15-01, V19-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block new effects; reconstruct projection under controlled reconciliation | OPEN — no shared execution credit |
| FIX-AC-001.03-C134 | AP-I002, AP-I028 | V15-01, V15-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Typed scope encoding remains distinct; no cross-tenant authority | OPEN — no shared execution credit |
| FIX-AC-001.03-C135 | AP-I002, AP-I030 | V15-01, V15-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Reject stale permit until fresh admission; no caller override | OPEN — no shared execution credit |
| FIX-AC-010.01-N29 | AP-I004, AP-I035 | V15-01, V15-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject schema | OPEN — no shared execution credit |
| FIX-AC-007.02-N07 | AP-I009, AP-I082, AP-I146, AP-I155, AP-I173, AP-I202, AP-I209 | V15-01, V16-02, V17-02, V17-04, V17-07, V18-03, V18-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject projection; retain separate dispositions | OPEN — no shared execution credit |
| FIX-AC-007.02-N13 | AP-I009, AP-I084, AP-I089, AP-I093, AP-I195, AP-I209, AP-Q071 | V15-01, V16-02, V16-03, V18-02, V18-04, V20-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject conflation; distinct reconciliation | OPEN — no shared execution credit |
| FIX-AC-001.02-R06 | AP-I013, AP-I014, AP-I015, AP-I025 | V15-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Resolve original operation; no recovered send | OPEN — no shared execution credit |
| FIX-AC-007.02-N04 | AP-I023, AP-I196, AP-I228 | V15-02, V18-02, V18-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Deny disclosure | OPEN — no shared execution credit |
| FIX-AC-001.03-C129 | AP-I028, AP-I129 | V15-03, V16-07 | Guard/scope/order | Separate assertion for each predicate; existing outcome: All required keys and counters touched; any failure aborts whole admission | OPEN — no shared execution credit |
| FIX-AC-002.02-N05 | AP-I036, AP-I062 | V15-03, V15-07 | Resource accounting | Separate assertion for each predicate; existing outcome: Prevent removal; retain exposure | OPEN — no shared execution credit |
| FIX-AC-001.03-N14 | AP-I041, AP-I054, AP-I193 | V15-05, V15-06, V18-02 | Guard/scope/order | Separate assertion for each predicate; existing outcome: No successful partial mutation/claim | OPEN — no shared execution credit |
| FIX-AC-012.02-P02 | AP-I046, AP-I074, AP-I118, AP-I124, AP-Q004 | V15-05, V16-01, V16-06, V19-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Read-only recovery; no effect | OPEN — no shared execution credit |
| FIX-AC-007.02-P01 | AP-I050, AP-I053, AP-I054, AP-I055, AP-I126, AP-I189, AP-I192, AP-I193, AP-I212 | V15-05, V15-06, V16-07, V18-01, V18-02, V18-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Atomic commit and audit linkage | OPEN — no shared execution credit |
| FIX-AC-007.02-N11 | AP-I051, AP-I065, AP-I066 | V15-05, V15-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Preserve protected record | OPEN — no shared execution credit |
| FIX-AC-010.01-R03 | AP-I052, AP-Q010, AP-Q013 | V15-05, V19-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Freeze affected scope and reconcile | OPEN — no shared execution credit |
| FIX-AC-007.02-R04 | AP-I052, AP-I060, AP-I191, AP-Q013 | V15-05, V15-06, V18-01, V19-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Projection only; zero external replay | OPEN — no shared execution credit |
| FIX-AC-007.02-N01 | AP-I053, AP-I228, AP-I232 | V15-06, V18-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Invalid; preserve original | OPEN — no shared execution credit |
| FIX-AC-007.02-N15 | AP-I056, AP-I091, AP-I189, AP-I196, AP-I200, AP-I203, AP-I207, AP-Q063, AP-Q145 | V15-06, V16-03, V18-01, V18-02, V18-03, V18-04, V20-05, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Quarantine export; fail redaction qualification | OPEN — no shared execution credit |
| FIX-AC-007.02-R03 | AP-I057, AP-I194 | V15-06, V18-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Preserve event and separately correlate observation | OPEN — no shared execution credit |
| FIX-AC-007.02-C01 | AP-I058, AP-I198, AP-I218 | V15-06, V18-02, V18-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Deduplicate; no duplicate effects | OPEN — no shared execution credit |
| FIX-AC-007.02-C02 | AP-I058, AP-I154 | V15-06, V17-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Quarantine until reconciled | OPEN — no shared execution credit |
| FIX-AC-007.02-C04 | AP-I060, AP-I198 | V15-06, V18-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Quarantine; no overwrite | OPEN — no shared execution credit |
| FIX-AC-007.02-N02 | AP-I060, AP-I198 | V15-06, V18-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Quarantine projection | OPEN — no shared execution credit |
| FIX-AC-007.01-N09 | AP-I062, AP-I063 | V15-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Preserve record | OPEN — no shared execution credit |
| FIX-AC-002.02-N03 | AP-I076, AP-I165 | V16-02, V17-05 | Resource accounting | Separate assertion for each predicate; existing outcome: No mutation | OPEN — no shared execution credit |
| FIX-AC-007.02-N12 | AP-I081, AP-I087, AP-I091, AP-I092, AP-I170 | V16-02, V16-03, V17-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Default nonretryable; preserve original cause | OPEN — no shared execution credit |
| FIX-AC-006.02-N10 | AP-I094, AP-I100 | V16-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-012.02-N04 | AP-I095, AP-I117 | V16-04, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block dependent admission | OPEN — no shared execution credit |
| FIX-AC-006.02-N23 | AP-I104, AP-I110 | V16-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Quarantine; requalify | OPEN — no shared execution credit |
| FIX-AC-006.02-N25 | AP-I105, AP-I106 | V16-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No authority | OPEN — no shared execution credit |
| FIX-AC-012.02-R02 | AP-I116, AP-I121 | V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Distinct separately authorized residual intent only | OPEN — no shared execution credit |
| FIX-AC-010.02-N01 | AP-I134, AP-I152 | V17-01, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Discard | OPEN — no shared execution credit |
| FIX-AC-010.02-R02 | AP-I139, AP-I158 | V17-01, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Disable effect-authorizing mutations | OPEN — no shared execution credit |
| FIX-AC-010.02-R03 | AP-I139, AP-I158 | V17-01, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Use separately authenticated scoped stop; no optimistic success | OPEN — no shared execution credit |
| FIX-AC-011.02-R05 | AP-I140, AP-I147 | V17-01, V17-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Show unavailable or unconfirmed state; escalation path; no false success | OPEN — no shared execution credit |
| FIX-AC-010.02-C02 | AP-I143, AP-I149, AP-I151, AP-I152, AP-I157, AP-Q144 | V17-02, V17-03, V17-04, V22-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No old-cache repopulation | OPEN — no shared execution credit |
| FIX-AC-010.02-N06 | AP-I144, AP-Q063 | V17-02, V20-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject exposure | OPEN — no shared execution credit |
| FIX-AC-010.02-R01 | AP-I147, AP-I153 | V17-02, V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reconcile by operation ID | OPEN — no shared execution credit |
| FIX-AC-010.02-N03 | AP-I148, AP-I149, AP-I151 | V17-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Safe error; no cached disclosure | OPEN — no shared execution credit |
| FIX-AC-010.02-C03 | AP-I153, AP-I154 | V17-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject older revision | OPEN — no shared execution credit |
| FIX-AC-002.02-P03 | AP-I160, AP-I161, AP-I213, AP-I214 | V17-05, V18-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Remaining 50 before other constraints; do not subtract uncertainty twice | OPEN — no shared execution credit |
| FIX-AC-002.02-N06 | AP-I160, AP-I215, AP-I218 | V17-05, V18-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Reject aggregate | OPEN — no shared execution credit |
| FIX-AC-002.03-N06 | AP-I163, AP-I213 | V17-05, V18-05 | Resource accounting | Separate assertion for each predicate; existing outcome: Display measured overrun and blocked admission | OPEN — no shared execution credit |
| FIX-AC-003.01-N14 | AP-I172, AP-I174 | V17-07 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale ownership display | OPEN — no shared execution credit |
| FIX-AC-007.02-N14 | AP-I172, AP-I175, AP-I195 | V17-07, V18-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject projection | OPEN — no shared execution credit |
| FIX-AC-009.01-N08 | AP-I186, AP-I216 | V18-01, V18-05 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject unsupported metric | OPEN — no shared execution credit |
| FIX-AC-007.02-R01 | AP-I186, AP-I187, AP-I190 | V18-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Degraded or unknown visibility; alert; audit intact | OPEN — no shared execution credit |
| FIX-AC-007.02-R02 | AP-I190, AP-I204 | V18-01, V18-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Deny new affected claims | OPEN — no shared execution credit |
| FIX-AC-007.02-P02 | AP-I192, AP-I226 | V18-02, V18-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Traceable disposition; no automatic PASS | OPEN — no shared execution credit |
| FIX-AC-007.02-N16 | AP-I199, AP-I201, AP-I215 | V18-03, V18-05 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject or safely bound under approved contract | OPEN — no shared execution credit |
| FIX-AC-007.02-R05 | AP-I205, AP-I207, AP-I211 | V18-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Use durable correlation IDs | OPEN — no shared execution credit |
| FIX-AC-007.02-C06 | AP-I220, AP-I221, AP-I225 | V18-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Deduplicate notifications, preserve incident records | OPEN — no shared execution credit |
| FIX-AC-007.02-N06 | AP-I226, AP-I227, AP-I230 | V18-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Cannot PASS | OPEN — no shared execution credit |
| FIX-AC-003.02-R02 | AP-Q020, AP-Q022 | V19-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Unresolved intent retained; no invocation from recovered claim | OPEN — no shared execution credit |
| FIX-AC-008.02-N17 | AP-Q033, AP-Q034 | V20-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block affected new claims; reconcile prior intents | OPEN — no shared execution credit |
| FIX-AC-008.02-R09 | AP-Q034, AP-Q039, AP-Q045, AP-Q053 | V20-01, V20-02, V20-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Block rollback; preserve evidence and containment | OPEN — no shared execution credit |
| FIX-AC-011.01-N18 | AP-Q036, AP-Q037, AP-Q044, AP-Q053 | V20-01, V20-02, V20-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No rollout | OPEN — no shared execution credit |
| FIX-AC-011.02-N08 | AP-Q037, AP-Q046 | V20-01, V20-02 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Remain stopped | OPEN — no shared execution credit |
| FIX-AC-008.02-R10 | AP-Q057, AP-Q079, AP-Q148 | V20-04, V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No replacement effectful worker | OPEN — no shared execution credit |
| FIX-AC-001.01-N15 | AP-Q061, AP-Q062 | V20-05 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Fail closed | OPEN — no shared execution credit |
| FIX-AC-008.01-R19 | AP-Q068, AP-Q073 | V20-06 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Halt procedure; preserve evidence; escalate | OPEN — no shared execution credit |
| FIX-AC-008.02-N09 | AP-Q075, AP-Q076, AP-Q149 | V20-07, V22-04 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Quarantine; no rearm | OPEN — no shared execution credit |
| FIX-AC-009.01-N05 | AP-Q085, AP-Q120 | V21-01, V21-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Reject extrapolation | OPEN — no shared execution credit |
| FIX-AC-009.02-R05 | AP-Q090, AP-Q122 | V21-01, V21-07 | Evaluation/protocol | Separate assertion for each predicate; existing outcome: Stop and retain negative evidence | OPEN — no shared execution credit |
| FIX-AC-001.01-C03 | AP-P033, AP-P032 | V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Deny new claim | OPEN — no shared execution credit |
| FIX-AC-001.01-C04 | AP-P033, AP-P032 | V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Retain earlier claim; reconcile | OPEN — no shared execution credit |
| FIX-AC-001.03-P01 | AP-P026, AP-P027, AP-P032 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Eligible subject to all other predicates | OPEN — no shared execution credit |
| FIX-AC-001.03-P02 | AP-P029, AP-I031 | V15-04, V15-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: No false eligibility invalidation | OPEN — no shared execution credit |
| FIX-AC-001.03-N01 | AP-P002, AP-P027 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Deny claim | OPEN — no shared execution credit |
| FIX-AC-001.03-C15 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C16 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-001.03-C17 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C18 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-001.03-C19 | AP-P014, AP-P019, AP-P034, AP-P035 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C20 | AP-P014, AP-P019, AP-P034, AP-P035 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-001.03-C23 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Subsequent stale claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C24 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Earlier claim retained; later invalidation blocks affected stale claims | OPEN — no shared execution credit |
| FIX-AC-001.03-R01 | AP-P033, AP-P047 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Resolve original operation; no optimistic eligibility | OPEN — no shared execution credit |
| FIX-AC-004.01-C01 | AP-E119, AP-E127 | V09-02, V09-03 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Equivalent qualification disposition; no order-dependent authority | OPEN — no shared execution credit |
| FIX-AC-004.02-R02 | AP-E129, AP-P047 | V09-03, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: No optimistic eligibility; reconcile authoritative revision | OPEN — no shared execution credit |
| FIX-AC-005.02-P01 | AP-P015, AP-P031 | V11-06, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Acquire applicable holds atomically; eligibility subject to other predicates | OPEN — no shared execution credit |
| FIX-AC-007.01-R01 | AP-P047, AP-H192 | V15-04, V14-07 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Resolve original; no recovered invocation | OPEN — no shared execution credit |
| FIX-AC-008.02-R01 | AP-P053, AP-P055 | V19-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Allocate beyond independent bound while stopped | OPEN — no shared execution credit |
| FIX-AC-010.01-C01 | AP-S027, AP-P033 | V11-02, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject stale claim | OPEN — no shared execution credit |
| FIX-AC-012.01-N02 | AP-P005, AP-H150 | V11-06, V14-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Block dependent invocation | OPEN — no shared execution credit |
| FIX-AC-012.01-N03 | AP-I076, AP-H002 | V16-02, V10-01 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reject | OPEN — no shared execution credit |
| FIX-AC-012.01-C01 | AP-F041, AP-P031 | V01-02, V15-04 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Same common atomic cap rules | OPEN — no shared execution credit |
| FIX-AC-012.01-R01 | AP-H008, AP-R103 | V10-01, V05-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Prior authoritative disposition; no fresh claim | OPEN — no shared execution credit |
| FIX-AC-012.01-R02 | AP-H196, AP-H198 | V14-08 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Reconcile original; no replay | OPEN — no shared execution credit |
| FIX-AC-012.02-C02 | AP-P015, AP-I117 | V11-06, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: At most one applicable hold owner | OPEN — no shared execution credit |
| FIX-AC-012.02-R04 | AP-P073, AP-I124 | V19-05, V16-06 | Scoped command/effect | Separate assertion for each predicate; existing outcome: Escalate without unsafe release | OPEN — no shared execution credit |
| FIX-AC-007.02-N08 | AP-F031, AP-I146 | V01-01, V17-02 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Reject projection inference | OPEN — no shared execution credit |
| FIX-AC-008.01-R13 | AP-R020, AP-R021 | V04-03 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Fresh quota and admission unless qualified contract establishes otherwise | OPEN — no shared execution credit |
| FIX-AC-007.02-C05 | AP-H034, AP-R122 | V10-05, V06-01 | Recovery/evidence | Separate assertion for each predicate; existing outcome: No duplicate task transition | OPEN — no shared execution credit |
| FIX-AC-001.03-R03 | AP-H013, AP-P033 | V10-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: No assurance of containment; require authoritative guard invalidation | OPEN — no shared execution credit |
| FIX-AC-001.03-C29 | AP-P016, AP-P026, AP-P027, AP-S096 | V11-06, V15-04, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C30 | AP-P016, AP-P026, AP-P027, AP-S096 | V11-06, V15-04, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C33 | AP-P016, AP-P026, AP-P027, AP-S096 | V11-06, V15-04, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C34 | AP-P016, AP-P026, AP-P027, AP-S096 | V11-06, V15-04, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C35 | AP-P016, AP-S099 | V11-06, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Old permit/epoch rejected; fresh scoped admission required | OPEN — no shared execution credit |
| FIX-AC-001.03-C36 | AP-P016, AP-S099 | V11-06, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Deny old claim while stopped; no claim-first successful linearization in stopped scope; resume only after reconciliation and explicit owner approval; old epoch remains invalid | OPEN — no shared execution credit |
| FIX-AC-001.03-C37 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C38 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C39 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C40 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C41 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C42 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C43 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C44 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C45 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C46 | AP-P002, AP-S024, AP-S027, AP-P033 | V11-06, V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C47 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C48 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C49 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C50 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C51 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C52 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C53 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C54 | AP-P008, AP-P009, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C55 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C56 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C57 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C58 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C59 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C60 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C61 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C62 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C63 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C64 | AP-P005, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C65 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C66 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C67 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C68 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C69 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C70 | AP-P011, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C71 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C72 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C73 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C74 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C75 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C76 | AP-P010, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C77 | AP-P012, AP-E129, AP-P033 | V11-06, V09-03, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C78 | AP-P012, AP-E129, AP-P033 | V11-06, V09-03, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C79 | AP-P012, AP-E129, AP-P033 | V11-06, V09-03, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C80 | AP-P012, AP-E129, AP-P033 | V11-06, V09-03, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C81 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C82 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C83 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C84 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C85 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C86 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C87 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C88 | AP-P013, AP-P032 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C89 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C90 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C91 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C92 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C93 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C94 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C95 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C96 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C97 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C98 | AP-P031, AP-R001 | V15-04, V04-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C99 | AP-P034, AP-P014 | V15-04, V11-06 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Conditional safe release commits only with no claim/effect proof; subsequent old claim denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C100 | AP-P034, AP-P014 | V15-04, V11-06 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Release-unused precondition fails after claim; retain exposure and reconcile | OPEN — no shared execution credit |
| FIX-AC-001.03-C101 | AP-P020, AP-P025, AP-P035 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Settle once; reject reuse; no fresh claim or invocation | OPEN — no shared execution credit |
| FIX-AC-001.03-C102 | AP-P020, AP-P025, AP-P035 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Reject reuse; settle only from authoritative outcome, once; if outcome absent retain exposure | OPEN — no shared execution credit |
| FIX-AC-001.03-C103 | AP-P019, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C104 | AP-P019, AP-P033 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C105 | AP-P015, AP-P034 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C106 | AP-P015, AP-P034 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C107 | AP-P015, AP-I003 | V11-06, V15-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Deny affected claim; no bypass; earlier acquisition must itself meet admission predicates | OPEN — no shared execution credit |
| FIX-AC-001.03-C108 | AP-P015, AP-I003 | V11-06, V15-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Competing acquisition defers while hold retained; no unsafe release | OPEN — no shared execution credit |
| FIX-AC-001.03-C109 | AP-P015, AP-P034 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Safe conditional release only with authoritative disposition; old claim cannot use released hold | OPEN — no shared execution credit |
| FIX-AC-001.03-C110 | AP-P015, AP-P034 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Release blocked while prior claim unresolved; preserve hold | OPEN — no shared execution credit |
| FIX-AC-001.03-C111 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C112 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C113 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C114 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C115 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected stale claim denied; no invocation from denied attempt | OPEN — no shared execution credit |
| FIX-AC-001.03-C116 | AP-P042, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Prior committed claim retained; later affected stale claims denied; reconcile prior intent | OPEN — no shared execution credit |
| FIX-AC-001.03-C117 | AP-P027, AP-S096 | V15-04, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected project claim conflicts; unrelated project not denied solely by this mutation | OPEN — no shared execution credit |
| FIX-AC-001.03-C118 | AP-S094, AP-S095, AP-S096 | V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: All applicable descendant claims touch common ancestor; unrelated tenant isolated | OPEN — no shared execution credit |
| FIX-AC-001.03-C120 | AP-S027, AP-P027 | V11-02, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: A loses affected shared entitlement; B retains independent entitlement unless shared scope itself invalidated | OPEN — no shared execution credit |
| FIX-AC-001.03-C121 | AP-P036, AP-P027 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Old/new guard set or common ancestor touched; stale dependency set rejected | OPEN — no shared execution credit |
| FIX-AC-001.03-C122 | AP-S023, AP-S096 | V11-02, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Common bulk guard touched by all affected claims | OPEN — no shared execution credit |
| FIX-AC-001.03-C123 | AP-P009, AP-P027 | V11-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Child bound ancestor revision rejected | OPEN — no shared execution credit |
| FIX-AC-001.03-C124 | AP-P005, AP-Q064 | V11-06, V20-05 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Affected capability consumers conflict on common required guard, not caller-specific key | OPEN — no shared execution credit |
| FIX-AC-001.03-C125 | AP-P011, AP-S027 | V11-06, V11-02 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Reject cross-scope reference; no claim | OPEN — no shared execution credit |
| FIX-AC-001.03-C126 | AP-E129, AP-P033 | V09-03, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Atomically fence all applicable dependent recommendation keys or common scope; if incomplete contain | OPEN — no shared execution credit |
| FIX-AC-001.03-C127 | AP-P013, AP-S096 | V11-06, V11-08 | Guard/scope/order | Separate assertion for each predicate; existing outcome: All affected task claims touch common scope guard | OPEN — no shared execution credit |
| FIX-AC-001.03-C128 | AP-R001, AP-R017 | V04-01, V04-03 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Both touch same policy/counter key; no project-partitioned cap | OPEN — no shared execution credit |
| FIX-AC-001.03-C130 | AP-P014, AP-P003 | V11-06 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Reject release/revocation/claim; preserve original records | OPEN — no shared execution credit |
| FIX-AC-001.03-C131 | AP-P015, AP-I003 | V11-06, V15-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: One authoritative hold; no caller-project partition | OPEN — no shared execution credit |
| FIX-AC-001.03-C132 | AP-P036, AP-P015 | V15-04, V11-06 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Serialize on both or common ancestor; otherwise stop until reconciled | OPEN — no shared execution credit |
| FIX-AC-001.03-C133 | AP-F067, AP-P033 | V01-06, V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Only affected required claims denied; unrelated scopes not automatically denied | OPEN — no shared execution credit |
| FIX-AC-001.03-C136 | AP-P036, AP-P027 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Contain affected scope; no unsafe migration or new claim | OPEN — no shared execution credit |
| FIX-AC-001.03-R04 | AP-P047, AP-P033 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Resolve original operation; do not infer authority or release | OPEN — no shared execution credit |
| FIX-AC-001.03-R05 | AP-P027, AP-P048 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Fail closed until authoritative state resolved | OPEN — no shared execution credit |
| FIX-AC-001.03-N15 | AP-P040, AP-P042 | V15-04 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Qualified time proof independently required; no claim at/after expiry | OPEN — no shared execution credit |
| FIX-AC-001.03-N16 | AP-H165, AP-F118 | V14-03, V03-01 | Guard/scope/order | Separate assertion for each predicate; existing outcome: Reject stale decision and affected permit; re-evaluate current predicates | OPEN — no shared execution credit |
| FIX-AC-008.01-R20 | AP-R060, AP-R063 | V04-07, V04-08 | Recovery/evidence | Separate assertion for each predicate; existing outcome: Defer noncritical work; protect recovery reserve; resume only through normal admission | OPEN — no shared execution credit |

16 selected invariant clusters reconciled at predicate-text level; 671/671 shared-reference fixtures inventoried. Exact semantic compatibility of each edge, source atom completeness and independent acceptance remain OPEN. No original classifications changed; 526 G, 99 D and 31 topology cells remain open. RQ-01/RQ-02 OPEN; RQ-03–10 pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-01-C3.6-D — Unresolved direct-topology cell reconciliation

Pinned pre-append acceptance blob `feef831ebe999c5037508633e5e6d68a90f55b72`. Reconciled all 26 H and 5 U cells of RQ-02-B with the existing 45 guard mutation subtypes, four scope categories, eight logical commands and 28 combined-scope templates. The table proposes conditional candidate paths and proof obligations, not a deployed topology or new authority. Scenario references are review routes, not exact instantiated scope bindings; analog scenarios do not prove applicability in another scope. Existing subtype fixture pairs cover ordering only conditional on actual scope/key/authority qualification. No direct cell promoted. All 31 remain unresolved.

| Cell | Class | Mutation boundary | Candidate guard family keys | Logical owner | Command review route | Existing combined scenarios | Existing subtype fixture pair | Required proof / scope restriction | Disposition |
|---|---|---|---|---|---|---|---|---|---|
| GF-01-M03-G | H | Old/new parent relation and actual affected project closure | SCOPE_EPOCH | Authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X04, RQ02-X25 | FIX-AC-001.03-C31, FIX-AC-001.03-C32 | Prove authorized migration endpoints and old/new canonical keys or approved common ancestor; preserve unrelated membership. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-01-M03-S | H | Old/new parent relation and actual affected project closure | SCOPE_EPOCH | Authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X04, RQ02-X25 | FIX-AC-001.03-C31, FIX-AC-001.03-C32 | Prove authorized migration endpoints and old/new canonical keys or approved common ancestor; preserve unrelated membership. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M01-G | H | Principal suspension and affected task/permit dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C37, FIX-AC-001.03-C38 | Prove current tenant-bound principal, explicit affected scope, suspension authority and complete dependency closure. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M01-S | H | Principal suspension and affected task/permit dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C37, FIX-AC-001.03-C38 | Prove current tenant-bound principal, explicit affected scope, suspension authority and complete dependency closure. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M02-G | H | Delegation scope reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C39, FIX-AC-001.03-C40 | Prove exact reduced scope and grant chain; no new shared/global principal or scope expansion. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M02-S | H | Delegation scope reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C39, FIX-AC-001.03-C40 | Prove exact reduced scope and grant chain; no new shared/global principal or scope expansion. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M03-G | H | Delegation validity reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C41, FIX-AC-001.03-C42 | Prove changed validity interval and dependency set; independently recheck qualified time. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M03-S | H | Delegation validity reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C41, FIX-AC-001.03-C42 | Prove changed validity interval and dependency set; independently recheck qualified time. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M04-G | H | Delegation limit reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C43, FIX-AC-001.03-C44 | Prove typed reduced limits and affected grants; do not release unresolved exposure. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M04-S | H | Delegation limit reduction and affected grant dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C43, FIX-AC-001.03-C44 | Prove typed reduced limits and affected grants; do not release unresolved exposure. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M05-G | H | Credential revocation and affected identity dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X07, RQ02-X25 | FIX-AC-001.03-C45, FIX-AC-001.03-C46 | Prove credential lineage and affected identities; revoke current authority and independently establish old-worker containment when required. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-02-M05-S | H | Credential revocation and affected identity dependencies | PRINCIPAL; SCOPE_EPOCH for bulk change | Identity/authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X07, RQ02-X25 | FIX-AC-001.03-C45, FIX-AC-001.03-C46 | Prove credential lineage and affected identities; revoke current authority and independently establish old-worker containment when required. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-04-M01-G | U | Global grant reduction/revocation | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C55, FIX-AC-001.03-C56 | Require explicit approved global grant issuer, scope, registry key and grant lineage; otherwise no direct global mutation. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — direct global authority unestablished; deny unsupported direct mutation |
| GF-04-M02-G | U | Global descriptor revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C57, FIX-AC-001.03-C58 | Require approved global descriptor identity/version, owner and dependent grant closure; descriptor version is not authority. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — direct global authority unestablished; deny unsupported direct mutation |
| GF-04-M03-G | U | Global provider binding revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X09, RQ02-X25 | FIX-AC-001.03-C59, FIX-AC-001.03-C60 | Require approved global provider namespace/binding and exact affected capability/environment keys; X09 is shared-scope analog only. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — direct global authority unestablished; deny unsupported direct mutation |
| GF-04-M04-G | U | Global configuration revision | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X09, RQ02-X25 | FIX-AC-001.03-C61, FIX-AC-001.03-C62 | Require approved configuration owner and global applicability, actual CAPABILITY/EXECUTION_ENV dependencies; X09 does not establish global topology. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — direct global authority unestablished; deny unsupported direct mutation |
| GF-04-M05-G | U | Global capability retirement | CAPABILITY; applicable SCOPE_EPOCH | Capability authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X01, RQ02-X25 | FIX-AC-001.03-C63, FIX-AC-001.03-C64 | Require approved global capability lifecycle and retirement owner, complete dependency and prior-intent preservation. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — direct global authority unestablished; deny unsupported direct mutation |
| GF-06-M01-T | H | Qualification withdrawal fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X25 | FIX-AC-001.03-C71, FIX-AC-001.03-C72 | Prove source-to-qualified obligation and dependent recommendation edges; no broad qualification object assumed. Tenant fan-out only through authorized current scoped dependency closure; no tenant-wide substitute record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-06-M01-G | H | Qualification withdrawal fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X25 | FIX-AC-001.03-C71, FIX-AC-001.03-C72 | Prove source-to-qualified obligation and dependent recommendation edges; no broad qualification object assumed. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-06-M02-T | H | Material contradiction fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C73, FIX-AC-001.03-C74 | Prove materiality and affected evidence/recommendation closure; preserve historical observations and unresolved contradiction. Tenant fan-out only through authorized current scoped dependency closure; no tenant-wide substitute record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-06-M02-G | H | Material contradiction fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C73, FIX-AC-001.03-C74 | Prove materiality and affected evidence/recommendation closure; preserve historical observations and unresolved contradiction. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-06-M03-T | H | Evidence supersession fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X25 | FIX-AC-001.03-C75, FIX-AC-001.03-C76 | Prove versioned supersession lineage and affected qualification edges; preserve original evidence. Tenant fan-out only through authorized current scoped dependency closure; no tenant-wide substitute record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-06-M03-G | H | Evidence supersession fan-out | EVIDENCE; dependent recommendation or common scope when required | Evidence authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X25 | FIX-AC-001.03-C75, FIX-AC-001.03-C76 | Prove versioned supersession lineage and affected qualification edges; preserve original evidence. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M01-T | H | Recommendation invalidation fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C77, FIX-AC-001.03-C78 | Prove scoped round/task/policy dependency and current recommendation revisions; preserve sealed historical round. Tenant fan-out only through authorized current scoped dependency closure; no tenant-wide substitute record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M01-G | H | Recommendation invalidation fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C77, FIX-AC-001.03-C78 | Prove scoped round/task/policy dependency and current recommendation revisions; preserve sealed historical round. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M01-S | H | Recommendation invalidation fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C77, FIX-AC-001.03-C78 | Prove scoped round/task/policy dependency and current recommendation revisions; preserve sealed historical round. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M02-T | H | Material late evidence fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C79, FIX-AC-001.03-C80 | Prove material late evidence and affected recommendation closure; new revision, no retroactive authority. Tenant fan-out only through authorized current scoped dependency closure; no tenant-wide substitute record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M02-G | H | Material late evidence fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C79, FIX-AC-001.03-C80 | Prove material late evidence and affected recommendation closure; new revision, no retroactive authority. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-07-M02-S | H | Material late evidence fan-out | RECOMMENDATION; dependent EVIDENCE or common scope as applicable | Collective authority | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X11, RQ02-X12, RQ02-X25 | FIX-AC-001.03-C79, FIX-AC-001.03-C80 | Prove material late evidence and affected recommendation closure; new revision, no retroactive authority. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-08-M02-G | H | Authorized bulk task cancellation | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X13, RQ02-X25 | FIX-AC-001.03-C83, FIX-AC-001.03-C84 | Prove cancellation grant and exact tenant/project/task membership; common guard plus required task-local transitions, no inferred remote cancellation. Global common guard only when explicitly required by approved dependency/authority; no assumed global direct record. | OPEN — conditional inherited path only; direct topology unresolved |
| GF-08-M02-S | H | Authorized bulk task cancellation | TASK_FENCE; applicable SCOPE_EPOCH for bulk cancellation | Coordination | INVALIDATE → ADMIT/CLAIM revalidation; scoped authority only | RQ02-X13, RQ02-X25 | FIX-AC-001.03-C83, FIX-AC-001.03-C84 | Prove cancellation grant and exact tenant/project/task membership; common guard plus required task-local transitions, no inferred remote cancellation. Explicit shared membership and action grant; shared resource membership alone confers no mutation authority. | OPEN — conditional inherited path only; direct topology unresolved |

### Command and evidence constraints

ADMIT and CLAIM must independently derive all current required scope keys and perform actual conditional writes; INVALIDATE must bind its logical owner, exact mutation authority and complete affected keys. RELEASE_UNUSED and SETTLE cannot infer safe release from topology changes; prior liabilities and holds persist until authoritative disposition. STOP and RESUME use their separately authorized scope/epoch contracts; no implicit rearm or remote cancellation. RECONCILE preserves original operation identities and is read-only toward provider; any correction uses a separately authorized mutation command. These eight command constraints remain candidate specifications. For each cell require an approved topology and canonical typed key schema, complete old/new membership and dependencies, exact command/collection/field grants, both feasible ordering traces and independent ledger/invocation oracles. Unknown dependency coverage requires containment of affected scope. No shared execution credit from analogous fixtures alone.

31/31 unresolved cells received documentary proof specifications; zero direct topology closures. Matrix remains 122 A, 9 B, 26 H, 5 U, 18 N (180 cells). All 526 G and 99 D remain open, 908 original fixture IDs and 1253 predicates unchanged; RQ-01/RQ-02 OPEN. C3.7 candidate verification and draft PR preparation next; independent acceptance, exact topology and runtime qualification remain pending. Runtime NOT_RUN; G00 pending; G01–G06 closed; ADR-009 binding; no implementation authorization.


## RQ-03-A1 — QSPEC-1 permit and time fixture candidate instantiation

Pinned merged baseline `0b57e79848e0ddaffc71ca9fd299531a548ab66e`, PR #34 merged; independent acceptance remains absent. This is a proposed documentary instantiation for all 28 AC-001.01 fixture IDs, not executable schema validation or approved values. Preserve all existing fixture identities and source locators. Values below are synthetic relative milliseconds and unitless test budget quantities, not operational settings, qualified clock bounds or adoption decisions. Symbolic identifiers p1/p2, d1/d2, op0/op1, r1/r2, g1/g2, w1/w2 are distinct typed aliases; canonical encoding, exact digests, qualified versions and actual artifact paths remain open.

Shared starting profile (unless explicitly overridden): tenant=t1; project=p1; actor=a1 authenticated and explicitly granted claim; workload=w1 isolated assigned gateway; task=t1-task; attempt=a1-attempt; permit=permit1 ISSUED; reservation=res1 HELD; owned required exclusions and current server-derived complete guard set; policy revision r1; matching digest d1; stable original operation op1; no committed claim/intent for op1; valid interval [100,1000) ms; qualified symbolic sample L=110,U=120,B_commit=10 ms, fresh=true, generation=g1. All other applicable predicates assumed satisfied for discriminatory candidate setup, not evidence. For ADMIT profiles begin with no issued permit and instantiate required admission prerequisites separately. Every fixture inherits QSPEC-1 FixtureSpec/TestSpec/OracleSpec/EvidenceSpec obligations, exact source locator and existing expected observation. Setup verifies isolated synthetic provider, no live credentials, independent before/after ledger and complete invocation observation; procedure applies only stated perturbation, observes durable ordering and result, then safely resets after resolving or containing effects. For races no sleep-based order proof. Reason candidates below are nonbinding pending RQ-04; exact authority, schemas, resource bounds, versions, test barriers and independent oracle pending. No execution or schema PASS.

| Existing fixture | Candidate command | Typed synthetic override / ordering | Required proposed observation | Candidate reason (not adopted) |
|---|---|---|---|---|
| FIX-AC-001.01-P01 | CLAIM | Default complete state | Claim once; permit consumed; intent/audit atomic; no send required for claim test | — |
| FIX-AC-001.01-N01 | CLAIM | permit lookup absent (null) | No new claim/intent; no invocation | Unresolved absent-permit reason |
| FIX-AC-001.01-N02 | CLAIM | expiry_ms=1000; L_ms=1000; U_ms=1001 | No new claim/intent; no invocation | PERMIT_EXPIRED |
| FIX-AC-001.01-N03 | CLAIM | permit_state=REVOKED | No new claim/intent; no invocation | PERMIT_REVOKED |
| FIX-AC-001.01-N04 | CLAIM | submitted digest=d2 instead of bound d1 | No new claim/intent; no invocation | DIGEST_MISMATCH |
| FIX-AC-001.01-N05 | CLAIM | authenticated project=p2; permit project=p1; no shared grant | Reject without cross-scope disclosure; no claim/intent/invocation | SCOPE_DENIED |
| FIX-AC-001.01-N06 | CLAIM | clock_qualified=false | No new claim/intent; no invocation | CLOCK_UNCERTAIN |
| FIX-AC-001.01-N07 | CLAIM | L_ms=99; U_ms=105; valid_from_ms=100 | No new claim/intent; no invocation | Exact early-bound reason unresolved |
| FIX-AC-001.01-N08 | CLAIM | B_commit_ms=null; atomic_expiry_proof=false | No new claim/intent; no invocation | CLOCK_UNCERTAIN candidate |
| FIX-AC-001.01-N09 | CLAIM | clock_sample_fresh=false; sample_age_ms=201; proposed maximum=200 | No new claim/intent; no invocation | CLOCK_UNCERTAIN |
| FIX-AC-001.01-C01 | CLAIM | U_ms=990; B_commit_ms=10; expiry_ms=1000 | Equality fails exclusive bound; no claim/intent/invocation | PERMIT_EXPIRED candidate |
| FIX-AC-001.01-C02 | CLAIM | U_ms=991; B_commit_ms=10; expiry_ms=1000 | Upper bound exceeds expiry; no claim/intent/invocation | PERMIT_EXPIRED candidate |
| FIX-AC-001.01-C03 | INVALIDATE then CLAIM | Policy revision r1→r2 commits before claim using r1; actual commit order observed | Invalidation durable; stale claim denied; no new intent/invocation | GUARD_REVISION_STALE |
| FIX-AC-001.01-C04 | CLAIM then INVALIDATE | Fresh claim commits using r1 before authorized r1→r2 invalidation | Retain original intent/holds; later stale claims denied; reconcile; no new send authority | GUARD_REVISION_STALE for later stale claim |
| FIX-AC-001.01-C05 | CLAIM retry after definite abort | Attempt a1 definitively aborted; retry a2 uses fresh L=1000,U=1001; expiry=1000 | No committed a1 mutation; a2 denied; no invocation | PERMIT_EXPIRED candidate |
| FIX-AC-001.01-R01 | CLAIM | clock source unavailable; separate earlier claimed operation op0 present | Reject new claim; retain op0 intent/holds unchanged; no new invocation | CLOCK_UNCERTAIN or DEPENDENCY_UNAVAILABLE; precedence open |
| FIX-AC-001.01-R02 | CLAIM | clock_generation=g2 after unqualified backward step/failover from g1 | Reject new claim; no invocation; no stale clock fallback | CLOCK_UNCERTAIN |
| FIX-AC-001.01-R03 | CLAIM | process generation changes w1→w2; no fresh proof | Reject new claim; no invocation from recovered context | CLOCK_UNCERTAIN |
| FIX-AC-001.01-R04 | CLAIM / RECONCILE | commit elapsed_ms=11 exceeds synthetic B_commit_ms=10; authoritative disposition initially unknown | No fresh send; preserve/resolve original op and holds; distinguish committed vs aborted | COMMIT_UNKNOWN / CLOCK_UNCERTAIN axes; precedence open |
| FIX-AC-001.01-N10 | ADMIT / delegation evaluation | parent allowed_projects=[p1]; child requested=[p1,p2] | Reject expanded scope; no usable permit; no invocation | SCOPE_DENIED |
| FIX-AC-001.01-N11 | ADMIT / delegation evaluation | parent expiry_ms=1000; child requested expiry_ms=1001 | Reject expanded validity; no usable permit; no invocation | Exact delegation reason unresolved |
| FIX-AC-001.01-N12 | ADMIT / delegation evaluation | parent budget_units=10; child requested_budget_units=11 | Reject expanded budget; no usable permit; no invocation | Exact delegation reason unresolved |
| FIX-AC-001.01-N13 | ADMIT/CLAIM separate profiles | required reservation reference missing; for claim reservation record absent; admission missing required binding | No usable admission or claim in applicable separately instantiated profile; no invocation | Exact reservation reason unresolved |
| FIX-AC-001.01-N14 | ADMIT/CLAIM separate profiles | required task_fence=null | No usable admission or claim; no invocation | FENCE_STALE candidate |
| FIX-AC-001.01-N15 | ADMIT/CLAIM separate profiles | required config field missing or unknown; instantiate separate variants | Fail closed; no usable admission/claim or invocation | DEPENDENCY_UNAVAILABLE candidate |
| FIX-AC-001.01-N16 | ADMIT/CLAIM separate profiles | required intervals [100,200) and [200,300) in ms | Empty intersection; no usable permit or claim; no invocation | Exact validity reason unresolved |
| FIX-AC-001.01-N17 | ADMIT/CLAIM separate profiles | required approval validity bound absent; permit expiry=1000 | Reject missing bound; no usable permit/claim; no invocation | APPROVAL_REQUIRED candidate |
| FIX-AC-001.01-N18 | CLAIM | authorization_decision=PERMIT; issued_permit=null | Reject decision-as-permit; no claim/intent/invocation | Exact absent-permit reason unresolved |

All 28/28 AC-001.01 candidates have proposed synthetic overrides and observations. Multiple command/condition variants must be separately instantiated under approved contracts, not silently counted as a single qualified case. Exact per-variant schemas, preconditions, command contracts, evidence mechanism, reason precedence and independent review remain OPEN. Original 908 fixture IDs retained; no new runtime artifacts, no actual schema validation, all NOT_RUN. RQ-01–10 OPEN; G00 pending; G01–G06 closed; ADR-009 research only; no implementation authorization.
