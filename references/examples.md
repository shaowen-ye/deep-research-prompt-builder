# Worked examples

Three short worked examples, one per domain. Read whichever matches the project at hand. Each shows the project capture, the decomposition decision, and the structure of one fully written prompt (not the whole prompt set — just enough to see the pattern).

The examples are abbreviated to fit in one reference file. The full prompts the user receives are 600–1000 words each, following the templates exactly.

## Contents

- Example 1 — Scientific research
- Example 2 — Policy research
- Example 3 — Industry research
- Cross-domain takeaways

---

## Example 1 — Scientific research

### Project capture
- **Domain**: scientific research
- **Deliverable**: a multi-year research planning report for a freshwater ecology research team
- **Core topic**: planning for ecological monitoring, restoration, and evaluation work on an anonymized tributary in a regulated river basin
- **Audience & purpose**: the project steering group; the report sets research priorities, staffing, and budget for internal prioritization
- **Geographic scope**: the anonymized study tributary, with comparison to other regulated-river tributaries domestically and internationally
- **Time scope**: recent literature and policy developments, with foundational older work preserved where necessary
- **User's expertise**: the user is an aquatic ecologist with deep familiarity in food-web modeling, fisheries ecology, and stock assessment — so the prompts do not need to define basic terms back to them
- **Existing materials**: a chapter outline the user has drafted
- **Sub-topic count**: 7

### Decomposition
1. Policy / regulatory / institutional context (basin conservation policy, fishing restrictions, habitat restoration requirements)
2. The monitoring–restoration–evaluation closed-loop framework (theoretical core, sets the lens)
3. Morphological / hydrological / habitat structure assessment (technique layer 1)
4. Ecological monitoring of key species, habitat use, community, diversity (technique layer 2)
5. **Ecosystem structure / function / services evaluation** (flagged as core analytical sub-topic, deeper than the others)
6. Mainstem–tributary connectivity, fish migration and dispersal, eco-flow coordination
7. Invasive fish risk assessment, competition, prediction, control

The user confirms this is 1:1 with the report chapters. Good.

### One prompt sketched (Topic 5, the core)

The full prompt is ~900 words, in Chinese. Excerpts in English to illustrate structure:

- **Role**: "Senior researcher in river and reservoir ecosystem ecology, familiar with food-web and ecological network analysis, energy flow and material cycling, ecosystem modeling (Ecopath with Ecosim, ENA, cheddar/NetIndices/enaR), ecosystem service valuation, and river ecology policy."
- **Project background** (same paragraph reused across all 7 prompts): describes the research team, the anonymized tributary, the planning context, and the closed-loop monitoring–restoration–evaluation framing.
- **General sourcing & methodology requirements**: the science template's full block, with the journal list adapted to ecology and the analogy reference naming "other regulated river tributaries, comparable basin restoration cases, and international regulated-river examples".
- **Topic research goal**: "Systematically review the theory, models, methods, and frontiers of river/reservoir ecosystem structure, function, and service evaluation, with focus on food-web and ENA, energy and material flow, and ecosystem service valuation, to support the core analytical chapter of the planning report."
- **Core research questions**: 7 numbered questions covering food-web topology and trophic structure; ecosystem function and metabolism; modeling toolkit (EwE, ENA, cheddar/NetIndices/enaR); stability/resilience under impoundment; ecosystem services valuation and trade-offs; integration with the closed-loop framework; paradigm evolution and methodological controversies.
- **Output structure**: a methods-comparison table, an ENA-indicator table, an ES-evaluation table, and a recommended technical pathway for the anonymized tributary's evaluation work.
- **Clarification pre-answers**: rivers primary with reservoirs and riparian zones as extensions; this topic is the core, depth can exceed others; output in Chinese with English first-occurrence; APA references with DOI.

### What makes this prompt set work
- Sub-topics map 1:1 to chapters, so DR outputs merge cleanly.
- The "core" sub-topic is flagged for greater depth — DR responds to this and returns a deeper survey.
- Source priority and confidence tagging are identical across all 7 prompts, so integration of the resulting reports is mechanical rather than judgment-heavy.
- Analogy reference is explicit (this matters when direct evidence on the specific tributary is sparse).

---

## Example 2 — Policy research

### Project capture
- **Domain**: policy research
- **Deliverable**: an internal decision brief for a regional government weighing the introduction of a digital-governance ordinance
- **Audience & purpose**: regional government decision-makers; the brief informs whether to propose an ordinance and how to design it
- **Geographic scope**: the regional jurisdiction, with comparison to selected international and domestic comparator regimes
- **Time scope**: recent regulatory developments, with priority on currently effective regimes
- **User's expertise**: the user is a senior policy advisor with legal background; prompts can use legal terms of art without defining them
- **Existing materials**: none
- **Sub-topic count**: 6

### Decomposition
1. Historical evolution of the policy area globally and domestically
2. Current regulatory architecture in the home jurisdiction (national framework, sector rules, and local rules where they exist)
3. International comparative regimes selected for relevance to the home jurisdiction
4. Implementation experience and documented effects (enforcement actions, compliance costs, observed effects on innovation and consumer welfare)
5. Stakeholder landscape (industry by sub-sector, civil society, sectoral regulators, courts)
6. Reform options, trade-offs, and design recommendations for the regional ordinance

### One prompt sketched (Topic 3)

