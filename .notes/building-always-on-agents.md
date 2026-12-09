# Building always-on agents

## 元信息
- 作者：William Hu（Anthropic），致谢 Rodrigo Olivares、Michael Segner
- 原文：https://claude.com/resources/articles/building-always-on-agents（2026-11-13，Best practices / Claude Platform，用户给的是日文版 /ja/ 链接，按英文原版翻译）
- 译文：`Building always-on agents - 双语.html`
- 抓取：curl 拿 SSR HTML，按 DOM 顺序解析，8 张配图（PNG/GIF，assets.claude.com）按原位嵌回
- 主题：常驻 agent 的五个基本组件及其组合方式，附 Claude Managed Agents 托管方案

## 核心观点

**常驻 agent 其实不一直在线。** 有状态、主动：跨会话管理上下文，无人监督地行动。底层是和其他 agent 一样的核心循环，区别在外围架构。实际大部分时间休眠，被事件唤醒做一次 run（收事件→干活→保存发生了什么），run 发生在 session（消息与工具调用记录）里，结束后再睡，无限循环。重新流行是因为模型判断力更好（懂意图、知道何时找人确认）且智能更便宜：某长跨度编码 benchmark 上 Opus 5.5 每解决任务成本比 Opus 5 低 78%（常规负载低 40%）。

**五个基本组件：事件收件箱、定时器、记忆、权限、发件箱。** 可用 Messages API / Agent SDK 自建（最灵活、自己负责最多），或用 Claude Managed Agents（beta）托管部分组件。

**事件收件箱。** 别让每个事件源直接调 agent：同时到达会启动竞争运行，崩溃会丢事件。改为所有源写入 inbox，由 worker 取。三件套：持久事件表（数据库表）+ handler（HTTP 端点）+ worker（后台服务）。跟踪状态、按源唯一 ID 去重，建议每用户一个 inbox。用户回复等延续性事件恢复已有会话，其他开新会话。最佳实践：handler 快速确认（webhook 慢了算失败），提示词注入等深度检查放运行中；inbox 是唯一可信来源，worker 中途挂了新 worker 能重试；一个 inbox 同时只一个活跃 worker，运行中新事件可推到下次、并入当前或中断重启；连发消息合批，只回一次。

**定时器。** 和 inbox 一起让 agent 主动。follow-up 是 agent 给自己定的截止（回头看回复），schedule 是固定节奏的周期任务（每日简报）。独立持久存储，与 inbox 分开（inbox 只放已可处理的事件）。定时器自己不启动运行：scheduler 定期轮询，到期的 follow-up 标完成、schedule 更新到下次，然后往 inbox 加事件并唤醒 worker。可自写服务或用 durable execution engine。

**记忆。** 独立存储，像 Claude Code auto memory 和 Messages API memory tool 那样实现为文件目录，映射到数据库/对象存储，寿命长于 worker。经验法则：只存 agent 查不回来的，别的系统已有（issue tracker）就存指针。四类：用户指令（单独文件，每次加载）；用户笔记（角色、偏好、纠正，多了拆小文件，只加载索引按需拉取）；过往消息（避免重复告知）；任务进度（每任务一个进度文件，新 run 接着干）。示例：instructions.md、index.md、reported.md 每次加载，notes/、progress/ 按需读。还可加 dreaming：回顾过去会话整理记忆、替换过时条目、发现跨运行模式。

**上下文窗口。** 系统提示词、工具定义、记忆文件是每次运行都有的开销，要精简并用 prompt caching。会话太长就 compaction 或开新会话，都丢细节，所以要持久的东西随时存记忆。

**权限是风险最大处。** run 持有用户访问权且无人值守，每次工具调用要决定自行继续、拦下或等批准。凭据存储：agent 环境外的代理给出站请求注入真实凭据，agent 不碰凭据。auto mode：分类器审查高风险操作、拦危险的，但最重要决定仍要用户审。延后工具调用：hook defer 一个调用，运行结束、会话在调用中途保存，请求展示给用户（如 MCP Apps 交互卡片），回答作为事件回 inbox 启动新 run 恢复会话；等待期间 worker 可处理其他事件。

**发件箱。** 常驻 agent 在后台干活，用户只要结果和少量细节。run 三种结束：发消息到 outbox / 判断无需发送 / 用延后调用请求许可或输入。多数只需一个直接送达的 send 工具；要控制节奏或错误恢复才需要正式 outbox（单独表 + dispatcher，类比 inbox + worker）。消息量要调：太多是噪音，太少漏事；用 eval 找平衡，先安静，再慢慢赢得注意力。

**整体循环。** 事件（用户消息、webhook、定时器）→ worker 启动 run，在新/已有会话唤醒 agent → 读记忆、在权限内行动、更新记忆 → 往 outbox 推一行，dispatcher 送达。run 可设定时器再唤醒，用户回复作为事件回 inbox。每次 run 很短，循环不停，所以感觉一直在线。

**Claude Managed Agents 托管方案。** 记忆：Anthropic 托管记忆存储（或自托管），自动同步并版本化，可设只读（处理外部内容时重要），dreaming 研究预览。有状态：大脑与双手解耦，harness、sandbox、会话日志分离，sandbox 挂了另开、harness 挂了从日志最后事件恢复。安全：vault 管凭据，permission policies 检查危险操作并支持延后调用。定时器：schedule 用 scheduled deployments（直接开会话不经 inbox）；follow-up、inbox、outbox 仍自建。
