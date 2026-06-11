---
name: strategic-intelligence-cn
description: >-
  Reference-first China strategic intelligence skill. Use for competitive tracking, industry scan,
  investment research, public-opinion clues, GEO/B2B intelligence, and periodic briefs that need a
  frozen watch profile, keyword matrix, multi-engine/source search, verifiable sources, local
  Markdown + HTML + PDF output, and a Sources appendix.
---

# Strategic Intelligence CN

## Core Contract

Produce a local, reference-first intelligence brief. Every key fact, number, date, event, and claim
must map to a source row. If a source is missing or weak, mark it as `待核实` or write
`缺少数据：...`.

Default output:

```text
output/strategic-intel-cn/{YYYY-MM-DD-topic}/
├── watch_profile.yaml
├── keyword_matrix.md
├── source_index.md
├── sources/
├── images/
├── brief.md
├── report.html
└── report.pdf
```

No external sending, image hosting, or private delivery hook is used by default.

## When To Use

- 战略情报、战略规划、行业扫描、竞品跟踪、竞品对标
- 投研、投资备忘录、行业研究、VP 简报
- 周报/月报/定期简报
- 舆情线索、内容趋势、口碑观察
- GEO/B2B 搜索与采购链路研究

## Required Startup Fields

Ask for missing fields before searching. If the user gives enough context, infer conservative defaults.

```yaml
topic: ""
competitors: []
horizon_days: 30
depth: light | standard | deep
focus_areas: []
markets: ["CN"]
research_mode: strategic | competitive | financial | geo_b2b | public_opinion | investment_memo
```

Depth targets:

| Depth | Fact target | Clue target | Sources minimum |
|---|---:|---:|---:|
| light | 3-5 per entity | 1 | 8 |
| standard | 6-10 per entity | 2-4 | 15 |
| deep | 10-20 per entity | 5+ | 25 |

## Evidence Tiers

| Tier | Sources | Use |
|---|---|---|
| T0 | Regulators, exchanges, statutory filings, government data | Facts and precise numbers |
| T1 | Company IR, annual/interim reports, official releases, primary datasets | Facts and precise numbers |
| T2 | Mainstream media, reputable research institutions, consulting reports | Facts with caution and dates |
| T3 | WeChat, Xiaohongshu, forums, Zhihu, self-media, UGC | Weak evidence and narrative clues only |

T3 cannot support revenue, market size, market share, valuation, conversion, shipment, or other precise operating numbers.

## Step 1: Freeze Watch Profile

Create `watch_profile.yaml` and reuse it for reruns.

```yaml
topic: ""
competitors: []
keywords: []
markets: ["CN"]
horizon_days: 30
depth: standard
research_mode: strategic
must_sources:
  - "regulatory/filing sources when applicable"
  - "company official or IR sources"
avoid_sources:
  - "anonymous reposts"
  - "screenshots without original URLs"
output_subdir: "output/strategic-intel-cn/{YYYY-MM-DD-topic}"
```

## Step 2: Build Keyword Matrix

Create `keyword_matrix.md` before searching.

Expand across:

- Entity: company full name, aliases, English names, tickers, brands, products, executives.
- Event: financing, M&A, partnership, lawsuit, policy, regulation, launch, channel, capacity, pricing.
- Data: revenue, gross margin, shipment, GMV, MAU, market share, CAGR, ASP, order, budget.
- Source: 年报, 半年报, 公告, 招股书, 投资者关系, 业绩会, 白皮书, 行业报告.
- Intent: 对比, 替代, 供应商, 价格, ROI, 采购, 方案, 案例.
- Market/language: Chinese, English, and target-market language when relevant.

Mandatory query families:

```text
{company} 公告 年报 半年报 招股书 业绩 投资者关系
site:cninfo.com.cn {company} 年报
site:sse.com.cn {company} 公告
site:hkexnews.hk {company} annual report
site:sec.gov {company} 10-K
{company} {event keyword} {date range}
{industry} market size CAGR report
{category} supplier comparison price ROI
```

## Step 3: Search Routes

Use search/data tools in this order when available:

1. OpenSEO skills/MCP for keyword research, SERP inspection, domain comparison, and AI brand visibility.
2. DataForSEO MCP for Google/Bing/Yahoo SERP, keyword volume, CPC, Labs, OnPage, and AI Optimization data.
3. General web search for discovery.
4. Direct authority-site search with `site:`.
5. User browser/CDP when automated search or fetch fails.

OpenSEO optional install:

```bash
npx skills add every-app/open-seo --skill '*' --agent codex
```

Do not require OpenSEO or DataForSEO. Treat them as optional accelerators.

## Step 4: Authority Whitelist

Use whitelist terms as keyword modifiers, not as guaranteed truth.

China:

- 巨潮资讯, 上交所, 深交所, 北交所, 港交所披露易
- 国家统计局, 工信部, 商务部, 发改委, 信通院
- 艾瑞咨询, QuestMobile, CNNIC, 头豹, 36氪研究院, 亿欧智库

Global:

- SEC EDGAR, Companies House, World Bank, OECD, IMF, WTO, UN Comtrade
- McKinsey, BCG, Bain, Deloitte, PwC, EY, Gartner, Forrester, IDC, Statista
- Company IR, annual reports, investor presentations, earnings calls

## Step 5: Fetch, Browser, and CDP

Search snippets only discover sources. Facts require full text, filing text, PDF text, or browser-captured content.

Preferred extraction order:

1. `web_fetch`, OpenCLI, direct download.
2. PDF text extraction.
3. Headless browser for JS-rendered public pages.
4. Chrome CDP with a dedicated profile for logged-in or hard-to-access pages.
5. User-provided screenshots/text when automation is blocked.

Do not steal the user's foreground browser. Use headless or background contexts first.

CDP launch pattern:

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.chrome-cdp-research" \
  --no-first-run
```

Extraction methods:

```text
search_tool | web_fetch | direct_download | pdf_text | ocr | headless_browser | cdp_browser | user_provided | search_snippet_only
```

Fetch status:

```text
fetch_success | fetch_partial | fetch_blocked | fetch_render_required | fetch_ocr_required | source_unavailable | source_conflict
```

## Step 6: Write the Brief

Use `templates/brief-cn.md`.

Required sections:

1. 执行摘要
2. 赛道与监管/宏观
3. 竞品对比矩阵
4. 近期变化时间线
5. 机会 / 风险 / 需验证问题
6. 叙事线索（弱证据 T3，可选）
7. 下一步情报任务
8. 附录：Sources

For GEO/B2B, also use `GEO-B2B-RESEARCH-FRAMEWORK.md`.

## Step 7: Local HTML and PDF

`report.html` must include:

- cover page;
- watch profile summary;
- table of contents;
- clear H1/H2/H3 hierarchy;
- comparison tables;
- timeline;
- source appendix;
- data gaps.

Export `report.pdf` from the HTML and verify that the cover, tables, links, and charts are readable.

## Quality Checks

- Watch Profile frozen before searching.
- Keyword matrix exists.
- Sources meet depth target or shortage is documented.
- Every key claim has `[Sxx]`.
- T3 is clearly labeled weak evidence.
- Fetch failures are classified.
- HTML and PDF exist and render locally.
- No credentials, private IDs, browser cookies, or external delivery hooks appear in outputs.
