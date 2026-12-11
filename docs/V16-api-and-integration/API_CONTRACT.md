# API contract — V16-02

Status: PROPOSED. GOV-001/006/010/012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Request envelope: schema_version, operation_id, correlation_id, project scope, expected_revision where mutating, typed payload and canonical digest. Authenticated principal derived from verified credential. Emergency stop is a separately authorized monotonic containment command: server resolves current applicable scope and guard revisions, conditionally commits stop/epoch and audit with stable operation identity, without requiring a fresh client projection revision. Stale client metadata cannot expand scope or bypass authorization. Duplicate stop returns original authoritative disposition; unknown acknowledgement requires reconciliation. Resume requires explicit owner approval, current expected revisions and a new epoch. Response: operation_id, correlation_id, status, reason_code, resource revision, typed result or error, retry eligibility and reconciliation reference. HTTP success means API operation accepted/completed as explicitly stated, not remote effect success. Command result separately carries authoritative command disposition, caller-observed acknowledgement, reconciliation status, claim freshness, permit state and external outcome per V15-04; a duplicate or recovered claim response is never fresh invocation authority. Derive exclusion keys server-side from approved capability version; bind applicable guard revisions internally, never trust caller-supplied authority metadata. Unknown commit and unknown effect have distinct reconciliation references. Proposed 400 malformed, 401 unauthenticated, 403 denied, 409 conflict, 422 semantic invalid, 429 throttled, 503 unavailable; 202 pending/uncertain with status reference. Never encode denial as permit. Version compatibility and canonical serialization qualification pending.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation disposition axes are distinct from task, permit and remote effect lifecycle; UNKNOWN_ACK never asserts durable commit or abort. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Duplicate matching digest returns authoritative operation state; mismatched digest conflicts; ambiguous effect remains pending reconciliation.

## Acceptance
Schema validation, typed errors, revision conflicts, operation polling and unauthorized object access. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
