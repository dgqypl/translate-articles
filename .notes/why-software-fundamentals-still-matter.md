# Why Software Fundamentals Still Matter

## 元信息
- 作者：Matt Pocock（Total TypeScript / AI Hero）
- 原文：https://gitnation.com/contents/why-software-fundamentals-still-matter（React Advanced 2026 演讲视频，约 31 分钟，2026-10-23；正式演讲约 20 分钟 + 问答）
- 译文：`Why Software Fundamentals Still Matter - 双语.html`
- 抓取：GitNation 页面暂无文字稿（"available later"）；视频是 Vimeo 1240622445，从 `player.vimeo.com/video/<id>`（带 Referer gitnation.com + 浏览器 UA）页面里的 `text_tracks` 拿到英文自动字幕 VTT。`/config` 端点直接请求会被拒
- 主题：code is cheap 是错的，代码是 agent 的首要 prompt。软件工厂除了油门还要三个刹车

## 核心观点

1. **代码并不廉价。** 代码是 agent 的首要 prompt 和工作环境，健康代码库把 agent 约束在少数路径上，产出更好，所以基本功和 React 知识杠杆更高。
2. **软件工厂 = 油门 + 刹车。** 油门是 bug 报告、需求、工单等自动触发 agent 的来源；只有油门会变成 slop cannon。刹车提升质量，反而更快。目标 stop the slop，人工审阅是瓶颈。
3. **刹车一：自动检查（确定性，花 CPU 不花 token，尽量叠）。** lint 开到最满（Oxlint、React Doctor、React Compiler 规则、自定义规则），agent 受益于摩擦、设计空间收窄。测试最重要但会撒谎，CI 绿≠可合并。三类坏测试：同义反复（`expect(LIMIT).toBe(280)`，Opus 5 爱写）、对结构过于敏感（读源文件查按钮顺序）、不可能失败（mock 不符现实，`useAudioBoost` stub 掉 AudioContext）。附审测试套件 prompt。
4. **让检查难钻空子靠代码库设计。** Ousterhout 深模块（小接口大实现，如 `JSON.parse`），测试只能走接口，结构敏感测试变少；agent 默认写浅模块全 export。React 组合性导致 state 散落，集中到 reducer/状态机获得局部性，纯函数无需浏览器可测。skill：improve codebase architecture（aihero.dev/skills），出 HTML 建议清单，events-in effects-out。
5. **刹车二：自动审阅（预防）。** 别把编码规范交给实现者：实现 agent 要探索、实现、调试，已超载；审阅 subagent 干净上下文只看 diff（《记忆碎片》比喻），欠载，适合落实规范。实现做 red/green，审阅做 refactor。规范别写 `AGENTS.md`（每会话加载会被忽略），写 `codingstandards.md` 给 code review 读。别外包给 BugBot / CodeRabbit，规则要来自你见过 agent 反复犯的错。
6. **刹车三：人工审阅（杠杆最高）。** 既审代码也审生产代码的系统；同一条 PR 评论别写两遍，上推成自动检查/审阅规则，良性循环。skill：retro。
7. **引导词（leading words）。** 用领域术语压缩规范：optimistic updates、virtualize the list、每个 widget 包 error boundary。agent 会在思考过程沿用这些词。React 词汇量的价值所在。附 prompt：翻团队 GitHub PR 评论提炼检查与规范建议。
8. **问答：AI 审 AI 够可信吗？** 关键是影响范围（blast radius）。单向门（金融、医疗、安全攸关）必须人审；双向门（易回滚）可让 agent 自动合并；PR skill 判断门类型；好设计把单向门变双向门（字段先 deprecate 别删）。
9. **问答：retro 怎么用。** 对 agent 会话复盘，成功的运行也能挖出问题；看检查/审阅、工具经济性（tool economy）、仓库导航；读 trace 太痛苦交给 agent。
10. **问答：初级工程师。** Ousterhout 战术 vs 战略；agent 是战术龙卷风（tactical tornado）。初级先写个人软件，再负责大块内部工具/平台服务少量内部用户，犯错代价小，练战略思维，再碰生产应用。
11. **问答：AI 会扼杀创新吗？** 不会，写代码人力成本骤降：TS 移植 Go 花两年，Theo 几周移植 Rust；内置形式化验证的 AI 语言（字幕作 Bean/Beam）；新术语来自交流（loop/prompt/context engineering）。
