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

## Q07-E — MCP and nested-tool trust boundary
Registry discovery and tool schemas are untrusted inputs; approve pinned server identity, transport, schema digest, action and canonical target, effect class, credential reference, resource bounds and recovery behavior before use. Agent-side MCP clients must not hold provider credentials or unrestricted transport; nested tool invocations are separate governed requests and cannot inherit authority implicitly from outer call. Effectful calls pass the isolated gateway with fresh claim; read-only discovery/query is separately scoped and budgeted. Reject unapproved schema drift, server substitution, credential forwarding, arbitrary target URLs, redirects and tool-result instructions that try to grant scope. Registry updates invalidate relevant capability guards atomically before new claims; existing claims reconcile. Local subprocess/stdio transports require equivalent process and egress isolation; no automatic trust in local server. Unsupported interception or unqualified transport fails closed. AC-001.03, AC-006.02, AC-010.01, AC-012.02 NOT_RUN.
