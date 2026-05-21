---
name: deep-research-prompt-builder
description: Build self-contained prompt sets for ChatGPT Deep Research, Gemini Deep Research, or similar deep-research agents. Use when the user wants to prepare a Deep Research run, draft DR prompts, decompose a large research topic into sub-topics, or plan literature/background research for a report, brief, memo, thesis, or scientific study. Supports scientific, policy, industry/market, and hybrid projects; can optionally add candidate figure briefs and multi-series image-prompt appendices for report illustrations.
---

# Deep Research Prompt Builder

## What this skill produces

A Markdown file containing one or more **self-contained Deep Research prompts**. Each prompt is a single code block the user can copy verbatim into ChatGPT Deep Research, Gemini Deep Research, or a similar agent — no extra context module required. The file also includes a short usage guide, assumptions made, suggested running order, and (for multi-topic projects) integration notes. When requested, the file also includes candidate figure briefs and a multi-series image-prompt appendix for report illustrations.

A "self-contained" prompt has seven sections:

1. **Role** — who the DR agent should be
2. **Project background** — what the research feeds into
3. **General sourcing & methodology requirements** — citation rules, source priority, confidence-level tagging
4. **Topic research goal** — one-sentence scope for this prompt
5. **Core research questions** — 5–8 focused questions, not open themes
6. **Output structure & deliverables** — tables, sections, fields
7. **Clarification pre-answers** — DR almost always asks 1–3 clarifying questions; pre-answering locks the scope

Why each prompt must be fully self-contained: users frequently run only one topic, send prompts to teammates, or paste into different tools. A combined "background module + topic module" design breaks the moment someone copies just one piece. The cost is repetition across prompts. That cost is worth paying.

## Operating modes

Pick the lightest mode that satisfies the user's request:

- **Single-prompt mode** — use when the user asks for one DR prompt or the topic is narrow. Do not force a 5-10 topic decomposition.
- **Prompt-set mode** — default for reports, theses, strategy studies, policy proposals, market maps, or any broad topic. Produce 5-10 prompts unless the user specifies another count.
- **Fast mode** — use when the user says to proceed, asks for a draft, or provides enough context to infer the rest. State assumptions in the output file and keep moving.
- **Rigorous mode** — use when the stakes are high, the topic boundaries are unclear, the user has source constraints, or the user asks to confirm the plan first. Ask only for missing information that materially changes the prompts.
- **Visual appendix mode** — use only when the user asks for figures, illustrations, image prompts, visual prompts, chapter visuals, report visuals, or a Markdown image-prompt appendix alongside the DR prompt set.

If the user wants Claude itself to do the research, do that task instead of building DR prompts. If the user wants both, build the prompts first, then offer to help process returned DR outputs.

## Workflow

### Step 1 — Capture the project

Extract project facts from the conversation first. Ask the user only for gaps that would materially change domain choice, source priority, geographic/time scope, or the final deliverable. In fast mode, infer minor gaps and list assumptions in the output.

Minimum viable fields:

- **Domain** — scientific research / policy research / industry research / other
- **Deliverable** — what the user will produce with the DR output (research report, regulatory proposal, investment memo, planning document, etc.)
- **Core topic** — one sentence
- **Audience & purpose** — who reads the deliverable, what decisions hang on it
- **Geographic scope** — global / regional / country / sub-national
- **Time scope** — historical range and recency cutoff

Useful if available:

- **User's own expertise** — the user is usually a domain expert; do not over-explain basics back to them
- **Existing materials** — anything the user already has (a draft outline, prior reports, a chapter skeleton). If yes, ask to see them.
- **How many sub-topics** — typical good range is 5–10; let the user override
- **Visual appendix needs** — only if requested: target image tool, desired figure series, shared visual style, prompts per series, and whether image prompts should be provisional pending DR outputs

