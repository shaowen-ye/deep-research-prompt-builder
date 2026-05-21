# Methodology — how to build a Deep Research prompt set that actually works

This file is the playbook. Read it before generating prompts on a new project. It is intentionally short — every section here exists because skipping it produces noticeably worse prompts.

## Contents

- 0. Mode selection and assumptions
- 1. Why prompts must be self-contained
- 2. The seven-section anatomy
- 3. Decomposition patterns
- 4. Writing good clarification pre-answers
- 5. The sourcing and methodology block
- 6. Common pitfalls
- 7. Domain differences and hybrid projects
- 8. Length, density, and output file handling
- 9. Optional visual appendix mode

## 0. Mode selection and assumptions

Use the smallest workflow that solves the user's request:

- **Single-prompt mode**: one focused DR run. Use this for narrow topics, quick literature scans, or when the user explicitly asks for one prompt.
- **Prompt-set mode**: several DR runs that later merge into a deliverable. Use this for reports, theses, market studies, policy proposals, strategy documents, and broad research questions.
- **Fast mode**: proceed with reasonable assumptions when the user wants a draft or has already provided enough context. Mark inferred facts in the output file.
- **Rigorous mode**: ask for confirmation before generation when decomposition, source priority, geography, or time scope could materially change the output.
- **Visual appendix mode**: optional add-on when the user explicitly wants figure briefs or image prompts alongside the DR prompt set.

Assumptions are acceptable for low-impact choices such as exact project title, output slug, or default sub-topic count. Ask instead of assuming when the missing detail changes source hierarchy, legal jurisdiction, fiscal period, disease/species/population, investment horizon, or decision audience.

## 1. Why prompts must be self-contained

Three real failure modes when prompts depend on a separate "background module":

- The user only wants to run one topic and forgets to paste the background.
- The user forwards a prompt to a colleague who never sees the background.
- The user switches between ChatGPT and Gemini and the two modules get out of sync.

Cost of self-containment: each prompt grows by 200–400 words of repeated boilerplate. Pay it. Always.

## 2. The seven-section anatomy, and why each section is non-negotiable

1. **Role** — DR agents perform better with a role anchor. "Senior researcher in <field>, familiar with <adjacent areas>" is enough; do not invent fake credentials.

2. **Project background** — DR uses this to judge tone, depth, and what to include. A regulatory proposal needs different sources than an investment memo on the same topic.

3. **General sourcing & methodology requirements** — the operational rules: source priority, citation format, recency, confidence tagging, language handling, the required "information gaps" section. Standardizing this block across topics within a project is what makes the outputs mergeable.

4. **Topic research goal** — one sentence. If you can't write it in one sentence the topic is too broad.

5. **Core research questions** — 5–8 numbered **questions**. Topic headings ("Policy background") return generic surveys. Questions ("How has the implementation of Policy X varied across provinces during the target period?") return investigations.

6. **Output structure & deliverables** — name the tables, sections, fields. DR is much better at filling a structure you specify than at choosing one.

7. **Clarification pre-answers** — DR will almost always ask 1–3 clarifying questions before running. Pre-answering them in the prompt itself lets DR start immediately and prevents it from making scope-narrowing assumptions that quietly hurt the output.

## 3. Decomposition patterns

The decomposition is the highest-leverage decision in this whole workflow. A good split produces five sharp reports; a bad split produces ten overlapping mush.

For single-prompt mode, do a quick internal decomposition test anyway: if the topic naturally breaks into 5+ independent evidence streams, it is too broad for one DR run. Either split it or clearly label the single prompt as a broad scoping run.

Default skeletons by deliverable type:

**Research planning report / strategic study:**
1. Policy / institutional / regulatory context (almost always belongs first)
2. Theoretical or methodological framework (sets the lens for everything else)
3. State of the art on technique/method 1
4. State of the art on technique/method 2
5. **Core analytical topic** (often deserves extra depth — flag this to the user)
6. Cross-cutting issues (synergies, conflicts)
7. Risks, controversies, emerging trends

**Policy analysis / regulatory proposal:**
1. Historical evolution of the policy area
2. Current legal/regulatory architecture (domestic)
3. International comparison and benchmarks
4. Implementation experience and documented effects
5. Stakeholder landscape (positions, leverage, conflicts)
6. Gap analysis and reform proposals

**Industry / market study:**
1. Market sizing, growth, segmentation
2. Value chain and competitive landscape
3. Key players (financials, strategy)
4. Technology / product trends
5. Regulatory and policy headwinds/tailwinds
6. Risks and investment thesis (if applicable)

These are starting points. Adjust based on what the user already has — if they already wrote chapter 1 of their report, skip the corresponding DR topic.

Rules of thumb:

- Map sub-topics 1:1 to chapters/sections of the deliverable when possible. It makes integration trivial.
- A single "core" topic (the heart of the deliverable) usually deserves its own prompt with more depth. Tell the user this.
- Avoid sub-topics that overlap by more than 20% — DR will return mostly duplicate sources.
- If a sub-topic would need 15+ DR queries to cover well, split it into A and B; this also makes individual runs return deeper material rather than a thin sweep.

## 4. Writing good clarification pre-answers

DR's default clarifying questions almost always fall into five buckets. Pre-answer the relevant ones at the end of every prompt:

- **Geographic scope** — global / region / country / sub-national, with primary focus
- **Time scope** — historical depth, recency cutoff, "if quarterly data exists, use latest"
- **Depth** — overview / deep dive / actionable recommendation
- **Output language** — Chinese / English / bilingual
- **Audience** — informs how much background DR repeats

You don't need all five every time. Include the ones DR would otherwise ask, plus any that constrain scope in ways the user cares about.

