# Architecture review — V22-02

Status: proposed reconciliation; independent acceptance NOT_RUN.

## L · P · W · S · SM · D · R
L: governance authority separate from orchestration and model reasoning. P: modular API, isolated gateway and candidate MongoDB replica-set; topology unqualified. W: scoped admission, conditional dispatch claim, external effect, verification and settlement. S: authoritative guard writes serialize invalidation against claim; external invocation outside transaction. SM: separate task, permit, reservation and incident lifecycles. D: explicit logical owners, shared transactional invariants, tenant scope. R: reconcile unknown local commit and remote effect separately; restore only after old workers fenced and post-snapshot effects reconciled.

```mermaid
flowchart TD
 A[Domain adapter] --> B[Policy and admission]
 B --> C[Atomic authority and resource ledger]
 C --> D[Scoped permit]
 D --> E[Conditional gateway claim]
 E --> Q{Fresh confirmed claim and send eligibility}
 Q -->|No| X[Block invocation and reconcile uncertainty]
 Q -->|Yes| F[External provider]
 F --> G[Verification and reconciliation]
 G --> C
```

## Residual reconciliation
| Issue | Required disposition |
|---|---|
| Guard coverage | Enumerate every invalidating mutation and shared scope; prove conflict ordering |
| Lifecycle vocabulary | Reconcile V01 request states with V05 task, V11 permit and V15 operation states; no silent aliasing |
| Time and fencing | Define authoritative time, lease expiry, generation persistence and provider limits |
| External effects | Qualify provider idempotency and outcome query semantics; no exactly-once promise |
| Evidence freshness | Specify invalidation and revalidation at claim boundary |
| Restore | Prevent epoch rollback and split-brain; reconstruct post-snapshot effects |
| PR #7 | Selected contracts compared; full semantic equivalence NOT_RUN |
| Dependency contracts | Pin and qualify SDKs, database driver and topology |
| Independent review | Required; author review cannot satisfy independence |

