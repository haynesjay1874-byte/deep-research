# Deep Research — Multi-Perspective AI Research Plugin for Claude Code

> 7 specialized AI researchers working in parallel, cross-validating findings across product, UX, tech, industry practice, academic, historical, and social media perspectives.

**[中文说明](#中文说明)**

## What is this?

Deep Research is a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that orchestrates **7 AI research agents** to investigate any topic from multiple professional perspectives simultaneously. Instead of getting a single-perspective answer, you get a comprehensive, cross-validated research report.

### The 7 Perspectives

| # | Perspective | Focus Areas |
|---|-------------|-------------|
| 🟢 | **Product & PM** | User needs, competitive analysis, PMF validation, product strategy |
| 🟣 | **UX & Interaction Design** | Interaction patterns, information architecture, usability principles |
| 🔵 | **Technical Architecture** | Tech stack choices, API design, open-source implementations |
| 🔷 | **Industry Best Practices** | How top companies do it, design systems, real-world iterations |
| 🟡 | **Academic Research** | HCI papers, AI/ML research, cognitive science, user behavior studies |
| 🔴 | **Historical Analysis** | Product evolution patterns, historical lessons, paradigm shifts |
| ⬜ | **Social Media & Community** | Twitter/X discussions, Reddit threads, Hacker News commentary |

## Architecture

```
                        ┌─────────────┐
                        │  Team Lead  │
                        │ (Orchestrator)│
                        └──────┬──────┘
                               │
              Hub-and-Spoke Communication
                               │
        ┌──────┬──────┬───────┼───────┬──────┬──────┐
        │      │      │       │       │      │      │
      ┌─┴─┐ ┌─┴─┐ ┌──┴──┐ ┌─┴─┐ ┌──┴──┐ ┌─┴─┐ ┌─┴─┐
      │ 🟢 │ │ 🟣 │ │ 🔵  │ │ 🔷 │ │ 🟡  │ │ 🔴 │ │ ⬜ │
      │Pro.│ │UX  │ │Tech │ │Pra.│ │Aca. │ │His.│ │Soc.│
      └─┬─┘ └─┬─┘ └──┬──┘ └─┬─┘ └──┬──┘ └─┬─┘ └─┬─┘
        │      │      │      │      │      │      │
        └──────┴──────┴──────┴──────┴──────┴──────┘
                    Cross-validation links
```

**Key design decisions:**
- **Hub-and-Spoke** messaging (not broadcast) — avoids N×N message explosion
- **Predefined cross-validation pairs** — each researcher knows which peers to consult
- **Parallel execution** — all 7 agents launch simultaneously in a single message
- **Agent Team mode** — uses Claude Code's TeamCreate/SendMessage for real collaboration, not just parallel subagents

### Cross-Validation Map

```
product  ←→  ux, practice
ux       ←→  product, academic
tech     ←→  practice, academic
practice ←→  tech, product
academic ←→  ux, tech
history  ←→  practice, social
social   ←→  product, history
```

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed and configured

### Install from source

```bash
# Clone the repository
git clone https://github.com/Hayes-Zhang/deep-research.git

# Install as a Claude Code plugin
claude plugin add ./deep-research
```

## Usage

```bash
# Start a research session
claude

# Then use the /deep command
/deep "AI agent product design patterns"
/deep "real-time voice conversation UX"
/deep "comparison of RAG vs fine-tuning for enterprise"
```

### What happens

1. **Understand** — Parses your topic, asks clarifying questions if needed
2. **Deploy** — Creates an Agent Team with 7 specialized researchers
3. **Research** — All 7 agents search the web independently, then cross-validate findings
4. **Synthesize** — Team lead aggregates insights, resolves contradictions, identifies blind spots
5. **Deliver** — Outputs reports in 3 formats:
   - Markdown (in conversation)
   - Standalone HTML file (dark/light mode, responsive, printable)
   - Notion page (optional, requires Notion MCP)
6. **Cleanup** — Gracefully shuts down all agents and deletes the team

## Output

The final report includes:

- **Executive Summary** — 2-3 paragraph overview
- **Key Findings** — Cross-validated discoveries marked with supporting perspectives (e.g., 🟢🔵🔷)
- **Multi-dimensional Analysis** — What / Why / So What / What Next
- **Perspective Summary Table** — Side-by-side comparison of all 7 viewpoints
- **Cross-analysis** — Consensus, disagreements, and blind spots
- **Source List** — All references with URLs

### Example Reports

The [`examples/`](./examples/) directory contains real research outputs:

- **[CLI Interaction Paradigm](./examples/cli-interaction-paradigm/)** — 7 individual perspective reports investigating "Is CLI a regression or evolution in the AI era?" Shows what each agent produces independently.
- **[AI-Native Notes Design](./examples/ai-native-notes/)** — A consolidated synthesis report on "How should AI-native note-taking tools be designed?" Shows the final cross-validated output with 60+ sources and 14 cross-validations across perspectives.

**Highlight from the AI-Native Notes report** — 7 perspectives reached consensus on a key insight:

> AI Native is not "adding AI to a note-taking tool" — it's redefining the relationship between humans and knowledge, from "humans record information" to "humans and AI think together."

Each finding is tagged with supporting perspectives (e.g., 🟢🔵🔷) and cross-validation status (✅), so you can see exactly how multi-perspective collaboration produces higher-confidence conclusions.

## Configuration

### Model

All researcher agents default to `sonnet` for cost efficiency. You can modify the `model` field in each agent file under `agents/` to use a different model.

### Notion Integration (Optional)

The plugin can push reports to Notion if you have a Notion MCP server configured. If not available, it gracefully skips this step — no setup required.

## Project Structure

```
deep-research/
├── .claude-plugin/
│   └── plugin.json                        # Plugin metadata
├── agents/                                # 7 researcher agent definitions
│   ├── researcher-product.md
│   ├── researcher-ux.md
│   ├── researcher-tech.md
│   ├── researcher-practice.md
│   ├── researcher-academic.md
│   ├── researcher-history.md
│   └── researcher-social.md
├── commands/
│   └── deep.md                            # Main /deep command workflow
├── examples/                              # Real research outputs
│   ├── cli-interaction-paradigm/          # 7 individual perspective reports
│   │   ├── product-perspective.md
│   │   ├── ux-perspective.md
│   │   ├── tech-perspective.md
│   │   ├── practice-perspective.md
│   │   ├── academic-research-perspective.md
│   │   ├── history-perspective.md
│   │   └── social-media-perspective.md
│   └── ai-native-notes/                  # Consolidated synthesis report
│       └── consolidated-report.md
├── README.md
└── LICENSE
```

## Customization

### Adding a new perspective

1. Create a new agent file in `agents/` following the existing pattern
2. Add the agent to the researcher list in `commands/deep.md`
3. Define its cross-validation pairs

### Modifying search strategies

Each agent file contains a "Search Strategy" section with recommended sources. Edit these to focus on different domains or regions.

## License

[MIT](./LICENSE)

---

# 中文说明

## 这是什么？

Deep Research 是一个 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 插件，它会同时启动 **7 个 AI 研究员**，从不同专业视角并行调研任何主题。不是给你一个单一视角的回答，而是一份多维度交叉验证的深度研究报告。

### 7 个研究视角

| 视角 | 关注领域 |
|------|---------|
| 🟢 产品设计与PM | 用户需求、竞品分析、PMF 验证、产品策略 |
| 🟣 交互设计 | 交互模式、信息架构、可用性原则、设计系统 |
| 🔵 技术方案 | 技术选型、API 设计、开源实现、性能考量 |
| 🔷 行业最佳实践 | 头部公司做法、设计系统实践、产品迭代过程 |
| 🟡 学术研究 | HCI 论文、AI/ML 研究、认知科学、用户行为实验 |
| 🔴 历史科技产品 | 产品形态演化、失败教训、技术范式转移规律 |
| ⬜ 社交媒体观察 | Twitter/X 讨论、Reddit 社区、Hacker News 评论 |

## 安装

```bash
# 克隆仓库
git clone https://github.com/Hayes-Zhang/deep-research.git

# 安装为 Claude Code 插件
claude plugin add ./deep-research
```

## 使用

```bash
# 启动 Claude Code
claude

# 使用 /deep 命令
/deep "AI agent 产品设计模式"
/deep "实时语音对话交互设计"
/deep "RAG vs 微调在企业场景的对比"
```

## 核心设计

- **Hub-and-Spoke 通信**：避免 7×7=49 条消息的广播风暴
- **预设交叉验证对**：每个研究员知道该和谁交叉验证
- **并行执行**：7 个 agent 在一条消息中同时启动
- **Agent Team 模式**：使用 Claude Code 的 TeamCreate/SendMessage 实现真正的团队协作

## 输出格式

- **Markdown** — 直接在对话中展示
- **HTML 网页** — 独立文件，支持暗色/亮色模式、响应式、可打印
- **Notion 页面** — 可选，需要配置 Notion MCP

## 示例报告

[`examples/`](./examples/) 目录包含真实的研究产出：

- **[CLI 交互范式研究](./examples/cli-interaction-paradigm/)** — 7 份独立视角报告，研究"CLI 在 AI 时代是倒退还是进化？"
- **[AI Native 笔记设计](./examples/ai-native-notes/)** — 一份综合报告，研究"AI 原生的笔记/创作工具应该怎么设计？"，60+ 来源、14 次交叉验证

**AI Native 笔记报告的亮点** — 7 个视角达成的核心共识：

> AI Native 不是"给笔记工具加 AI"，而是重新定义人与知识的关系——从"人记录信息"变为"人与 AI 共同思考"。

## 自定义

- 修改 `agents/` 下的文件可以调整各视角的搜索策略和分析维度
- 修改 `commands/deep.md` 可以调整整体工作流程
- 添加新的 agent 文件即可扩展新的研究视角

## 协议

[MIT](./LICENSE)
