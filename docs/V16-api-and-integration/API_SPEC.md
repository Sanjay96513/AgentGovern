# API specification — V16-01

Status: PROPOSED. GOV-001/006/010/012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Proposed versioned HTTP surface: POST /v1/projects/{project_id}/tasks, /tasks/{task_id}/claims, /admissions, /permits/{permit_id}/dispatch, /approvals/{approval_id}/decisions, /authority/stop and /authority/resume; GET /operations/{operation_id}, /tasks/{task_id}, /audit/events and /resources. Paths after project prefix are illustrative. All routes authenticate, authorize scope and validate body; caller-supplied tenant identity is not trusted. Dispatch endpoint restricted to authenticated isolated gateway identity and never exposes provider secrets. It performs the conditional claim command; only the assigned gateway attempt with fresh confirmed claim may invoke externally. Denial, unknown commit or duplicate/recovered claim cannot authorize invocation. Emergency stop accepts an authenticated explicitly scoped command with stable operation ID independently of stale projections; server-side conditional guard writes determine authoritative stop disposition per V16-02. Resume is a separate owner-authorized revision-checked command. Read-only reconciliation and settlement require separately scoped commands; exact paths remain proposed. Read operations cannot grant authority.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Lost response: query stable operation ID and authoritative state; no generic POST retry without compatible idempotency contract.

## Acceptance
Contract tests for scope isolation, unsupported version, malformed input, duplicate operation and denied dispatch. NOT_RUN.

```mermaid
flowchart TD
 A[Authenticated client] --> B[Versioned API]
 B --> C[Scope and schema validation]
 C --> D[Authorized command]
 D --> E[Governance ledger]
 E --> Q{Fresh confirmed dispatch claim}
 Q -->|Yes| F[Isolated gateway]
 Q -->|Denied unknown or duplicate| H
 F --> G[Provider adapter]
 E --> H[Typed operation response]
```
[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
