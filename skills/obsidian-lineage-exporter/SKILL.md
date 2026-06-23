---
name: obsidian-lineage-exporter
description: Merge academic audit outputs into an Obsidian-compatible Zettelkasten note and optionally trace author team lineage, institutional context, regional study networks, and related papers, with Chinese-first notes. Use after paper audit JSON exists, after direct single-paper analysis, or when the user wants Markdown knowledge cards or research-team tracing.
---

# Obsidian Lineage Exporter

Use this skill as stage 4 after argument and integrity audits are complete.

Default Markdown body language is Simplified Chinese. Preserve original paper
titles, DOI, journal names, author names, source quotes, variables, and method
abbreviations in their original language. Use Chinese for headings, reasoning,
lineage interpretation, benchmark value, limitations, and all generated prose.

## Workflow

1. Read `references/io_contract.md`.
2. Merge triage, argument, integrity, and citation-bias outputs.
3. If lineage tracing is requested, verify team and regional links through local metadata or scholarly search.
4. Write one Markdown note with YAML frontmatter and Mermaid preserved.

## Guardrails

- Do not fabricate DOI, author role, corresponding author, or institution.
- Do not rewrite Mermaid logic from the prior audit unless correcting syntax.
- Every lineage claim must include a traceable source field.
- If inputs came from direct single-paper mode, include a short Chinese provenance section stating the source path and analysis basis.
- Do not output English prose unless it is source metadata, a technical term, or quoted evidence.
