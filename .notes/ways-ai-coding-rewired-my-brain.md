# 9 Ways AI Coding Has Rewired My Brain

## 元信息
- 作者：Matt Pocock（AI Hero / Total TypeScript）
- 原文：https://www.aihero.dev/ways-ai-coding-has-rewired-my-brain（视频，约 7 分 50 秒）
- 译文：`9 Ways AI Coding Has Rewired My Brain - 双语.html`
- 抓取：页面 Next.js RSC payload 内嵌官方 transcript（`"transcript":"$62"` → `62:T<hex长度>,` 段），无需 ASR；视频是 Mux（muxPlaybackId）
- 主题：作者几个月来 100% 用 AI 写代码后，工作习惯的九点变化

## 核心观点

1. **多想集成测试。** 抬高测试边界、扩大测试范围，才能放心让 AFK agent 无人值守干活。例：讲课用的 CLI 依赖 Git 历史，原以为要 GitHub 才能测，其实能本地测；写 PRD 描述端到端测试的用户故事，加 builder 搭临时 git 环境，之后整个上午只描述需求，agent 每次改动都跑端到端测试。
2. **pre-commit hook、CI、强类型制造的摩擦是好事。** 反馈循环给 agent 真实世界的上下文，纳入 agent 视野的越多越好。
3. **AI 做 UI 很吃力。** 一次生成全新（greenfield）UI 可以，在已有（brownfield）UI 上迭代难。对策：敲定 PRD 前大胆做原型，让 LLM 出五个方案放临时路由，在原型上迭代不碰真代码，定稿后 agent 拿原型当参照 AFK 实现。
4. **AI 对软件架构没有品味。** 作者在做 improve codebase architecture skill，找加深模块的机会。坏代码库 = 许多浅模块 + 大接口；好代码库 = 少数大模块 + 简单接口（接口 = 模块导出物/调用方式）。
5. **深的灰盒模块。** 小接口大实现的模块好测，围着盒子边界测即可。应对认知债：拆成几个（或几十个）大模块，在边界及集成处测，实现交给 AI。「灰盒」= 能看但不该看。
6. **安利 Effect.ts。** services 是一等概念，就是接口简单的深模块；TS 后端强推。
7. **元编程：定义自己的流程。** 想让 agent AFK，就得把开发者流程写清。写功能流程简单（测试→功能→跑测试和类型→提交），还要想 triage issue、清理 backlog、排优先级怎么委派，保留控制权、交出体力活。
8. **别往仓库塞文档。** 计划、ADR 都写成 Markdown 塞进仓库，LLM 搜啥都撞到计划目录；文档腐烂（doc rot）= 代码与文档背离，LLM 不知信谁，常读了文档就不读真代码。更好：让 AI 在 explore 阶段即时生成自己的文档，永不过时。
9. **认知负担高得多。** 灰盒模块救了他：测试通过、审测试、粗扫确认没作弊即可。他大多不并行；四五个项目同时并行跑会很棘手。
