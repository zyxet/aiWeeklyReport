# AI 开源周报 - 2026-W51

> **生成时间**: 2026-12-18 (Friday) 17:00 Asia/Shanghai / 09:00 UTC
> **覆盖周期**: 2026-12-08 ~ 2026-12-18
> **数据来源**: 周三开源短名单（7 项目）+ 周四论文短名单（8 篇）
> **本周结构**: 🔥 重磅推荐 × 2 · 工具框架类 × 3 · 模型与算法类 × 2 · 论文-开源映射表 × 1
> **本周主题**: **Agent 基础设施栈成型 + 自治 Agent 的攻与防**——推理运行时、并行编排、规则 harness、结构方法论、生成式 UI、训练环境同周到位；自主渗透系统与 Rogue-Agent 防御论文构成攻防镜像

---

## 本周概览

| # | 项目 | 分类 | 一句话 | 本周最大变化 |
|---|------|------|--------|--------------|
| 1 | Niko1221/Strata | 🔥 重磅推荐 | 消费级 12GB 显卡跑 125B MoE 的本地推理引擎 | ⭐ ~64k，周增 +6.7k，ossradar LLM 工具类周榜 #1 |
| 2 | BaaRai/ARTEX | 🔥 重磅推荐 | 证据链完备的自托管 AI 自主渗透测试系统 | 近两周 +9.1k；v0.7.2（12/15）发布，12/17 仍在提交 |
| 3 | thesysdev/openui | 工具框架 | 生成式 UI 开放标准（OpenUI Lang 流式 DSL） | 12/8 GitHub Trending #2（单日 +1,182），⭐ 23.4k |
| 4 | stablyai/orca | 工具框架 | 桌面端多 Agent 并行编排 ADE | ⭐ ~176k；⚠️ 周三候选池 15.1k 数据失真，深度扫描已修正 |
| 5 | RinDig/icm-architect | 模型与算法 | 文件夹结构即 Agent 架构（ICM 方法论） | 周增 +4.4k 至 ~12k，arXiv 2603.16021 学术背书 |
| 6 | HKUDS/Game-Anything | 模型与算法 | 万物皆可游戏的 Agent 原生学习平台 | 12/6 首发，12 天破 6k（48h 即 2900） |
| 7 | PromptPartner/agentsmith | 工具框架 | 证据驱动（Proof before done）的通用 Agent Harness | 早期阶段（~255⭐），12/16 起进入候选池视野 |

**本周趋势一句话**：开源社区正在为自治 Agent 补齐操作系统的每一层——推理运行时（Strata）、并行编排（orca）、规则与证据 harness（agentsmith）、结构方法论（icm-architect）、生成式 UI 标准（openui）、训练环境（Game-Anything）同周到位；而 ARTEX 与 Rogue-AI 防御论文的同周出现，宣告 Agent 治理成为 2027 年之前的必答题。

---

## 论文-开源映射表

| 论文 | arXiv | 分类 | 对应开源项目 / 共振说明 |
|------|-------|------|--------------------------|
| Nex N3-266B-Base Technical Report | 2612.19608 | A（论文+官方代码） | 流水线级数据监督 + 完整开源 514B token 验证管线；与 Strata「本地可审查运行时」精神共振——**可审查性成为基础设施标准** |
| Yimao: Goal-Centered Agents | 2612.19732 | A（论文+官方代码） | 目标-执行分离架构（88.9h 零干预）；与 icm-architect（结构承载编排）、orca（编排层）主题共振——**可靠性靠架构不靠 prompt** |
| OpenSauce（机器人技能迁移） | 2612.17072 | A（论文+官方代码） | 显式技能迁移（成本降 100x）；与 Game-Anything 的 GymEnv 训练 API 共振——**从权重迁移到技能/环境迁移** |
| Reliability for Analytics Agents | 2612.19310 | C（代码待确认） | 指标图谱单点真源（变更编辑 96 处→1 处）；与 agentsmith 的单一规则手册（AGENTS.md）同构 |
| R3Trace: 证据归因 | 2612.18709 | A（MIT + 桌面应用） | **与 agentsmith 构成本周最强主题共振**：证据归因/Proof before done/可审查管线三线收敛——Agent 输出必须有可检查的证据链 |
| Lento 1.0（实时机器人 Agent） | 2612.18627 | C（开放权重，代码待确认） | 0.89s 端侧延迟；与 Strata 共振——**端侧/本地推理基础设施成熟** |
| MCP-Web: 前端状态即工具 | 2612.19621 | A（论文+官方代码） | 与 openui 共振——UI 层与 Agent 工具链的互操作双向打通 |
| Containing Rogue AI Swarms | 2612.18956 | C（代码待确认） | **与 ARTEX 构成攻防镜像**：同一周，自治攻击系统（32k⭐）与 Rogue Agent 群体防御研究同时出现 |

