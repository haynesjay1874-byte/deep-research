<div align="center">

# `deep-research`

**A 7-perspective Agent Team + adversarial critic for Claude Code.**
One product question in. One synthesized report out — researched in parallel, peer-reviewed, and ready for decisions.

<p>
  <a href="#-quick-start">Quick Start</a> ·
  <a href="#-how-it-works">How It Works</a> ·
  <a href="#-the-seven-perspectives">Perspectives</a> ·
  <a href="#-real-output">Real Output</a> ·
  <a href="#-customize-your-team">Customize</a> ·
  <a href="./README.zh-CN.md">中文</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Claude%20Code-Plugin-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code Plugin"/>
  <img src="https://img.shields.io/badge/Agents-7%20perspectives%20%2B%201%20critic-7c3aed?style=flat-square" alt="8 agents"/>
  <img src="https://img.shields.io/badge/Mode-Agent%20Team-2563eb?style=flat-square" alt="Agent Team"/>
  <img src="https://img.shields.io/badge/Output-HTML%20%2B%20Markdown%20%2B%20Notion-16a34a?style=flat-square" alt="Output formats"/>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"/>
  <img src="https://img.shields.io/github/stars/Hayes-Zhang/deep-research?style=flat-square" alt="Stars"/>
</p>

</div>

---

> Most "deep research" tools are one researcher polling itself N times.
> `deep-research` is **seven researchers around one table — plus a critic who refuses to let them lie.** Each brain a different angle; the critic traces every cited source back to the primary; the lead synthesizes what survives.

## ✨ What you get

Run `/deep "your product question"` in Claude Code. Eight specialist agents spawn in parallel — seven domain researchers (Product, UX, Tech, Practice, Academic, History, Social) plus a 🟠 **critic-reviewer** who traces primary sources, flags secondhand drift, and tags per-finding confidence. The seven research; the critic challenges them before the lead synthesizes:

- 📄 **Markdown** for copy-paste anywhere
- 🌐 **Standalone HTML report** with dark/light mode, responsive layout, and printable styles
- 📔 **Notion page** auto-pushed to your workspace (optional, requires Notion MCP)

This plugin is built for **product strategy questions** — "should we build this?", "how should this interaction work?", "is this category still open?" — where single-angle research fails you and you need verified cross-perspective conviction before committing.

## 🧠 Why a team, not a pipeline?

|                       | Single-agent Deep Research<br/>(Gemini / OpenAI / Perplexity) | `deep-research` Agent Team        |
| --------------------- | ------------------------------------------------------------- | --------------------------------- |
| **Reasoning shape**   | One brain, many queries                                       | Seven brains, one synthesis       |
| **Coverage**          | Whatever one perspective happens to surface                   | Locked-in coverage across 7 axes  |
| **Cross-validation**  | None — the model can't disagree with itself                   | Hub-and-spoke peer review         |
| **Customizable angles** | ❌                                                          | ✅ Add / remove / re-prompt agents |
| **Output**            | Chat reply                                                    | HTML + Markdown + Notion, on disk |
| **Where it runs**     | Their cloud                                                   | Your terminal, your files         |

Ask Gemini Deep Research about "AI-native note-taking tools" and you get one essay shaped by whatever the model decided to surface. Ask `/deep` the same question and you get an explicit user-need check from `product`, a framework comparison from `tech`, a literature scan from `academic`, and a cautionary tale from `history` about Evernote's 150M-user fall — reconciled by the synthesizer into one report you can act on.

## 🚀 Quick Start

**Prerequisite**: [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) installed. Optional: [Notion MCP](https://github.com/makenotion/notion-mcp-server) configured if you want reports auto-pushed to Notion.

```bash
# 1. Register this repo as a Claude Code plugin marketplace
claude plugin marketplace add Hayes-Zhang/deep-research

# 2. Install the plugin
claude plugin install deep-research@deep-research

# 3. Launch Claude Code and run your first research
claude
/deep "How should real-time voice AI interaction be designed?"
```

The team boots up, you'll see progress notifications, and a full report lands in your current directory in roughly 10–20 minutes (depending on topic breadth and search depth).

## 🏗 How It Works

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'fontFamily':'-apple-system, BlinkMacSystemFont, Segoe UI, sans-serif',
  'fontSize':'14px'
}}}%%
flowchart TB
    User([👤 You]):::user
    Lead[🎯 Team Lead]:::lead

    subgraph Research[" 7 Researchers · in parallel "]
        direction LR
        P[🟢 Product]:::rGreen
        X[🟣 UX]:::rMagenta
        T[🔵 Tech]:::rBlue
        R[🩵 Practice]:::rCyan
        A[🟡 Academic]:::rYellow
        H[🔴 History]:::rRed
        S[⬜ Social]:::rWhite
        P ~~~ X ~~~ T ~~~ R ~~~ A ~~~ H ~~~ S
    end

    Critic[🟠 Critic Reviewer<br/>trace primary sources<br/>tag ✅ ⚠️ ❓ confidence]:::critic
    Syn[📊 Synthesizer]:::syn

    subgraph Deliverables[" Deliverables "]
        direction LR
        MD[📄 Markdown]:::out
        HTML[🌐 HTML report]:::out
        NOT[📔 Notion page]:::out
        MD ~~~ HTML ~~~ NOT
    end

    User -->|/deep topic| Lead
    Lead ==>|spawn 7 in parallel| Research
    Research ==>|findings| Critic
    Critic -.->|repair if flagged| Research
    Critic ==>|approved findings| Syn
    Syn ==> Deliverables

    classDef user fill:#64748b,stroke:#334155,color:#fff,stroke-width:2px
    classDef lead fill:#f97316,stroke:#c2410c,color:#fff,stroke-width:3px
    classDef critic fill:#dc2626,stroke:#991b1b,color:#fff,stroke-width:2px
    classDef syn fill:#a855f7,stroke:#6b21a8,color:#fff,stroke-width:2px
    classDef out fill:#16a34a,stroke:#14532d,color:#fff
    classDef rGreen fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef rMagenta fill:#f3e8ff,stroke:#a855f7,color:#581c87
    classDef rBlue fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef rCyan fill:#cffafe,stroke:#0891b2,color:#155e75
    classDef rYellow fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef rRed fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef rWhite fill:#f8fafc,stroke:#64748b,color:#1e293b
    style Research fill:#fafafa,stroke:#e5e7eb,color:#0f172a
    style Deliverables fill:#fafafa,stroke:#e5e7eb,color:#0f172a
