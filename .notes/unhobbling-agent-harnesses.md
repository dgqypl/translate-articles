# Unhobbling agent harnesses

## 元信息
- 作者：Lance Martin（Anthropic）
- 原文：https://claude.dev/blog/unhobbling-agent-harnesses/（claude.dev Blog，Playbooks 分类，发布于 2026-12-08，约 8 分钟）
- 译文：`Unhobbling agent harnesses - 双语.html`
- 体裁：指南长文（4 个 h2 + 若干 h3，10 张图：4 段动画视频 + 6 张 PNG 图表，3 个命令代码块）
- 关联：`.notes/new-rules-of-context-engineering-claude-5.md`（系统提示词砍 80% 同一事件）

## 核心观点

### 总纲
- Harness 要在「加结构」（规定性指令，修补模型局限/已观察到的失败）与「别挡 Claude 的路」之间平衡。
- 结构的「恰到好处」区间（goldilocks zone）随模型变：新模型曲线峰值更高且出现在更少结构处，旧 harness 会过度约束新模型。
- claude-api skill 提供 harness-audit 和 prompt-audit 两条命令找出并修掉反模式。
- 实验平台：玩具级客服工单（support-desk）benchmark，模型 Opus 5.5。

### 一、给 Claude 已不存在的短板打补丁
- **验证仪式**：早期模型不检查就宣称完成，于是加「double-check your work」。Opus 5 起会主动自查，文档已建议删除。实验：退款/升级后再查一次订单 → 成本 +23%，性能无提升。
- **冗余审查步骤**：Opus 4.5 做游戏制作器时每个构建阶段后加评估者 agent；Opus 4.6 改为只在最终做一次完工检查。现在用 Claude Code 的 `/goal` 或 Managed Agents（beta）动态 workflow 做最终检查。实验：每次工具调用都审 → 成本 +89%，准确率不变。
- **推理脚手架**：内置 thinking 之前用 `<brainstorm>` 标签、think 工具；Claude 4 起有 interleaved thinking；Opus 5.5 下要求写出推理过程甚至可能导致请求被拒。

### 二、告诉 Claude 该怎么解决问题
- **固定流程指导**：Opus 4.5 需要把长构建拆成 sprint；Claude Code 用规则防删文件。Opus 5 / Fable 5 时 Claude Code 删掉 80%+ 系统提示词无可测损失——判断权从提示词交给 Claude。例：「默认不写注释」改为「匹配周边代码的注释密度、命名、惯用写法」。
- 费马大定理（FLT）形式化：第一次 agent 迷失项目 → 加 Prove2Me 平台组织拆分跟踪，约 Fable 5.1 级内部模型完成证明；后来换成 git + SQL 数据库等通用工具，早期 Fable 5.2 自己决定团队协调方式，更快完成、输出 token 只用三分之一。1000 agent 团队 30 小时 36,612 写 / 311,734 读，notes 表最忙。
- **窄工具**：帮弱模型易发现动作（如消息工具），但作者事先定死能力 → 成为天花板。强模型更会用通用工具（简单接口 + 广泛用途）。FLT 用共享 SQL 库代替消息工具，Claude 自建公告/分配/笔记/子任务/完成表。
- **校准失当的 subagent**：预定义角色 + 强制委派。Claude 已会自己管上下文、自己委派；企业部署中单 agent + skill 常胜专家 subagent 团队。实验：强制把查证交给专家（而非仅提供）→ 成本 +55%，专家查了 Claude 还会再查。

### 三、隐藏或扭曲资源信号
- Claude 需要知道有多少时间、能花多少、该多卖力。
- **过小 token 预算**：token 用量因模型而异；Opus 4.8 及更早 thinking 默认关，Opus 5.5 始终开。实验：12 张工单一个班次给 6,000 token 并显示倒计时（未强制），快见底时 Claude 停下写交接笔记却无人接手，后五张只解决 41% vs 40,000 token 时 100%。
- **没有时间感**：有超时却不显示已用时间 → 开始做不完的工作，或有时间却不检查就停。Opus 5.5 对显示的已用时间高度敏感，管理 subagent 时可据此调节节奏、并行更多 subagent。
- **强调词（booster）**：IMPORTANT/MUST/CRITICAL 曾用于逼出 effort；现在是次要、未校准的 effort 信号，应改用 effort 参数。实验：「每张工单格外小心」→ 额外查退款历史，成本 +11%。

### 四、加结构与减结构：总体指导
- 验证：按清晰完成标准检查成品；把具体失败反馈回去并限制重试；避免冗余验证指令和中间审查。
- Effort：用 effort 参数；避免强调词和脚本化推理；浮于表面先调高 effort 再加指令。
- 流程：给目标、原因、完成标准；除非顺序/完整性重要否则不规定步骤；删过时规则；保留的规则说明何时适用、为何。
- 工具：通用简单接口（shell、SQL）；避免重叠单一用途工具；保留强制边界或经测试有用的窄工具。
- 多 agent：告诉何时值得委派；避免强制委派；按每部分所需上下文切分；避免固定角色（如照搬组织架构图）。
- 资源与坚持：展示真实时间与 token 限额；说清快完成还���用足资源；提前停时点名要避免的停止类型但保留审批；避免过小限额但保留硬限额兜底。

### 落地
- Claude Code：`claude update` 后会话中 `/doctor prompt-audit`（审 CLAUDE.md、skills）。
- 自建 harness（Claude Platform）：`/claude-api prompt-audit`（提示词、工具描述、skill）、`/claude-api harness-audit`（harness 代码）。
- 植入 8 种反模式（5 提示词 + 3 harness）逐个审计：成本 -23%（2.23¢ → 1.72¢），准确率 +0.8 点（99.1% → 99.9%）；自己植入，仅示意。
- 前后跑 eval 比较得分和成本；指导范围外的问题让 Claude 告诉你。
- 无人值守运行给 Claude 一个报告任务/环境问题的工具（缺文件、凭据失效、工具静默失败）；harness-audit 会建议加，并把保存的报告当证据。
- 指导和 goldilocks 区间随模型能力变化，命令持续更新。
