# Idempotency contract — V05-06

Status: PROPOSED. GOV-003/008. Runtime acceptance NOT_RUN.

## L · W
Key namespace tenant/project/capability/operation; canonical request digest, outcome reference, state and retention horizon. Same key and digest returns prior compatible result; different digest conflicts. Provider semantics independently qualified; local deduplication is not exactly-once external effect.

## P · S · SM · D
Coordination service owns durable task record, lease and generation; scheduler requests transitions; gateway validates current fence and permit before effect. Conditional writes and scoped indexes required. Canonical topology and request lifecycle: [system design](../V01-system-architecture/SYSTEM_DESIGN.md); budget coupling: [resource reservation](../V04-resource-governance/RESOURCE_RESERVATION.md). Task and execution-permit states are distinct.

## R
Unknown outcome retains key and blocks replacement invocation until authoritative local/remote/settlement reconciliation, definitive no-effect and delayed-send exclusion, and fresh admission under Q07-D. Provider idempotency alone is insufficient; no silent eviction within risk window.

## Acceptance
Duplicate requests, mismatched digest and crash after dispatch do not cause unsafe repeated effects. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Q07-D — Identity separation and retention
Distinguish stable business_effect_id (one logical intended effect), scoped command operation_id (one logical local command), dispatch_attempt_id and gateway generation (one claim/send opportunity), and provider_idempotency_key (provider namespace-specific deduplication identity). A new local command or attempt does not imply a new business effect or provider key. Bind each identity to canonical digest, capability/version, target/account namespace and authoritative scope. Provider key derivation uses approved canonical encoding; never trust arbitrary agent keys or reuse a key across incompatible digests or namespaces. Store actual provider key and correlation reference with durable intent; reconcile by authoritative mapping rather than regenerated guesses.

Retention covers unresolved exposure and delayed delivery, not just configured TTL. Preserve key/digest tombstone and required evidence under approved retention/privacy policy; where provider retention or delayed-delivery bound is unknown, no retry based on idempotency alone. Terminal result lookup returns prior compatible disposition without invocation. No new key, new fence or new attempt bypasses unresolved business intent. See [provider contract](../V16-api-and-integration/PROVIDER_ADAPTERS.md) and [uncertain execution](../V19-recovery-and-resilience/UNCERTAIN_EXECUTION.md). AC-001.02, AC-007.01, AC-012.02 NOT_RUN.
