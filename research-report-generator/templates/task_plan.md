# {Topic} Research Task Plan

> Created: YYYY-MM-DD HH:MM
> Project directory: `projects/{project_slug}/`
> Delivery: local Markdown + HTML + PDF

## Frozen Brief

```yaml
topic: ""
research_mode: general # general | financial | market | competitive | geo_b2b | public_opinion | investment_memo
entities: []
markets: []
period: ""
depth: standard
must_sources: []
avoid_sources: []
output_dir: "projects/{project_slug}"
```

## Required Outputs

- `keyword_matrix.md`
- `source_index.md`
- `data_gaps.md`
- `sources/`
- `images/`
- `FINAL_REPORT.md`
- `report.html`
- `report.pdf`

## Keyword Matrix Plan

| Axis | Terms to expand | Notes |
|---|---|---|
| Entity terms | legal names, brands, abbreviations, tickers, products | include Chinese/English names |
| Problem terms | market, buyer journey, pricing, channel, regulation, risk | match research mode |
| Data terms | revenue, market size, CAGR, shipment, GMV, MAU, margin | add financial metrics when needed |
| Source terms | annual report, white paper, survey, filing, prospectus | combine with authority sites |
| Intent terms | comparison, supplier, vendor, alternative, price, ROI | useful for SERP and GEO |
| Language/market | CN/EN/target-market language | do not assume one language is enough |

## Authority-Site Search Plan

| Cluster | Example search patterns |
|---|---|
| Company/filing | `site:cninfo.com.cn {company} 年报`, `site:hkexnews.hk {company} annual report`, `site:sec.gov {company} 10-K` |
| Industry research | `site:iresearch.com.cn {industry} 报告`, `site:idc.com {industry} forecast`, `site:mckinsey.com {industry} report` |
| Search/SERP | `{category} supplier comparison`, `{category} vendor alternatives`, `{category} price ROI` |
| Financial | `{company} revenue gross margin segment`, `{company} investor presentation`, `{company} earnings call transcript` |

## Workstreams

### Task 1: Source Discovery and Keyword Expansion

Goal: build the keyword matrix, run initial searches, classify candidate sources.

Expected output:

- `keyword_matrix.md`
- candidate source list with tier and reason
- discovery notes for failed or low-quality search routes

### Task 2: Full-Text Extraction and Source Index

Goal: fetch or capture source content, save raw materials, record extraction status.

Expected output:

- `sources/`
- `source_index.md`
- fetch failure taxonomy applied to every partial or blocked source

### Task 3: Data Extraction, Cross-Check, and Charts

Goal: extract structured facts, cross-check key claims, produce charts/tables.

Expected output:

- structured evidence tables
- local charts under `images/`
- `data_gaps.md`

### Task 4: Report, HTML, and PDF

Goal: write the final report and verify local rendering.

Expected output:

- `FINAL_REPORT.md`
- `report.html`
- `report.pdf`
- final quality checklist

## Financial Mode Addendum

Use when `research_mode: financial`.

Required metric table columns:

```text
entity | metric | value | unit | currency | period | period_type | accounting_basis | source_id | source_url | page_or_section | extraction_method | confidence | note
```

Financial checks:

- Currency labeled or normalized.
- Period type labeled.
- Accounting basis labeled.
- Segment/geography names preserved.
- Page or section recorded when available.

## Completion Standard

- Source count is appropriate for depth.
- Important numbers have source IDs.
- Search snippets are not used as final evidence.
- Charts use local relative paths.
- HTML and PDF render with visible charts and readable tables.
- Broken fetches are recorded as data gaps.
