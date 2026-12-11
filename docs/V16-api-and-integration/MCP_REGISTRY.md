# MCP registry — V16-04

Status: PROPOSED. GOV-001/006/012. Runtime acceptance NOT_RUN.

## L · W — Interface contract
Candidate MCP adapter registers server ID, transport, authenticated identity, allowed capabilities, tool schema digest, target constraints, effect classification, version, credential reference and approval state. Discovery is untrusted; tool description or returned content cannot grant permissions. Dynamic tool changes require requalification and invalidate incompatible permits through applicable shared guard writes. Discovery metadata cannot define trusted conflict keys or grant scope; approved capability contract determines effect and exclusion semantics. Exact protocol versions and transport controls pending.

## P · S · SM · D
FastAPI reference ingress and isolated gateway; adapter/client outside authority boundary. Authenticate → validate schema and scope → invoke authorized domain command → conditional transaction → typed result or operation reference. API owns transport mapping, authoritative modules own state; registry metadata never grants permission. Operation state is distinct from task, permit and remote effect lifecycle. See [system design](../V01-system-architecture/SYSTEM_DESIGN.md), [transactions](../V15-data-and-persistence/TRANSACTION_SEMANTICS.md), [tool access](../V11-security-and-authority/TOOL_ACCESS_CONTROL.md), [harness](../V14-agent-harness/TOOL_EXECUTION.md).

## R — Recovery
Disable unqualified server, stop new claims, reconcile outstanding calls; never fall back to direct agent tool access.

## Acceptance
Unexpected tool/schema, prompt injection in tool metadata, scope mismatch and lost response tests. NOT_RUN.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)
