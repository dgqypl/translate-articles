# How the Claude Code team does code review

## 元信息
- 作者：Addy Osmani、Morgan Westlee Lunt、Qing Wang（Anthropic）
- 原文：https://claude.dev/blog/solving-code-review-at-anthropic/（claude.dev Blog，Engineering，发布于 2026-10-15）
- 译文：`How the Claude Code team does code review - 双语.html`
- 体裁：长文（11 个小节，4 张内联 SVG 图 FIG A–D，1 张 PNG 示意图，1 张风险分级表）
- 关系：是《Our PRs doubled every 45 days》（`.notes/our-prs-doubled-every-45-days.md`）的前一篇，那篇开头提到的「10 月那篇」就是本文

## 核心观点

### 背景与目标
- Claude 写了 Claude Code 约 90% 的代码。6–9 月合并 PR 翻倍多，回滚比例降 40% 以上。
- 没取消 review，而是把大部分「读代码」交给机器，围绕人的时间和注意力优化，重投入「撤销错误又快又容易」。
- Anthropic monorepo 每日落地改动：5 月约 2,500 → 9 月 30,000+。
- Code review 两项工作：交付前发现修复问题；团队共享上下文与代码库理解。
- 「有没有人读过代码」是不精确的替代指标；真正问题是「这个改动可能出什么错，哪种检查（自动/人工）最适合抓它」。
- Review 从路尽头的关卡变成持续进行，像边写边跑的拼写检查。

### 稀缺资源：人的时间和注意力
- 人的时间 = 花在 review 上 + 花在修烂代码搞坏的东西上；前者省下转移到后者等于没省。
- 目标：大多数 PR 合并时最多一人在回路中（可以是作者），回滚和事故不增加。
- 指标：每 PR 人工批准数（中位数、P95）、人工评论数、PR 等人时长；回滚率和事故率是护栏。

### 七层（FIG A 一个改动的一生 / FIG B 层层把关而非一道关卡）
1. **PR 之前就验证**：给 Claude 能跑的东西（测试、构建、对比设计稿的截图），要它展示输出别说「搞定了」；subagent 全新上下文 review diff。内部 skill：找 bug、精简 diff、端到端检查。Boris Cherny：给 Claude 验证手段是最重要的事，结果好 2–3 倍。
   - 自动 reviewer 反复标同一问题 → 从源头修：skill、lint 规则、指令文件。
   - `CLAUDE.md`：项目是什么（栈、约定、目标、非目标），每次 review 都加载，保持简短指向其他文档；reviewer 也标违反约定或让其中某行过时的改动。
   - `REVIEW.md`：code owner 写，告诉 reviewer 什么最重要；好的都很短：说明失败长什么样（文档=内容不实，配置=路由错）、给 nit 设上限、列跳过路径、要文件+行号作证据别凭名字猜、总结以数字开头、无事可修就直说。
2. **每个 PR 都有 AI review**：对照整个仓库和 PR 意图读 diff；bug 修复找根因。Code Review 已在 Team/Enterprise GA，`/code-review` 本地轻量版。研究预览后实质性意见的内部 PR 比例 16% → 54%；>1000 行多有发现项，小 PR 多干净。Quick / Standard / Deep 三档。
   - 多 agent 并行找 bug → 另一组投票，够多认定才发；纯风格/诊断/清理丢弃（A/B 测过）；按严重程度排序，标 Important / Nit / Pre-existing（不是本 PR 引入的不算作者锅）。
   - 每个发现项必须回应：修掉或写理由关闭；agent 常通宵接手修复。
3. **能阻断的安全 review**：有未关闭的 bug/安全发现项就不能合并；后续 commit 修好自动清除；开源 GitHub Action 或 `/security-review`。
4. **能阻断的自动检查**：lint、类型、各平台测试、构建；CLI PR 几十项检查；PR 模板问怎么测、怎么撤销，Claude 可填但由提出者签字。
5. **按风险分级的人工批准**：低（文档、文案、仅内部、flag 后增量）→ 自动全绿后无需人；中（普通产品改动 + 缓存/自动更新器/系统提示词等敏感区）→ 一人；高 → 两人。
   - 由改动定等级不由作者：classifier 定等级，第二个 classifier 判断是否仍需再加一人；owner 标敏感的内容和所有 CI workflow 文件始终要人。
   - 只有受信任名单作者能走轻量路径；agent 批准永不算人的批准。
   - 谁发 prompt 谁负责：指挥 agent 的人算必需 reviewer 之一。
   - 批准只覆盖特定 commit：agent push 或手动解冲突的 merge 后需重新批准。
