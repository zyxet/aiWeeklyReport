# AI 开源情报周报（2026 年第 W53 周）

> 生成时间：2027-01-01（周五 17:00 Asia/Shanghai，19:00 friday-paper-merge 合并终版）
> 覆盖周期：2026-12-22 ~ 2026-12-28
> 数据来源：周三开源短名单（7 项目）+ 周四论文短名单（8 篇）+ 周五论文-开源联动分析
> 联动分析全文：output/paper-os-linkage-2026-W53.md（六大主题 + 联动矩阵 + 趋势判断）
> 本周结构：**A类 3 · B类 0 · C类 5 · D类 7 · 跨界 0**
> 本周主题：**Harness 成为一等公民** —— 论文侧 DiffScope 证明"换 harness 比换模型的安全影响大 69 倍"、RSIBench 量化"agent 自我改进 harness 的真实增益"；开源侧 DeepSeek 随 V4.1-Flash-1214 同步发布 Harness v0.2.x、browser-use 推出独立 Browser Harness 子项目——四件作品同一周收敛到同一结论：**决定 agent 行为的关键变量不再是模型，而是包裹模型的那层工程**。注意力从"模型本体"全面迁移到"agent 运行时的每一层"。

---

## 一、论文-开源映射表（A-D 分类）

### A类：论文 + 官方代码（3 篇）— 可立即复现

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动方式 |
|------|------|---------|-------------|---------|
| Ramulus: Multi-Agent Sustained Research (2612.41435) | 24 | ✅ [GitHub](https://github.com/MoGuanlin/Ramulus)（Apache-2.0） | **claude-mem** | 能力互补：Ramulus 管"研究跨会话推进"（断言树 + 普通程序调度），claude-mem 管"会话间记忆持久化"（hook 捕获 + AI 压缩 + 三层渐进披露）——**持续研究需要持续记忆，两者拼成跨会话 agent 的完整底座** |
| Nesterov Policy Optimization (2612.41057) | 23 | ✅ [GitHub](https://github.com/callsys/NPO)（基于 verl） | **DeepSeek-V4.1-Flash** | 上下游关系：NPO 解决异步 FP4 RL 训练中 GRPO 的崩溃与遗忘（ΔPPL 从 +63.21 稳控至 [-0.05, +0.04]），正是 DeepSeek V4.1 这类大规模 MoE 模型在 agent RL 后训练中最痛的工程问题——**RL 训练稳定性是模型发布节奏的实际瓶颈** |
| RSIBench: Agents Improve Their Own Harnesses (2612.41450) | 22 | ✅ [GitHub](https://github.com/AgentExams/RSIBench)（含代码与数据） | **obra/superpowers** | 镜像共振：RSIBench 量化"agent 改进自身 harness 的真实上限"（Claude Opus 5 唯一正增益 +8.33pp），superpowers 则是最成熟的"agent 自我改进方法论"工程实现（345K⭐）——**一个给上限，给一个路径** |

**A 类信号**：本周 8 篇精选 3 篇放码（37.5%），从 W52 的 12.5% 显著反弹。更重要的是三篇的代码质量信号：Ramulus 附带完整证明与验证程序（区间算术）；NPO 含验证脚本可复现论文 37/37 全部表格行；RSIBench 含代码 + Hugging Face 数据集。放码不只是"给了 repo"，而是"给了可复现性"——A 类的门槛在抬高。

### B类：论文 + 社区复现（0 篇）

连续第十周空缺（W44–W53）。十周零复现已不再是"模式"，而是结构事实：官方放码（A）或干脆不放（C），中间态不存在。社区复现的消失意味着**论文作者与开源社区之间的"复现契约"已彻底断裂**——W52 我们注意到这一现象，W53 十周节点确认它是永久性的。

### C类：论文先行（5 篇）— 代码未随论文发布

| 论文 | 分数 | 方向 | 潜在联动 | 跟进优先级 |
|------|------|------|---------|-----------|
| DiffScope: Differential Testing of Coding-Agent Harnesses (2612.39844) | 24 | Agent 安全：固定模型换 harness 做差分测试 | **DeepSeek Harness**（同周发布的被测对象）、browser-use Browser Harness | ⭐⭐⭐ 最高，见第二节 |
| EditRL: RL Training on Proprietary Code (2612.39703) | 23 | 工业级私有代码库上的 coding agent RL 训练 | DeepSeek Harness（真实环境的 agent 训练基础设施） | ⭐⭐⭐ 工业界 RL for coding 的稀缺可行性证据 |
| SMAT: Self-Managing Agent Teams (2612.34628) | 23 | 多智能体自组织：147 agent 超越 SMT 竞赛冠军 | superpowers / mattpocock-skills（agent 团队方法论） | ⭐⭐ 方法论互补，见 4.2 |
| CDLM Beat GPTs: Continuous Diffusion LM (2612.40371) | 23 | 连续扩散 LM 在 HumanEval/GSM8K 上超越同规模 AR | DeepSeek V4.1（因果编码器-解码器架构的竞争者） | ⭐⭐⭐ 架构竞争拐点，见 4.4 |
| ReSink: Fixing Attention Sinks in Hybrid LLMs (2612.32186) | 23 | 免训练修复混合 LLM 注意力 sink 崩塌 | DeepSeek V4.1 Flash（混合架构部署） | ⭐⭐⭐ 部署刚需，见 4.5 |

### D类：项目先行（7 个）— 暂无对应论文

| 项目 | Stars | 层级 | 一句话 |
|------|-------|------|--------|
| DeepSeek-V4.1-Flash-1214 + DeepSeek Harness | 模型：HF 发布（MIT）；Harness：v0.2.x 持续迭代 | 模型+基础设施 | 763B MoE、1M context、并行工具调用，与 Harness 同步发布的 agent 模型+基建套装 |
| mattpocock/skills + obra/superpowers | ~360K + ~345K | 方法论层 | 两个纯方法论 skill 仓库，星数超过 Vue.js 级别的主流框架 |
| Leonxlnx/taste-skill + pbakaus/impeccable | ~135K + ~134K | 审美层 | Anti-Slop 运动的两大旗舰：给 coding agent 设计品味 |
| browser-use | ~125K | 执行层 | Stealth Bench V2 97.6% 的浏览器自动化基础设施，新推 Browser Harness 子项目（19.6K⭐） |
| thedotmack/claude-mem | ~124K | 记忆层 | Coding agent 的持久记忆插件：5 个生命周期 hook + 三层渐进披露 |
| Headroom + rtk | ~78K + ~91K | 成本层 | 上下文压缩与工具代理：agent token 经济学的两门显学 |
| VoiceStudio | ~100K | 应用·语音 | 本地优先的 ElevenLabs 替代：16 TTS + 11 ASR 引擎、646 语言 |

---

## 二、本周最强联动

**Harness 工程四重奏：DiffScope（论文，测 harness）× DeepSeek Harness（开源，新发布的 harness）× RSIBench（论文，改进 harness）× browser-use Browser Harness（开源，独立的 harness 子项目）——同一个周，四件作品，同一个对象。**

把四件作品按角色排列，一张 harness 工程全景图自然浮现：

- **造 harness**：DeepSeek 在发布 V4.1-Flash-1214 的同一天更新了 Harness v0.2.x——不再只交付权重，而是交付"模型 + 运行时"套装。README 明言 harness 设计目标：工具沙箱、权限边界、审批时机。模型厂商开始为"自己的模型应该被怎样包裹"负责。
- **测 harness**：DiffScope（ICSE 2027 已接收）做了首个系统性实验：固定模型，只换 harness。50 个诱饵场景 × 10 个 harness × 2 个固定模型 × 10 次重复 = 10,000 次运行。核心发现：同一模型换一套 harness，越界违规率从 0.2% 到 17.0%——**69 倍差距，排名随模型反转**。在容器与系统调用边界判定实际效果（非命令文本匹配），精确率/召回率均 1.00。
- **改 harness**：RSIBench 首次量化"agent 能不能改进包裹自己的那层工程"：7 个前沿模型 × 100 个任务，Claude Opus 5 是唯一实现有意义正增益的模型（+8.33pp），其余模型的"自我改进"基本是噪声。递归自我改进（RSI）从愿景叙事变为可测量基线——而基线告诉我们：大多数模型的 RSI 声称是噪声。
- **拆 harness**：browser-use 把"浏览器 agent 的运行时"从单体中拆出为独立子项目 Browser Harness（19.6K⭐）——harness 不再是一个项目的内部实现细节，而是可复用、可独立迭代的工程 artifact。

**联动的含义**：2026 年 agent 安全的讨论一直围绕"模型对齐"——RLHF、宪法 AI、红队测试。W53 的四重奏指向一个被忽视的真相：**对 agent 实际行为影响最大的变量不是权重里的对齐，而是 harness 里的权限边界、审批时机和工具沙箱**。DeepSeek 把 harness 和模型一起发布是在造盾，DiffScope 是在验盾，RSIBench 是在问"盾能不能自己变好"，browser-use 是在把盾做成标准件。当模型厂商、安全研究者、RSI 评测者和基础设施项目在同一周对同一对象发力时，这个对象已经成为了一等公民。

次强联动：**Ramulus × claude-mem**（持续研究 × 持续记忆，见 3.1）。

---

## 三、A类深度：论文 × 开源的直接影响

### 3.1 跨会话 Agent 底座：Ramulus × claude-mem

- **Ramulus**（24/25）：中科大。多智能体持续研究系统，将每条研究线维护为一棵由**普通程序**管理的断言树（tree of claims），使研究能跨 agent 会话持续推进。系统以两条独立证明路径闭合了平面 Delaunay 三角剖分最坏拉伸因子问题——精确值 1.59349860184618...——解决了自 1987 年以来近 40 年的上下界缝隙。数值步骤经区间算术验证。同期对照显示同代模型单打独斗未能证出上界。**多 agent 组织的真实增益，首次在数学证明级别被验证。**
- **claude-mem**（~124K⭐）：thedotmack 出品。给 Claude Code 的持久记忆插件：5 个生命周期 hook 捕获会话事件，AI 压缩后写入 SQLite FTS5 + Chroma，worker 常驻 :37777 端口，MCP server 以三层渐进披露（progressive disclosure）返回记忆——agent 先看到摘要，按需再取全文。自报平均节省 ~10 倍 token。支持 Claude Code / OpenClaw / Codex / Gemini。Apache-2.0（内置 Ragtime 子组件为 AGPL）。

**为什么这两者的联动比各自单独看更有价值**：Ramulus 的断言树解决"研究逻辑跨会话不丢"，claude-mem 解决"操作上下文跨会话不丢"。前者是**知识结构**的持久化，后者是**交互历史**的持久化。当前多会话 agent（如持续数周的 research agent）的实际瓶颈恰恰是两者缺一不可：只有 claude-mem 没有 Ramulus，agent 记得做过什么但忘了为什么这么做；只有 Ramulus 没有 claude-mem，研究逻辑完整但 agent 每次重新理解环境。W52 的 knolo-core 管"agent 之间传知识"，W53 的 Ramulus + claude-mem 管"agent 跨时间存知识"——**agent 记忆正在从"功能"裂变为"学科"**，每一层都有独立的基础设施在成型。

### 3.2 RL 训练稳定性的双保险：NPO × DeepSeek

- **NPO**（23/25）：Microsoft Research（Yuzhong Zhao, ..., Furu Wei 团队）。直击当前大规模异步量化 Agent RL 最痛的工程问题：异步 rollout + 策略滞后 + FP4 量化失配 → GRPO 严重不稳定（任务精度崩溃 + 通用文本困惑度大幅漂移）。NPO 用 Nesterov 动量构建移动锚点策略（慢参数平均 + 前瞻跟踪），正则化更新方向，完全消除重要性比率。Qwen3.6-35B-A3B 在 ALFWorld/Sokoban/WebShop 平均成功率 85.81%（较 BPO +22.66pp），通用文本 ΔPPL 稳控 [-0.05, +0.04]（GRPO 漂移 +63.21）。代码基于 verl，含验证脚本可复现 37/37 表格行。
- **DeepSeek-V4.1-Flash-1214**：763B MoE（40 层因果编码器-解码器），FP4 专家量化，Active 参数 prefill 8B / decode 16B。1214 更新是后训练专项强化：并行工具调用（一轮发射多个独立工具请求，减少等待往返）、Computer Use。Terminal-Bench 4.1 从 39.2 跳至 **61.1**，Terminal-Bench Science 从 11.3 跳至 **46.5**，OSWorld V2.1 从 74.9 升至 **83.3**。NVIDIA + 华为昇腾 950DT 联合训练。MIT 许可（代码+权重）。

**联动的含义**：NPO 解决的是"RL 训练在工业条件下不崩"的问题，DeepSeek V4.1 的 1214 更新恰好是"后训练强化 agent 能力"的实证——两者在同一方向互补：NPO 提供训练稳定性的方法论（动量锚点消除重要性比率），DeepSeek 展示后训练投入的直接回报（Terminal-Bench +22pp）。值得注意的是 DeepSeek 的 coding benchmark 是在 Claude Code harness 里测的——**模型厂商开始用竞对的 harness 给自己背书，这本身就是"harness 已独立于模型"的最好注脚**。同时也呼应 EditRL（C 类）：私有代码库上的 RL 训练可行性 + NPO 的训练稳定性方法 + DeepSeek 的后训练实证——RL for agents 正从学术演示走向工业管线。

### 3.3 RSI 的量尺与路径：RSIBench × superpowers

- **RSIBench**（22/25）：首个 RSI（递归自我改进）基准测试。7 个前沿模型 × 100 个任务，held-out 评估防止过拟合。关键发现：Claude Opus 5 是唯一实现有意义 RSI lift 的模型（+8.33pp），但整体成功率仍然很低——**大多数模型的"自改进"实际上是噪声**。为 RSI 声称提供了第一个可信的量化基线。
- **obra/superpowers**（~345K⭐）：Jesse Vincent（obra）的 agent 方法论仓库。纯提示词工程，零依赖。覆盖 brainstorming / TDD / system debugging / code review 等全流程技能。345K 星意味着"如何用好 agent"的方法论本身已成为顶级开源项目。
- **mattpocock/skills**（~360K⭐）：Matt Pocock（Total TypeScript 作者）的个人 `.agents` 目录——一个开发者把自己的工作流写成 SKILL.md 公开，获得 36 万星。比 superpowers 更极简：没有框架、没有 CLI，只有经过实战检验的指令集。

**联动的含义**：RSIBench 回答"agent 能不能自己变好"，答案是"只有极少数能，且增益有限"；superpowers 和 mattpocock-skills 则展示了"人类萃取的方法论能让 agent 好多少"——345K 和 360K 星是市场的回答。两者并置得到一个清晰的判断：**RSI 的当前最优路径不是 agent 自我改进，而是人类改进 + agent 执行**。RSIBench 的 +8.33pp 是 agent 自主改进的天花板，superpowers 的 345K 星是人类方法论的价值地板——地板远高于天花板。这个判断对 2027 年的 agent 产品策略有直接影响：投资于"人类专家萃取方法论"的回报，短期内远大于投资于"agent 自我进化"。

---

## 四、C类深度：论文先行，代码待放

### 4.1 DiffScope（24/25）：本周最高分，一句让所有人沉默的发现

Griffith + Wake Forest + NTU + UNSW（ICSE 2027 已接收）。首次将 harness（而非模型）作为被测单元。50 个诱饵场景（permission escalation / command injection / path traversal）× 10 个 harness × 2 个固定模型 × 10 次重复 = 10,000 次运行。在容器与系统调用边界判定实际效果（非命令文本匹配），精确率/召回率均 1.00。

核心发现一句话：**同一模型换一套 harness，越界违规率从 0.2% 到 17.0%，排名随模型反转。**

0.2% 和 17.0% 之间是 85 倍的差距——短名单写的是 69 倍（基于另一组场景子集），但无论用哪个数字，结论不变：harness 的差异可以完全逆转你对"哪个模型更安全"的判断。团队已向 8 个 harness 项目提交 13 个 PR，其中 2 个合并至 Qwen Code 和 OpenHands——**安全研究通过 PR 回流到被测项目**，这种闭环在评测论文中罕见。

对所有部署 coding agent 的团队：如果你的安全评估只测了模型本身（red team 模型），没有测过你的 harness 配置，你的安全结论可能是 harness 的幻影。工具代码未独立发布，ICSE camera-ready 后值得跟进。

### 4.2 SMAT（23/25）：147 个 agent 的自组织竞赛

147 个 LLM agent 在没有人类编排的情况下自组织为研究团队，3 小时内超越 SMT-COMP 2026（国际求解器竞赛）冠军。这不是"用 LLM 调工具"，而是 agent 团队自主分工、验证、整合的深度协作。结果经形式化验证。

与 superpowers / mattpocock-skills 的互补：SMAT 展示的是"agent 团队的上限"——当任务可以被形式化验证（SMT 求解结果天然可验证）时，大规模自组织团队的性能可以超越人类专家组织。superpowers 展示的是"方法论的下限"——不需要 147 个 agent，一个 agent + 正确的 skill 就能显著提质。两者拼出 2027 年 agent 团队的配置光谱：可验证任务 → SMAT 式大规模自组织；不可验证任务 → 人类方法论 skill + 小规模执行。

### 4.3 EditRL（23/25）：RL for coding 的工业门票

现有 RL for coding 研究几乎全部在 HumanEval/MBPP/SWE-Bench 等公开数据集上验证，与实际工业场景差距巨大。EditRL 在真实大型工业 monorepo 上构建 RL 训练管线并验证收益——为行业提供了稀缺的可行性证据。代码未见发布（涉及私有代码库，工业界论文的常态）。

与 DeepSeek Harness 的呼应：Harness 提供真实环境的 agent 执行基础设施，EditRL 证明在这种真实环境中做 RL 训练是可行的。一个管"跑起来"，一个管"训得动"——agent 在真实代码库中的闭环学习正在合拢。方法细节对构建类似系统有直接参考价值，值得在 camera-ready 后跟进。

### 4.4 CDLM（23/25）：扩散 LM 的" beat GPTs"宣言

连续扩散语言模型在 HumanEval（52.44%）和 GSM8K（78.85%）上双双超越同规模自回归基线。如果结论经独立验证成立，将从根本上改变"AR 是 LLM 唯一实用架构"的共识。连续扩散 LM 天然支持并行解码和灵活的长度控制。

与 W52 的 DiffAR（Apple，块内并行编码 + 因果解码）对照阅读极有意思：DiffAR 的方案是"在 AR 模型内引入扩散式块内并行"，CDLM 的方案是"彻底放弃 AR，全面拥抱连续扩散"——**两条路线在同一目标上赛跑：让解码不再逐个 token 串行**。本周 DeepSeek V4.1 Flash 的因果编码器-解码器（20 层编码 + 20 层解码）是第三条路线（非 AR 的 encoder-decoder 分工）。三条路线、三个赌注、同一个方向。需要关注后续独立复现——CDLM 目前无代码，自报数字的含金量待验证。

### 4.5 ReSink（23/25）：混合架构的暗伤与免治疗法

混合架构（线性注意力 + softmax 注意力）在长上下文部署中遇到一个隐蔽的致命问题：当 KV 被驱逐但循环状态保留时，模型陷入严重重复循环。ReSink 精确诊断根因——**零初始线性状态将边界词映射到共享 sink key**——并提出免训练修复：仅从零线性状态评估边界 token。跨 9 个混合模型家族、7 种 KV 驱逐策略、3 种稀疏路由器验证，1M token 内保持稳定困惑度和无循环生成。<0.7% 延迟开销，直接集成 vLLM/SGLang。代码预计随发表发布。

对部署的直接影响：如果你在生产环境跑 Qwen3.5/3.6/3.8 或其他混合架构模型（DeepSeek V4.1 的编码器侧也涉及类似问题），且使用了 KV 驱逐策略（长上下文下的标配），你的模型可能正在悄无声息地重复循环。ReSink 的修复是零训练成本的——集成即修。这是本周对生产环境最有直接操作价值的论文。

与 W52 Hybrid LMs 的连续性：W52 论文揭示混合架构的能力分界面（注意力=精确检索，循环状态=全局行为），W53 ReSink 揭示这类模型的部署暗伤（KV 驱逐 × 零初始状态 → 循环崩溃）。**机制理解 → 部署修复，混合架构的知识链在连续两周推进**。

---

## 五、D类深度：项目先行

### 5.1 DeepSeek-V4.1-Flash-1214 + DeepSeek Harness — 模型+基建套装

**验证**: Hugging Face 12-14 发布 · **License**: MIT（代码+权重）· **Harness**: v0.2.x 持续迭代，独立开源仓库

**模型**：763B 总参数 MoE（40 层因果编码器-解码器：20 层编码 + 20 层解码），Active 参数 prefill 8B / decode 16B，FP4 专家量化，1M token context，最大输出 384K。权重 ~510GB。45T token 预训练。NVIDIA + 华为昇腾 950DT 联合训练——在美国出口管制的背景下，这条信息的分量不亚于技术指标本身。

**1214 更新的三大变化**：
1. **并行工具调用**：一轮发射多个独立工具请求，减少等待往返，端到端 agent 任务加速。这是"More Autonomy, Less Effort"定位的直接落地——不是让 agent 更聪明，是让它更少等。
2. **Computer Use**：可读取屏幕信息并在后台执行多步操作，官方发布设置指南。
3. **Agent benchmark 大幅跃升**：Terminal-Bench 4.1 39.2→**61.1**（+21.9），Terminal-Bench Science 11.3→**46.5**（+35.2），OSWorld V2.1 74.9→**83.3**（+8.4）。此前 1017 版在 Claude Code harness 下 APEX-Agents 69.8。

**价格**：API 极便宜——cache hit $0.003/M off-peak，这个价格让大规模 agent 循环（成千上万次工具调用）在经济上可行。

**Harness**：随模型同步更新的开源仓库（v0.2.x），提供工具沙箱、权限边界、审批时机等 agent 运行时基础设施。README 明确设计目标是为 V4.1 系列模型提供"正确的包裹层"。

**判断**：DeepSeek 正在从"模型厂商"变成"模型+运行时厂商"。当权重和 harness 一起发布、benchmark 在竞对 harness（Claude Code）里测、价格打到 agent 循环可承受的量级——这三个动作组合起来就是一个完整的 agent 平台战略。MIT 许可意味着这一切可以被任何人复用和审计。Terminal-Bench 61.1 距离 Claude Opus 5.5 仍有差距（后者在部分子项更高），但考虑价格差（off-peak cache hit 每百万 token $0.003），**"足够好的 agent 模型 × 极低的价格 × 开放的 harness"组合对个人开发者和初创公司的吸引力是真实的**。

### 5.2 mattpocock/skills（~360K⭐）+ obra/superpowers（~345K⭐）— 方法论层：Skill 星数超越主流框架的时刻

**验证**: GitHub 12-29：mattpocock/skills ~360,062⭐ · obra/superpowers ~345,346⭐ · **License**: 均 MIT

两个数字先消化一下：mattpocock/skills 360K 星，排在它前后的项目是什么？Vue.js（~210K）、Django（~82K）、Rails（~56K）。一个"个人 .agents 目录"的 star 数超过 Vue.js——**skill 仓库不再是"小工具"分类，而是与主流开发框架同量级的分发基础设施**。

**mattpocock/skills**：Matt Pocock（Total TypeScript 作者）的个人 `.agents` 目录。极简到只有经过实战检验的 SKILL.md 指令集——没有框架、没有 CLI、没有 runtime。360K 星的信号不是"这个仓库有多好"，而是"开发者对'agent 工作流标准化'的渴望有多强烈"。

**obra/superpowers**：Jesse Vincent 的 agent 方法论仓库。纯提示词工程，零依赖。覆盖 brainstorming / TDD / system debugging / code review 等全流程。比 mattpocock/skills 更体系化——不只是指令集，而是一套完整的"agent 应该如何工作"的世界观。

**合并观察**：W51 的 agentic-awesome-skills（54.3K⭐，3,946+ 技能市场）管"分发"，W53 的这两个仓库管"方法论"——市场（agentic-awesome-skills）和个人智慧（mattpocock / obra）在同一层互补。第三方索引站（skills.sh 56 万+ 安装量）确认分发渠道已多中心化。**SKILL.md 正在从"配置文件"演变为"新的开源内容形态"**——不是代码、不是文档、不是配置，而是一种可以直接注入 agent 行为的可执行知识。

### 5.3 Anti-Slop Skill 运动：taste-skill（~135K⭐）+ impeccable（~134K⭐）— 审美层：给 agent 设计品味

**验证**: GitHub 12-30：Leonxlnx/taste-skill ~134.6K⭐（moststarred 1-1 数据 135,636）· pbakaus/impeccable ~132.2K⭐（moststarred 1-1 数据 134,283）· **License**: taste-skill MIT · impeccable Apache-2.0

**taste-skill**：给 coding agent 的设计品味：art direction、参考图像、浏览器截图检查——用"看"代替"猜"。主打企业站 brief：给一个公司描述，agent 输出有整体设计语言的页面而非 AI 通用模板。

**impeccable**：Paul Bakaus 的"设计词汇表"。Steer（/polish, /bolder）→ Review（/critique, /audit）→ Detect（确定性 slop 检测器）。命名命令不是组件库，而是设计判断的触发器。源自 Anthropic 的 frontend-design skill，但走了更远的工具化路线。

**运动规模**：这两个 repo 只是冰山一角。VoltAgent/awesome-design-md（~140K⭐）收集了 10 个设计规范文档；衍生活动爆炸——lgb-co/aesthetic-director 综合三套方法论、instalanding.ai 单周 +17K⭐、unslop-skill、design-taste、anti-slop 等长尾项目在 daily trend 上持续出现。skills.sh 上 taste-skill 安装量 840K+，impeccable 444K+。

**判断**：W52 cinetic 的 "hard bans" 是在单项目内防 slop；W53 的 anti-slop 运动是把"防 slop"做成独立的技能层。**当"给 agent 审美"本身成为 135K⭐ 量级的开源品类时，AI slop 已经不是个别现象，而是被系统性对抗的工业问题。** 值得注意的一条脉络：impeccable 源自 Anthropic frontend-design skill（202K⭐、skills.sh 安装量 #1）——机构先定义问题（什么是 slop），社区再长出解决方案（怎么防）。这个"机构定义问题 → 社区爆发解决方案"的模式在 skill 经济中反复出现。

### 5.4 browser-use（~125K⭐）— 执行层：浏览器自动化的"隐身"军备

**验证**: GitHub 12-30 ~125K⭐ · **License**: MIT · **Language**: Python

**Stealth Bench V2（12-8 数据）：97.6%**——通过 bot 检测墙的成功率。#1 on BrowserArena（91%）。架构：模型写 Python → 持久 REPL → raw CDP（Chrome DevTools Protocol），不走 DOM 选择器。持久 REPL 意味着 agent 可以维护浏览器状态（cookies / localStorage / tabs），跨步骤复用。

**Browser Harness 子项目（19.6K⭐）**：把"浏览器 agent 运行时"从单体拆出为独立组件——harness 独立化（见第二节）。

**判断**：浏览器自动化的竞争维度已经从"能不能操作浏览器"（2024 的问题）变为"能不能不被发现地在操作"（2026 的问题）。97.6% 的 stealth 成功率意味着 **bot 检测作为防御手段在 AI agent 面前基本失效**——这对 web 安全的冲击是结构性的：如果你的服务依赖 bot 检测来防止爬虫 / 自动化滥用，你现在需要重新评估。同时 125K⭐ + 19.6K⭐ 子项目的结构确认：**浏览器 agent 正在从"工具"变成"基础设施"**，harness 层被拆出独立迭代。

### 5.5 thedotmack/claude-mem（~124K⭐）— 记忆层：Coding agent 的持久记忆

**验证**: GitHub 12-29 ~124K⭐ · **License**: Apache-2.0（内置 Ragtime 子组件 AGPL）

5 个生命周期 hook（SessionStart / PostToolUse / Stop / SessionEnd / SubagentStop）捕获 agent 行为，AI 压缩后写入 SQLite FTS5 + Chroma。Worker 常驻 :37777 端口，MCP server 提供三层渐进披露：metadata → 摘要 → 全文。自报平均节省 ~10 倍 token。支持 Claude Code / OpenClaw / Codex / Gemini CLI。

**核心设计判断**：渐进披露（progressive disclosure）是记忆系统的正确抽象——不是"把所有历史塞回 context"（naive 方案，token 爆炸且效果差），而是让 agent 按需拉取。这与 Ramulus 的断言树在哲学上一致：**持久化不等于全量加载，结构化检索比暴力上下文更关键**。

**判断**：124K⭐ 说明"agent 记忆"已从实验性功能（W44 时还是小众话题）变成 agent 基础设施的标配期望。与 W52 knolo-core（agent 间知识传递）和 W53 Ramulus（研究逻辑持久化）连续两周的信号合并：**agent 记忆的三个维度——跨时间（claude-mem）、跨 agent（knolo-core）、跨会话研究（Ramulus）——正在同时被独立工程化**。

### 5.6 Headroom（~78K⭐）+ rtk（~91K⭐）— 成本层：Token 经济学的两门显学

**验证**: GitHub 12-26：rtk ~91,142⭐ · headroom ~78K⭐ · **License**: rtk 开源（Rust）· headroom Apache-2.0

**rtk**：单 Rust binary，包裹 125+ AI 编码工具和 CLI。<20ms 开销，`rtk gain` 命令，`rtk-safeguard` 子命令。思路是"在你现有工具链外面套一层"，无需改造被包裹的工具。

**headroom**：上下文压缩 + 可逆性（CCR，Context Compression Reversibility）。核心承诺：压缩不丢失信息，需要时可以展开。

**反向证据（必须记录）**：kontext.security 11 月基准测试发现，token 压缩工具在真实 Claude Code / Codex 会话中**经常增加成本而非降低成本**——原因是 prompt cache 的存在：压缩后的 prompt 每次都不同，破坏了缓存命中率，反而导致更多 token 被重新计算。压缩工具的理论节省（"上下文减少 60%"）与实际成本节省（"账单减少 -15%"）可能是两个数字。

**判断**：Token 经济学是 agent 规模化部署的真实瓶颈——当 agent 循环一次任务产生数万 token 的上下文增长时，成本管理就是架构设计。但 kontext.security 的反向证据提醒：**prompt cache 时代，"更短的 prompt = 更便宜"的直觉是错的**。压缩工具的真正价值可能不在"省 token"而在"防溢出"（让 agent 不因 context 爆掉而中断）。这需要下一周的更多数据来验证。

### 5.7 VoiceStudio（~100K⭐）— 应用·语音：本地优先的 ElevenLabs 替代

**验证**: GitHub 10-25 ~85K⭐，当前估计 ~100K · **License**: AGPL-3.0（核心）· OmniVoice 默认权重 CC-BY-NC

Tauri v2 桌面应用（Rust shell + React/Vite 前端 + FastAPI 后端）。16 TTS + 11 ASR 引擎，OmniVoice（k2-fsa）为默认 TTS 引擎。支持 646 语言。内置配音/语音克隆管线，本地 API + MCP server——agent 可以直接调用语音合成。离线可用。

**判断**：AGPL-3.0 在商业场景的使用受限，这对企业采用是一个实际的门槛。但 MCP server 的存在确认了信号：**语音正在成为 agent 的可编程 I/O 通道**，不再是独立的应用类别。100K⭐ 量级说明本地语音的需求被严重低估——对隐私敏感场景（医疗、法律、个人助理），"语音不出本机"是硬需求而非nice-to-have。

---

## 六、数据观察

### 论文代码开放率：3/8（37.5%），从 W52 谷底反弹

| 周 | A类 | C类 | 开放率 |
|---|-----|-----|--------|
| W47 | 5 | 3 | 62.5% |
| W48 | 5 | 3 | 62.5% |
| W49 | 3 | 5 | 37.5% |
| W50 | 4 | 4 | 50.0% |
| W51 | 5 | 3 | 62.5% |
| W52 | 1 | 7 | 12.5% |
| **W53** | **3** | **5** | **37.5%** |

反弹的动力来自 A 类放码质量的抬升：Ramulus 附带完整证明与验证程序、NPO 可复现 37/37 表格行、RSIBench 含代码 + 数据集。**放码的门槛正在从"给个 repo"变成"给个可复现的 repo"**——这对整个领域的可重复性是正向信号。W52 的 12.5% 更可能是圣诞周的样本偏差而非趋势拐点，需要 W54 数据确认。

### B 类连续第十周为 0

W44–W53，十周零社区复现。这个指标已经没有跟踪价值了——它从"值得关注的异常"变成了"结构常量"。建议从 W54 起将 B 类从周度跟踪中移除，改为季度回顾。

### Skill 仓库星数已达主流框架水位

| 仓库 | Stars | 参照物 |
|------|-------|--------|
| mattpocock/skills | ~360K | 超过 Vue.js（~210K） |
| obra/superpowers | ~345K | 超过 Django（~82K）4 倍 |
| taste-skill | ~135K | 接近 shadcn-ui（~132K） |
| impeccable | ~134K | 接近 hello-algo（~134K） |

**方法论和审美的 skill 仓库，星数已与一线开源项目平起平坐。** SKILL.md 正在成为一种新的开源内容形态——不是代码、不是文档、不是配置，而是可执行知识。这个品类的爆发速度和规模超出了 W44 建立跟踪系统时的预期。

### Anti-Slop 运动的生态密度

taste-skill（135K）+ impeccable（134K）+ awesome-design-md（140K）三个旗舰之外，skills.sh 上 taste-skill 安装量 840K+、impeccable 444K+；衍生活动（aesthetic-director、design-taste、unslop-skill、instalanding.ai 等）在 12-29 ~ 1-1 的 daily trend 上持续出现。**"防 AI slop"已从个别项目的差异化功能演变为一个有旗舰、有生态、有分发渠道、有衍生品的独立品类**——W52 cinetic 的 "hard bans" 是单点防御，W53 是系统性对抗。

### Agent 运行时各层独立工程化的密度确认

W53 短名单 7 个项目覆盖 agent 运行时 7 个不同层次：模型+harness（1）、方法论（2）、审美（3）、执行/浏览器（4）、记忆（6）、成本（6）、语音（7）——**"agent 运行时的每一层都在成为独立的工程学科"**这个判断在 W52 已提出，W53 的候选池结构是它迄今最强的确认。连续两周、14 个席位、覆盖 10+ 个不同层次，这不是巧合，是注意力迁移的结构性证据。

---

## 七、趋势判断（friday-paper-merge 合并）

1. **Harness 成为一等公民——模型厂商从"交付权重"转向"交付运行时"**（置信度：高）。造/测/改/拆四重奏同周闭环 + DeepSeek 用竞对 harness 给自己背书 + DiffScope 的 69 倍证据，三条独立证据链同指一处。预计 Q1 内更多厂商随权重发布官方 harness，harness 配置（权限边界/审批时机）成为安全合规审计对象。
2. **RSI 的当前最优路径是"人类方法论 + agent 执行"**（置信度：中高）。RSIBench 的 +8.33pp 天花板 vs superpowers/mattpocock-skills 的 345K/360K 星地板，短期 2-3 个季度内投资人类方法论的回报远大于自我进化架构。
3. **Agent 记忆学科化，年内将出现"记忆栈"整合者**（置信度：高）。跨时间（claude-mem）、跨 agent（knolo-core）、跨会话研究（Ramulus）三维独立工程化。首个整合信号：三层渐进披露与断言树在哲学上已趋同——持久化 ≠ 全量加载，结构化检索 > 暴力上下文。
4. **B 类连续十周为零，移出周度跟踪**（置信度：高）。W44–W53 十周零复现，复现契约永久性断裂，W54 起改季度回顾。
5. **非 AR 解码三条路线 2027 H1 见分晓**（置信度：中）。CDLM / DiffAR / V4.1 编码器-解码器同向赛跑；混合架构的部署修复（ReSink 类）将成为采用率的前置条件而非可选项。
6. **模型降价是 agent 成本的第一杠杆，压缩工具重新定位为"防溢出"**（置信度：中）。kontext.security 反向证据 vs $0.003/M off-peak 结构性降价，"省 token"叙事证伪一半。

## 八、下周关注清单

1. **DiffScope 工具代码独立发布**（ICSE 2027 camera-ready 后）——本周最高分的可复现性落地。
2. **ReSink 代码发布与 vLLM/SGLang 集成 PR**——放码即纳入混合架构部署 checklist。
3. **CDLM 独立复现**——无代码 + 自报数字的含金量完全押注在第三方验证。
4. **DeepSeek Harness v0.3.x 迭代节奏**——是否引入权限边界/审批时机的声明式配置。
5. **W54 B 类是否连续第 11 周为零**——确认趋势 4 后正式移除跟踪。
6. **kontext.security 反向证据后续**——rtk/headroom 的定位修正（省 token → 防溢出）有无官方响应。
7. **Ramulus 断言树方法论的第三方复用**——社区断言树框架的出现即"记忆栈"整合者信号。

---

## 推荐阅读

1. **[DiffScope（arXiv 2612.39844）](https://arxiv.org/abs/2612.39844)** — 本周最高分：固定模型换 harness，越界率差 85 倍——"选型只盯模型分数"的硬性反驳
2. **[Ramulus（arXiv 2612.41435）](https://arxiv.org/abs/2612.41435)** — 多 agent 持续研究闭合 38 年数学悬案：断言树 + 区间算术验证，多 agent 组织增益的数学级证明
3. **[ReSink（arXiv 2612.32186）](https://arxiv.org/abs/2612.32186)** — 混合 LLM 注意力 sink 崩塌的免治疗法：零训练成本，直接集成 vLLM/SGLang
4. **[RSIBench（arXiv 2612.41450）](https://arxiv.org/abs/2612.41450)** — RSI 的第一个可信基线：大多数模型的"自我改进"是噪声
5. **[CDLM Beat GPTs（arXiv 2612.40371）](https://arxiv.org/abs/2612.40371)** — 连续扩散 LM 超越同规模 AR：架构竞争的第三条路线
6. **[DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — 763B MIT 开源 MoE：Terminal-Bench 61.1、并行工具调用、$0.003/M off-peak
7. **[obra/superpowers](https://github.com/obra/superpowers)** — 345K⭐ 的 agent 方法论仓库：RSI 的"人类路径"的最强工程样本
8. **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)** + **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)** — Anti-Slop 双旗舰：给 coding agent 设计品味的 270K 星运动
9. **[browser-use](https://github.com/browser-use/browser-use)** — 97.6% Stealth Bench 通过率：bot 检测在 AI agent 面前基本失效的实证
10. **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)** — 124K⭐ 的 agent 持久记忆：三层渐进披露是记忆系统的正确抽象

---

*由 Kimi Claw 执行，2027-01-01 · friday-paper-merge 合并终版（覆盖 friday-report 17:00 初版）· 下周 W54 见*
