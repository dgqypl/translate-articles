# Poteto on shipping 1,000's of PRs a month at SpaceX

## 元信息
- 嘉宾：Lauren Tan（网名 potato / poteto），pstack 作者，就职于 Cursor（片中称 "SpaceX AI"）
- 主持：Matt Pocock
- 来源：YouTube 直播访谈（约 65 分钟），本库存的是**视频中文整理版**（口语转录 + 总结，非逐句双语字幕）
- 原视频 URL：https://www.youtube.com/live/MN9dGgmLyso
- 本地文件：`Poteto 谈一个月交付上千 PR（pstack）- 中文整理.html`
- 主题：如何从"微观管理 1 个 agent"进化到"睡觉时上千 agent 自行交付 PR"——核心不是更强模型，而是环境 + 验证 + 信任的工程化

## 核心观点

**信任阶梯（trust ladder）**
- 越信任 agent 越能放手、越能规模化。爬梯子的关键动作是让 agent 能自验证，把人这个"肉身代理（meat proxy）"从回路里拿掉。
- Lauren 的起点：Meta React 团队倦怠后做副业，发现自己耗在微观管理单 agent 上；项目成了 pstack 雏形（开源 GitHub potatonodle，含 skill + brain 目录）。加入 Cursor 先优化卡顿的 agents window，再次撞上"自己是瓶颈"。

**验证是第一 skill**
- 给 agent 配"手和眼"：能跑代码、像真人用、能 debug / 取 trace / 快照。没有验证就没有真正的 loop。
- 这是她入职后做的第一个 skill，也是真正开始爬信任阶梯的那一步。有了 rubric + loop 就能 hill climbing（爬山式持续改进）。如今每个 app 都有自动维护的验证 skill，成了团队关键基础设施。

**确定性 vs 非确定性**
- 把 skill 里机械、确定的部分抽成 CLI / 脚本（调 Playwright + Chrome DevTools 协议），只给 agent 留需判断的部分。CLI 对 skill 隐藏信息、让 skill 小巧，所有 agent 共享同一块，省上下文也省速度。
- 迁移靠 codemod / 爬 AST 机械变换，而非让 agent 现想。

**把易错点焊进环境**
- 好 codebase = 易改而不出乱子，靠大量护栏把 agent/人约束在窄路径。内部框架 Dune（类内部版 Next.js）+ 严 lint + 约定式 feature 目录，让坏代码"写不出来"。Grokbot 初版是 8 个上万行上帝文件，被迫拆小。
- 类比 TypeScript 的 type narrowing：收窄可能性空间。方法论：观察 agent 如何失败，每个错就想"怎么变成一条 lint 规则、从根上杜绝"。

**一个月 2500 PR：内外循环 + 协调者 agent**
- 内循环 = agent 朝意图写码（快照会过时）；外循环 = Slack / Linear / X / 邮件里的 bug 与需求。用连接器（Grokbot）把外部上下文自动喂给内循环（Cursor Projects），"给上下文，别控制（context not control）"。
- Cursor Projects 提供云端协调者 agent（chief of staff / 执行主厨）：自己不干活，委派编排监督子 agent。一批相似 issue 聚在一起看能看清真正问题层级、避免重复劳动。
- 大量 PR 是"园艺（gardening）"维护，不是新功能。用缓冲队列（扫到问题先追加进文档、隔几天再看）而非即时修，逼自己看大局。

**规模化审查 + 趁睡觉合并**
- 抽样而非逐个尝；发现多个 agent 犯同样错就去改环境而非单个 agent。
- "关灯工厂（dark factory）"：开 full autopilot，为每个 PR spawn 一批验证者 agent 做 fuzzing（真跑、真点、找回归），自修到可合并。很烧 token 但可调。验证 + 环境是让她敢让 agent 自行合并、早上才看提交历史的底气。
- 与 Karpathy 式 vibe coding 相反：代码和环境是核心，garbage in garbage out。

**单向门 vs 双向门**
- 能否让 agent 自行合并取决于领域可验证性。软件大多可验证；高风险不可验证场景仍是开放难题。看好把编程与证明结合的 agent 原生语言（如 Bend；对比 Lean / TLA+）。

**skill 观**
- skill 就是"流程变成的语言"（markdown / 英文），没有魔法，可随意组合；但人人该磨自己的刀。
- 从自己过去的会话记录（transcript）里挖流程、提炼成 lint 规则或 skill（pstack 的 recall skill 即此）。新模型下 skill 可删掉实现细节、只留 workflow，越来越小。