**本周最强联动**：**ARTEX × Containing Rogue AI Swarms**——前者把 planner-worker 自治渗透做到证据链完备（每个 finding 绑定原始请求/响应流量），后者在模拟靶场量化防御者 Agent 将攻击者控制时间从 45% 压到 4%。进攻与防御共享同一套多 Agent 架构，这意味着**治理不再是可选的安全增强，而是自治 Agent 落地的前置条件**。FBI FLASH + CERT-EU 对 ARTEX 的预警与学术界的防御研究互为镜像，是 2026 年末最值得记录的一个信号。

---

## 🔥 重磅推荐

### 1. Niko1221/Strata — 消费级硬件本地大模型推理引擎

| 维度 | 内容 |
|------|------|
| **仓库** | [Niko1221/Strata](https://github.com/Niko1221/Strata) |
| **语言/许可证** | C++ / MIT |
| **实时数据** | ⭐ ~64.3k（ossradar 12/8: 56k；第三方榜单 12/12: 62.8k；候选池 12/14 核验 ~64.3k）· 周增 +6.7k · ossradar LLM 工具类周榜 #1 |

**这是什么**：在 RTX 5070 12GB 消费级显卡上跑 Qwen3.8-Flash-Next（125B MoE）的本地推理引擎，Q2_0 量化下 94 tok/s 输出、2,650 tok/s 读 prompt。一键安装（Windows/Linux/Mac），localhost 提供 OpenAI + Anthropic 兼容 API，已接入 Claude Code / Codex / OpenClaw——本地大模型正式接入主流编码 Agent 工作流。

**为什么重要**：它把"本地推理"从玩具推进到生产可用。核心技术是围绕 MoE 稀疏性做三级存储分层：ExpertCache（VRAM LRU 缓存高频专家）→ 系统内存（PCIe 异步 DMA 零拷贝）→ NVMe SSD（冷分片），配合 Predictive Sparse Routing 预测路由预取掩盖传输延迟，叠加 MTP 推测解码（1.6-1.8x）与 QSA 稀疏注意力（最长 262K 上下文）。9 月 24 日创建，不到三个月冲到 64k 星，是本年度本地推理赛道最陡的增长曲线。

**本周变化**：v0.2.26（12/4）发布后热度不减，ossradar 周榜持续 #1；生态出现 mach10x/strata 等针对性 fork（面向 PolyStrata 多模型并行）。社区开始讨论 Qwen4 day-one 支持。

**⚠️ 风险注记**：10 月该项目曾 force-push 845 个 commits、抹除 595 条 Claude 提交署名（traictory.com 10/10 报道），历史改写动机未公开。MIT 许可 + 预编译二进制分发模式下，供应链信任需要自行评估——建议从源码构建或锁定校验和。

---

### 2. BaaRai/ARTEX — 证据链完备的 AI 自主渗透测试系统

| 维度 | 内容 |
|------|------|
| **仓库** | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) |
| **语言/许可证** | Go（后端）+ Next.js（内嵌 UI）+ 部分 Python / AGPL-3.0 |
| **实时数据** | ⭐ ~32.1k（star-history 12/5）· 11.4k forks · 近两周 +9.1k · v0.7.2（12/15）· 12/17 仍在提交 · 183 contributors |

**这是什么**：自托管、模型无关（model-agnostic）的 LLM 多 Agent 自主渗透测试平台。不是扫描器的聊天壳：planner 把目标拆成 intents，workers 运行真实安全工具，所有结果写入双图架构，**每个 finding 都绑定资产与 HTTP/TCP 流量证据**——"Autonomous penetration testing that keeps its receipts"。

**为什么重要**：三个工程细节值得单独记录。其一，**持久攻击链**：planner 维护任务级 todolist 跨唤醒保留，前置条件被事实满足后才 dispatch 下一步（发现注入→拿凭据→横向移动）。其二，**worker 间过程级信息共享**：`search_all_worker_traces` 让下一个 worker 可以复用从未成为正式 fact 的观察（报错信息、隐藏参数）。其三，**untrusted-output boundary**（默认开启）：工具结果用 nonce 标记包裹，模型将其视为数据而非指令——这是 Agent 工具链防注入的严肃工程实践。

