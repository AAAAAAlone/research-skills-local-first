# Reference: Sanitized Good Case

This example is anonymized. Replace every company, number, URL, and source with real evidence during actual execution.

## Example Project

```text
projects/example-b2b-geo-report/
├── task_plan.md
├── keyword_matrix.md
├── source_index.md
├── data_gaps.md
├── sources/
│   ├── S01-official-annual-report.md
│   ├── S02-industry-whitepaper.md
│   └── S03-serp-export.md
├── images/
│   ├── chart-01-buyer-journey.png
│   ├── chart-02-search-intent-matrix.png
│   └── chart-03-competitive-visibility.png
├── FINAL_REPORT.md
├── report.html
└── report.pdf
```

## Example Brief

```yaml
topic: "Industrial inspection equipment GEO opportunity"
research_mode: geo_b2b
entities:
  - "Example Brand A"
  - "Example Brand B"
markets:
  - "China"
  - "North America"
period: "2024-2026"
depth: standard
must_sources:
  - "company official pages"
  - "annual reports or filings when available"
  - "industry research reports"
  - "SERP evidence from at least two search engines"
avoid_sources:
  - "screenshots without source URLs"
  - "anonymous reposts"
```

## Keyword Matrix Example

| Axis | Examples |
|---|---|
| Entity terms | `Example Brand A`, `Brand A inspection`, `Brand A annual report`, ticker |
| Problem terms | `industrial inspection supplier`, `quality control automation`, `machine vision deployment` |
| Data terms | `market size`, `CAGR`, `revenue`, `gross margin`, `shipment`, `search volume` |
| Source terms | `annual report`, `white paper`, `investor presentation`, `survey`, `case study` |
| Intent terms | `supplier comparison`, `price`, `ROI`, `implementation`, `alternative` |
| Authority site terms | `site:sec.gov`, `site:cninfo.com.cn`, `site:mckinsey.com`, `site:iresearch.com.cn` |

## Source Index Example

| id | tier | title | publisher | date | url_or_file | extraction_method | fetch_status | confidence | note |
|---|---|---|---|---|---|---|---|---|---|
| S01 | T1 | Example Brand A Annual Report 2025 | Company IR | 2026-03-30 | sources/S01-official-annual-report.md | pdf_text | fetch_success | high | page 42 for revenue |
| S02 | T2 | Industrial AI Inspection Market Report | Research Publisher | 2026-01-10 | sources/S02-industry-whitepaper.md | web_fetch | fetch_partial | medium | market-size table extracted, methodology missing |
| S03 | T2 | Google and Bing SERP comparison export | Search tools | 2026-06-11 | sources/S03-serp-export.md | search_tool | fetch_success | medium | snippets used only for discovery |
| S04 | T3 | Forum discussion about vendor selection | Industry forum | 2026-06-09 | sources/S04-forum.md | cdp_browser | fetch_success | low | weak evidence only |

## Report Excerpt Example

```markdown
# Industrial Inspection GEO Opportunity Is Strongest in Supplier-Comparison Queries

> Generated: 2026-06-11
> Scope: China and North America, 2024-2026
> Source count: 18
> Output: local Markdown + HTML + PDF

## Executive Judgment

- Supplier-comparison queries are the highest-value GEO entry point because buyers search for vendor alternatives before requesting quotes; SERP evidence from Google and Bing shows comparison pages and trade directories occupying most top results [S03].
- Example Brand A has stronger official evidence depth than Example Brand B because its annual report discloses segment revenue and customer industries, while Brand B only publishes product news in the accessible sources [S01][S05].
- 缺少数据：no verified public source disclosed quote-to-order conversion rate for the category.

## Key Numbers

| Metric | Finding | Period | Source |
|---|---:|---|---|
| Segment revenue | 1.23 billion local currency | FY2025 | S01 |
| Market CAGR | 8.4% | 2024-2029 forecast | S02 |
```

## Good-Case Traits

- The keyword matrix exists before the first broad search.
- Every important claim has a source ID.
- Search snippets only identify targets; full-text fetch supports facts.
- T3 sources are clearly marked as weak evidence.
- Charts are local files and render in Markdown, HTML, and PDF.
- Data gaps are explicit and not hidden in wording.
