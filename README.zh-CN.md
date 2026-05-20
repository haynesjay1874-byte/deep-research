<div align="center">

# `deep-research`

**给 Claude Code 用的 7 视角 Agent Team + 对抗性 critic。**
一个产品问题进，一份综合报告出 —— 并行调研、同行评审、可以直接拿来做决策。

<p>
  <a href="#-快速开始">快速开始</a> ·
  <a href="#-工作原理">工作原理</a> ·
  <a href="#-7-个研究员">研究员</a> ·
  <a href="#-真实产出">真实产出</a> ·
  <a href="#-定制你自己的团队">定制</a> ·
  <a href="./README.md">English</a>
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

> 市面上大多数「Deep Research」工具，本质是**一个研究员自问自答 N 轮**。
> `deep-research` 是**七个研究员围一张圆桌 + 一个不许他们撒谎的 critic** —— 每人一颗不同的脑子做研究，critic 把每条引用追溯回一手来源，team lead 综合下来的才是你拿到的报告。

## ✨ 你会得到什么

在 Claude Code 里输入 `/deep "你的产品问题"`。八个专家 agent 并行启动 —— 七个领域研究员（产品、UX、技术、最佳实践、学术、历史、社交媒体）+ 一个 🟠 **critic-reviewer**（追一手来源、识别二手转述漂移、给每个 finding 打置信度）。七个研究员做调研、critic 挑刺，再由 team lead 综合成：

- 📄 **Markdown** —— 复制粘贴到任何地方
- 🌐 **独立 HTML 报告** —— 支持暗色 / 亮色模式、响应式、可打印
- 📔 **Notion 页面** —— 自动推送到你的 workspace（可选，需要 Notion MCP）

这个插件是为**产品战略问题**设计的 —— "该不该做"、"交互怎么设计"、"这个赛道还有没有机会" —— 单一视角调研不靠谱、你需要多视角交叉验证后的确信感才敢拍板的那种问题。

## 🧠 为什么是「团队」而不是「流水线」

|                  | 单 agent Deep Research<br/>（Gemini / OpenAI / Perplexity） | `deep-research` Agent Team        |
| ---------------- | ------------------------------------------------------- | --------------------------------- |
| **推理形态**     | 一颗脑子，多次查询                                      | 七颗脑子，一次综合                |
| **覆盖度**       | 单一视角偶然发现什么就是什么                            | 七个固定维度，覆盖锁死            |
| **交叉验证**     | 无 —— 模型不会自己反对自己                              | Hub-and-spoke 同行评审            |
| **视角可定制**   | ❌                                                      | ✅ 自由添加 / 删除 / 重写 agent    |
| **输出形态**     | 对话框回复                                              | HTML + Markdown + Notion，落到本地 |
| **运行在哪**     | 他们的云                                                | 你的终端、你的文件系统             |

问 Gemini Deep Research "AI 原生笔记工具"，你拿到一篇被模型偏好塑形的散文。让 `/deep` 跑同样的题目，你拿到的是 `product` 显式做用户需求检查、`tech` 跑主流框架对比、`academic` 扫文献、`history` 拎出 Evernote 从 1.5 亿用户跌落的反面教材 —— 最后由 synthesizer 综合成一份你能直接用来做决策的报告。

## 🚀 快速开始

