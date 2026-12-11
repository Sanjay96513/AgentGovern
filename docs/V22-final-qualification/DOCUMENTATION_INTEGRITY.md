# Documentation integrity — V22-03

Status: partial documentary verification; exhaustive qualification pending.

## Observed baseline
Exact merged baseline fc51af8c570d0027a8249589853a8a7011bfc34d; recursive Git tree 978379e8a5698d1ff70c3c072c1ea3b3c9c57ea5 returned nontruncated. Observed 186 Markdown blobs, no non-Markdown files. Canonical map contained 162 technical paths; 155 existed, seven V22 paths planned; no unexpected technical paths. This observation predates V22 creation.

## Qualification procedure
Compare nontruncated candidate tree against canonical IDs/paths and root/planning/template/reference inventory. Verify uniqueness, exact case and file type. Retrieve exact baseline content for every document; parse CommonMark/GFM links and reference definitions, resolve relative paths and GitHub-compatible anchors, detect duplicate headings and inbound references. Exclude code literals from link detection. Render every Mermaid block with pinned renderer in isolated environment; record per-block result and version. Validate requirement IDs, cross-module references and semantic consistency separately.

## Status
| Check | Result |
|---|---|
| Baseline recursive tree | PASS |
| Baseline map/path reconciliation | PASS for 155 existing and seven planned |
| Candidate tree | Evidence required after writes |
| Exhaustive content, links and anchors | NOT_RUN |
| Mermaid rendering | NOT_RUN |
| Independent acceptance | NOT_RUN |

No exhaustive audit claimed from filename checks. External source verification and runtime testing are separate.

[Traceability](../../planning/REQUIREMENT_TRACEABILITY.md) · [Gates](../../planning/IMPLEMENTATION_GATES.md)

## Merged-baseline audit — 2026-12-11
PR #12 merged at `8657f6d1208b44fe07ada4589e969f94c6e9a332`. Nontruncated tree `d173e3c05c208adcd5032a51e3473f9917830dfa` matches P08 candidate. All 193 Markdown blobs and 162 unique canonical technical IDs/paths present; no unexpected technical paths or non-Markdown files. PASS for inventory only.

Two successful exact-ref source batches: seven V22 docs; planning DOCUMENTATION_MAP, IMPLEMENTATION_GATES, REQUIREMENT_TRACEABILITY; V01 SYSTEM_DESIGN, V02 AUTHORITY_HIERARCHY, V03 POLICY_PRECEDENCE, V04 RESOURCE_RESERVATION, V05 FENCING_TOKENS, V11 EXECUTION_PERMITS and KILL_SWITCH, V14 TOOL_EXECUTION, V15 TRANSACTION_SEMANTICS, V19 UNCERTAIN_EXECUTION. All 20 retrieved blob SHAs matched the tree. Limited inline relative-link scan excluding fenced/inline code: 90 links, zero missing targets or anchor-bearing links detected; 15 Mermaid fence openings identified, zero rendered. This is not a GFM parser, anchor audit or render test. Remaining 173 sources not retrieved in successful audit batches. A larger batch exceeded connector call limit; direct local Git access failed DNS; local Mermaid CLI not available on PATH. Full content, GFM references/anchors, diagram rendering and independent review remain NOT_RUN. Obtain an exact-baseline source archive for comprehensive verification. No runtime evidence.

## AUD-05 batches 01–02 — exact merged baseline
Baseline `f7cbdc511727337bc3810257512639583b40764d`, nontruncated tree `44faa334d329c62b1d9a2d7e3c86ac2d1c0e678a`, 193 Markdown blobs. Batch 01: all seven root documents, SHA matches 7/7, 15 simple relative links, one Mermaid fence. Batch 02: all 13 planning, six references and five templates, SHA matches 24/24, 37 simple relative links (planning 30, references 7, templates 0), one Mermaid fence, zero missing targets, zero anchor-bearing links detected. References contained 16 external inline links, not revalidated. Combined exact-baseline coverage 31/193; 52 simple relative links, zero missing targets, two Mermaid fences, zero rendered. Prior 20-document audit overlaps three planning records; historical unique retrieval coverage 48/193, not current-baseline coverage. Limited regex scan excludes simple fenced and inline code; no complete GFM parsing, anchor validation or semantic completeness claim. Three stale planning statements corrected in this PR; changed sources require candidate revalidation. Next audit V00–V02. Independent acceptance and all runtime evidence NOT_RUN.