- **Role**: "Senior policy analyst with expertise in digital-governance law, comparative regulatory analysis, and technology governance. Comfortable reading primary legal texts across relevant jurisdictions."
- **Project background** (reused across all 6 prompts): describes the regional decision-brief context.
- **General sourcing & methodology requirements**: the policy template's full block, plus a requirement to use primary legal or regulatory sources from each comparator jurisdiction.
- **Topic research goal**: "Map the major domestic and international digital-governance regimes, identify common architectural patterns and key divergences, and assess what is transferable to the regional context."
- **Core research questions**: 7 questions covering regulatory architecture and amendments; sub-national or regional variation where relevant; selected comparator regimes; enforcement patterns and observed effects; cross-border governance mechanisms; stakeholder positions across jurisdictions; transferability matrix for the regional context.
- **Output structure**: regime inventory table; comparative architecture table by jurisdiction × dimension (scope, lawful bases, individual rights, enforcement, cross-border, penalties); transferability assessment matrix.
- **Clarification pre-answers**: named comparators specified; time scope focuses on currently effective regimes and recent changes; depth = comparative mapping + transferability assessment (not full reform proposal — that's Topic 6); audience = internal decision-makers, so technical depth is fine; output in Chinese with original-language statute names preserved.

### What makes this prompt set work
- Source priority correctly inverts from the scientific default — primary law beats journal articles.
- Stakeholder analysis is built into the framework (Topic 5 stands alone) and surfaced in individual topics.
- Citation rules specify document number + issuing body + status for laws, separately from author–year for secondary sources.
- The "internal decision brief" framing tells DR that political feasibility matters, not just technical optimality.

---

## Example 3 — Industry research

### Project capture
- **Domain**: industry / market research
- **Deliverable**: an investment memo for a long-only fund considering a 3-year position in the EV battery sector
- **Audience & purpose**: the fund's investment committee
- **Geographic scope**: selected production and demand regions relevant to the sector
- **Time scope**: recent operating history plus a forward-looking investment horizon
- **User's expertise**: the user is a portfolio manager familiar with financial statements and sell-side research but not specifically with battery chemistry; prompts can use financial terms freely but should briefly translate chemistry terms (LFP, NMC, NCA, solid-state) on first use
- **Existing materials**: a one-pager thesis the user wrote
- **Sub-topic count**: 6

### Decomposition
1. Market sizing and growth (global and by region, by chemistry)
2. Value chain and margin distribution (upstream materials → cell → pack → EV OEM)
3. **Competitive landscape and market share** (named as core)
4. Top-player deep-dive selected by shipment, revenue, or strategic relevance
5. Technology trajectory (LFP vs NMC mix shift, solid-state timing, sodium-ion)
6. Bull and bear cases, risks, key indicators to monitor

### One prompt sketched (Topic 3)

- **Role**: "Senior industry analyst in EV batteries, with adjacent knowledge of EV OEMs, power electronics, and battery raw materials. Fluent in reading public company filings, exchange disclosures, earnings materials, sell-side research, consultancy reports, and sector datasets across relevant jurisdictions. You triangulate rather than relying on any one source."
- **Project background** (reused): 3-year horizon, investment-committee audience, three target regions.
- **General sourcing & methodology requirements**: the industry template's full block, with primary filing sources for each jurisdiction and sector-data providers supplied by the user or required by the target market.
- **Topic research goal**: "Map the current competitive landscape in EV batteries by region and chemistry, quantify recent market-share shifts for the top players, and identify the structural shifts in positioning that matter for the investment horizon."
- **Core research questions**: 7 questions covering top-player share trajectory by region and chemistry; capacity additions, utilization, and announced buildout; cost-curve positioning at the cell level (USD/kWh); technology roadmap differentiation; customer concentration risk per player; recent strategic moves (M&A, JVs, geographic expansion); bull and bear views from major analyst houses.
- **Output structure**: competitor matrix (company, ticker, latest annual revenue, EBITDA margin, GWh shipped, share by region, key customers, strategic posture); chemistry-mix table by player; capacity-buildout table for the investment horizon; financial summary for the top 5.
- **Clarification pre-answers**: currency = USD, capacity in GWh, cost in USD/kWh, recency = LTM where data exists otherwise most recent FY, audience = investment committee.

### What makes this prompt set work
- Every numerical question specifies the metric, currency, unit, and time range — DR returns numbers, not adjectives.
- Filing sources are named by jurisdiction; DR uses primary sources rather than news summaries of filings.
- Recency tagging is aggressive — the prompt insists on LTM where available.
- The "core" sub-topic flag (Topic 3) is reused — same pattern as the science example.
- Bull / bear framing is surfaced explicitly (Topic 6), and embedded in core questions of other topics.

---

## Cross-domain takeaways

Three things show up in every domain:

1. **One core sub-topic gets flagged for deeper coverage** — this is consistent across domains and DR responds to the flag.
2. **The "General sourcing & methodology" block stays identical across all sub-topics within a project**, so outputs merge cleanly.
3. **Clarification pre-answers lock at minimum geographic scope, time scope, depth, and language/audience.** Every working example specifies all four.

If a project you're working on doesn't fit cleanly into one of these three patterns, pick the closest and adapt. The cross-domain skeleton (seven sections, decomposition into 5–10 sub-topics, one identical sourcing block) holds even for hybrid domains like "biotech industry policy" or "climate finance regulation."
