---
name: literature-corpus-triage
description: Screen a literature CSV corpus for high-value methodological foundations and direct regional comparators, with Chinese-first audit outputs. Use when Codex needs to read references.csv or similar Title/Abstract tables, rank papers for relevance to a target manuscript, filter background-only citations, export structured triage results for downstream paper audits, or prepare a selected single paper for direct analysis.
---

# Literature Corpus Triage

Use this skill as stage 1 of a literature-bank audit.

Default output language is Simplified Chinese. Preserve original paper titles,
DOIs, journal names, author names, variable names, and quoted source text in
their original language, but write all reasoning, comments, categories,
screening reasons, and suggested manuscript uses in Chinese.

## Workflow

1. Read `references/io_contract.md`.
2. Load the CSV with a structured parser.
3. Score records using explicit keyword hits plus semantic relevance to the target research topic.
4. Classify included records as:
   - `methodological_foundation`
   - `regional_background`
   - `both`
5. Export JSON with included and excluded records.

## Single-Paper Handoff

When the user provides one PDF, one extracted text file, or one metadata record
instead of a CSV corpus, skip corpus ranking and emit a one-paper handoff object
for `single-paper-argument-reverse-engineer`. Include the source path,
available metadata, extracted abstract or text availability, and a Chinese
screening note explaining why the paper is suitable for single-paper analysis.

## Guardrails

- Do not include a record unless Title or Abstract provides traceable evidence.
- Preserve matched terms or quoted abstract snippets for every inclusion.
- Treat missing metadata as missing; do not fabricate DOI, year, authors, or journal.
- Do not output English reasoning unless the English text is copied from source metadata or quoted evidence.
