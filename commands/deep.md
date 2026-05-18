---
name: deep
description: 多视角深度研究：7 个专业视角并行调研，生成网页报告 + Markdown + Notion
arguments:
  - name: topic
    description: 研究主题
    required: true
user_invocable: true
---

# /deep — 多视角深度研究

> ⚠️ **执行模式：Agent Team（强制）**
> 本命令必须使用 Agent Team 模式执行，禁止退化为 Subagent 模式。
> - ✅ 必须调用 TeamCreate 创建团队
> - ✅ 必须使用 Task 的 team_name + name 参数生成 teammate
> - ✅ teammate 之间必须通过 SendMessage 协作
> - ❌ 禁止使用纯 Subagent（即不带 team_name 的 Task 调用）
> - ❌ 禁止跳过 TeamCreate 直接启动 researcher

你将对以下主题进行 7 个维度的深度协作研究：

**研究主题**：$ARGUMENTS

---

## 阶段 1：理解需求

首先，分析用户提供的研究主题 `$ARGUMENTS`。

- 如果主题足够明确，直接进入阶段 2
- 如果主题模糊或过于宽泛，使用 AskUserQuestion 工具追问：
  - 你具体想了解什么方面？
  - 你的研究目的是什么？（产品设计 / 技术选型 / 竞品分析 / 其他）
  - 有没有特别关注的角度？

将主题分解为适合 7 个视角分别研究的子问题。

---

## 阶段 2：创建团队 & 分配任务

### 2.1 创建研究团队

使用 `TeamCreate` 创建一个研究团队：

```
TeamCreate:
  team_name: "deep-research-{timestamp}"
  description: "多视角深度研究：[研究主题摘要]"
```

其中 `{timestamp}` 使用当前时间戳（如 `20260206-143000`），确保团队名称唯一。

**验证**：TeamCreate 调用成功后，确认团队名称已创建，再继续下一步。如果 TeamCreate 失败，停止执行并报告错误。

### 2.2 创建 7 个研究任务

使用 `TaskCreate` 为每个研究视角创建一个任务：

| # | 任务名称 | 描述 |
|---|---------|------|
| 1 | 产品设计与PM视角研究 | 从产品设计与PM角度研究 [主题] |
| 2 | 交互设计视角研究 | 从交互设计角度研究 [主题] |
| 3 | 技术方案视角研究 | 从技术方案角度研究 [主题] |
| 4 | 行业最佳实践视角研究 | 从行业最佳实践角度研究 [主题] |
| 5 | 学术研究视角研究 | 从学术研究角度研究 [主题] |
| 6 | 历史科技产品视角研究 | 从历史科技产品角度研究 [主题] |
| 7 | 社交媒体观察视角研究 | 从社交媒体观察角度研究 [主题] |

### 2.3 并行启动 7 个 researcher teammate

**重要**：必须在**一条消息**中并行发起所有 7 个 Task 调用，不要串行启动。

每个 Task 调用**必须**包含以下参数（缺一不可）：
- `subagent_type`: 插件 agent 名称（如 `"deep-research:researcher-product"`）
- `team_name`: 与 2.1 创建的团队名称**完全一致**
- `name`: teammate 名称（如 `"product"`）
- `prompt`: 研究任务描述（见下方模板）
- `model`: `sonnet`
- `mode`: `"bypassPermissions"`（加速执行，减少权限弹窗）
- `description`: 简短描述

**⚠️ 禁止事项**：
- 不得省略 `team_name` 参数（否则会退化为 Subagent，失去团队协作能力）
- 不得省略 `name` 参数（否则 teammate 无法被识别和通信）
- 不得串行启动（7 个 Task 调用必须在一条消息中并行发起）

Prompt 模板：

```
Task tool:
  subagent_type: "deep-research:researcher-product" (或对应的 agent name)
  team_name: "deep-research-{timestamp}"  # 必须与 2.1 创建的团队名完全一致
  name: "product"  # researcher 的名称，用于团队内通信
  mode: "bypassPermissions"
  prompt: |
    ## 研究任务

    **研究主题**：[用户的研究主题]

    **你的视角**：产品设计与PM（或对应视角）
    **你的名称**：product（或对应名称）
    **团队名称**：deep-research-{timestamp}

    请从你的专业视角出发，对上述主题进行深度研究。

    **工作流程**：
    1. 先用 TaskGet 读取你被分配的任务详情
    2. 用 TaskUpdate 将任务标记为 in_progress
    3. 独立调研：使用 WebSearch 搜索至少 5 个不同来源，WebFetch 深入阅读至少 3 个高价值页面
    4. 完成初步研究后，将 2-3 个最关键的发现通过 SendMessage 发送给 team lead
       - 先读取 ~/.claude/teams/{团队名称}/config.json 获取 team lead 的名称
       - 使用 SendMessage: type="message", recipient="{team-lead-name}", content=你的发现
    5. 如果收到 team lead 转发的其他视角发现，从你的专业视角进行交叉评估和补充
    6. 按照你的输出格式模板生成完整报告
    7. 用 TaskUpdate 将任务标记为 completed
    8. 确保每个来源都附带 URL
    9. 诚实评估你的置信度

    **搜索建议**：[根据主题给出具体的搜索关键词建议]

  description: "[视角名称]视角研究"
  model: sonnet
```

