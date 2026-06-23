# IO Contract

## Input

```json
{
  "paper_id": "P001",
  "fulltext_path": "path/to/fulltext.txt",
  "reference_list": [],
  "extracted_sections": {
    "results": "",
    "discussion": "",
    "references": ""
  },
  "analysis_basis": "full_text | partial_text | abstract_only",
  "audit_focus": [
    "data_conclusion_integrity",
    "over_interpretation",
    "citation_bias",
    "missing_opposing_views"
  ],
  "language": "zh-CN"
}
```

## Output

```json
{
  "audit_scope_note": "中文说明本次审计依据全文、局部正文还是摘要",
  "data_conclusion_integrity": [
    {
      "discussion_claim": "中文转述或原文短引的讨论论断",
      "matched_result": "中文说明匹配到的结果证据",
      "support_level": "partial",
      "issue": "over_interpretation",
      "reviewer_comment": "中文审稿意见"
    }
  ],
  "citation_bias_audit": {
    "methodological_school": "中文判断学术流派",
    "dominant_citation_cluster": [],
    "possible_bias": "中文偏见诊断",
    "missing_opposing_views": []
  },
  "essential_references": [
    {
      "reference": "",
      "role": "methodological_root",
      "indispensability_reason": "中文说明不可替代原因"
    }
  ]
}
```

## Anti-Fabrication Checks

- `discussion_claim` must be quoted or paraphrased from Discussion.
- `matched_result` must come from Results, table text, figure caption, or extracted numeric result.
- Mark `statistical_support_absent` when no P value, interval, model statistic, or uncertainty is present.
- Do not list missing opposing literature unless it is retrieved from local corpus or external scholarly lookup.
- Except for source titles, DOI, journal, author names, statistical notation, variables, and quoted evidence, all generated fields must be Simplified Chinese when `language` is `zh-CN`.
