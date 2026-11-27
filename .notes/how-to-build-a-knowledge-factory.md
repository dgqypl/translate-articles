# How to build a knowledge factory

## 元信息
- 作者：Harrison Chase（@hwchase17，LangChain CEO）
- 原文：https://x.com/hwchase17/status/2124181216719151585（X Article，2026-11-21）
- 译文：`How to build a knowledge factory - 双语.html`
- 抓取：api.fxtwitter.com，article 为 Draft.js blocks 结构，封面 + 3 张配图按 atomic 块位置嵌回
- 主题：让 AI 在公司里真正有用，缺的是知识；用「知识工厂」收集、整理、维护知识交给 agent

## 核心观点

**缺的不是模型，是知识。** 让 AI 为公司所用，缺的不是更好的模型，也不只是更多上下文，而是公司如何运转、做事标准、数据在哪怎么取这些知识。高效员工脑子里有，但往往默会、隐性、零散。知识工厂（knowledge factory）= 收集、整理、维护这些知识并交给 agent 的系统。LangChain 内部 GTM agent、content studio agent 由它驱动；LangSmith Engine 为每个 agent 各维护一个。

**上下文 vs 知识。** 上下文 = agent 干活时手头可用的东西；知识 = 可复用的理解（指标含义、该信哪个源、某情况怎么处理）。知识是上下文的一种，但不应是唯一的；已可靠存储的其他数据直接给 agent 即可。

**从软件工厂到知识工厂。** 软件工厂：最好的工程师别亲手写软件，去搭让所有人高效开发的系统，写代码交给 agent。一般知识工作（做 PPT、发布视频、outbound）也走同一条路，资源应投到建知识及其工厂上。

**三类知识。** ① Skills（怎么干活）：流程、说明、脚本，常口口相传没写下，要写下来；② 领域知识（业务怎么运转）：不常过时，关于人/产品/竞品，有写但量大常不全或错；③ 数据访问指南（去哪拿最新信息）：先有好数据策略（Snowflake、Databricks），权威来源完整及时就不必另存副本，只需维护「什么数据在哪、怎么查」。

**工厂三部件。** 别手工维护（浩大工程）。① 让 agent 标记缺失知识：干活时找不到或发现错，给它一个工具报告问题、可选建议更新；② 策展 agent（curator agent）：使用知识的 agent 擅长标记但不该自己修，一心完成自己目标的 agent 去改会让知识杂乱矛盾；应由后台定期运行的策展 agent 更新，能访问原始数据源（Notion、Slack）、agent trace（把用法固化成 skill）和被标记的问题；③ 存储：某种意义最不重要（GitHub skill 格式、Notion 单文件、LangSmith Context Hub 的 OKF 格式、Neo4j 知识图谱都行），另一意义最少探索；行业在「程序性记忆」上收敛到 skill，语义记忆标准未定（OKF？），别定太死。

**端到端例子：营收报告。** 基础上下文 = BigQuery、Salesforce 里的原始营收数。知识 = GitHub 里的报告风格 skill + 公司 wiki 里的 ARR 算法 + Context Hub 里访问原始数据的 skill。agent 发现 BigQuery 列改名，当场找对列并用工具标记；财务负责人实时协作改格式、要求用新页眉；当夜策展 agent 看到标记、查 trace 发现这段来回，更新相关 skill。

**结语。** 不是先把一切写成文档再让 agent 开工，而是搭一个「干活暴露缺口、补缺口改善未来工作」的系统。从一个反复出现的 workflow 入手，看 agent 卡在哪，打通闭环。
