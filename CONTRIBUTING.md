# Contribution standards

Current phase: documentation only. Create focused branches and pull requests. Explain scope, requirements affected, decisions, evidence, risks and unresolved questions. Do not modify unrelated files.

## Documentation rules
Separate planning from technical documentation. Use stable requirement IDs, canonical relative links, explicit assumptions and testable acceptance criteria. Technical module designs consolidate Logical, Physical, Workflow, Sequence, State machine, Data ownership and Recovery (L/P/W/S/SM/D/R); justify nonapplicable views. Embed Mermaid diagrams in Markdown. Distinguish proposed designs from verified behavior.

## Review gate
Check changed paths, links, anchors, diagram rendering, cross-document consistency, security impact and requirement traceability. Report unrun checks as NOT_RUN. No fabricated evidence. Obtain owner approval before implementation, infrastructure changes, expenditure or license adoption. No secrets or personal data in commits.

See [agent instructions](AGENTS.md) and [security](SECURITY.md).
