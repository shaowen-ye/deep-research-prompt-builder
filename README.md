# Deep Research Prompt Builder

> 为 ChatGPT Deep Research、Gemini Deep Research 等深度调研代理构建**自包含提示词集**，并可选生成**候选图像 brief 与多系列视觉提示词附录**的 Claude Code Skill。  
> A Claude Code Skill that builds **self-contained prompt sets** for ChatGPT Deep Research, Gemini Deep Research, and similar agents, with an optional **candidate-figure brief and multi-series visual prompt appendix** workflow.

---

## 中文版本

### 简介

**Deep Research Prompt Builder** 是一个 Claude Code Skill，用于把一个模糊的调研主题（"食物网模型进展"、"碳市场政策对比"、"EV 电池产业链投资展望"……）拆分成 **5–10 个聚焦的、可直接复制粘贴**的 Deep Research 提示词。每个提示词都是自包含的，包含项目背景、资料与方法要求、研究问题、输出结构和澄清问题预答，适合分别粘贴到 ChatGPT Deep Research、Gemini Deep Research 或类似深度调研代理中运行。

从 `v1.1.0` 起，Skill 还支持可选的 **Visual appendix mode**：在生成 DR 系列提示词的同时，为报告章节、机制图、概念科学插图、信息图壳等场景追加候选图像 brief 和多系列 image prompts，并把真实数据图、真实地图、真实网络拓扑等不适合图像模型的图件重定向到合适工具。

它解决三个常见痛点：

1. **DR 提示词写不深** — 用户给一个标题，DR 返回泛泛而谈。
2. **多次 DR 输出无法合并** — 每次跑出来的引用规范、可信度标注、章节结构都不一样。
3. **DR 在启动前反复问澄清问题** — 浪费一个对话回合。

本 Skill 通过强制的 **七段结构 + 统一来源块 + 澄清问题预答** 把这三个问题一次性解决；如果启用视觉附录模式，还会把“每个专题适合配什么图、哪些图不能用图像模型生成、哪些图像 prompt 可以先作为概念草案”整理进同一个 Markdown 交付文件。

### 这个 Skill 输出什么？

一个 Markdown 文件，包含：

- 多个**独立的 DR 提示词**（每个一个代码块，整段复制即可使用）
- 一份**使用说明**（运行顺序、合并建议）
- 一份**假设与范围说明**（在快速模式下记录推断决策）
- 跨专题的**整合附录**（如何把多次 DR 输出合并成最终交付物）
- 可选的**视觉提示词附录**（候选图像 brief、多系列 image prompts、红线图件重定向）

每个提示词包含七个固定段落：

1. **角色 / Role** — 给 DR 代理一个领域锚点
2. **项目背景 / Project background** — 最终交付物的背景与基调
3. **通用资料与方法要求 / General sourcing & methodology requirements** — 来源优先级、引用格式、可信度标注、信息缺口要求（**所有提示词共用，保证可合并**）
4. **本专题研究目标 / Topic research goal** — 一句话锁定本次 DR 的范围
5. **核心研究问题 / Core research questions** — 5–8 个编号问题（不是主题词）
6. **输出结构与交付要求 / Output structure & deliverables** — 具体表格、章节、字段
7. **澄清问题预答 / Clarification pre-answers** — 预先回答 DR 通常会问的 3 个问题

### 适用领域

| 领域 | 默认模板 | 优先源 |
|---|---|---|
| 科学研究 | `template-research.md` | 国际同行评议核心期刊 → 国内核心期刊 → 权威机构报告 |
| 政策研究 | `template-policy.md` | 法律法规、部委文件、官方统计 → 智库报告 → 学术期刊 |
| 行业研究 | `template-industry.md` | 公司财报、交易所披露 → 卖方研究、咨询报告 → 行业媒体 |
| 跨领域 | 主交付物决定主模板，次领域贡献证据规则 | 合并源优先级 |

### 可选：视觉提示词附录

当用户要求"每章配图"、"插图提示词"、"图像 prompt"、"报告视觉方案"或"生成系列图像提示词 Markdown"时，Skill 会启用 **Visual appendix mode**：

