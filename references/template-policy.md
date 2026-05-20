# Template — Policy Research

Use this template for legislative analysis, regulatory proposals, governance studies, comparative policy work, public-sector strategy, and international relations / development policy. The "General sourcing & methodology requirements" block stays identical across all sub-topics of the same project.

## Contents

- What makes policy research different
- The seven-section template
- Section-by-section guidance
- Source-priority cheat sheet
- Handling political sensitivity
- Worked micro-example

## What makes policy research different from scientific research

Three differences drive the template choices below:

1. **Source hierarchy inverts.** Primary sources are laws, regulations, ministry documents, official statistics, and parliamentary records — not peer-reviewed journals. Journals matter but rank below government and think-tank output.
2. **Value-laden disagreements are normal.** Policy involves distributive choices. The DR output must surface stakeholder positions and trade-offs, not just present a neutral consensus.
3. **Recency matters more.** A policy paper that is five years old may describe a regime that no longer exists. The recency tagging instruction must be more aggressive.

## The seven-section template (fill in for each sub-topic)

```
【角色 / Role】
You are a senior policy analyst with deep familiarity in [policy domain, e.g. healthcare regulation, financial supervision, environmental law], comparative governance, and stakeholder analysis. You are comfortable reading primary legal and regulatory texts in [jurisdictions].

【项目背景 / Project background】
[2–4 sentences. What the deliverable is — a regulatory proposal, a legislative analysis, an internal decision brief, a comparative governance study. Who commissions it and who will read it. The decision the deliverable will inform.]
[Write this once at project start and reuse verbatim.]

【通用资料与方法要求 / General sourcing & methodology requirements】
1. Cover four layers — institutional design / implementation mechanisms / outcomes & evidence / political and stakeholder dynamics — and for each give a historical → current → emerging-trend arc, including unresolved controversies.
2. Provide both the domestic regulatory landscape and international comparative cases, with explicit benchmarking.
3. Source priority (descending): national laws, regulations, statutes, official gazettes, judicial decisions > ministry / agency documents, official notices, white papers, government-commissioned reviews > official statistics from national statistical offices and the relevant regulator > authoritative think tanks relevant to the topic > peer-reviewed policy journals > authoritative quality news media. Treat advocacy organizations, partisan outlets, and self-published commentary with skepticism and label them as such when used.
4. Quote document numbers and issuing dates exactly for laws and regulations. When citing a policy, give: full title, issuing body, document number where applicable, promulgation date, effective date, current status (in force / amended / superseded / pending).
5. Tag the epistemic status of each substantive claim: [confirmed in primary source] / [reasonable inference] / [contested or politically disputed]. Distinguish factual disputes from value disputes.
6. Tag year and currency of every cited policy. Flag explicitly whenever a cited document has been amended or superseded; the deliverable must reflect the current regime.
7. Surface stakeholder positions explicitly when they diverge — name the position, the constituency holding it, and the underlying interest, without endorsing any side.
8. In-text citations use document title + issuing body + year for primary sources, author–year for secondary. Provide a full reference list at the end with verifiable URLs to the official gazettes or issuing body pages where possible.
9. Output primarily in [language]. Preserve official translations of statute names; do not paraphrase legal terms of art.
10. End the report with an "Information gaps and uncertainties" section, listing both factual gaps and unresolved political questions.

【本专题研究目标 / Topic research goal】
[One sentence. The scope of THIS prompt only.]

【核心研究问题 / Core research questions】
1. [Question — concrete, in question form]
2. [Question]
3. [Question]
4. [Question]
5. [Question]
6. [Question]
7. [Optional Question]
8. [Optional Question]

【输出结构与交付要求 / Output structure & deliverables】
- Build "[Policy / regulation inventory table]": title / level / issuing body / year / document number / status / link / relevance.
- Build "[Comparative cases table]": jurisdiction / regime / instruments used / observed outcomes / transferability.
- Build "[Stakeholder map]": stakeholder / position / interest / leverage.
- Body text gives [a narrative — e.g. historical evolution, comparative critique, gap analysis, reform options].
- Apply all items in "General sourcing & methodology requirements" above.

【澄清问题预答 / Clarification pre-answers】
- Geographic scope: [primary jurisdiction, plus named comparators]
- Time scope: [years; flag if the regime changed mid-period]
- Depth: [policy mapping / comparative analysis / reform proposals / all three]
- Audience: [internal decision-maker / external stakeholders / academic / general public — informs framing]
- [Any other constraint that pre-empts a likely DR clarifying question]
```

