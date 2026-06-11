---
name: research-report-generator
description: >-
  Local-first research report generator. Use when the user needs a source-backed research report,
  industry report, competitive report, financial-data report, GEO/B2B research, or a material pack
  that expands keyword matrices, searches multiple engines and authority sites, fetches full text,
  cross-checks evidence, creates charts/tables, and exports Markdown + HTML + PDF locally.
---

# Research Report Generator

## Core Contract

Generate a local, source-backed report from a research question.

Default output is local only:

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

Do not send files externally, upload images, use a remote image host, or create spreadsheets unless
the user explicitly asks. Charts must be saved under `images/` and referenced with relative paths so
`FINAL_REPORT.md`, `report.html`, and `report.pdf` can load them after the folder is moved.

## Required Deliverables

- `FINAL_REPORT.md`: primary report, conclusion-first, with local relative image paths.
- `report.html`: structured HTML with a cover, table of contents, readable headings, tables, figures, and source links.
- `report.pdf`: exported from `report.html`; keep only after checking that cover, headings, charts, and tables render.
- `sources/`: fetched text, PDFs, screenshots, browser extracts, and any user-provided source files.
- `source_index.md`: every source with URL, publisher, date, tier, extraction method, and status.
- `data_gaps.md`: explicit missing data, blocked pages, partial fetches, and follow-up questions.

## Research Modes

Ask for a mode only when the user's intent is unclear. Otherwise infer conservatively.

```yaml
research_mode: general | financial | market | competitive | geo_b2b | public_opinion | investment_memo
depth: light | standard | deep
output_format: markdown_html_pdf
delivery: local
```

Mode requirements:

- `financial`: extract structured financial metrics, periods, units, currencies, page numbers, and accounting basis.
- `market`: market size, CAGR, segmentation, channels, pricing, and competition.
- `competitive`: product, pricing, channel, customers, partnerships, organization, and risk signals.
- `geo_b2b`: buyer journey, search behavior, AI search, keyword intent, search platforms, and GEO value.
- `public_opinion`: T3 evidence only; mark as weak evidence and do not use it for precise operating facts.
- `investment_memo`: thesis, key numbers, catalysts, risks, valuation signals, and verification questions.

## Phase 1: Freeze the Brief

Create `task_plan.md` before searching.

Minimum fields:

```yaml
topic: ""
research_mode: ""
entities: []
markets: []
period: ""
depth: standard
must_sources: []
avoid_sources: []
output_dir: "projects/{project_slug}"
```

For `financial` mode, also require:

```yaml
required_metrics:
  - revenue
  - gross_profit
  - gross_margin
  - operating_profit
  - net_profit
  - cash_flow_from_operations
  - capex
  - debt
  - segment_revenue
  - geography_revenue
financial_basis:
  currency: "as reported unless normalized"
  period_grain: annual | quarterly | half_year
  accounting_basis: GAAP | IFRS | local_standard | non_gaap | unknown
```

If a required metric is not available, write `缺少数据：{metric}，未在已访问来源中找到可核验口径`.

## Phase 2: Build the Keyword Matrix

Create `keyword_matrix.md`. Do not start broad searching until this matrix exists.

For every topic, expand across six axes:

1. **Entity terms**: legal name, brand names, abbreviations, English names, ticker, product names, executive names.
2. **Problem terms**: market size, growth, buyer journey, pricing, channel, adoption, regulation, risk.
3. **Data terms**: revenue, shipment, MAU, GMV, CAGR, gross margin, ASP, order volume, market share.
4. **Source terms**: annual report, investor presentation, prospectus, filing, white paper, survey, index, dataset.
5. **Intent terms**: comparison, supplier, vendor, alternative, review, use case, implementation, cost, ROI.
6. **Language/market terms**: Chinese, English, and target-market language where relevant.

Add authority-site and whitelist searches:

```text
site:cninfo.com.cn {company} 年报
site:sse.com.cn {company} 公告
site:hkexnews.hk {company} annual report
site:sec.gov {company} 10-K
site:iresearch.com.cn {industry} 报告
site:mckinsey.com {industry} report
site:gartner.com {industry} report
site:statista.com {industry} market size
site:oecd.org {topic} data
site:worldbank.org {topic} data
```

Suggested China authority whitelist:

- Regulatory and filings: 巨潮资讯, 上交所, 深交所, 北交所, 港交所披露易, 国家统计局, 工信部, 商务部.
- Industry and research: 艾瑞咨询, QuestMobile, CNNIC, 中国信通院, 头豹, 36氪研究院, 亿欧智库.
- Company sources: official website, IR site, annual report, prospectus, investor presentation, earnings call transcript.

Suggested global authority whitelist:

- Filings and public data: SEC EDGAR, Companies House, World Bank, OECD, IMF, WTO, UN Comtrade.
- Research and consulting: McKinsey, BCG, Bain, Deloitte, PwC, EY, Gartner, Forrester, IDC, Statista.
- Market and SERP data: OpenSEO, DataForSEO, Google Search Console, Google Ads Keyword Planner, Microsoft Advertising Keyword Planner.

## Phase 3: Search and Source Acquisition

Use a three-layer search and fetch funnel.

### Layer 1: Multi-Engine Discovery

Use the best available search tools in this order:

1. Installed SEO/search skills or MCPs, if available.
2. OpenSEO skills/MCP for keyword research, SERP inspection, domain comparison, and AI brand visibility.
3. DataForSEO MCP for Google/Bing/Yahoo SERP, keyword volume, CPC, Labs, OnPage, and AI Optimization data when credentials exist.
4. General web search for discovery.
5. Manual browser search when automated search is blocked or when the user specifically wants their browser session used.

