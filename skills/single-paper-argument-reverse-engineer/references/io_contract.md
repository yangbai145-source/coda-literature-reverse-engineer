# IO Contract

## Input

```json
{
  "paper_id": "P001",
  "title": "",
  "abstract": "",
  "single_paper_path": "optional/path/to/paper.pdf",
  "fulltext_path": "optional/path/to/fulltext.txt",
  "analysis_basis": "full_text | partial_text | abstract_only",
  "target_paper_context": {
    "title": "",
    "key_sections": ["Introduction", "Methods", "Discussion"],
    "known_focus": []
  },
  "language": "zh-CN"
}
```

## Output

```json
{
  "paper_id": "P001",
  "source_path": "",
  "analysis_basis": "full_text",
  "extraction_quality_note": "中文说明正文抽取质量",
  "minimal_summary": "中文极简工作总结",
  "argument_map_mermaid": "flowchart TD",
  "precise_boundaries": {
    "spatial_scale": "中文时空边界",
    "temporal_scale": "中文时间尺度边界",
    "methodological_limits": "中文方法学局限",
    "data_uncertainties": "中文数据不确定性"
  },
  "benchmark_value": {
    "recommended_section": "中文建议章节",
    "specific_insert_point": "中文具体嵌入位置",
    "reason": "中文理由"
  },
  "key_claims": [
    {
      "claim": "中文概括的核心论断",
      "supporting_evidence_from_paper": "来自原文的证据或中文转述并标注来源",
      "confidence": "medium"
    }
  ]
}
```

## Anti-Fabrication Checks

- `supporting_evidence_from_paper` is required for every claim.
- Mermaid nodes that mention data, statistics, or figures must map to provided text.
- If only Title/Abstract are available, set `confidence` no higher than `medium`.
- Missing DOI, year, or author metadata must remain missing.
- Except for source titles, DOI, journal, author names, method abbreviations, variables, and quoted evidence, all generated fields must be Simplified Chinese when `language` is `zh-CN`.