- 在每个 DR prompt 的输出要求中加入 `Candidate figures for this topic`
- 在最终 Markdown 中追加候选图像 brief 表
- 为适合图像模型的概念图、机制图、章节开篇图、信息图壳生成多系列 image prompts
- 对真实数据图、真实地图、真实网络/食物网拓扑、精确数值图进行红线重定向，建议使用 R/Python、QGIS、Mermaid/draw.io、igraph/Gephi/Cytoscape/cheddar 等工具
- 图像提示词会标注为 provisional，等 DR 输出回来后可再精修

### 安装方式

把整个目录放到 Claude Code 的 skills 路径下：

```bash
# 用户级（仅自己使用）
git clone https://github.com/shaowen-ye/deep-research-prompt-builder.git \
  ~/.claude/skills/deep-research-prompt-builder

# 项目级（团队共享）
git clone https://github.com/shaowen-ye/deep-research-prompt-builder.git \
  <your-project>/.claude/skills/deep-research-prompt-builder
```

Claude Code 启动时自动发现 `~/.claude/skills/` 下的所有 skill。

### 使用方式

在 Claude Code 中：

```
/deep-research-prompt-builder 食物网模型进展
```

或者直接描述：

```
帮我用 deep-research-prompt-builder 构建一套关于"东亚 EV 电池产业链"的 DR 提示词
```

Skill 会问 1–3 个关键问题（交付物类型、地理/时间范围、子主题数量），然后产出一份完整的 Markdown 文件，保存到当前工作目录。

### 工作流程

```
用户主题
   │
   ▼
[第 1 步] 捕获项目信息(交付物、领域、范围、受众)
   │
   ▼
[第 2 步] 选择领域模板(研究/政策/行业)
   │
   ▼
[第 3 步] 阅读方法论参考
   │
   ▼
[第 4 步] 分解为 5–10 个子主题
   │   ↑
   │   └── 严格模式下与用户确认大纲后再继续
   ▼
[第 5 步] 填充七段模板生成每条提示词
   │
   ▼
[第 5.5 步] 可选: 生成候选图像 brief 与多系列视觉提示词附录
   │
   ▼
[第 6 步] 组装单个 Markdown 输出文件
   │
   ▼
[第 7 步] 提供下一步建议(合并/Zotero/可视化)
```

### 目录结构

```
deep-research-prompt-builder/
├── SKILL.md                          # 主入口,Claude 启动时读取
├── README.md                         # 本文件
└── references/
    ├── methodology.md                # 通用方法论(必读)
    ├── examples.md                   # 三个领域的工作样例
    ├── template-research.md          # 科学研究模板
    ├── template-policy.md            # 政策研究模板
    ├── template-industry.md          # 行业研究模板
    └── visual-prompt-appendix.md     # 可选视觉提示词附录规则
```

### 与其他 Skill 的边界

| Skill | 职责 |
|---|---|
| **deep-research-prompt-builder（本仓库）** | 构建 DR 提示词 |
| `citation-management` | 从 DR 输出中提取引用、转 BibTeX/RIS |
| `zotero-library-manager` | Zotero 库管理与重组 |
| `manuscript-review` | 完整稿件的多 Agent 评审 |
| `image-prompt-builder` | 专门构建独立图像提示词集；本仓库只内置 DR 报告配图的轻量附录模式 |

本 Skill **不运行** DR，DR 运行在 ChatGPT/Gemini 等外部工具中；也**不整理** DR 输出的引用，那是 `citation-management` 的工作。
它也不把真实数据图、真实地图或真实网络拓扑伪装成图像生成任务；这些会被重定向到代码、GIS 或网络可视化工具。

### 设计决策（为什么这样设计）

1. **为什么每个提示词都重复"通用资料与方法要求"段落？**
   用户经常只运行其中一个专题、或把单个提示词转发给同事、或在 ChatGPT 和 Gemini 之间切换。模块化设计在这些场景下会失效。重复 200–400 词的代价换"独立可用"的保证，值得。

2. **为什么强制要求"澄清问题预答"？**
   DR 在启动前几乎一定会问 1–3 个澄清问题（地理范围、时间窗口、输出深度、语言）。预答让 DR 直接开始研究，省一个回合，并防止 DR 自行做出隐性的缩窄假设。

3. **为什么核心研究问题必须是问题而不是标题？**
   "政策 X 背景"返回的是泛泛综述；"政策 X 在目标期内的实施在各省如何分化？"返回的是调查。问题形式让 DR 用查询策略而非综述策略。