## Section-by-section guidance

### Role
Anchor to the specific policy domain plus comparative governance / stakeholder analysis. If the deliverable is for a particular jurisdiction, name it. "Senior policy analyst familiar with [jurisdiction]'s [domain] regulation, comparative regimes in [comparators], and stakeholder analysis" works well.

### Project background
This is what determines whether DR returns a neutral academic survey or a decision-focused brief. Be specific: "This research feeds an internal decision memo for [decision-maker] who is weighing [option A] versus [option B]" produces sharper output than "This is for a policy report."

If the deliverable is meant to be neutral (e.g. for legislative testimony or academic publication), say so explicitly.

### General sourcing & methodology requirements
The block above is the default for policy research. Critical adjustments to make per project:

- Replace generic source categories with authoritative topic-specific institutions only when the user provides them or when they are necessary to disambiguate sources.
- For jurisdictions where official gazettes are non-trivial to access, ask DR to use the official gazette, legislative database, regulator site, or court database for that jurisdiction without naming a specific portal unless the user has supplied it.
- If the project requires legal interpretation rather than policy analysis, add: "Distinguish black-letter law from agency guidance from interpretive case law."

### Core research questions
Policy questions tend to fall into five patterns. Make sure every prompt has at least three of these:

1. **Mapping** — "What instruments, rules, or institutions currently govern X?"
2. **Evolution** — "How did the current regime emerge, and what does that history reveal about implementation patterns?"
3. **Effects** — "What evidence exists on the policy's effects, and where is the evidence contested?"
4. **Comparison** — "How do [comparator jurisdictions] approach the same problem, and what is transferable?"
5. **Stakeholder** — "Who supports / opposes the current regime or proposed reforms, on what grounds, with what leverage?"
6. **Reform** — "What reform options exist, what are their trade-offs, and which are politically feasible?"

### Output structure & deliverables
Tables matter even more here than in science DR. A policy inventory table, a comparative cases table, and a stakeholder map are the three workhorses; specify them by name.

### Clarification pre-answers
Always include audience for policy work — it shifts framing significantly. "Internal decision memo" reads differently from "public-facing white paper" reads differently from "academic article."

## Source-priority cheat sheet (paste into the General block as-is)

```
Source priority (descending):
  laws, regulations, statutes, judicial decisions
> ministry / agency official documents, white papers
> official statistics from national statistical offices and the relevant regulator
> reputable think tanks relevant to the topic
> peer-reviewed policy journals
> authoritative quality news media
[advocacy organizations and partisan outlets: usable but always labeled]
```

## Handling political sensitivity

Many policy topics are politically charged. The right stance:

- Surface disagreements explicitly. Name positions, constituencies, interests.
- Do not assign which side is "correct" on value-laden questions. Flag empirical claims separately from normative claims.
- When citing partisan or advocacy sources, identify their leaning ("a center-right think tank closely linked to X").
- Use neutral language for contested terminology. If the project itself takes a normative position, that's the user's call to make in the deliverable, not DR's call to make in its survey.

State this expectation in the role or background section if the topic is particularly contested.

## A worked micro-example

If the project is a policy review on digital-governance regulation for a regional government, and the sub-topic is "international comparative landscape":

- **Role** anchors to digital-governance law, comparative regulatory analysis, and technology governance.
- **Project background** specifies the deliverable as a comparative policy review for an internal decision-maker considering a regional ordinance.
- **General sourcing** uses the policy template's source list and requires primary legal or regulatory sources from each comparator jurisdiction.
- **Topic research goal** = "Map major domestic and international regulatory regimes, identify common architectures and divergences, and assess transferability to the regional context."
- **Core research questions** target regime mapping, recent regulatory evolution, enforcement patterns, comparative effectiveness evidence, stakeholder positions (industry / civil society / regulators), and reform debates.
- **Output structure** specifies a regime inventory table, a comparative architecture table, and a transferability assessment.
- **Clarification pre-answers** lock geographic scope (named comparators), time scope (current regime and recent developments), depth, and audience.