Bad pre-answer (vague): "Scope: relevant areas, recent timeframe."
Good pre-answer (specific): "Geographic scope: the primary jurisdiction with international benchmarking against named comparator jurisdictions supplied by the user; international section is for benchmark cases only. Time scope: focus on the target period, with foundational older work preserved. Depth: methodology survey plus actionable recommendations; do not include full legal text."

## 5. The "General sourcing & methodology requirements" block

This is where most prompt sets succeed or fail. The block bundles together:

- **Source priority** — domain-specific (see each template)
- **Confidence tagging** — every claim tagged confirmed / inferred / disputed
- **Recency tagging** — flag whether a policy / standard / dataset is current
- **International + domestic coverage** — explicit requirement
- **Citation format** — APA + verifiable URL (or domain equivalent)
- **Language handling** — primary language plus first-occurrence translation for technical terms
- **Information gaps section** — required at the end of every DR output

The point of standardizing this block across all prompts in a project is that the resulting reports merge cleanly. If the citation format drifts between topics, the user spends hours reconciling them.

Adapt the block to the domain (research vs policy vs industry), but keep it identical across all prompts within a single project.

For hybrid projects, merge source rules once and reuse the merged block everywhere. The final deliverable decides the primary template; the secondary domain contributes evidence safeguards:

- **Policy + science**: primary policy template; add peer-reviewed evidence expectations, methodological controversy handling, and foundational literature where policy claims rest on science.
- **Industry + policy**: primary industry template for investment/strategy outputs; add official policy status, document number, effective date, and amendment/supersession checks.
- **Industry + science/technology**: primary industry template for market outputs; add peer-reviewed or standards-based evidence for performance, safety, efficacy, or technology-readiness claims.
- **Science + policy implementation**: primary science template; add official policy source hierarchy for the policy/institutional topic.

## 6. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Topic headings instead of questions | DR returns generic survey | Rewrite every item as "How…", "What…", "Why…", "To what extent…" |
| Scope too broad | Shallow output, many sources, little depth | Split the topic or narrow the geographic/time scope |
| Scope too narrow | DR finishes in 30 seconds with thin output | Merge with a sibling topic or widen one variable |
| No clarification pre-answers | DR asks before running, wastes a cycle | Always include them, even short |
| Inconsistent source priority across prompts | Outputs cite wildly different source types | Reuse the same "General sourcing & methodology" block verbatim |
| Forgetting the "information gaps" requirement | User can't tell what DR couldn't find | Always require an "Information gaps" section at the end |
| Generic role ("you are a helpful assistant") | Generic, surface-level output | Anchor the role to a specific field and adjacent expertise |
| Over-asking in fast mode | User wanted a draft but gets an intake form | Infer low-impact details and list assumptions |
| Skipping confirmation in rigorous mode | User rejects the whole prompt set after generation | Confirm the sub-topic outline first |
| Hybrid source drift | One prompt cites laws, another cites journals for the same claim type | Build one merged sourcing block and reuse it verbatim |

## 7. Domain differences and hybrid projects

| Dimension | Scientific research | Policy research | Industry research |
|---|---|---|---|
| Top source tier | Peer-reviewed journals (Web of Science / Scopus indexed) | Laws, regulations, ministry documents, official statistics | Company filings (10-K, annual reports), regulator filings, exchange data |
| Second tier | Authoritative institutional reports | Topic-relevant think tanks and official commissions | Sell-side / equity research and consultancy reports |
| Third tier | Technical standards, conference proceedings | Peer-reviewed policy journals | Trade press and specialized news |
| Recency expectation | Last 5–10 years, with foundational classics | Last 3–5 years (policy moves fast) | Last 1–3 years (markets move faster) |
| Citation style | APA / journal-house style | Document number + issuing body + date | Company + fiscal year, ticker if listed |
| Treatment of controversy | Schools of thought, methodological disputes | Value-laden disagreements, distributive effects | Bull vs bear cases, conflicting analyst views |
| Core deliverable | Methods, models, frameworks | Institutional design, policy options | Market sizing, competitive thesis, investment view |

When a project genuinely crosses domains (e.g. "ecological economics for policy"), pick the primary domain template by final deliverable and import the secondary domain's source-priority paragraph into the sourcing block. Do not alternate templates by topic unless the user explicitly wants separate prompt families.

## 8. Length, density, and output file handling

A well-built single prompt is typically 600–1000 words. Shorter than 500 usually means missing scaffolding (no role, no pre-answers, thin questions). Longer than 1200 usually means the topic should have been split.

The whole prompt file for a 7-topic project lands around 7000–10000 words. That's normal. The user copies one block at a time.

The output file should include usage notes, assumptions and scope if any facts were inferred, each prompt as a separate code block, and integration notes. Save to the user's requested path when provided; otherwise use a writable local working directory. `/mnt/user-data/outputs` is only a fallback when it exists.

## 9. Optional visual appendix mode

Visual appendix mode extends the prompt set with candidate figure briefs and image prompts for conceptual report visuals. It should not distract from the DR prompt set itself.

Rules:

- Enable only when the user asks for figures, illustrations, image prompts, report visuals, or a visual prompt appendix.
- Read `references/visual-prompt-appendix.md` before generating this appendix.
- Add a candidate-figures deliverable to every DR prompt so DR later returns figure ideas with evidence needs and production-route safety tags.
- Treat image prompts as provisional when they depend on future DR findings.
- Redirect real-data charts, real maps, true network topologies, and precise numerical plots to code/GIS/network tools.
- Keep the visual appendix in the same Markdown file unless the user asks for a separate image-prompt file.