6. **合并队列 + flag + 渐进发布**：merge queue 在应用改动后的 main 上重跑；新行为先 flag 给员工；`latest` 先于 `stable`。
7. **快速发现快速回滚**：flag 不部署即关；每周 on-call；事故复盘问「本该哪层抓住」。尚无数字异动时自动收紧批准的熔断器，工程师希望零人工合并扩大前先建。同事：放慢降低错误率主要因为什么都做少了；宁可更快发现修复。

### 让 reviewer 变更好（FIG C 事故就是 eval / FIG D 会收敛的 review）
- **每次事故成为 eval**：收集引发事故的 PR + fix-forward + 回滚，熟悉代码的工程师确认 bug 及位置，reviewer 每天跑。
- **用人对评论的处理衡量噪音**：分为修了 / 说错了 / 有意为之 / 无关紧要；在已知干净的 PR 上跑，统计诱导有害改动的次数。优先级：先抓真 bug，再减 review 轮数。
- agent 作者噪音代价更高：人几秒打发 nit，agent 会去修 → 又一个 commit 又一轮 review。
- **review 必须收敛**：一个 CLI PR 一夜 50+ 轮。git blame 发现约 59% 被标的是第一轮就存在的代码——每轮多挖几个老 bug 而非新 bug。默认多轮是自己加剧的。
- 改动：三轮上限后请作者重新考虑方案；前几轮后只 review 新 diff；标出一类 bug 让作者修所有实例；不重复已发发现项。review agent 每晚扫现有代码。
- FIG D 数据：一轮 review+修复即通过 65% → 78%；需 5 轮以上 8.9% → 1.5%；平均通过所需 review 2.08 → 1.32。

### 人仍在回路中
- 决定要不要做（方向、品味、范围；有团队对外部改动保留人工 review 问「该不该做」）；review 高风险代码（计费、自动更新器、CI workflow）；review 会被照搬的架构；看证据（说不出检查会漏什么就要真 review）；为结果负责。

### 团队共享上下文
- 没正式流程；没人装着完整心智模型也不需要。想懂哪块就让 Claude 针对那一块写 explainer，几分钟、反映当下代码；有人让 Claude 做小 artifact 可视化讲解。
- 比逐行读琐碎 diff 强：一行文案改动教不了什么，即将改的模块讲解教很多。默认公开 Slack 频道工作的文化。

### 谁落地谁负责
- 小中改动出问题通常自己修。护栏：改动小、一切可逆（flag/回滚/分阶段发布几分钟撤销）、影响范围定门槛、遥测+内部使用快速暴露回归、不是追责（你上下文最多，复盘看系统）。
- 责任共享：公开频道任何人可看、接话题、派 Claude 补缺口；开放性 = 不给每行设关卡还保持高质量。

### 改变方向
- agent 让开启成本低，有些工作不该落地；频道里有人问为什么/指出旧决定/建议更简单路线 → 作者关闭或重塑 PR。代码写得快，关掉不觉得是损失；诀窍是早在讨论串提方向，别在完成的 PR 上留阻断评论。

### 如何采用（清单）
- PR 前：可运行检查写进短 `CLAUDE.md` + 跑格式化/linter 的 hook；本地 `/code-review` `/security-review` 或全新上下文 subagent；加 `REVIEW.md` 收纳重复意见。
- 每个 PR：必需 CI，PR 模板加「测试」「风险」「如何回滚」；先一个仓库上 AI reviewer 调几周 `REVIEW.md` 再推广；自动安全 review + 合并前所有讨论串解决；review 力度匹配风险；轮数上限，后续只审新 diff。
- 批准：风险等级写下来、由改动定、从严开始有证据再放宽；轻量路径只给信任作者；CODEOWNERS + 分支保护守住认证/计费/CI 与发布 workflow/安装程序；机器人批准不替代人；新 commit 作废批准。
- 合并后：merge queue、feature flag、先内部、分阶段发布、一步回滚；事故和回滚做成 eval 集，prompt/工具/模型变就重打分；衡量人的时间，回滚率事故率当护栏。

### 方向
- Code Review 产品发的是发现项不是批准，批准仍是人的决定；自家仓库更进一步让 owner 决定哪些低风险改动只凭自动检查合并（见后续《Our PRs doubled》）。
- review 漏了就问模型眼前缺了什么，修进 `CLAUDE.md`、skill 或新检查。目标：每改动更少人力，回滚不增加。
