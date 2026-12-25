# How I use Claude Code to build apps

## 元信息
- 作者：Addy Osmani（Anthropic，Claude Code @anthropicai）
- 原文：https://x.com/addyosmani/status/2132737146096353512（X 长文，发布于 2026-12-15）
- 译文：`How I use Claude Code to build apps - 双语.html`
- 体裁：长文（112 个内容块、11 个小标题、17 张配图 + 1 段视频 + 封面）

## 核心观点

- **引子**：作者用 Claude Code 做了圣诞单板滑雪游戏 Shred The Halls（Clawd 主角，浏览器内可玩），以此为例讲 10 条技巧；适用终端 / 桌面、本地 / 云端。
- **TL;DR**：大胆要整个构建 → 给 Claude 自我验证的手段（跑应用 / 记录视频）→ 卡住时问「它缺了什么」并补上。

### 1. 大胆一点，要整个 build
- 大多数人只要了 Claude 能力的一小部分；别为四个选手、三种模式、三公里赛道来回 50 次，一段话描述「玩起来的感觉」即可，不提框架和物理引擎。
- 描述感觉与优先级（大跳时慢到半速、镜头拉远、音乐变闷），Claude 能自己做出这类小决定；10 年老代码库同样适用（结账慢在低端 Android 上、不改支付 API 压到 2 秒）。
- 要「录屏 / 预告片」：Claude 必须真的用应用才能录出来（预告片用真实物理与渲染器）。
- 要求「再提升 5–10 倍」；写不出第一段就让它访谈你，答不上的问题最值得先想清。

### 2. 跟一个 Claude 对话，让它指挥其他 Claude
- Claude project = 与 coordinator 的长对话，coordinator 把任务分派给各 thread（每个是完整 Claude Code 会话，默认在独立云机器上），读报告并随时回你。
- 可以更「乱」：跑几次发现雪崩卡顿、极光太暗、烟花掉帧，全塞一条 prompt，coordinator 判断交给哪个 thread。
- 项目 instructions 规定何时打断你（易撤回就自己拍板；改存档格式 / 合并先问；同文件改动放同一 thread）。
- 终端单会话模拟 orchestrator：让每个任务交给独立 git worktree 的后台 subagent。

### 3. 把应用造成 Claude 也能用（最重要的一条）
- seeded randomness、可单步时钟、autopilot → Claude 能把任意选手放任意位置、停在任意帧，不渲染就能 10 秒跑 36 趟（约 1 小时滑雪）。
- 建好 seeded 数据库、测试用户、直达冷门状态的链接；桌面端 Browser 面板验证，终端 `/verify`。
- 建 `.claude/skills/verify` skill：怎么启动应用、选选手、跳到 Santa's Leap；提交前跑。
- 设 goal（`/goal`）：第二个模型每轮检查、不达标打回；要 Claude 打印证据；定义不能变的东西（否则最容易让比赛变成谁也赢不了）；别让它碰测试。
- 「完成的每一局都要计入成绩」的 goal 试玩法。

### 4. 在 artifact 里做决定
- 计划说不出镜头 3.4 米还是 7 米，踩上板五分钟就知道；碰到品味问题就要 artifact（终端 / 桌面发布的私有链接实时页面）。
- 有些 artifact 长期随构建自动更新，有些一次性用完即扔；Felix Rieseberg 重做网站用 25 个原型 + 变体、约 60 个 thread、多在手机上完成。
- 新应用先要可点击的 UX 页面，改满意再让 Claude 造真的。

### 5. 让 subagents 争论
- 不需要 agent 组织架构图；单 agent 常常足够（全文 playtest 无 subagent）。
- 支线任务给完整上下文（`/subtask`；`/fork` 复制对话到新会话）。
- 审查只给极少信息（新 subagent 让应用坏掉；发现按 V 切 Wide 后菜单仍显示 "Chase camera" 的 bug）；`/code-review`；别无限循环（自家 PR 曾一夜 50 多轮，三轮无果就重新考虑方案）。
- 大扫荡给一小片：「Use a workflow」让 Claude 写脚本调度；只输出能复现的发现（否则下午都在核实似是而非的 bug 报告）。

### 6. 用 TLA+ 审状态机
- 某些 bug 只在特定事件顺序出现；TLA+ 穷举状态顺序；Boris Cherny 用 Lean 对 Claude Agent SDK 跑出 16 个 bug 修复 PR。
- 实例：完成一局到保存成绩之间有 3 秒庆祝，暂停并按 Restart 会删成绩（496,682 分结果个人最佳 0），一行修复；36 次测试没发现因 autopilot 从不急躁。
- 顺序问题用 TLA+，全输入性质用 Lean；测试的是代码的模型，要读规则、要求复现。
- 不想学 TLA+ 就用 property tests（fast-check / Hypothesis），断言如「完成的每一局都计入成绩」。

### 7. 合上笔记本
- 预告片 17 镜头 1,400 帧，没人需要在旁边看；playtest 全在云端。
- 云会话合上笔记本也跑，手机在任何地方回复；电脑不休眠也能离开本地开发；连上机器后同一项目两环境共用（VPN / 模拟器触控验证可指定本地）。
- 离开前保护 main 分支、配 auto mode；云端 thread 不应用仓库 hooks / 权限规则 → CI 加强制检查、少共享密钥；本地可给不可撤回操作加 deny rules（auto mode 之前检查）。

### 8. 把本地会话当收件箱
- 无 GPU 云会话一帧 1–3 秒，截图够但看不出雪崩是否流畅 → 本地跑。
- `claude agents` 看后台会话列表；新任务自动进新 worktree；桌面端可读 / 发消息给其他本地会话（问「哪些会话需要我？ghost rider 和 rival pace 改动会冲突吗？」），Option 点击分屏。
- 本地提效：`.worktreeinclude` 列 `.env`；每 worktree 独立端口 + 数据库；`worktree.baseRef` 设 `"head"`；`/ship` 收尾前台会话（建 PR、审查、扛 CI）。有风险的和会被效仿的模式仍要人读 / 看证据验证。

### 9. 让它自己 compact
- 1M token 模型约 400k 自动摘要，保持默认；摘要有损但大体无碍 → 问新会话能否凭磁盘内容续上。
- 意外测试：新会话只有游戏文件没对话，几分钟就能滑；但恢复不了「为什么」（存档键 `clawdmus` 不能改名）。
- 根 `CLAUDE.md` 每次 compaction 重载 → 写 NOTES.md（目标、决定与原因、失败、下一步）+ 不要改存档键。
- `claude.md` 备注帮云端 / 周一回来；防搞乱用 `/btw` 问支线、`/rewind` 撤跑偏；`/compact` 告诉它下一步留什么。跑得太偏就丢掉重开，写清学到的，用更好的第一段。

### 10. 让 Claude 搭你的工作环境
- 想要额外功能就 describe it → 要一个 mod（终端与桌面可用）；例：Blast Radius（危险命令前暂停并展示影响）、Token Weather（上下文窗口天气预报）。
- 重复多次 → 自动化：同一问题纠正两次写 lint 规则；bug 漏网就问哪项检查本该抓住 → 加检查；重复发同一 prompt → 定时任务（`/schedule`，如每晚滑雪巡逻，发现问题就开 PR）。
- 没修对时把缺的补进 prompt；新模型发布跑 `/doctor prompt-audit` 删旧指令。

### 今晚就试试
- 挑一件一直拖着的大任务；给它一段话讲解，要 demo 视频，去睡觉；第二天早上想第二条消息该是什么，再问 Claude 本来需要什么才能自己走到那一步。