Canonical references: [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [permits](../V11-security-and-authority/EXECUTION_PERMITS.md), [recovery](../V19-recovery-and-resilience/RECOVERY_PROTOCOL.md).

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Selected merged-baseline review
Reviewed V01 system design, V11 permits/kill switch, V14 tool execution and V15 transaction semantics at `8657f6d1208b44fe07ada4589e969f94c6e9a332`. V15 explicitly requires shared guard writes, not snapshot-only validation; provider invocation outside transaction; pre-stop committed claims remain in-flight. V14 phrase 'No new dispatch after stop boundary' needs explicit clarification as no new local dispatch claims, not guaranteed prevention of provider invocation for earlier claims. V01 generic EXECUTING state and V11 DISPATCH_CLAIMED lifecycle need explicit mapping and sequence denial branches. V11 permit owner versus V15 transactional coordinator must be specified. Findings remain open, not independent acceptance. No runtime verification.

## AUD-01–04 corrective draft
Baseline 5a75fa356da68f46c33be8118e6b2713442338f8. Corrective changes in V01-01, V11-06, V14-06, V15-04 and V15-05 distinguish local claim ordering from remote cancellation, coarse request projection from authoritative permit lifecycle, denial/unknown-commit from fresh confirmed claim, and logical permit authority from transaction coordinator. AUD-01–04 corrective drafts applied, independent acceptance pending. AUD-05–06 open; no full source audit or diagram rendering claimed. Exact guard coverage and runtime tests remain NOT_RUN.

## Batch 03 corrective reconciliation
Eight existing V00–V02 documents corrected to propagate AUD-01–04 semantics: glossary and TRD use local claim and distinct request/permit states; service boundaries distinguish resource, permit and transaction ownership; V01 sequence handles unknown admission commit and projection recovery requires authoritative no-claim/no-effect evidence before returning to eligible state; constitution, rights/duties, hierarchy and amendment use local claim fencing, safe fallback and shared guard invalidation. Proposed corrections, not independent acceptance. Exact time, guard coverage and runtime evidence remain open.

## Batch 04 corrective reconciliation
Twelve V03–V08 source drafts corrected: policy invalidation participates in shared claim guards; reservation release requires conditional fencing and authoritative usage; token estimates alone do not prove hard bounds; unknown task claims enter uncertainty; fallback cannot replay unresolved effects regardless of impact class; required evidence invalidation participates in shared guards; mutually exclusive domain operations require scoped exclusion guards retained through uncertainty; deadlock resolution cannot release uncertain exposure. Exact guard coverage, exclusion-key derivation, provider resource bounds and local settlement semantics remain qualification items; V15–V16 must reconcile new exclusion-guard design. Independent acceptance and runtime verification NOT_RUN.

## Batch 05 corrective reconciliation
Fifteen V09–V11 documents corrected: rejected consensus disposition, material late evidence and recommendation invalidation, mandatory dissent disposition, registry suspension and routing reservation reconciliation, cancellation claim ordering, shared guard security invalidation, permit evidence/approval revision and exclusion-key binding, and explicit fresh confirmed claim requirement. Superseded PR #7 full source equivalence remains NOT_RUN; current canonical contracts reviewed instead. No assumption of equivalence or independent acceptance. V15–V16 must reconcile exact guard and exclusion schema, time and command semantics. Runtime evidence NOT_RUN.

## Batch 06 corrective reconciliation
ADR-009 CONFIRMED by explicit owner instruction: DeepEval is research inspiration only, not a dependency, SDK, adapter or compatibility requirement. AgentGovern-owned neutral evaluation contracts proposed; Pytest/Playwright remain candidates. Reliability and evaluation corrections separate execution lifecycle, result and review; preserve trial denominators and hard failures; require isolated egress and synthetic oracles; extend guard invalidation, safe retry and checkpoint recovery semantics. Exact V15–V16 guard/exclusion contracts remain open. No runtime or independent acceptance.

## Batch 07 corrective reconciliation
Twenty V15–V17 source drafts corrected: explicit guard/exclusion entities, canonical shared-scope keys, conditional command matrix, safe hold release and settlement, authoritative time and failover qualification, fresh versus recovered claim distinction, scoped provider/MCP/skill invalidation, typed API uncertainty, session-scoped UI projections and emergency stop independent of stale projections. Exact domain conflict-key derivation, all invalidating mutations, transaction linearization/time semantics and database authorization roles remain unqualified; no runtime or independent acceptance. ADR-009 DeepEval research only preserved.

## Batch 08 corrective reconciliation
Nineteen V18–V20 drafts corrected: mandatory transactional audit and guard evidence, claim versus effect uncertainty, overrun and exclusion visibility, emergency stop acknowledgement, safe orphan recovery, conditional hold release, restore beyond all potentially issued fence/epoch values, preservation of post-snapshot operation identity and exclusion exposure, deployment/config invalidation and ADR-009 dependency exclusion. Independent high-water evidence, provider reconciliation, exact time and guard coverage remain unqualified; do not rearm on missing history. Runtime and independent acceptance NOT_RUN.

## Batch 09 disposition
Research lifecycle reconciled with V13-01; owner authorization and independent review separate, simulated control omissions confined to synthetic state. All 193 paths sequentially retrieved across exact baselines. AUD-01–04 corrective drafts exist but independent acceptance remains NOT_RUN. AUD-05 retrieval complete only; final-baseline changed-source revalidation, GFM/anchor graph, ADR-009 occurrence audit and exact requirement mapping remain open. AUD-06 rendering NOT_RUN. Guard coverage, clock linearization, exclusion semantics, provider contracts and restore high-water evidence remain unqualified. No gate opened.

## REV-01–12 corrective disposition
All twelve residual findings have proposed corrective drafts: REV-01 reliability lifecycle; REV-02 evaluation state separation; REV-03 observed hard-failure precedence; REV-04 ownership versus dispatch claim; REV-05 explicit consensus policy; REV-06 terminology and unknown-claim branch; REV-07 atomic command ownership; REV-08 canonical shared scope; REV-09 durable events versus acknowledgement uncertainty; REV-10 separately authorized emergency stop independent of stale UI revision; REV-11 independent restore high-water evidence; REV-12 local claim containment and outstanding effects. Thirty-two technical documents updated. These are draft corrections, not independent acceptance. Exact guard coverage, authoritative time, database roles, provider idempotency and restoration evidence mechanisms remain unqualified. Proposed server-side stop revision handling requires independent review; it cannot waive authentication, scope or durable conditional writes. No gate opened.

## Q06 traceability reconciliation
At pinned baseline 7a4e075b38b61be0fab030599543beb7d86953cd, 12 GOV/AC pairs, 38 primary design references and 162 canonical paths resolve. All 38 referenced source contracts inspected; no missing primary design ID. TRC-01–06 proposed corrections: V17 tenant/session mapping; fresh claim versus earlier in-flight effect; atomic admission versus actual overrun; approval/stop ordering; stable subcase IDs; proposed fixture/oracle/evidence contracts. Exact reverse mapping, independent acceptance, clock/guard/provider qualification and runtime evidence remain open. No gate opened.

## Q07 consolidated proposed architecture reconciliation
Baseline 96aff20dcc751848c57993e107ac61c31ba7d310. Q07-B–F corrective drafts cover SEC-01–08 and restore qualification. L: deterministic authority, dependency-set guard coverage GF-01–12 and separate eligibility revision/write sequence; P: authenticated API, scoped transaction coordinator, isolated execution/recovery gateway and proposed MongoDB replica set, with independent generation evidence outside the restore failure domain; W: admission reserves capacity and exclusion holds, fresh claim permits one bounded invocation, recovery reconciles original identity before any replacement; S: conditional common guard writes serialize invalidation, claim and stop, external I/O outside transaction, unknown acknowledgement never reconstructs invocation authority; SM: distinct request/task/permit/reservation/incident/operation states, escalation retains exposure and permits authorized reconciliation only; D: canonical scope and key resolution, scoped command owners, business-effect/operation/attempt/provider identities, coordinator-only authoritative runtime writes; R: conservative no-replacement profile during unresolved effect, independent generation upper bounds and complete post-snapshot history before rearm. These are proposed contracts, not accepted mechanisms.

| Qualification | Corrective design reference | Remaining proof |
|---|---|---|
| SEC-01–03 | V15-03/04/05; V08-01; V11-08 | Guard coverage, common-write ordering, scoped key derivation and role enforcement |
| SEC-04–06 | V15-02/04; V05-04; V11-06; V14-06 | Qualified UTC interval and hard commit bound or atomic expiry enforcement; driver and fresh-send semantics |
| SEC-07 | V11-06; V16-06; V19-01/05; V04-06; V05-06 | Provider terminality, delayed delivery, accounting and permit transitions |
| SEC-08 | V11-01/02/05; V15-02/05; V16-04; V22-04 | Exact roles, identity, credential/network controls and negative tests |
| Restore | V19-02/03/04; V20-07; V22-04 | Independent issuance protocol, scope closure and history completeness |

Cross-document propagation of the new conservative Q07-D retry restriction and coordinator-only writes must be verified before acceptance; abbreviated or older descriptions do not waive the stricter proposed conditions. No external store, provider, numerical clock bound, identity protocol or production dependency selected. Q03–Q05 and exhaustive reverse mapping remain pending. Independent acceptance and all runtime cases NOT_RUN; no gate opened.

## Q07-H residual reconciliation
All 25 PR #25 changed sources retrieved with matching blob SHAs at bd719c623293a1e0afff9d026375ac138865f367; 168 unchanged paths carry prior limited source evidence. Q07-R01/02: conservative retry and business identity clarified in V01/V05/V14/V16. Q07-R03: coordinator-only database write topology propagated into V01/V11/V15 diagrams and prose. Q07-R04: durable disposition, observed acknowledgement, reconciliation and external outcome separated in V15 and V16. Proposed contract corrections only; wider semantic audit and independent acceptance remain pending. No gate opened.

## Q06-R — Reverse traceability gap assessment
At bdc523e9ccb52df390d94a96a843f5c434661b2c, all 12 parent cases and 26 subcase families resolve their 47 distinct design references to canonical paths; 115 other canonical documents lack direct acceptance-table citation. RT-01–06 initial module mapping discrepancies identified and corrective drafts prepared after selected source review. Direct reference counts do not prove semantic acceptance or test coverage. Per-document reverse classification, complete clause coverage and exact fixture/oracle implementation remain pending. No gate opened.
