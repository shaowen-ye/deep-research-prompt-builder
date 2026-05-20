# Template — Scientific Research

Use this template for science, engineering, medicine, ecology, social science, humanities. For each sub-topic in the project, fill in the bracketed sections. The "General sourcing & methodology requirements" block stays identical across all sub-topics of the same project.

## Contents

- The seven-section template
- Section-by-section guidance
- Source-priority cheat sheet
- Worked micro-example

## The seven-section template (fill in for each sub-topic)

```
【角色 / Role】
You are a senior researcher in [primary field], with working familiarity in [adjacent field 1] and [adjacent field 2]. You are comfortable with [specific methods or theoretical frameworks relevant to the project, e.g. food-web modeling, mixed-effects models, stable isotope analysis].

【项目背景 / Project background】
[2–4 sentences. What the deliverable is, who produces it, why this research feeds in. State the central framing of the deliverable — the lens the user wants the DR output to align with.]
[Write this once at project start and reuse verbatim across all sub-topic prompts in the project.]

【通用资料与方法要求 / General sourcing & methodology requirements】
1. Cover four layers — theory / methods / techniques / management & application — and for each layer give a historical → current → emerging-trend arc, including frontiers and open controversies.
2. Provide both the domestic state of the art and the international frontier, with comparative benchmarking; the project needs to "know itself and know the field".
3. Source priority (descending): international peer-reviewed core journals (major citation-indexed journals) > leading domestic core journals in the relevant field > authoritative institutional reports from relevant governmental, intergovernmental, or professional bodies > technical standards and guidelines > policy documents > authoritative news media. Treat self-published material and non-authoritative secondary sources with skepticism.
4. Where direct evidence on [the specific project subject] is sparse, use analogous systems / cases as comparative reference, and explicitly tag those passages as analogy-based inference.
5. Tag the epistemic status of each substantive claim: [confirmed] / [reasonable inference] / [contested or uncertain].
6. Tag year of key sources; prefer the last 10 years while preserving foundational classics. For fast-moving methods or policies, note time-sensitivity.
7. In-text citations use author–year. Provide an APA-format reference list at the end, with DOI or verifiable official URL where possible.
8. Output primarily in [language], with English full-form-plus-abbreviation on first appearance of technical terms.
9. End the report with an "Information gaps and recommended follow-up investigation" section, listing questions you could not adequately resolve from available evidence but that matter for the deliverable.

【本专题研究目标 / Topic research goal】
[One sentence. The scope of THIS prompt only.]

【核心研究问题 / Core research questions】
1. [Question — concrete, in question form, with internal sub-clauses if needed]
2. [Question]
3. [Question]
4. [Question]
5. [Question]
6. [Question]
7. [Optional Question]
8. [Optional Question]

【输出结构与交付要求 / Output structure & deliverables】
- Build "[Specific table 1 name]": [columns]
- Build "[Specific table 2 name]": [columns]
- Body text gives [narrative arc — e.g. historical evolution, comparative critique, technique-by-technique evaluation].
- Apply all items in "General sourcing & methodology requirements" above.

【澄清问题预答 / Clarification pre-answers】
- Geographic scope: [primary region, with international comparison only as benchmark cases]
- Time scope: [years]
- Depth: [methodology survey / actionable recommendations / both]
- [Any other constraint that pre-empts a likely DR clarifying question]
```

## Section-by-section guidance

### Role
Anchor to a specific field plus one or two adjacent fields. The DR agent uses this to calibrate the literature it searches and the depth of methodological discussion. "Researcher familiar with X" is enough — do not invent institutional affiliations.

### Project background
This paragraph is the same across every sub-topic in a project. Spend time on it. Include: what the final deliverable is, who produces it, the lens the user wants applied (e.g. "monitoring–restoration–evaluation closed loop with emphasis on the evaluation step"). DR uses this to decide what to prioritize in each sub-topic's output.

### General sourcing & methodology requirements
The block above is the default for scientific research. Adjust the source list 4 (analogy reference) to name the specific analogous systems for the project (e.g. "comparable regulated river tributaries / European restoration cases" for a river-ecology project).

### Topic research goal
One sentence. Test: if your one sentence has more than two "and"s, you have multiple goals and should split the prompt.

### Core research questions
5–8 questions. Every one starts with How / What / Why / To what extent / In what ways / Under what conditions. Numbered. Specific enough that a search-savvy DR agent can plan a query strategy from each one.

Bad: "Theoretical framework for food-web analysis"
Good: "How has food-web analysis in regulated rivers evolved from purely topological networks toward stable-isotope-informed and ENA-based approaches, and what methodological controversies remain?"

### Output structure & deliverables
Name the tables and what columns they should have. Specify the narrative structure (chronological / comparative / methodological / by case). The more concrete, the better the output.

### Clarification pre-answers
At minimum specify geographic scope, time scope, depth. Add output language if it isn't obvious. Add any constraint that pre-empts a known DR habit (e.g. DR will sometimes "broaden internationally" — if you don't want that, say so).

## Source-priority cheat sheet (paste into the General block as-is for science projects)

```
Source priority (descending):
  international peer-reviewed core journals (WoS/Scopus indexed)
> leading domestic core journals in the field
> authoritative institutional / governmental reports
> technical standards and guidelines
> policy documents
> authoritative news media
```

For specific sub-fields, append journal names the user trusts only when the user supplies them or when they are necessary to disambiguate source quality.

If the user is themselves a domain expert (often the case), ask them to name 3–5 journals they trust and add those.

## A worked micro-example

If the project is a multi-year research planning report for a freshwater ecology research team, and the sub-topic is "ecosystem structure / function / services evaluation as the core analytical layer":

- **Role** anchors to river/reservoir ecosystem ecology, food-web modeling, ENA, EwE, ES valuation.
- **Project background** describes the planning report and the closed-loop monitoring–restoration–evaluation framing.
- **General sourcing** uses the science source priority plus the ecology-specific journal list.
- **Topic research goal** = "Map the theory, models, methods, and frontiers for evaluating river/reservoir ecosystem structure, function, and services, to underpin the core analytical chapter of the planning report."
- **Core research questions** target stable-isotope food webs, EwE in rivers/reservoirs, ENA indices, stability/resilience, ES valuation and trade-offs, integration with monitoring–restoration–evaluation, paradigm evolution.
- **Output structure** specifies a methods-comparison table, an ENA-indicator table, an ES-evaluation-method table, and a recommended technical pathway.
- **Clarification pre-answers** lock geographic scope (rivers primary, reservoirs and riparian zones as extensions), declare this as the core sub-topic so depth can exceed the others, and confirm output language.

See `references/examples.md` for a full worked example.