4. **为什么默认 5–10 个子主题？**
   少于 5 个意味着子主题太宽（DR 输出会浅）；多于 10 个意味着分类粒度过细，整合时会出现大量重复。这个数字范围是经验得出的甜点。

5. **为什么视觉提示词是可选附录，而不是主流程？**
   DR prompt builder 的主业是拆解研究问题和约束资料方法。报告插图是下游交付，只有用户明确需要时才生成。这样既能让报告、章节和视觉系统保持一致，又不会让基础 DR prompt 变得臃肿。

### 贡献

欢迎以以下方式贡献：

- 提交新的领域模板（生物医学、法律、教育等）
- 补充 `examples.md` 中的工作样例
- 修正方法论缺陷
- 提交真实使用案例的反馈

---

## English Version

### Introduction

**Deep Research Prompt Builder** is a Claude Code Skill that decomposes a broad or fuzzy research topic ("advances in food-web modeling", "comparative carbon market policy", "EV battery investment outlook"...) into **5–10 focused, copy-paste-ready** Deep Research prompts. Each prompt is self-contained and includes project background, sourcing and methodology requirements, research questions, output structure, and pre-answered clarification questions, so it can be pasted directly into ChatGPT Deep Research, Gemini Deep Research, or a similar agent.

Since `v1.1.0`, the Skill also supports optional **Visual appendix mode**. When requested, it can add candidate figure briefs and multi-series image prompts for report chapters, mechanism diagrams, conceptual scientific illustrations, infographic shells, and related visuals, while redirecting real-data charts, real maps, and true network topologies to the appropriate plotting, GIS, or graph-visualization workflow.

It solves three recurring problems:

1. **DR prompts are too shallow** — users give a title, DR returns a generic survey.
2. **Multiple DR outputs don't merge cleanly** — citation styles, confidence tags, and chapter structures drift between runs.
3. **DR keeps asking clarifying questions before running** — wasted turns.

The Skill solves all three through a strict **seven-section structure + unified sourcing block + pre-answered clarifications**. If visual appendix mode is enabled, it also records which figures are suitable for image-generation prompts, which should be produced with other tools, and which prompts are provisional pending future DR outputs.

### What it produces

A single Markdown file containing:

- Multiple **independent DR prompts** (each as a single copyable code block)
- A **usage guide** (suggested run order, integration notes)
- An **assumptions & scope** section (documenting inferred decisions in fast mode)
- An **integration appendix** explaining how to merge multiple DR outputs into the final deliverable
- An optional **visual prompt appendix** with candidate figure briefs, multi-series image prompts, and red-line redirects

Each prompt has seven fixed sections:

1. **Role** — domain anchor for the DR agent
2. **Project background** — what the deliverable is and its lens
3. **General sourcing & methodology requirements** — source priority, citation format, confidence tagging, mandatory "information gaps" section (**identical across all prompts so outputs merge**)
4. **Topic research goal** — one sentence locking the scope of this prompt
5. **Core research questions** — 5–8 numbered questions (not topic headings)
6. **Output structure & deliverables** — concrete tables, sections, fields
7. **Clarification pre-answers** — preempts the 3 questions DR usually asks before starting

### Domain templates

| Domain | Default template | Source priority |
|---|---|---|
| Scientific research | `template-research.md` | Peer-reviewed core journals → domestic core journals → institutional reports |
| Policy research | `template-policy.md` | Laws, regulations, ministry documents → think tanks → academic journals |
| Industry research | `template-industry.md` | Company filings, exchange disclosures → sell-side & consultancy → trade press |
| Hybrid | Final deliverable picks primary; secondary contributes evidence rules | Merged source priority |

### Optional visual prompt appendix

When the user asks for chapter visuals, illustration prompts, image prompts, report visuals, or a Markdown image-prompt package, the Skill enables **Visual appendix mode**:

- Adds `Candidate figures for this topic` to each DR prompt's output requirements
- Adds a candidate-figure inventory to the final Markdown file
- Generates multi-series image prompts for conceptual illustrations, mechanism diagrams, chapter openers, and infographic shells
- Redirects real-data charts, real maps, true network/food-web topologies, and precise numerical plots to R/Python, GIS, Mermaid/draw.io, or network-visualization tools
- Marks image prompts as provisional when they depend on future DR outputs

### Installation

Drop the directory into Claude Code's skills path:

