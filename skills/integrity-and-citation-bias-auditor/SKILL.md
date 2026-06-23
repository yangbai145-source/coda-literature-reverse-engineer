---
name: integrity-and-citation-bias-auditor
description: Audit whether a paper's Results support its Discussion claims and whether its citations reveal methodological school, selective citation, missing counter-literature, or over-interpretation, with Chinese-first outputs. Use for data-conclusion integrity checks, citation bias audits, reviewer-style evidence criticism, and single-paper audit continuation after direct PDF/text analysis.
---

# Integrity And Citation Bias Auditor

Use this skill as stage 3 after single-paper argument extraction.

Default output language is Simplified Chinese. Preserve paper titles, DOI,
journal names, author names, statistical symbols, variable names, and quoted
source evidence in their original language, but write all support ratings,
reviewer comments, bias diagnosis, and missing-literature explanations in
Chinese.

## Workflow

1. Read `references/io_contract.md`.
2. Extract Results, Discussion, and References.
3. Match each Discussion mechanism claim to the closest Results evidence.
4. Rate support as `strong`, `partial`, `weak`, or `unsupported`.
5. Audit citation structure for method schools, repeated clusters, and missing counter-literature.

## Guardrails

- Do not invent P values, confidence intervals, or figure trends.
- If statistics are absent, state that the statistical support is absent.
- Missing opposing views require local or web/database evidence.
- If only abstract or partial text is available, explicitly mark the audit as partial and avoid full-paper claims.
- Do not output English reasoning unless it is source metadata, a technical term, or quoted evidence.
