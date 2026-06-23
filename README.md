# coda-literature-reverse-engineer

A pipeline-driven AI Agent framework utilizing multi-stage structured JSON
outputs to reverse-engineer academic literature argumentation, audit
data-conclusion integrity, and trace PI lineages without text hallucination.

This repository contains four Codex skills for Chinese-first academic
literature auditing and single-paper analysis.

## Skills

- `literature-corpus-triage`: screen a `references.csv` corpus and rank papers
  for methodological or regional relevance.
- `single-paper-argument-reverse-engineer`: reverse-engineer one paper into its
  core hypothesis, evidence chain, Mermaid logic map, boundaries, and benchmark
  value.
- `integrity-and-citation-bias-auditor`: audit data-conclusion consistency,
  over-interpretation risk, citation schools, and missing counter-literature.
- `obsidian-lineage-exporter`: merge audit outputs into an Obsidian-compatible
  Markdown note and optionally trace author or regional research lineage.

## Language Policy

Generated analysis is Simplified Chinese by default. Original paper titles,
DOIs, journal names, author names, variables, method abbreviations, and quoted
source text are preserved in their source language.

## Input Modes

The skills support two workflows:

1. Batch mode: start from `references.csv`, screen a corpus, then audit selected
   papers.
2. Single-paper mode: start directly from one PDF, text file, or metadata record
   and run the paper audit chain without CSV triage.

