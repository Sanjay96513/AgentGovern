# Documentation standards

All repository changes in P00–P08 are Markdown only. Planning owns schedule, scope, decisions, risks and gates; technical docs own normative design; references own external provenance. One authoritative definition per contract; reference it rather than duplicating it.

## Structure
Stable module/document IDs from the [map](DOCUMENTATION_MAP.md); requirements GOV-nnn; acceptance cases AC-nnn; ADR and risk IDs from their canonical registers. Label status PROPOSED, REVIEWED, ACCEPTED or SUPERSEDED. A planned path is code text until created. Use relative links and unique headings. Record exact baseline and changes in each PR.

## Architecture views
L components and boundaries; P deployment and trust zones; W workflow and failure branches; S ordered messages and authorization; SM states, guards and terminal conditions; D ownership, consistency and tenancy; R retries, uncertain effects and reconciliation. Consolidate views in technical module designs, with explicit N/A rationale for nontechnical documents. Mermaid source is not rendering evidence.

## Review protocol
Check scope, requirement traceability, link targets, anchors, Mermaid rendering, consistency, security, failure semantics, testability and evidence. Record PASS/FAIL/NOT_RUN separately. No self-authored review counts as independent. Never promote a design claim to runtime PASS. No unapproved license, implementation or expenditure.

## Evidence record
Requirement, artifact path, exact ref, procedure, observed result, reviewer, date, limitations and disposition. Preserve negative results. See [template](../templates/TECHNICAL_DESIGN_TEMPLATE.md) and [review template](../templates/REVIEW_TEMPLATE.md).
