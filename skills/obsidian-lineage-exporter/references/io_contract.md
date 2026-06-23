# IO Contract

## Input

```json
{
  "paper_id": "P001",
  "argument_audit_json": "outputs/P001_argument.json",
  "integrity_audit_json": "outputs/P001_integrity.json",
  "metadata": {
    "title": "",
    "authors": "",
    "year": null,
    "doi": "",
    "corresponding_author": "",
    "corresponding_address": ""
  },
  "lineage_search_config": {
    "author_query": "",
    "region_query": "",
    "year_range": "2015-2026"
  },
  "analysis_basis": "full_text | partial_text | abstract_only",
  "output_dir": "./obsidian_notes",
  "language": "zh-CN"
}
```

## Output

```json
{
  "markdown_file": "YYYY_Author_First_three_words.md",
  "lineage_report": {
    "corresponding_author": "",
    "institution": "",
    "team_position": "中文说明团队生态位",
    "related_team_outputs": [],
    "regional_competing_teams": [],
    "inspiration_for_our_paper": "中文说明对当前论文的启发"
  },
  "obsidian_yaml": "---\\ntitle: ...\\n---"
}
```

## Anti-Fabrication Checks

- File name must be generated from real metadata; unknown values use `unknown`.
- YAML DOI must be `unknown` when not verified.
- Team outputs and regional competitors require title, year, author/team, and source.
- The Markdown body must preserve outputs from earlier stages instead of silently reinterpreting them.
- Except for source titles, DOI, journal, author names, method abbreviations, variables, and quoted evidence, all generated Markdown prose must be Simplified Chinese when `language` is `zh-CN`.