OpenSEO optional install:

```bash
npx skills add every-app/open-seo --skill '*' --agent codex
```

OpenSEO MCP examples:

```bash
codex mcp add openseo --url https://app.openseo.so/mcp
codex mcp add openseo --url http://localhost:3001/mcp
```

DataForSEO MCP optional setup:

```bash
npx dataforseo-mcp-server@latest
```

Only use paid-data tools when credentials are already configured or the user explicitly approves.

### Layer 2: Full-Text Fetch

After discovery, fetch the full text. Do not treat search snippets as final evidence.

Allowed extraction paths:

- `web_fetch` / OpenCLI / direct HTTP download for static HTML, PDFs, tables, and reports.
- PDF text extraction for machine-readable PDFs.
- OCR only when PDFs or screenshots are scanned images and the data is important.
- Browser extraction when the content is JS-rendered, blocked, logged-in, or only visible after interaction.

Save outputs under `sources/` and record each source in `source_index.md`.

### Layer 3: Browser and CDP Fallback

Use the user's own browser only when needed for logged-in pages, search result inspection, anti-bot pages, WeChat articles,
or sites where direct fetch fails. Do not steal foreground focus.

Preferred order:

1. Headless browser for public pages.
2. A new background browser context or background tab.
3. Chrome CDP attached to a dedicated browser profile.
4. Foreground browser control only after explicit user approval.

CDP launch pattern:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.chrome-cdp-research" \
  --no-first-run
```

Record extraction method as one of:

```text
search_tool | search_snippet_only | web_fetch | direct_download | pdf_text | ocr | headless_browser | cdp_browser | user_provided
```

## Fetch Failure Taxonomy

Every failed or partial source must be classified:

```text
fetch_success          Full content extracted.
fetch_partial          Only partial text, abstract, or snippet extracted.
fetch_blocked          403, CAPTCHA, login wall, anti-bot, or paywall.
fetch_render_required  JavaScript rendering required.
fetch_ocr_required     Scanned PDF or image table requires OCR.
source_unavailable     Original source unavailable; only secondary citation found.
source_conflict        Sources disagree on the same metric.
```

Do not convert a fetch failure into a content conclusion. Write a data gap.

## Source Quality and Cross-Checking

Use source tiers:

- T0: regulatory, exchange, statutory filings, official government data.
- T1: company IR, annual/interim reports, official press releases, primary datasets.
- T2: mainstream media, research institutions, consulting reports, reputable industry databases.
- T3: social platforms, forums, self-media, UGC, community discussion. Weak evidence only.

For important claims:

- Prefer T0/T1.
- Cross-check with at least two independent sources when possible.
- Separate fact from inference.
- Keep exact numbers, years, industry names, platform names, and representative quotes.
- If sources conflict, write both values and explain which source is stronger.

## Financial Mode Rules

Financial data must be extracted into a structured table before narrative writing.

Required columns:

```text
entity | metric | value | unit | currency | period | period_type | accounting_basis | source_id | source_url | page_or_section | extraction_method | confidence | note
```

Rules:

- Never mix currencies without a normalization note.
- Never mix annual, quarterly, and trailing-twelve-month figures without labeling.
- Mark non-GAAP, adjusted, pro forma, or management estimates.
- For segment or geography revenue, preserve the original segment names.
- Keep page numbers or PDF section names when available.

## Phase 4: Chart and Table Production

Charts are local assets:

```text
images/chart-01-market-size.png
images/chart-02-competitive-matrix.png
```

Chart requirements:

- Title states the conclusion, not just the metric.
- Include source, time period, unit, and calculation note.
- Use PNG for PDF reliability; SVG may be kept as a companion file.
- Tables should preserve raw source figures and not over-summarize.

## Phase 5: Report Writing

The report must be conclusion-first and source-backed.

Required structure:

```markdown
# {Conclusion-Style Report Title}

> Generated: YYYY-MM-DD
> Scope: geography, period, entities
> Source count: N
> Output: local Markdown + HTML + PDF

## Executive Judgment
- {conclusion with number/source}

## Key Numbers
| Metric | Finding | Period | Source |

## Source-Backed Analysis
## Charts and Tables
## Implications
## Data Gaps
## Source Appendix
```

Writing rules:

- Titles and bullets must begin with the conclusion.
- Every key number must have a source ID.
- Use `缺少数据：...` when a needed value is missing.
- Do not invent market size, search volume, or financial metrics.

## Phase 6: HTML and PDF Export

`report.html` must include:

- Cover page with report title, scope, date, source count, and disclaimer.
- Table of contents.
- Clear H1/H2/H3 hierarchy.
- Figure blocks with captions and source notes.
- Tables with readable column widths.
- Source appendix links.

PDF export preference:

1. Existing local export tool.
2. Playwright/Chromium print-to-PDF from `report.html`.
3. Pandoc only if installed or requested.

Before finishing:

- Open `report.html` or inspect it with a browser.
- Confirm local images load.
- Confirm `report.pdf` exists and key charts/tables are visible.
- Do not keep a broken PDF.

## Quality Checklist

- Keyword matrix exists before searching.
- At least one search route was attempted per keyword cluster.
- Search snippets were not used as final evidence.
- Every source has tier, URL/file path, extraction method, and fetch status.
- Financial metrics have period, currency, unit, basis, and source page/section.
- Charts are local files and render in Markdown/HTML/PDF.
- PDF has a cover, clear hierarchy, readable tables, and visible charts.
- No credentials, private IDs, browser cookies, local secrets, or external delivery hooks are in the output.
