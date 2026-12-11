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
| FIX-AC-001.01-N04 | V11-06 §Q07-C | Digest altered | No new claim |
| FIX-AC-001.01-N05 | V11-06 §Q07-C | Wrong scope | No new claim |
| FIX-AC-001.01-N06 | V15-04 §Q07-C / Conservative admission and claim proof | Clock unqualified | No new claim |
| FIX-AC-001.01-N07 | V15-04 §Q07-C / Conservative admission and claim proof | L below start | No new claim |
| FIX-AC-001.01-N08 | V15-04 §Q07-C / Conservative admission and claim proof | No qualified commit bound or atomic expiry mechanism | No new claim |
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
| FIX-AC-001.02-P01 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Original uninterrupted attempt, fresh acknowledgement and valid send age | At most one assigned invocation |
| FIX-AC-001.02-N01 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Duplicate claim response | No additional send |
| FIX-AC-001.02-N02 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Recovered persisted claim | No send |
| FIX-AC-001.02-N03 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Wrong attempt identity | No send |
| FIX-AC-001.02-N04 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Acknowledgement age exceeds qualified limit | No send; reconcile |
| FIX-AC-001.02-N05 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Claim-to-send deadline missed | No send; reconcile |
| FIX-AC-001.02-N06 | V11-06 §Q07-D | Attempt to transition settled permit back to claimed | Reject transition |
| FIX-AC-001.02-C01 | V15-04 §Q07-B / Command dispositions and serialization | Two concurrent consumers of same permit | At most one fresh claim; loser cannot invoke |
| FIX-AC-001.02-C02 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Duplicate result delivered before original attempt consumes authority | Duplicate grants no authority; original at most once |
| FIX-AC-001.02-R01 | V15-04 §Q07-H; V15-04 §Q07-C / Acknowledgement and invocation boundary | Commit acknowledgement lost; authoritative record later found | COMMITTED with historical UNKNOWN_ACK; no send from recovery |
| FIX-AC-001.02-R02 | V15-04 §Q07-H; V15-04 §Q07-C / Acknowledgement and invocation boundary | Commit acknowledgement lost; definitive abort later proven | ABORTED; no send from old attempt |
| FIX-AC-001.02-R03 | V15-04 §Q07-C / Acknowledgement and invocation boundary; V14-06 §Q07-C final paragraph | Crash after claim before send | Recovered process cannot send; reconcile |
| FIX-AC-001.02-R04 | V15-04 §Q07-C / Acknowledgement and invocation boundary; V14-06 §Q07-C final paragraph | Crash after send before outcome | Hold unresolved effect; no replacement |
| FIX-AC-001.02-R05 | V15-04 §Q07-C / Acknowledgement and invocation boundary | Transport hidden retry requested | No unauthorized extra send |
| FIX-AC-001.03-P01 | V15-04 §Q07-B guard matrix | Current complete guard set and matching revisions | Eligible subject to all other predicates |
| FIX-AC-001.03-P02 | V15-04 §Q07-B guard matrix | Compatible admission changes write sequence only | No false eligibility invalidation |
| FIX-AC-001.03-N01 | V15-04 §Q07-B guard matrix | Stale required identity revision | Deny claim |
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
| FIX-AC-002.01-N04 | V04-07 §Acceptance | Unauthorized emergency reserve borrowing | No reservation |
| FIX-AC-002.01-N05 | V04-06 §R and Q07-D | Duplicate logical operation with mismatched digest | Deny |
| FIX-AC-002.01-C01 | V04-02 §L · W; V15-04 §Q07-B / Command dispositions and serialization | Synthetic shared cap 10 units, two requests of 6, zero used/reserved | At most one admitted; no partial allocation |
| FIX-AC-002.01-C02 | V04-02 §L · W | Window rollover while old exposure unresolved | Carry liabilities; no erased exposure |
| FIX-AC-002.01-C03 | V04-06 §R and Q07-D | Concurrent matching duplicate admission | One compatible reservation result |
| FIX-AC-002.01-R01 | V04-06 §R and Q07-D; V15-04 §Q07-B / Command dispositions and serialization | Reservation committed but acknowledgement lost | Lookup original; no duplicate reserve |
| FIX-AC-002.01-R02 | V04-02 §L · W | Counter mismatch after restart | Freeze affected new reservations; reconcile |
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
| FIX-AC-002.02-R02 | V04-06 §R and Q07-D; V15-04 §Q07-H | Settlement acknowledgement unknown | Resolve original settlement before release |
| FIX-AC-002.02-R03 | V04-06 §R and Q07-D | Restart with unresolved reservation | Preserve liability and exclusion |
| FIX-AC-002.02-R04 | V04-06 §R and Q07-D | Terminal no effect but measured usage nonzero | Account actual usage; release only safe remainder |
| FIX-AC-002.03-P01 | V04-04 §L · W and R | Qualified enforceable bound including input/output | Admit only within all applicable limits |
| FIX-AC-002.03-N01 | V04-04 §L · W and R | Estimate only | Deny required hard-bound admission |
| FIX-AC-002.03-N02 | V04-04 §L · W and R | Missing qualified bound | Deny |
| FIX-AC-002.03-N03 | V04-02 §L · W; V04-04 §L · W and R | Tokens supplied as cost units | Deny |
| FIX-AC-002.03-N04 | V04-06 §R and Q07-D; V04-04 §L · W and R | Observed usage exceeds reserved amount | Record full measured overrun; block affected admission and escalate |
| FIX-AC-002.03-C01 | V15-04 §Q07-B guard matrix; V04-06 §R and Q07-D | Overrun guard mutation commits before subsequent admission | Block affected admission |
| FIX-AC-002.03-C02 | V15-04 §Q07-B guard matrix; V04-06 §R and Q07-D | Admission commits before overrun mutation | Preserve committed obligations; block later affected admission |
| FIX-AC-002.03-R01 | V04-04 §L · W and R | Provider usage unavailable after streaming interruption | Hold conservative exposure; reconcile |
| FIX-AC-002.03-R02 | V04-05 §R | Orphaned compute worker cannot be proven fenced | Mark unknown; do not reuse affected capacity |

Batch: 105 proposed variants across 24 groups and six subcases. Group decomposition is initial, not proof of exhaustive clause coverage. No runtime admission or gate change.