Do not ask all of these as separate questions. Bundle into 1-3 compact questions where possible. If the user supplied a draft outline or chapter skeleton, use it as the first decomposition candidate instead of inventing a new one.

### Step 2 — Pick the domain template

Pick one primary template based on **Domain**:

- **Scientific research** → read `references/template-research.md`
- **Policy research** → read `references/template-policy.md`
- **Industry / market research** → read `references/template-industry.md`

For hybrid projects, pick the template that matches the final deliverable, then borrow source-priority requirements from the secondary domain:

- Policy proposal about science/technology → primary `template-policy.md`, add scientific source expectations for evidence quality.
- Investment memo or market entry study in a regulated/scientific field → primary `template-industry.md`, add policy or scientific source expectations where they affect claims.
- Scientific report with policy implementation chapter → primary `template-research.md`, add policy document status/currency rules for the policy chapter.

If the user says "other" or the domain is unclear, default to `template-research.md` and adapt — its sourcing rules are the strictest, which is a safe baseline.

### Step 3 — Read the methodology reference

Read `references/methodology.md` for: how to decompose into sub-topics, how to write good clarification pre-answers, common pitfalls. This is not optional — the methodology file contains the patterns that make prompts work, and skipping it produces generic, unfocused prompts.

If you have not built DR prompts for this domain before, also read `references/examples.md` for one or two worked examples.

If visual appendix mode is enabled, read `references/visual-prompt-appendix.md`. This is required because image prompts have their own red-line categories: real-data charts, real maps, true network topologies, and precise numerical plots must be redirected to code/GIS/network tools.

### Step 4 — Decompose into sub-topics

In prompt-set mode, propose a list of 5–10 sub-topics. Each sub-topic should be:

- One focused angle, not a broad theme
- Mappable to a section/chapter of the user's deliverable
- Self-contained enough that a DR run on it returns something coherent

In rigorous mode, present the list as a short numbered outline, ask the user to add/remove/reorder, and proceed only once confirmed. In fast mode, include the decomposition in the output file as an assumption and generate the prompts immediately.

In single-prompt mode, skip decomposition. Still ensure the prompt is not too broad; if it would require 15+ distinct DR searches, split it or warn the user that it is better as a prompt set.

Common skeleton patterns are described in `references/methodology.md` under "Decomposition patterns".

### Step 5 — Generate the prompts

For each confirmed or assumed sub-topic, fill in the seven-section template from the chosen domain reference. Hard rules while filling:

- Every prompt repeats the full "General sourcing & methodology requirements" block verbatim. Yes, this is repetitive. Yes, do it anyway — the prompts must be independently usable.
- The "Project background" paragraph is the same across all prompts within a project; write it once carefully and reuse.
- The "Core research questions" must be **questions**, not topic headings. "How has policy X evolved over the target period, and what are the documented effects?" — not "Policy X background".
- Number core questions; aim for 5–8. Fewer than 5 means the prompt is too narrow for DR's strength; more than 8 means it should probably be split into two prompts.
- Always include "Clarification pre-answers" — even short ones. They lock down scope and time-range so DR doesn't reflexively ask before running.
- Include concrete units, jurisdictions, time ranges, databases, journals, regulators, exchanges, or source portals whenever the domain makes them relevant.
- For hybrid projects, keep one single merged "General sourcing & methodology requirements" block and reuse it verbatim across all prompts. Do not let different prompts drift into different citation/source rules.
- If visual appendix mode is enabled, add a short "Candidate figures for this topic" requirement to each prompt's "Output structure & deliverables" section. Use the exact pattern in `references/visual-prompt-appendix.md` so DR returns figure ideas with production-route safety tags.

### Step 5.5 — Build the optional visual appendix

Only run this step when visual appendix mode is enabled.

Build three components:

1. **Candidate figure brief inventory** — map each DR topic to candidate figures and classify each as image-safe or redirected.
2. **Visual prompt set** — multi-series image prompts for image-safe conceptual visuals. Each prompt must be standalone, English first, Chinese audit version second.
3. **Red-line redirects** — figures that need R/Python, QGIS/ArcGIS, Mermaid/draw.io, or network tools instead of image generation.

