# Reference: Sanitized Strategic Intelligence Example

This file is a format example only. Replace all placeholder facts, companies, numbers, and links with
real verifiable sources during actual execution.

## Watch Profile Example

```yaml
topic: "Industrial automation supplier visibility"
competitors:
  - "Example Company A"
  - "Example Company B"
  - "Example Company C"
markets:
  - "CN"
  - "US"
horizon_days: 30
depth: standard
research_mode: geo_b2b
focus_areas:
  - "supplier discovery"
  - "AI search visibility"
  - "procurement journey"
must_sources:
  - "official company pages"
  - "filings or annual reports when available"
  - "industry research"
avoid_sources:
  - "anonymous reposts"
  - "screenshots without URLs"
output_subdir: "output/strategic-intel-cn/2026-06-11-example-industrial-automation"
```

## Keyword Matrix Example

| Axis | Example terms |
|---|---|
| Entity | `Example Company A`, `Company A automation`, `Company A annual report` |
| Event | `partnership`, `capacity`, `new product`, `case study`, `certification` |
| Data | `revenue`, `gross margin`, `market share`, `shipment`, `CAGR` |
| Source | `annual report`, `investor presentation`, `white paper`, `industry report` |
| Intent | `supplier comparison`, `vendor alternative`, `price`, `ROI`, `implementation` |
| Authority | `site:cninfo.com.cn`, `site:sec.gov`, `site:mckinsey.com`, `site:iresearch.com.cn` |

## Brief Excerpt Example

```markdown
## 执行摘要

- Example Company A has stronger source-backed visibility than Example Company B because its official site and annual report disclose product lines, vertical customers, and 2025 segment revenue; Example Company B's accessible sources are mostly press releases [S01][S02].
- Supplier-comparison queries are the most valuable GEO entry point because SERP evidence from two search routes shows directories, comparison articles, and vendor pages occupying most first-page positions [S03].
- 缺少数据：no accessible T0/T1 source disclosed category-level quote-to-order conversion rate.

## 近期变化时间线

- 2026-05-18: Example Company A published a new automation product page with customer-industry wording that can support AI citation extraction [S04].
- 2026-05-09: A mainstream industry outlet reported that Example Company C expanded overseas distribution; the claim still needs official confirmation [S05].
```

## Sources Example

| id | tier | title | publisher | publish_or_access_date | url_or_file | extraction_method | fetch_status | confidence | note |
|---|---|---|---|---|---|---|---|---|---|
| S01 | T1 | Example Company A Annual Report 2025 | Company IR | 2026-03-30 | sources/S01-annual-report.md | pdf_text | fetch_success | high | revenue on p.42 |
| S02 | T1 | Example Company B Product News | Company website | 2026-05-12 | sources/S02-product-news.md | web_fetch | fetch_success | high | official page |
| S03 | T2 | SERP comparison export | Search tools | 2026-06-11 | sources/S03-serp-export.md | search_tool | fetch_success | medium | snippets used only for discovery |
| S04 | T1 | Product page extract | Company website | 2026-05-18 | sources/S04-product-page.md | headless_browser | fetch_success | high | JS-rendered page |
| S05 | T2 | Industry media report | Industry outlet | 2026-05-09 | sources/S05-media-report.md | web_fetch | fetch_partial | medium | official confirmation not found |
| S06 | T3 | Forum discussion on supplier selection | Forum | 2026-06-08 | sources/S06-forum.md | cdp_browser | fetch_success | low | weak evidence only |

## Common Decisions

### T3 use

Use T3 only for narrative clues, sentiment, buyer language, and content trends. Mark it as weak evidence.

### Conflicting sources

Prefer T0/T1. If two credible sources conflict, keep both values, identify the stronger source, and add a verification question.

### Sources shortage

If source count is below the depth target, keep the brief but state:

```text
缺少数据：本轮 Sources 数量低于 {depth} 档位要求，建议补充 {source type or search route}.
```

### Browser or CDP use

Record the method in Sources. Do not write logged-in-only or browser-only content as public evidence unless a public URL or user-approved extract is available.