**前置条件**：装好 [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)。可选：配置好 [Notion MCP](https://github.com/makenotion/notion-mcp-server)，报告会自动推到 Notion。

```bash
# 1. 把这个仓库注册为 Claude Code plugin marketplace
claude plugin marketplace add Hayes-Zhang/deep-research

# 2. 安装 plugin
claude plugin install deep-research@deep-research

# 3. 启动 Claude Code，跑你的第一次调研
claude
/deep "实时语音 AI 的交互应该怎么设计？"
```

团队启动后你会看到进度通知，一份完整报告大约 10–20 分钟内落到你当前目录（具体取决于主题广度和搜索深度）。

## 🏗 工作原理

```mermaid
%%{init: {'theme':'base', 'themeVariables': {
  'fontFamily':'-apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif',
  'fontSize':'14px'
}}}%%
flowchart TB
    User([👤 你]):::user
    Lead[🎯 Team Lead]:::lead

    subgraph Research[" 7 个研究员 · 并行 "]
        direction LR
        P[🟢 产品]:::rGreen
        X[🟣 UX]:::rMagenta
        T[🔵 技术]:::rBlue
        R[🩵 最佳实践]:::rCyan
        A[🟡 学术]:::rYellow
        H[🔴 历史]:::rRed
        S[⬜ 社交]:::rWhite
        P ~~~ X ~~~ T ~~~ R ~~~ A ~~~ H ~~~ S
    end

    Critic[🟠 Critic 审稿员<br/>溯源到一手出处<br/>标 ✅ ⚠️ ❓ 可信度]:::critic
    Syn[📊 Synthesizer]:::syn

    subgraph Deliverables[" 产出 "]
        direction LR
        MD[📄 Markdown]:::out
        HTML[🌐 HTML 报告]:::out
        NOT[📔 Notion 页面]:::out
        MD ~~~ HTML ~~~ NOT
    end

    User -->|/deep 主题| Lead
    Lead ==>|并行起 7 个| Research
    Research ==>|关键发现| Critic
    Critic -.->|有问题则返修| Research
    Critic ==>|审核后的发现| Syn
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

**七阶段生命周期：**

1. **理解** —— 解析主题，太模糊就追问，拆解成 7 个视角各自的子问题
2. **启动** —— 用 Claude Code `Team` API 建团（真正的 Agent Team，不是孤立的 subagent），为每个 teammate 建一个 task，**单条消息并行起 8 个**（7 researcher + 1 critic；critic 启动后 idle 等待 review 请求）
3. **协作** —— 研究员独立调研，然后把 2–3 个关键发现通过 SendMessage 发给 team lead，由 lead 转发给**预设的关联同行**做交叉验证。配对不是随机的，是有讲究的：

   | Researcher     | 交叉验证对象                |
   | -------------- | --------------------------- |
   | `product`      | `ux`, `practice`            |
   | `ux`           | `product`, `academic`       |
   | `tech`         | `practice`, `academic`      |
   | `practice`     | `tech`, `product`           |
   | `academic`     | `ux`, `tech`                |
   | `history`      | `practice`, `social`        |
   | `social`       | `product`, `history`        |

   Hub-and-spoke 避免了全网状结构的 7×7 = 49 条广播风暴。

4. **Critic 评审** —— 7 份报告完成后，lead 让 🟠 critic 进行同行评审。critic **不做原始研究**，只审查：
   - **来源验证** —— 每个引用的 URL 是否真的存在、是一手还是二手转述
   - **二手漂移检测** —— 可疑的整数（"1.5B" vs 实际 150M）、丢失的修饰词、匿名归因（"业界共识"）、翻译漂移
   - **跨视角矛盾** —— 视角 X 主张的事实，视角 Y 是否反驳
   - **R1/R2 合规** —— 命名对象定义、AI Slop 扫描
   - **置信度标签** —— 每个 finding 标 `[High]` / `[Medium]` / `[Low]`

   critic 回一份 Issue Report，lead 把 high-severity 问题转发给原 researcher 做定向 repair（重新搜一手来源、修正数字、补 URL）。Hub-and-spoke 保留 —— critic 不直接 DM researcher。

5. **综合** —— Lead 写最终报告，把 critic 的置信度标签带入：`✅ [High]` finding 可直接断言；`⚠️ [Medium]` 保留 hedge；`❓ [Low]` 标注或省略
6. **交付** —— HTML + Markdown +（可选）Notion
7. **清理** —— 优雅关闭全部 8 个 teammate

## 🎨 团队（7 视角 + 1 critic）

每个 teammate 都是独立 agent，有自己的 system prompt。7 个做调研，第 8 个做评审。

| Agent       |    颜色      | 角色                                                              |
| ----------- | :----------: | ----------------------------------------------------------------- |
| `product`   | 🟢 green    | 用户需求、PM 视角、竞品功能、PRD 形态的产品定义                   |
| `ux`        | 🟣 magenta  | 交互模式、信息架构、可用性原则、设计系统参考                      |
| `tech`      | 🔵 blue     | 架构选型、开源实现、API 设计、性能取舍                            |
| `practice`  | 🩵 cyan     | 头部公司实际怎么做的、上线效果、设计系统落地实践                  |
| `academic`  | 🟡 yellow   | HCI 论文、AI/ML 研究、认知科学、可用性实验                        |
| `history`   | 🔴 red      | 产品形态演化、2010 年代/2000 年代的尝试经验、技术范式转移规律     |
| `social`    | ⬜ white    | Twitter/X 讨论、Reddit 帖子、Hacker News 评论、独立科技博客       |
| `critic`    | 🟠 orange   | **质量门，不做原始研究**。审查全部 7 份报告：追一手来源、识别二手漂移、找跨视角矛盾、给每个 finding 标 `[High]` / `[Medium]` / `[Low]` 置信度 |

## 📊 真实产出

[`examples/`](./examples/) 目录里有两份真实的调研产出 —— 不是凑数 demo，是 Hayes 实际做产品时跑的真实研究。

### 🧠 [AI 原生笔记工具 — 综合报告](./examples/ai-native-notes/consolidated-report.md)

> *"AI Native 不是『给笔记工具加 AI』，而是重新定义人与知识的关系 —— 从『人记录信息』变为『人与 AI 共同思考』。"*

- 引用 **60+ 个来源**
- **14 次交叉验证**（不同视角之间相互印证）
- 三大共识发现（每条都有 3+ 视角共同确认）："帮你想"而非"帮你记" · "隐形 AI"是设计第一原则 · 数据模型先于 AI 功能
- 一个反直觉的历史警告（由 `history` × `practice` 浮现）：Evernote 从 1.5 亿用户跌落的"平台化死亡陷阱"

这就是 `/deep` 会产出的报告。完整文件在仓库里，决定要不要装这个插件前不妨先打开看一眼。

### 💻 [CLI 交互范式 — 7 份分视角报告](./examples/cli-interaction-paradigm/)

> *"CLI 在 AI 时代是倒退还是进化？"*

7 份独立的 Markdown，每个研究员一份，未做综合。适合想看清"每个 agent 在被合并之前各自独立产出什么"的读者。

## 🧩 定制你自己的团队

Agent Team 模式（相对于固定流水线）的核心价值就在于：你可以自由换人。

- **加视角**：往 `agents/researcher-<你的角度>.md` 写一个新 agent（frontmatter 含 `name` / `description` / `tools`），接入 `commands/deep.md` 的研究员清单和交叉验证配对里，就这样。
- **删视角**：从清单里删掉 —— team lead 自动适配。
- **改视角**：编辑对应的 `agents/researcher-*.md`。每个文件都是一个自包含的 system prompt，含自己的搜索策略。
- **改综合风格**：编辑 `commands/deep.md` 的 Phase 5 —— 输出结构、写作原则、HTML/Notion/Markdown 模板都在那里。

举个定制例子：自带的 `/deep` 预设是 AI 产品设计场景的 7 视角，但你 fork 一份改成「硬件创业 5 视角」（产品 / 硬件 / 制造 / 合规 / 市场）大概 30 分钟就能搞定。

## ⚙️ 配置

**模型选择**。所有 8 个 agent（7 researcher + critic）默认用 `sonnet`，平衡效果和成本。修改 `agents/*.md` 的 `model:` 字段可切换。

**Notion 集成（可选）**。如果你配置了 Notion MCP server，插件会自动把最终报告推送到你的 Notion workspace。没配置 Notion 也不影响 —— 这一步会优雅跳过。

## 📂 项目结构

```
deep-research/
├── .claude-plugin/
│   ├── plugin.json                  # 插件元数据
│   └── marketplace.json             # Marketplace 注册
├── agents/                          # 7 个研究员 agent + 1 个 critic
│   ├── researcher-product.md
│   ├── researcher-ux.md
│   ├── researcher-tech.md
│   ├── researcher-practice.md
│   ├── researcher-academic.md
│   ├── researcher-history.md
│   ├── researcher-social.md
│   └── critic-reviewer.md           # 🟠 质量门
├── commands/
│   └── deep.md                      # /deep 命令主流程（7 阶段）
├── examples/                        # 真实调研产出
│   ├── ai-native-notes/             # 综合报告
│   └── cli-interaction-paradigm/    # 7 份分视角报告
├── README.md
├── README.zh-CN.md
├── CHANGELOG.md
└── LICENSE
```

## ⚠️ 已知限制

- **单轮原始研究**。critic 会标记问题，但仅触发针对性 repair（被标记的 finding），不重启完整的第二轮研究。如果主题真的值得二次全量研究，用更窄的主题再调用一次 `/deep`。
- **Critic 时间成本**。critic 评审增加约 3–8 分钟 wall-clock。`/deep` 总耗时从加 critic 前的 10–20 分钟变为 15–30 分钟。

## 🛣 Roadmap

- [ ] 二轮深挖 —— 对第一轮中 top-2 高信号发现自动起针对性的二轮 researcher
- [ ] 视角剪枝 —— 跳过对主题明显不相关的视角，省 token
- [ ] 更多垂直预设 —— 硬件 / B2B SaaS / 消费产品等场景的内置模板

## 🤝 Contributing

Issues、PR、fork 都欢迎。本地开发：

```bash
git clone https://github.com/Hayes-Zhang/deep-research.git
cd deep-research
# 编辑 agents/、commands/ 等
# 重新安装测试：claude plugin uninstall deep-research && \
#               claude plugin marketplace add . && \
#               claude plugin install deep-research@deep-research
```

**风格指南**：研究员 prompt 控制在 200 行内 · 新视角必须先写明「核心问题」和「搜索策略」· 每个 agent 的输出模板自包含、不依赖外部。

## 📜 License

[MIT](./LICENSE) © Hayes Zhang

## 🙏 Credits

- 基于 [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) 构建，使用其 `Team` / `Task` / `SendMessage` 原语实现真正的多 agent 协作
- 综合写作思路参考自 [Anthropic 多 agent 研究系统工程实践](https://www.anthropic.com/engineering/built-multi-agent-research-system)
- 设计上是对 Google / OpenAI / Perplexity 等单 agent Deep Research 工具的**补充**而非替代 —— 用「显式、可定制的视角覆盖」换「原始搜索深度」

---

<div align="center">
  <sub>
    作者 <a href="https://github.com/Hayes-Zhang">@Hayes-Zhang</a> · 前字节 PM，独立 AI 产品开发者 · 公众号「张无常」
  </sub>
</div>
