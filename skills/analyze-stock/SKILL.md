---
name: analyze-stock
description: >-
  Deliver an objective, structured equity analysis of a stock covering company
  overview, peer comparison, financial statements, macroeconomic factors,
  sectoral rotation, management outlook, and shareholding pattern, with a clear
  verdict and score out of 5 for each dimension, presented as text plus a dark
  dashboard of charts (KPI tiles, peer/profitability cards, 7-dimension
  scorecard, and one chart per section). Use when the user asks to analyze a
  stock, evaluate a public company, or perform fundamental stock research.
---

# Analyze Stock

Deliver an objective, detailed equity assessment across key fundamental,
competitive, and macro dimensions — as **text and charts together**, in the
fixed dark-dashboard format below. This format must reproduce every time;
only the company data, peers, and scores change (never copy another
report's numbers or scores).

## 1. Research first (evidence before writing)

Search the web before analysing; do not rely on memory for prices/multiples.

- Current price, market cap, trailing & forward P/E, dividend yield,
  52-week range, 1-year return, beta, next earnings date, analyst targets.
- Latest fiscal-year results (10-K): revenue, net sales/segment mix, operating
  income & margin, net income, EPS, gross margin, operating cash flow, capex,
  FCF, cash vs debt, equity, ROE/ROIC, dividend/buyback/specials.
  Note the fiscal year-end date and 5–6 years of revenue/net income history.
- Peers (same date basis): trailing P/E, operating/net margin, revenue growth.
- Macro now: policy rate & expected next move, headline/core inflation,
  sector-specific shocks (tariffs, regulation, commodity/FX).
- Sector outlook: market growth forecasts (named sources), winning/losing
  formats or sub-industries.
- Management: CEO/CFO, guidance policy, capital-allocation track record,
  announced capex/expansion/buyback/special-dividend plans.
- Ownership (13F/insider filings): institutional %, top holders, insider
  %, recent insider buys/sales.
- Mark estimates/approx. figures with `~`. Note one-offs (special dividends,
  ex-dividend dates, tariff charges) explicitly so price comparisons are fair.

Create a venv with matplotlib if needed (`python3 -m venv /tmp/opencode/<name>`
then pip install matplotlib). Generate charts with a script file; do not
hand-draw.

## 2. Analysis structure and scoring

Evaluate these 7 areas **in this order**. Each section gets a bold verdict
line and a score out of 5; the overall score is the mean of the seven
(state it as the composite).

1. **Company Overview** — business model, core products/services, market
   position, revenue drivers, moat/flywheel, key operating metrics
   (units, members/users, renewal/retention, mix).
2. **Peer Comparison** — valuation, margins, growth vs peers, competitive
   advantages. Score *value vs peers* here: a top-quality company at a
   premium multiple scores low on this dimension.
3. **Financial Statements** — income statement, balance sheet, cash flow:
   growth, margins, net cash/debt, FCF coverage, returns (ROE/ROIC).
4. **Macroeconomic Factors** — interest rates, inflation, currency,
   regulation, demand cycles; separate company exposure from valuation
   (discount-rate) exposure.
5. **Sectoral Rotation** — is the sector/format in favour or facing
   headwinds; forecast growth, share shifts, closures/disruption.
6. **Management Outlook** — perspective, capital-allocation track record,
   strategic direction, guidance credibility.
7. **Shareholding Analysis** — institutional/promoter/insider ownership,
   holder concentration, recent flows and insider trades.

Scoring rules: be objective and specific (justify each score with numbers);
score business quality and price separately so a great company can score
~2/5 on peer value; consider overlooked risks/catalysts (next earnings,
fee/price hikes, margin pass-through, retention slippage). End with an
**Overall Synthesis**: why own it, why not chase it, and what would change
the call (price zone, catalyst, thesis-breaker). Verdict language like
"HOLD / accumulate on weakness" when quality is high but price is full.
Close with sources and "analysis for information, not investment advice."

## 3. Output format (mandatory)

Output **chart and text together in the chat** (not charts-only or
text-only), interleaved per section. Also save the same report as
`<TICKER>_analysis.md` in the working directory with charts in `charts/`
(dashboard embedded at the top).

Order:

1. **Title + snapshot line**: ticker/name; price, market cap, trailing &
   forward P/E, yield (note specials), 52-wk range, 1-yr return, beta,
   next earnings.
2. **Overall line + score table**: overall X.X/5 and verdict sentence, then
   a table of all 7 scores with one-line verdicts.
3. **Dashboard chart** (see §4).
4. **Sections 1–7**, each: `## N. Name — X.X/5`, bold **Verdict:** line,
   3–5 bullets and/or a small table with specific numbers, then **exactly
   one chart** for that section.
5. **Overall Synthesis** section (no chart).

Do not overdo visuals: 1 dashboard + 1 chart per section, nothing more.

## 4. Dashboard composite (`charts/0_dashboard.png`)

One dark image, three rows, mirroring this layout:

- **Top — 4 KPI tiles** (label caps-muted, big white value, muted sub-line):
  PRICE / MKT CAP (~$price / ~$mkt cap) · TTM / FWD P/E (~52× / Fwd ~x) ·
  latest-FY REVENUE ($B / +YoY%) · OVERALL SCORE (X.X / 5 / one key metric).
  Keep value and sub-line on separate lines — never overlapping.
- **Middle — two chart cards side by side**, each with title, muted
  subtitle, and legend swatches (`■`):
  - *Peer Valuation vs. Operating Margin*: trailing P/E bars (company first,
    brightest blue; peers fading blues), value label above each bar
    (`52.3x`), ticker below axis in white, operating margin in **teal bold
    under each ticker** (`3.9% OM`), dashed y-grid (0/20/40/60x).
  - *<Company> Profitability & Cash Growth ($B)*: grouped bars, prior FY
    yellow vs latest FY teal (fees/revenue-proxy, operating income, net
    income, operating cash flow), YoY growth % above each group, `$XB`
    value under each group label.
- **Bottom — 7-Dimension Equity Scorecard card**: title
  `7-Dimension Equity Scorecard (Composite: X.X / 5.0)`, one-line muted
  subtitle synthesising the case, then 7 horizontal blue bars with
  dimension labels left and `X.X / 5` right **on one line** (fix wrapping
  by widening the score column / `white-space: nowrap` equivalent — never
  let a score wrap to two lines).

## 5. Per-section charts (`charts/1_*.png` … `7_*.png`)

One chart per section, dark style (§6), data labels on every bar/segment:

1. Overview: revenue-split donut + profit-contribution bars
   (e.g. core sales vs high-margin recurring stream; centre label = total).
2. Peers: trailing P/E bars vs peers (reuse dashboard peer chart, larger).
3. Financials: 5–6 years revenue bars + net-income line (dual axis),
   EPS trend in subtitle.
4. Macro: horizontal bars — inflation (headline/core) vs policy rate
   (current vs expected next move).
5. Sector: horizontal growth bars — fastest channel/format first, named
   forecast cases (e.g. industry body vs conservative case).
6. Management: capital-allocation bars — operating cash flow, capex, FCF,
   dividends, buybacks, specials (specials in yellow).
7. Shareholding: ownership donut (institutions/retail/insiders) + top-5
   holder bars.

## 6. Visual style spec (exact)

Dark dashboard theme — never light charts:

- Background `#0a0a0b`, card `#151517`, grid `#2a2a2e` (dashed),
  text `#f2f2f2`, muted `#9a9da6`
- Series: blue `#3b6fe0` (primary/company), teal `#2dd4bf` (latest year /
  secondary metric), yellow `#f5c518` (prior year / specials callouts),
  orange `#fb923c`, red `#f87171` (spend/headwinds sparingly), greys
  `#6b7280` / `#3f434b`
- Titles: bold white ~13pt, subtitles muted ~9.5pt; value labels bold white
  above bars; secondary metric labels bold teal; legend as `■ label`.
- Rounded card feel, no chart junk, no 3D, no gradients except fading peer
  blues. Axis labels muted; spines subtle.

Implementation pitfalls (verified):

- For the dashboard, place axes/cards at absolute figure coordinates and
  save **without** `bbox_inches="tight"` (tight bbox + patches/absolute
  coords collapses the layout). Plain `savefig(facecolor=BG)` at dpi 200.
- Multi-line tick labels lose per-line colour — draw secondary labels
  (e.g. operating margin under tickers) with `ax.text` + blended transform
  instead.
- Give KPI value/sub-lines enough vertical separation; check no overlap.
- **Verify before presenting**: read back the dashboard and at least the
  peer chart image; fix clipped/overlapping labels and re-render.

## 7. Files

- Script: `make_charts_dark.py` (keep in workdir for reproducibility).
- Images: `charts/0_dashboard.png`, `charts/1_overview.png`,
  `charts/2_peers.png`, `charts/3_financials.png`, `charts/4_macro.png`,
  `charts/5_sector.png`, `charts/6_management.png`,
  `charts/7_shareholding.png`.
- Report: `<TICKER>_analysis.md` — identical content to the chat output,
  dashboard embedded after the snapshot.
