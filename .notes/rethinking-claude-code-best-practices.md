# Rethinking Claude Code best practices

## 元信息
- 作者：Lydia Hallie（Anthropic，claude.dev Blog，Playbooks 分类）
- 原文：https://claude.dev/blog/rethinking-claude-code-best-practices/（发布于 2026-12-16，约 38 分钟）
- 译文：`Rethinking Claude Code best practices - 双语.html`
- 体裁：指南长文（11 个 h2 + 16 个 h3，12 段动画视频，9 张表，14 个提示词块，12 个代码块）
- 主旨：最佳实践从「写提示词」转向「配你的环境」——长跨度会话要跑得安全、不跑偏、最后产出能通过你自己验证的代码
- 关联：`.notes/how-the-claude-code-team-does-code-review.md`、`.notes/our-prs-doubled-every-45-days.md`、`.notes/unhobbling-agent-harnesses.md`、`.notes/new-rules-of-context-engineering-claude-5.md`、`.notes/claude-code-best-practices` 系列

## 核心观点

### 总纲
- 今年最佳实践重心从 prompt 移到 setup。模型会自己理解意图、连跑数小时，所以要让长跨度会话安全运行、最终代码通过你自己的验证。
- 核心框架：我们在回路里做的四件事——**引导（steering）、批准（approving）、检查（checking）、编排（orchestrating）**——每退出一步，就由别的东西接手：**模型、harness（Claude Code 本身）、或环境（笔记本 / sandbox / 云机器）**。
- 全文 4 部分；文末有可直接粘贴让 Claude 一次性配好整套环境的提示词。

### 1. 引导：删掉不必要的指令（Steering）
- 新模型（Opus 5.5+）理解力强多了。CLAUDE.md 里的 IMPORTANT、NEVER DO THIS、全大写、一步步指令、过时修复、代码描述都该删——加压反而可能适得其反、让模型跑偏。
- `/doctor prompt-audit` 对照当前模型检查 CLAUDE.md 与 skills，找出不再需要的东西；换模型时重跑。
- CLAUDE.md 只留「代码里看不到的」：未直接引用的旧数据源、运行测试的确切命令。保留的规则要写 why；never/always 不能靠模型，要做成 deny rule / hook / CI 检查。
- `/context` 看 CLAUDE.md 占了多少空间。

### 2. 批准：让 auto mode 接管，用 deny rule + sandbox 兜底（Approving）
- **auto mode**（八月起默认）：对几乎所有非读写项目文件的操作跑一个 classifier（第二个模型）。放行测试、装锁文件里的依赖；默认拦 force push、`git reset --hard`；连续拦 3 次（或累计 20 次）会问人。
- 研究（8 月）：1,053 名付费测试者中只有约 14% 的人抓到植入的明显危险命令；auto mode 拦下 89%。但它仍依赖模型、仍有风险——生产基础设施改动仍要人看。
- **allow rule**：以前点「Yes, and don't ask again」存下来的。`/permissions` 查看并清理；`Bash(git push *)` 也会匹配 `git push --force`。
- **autoMode 设置**：`environment` / `allow` / `soft_deny` / `hard_deny`，用自己的话告诉 classifier 信任哪些 repo、bucket、域名；放 `~/.claude/settings.json`，保留 `"$defaults"`。`/auto-mode-setup` 写初版，`claude auto-mode critique` 找歧义/冗余。
- **deny rule**：匹配时 classifier 根本看不到。判断标准只有一个问题：**如果 Claude 搞错一次，你能收回来吗？** 写进 `.claude/settings.json`（repo 根目录启动才生效）。
  - Bash 规则只看命令文本：`Bash(git checkout -- *)` 拦不住 `git checkout .` 或 `sh -c '...'`。
  - 用 `git ls-files --others --ignored --exclude-standard --directory` 找被忽略的密钥文件；主目录密钥规则放自己的配置。
  - `Read(/.env)` 只覆盖根目录；`cat .env*`、`source .env`、`grep -r` 能绕；mod 甚至可能压过 deny rule。
- **sandbox**：deny rule 看不到命令运行后干什么（依赖、Claude 自己写的脚本能读 `.env`、SSH 密钥）。`/sandbox` 开；OS 强制限制可读文件、可写目录、可访问 host；`Read(~/.ssh/**)` 规则在 OS 层也生效。
  - 配置：`sandbox.enabled`、`allowUnsandboxedCommands: false`（严格模式）、`failIfUnavailable: true`、`autoAllowBashIfSandboxed: false`、`credentials.envVars`。
  - 不是安全边界；默认仍能读机器大部分；部分桌面会话不拦 SSH 密钥；repo 自己的 `.claude/settings.json` 可放宽或关掉 sandbox。
  - Linux/WSL2 要装 `bubblewrap` + `socat`；原生 Windows 没有 sandbox。用 `touch ../hello.txt` 验证是否生效。