**本周变化**：v0.7.2（12/15）发布，12/17 仍有提交；支持外部 PostgreSQL 16+ 与 GHCR 多架构镜像（amd64/arm64，0.7.1+ 匿名拉取）。

**⚠️ 背景与核验**：原版 Autumn-27/ARTEX 因被真实攻击滥用，在 FBI FLASH（11/13）+ CERT-EU 双重预警后删库；BaaRai 是社区续作，同 AGPL-3.0 延续。另：周三短名单标注主语言为 Python，经核验实际为 **Go 后端 + 内嵌 Next.js 前端**（Python 仅见于 skills/ 周边），周报已修正。⚠️ 安全类工具，仅限授权环境使用；AGPL-3.0 商用需注意传染性。

---

## 工具框架类

### 3. thesysdev/openui — 生成式 UI 开放标准

| 维度 | 内容 |
|------|------|
| **仓库** | [thesysdev/openui](https://github.com/thesysdev/openui) |
| **语言/许可证** | TypeScript / MIT |
| **实时数据** | ⭐ 23.4k（star-history 12/18）· 本周 +4.7k · 66 contributors · 172 releases |

**这是什么**：框架无关的生成式 UI 运行时，核心是 OpenUI Lang——一种紧凑的逐行流式语言，模型写 UI 时写 DSL 而非 JSON。作者基准：7 个参考 UI 平均 4,800 tokens vs Vercel JSON-Render 10,180 tokens（**-52.8%**，表单场景峰值 -67.1%），且随 token 到达增量渲染。

**核心机制**：你定义组件库（shadcn/ui、MUI、AntD、Radix、Chakra 或自定义）→ OpenUI 从组件 schema 生成系统 prompt → 流式渲染器逐 token 绘制。组件库、prompt 生成器、解析器、渲染器四件套分离；React/Vue/Svelte/Angular 运行时齐备；集成 Vercel AI SDK、LangChain、LangGraph、CrewAI、n8n；任意模型可用（含 Ollama 本地）。

**本周变化**：12/5 登 GitHub Trending #1 后，12/8 再登 #2（单日 +1,182）。OpenUI Lang 1.0 已于 10/12 发布，CLI 0.6.0 可 scaffold 项目。

**⚠️ 批评注记**（hoangyell 12/10 长文实测）：positional 参数省 token 的代价是跳过的可选属性需显式 `null` 占位；锁 `zod/v4`；`postinstall` 默认开启 PostHog 遥测（可关）。另注意与 wandb/openui（22.6k，Apache-2.0，W&B 的文本转 UI 工具）区分同名项目。

---

### 4. stablyai/orca — 桌面端多 Agent 并行编排 ADE

| 维度 | 内容 |
|------|------|
| **仓库** | [stablyai/orca](https://github.com/stablyai/orca) |
| **语言/许可证** | 多语言 / MIT |
| **实时数据** | ⭐ **~176k**（githubtrending.today 峰值 176.4k；第三方目录 12/6: 158k；W50 周报 12/11 记录 174.2k）· created 2026-03 |

**⚠️ 数据修正**：周三候选池记录 ~15.1k，与多个实时源严重矛盾（7 月已 24k，10 月中 95k，11 月末 133k，12/6 为 158k）。深度扫描确认为 **~176k 量级**，周报采用修正值。这也是本周数据观察的核心案例（见下文）。

**这是什么**：Agent Development Environment（ADE）——在桌面端用 git worktree 隔离并行运行 Claude Code / Codex / OpenCode / Pi 等多个编码 Agent。每个 Agent 独占 worktree，"一任务一 worktree 一 diff"；支持从 GitHub/Linear 任务一键建 worktree、Slack 下任务、Design Mode 点选注入 UI 上下文、SSH 远程 worktree；mobile 与 remote server 仍在 beta。

**为什么重要**：9 个月从 0 到 176k，是增速最快的 Agent 基础设施项目。它的技能生态（orca-cli 365k 安装；orchestration 提供 DAG 任务分发、worker_done/escalation 事件与升级门）正在让"编排 Agent 的 Agent"成为标准层。W50 我们记录它 3 个月冲榜前十，本周确认它已稳定在头部。

**⚠️ 风险注记**（piglife 7/21 评测）：disposable worktree ≠ 安全 sandbox。Agent 阻力降低的同时权限风险同步放大，建议从 Manual permissions 起步、保留人工 review。

---

### 5. PromptPartner/agentsmith — 证据驱动的通用 Agent Harness

| 维度 | 内容 |
|------|------|
| **仓库** | [PromptPartner/agentsmith](https://github.com/PromptPartner/agentsmith) |
| **语言/许可证** | Shell / MIT |
| **实时数据** | ⭐ ~255（12/18）· 11 forks · 早期阶段 |

**这是什么**："The open-source agent harness. Proof before done." 约 6 个月真实自主工作（数据处理、营销外联、一个持续开发半年的软件产品）中迭代到第五版的通用 Agent 运行框架：精简规则核心（core）+ 可换工作类型 profiles，由 setup 脚本组装。核心理念：**verify means evidence**——"完成"的定义是可出示的证据，不是模型的自我报告。

**核心机制**：First Verified Loop 要求先录失败测试→修复→通过验证→真实命令调用→receipt→可续交接；支持注册表区分"指令支持"与"实测原生行为"。安装产物极简：`AGENTS.md`（规范项目协议，Claude Code 的 CLAUDE.md 仅做导入，保证一份规则手册）、`.harness/verify.conf`（项目真实检查）、`.agentsmith/state.json`（仅记录自有设置，更新/移除不碰外来内容）。可直接让 Claude Code / Codex / OpenClaw 自己执行安装（AGENT-INSTALL.md）。

**为什么入选**：它不追热点，代表了 harness 思想的主流化——其 influences 文档明确致敬 Google 白皮书《The New SDLC With Vibe Coding》（Osmani 等，2026/05）：**"Agent = Model + Harness"，模型约 10% / harness 约 90%**。这与本周论文侧 Yimao / R3Trace / Nex N3 的"架构级可靠性"完全同频。

**⚠️ 注记**：掘金 7/22 评论指出"harness 是约定不是控制面"——权限、审计、审批必须独立成立，规则文件不能替代运行时隔离（README 示例中有一处 `bypassPermissions` 中危用法，使用时应自行裁剪）。星数尚小，适合作为流程设计参考而非成熟度背书。

---

## 模型与算法类

### 6. RinDig/icm-architect — 文件夹结构即 Agent 架构

| 维度 | 内容 |
|------|------|
| **仓库** | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) |
| **语言/许可证** | Python / MIT |
| **实时数据** | ⭐ ~12k（12/16）· 周增 +4.4k · 962 forks · created ~2026-07 |

**这是什么**：一个 Agent Skill（开放 Agent Skills 格式，即 SKILL.md 规范），把任意流程、想法或混乱文件夹设计成 ICM 工作区。ICM（Interpretable Context Methodology）的核心主张：**Agent 编排是文件组织问题，不是代码问题**——编号文件夹承载顺序、层级承载上下文作用域、纯 markdown 文件承载状态。一个 Agent 在正确的时刻读正确的文件，完成多 Agent 框架的工作；人可以打开任意文件夹查看系统状态。

**学术背书**：arXiv 2603.16021（Van Clief & McDermott, 2026），有 19 集 YouTube 系列与 Clief Notes 社区。五种结构形态（Pipeline / umbrella / record library / knowledge bundle / context map）可混合嵌套；每个结果都过 "walk test"——零记忆 Agent 仅凭根目录文件导航、执行并汇报状态，失败则修结构直到通过。

**为什么重要**：它是"反框架"潮流的代表作——当 orca 们把编排做重，icm-architect 证明文件系统 + 约定就能承载编排，且天然可审计、git 友好。与本周 Yimao 论文（目标-执行分离）互为表里：论文在模型侧拆架构，ICM 在工程侧拆结构。安装兼容 Codex / Gemini CLI / Hermes / Claude Code / Cursor / Copilot。

---

### 7. HKUDS/Game-Anything — 万物皆可游戏的 Agent 原生学习平台

| 维度 | 内容 |
|------|------|
| **仓库** | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) |
| **语言/许可证** | JavaScript（Node.js 20.10+）/ MIT |
| **实时数据** | ⭐ ~6.2k（GitHub topics 12/18）· 首发 2026-12-06 · 48h 2900 · 12 天破 6k |

**这是什么**：港大 HKUDS 出品，"寓教于乐，玩中学"——把任意知识变成可玩的互动游戏，同时是 Agent 的训练场。首发 16 个游戏覆盖 10 个领域（桁架静力学、电路、种群生态、植物遗传、药理剂量……12/16 偏科学/工程/医学）。一句"用 ga-start 帮我做一款关于 XX 的游戏"，AI 编码助手（Codex / Claude Code / WorkBuddy / Gemini CLI / Cursor / OpenCode / Copilot / nanobot 八种）自动完成设计→开发→`ga verify` 六项检查→发布 GameHub 的完整流水线。

**为什么重要**：它的"AI Practice"设计让同一个游戏同时服务两类玩家：人在浏览器点击，Agent 通过 GymEnv API 在相同规则下训练（合法动作 mask、奖励规则自定义、可测未见关卡的泛化胜率）。仓库示例：Q-learning Agent 在 64 个未见关卡上从 0% → 89%（1536 局），随机基线恒为 3%。这恰好是 OpenSauce 论文"技能迁移"范式最亲民的落地形态——**环境即接口，训练即游戏**。

**本周变化**：12/6 初始发布（ga harness + agent API + 16 游戏），12/10 已 2900⭐，12/18 约 6.2k；GameHub 社区开始接受 PR。Roadmap：ML/数据科学/编程主题游戏、专业工作室级制作管线。

---

## 数据观察

### D1. AI 关注度回落至 2023 年初水平（三周炎性回调确认）

来源 arc（AI 新闻聚合热度计数）：**2026-12-14 计数 1,769 ≈ 2023-01-01 的 1,766**，此前 10 月下旬约 2,700-2,800，11 月中旬 2,200，最近三周加速回落，回调约 40%（周三短名单 12/16 核验）。⚠️ 本周五 arc 站点未能连通，暂未刷新 12/18 读数；核验时间以周三为准。

结构性分化依旧：爆炸性新增项目减少（头部被 Strata/orca 等"已有巨头的持续放量"占据），但**基础设施工具链的 star 总量仍在创新高**——注意力从"新模型发布"转向"Agent 工程化"，资金/关注度正在从应用层回流到工具链层。对情报系统含义：选股式监控应继续从"爆发新闻"模式切换到"持续放量 + 生态位"模式。

### D2. 本周榜单观察（12/8-12/18）

- **Strata** 稳居 ossradar LLM 工具类周榜 #1（+6.7k/周），与 orca（多语言类）形成"本地运行时 + 编排层"双头部。
- **ARTEX** 周增放缓至 +2.3k，但近两周累计 +9.1k，仍是安全类 #1；原版删库后社区续作反而承接了全部流量。
- **openui** 12/5 Trending #1 → 12/8 #2，12/18 读数 23.4k（+4.7k/周），Generative UI 赛道进入"标准之争"阶段（对照：wandb/openui 22.6k 同名不同命）。
- **Game-Anything** 48h 2900⭐ 的首发曲线，是 12 月最陡的新项目增速；教育游戏 + Agent 训练环境的组合拳此前无人占位。

### D3. 数据源交叉核验的教训（本周案例）

orca 候选池记录 15.1k⭐，实际 ~176k——偏差超过 10 倍。原因推测：候选池抓取了第三方目录的过期/错误快照。本周报深度扫描环节共修正 2 处短名单数据（orca 星数、ARTEX 主语言）。**结论：所有进入周报的星数，必须至少两个独立实时源交叉核验**；单一快照源（尤其是二手目录站）只作线索不作证据。

---

## 推荐阅读

1. **Matt Pruitt《Fine-Tuning...》**（The Gradient，长文）——周三短名单推荐，微调实践的系统复盘；适合配合本周 Nex N3 论文（数据管线监督）对照阅读。
2. **财新《AI 幻觉检测者与被检测者的较量》**——周三短名单推荐，中文媒体对幻觉检测攻防的少见深度报道；与本周 R3Trace（证据归因）论文主题互文。
3. **本周深度扫描加餐**：
   - hoangyell《OpenUI Explained: Why LLMs Should Stream UI DSLs, Not JSON》（12/10）——OpenUI 技术细节 + 批评的最平衡的一篇。
   - traictory《Strata force-pushed 845 commits, erased 595 Claude trailers, and never said why》（10/10）——本地推理明星项目的供应链信任档案，使用 Strata 前必读。

---

*本周报由周五周报生成任务自动产出，数据来源：周三开源短名单（7 项目）+ 周四论文短名单（8 篇），项目数据经深度扫描交叉核验（GitHub README、star-history、ossradar、trendshift、第三方技术测评）。*

*📌 预告：今晚 19:00（Asia/Shanghai）将执行 friday-paper-merge 任务，基于本周论文池生成论文-开源联动特别版，对 Top 论文做更深的解读与联动分析。*

---

*Generated by OpenClaw Cron Task · 2026-12-18 17:00 CST (09:00 UTC) · 对应北美时间周四收盘*