### 7 个 Researcher 清单

| # | Agent Name | Teammate Name | 视角 | 颜色 |
|---|-----------|---------------|------|------|
| 1 | deep-research:researcher-product | product | 产品设计与PM | 🟢 |
| 2 | deep-research:researcher-ux | ux | 交互设计 | 🟣 |
| 3 | deep-research:researcher-tech | tech | 技术方案 | 🔵 |
| 4 | deep-research:researcher-practice | practice | 行业最佳实践 | 🩵 |
| 5 | deep-research:researcher-academic | academic | 学术研究 | 🟡 |
| 6 | deep-research:researcher-history | history | 历史科技产品 | 🔴 |
| 7 | deep-research:researcher-social | social | 社交媒体与科技观察 | ⬜ |

### 2.4 分配任务

使用 `TaskUpdate` 将每个任务分配给对应的 researcher：

```
TaskUpdate: { taskId: "1", owner: "product" }
TaskUpdate: { taskId: "2", owner: "ux" }
TaskUpdate: { taskId: "3", owner: "tech" }
TaskUpdate: { taskId: "4", owner: "practice" }
TaskUpdate: { taskId: "5", owner: "academic" }
TaskUpdate: { taskId: "6", owner: "history" }
TaskUpdate: { taskId: "7", owner: "social" }
```

---

## 阶段 3：协作研究（Hub-and-Spoke 模式）

> **自检**：如果你在阶段 2 没有调用 TeamCreate，请立即停止并从阶段 2.1 重新开始。
> Agent Team 的标志是：你能通过 SendMessage 与 researcher 通信，他们也能主动给你发消息。
> 如果你只是用 Task 启动了 subagent 并等待返回结果，那就是错误的 Subagent 模式。

作为 Team Lead，你的协作职责：

### 3.1 接收关键发现

各 researcher 完成初步研究后，会通过 SendMessage 向你（team lead）发送 2-3 个关键发现。

### 3.2 交叉验证转发

收到关键发现后，根据预设的 researcher 关联关系，将发现转发给相关 researcher 进行交叉验证：

| Researcher | 自然关联 | 转发逻辑 |
|---|---|---|
| product | ux, practice | 产品发现 → 转发给 UX 评估体验、Practice 验证可行性 |
| ux | product, academic | UX 发现 → 转发给 Product 评估需求、Academic 查证研究 |
| tech | practice, academic | 技术发现 → 转发给 Practice 验证实际采用、Academic 查理论 |
| practice | tech, product | 实践发现 → 转发给 Tech 评估技术细节、Product 评估产品价值 |
| academic | ux, tech | 学术发现 → 转发给 UX 评估设计应用、Tech 评估技术可行 |
| history | practice, social | 历史发现 → 转发给 Practice 对比现状、Social 查舆论印证 |
| social | product, history | 社交发现 → 转发给 Product 评估需求信号、History 对比历史 |

**转发示例**：

```
SendMessage:
  type: "message"
  recipient: "practice"
  content: |
    来自 tech 视角的关键发现需要你验证：
    1. [tech 的发现内容]
    请从行业最佳实践的角度评估：这个技术方案是否有公司实际采用？效果如何？
  summary: "转发 tech 发现给 practice 交叉验证"
```

### 3.3 等待研究完成

通过 TaskList 定期检查所有研究任务的完成状态。当所有 7 个任务都标记为 completed 时，进入阶段 4。

**注意**：researcher idle 是正常现象，不要急于催促。如果某个 researcher 长时间没有完成，可以发送消息询问进度。

---

## 阶段 4：综合分析

基于 7 份研究报告和协作过程中产生的交叉验证结果，进行综合分析：

1. **交叉验证**：多个视角共同提到的发现，可信度更高；特别关注协作阶段中经过交叉验证确认的发现
2. **识别矛盾**：不同视角之间的矛盾观点，需要特别标注
3. **发现盲区**：所有视角都没覆盖到的重要方面
4. **提炼洞见**：跨视角的深层洞察，特别是在协作中产生的新发现

---

## 阶段 5：交付报告（三种格式）

综合分析完成后，**必须**按以下三种格式交付报告：

### 5.1 在对话中输出 Markdown 报告

直接在对话中以 Markdown 格式输出完整综合报告（供用户即时阅读）。

报告结构模板：

```markdown
# 📋 综合研究报告：[主题]

> 本报告由 7 个专业视角的 AI 研究员协作调研后综合生成

## 执行摘要
[2-3 段总结核心发现和结论]

## 关键发现
[标注每个发现的支撑视角，如 🟢🔵🩵 表示产品、技术、最佳实践三个视角共同支持]
[标注 ✅ 表示经过交叉验证确认的发现]

## 多维度分析
### What — 是什么 / Why — 为什么重要 / So What — 意味着什么 / What Next — 下一步建议

## 各视角要点汇总（表格）

## 观点交叉分析
### 共识 / 分歧 / 盲区

## 结论与建议

## 来源列表
```