```

**Seven-phase lifecycle:**

1. **Understand** — Parse the topic, ask clarifying questions if too vague, decompose into seven angle-specific sub-questions
2. **Spawn** — Create a Claude Code `Team` (real Agent Team, not isolated subagents), assign one task per teammate, launch **all eight in a single parallel message** (7 researchers + 1 critic; critic starts idle and waits for review request)
3. **Collaborate** — Researchers hit the web independently, then send 2–3 key findings to the team lead, who forwards them to **pre-paired peers** for cross-validation. The pairing is opinionated, not random:

   | Researcher     | Cross-validates with        |
   | -------------- | --------------------------- |
   | `product`      | `ux`, `practice`            |
   | `ux`           | `product`, `academic`       |
   | `tech`         | `practice`, `academic`      |
   | `practice`     | `tech`, `product`           |
   | `academic`     | `ux`, `tech`                |
   | `history`      | `practice`, `social`        |
   | `social`       | `product`, `history`        |

   Hub-and-spoke avoids the 7×7 = 49-message broadcast storm a full mesh would produce.

4. **Critic review pass** — Once the seven reports are done, lead asks the 🟠 critic to review them. The critic does **no original research** — only reviews:
   - **Source verification** — every cited URL actually resolves; primary vs secondhand
   - **Secondhand-drift detection** — suspicious round numbers, lost qualifiers, anonymous attribution ("industry consensus"), translation drift
   - **Cross-perspective contradiction** — perspective X claims a fact that perspective Y contradicts
   - **R1/R2 compliance** — named-object definitions, AI-slop scan
   - **Confidence tagging** — every finding gets `[High]` / `[Medium]` / `[Low]`

   The critic returns an Issue Report. Lead forwards high-severity issues back to the originating researchers for a targeted repair round (re-search for primary sources, fix numbers, add URLs). Hub-and-spoke is preserved — critic never DMs researchers directly.

5. **Synthesize** — Lead writes the final report with critic's confidence tags propagated. `✅ [High]` findings can be asserted; `⚠️ [Medium]` keep a hedge; `❓ [Low]` are flagged or omitted.
6. **Deliver** — HTML + Markdown + (optional) Notion
7. **Cleanup** — Gracefully shuts down all eight teammates

## 🎨 The team (7 perspectives + 1 critic)

Each teammate is a separate agent with its own system prompt. Seven do research; the eighth reviews.

| Agent       |    Color    | Role                                                                                          |
| ----------- | :---------: | --------------------------------------------------------------------------------------------- |
| `product`   | 🟢 green    | User needs, PM lens, competitor functionality, PRD-shaped definitions                         |
| `ux`        | 🟣 magenta  | Interaction patterns, IA, usability heuristics, design system references                      |
| `tech`      | 🔵 blue     | Architecture choices, open-source implementations, API design, performance tradeoffs          |
| `practice`  | 🩵 cyan     | What top companies actually shipped, real-world rollouts, design system implementations       |
| `academic`  | 🟡 yellow   | HCI papers, AI/ML research, cognitive science, controlled studies                             |
| `history`   | 🔴 red      | How this product form evolved, what 2010s/2000s attempts taught us, paradigm-shift patterns   |
| `social`    | ⬜ white    | Twitter/X discussions, Reddit threads, Hacker News comments, indie blogger takes              |
| `critic`    | 🟠 orange   | **Quality gate, no original research.** Reviews all 7 reports: traces primary sources, flags secondhand drift, finds cross-perspective contradictions, tags `[High]` / `[Medium]` / `[Low]` confidence on every finding |

## 📊 Real output

The [`examples/`](./examples/) directory ships two real research outputs — not contrived demos, actual product investigations Hayes ran during product work.

### 🧠 [AI-native note-taking tools — synthesized report](./examples/ai-native-notes/consolidated-report.md)

> *"AI-native isn't about adding AI to a notes tool — it's about redefining the relationship between humans and knowledge: from 'humans record information' to 'humans and AI think together.'"*

- **60+ sources** cited
- **14 cross-validations** between perspectives
- Three consensus findings (each confirmed by 3+ angles): "help you think, not help you record" · "invisible AI" as the first design principle · data model before AI features
- One contrarian historical warning surfaced by `history` × `practice`: Evernote's 150M-user collapse as a platform-mode death trap

This is the kind of report `/deep` produces. The full file is in the repo — open it before deciding whether this plugin is worth installing.

### 💻 [CLI interaction paradigm — seven per-perspective reports](./examples/cli-interaction-paradigm/)

> *"Is the CLI in the AI era a step backward, or evolution?"*

Seven separate Markdown files, one per researcher, unsynthesized. Useful for understanding what each agent independently produces before the team lead merges them.

## 🧩 Customize your team

The whole point of an Agent Team (vs. a frozen pipeline) is that you swap members in and out.

- **Add a perspective**: drop `agents/researcher-<your-angle>.md` with frontmatter (`name`, `description`, `tools`), wire it into `commands/deep.md`'s researcher table and cross-validation pairs, done.
- **Remove a perspective**: delete it from the table — the team lead auto-adjusts.
- **Re-prompt a perspective**: edit the corresponding `agents/researcher-*.md`. Each file is a self-contained system prompt with its own search strategy.
- **Change the synthesis style**: edit `commands/deep.md` Phase 5 — output structure, writing principles, and HTML / Notion / Markdown templates all live there.

A worked example: the bundled `/deep` ships with a 7-perspective AI-product-design preset, but you could fork it to `5-perspective hardware-startup` (Product / Hardware / Manufacturing / Regulatory / Market) in ~30 minutes.

## ⚙️ Configuration

**Model choice.** All eight agents (7 researchers + critic) default to `sonnet` for balance of quality and cost. To switch, edit the `model:` field in `agents/*.md`.

**Notion integration (optional).** If you have a Notion MCP server configured, the plugin auto-pushes the final report to your workspace. Without Notion configured, this step gracefully skips.

## 📂 Project structure

```
deep-research/
├── .claude-plugin/
│   ├── plugin.json                  # Plugin manifest
│   └── marketplace.json             # Marketplace registration
├── agents/                          # 7 researcher agents + 1 critic
│   ├── researcher-product.md
│   ├── researcher-ux.md
│   ├── researcher-tech.md
│   ├── researcher-practice.md
│   ├── researcher-academic.md
│   ├── researcher-history.md
│   ├── researcher-social.md
│   └── critic-reviewer.md           # 🟠 quality gate
├── commands/
│   └── deep.md                      # /deep command flow (7 phases)
├── examples/                        # Real research outputs
│   ├── ai-native-notes/             # Synthesized report
│   └── cli-interaction-paradigm/    # 7 per-perspective reports
├── README.md
├── README.zh-CN.md
├── CHANGELOG.md
└── LICENSE
```

## ⚠️ Known limitations

- **Single round of original research.** Critic flags problems but only triggers targeted repair on flagged findings, not a fresh round of research. If a topic genuinely deserves a second full pass, re-invoke `/deep` with a narrower scope.
- **Critic time budget**. The critic review pass adds ~3–8 minutes wall-clock. Total `/deep` time is now roughly 15–30 minutes vs. the pre-critic 10–20.

## 🛣 Roadmap

- [ ] Second-round drilling — auto-spawn focused follow-ups on the top-2 high-signal findings from round 1
- [ ] Perspective pruning — skip angles obviously irrelevant to the topic, saving tokens
- [ ] More verticals — bundled presets for hardware, B2B SaaS, consumer apps

## 🤝 Contributing

Issues, PRs, and forks all welcome. Local development:

```bash
git clone https://github.com/Hayes-Zhang/deep-research.git
cd deep-research
# Edit agents/, commands/, etc.
# Re-install to test: claude plugin uninstall deep-research && \
#                     claude plugin marketplace add . && \
#                     claude plugin install deep-research@deep-research
```

Style guide: keep researcher prompts under ~200 lines · lead any new perspective with `core question` and `search strategy` · keep each agent's output template self-contained.

## 📜 License

[MIT](./LICENSE) © Hayes Zhang

## 🙏 Credits

- Built on [Claude Code](https://docs.claude.com/en/docs/claude-code/overview), using its `Team` / `Task` / `SendMessage` primitives for real multi-agent coordination
- Synthesis approach informed by [Anthropic's multi-agent research engineering writeup](https://www.anthropic.com/engineering/built-multi-agent-research-system)
- Designed to complement — not replace — the single-agent deep-research tools from Google, OpenAI, and Perplexity, by trading raw search depth for explicit, customizable perspective coverage

---

<div align="center">
  <sub>
    Built by <a href="https://github.com/Hayes-Zhang">@Hayes-Zhang</a> · ex-ByteDance PM building AI products independently · 公众号「张无常」
  </sub>
</div>