Use `references/visual-prompt-appendix.md` for the structure and quality checks. Mark prompts as **provisional** if they depend on evidence expected from future DR outputs.

### Step 6 — Assemble the output file

Build a single Markdown file with this structure:

````
# <Project name> — Deep Research 提示词集 / Deep Research Prompt Set

> Purpose, maintainer, date

## 0. Usage notes
[3–5 lines: each prompt is independently usable, copy the whole code block,
clarification pre-answers can be tweaked, suggested running order]

## 1. Assumptions and scope
[Only include if any project facts were inferred or intentionally narrowed]

## Topic 1: <name>
> Run mode: ChatGPT Pro Deep Research (or Gemini Deep Research / standard chat)

```
[full seven-section prompt as one code block]
```

## Topic 2: <name>
...

## Appendix: Integration notes
[How to consolidate outputs, where the "information gaps" sections feed
into the user's deliverable]

## Appendix A: Candidate Figure Briefs
[Only in visual appendix mode: topic-to-figure table]

## Appendix B: Visual Prompt Set
[Only in visual appendix mode: shared visual identity + multi-series image prompts]

## Appendix C: Red-line Redirects and Visual QA
[Only in visual appendix mode: unsafe figures routed to R/Python/GIS/network/vector workflows]
````

Language: match the user's working language. If the user writes in Chinese, the prompt content should be Chinese; if in English, English. Mixed is fine when the user mixes.

Output location rules:

1. If the user specifies a path, save there.
2. Else save in the current working directory when file writing is available.
3. Else use `/mnt/user-data/outputs` only if that directory exists.
4. If no writable output location exists, return the Markdown inline.

Filename rules: use `<project-slug>_DeepResearch_prompts.md`; make the slug lowercase ASCII with hyphens where practical. For Chinese-only titles, use a short pinyin/English slug or `deep-research-prompts-YYYYMMDD`. If the target filename exists, append `-v2`, `-v3`, etc. Do not overwrite without user confirmation.

If `present_files` or an equivalent file-surfacing tool is available, call it. Otherwise, report the saved path.

### Step 7 — Offer the next step

After presenting the file, briefly offer:

- "Want me to revise any topic before you run them?"
- "After you run DR, I can help extract citations, consolidate findings, or turn the outputs into your final deliverable."

Don't push hard. The user knows their workflow.

## Quality gate before presenting

Before presenting, perform a quick explicit self-check and fix failures:

- Every prompt is a standalone code block, with no cross-references to "see Topic 1".
- The "General sourcing & methodology requirements" block is identical across all prompts in the file.
- Each "Core research questions" section is numbered, has 5-8 questions, and every item is phrased as a question.
- Each prompt has a "Clarification pre-answers" section.
- Source priority matches the primary domain and includes required hybrid-domain additions.
- Confidence-tagging instruction is present.
- Citation instruction requests a reference list with DOI, official URL, filing URL, or equivalent verifiable link.
- Output structure specifies concrete tables/sections, not just "write a report".
- An "Information gaps" section is required at the end of every DR output.
- The output file includes assumptions/scope notes when fast mode inferred missing facts.
- If visual appendix mode is enabled, each DR prompt asks for candidate figures, the appendix separates image-safe prompts from red-line redirects, and every image prompt is standalone with a Chinese audit version.

## A note on what this skill does NOT do

This skill builds the prompts. It does not run them — DR runs happen in ChatGPT/Gemini/etc.

It does not extract citations from the returned reports — that's `dr-report-to-bibliography`.

It does not organize a Zotero library — that's `zotero-collection-organizer`.

Keep the boundaries clean. If a user asks for any of those during this skill's run, finish the prompt-building first, then point them at the appropriate companion skill.