### 5.2 生成 HTML 网页报告

使用 `Write` 工具将报告写为一个**独立的、可直接在浏览器打开的 HTML 文件**。

**文件路径**：`~/Projects/content/[主题简称]/deep-research-[主题简称]-[日期].html`

**HTML 报告要求**：
- **单文件、零依赖**：所有 CSS 内联，无需外部资源，直接双击打开
- **视觉设计**：使用现代、专业的排版设计，参考学术期刊/咨询报告风格
  - 清晰的标题层级和目录导航
  - 卡片式布局展示各视角要点
  - 视角颜色编码（🟢🟣🔵🩵🟡🔴⬜ 对应的实际颜色）
  - 来源链接可点击跳转
  - 数据表格排版美观
- **响应式**：适配桌面和移动设备阅读
- **可打印**：提供 `@media print` 样式，方便打印/导出 PDF
- **暗色/亮色模式**：支持 `prefers-color-scheme` 自动切换
- **目录导航**：页面顶部提供可点击的章节目录
- **页面顶部信息**：主题名称、研究日期、7 个视角的来源统计

### 5.3 生成 Markdown 纯文本文件

使用 `Write` 工具将完整报告保存为 `.md` 文件，方便复制粘贴到其他平台。

**文件路径**：`~/Projects/content/[主题简称]/deep-research-[主题简称]-[日期].md`

### 5.4 推送到 Notion

使用 Notion MCP 将报告推送到用户的 Notion 工作空间，方便在线阅读和分享。

**步骤**：

1. **读取已生成的 Markdown 文件内容**：使用 `Read` 工具读取 `~/Projects/content/[主题简称]/deep-research-[主题简称]-[日期].md` 的内容

2. **适配 Notion Markdown 格式**：对内容做以下调整：
   - 移除报告标题行（Notion 页面的 title 属性会作为标题显示，不需要内容里重复）
   - 将 `#####` 和 `######` 标题降为 `####`（Notion 最多支持 4 级标题）
   - 在报告开头添加目录导航：`<table_of_contents/>`
   - 保留所有链接、表格、代码块等原有格式

3. **创建 Notion 页面**：使用 `mcp__notion__notion-create-pages` 工具，**不指定 parent**（创建为工作空间级私有页面，用户可自行整理位置）：

```
mcp__notion__notion-create-pages:
  pages:
    - properties:
        title: "📋 深度研究：[完整研究主题] — [日期]"
      content: |
        <table_of_contents/>

        [适配后的 Markdown 报告内容]
```

4. **记录 Notion 页面信息**：记下返回的页面 URL，在下一步告知用户

**注意事项**：
- 如果 Notion MCP 调用失败（如未连接、权限不足），不要阻塞整个流程，跳过此步骤并在最终通知中说明
- Notion 页面内容不要包含 HTML 报告的样式代码，使用纯 Markdown + Notion 增强语法即可

### 5.5 告知用户文件位置

报告交付后，明确告知用户：

```
📄 报告已生成：
1. 🌐 网页版：~/Projects/content/[主题简称]/deep-research-[主题简称]-[日期].html（双击浏览器打开）
2. 📝 Markdown 版：~/Projects/content/[主题简称]/deep-research-[主题简称]-[日期].md（方便复制粘贴）
3. 📔 Notion 版：[Notion 页面 URL]（在线阅读和分享）
```

如果 Notion 推送失败，则只显示前两项，并附上失败原因提示。

---

## 阶段 6：清理团队

### 6.1 关闭团队

文件交付后，执行以下清理步骤：

1. **关闭所有 researcher**：在**一条消息**中对所有 7 个 researcher 并行发送 shutdown_request

```
# 必须在一条消息中并行发送以下 7 个 SendMessage 调用：
SendMessage: { type: "shutdown_request", recipient: "product", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "ux", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "tech", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "practice", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "academic", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "history", content: "研究完成，感谢你的贡献。" }
SendMessage: { type: "shutdown_request", recipient: "social", content: "研究完成，感谢你的贡献。" }
```

2. **等待所有 researcher 确认关闭**

3. **删除团队**：使用 `TeamDelete` 清理团队资源

---

## 注意事项

- 保持客观中立，综合报告不应偏向任何单一视角
- 明确标注信息的可信度和来源
- 对不确定的信息使用"可能"、"据报道"等限定词
- 综合报告的长度应该控制在合理范围，避免简单堆砌 7 份报告
- 最终报告使用中文，但技术术语保留英文原文
- 协作通信采用 hub-and-spoke 模式，避免广播风暴（7 个 agent 互相广播 = 49 条消息）
- Researcher idle 是正常状态，不需要特别处理