### 3. 检查：加 Claude 必须通过的检查（Checking）
- **云端会话（cloud session）**：sandbox 只覆盖 shell 命令；Claude 文件工具、MCP、hooks 都在外面。云会话在独立机器 + 全新仓库副本上跑，无 `.env`、SSH 密钥、GitHub token（默认后加），关笔记本也继续跑。
  - cloud environment 四设置：网络访问（None/Limited/Full）、setup script、环境变量、network secrets（请求离开机器后加 key）。
  - `claude --cloud`；浏览器里设 Auto 模式；`/remote-env` 选环境。
  - 离开机器的东西不可撤销：密钥最小 scope、保护默认分支、私有代码取消 Allow package managers 只列必要域名。
- **先写测试**：让 Claude 把「完成」写成 acceptance tests（像用户一样验结果），比最后 review 整个改动短；`Edit(/tests/acceptance/**)` 加 deny，防止改测试凑通过。适合的测试：端到端、属性（property）、差分（differential）。`/verify` 让 Claude 真跑应用点一遍。
- **hook 跑检查**：prompt 上的「说完成并要求输出」+ `/goal` 仍不是保证，长会话 compaction 后会丢指令。用 hooks（Claude Code 在特定时点跑的脚本）。
  - Stop hook：退出码 0 放行，2 打回（stderr 给 Claude 看），1 或其他被当成 hook 坏了。
  - `scripts/check.sh` + `on-stop.sh` 模板；只在云端会话跑（`CLAUDE_CODE_REMOTE=true`）；三次失败后放弃，避免检查永远不过把会话占死。
  - 保留最后的 `echo`；hook 十分钟超时，可加 `timeout`。
- **同一 CI 跑每个 PR**：auto-fix 自动修 CI 失败 / review 评论；CODEOWNERS 保护决定通过与否的文件；分支规则要求 PR + CI job + code owner review；deploy key 挪到 Git environment。

### 4. 检查（续）与审阅：让 Claude 先 review 每个 PR
- CI 只抓写了检查的东西 → 每个 PR 先由全新 Claude 会话 review（fresh context），另有 agent 小组复核 bug。
- `REVIEW.md` 写清什么重要：失败含义、要文件+行号证据、模式要说明、跳过 CI 已查的、nit 上限 5 条（不然一夜 50 轮 review）。
- 分级 review：小改动（文档/文案）无人 review；普通产品改动一人；最高风险两人。作者不能自己选级别 → 风险路径写进 CODEOWNERS。
- PR 拆三件事：全新 agent 找问题、写代码的 agent 修问题、规则决定能否合并（避免写代码的 agent 审自己）。
- `/ship`：本机跑完改动后开 PR、`/code-review`、处理回来的失败/冲突/评论；`/steward` 值班；团队用 Claude Ship（Code Review + PR Steward beta + Claude Approvals beta，Approvals 先用 observe 模式）。
- 定期把反复出现的 bug 变成规则（`gh pr` 翻最近 50 个已合并 PR）。

### 5. 编排：让一个会话去启动其他会话（Orchestrating）
- **main session = orchestrator**（Projects 里叫 coordinator），为每个任务开一个 **thread**：默认云端独立机器跑、完成回报、持续盯 PR；主会话只看报告。
- 写一次项目指令（怎么算完成、什么不能碰、什么时候要问），之后只说要做的事 + 代码里看不到的信息。
- 云端 thread 不读仓库 `.claude/settings.json`：deny rules 和 hooks 不生效；CLAUDE.md、auto mode 有；skills 通常有；PR 上的 CI 必须有。
- 从时间表/事件起会话：`/schedule`、Claude Tag（Slack thread）；scheduled task 仍 research preview。
- 模型分设（主会话 vs thread）；thread 默认 Opus；并发上限只是请求不是设置。

### 结尾
- 旧最佳实践都还在，只是挪了位置：引导→模型，批准→auto mode，说不→deny rules + 环境，检查→测试/hooks/CI/全新 reviewer，启动会话→你或主会话。
- 给 Claude 大任务并让它跑：把检查和 CI 设成「不通过什么都不能合并」，把环境设成「只能拿到任务需要的东西」；看它在哪还卡住/需要你，那就是下一个要交出去的。
- 文末大提示词：从仓库根目录粘贴进 Claude Code，检查现状、补齐缺口、逐步提问、在新分支改、在全新 clone 里演示、列出你接下来要做什么。
