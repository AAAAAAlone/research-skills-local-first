# Research Report Generator

Local-first Codex skill for source-backed research reports.

## What It Does

- Expands a research question into a keyword matrix before searching.
- Searches through available engines, SEO skills, authority sites, and browser fallback.
- Fetches full text from web pages, PDFs, tables, and browser-only pages.
- Saves raw sources under `sources/` and tracks them in `source_index.md`.
- Cross-checks key facts and labels source quality from T0 to T3.
- Builds local charts and tables under `images/`.
- Exports `FINAL_REPORT.md`, `report.html`, and `report.pdf`.

## Default Output

```text
projects/{project_slug}/
├── task_plan.md
├── keyword_matrix.md
├── source_index.md
├── data_gaps.md
├── sources/
├── images/
├── FINAL_REPORT.md
├── report.html
├── report.pdf
└── manifest.json
```

No image hosting, Feishu, Slack, Google Drive, or external delivery is used by default.

## When To Use

Use this skill when the user asks for:

- research report / 调研报告 / 行业分析报告
- competitive report / 竞品分析
- financial-data report / 财务数据抓取与分析
- GEO/B2B report / AI 搜索与 B2B 采购链路研究
- source pack / 资料包
- Markdown + PDF report with charts and tables

## Optional Search Stack

Use any search/data layer that is already available in the environment.

Recommended optional tools:

- OpenSEO: keyword research, SERP inspection, domain comparison, AI brand visibility.
- DataForSEO MCP: Google/Bing/Yahoo SERP, keyword volume, CPC, Labs, OnPage, AI Optimization data.
- General web search: discovery when SEO tools are unavailable.
- User browser / CDP: logged-in pages, anti-bot pages, WeChat articles, JS-rendered pages.

OpenSEO install option:

```bash
npx skills add every-app/open-seo --skill '*' --agent codex
```

DataForSEO MCP option:

```bash
npx dataforseo-mcp-server@latest
```

Only use paid-data tools when credentials already exist or the user approves.

## Workflow

1. Freeze the brief in `task_plan.md`.
2. Build `keyword_matrix.md`.
3. Search with entity, problem, data, source, intent, language, and authority-site terms.
4. Fetch full text and save raw source files.
5. Classify failures instead of hiding them.
6. Cross-check evidence and build structured tables.
7. Create local charts in `images/`.
8. Write `FINAL_REPORT.md`.
9. Render `report.html`.
10. Print and verify `report.pdf`.

## Financial Mode

For financial research, extract metrics into a table before writing narrative.

Required fields:

```text
entity | metric | value | unit | currency | period | period_type | accounting_basis | source_id | source_url | page_or_section | extraction_method | confidence | note
```

Do not mix currencies, periods, or accounting bases without labeling.

## PDF Quality

The PDF must have:

- cover page;
- clear heading hierarchy;
- readable charts and tables;
- figure captions and source notes;
- source appendix;
- explicit data gaps.

If PDF export fails or images are missing, keep Markdown and HTML, record the PDF issue in
`data_gaps.md`, and do not claim PDF success.

## Safety

Generated files must not contain credentials, private IDs, browser cookies, local secrets,
personal contact IDs, or external delivery hooks.
