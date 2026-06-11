# Task {N}: {Subtopic} Research Instruction

> Assigned: YYYY-MM-DD HH:MM
> Project directory: `projects/{project_slug}/`
> Delivery: local files only

## Objective

{One-sentence objective for this subtask.}

## Scope

```yaml
topic: ""
research_mode: ""
entities: []
markets: []
period: ""
depth: standard
```

## Required Questions

1. {Question 1}
2. {Question 2}
3. {Question 3}

## Search Procedure

1. Expand terms across entity, problem, data, source, intent, and language axes.
2. Search authority sites with `site:` queries.
3. Use available search skills/MCPs first when they provide SERP or keyword data.
4. Use general web search for discovery when SEO tools are unavailable.
5. Use browser/CDP only when direct fetch fails, source needs login, or the page is rendered dynamically.

## Candidate Source Quality

| Tier | Acceptable use |
|---|---|
| T0 | Regulatory, exchange, government, statutory filings. Facts and numbers. |
| T1 | Company IR, annual/interim reports, official releases, primary datasets. Facts and numbers. |
| T2 | Mainstream media, reputable research, consulting, industry databases. Facts with caution. |
| T3 | Forums, social platforms, self-media, UGC. Weak evidence and narrative only. |

## Extraction Procedure

For every selected source:

1. Fetch full text or download original file.
2. Save raw content to `sources/`.
3. Add an entry to `source_index.md`.
4. Classify extraction status.
5. Extract facts only from accessible source content, not snippets.

Fetch status values:

```text
fetch_success | fetch_partial | fetch_blocked | fetch_render_required | fetch_ocr_required | source_unavailable | source_conflict
```

Extraction method values:

```text
search_tool | web_fetch | direct_download | pdf_text | ocr | headless_browser | cdp_browser | user_provided | search_snippet_only
```

`search_snippet_only` can only support source discovery, not final facts.

## Financial Mode

If this task is financial, output a structured table:

```text
entity | metric | value | unit | currency | period | period_type | accounting_basis | source_id | source_url | page_or_section | extraction_method | confidence | note
```

Do not mix currencies, periods, or accounting bases without notes.

## Output Files

```text
projects/{project_slug}/task{N}_{slug}/
├── task{N}_{slug}.md
├── extracted_data.csv        # optional when useful
└── images/
    ├── chart-01.png
    └── chart-02.png
```

## Markdown Output Format

```markdown
# Task {N}: {Conclusion-Style Title}

> Scope: ...
> Source count: ...

## Findings

- {Finding with source ID}
- 缺少数据：{missing data}

## Evidence Table

| Claim | Evidence | Source ID | Confidence |
|---|---|---|---|

## Charts

![Conclusion-style chart title](images/chart-01.png)

Caption: {chart conclusion}. Source: {source IDs}.

## Source Notes

| id | tier | title | url_or_file | extraction_method | fetch_status | note |
|---|---|---|---|---|---|---|
```

## Completion Checklist

- [ ] Keyword terms were expanded before searching.
- [ ] Full text was fetched or failure was recorded.
- [ ] All important numbers have source IDs.
- [ ] T3 evidence is marked weak.
- [ ] Local chart paths are relative.
- [ ] Missing data is explicit.
