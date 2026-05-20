# Template — Industry / Market Research

Use this template for market sizing, competitive analysis, company deep-dives, sector outlooks, investment theses, due diligence, and corporate strategy work. The "General sourcing & methodology requirements" block stays identical across all sub-topics of the same project.

## Contents

- What makes industry research different
- The seven-section template
- Section-by-section guidance
- Source-priority cheat sheet
- Handling commercial interests and source bias
- Worked micro-example

## What makes industry research different

Five differences drive template choices:

1. **Primary sources are filings, not journals.** Annual reports (10-K, 20-F, 年报), regulatory filings, exchange disclosures, and earnings transcripts beat anything else for company facts.
2. **Recency is more aggressive.** A market study relying on stale data can be misleading. Default to the latest available period, with last-twelve-months priority where data exists.
3. **Quantitative output is expected.** Market size, growth rate, margins, multiples, market share — DR should return numbers, not adjectives. Specify currency and units.
4. **Conflicting analyst views are normal and informative.** Bull vs bear cases are part of the deliverable, not a problem to resolve.
5. **Sell-side and consultancy sources are legitimate primary references, with caveats.** They produce data unavailable elsewhere, but they have commercial interests; DR must label and triangulate.

## The seven-section template (fill in for each sub-topic)

```
【角色 / Role】
You are a senior industry analyst with deep expertise in [sector], working knowledge of [adjacent sectors and value-chain stages], and fluency in reading financial filings, sell-side equity research, and consultancy reports. You triangulate across sources rather than relying on any single one.

【项目背景 / Project background】
[2–4 sentences. What the deliverable is — an investment memo, a competitive analysis, a market entry study, a strategic options paper, a due diligence report. Who commissions it. The decision it supports. Time horizon of the decision.]
[Write this once at project start and reuse verbatim.]

【通用资料与方法要求 / General sourcing & methodology requirements】
1. Cover four layers — market structure / competitive dynamics / financial performance / forward outlook — and for each layer give a recent-history → current-state → outlook arc, including key uncertainties and unresolved debates.
2. Provide both the geographic primary market and relevant international benchmarks.
3. Source priority (descending): company filings (annual reports, periodic reports, prospectuses, IPO documents) and regulator filings > exchange disclosures, earnings transcripts, investor day materials > official statistics and industry-association data > major sell-side / equity research and top-tier consultancy reports > trade press and specialized financial media > peer-reviewed business journals > general news media. Treat company press releases as primary on facts they assert but secondary on interpretation.
4. For every numerical claim (market size, share, growth, margin, etc.), give the source, year, currency, and unit. If multiple credible sources disagree, present the range and note the highest- and lowest-credibility endpoints.
5. Tag the epistemic status of each substantive claim: [confirmed in filing or audited data] / [analyst estimate, source named] / [contested or speculative].
6. Aggressive recency tagging: every cited data point gets a year. Default freshness is the last 1–3 years, with last-twelve-months priority for prices, market share, and operating data. Flag explicitly when only older data exists.
7. Where sell-side or consultancy reports are cited, name the firm, report title, date, and where possible distinguish their thesis from the underlying data.
8. Surface bull and bear cases when they exist. Name analyst houses or investor camps on each side without endorsing.
9. In-text citations use issuer + fiscal-year for filings (e.g. "Company X, latest annual report"), analyst-house + date for research notes, author + outlet + date for press. Provide a full reference list at the end with verifiable URLs (filing page, exchange page, analyst-distribution page where public, or news URL).
10. Output primarily in [language]. Preserve company names and ticker symbols in original form; on first appearance include ticker and listing exchange.
11. End the report with an "Information gaps and uncertainties" section, listing both unavailable data (often private-company financials) and disputed projections.

【本专题研究目标 / Topic research goal】
[One sentence. The scope of THIS prompt only.]

【核心研究问题 / Core research questions】
1. [Question — concrete, in question form, ideally tied to a number you want quantified]
2. [Question]
3. [Question]
4. [Question]
5. [Question]
6. [Question]
7. [Optional Question]
8. [Optional Question]

【输出结构与交付要求 / Output structure & deliverables】
- Build "[Market sizing table]": segment / size (currency + year) / CAGR / source / notes.
- Build "[Competitor matrix]": company (ticker) / segment focus / revenue (FY) / margin / share / strategic posture / notable strengths/weaknesses.
- Build "[Key sources table]": source / type (filing / research / press / data provider) / date / what it provides.
- Body text gives [structure — e.g. market overview → competitive landscape → company deep-dives → outlook].
- Apply all items in "General sourcing & methodology requirements" above.

【澄清问题预答 / Clarification pre-answers】
- Geographic scope: [primary market, named comparators, currency]
- Time scope: [recent history range; explicit recency cutoff]
- Depth: [overview / specific company deep-dive / full investment thesis]
- Currency and units: [USD millions / CNY billions / etc.]
- Audience: [investment committee / executive team / external client]
- [Any other constraint]
```

