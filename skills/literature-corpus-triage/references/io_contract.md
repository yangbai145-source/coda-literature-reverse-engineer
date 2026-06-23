# IO Contract

## Input

```json
{
  "csv_path": "references.csv",
  "single_paper_path": "optional/path/to/paper.pdf",
  "single_paper_metadata": {
    "title": "",
    "authors": "",
    "year": null,
    "doi": ""
  },
  "research_topic": "target manuscript title or research question",
  "keywords": ["CoDA", "log-ratio", "soil geochemistry"],
  "year_min": 2010,
  "max_candidates": 30,
  "language": "zh-CN"
}
```

Use `csv_path` for batch screening. Use `single_paper_path` or
`single_paper_metadata` for one-paper handoff without corpus ranking.

## Output

```json
{
  "screening_summary": {
    "total_records": 0,
    "included": 0,
    "excluded": 0
  },
  "included_papers": [
    {
      "paper_id": "P001",
      "title": "",
      "abstract": "",
      "year": null,
      "relevance_type": "methodological_foundation",
      "score": 0.0,
      "matched_terms": [],
      "evidence_snippet": "",
      "reason_for_inclusion": "中文纳入理由",
      "suggested_use": "中文建议用途"
    }
  ],
  "excluded_papers": [
    {
      "title": "",
      "reason": "中文排除理由"
    }
  ],
  "single_paper_handoff": {
    "enabled": false,
    "paper_id": "P001",
    "source_path": "",
    "metadata_status": "中文说明元数据完整度",
    "text_status": "中文说明正文或摘要是否可用",
    "screening_note": "中文说明为何进入单篇分析"
  }
}
```

## Anti-Fabrication Checks

- `included_papers[].matched_terms` must be non-empty unless `semantic_reason` is present.
- `evidence_snippet` must come from the Title or Abstract.
- `score` must be computed by code or a disclosed scoring rule.
- Exclusions must be retained so the filter is auditable.
- Except for source titles, DOI, journal, author names, keywords, and quoted snippets, all generated fields must be Simplified Chinese when `language` is `zh-CN`.