```bash
# User-level (only yourself)
git clone https://github.com/shaowen-ye/deep-research-prompt-builder.git \
  ~/.claude/skills/deep-research-prompt-builder

# Project-level (team-shared)
git clone https://github.com/shaowen-ye/deep-research-prompt-builder.git \
  <your-project>/.claude/skills/deep-research-prompt-builder
```

Claude Code auto-discovers all skills in `~/.claude/skills/` at startup.

### Usage

In Claude Code:

```
/deep-research-prompt-builder <your-topic>
```

Or just describe what you want:

```
Use deep-research-prompt-builder to build a DR prompt set on "East Asia EV battery supply chain".
```

The Skill asks 1–3 key questions (deliverable type, geographic/time scope, sub-topic count), then produces a complete Markdown file in your current working directory.

### Workflow

```
User topic
   │
   ▼
[Step 1] Capture project (deliverable, domain, scope, audience)
   │
   ▼
[Step 2] Pick domain template (research / policy / industry)
   │
   ▼
[Step 3] Read methodology reference
   │
   ▼
[Step 4] Decompose into 5–10 sub-topics
   │   ↑
   │   └── In rigorous mode, confirm outline with user first
   ▼
[Step 5] Fill seven-section template for each prompt
   │
   ▼
[Step 5.5] Optional: build candidate figure briefs and visual prompt appendix
   │
   ▼
[Step 6] Assemble into single Markdown output file
   │
   ▼
[Step 7] Offer next steps (integration / Zotero / visualization)
```

### Repository structure

```
deep-research-prompt-builder/
├── SKILL.md                          # Main entry point loaded by Claude
├── README.md                         # This file
└── references/
    ├── methodology.md                # General methodology (mandatory read)
    ├── examples.md                   # Worked examples for three domains
    ├── template-research.md          # Scientific research template
    ├── template-policy.md            # Policy research template
    ├── template-industry.md          # Industry research template
    └── visual-prompt-appendix.md     # Optional visual prompt appendix rules
```

### Boundaries with other skills

| Skill | Role |
|---|---|
| **deep-research-prompt-builder (this repo)** | Build DR prompts |
| `citation-management` | Extract citations from DR outputs, convert to BibTeX/RIS |
| `zotero-library-manager` | Manage and reorganize a Zotero library |
| `manuscript-review` | Multi-agent review of a full manuscript |
| `image-prompt-builder` | Dedicated standalone image-prompt packages; this repo only includes a lightweight DR-report visual appendix mode |

This Skill does **not** run DR (that happens in ChatGPT/Gemini/etc.) and does **not** clean up the references DR returns (that's `citation-management`).
It also does **not** turn real charts, real maps, or true network topologies into image-generation prompts; those are redirected to the correct plotting, GIS, or graph workflows.

### Design decisions

1. **Why does every prompt repeat the "General sourcing & methodology requirements" block?**
   Users often run only one sub-topic, forward a single prompt to a colleague, or switch between ChatGPT and Gemini. A modular "background module + topic module" design breaks in all three cases. The 200–400-word repetition buys true self-containment — worth paying.

2. **Why mandate "Clarification pre-answers"?**
   DR almost always asks 1–3 clarifying questions before running (geographic scope, time window, output depth, language). Pre-answering them lets DR start immediately, saves a round-trip, and prevents DR from making implicit scope-narrowing assumptions.

3. **Why must core research questions be *questions*, not headings?**
   "Policy X background" returns a generic survey; "How has Policy X implementation diverged across provinces during the target period?" returns an investigation. Question form forces DR into a query-strategy mode instead of a survey mode.

4. **Why default to 5–10 sub-topics?**
   Fewer than 5 makes each sub-topic too broad (shallow output). More than 10 means overly fine slicing with heavy duplication during integration. The 5–10 range is the empirical sweet spot.

5. **Why is visual prompting optional?**
   The Skill's primary job is research-prompt decomposition and sourcing discipline. Figure prompts are downstream report-support assets, so they are generated only when requested. This keeps the DR prompt set focused while still supporting coherent report visuals.

### Contributing

Contributions welcome via:

- New domain templates (biomedical, legal, education, etc.)
- Additional worked examples in `examples.md`
- Methodology corrections
- Feedback from real-world usage

### License

MIT License — see `LICENSE` file. Free for personal and commercial use; attribution appreciated.

### Acknowledgments

Built for the Claude Code skills ecosystem. Inspired by recurring needs in academic research, policy analysis, and industry research workflows.