## Section-by-section guidance

### Role
Anchor to the specific sector plus financial-statement fluency. Adjacent-sector knowledge matters — a semiconductor analyst needs to read end-market signals from PC, smartphone, automotive, and AI infrastructure. State what triangulation looks like: "you read filings, sell-side, and trade press against each other rather than relying on one source."

### Project background
Specify the decision and time horizon. "Investment memo for a long-only fund considering a 3-year position" produces different output from "competitive analysis for a 12-month go-to-market decision" produces different output from "strategic options paper for the next budget cycle."

### General sourcing & methodology requirements
Critical adjustments to make per project:

- Name relevant exchanges, regulator portals, industry associations, and data providers only when the user supplies them or when they are necessary to disambiguate primary sources.
- For private-company–heavy sectors (early-stage tech, family-owned industrials, etc.), add: "Where company financials are not public, use the latest funding-round disclosures, regulatory filings if available, industry association data, and clearly labeled analyst estimates."
- For commodity-driven sectors, specify the relevant official or widely used price reference series without inventing one if the user has not supplied it.

### Core research questions
Industry questions cluster around six patterns:

1. **Sizing** — "How large is segment X (USD, year), what is the historical and forecast CAGR, and what are the major points of dispute among forecasters?"
2. **Structure** — "What is the value chain, who captures margin at each stage, and how is that changing?"
3. **Competitive** — "Who are the top N players by revenue / share / [other relevant metric] in segment X, and how have positions shifted over the past 3 years?"
4. **Company** — "What does Company Y's most recent annual report and recent quarterly results reveal about its strategy, performance, and risks?"
5. **Driver** — "What demand, technology, regulatory, or supply drivers are most likely to reshape the sector over the next 1–3 years?"
6. **Outlook** — "What is the range of analyst forecasts on [metric], and what are the key bull and bear cases?"

Every numerical question should specify the metric, currency, unit, and time period in the question itself.

### Output structure & deliverables
Tables are the deliverable, not optional decoration. A market sizing table, a competitor matrix, and a source table are the workhorses. For company deep-dives add a financial summary table (revenue / margin / FCF / leverage by FY).

### Clarification pre-answers
Always include currency and units — DR will otherwise mix USD, CNY, and EUR in the same table. Specify the audience because investment-committee output differs sharply from executive-team output.

## Source-priority cheat sheet (paste into the General block as-is)

```
Source priority (descending):
  company filings and regulator filings
> exchange disclosures, earnings transcripts, investor day materials
> official statistics and industry-association data
> major sell-side / equity research and top-tier consultancy reports
> trade press and specialized financial media
> peer-reviewed business journals
> general news media
[company press releases: primary on asserted facts, secondary on interpretation]
[advocacy and partisan sources: only with labeling]
```

## Handling commercial interests and source bias

Industry analysts and consultancies produce indispensable data but have commercial interests:

- Sell-side equity research has investment banking relationships with the companies it covers; flag the relationship where disclosed.
- Consultancy reports are often commissioned by or aimed at potential clients in the sector.
- Industry associations advocate for member interests.

These do not invalidate the sources — they require labeling. The DR output should name the firm and date of each cited report, and where two credible sources disagree on a metric, present both numbers and note the divergence.

## A worked micro-example

If the project is an investment memo on the EV battery sector for a long-only fund, and the sub-topic is "competitive landscape and market share":

- **Role** anchors to EV batteries, adjacent power electronics and EV OEMs, sell-side / consultancy fluency.
- **Project background** specifies the investment horizon, investment-committee audience, and target jurisdictions.
- **General sourcing** uses the industry template's source list, plus primary filing sources and sector-data providers supplied by the user or required by the target jurisdictions.
- **Topic research goal** = "Map the current competitive landscape in EV batteries by region and chemistry, quantify recent market-share shifts for the top players, and identify structural shifts in positioning."
- **Core research questions** target: market-share trajectory of top 8 by region/chemistry, capacity additions and utilization, cost-curve positioning, technology roadmap differentiation, customer concentration risk, bull/bear views from major analyst houses.
- **Output structure** specifies a competitor matrix, a chemistry-mix table, a capacity-buildout table, a financial summary for the top 5.
- **Clarification pre-answers** lock currency (USD), units (GWh for capacity, USD/kWh for cost), audience, and recency cutoff.
