# Visual Prompt Appendix — optional image prompts for DR prompt sets

Use this reference only when the user asks for figures, illustrations, visual prompts, a figure plan, report visuals, chapter opener images, or a Markdown image-prompt appendix alongside the Deep Research prompt set.

## Contents

- 1. Purpose and boundary
- 2. When to include the appendix
- 3. DR prompt additions
- 4. Figure brief inventory
- 5. Image prompt series
- 6. Red-line redirects
- 7. Markdown output structure
- 8. Quality checks

## 1. Purpose and boundary

The DR prompt set remains the primary deliverable. The visual appendix is optional and downstream-facing: it helps the user generate report illustrations after, or alongside, Deep Research runs.

Do not turn DR itself into an image-prompt writer. Instead:

1. Add a short **Candidate figures** deliverable to each DR prompt when visual mode is enabled.
2. Build a separate **visual prompt appendix** in the output file with provisional figure briefs and image-generation prompts.
3. Mark the prompts as provisional when they depend on facts that will come from future DR outputs.

## 2. When to include the appendix

Enable visual appendix mode when the user asks for any of:

- "同时生成插图提示词"
- "每章配图"
- "图像 prompt / image prompts"
- "系列插图 / 系列图"
- "报告视觉方案 / figure plan"
- "生成 DR prompt 的同时给图"
- "交付 Markdown 图像提示词集"

Do not enable it by default. If the user only asks for DR prompts, keep the output focused.

## 3. DR prompt additions

When visual appendix mode is enabled, add this requirement to each DR prompt's **Output structure & deliverables** section:

```text
- Add a short "Candidate figures for this topic" section with 2-4 figure ideas. For each idea, provide: figure title, figure type (conceptual illustration / mechanism diagram / process diagram / infographic shell / data chart / map / network topology), what claim or section it supports, required source evidence, and whether it is safe for image generation or should be produced with code/GIS/network tools.
```

Keep this addition identical across prompts unless a specific topic has a known visual constraint.

## 4. Figure brief inventory

In the main output file, add an appendix that maps topics to candidate figure briefs:

```markdown
## Appendix A: Candidate Figure Briefs

| Topic | Figure title | Figure type | Purpose in report | Evidence needed | Recommended production route |
|---|---|---|---|---|---|
| Topic 1 | ... | conceptual illustration | ... | ... | image prompt |
| Topic 2 | ... | real-data chart | ... | dataset from DR/user | R/Python |
```

Recommended production routes:

- `image prompt` — conceptual illustration, mechanism illustration, chapter opener, infographic shell with no exact numbers, generic process visual.
- `Mermaid/draw.io` — editable process diagram, framework diagram, node-link concept sketch without real topology.
- `R/Python` — statistical chart, real numerical plot, time series, heatmap, model-comparison chart with real values.
- `QGIS/ArcGIS` — real map, real coordinates, station locations, watershed or administrative boundaries.
- `igraph/Gephi/Cytoscape/cheddar` — true network topology, food web, citation graph, social network, interaction matrix visualization.
- `Manual/vector redraw` — publication figure requiring exact typography, species anatomy, or strict visual standards.

## 5. Image prompt series

For image-safe figures, build one or more series. Do not produce a loose list of unrelated prompts.

Common series:

- **Chapter opener illustrations** — one conceptual visual per major report section.
- **Mechanism diagrams** — conceptual cause/effect, pathway, or feedback-loop visuals.
- **Scientific illustration shells** — habitat, organism, system, or process illustrations without exact data.
- **Infographic shells** — structured layouts where real numbers/text are added later.
- **Presentation/social adaptations** — simplified versions of report visuals for slides or outreach.

Each series must include:

- **Series goal** — one sentence.
- **Shared style** — palette, line style, level of detail, text strategy.
- **Variation axis** — composition / viewpoint / mood / medium / audience / aspect ratio.
- **Prompts** — each prompt is standalone, English first, Chinese audit version second.

Default count in fast mode: 3 series × 3 prompts. If the DR topic count is small, use 1-2 series. If the user has a chapter outline, map one prompt series to that outline.

## 6. Red-line redirects

Never write image-generation prompts for:

- Real-data charts with exact values.
- Real maps or real geography.
- True network topologies or food webs based on an interaction matrix.
- Precise numerical model outputs.
- Any figure where visual accuracy of numbers, coordinates, or topology supports a decision.

Instead, include a redirected item in the appendix:

```markdown
### Redirected Figure: <title>
- Reason: <why image generation is unsafe>
- Recommended tool: <R/Python/QGIS/igraph/etc.>
- Input needed: <dataset, coordinates, interaction matrix, etc.>
- Optional visual brief: <layout/style guidance for the human or code workflow>
```

## 7. Markdown output structure

When visual appendix mode is enabled, extend the DR prompt-set file:

```markdown
## Appendix A: Candidate Figure Briefs
[topic-to-figure table]

## Appendix B: Visual Prompt Set

### Shared Visual Identity
[tool target, palette, style, text policy, aspect ratios, assumptions]

### Series 1: <name>
> Series goal: ...
> Variation axis: ...

#### Prompt 1.1: <name>
**Tool**: <ChatGPT/OpenAI image tool / Gemini/Nano Banana / other>
**Recommended parameters**: <aspect ratio, quality/resolution if known, reference images>

##### English prompt
```
[standalone English prompt]
```

##### Chinese parallel version
```
[complete Chinese audit version]
```

##### Post-processing notes
- Verify: ...
- Manual edits: ...

## Appendix C: Red-line Redirects and QA
[unsafe figure redirects and final verification checklist]
```

The visual appendix lives in the same Markdown file as the DR prompt set unless the user explicitly asks for a separate image-prompt file.

## 8. Quality checks

Before presenting:

- Each DR prompt includes the candidate-figures deliverable if visual appendix mode is enabled.
- Candidate figure briefs distinguish image-safe figures from charts/maps/topologies.
- Every image-generation prompt is standalone and does not depend on "see Topic 1".
- Every image-generation prompt has a Chinese audit version.
- Shared visual identity is consistent across series.
- Series variation axes are explicit; prompts are not near-duplicates.
- Red-line figures are redirected to the proper production route.
- The appendix states when prompts are provisional pending DR outputs.
