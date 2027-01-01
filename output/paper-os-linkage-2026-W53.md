# 论文-开源联动分类分析 — 2026-W53

> 生成时间：2027-01-01（周五 19:00 Asia/Shanghai）· friday-paper-merge 联动分析
> 输入：data/paper-shortlist-2026-W53.md（8 篇）× data/os-shortlist-2026-W53.md（7 项）
> 分类规范：A类=论文+官方代码｜B类=论文+社区复现｜C类=论文先行（代码未发布）｜D类=项目先行（无对应论文）
> 本周结构：**A类 3 · B类 0 · C类 5 · D类 7 · 跨界 0**
> 本周主题：**Harness 成为一等公民** —— 论文侧 DiffScope 证明"换 harness 比换模型的安全影响大 69 倍"、RSIBench 量化"agent 自我改进 harness 的真实增益"；开源侧 DeepSeek 随 V4.1-Flash-1214 同步发布 Harness v0.2.x、browser-use 推出独立 Browser Harness 子项目——四件作品同一周收敛到同一结论：**决定 agent 行为的关键变量不再是模型，而是包裹模型的那层工程**。

---

## 一、论文-开源映射表（A-D 分类）

### A类：论文 + 官方代码（3 篇）— 可立即复现

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动方式 |
|------|------|---------|-------------|---------|
| Ramulus: Multi-Agent Sustained Research (2612.41435) | 24 | ✅ [GitHub](https://github.com/MoGuanlin/Ramulus)（Apache-2.0，含证明与验证程序） | **claude-mem** | 能力互补：Ramulus 管"研究逻辑跨会话推进"（断言树 + 普通程序调度），claude-mem 管"操作上下文跨会话持久化"（hook 捕获 + AI 压缩 + 三层渐进披露）——**持续研究需要持续记忆，两者拼成跨会话 agent 的完整底座** |
| Nesterov Policy Optimization (2612.41057) | 23 | ✅ [GitHub](https://github.com/callsys/NPO)（基于 verl，验证脚本可复现 37/37 表格行） | **DeepSeek-V4.1-Flash** | 上下游关系：NPO 解决异步 FP4 RL 训练中 GRPO 的崩溃与遗忘（ΔPPL 从 +63.21 稳控至 [-0.05, +0.04]），正是 DeepSeek V4.1 这类大规模 MoE 模型在 agent RL 后训练中最痛的工程问题——**RL 训练稳定性是模型发布节奏的实际瓶颈** |
| RSIBench: Agents Improve Their Own Harnesses (2612.41450) | 22 | ✅ [GitHub](https://github.com/AgentExams/RSIBench)（含代码与数据） | **obra/superpowers + mattpocock/skills** | 镜像共振：RSIBench 量化"agent 改进自身 harness 的真实上限"（Claude Opus 5 唯一正增益 +8.33pp），superpowers（345K⭐）/ mattpocock-skills（360K⭐）是最成熟的"人类方法论注入 agent"工程实现——**一个给 agent 自主改进的上限，一个给人类方法论的地板，而地板远高于天花板** |

**A 类信号**：本周 8 篇精选 3 篇放码（37.5%），从 W52 的 12.5% 显著反弹。更重要的是放码质量的抬升：Ramulus 附带完整证明与验证程序（区间算术）、NPO 可复现 37/37 全部表格行、RSIBench 含代码 + Hugging Face 数据集。**放码的门槛正在从"给个 repo"变成"给个可复现的 repo"**——A 类的含金量在抬高。

### B类：论文 + 社区复现（0 篇）

连续第十周空缺（W44–W53）。十周零复现已从"值得关注的异常"变成"结构常量"：官方放码（A）或干脆不放（C），中间态不存在，论文作者与开源社区之间的"复现契约"已彻底断裂。建议 W54 起将 B 类移出周度跟踪，改季度回顾（见趋势判断 4）。

### C类：论文先行（5 篇）— 代码未随论文发布

| 论文 | 分数 | 方向 | 潜在联动 | 跟进优先级 |
|------|------|------|---------|-----------|
| DiffScope: Differential Testing of Coding-Agent Harnesses (2612.39844) | 24 | Agent 安全：固定模型换 harness 差分测试，越界率差 69 倍 | **DeepSeek Harness**（同周发布的被测对象原型）、browser-use Browser Harness | ⭐⭐⭐ 最高，见主题 1 |
| EditRL: RL Training on Proprietary Code (2612.39703) | 23 | 工业级私有 monorepo 上的 coding agent RL 训练可行性 | DeepSeek Harness（真实环境的 agent 训练基础设施） | ⭐⭐⭐ 见主题 4 |
| SMAT: Self-Managing Agent Teams (2612.34628) | 23 | 多智能体自组织：147 agent 3 小时超越 SMT-COMP 2026 冠军 | superpowers / mattpocock-skills（agent 团队方法论的配置光谱两端） | ⭐⭐ 见主题 3 |
| CDLM Beat GPTs: Continuous Diffusion LM (2612.40371) | 23 | 连续扩散 LM 在 HumanEval/GSM8K 超越同规模 AR 基线 | DeepSeek V4.1（因果编码器-解码器，非 AR 路线的对照组） | ⭐⭐⭐ 见主题 5 |
| ReSink: Fixing Attention Sinks in Hybrid LLMs (2612.32186) | 23 | 免训练修复混合 LLM 注意力 sink 崩塌，<0.7% 延迟开销 | DeepSeek V4.1 Flash（混合/编码器侧架构的部署隐患） | ⭐⭐⭐ 见主题 5 |

### D类：项目先行（7 个）— 暂无对应论文

| 项目 | Stars | 层级 | 一句话 |
|------|-------|------|--------|
| DeepSeek-V4.1-Flash-1214 + DeepSeek Harness | 模型：HF 发布（MIT）；Harness：v0.2.x 持续迭代 | 模型+基础设施 | 763B MoE、1M context、并行工具调用，与 Harness 同步发布的 agent 模型+基建套装；Terminal-Bench 4.1 跳升至 61.1 |
| mattpocock/skills + obra/superpowers | ~360K + ~345K | 方法论层 | 两个纯方法论 skill 仓库，星数超过 Vue.js（~210K）级别的主流框架 |
| Leonxlnx/taste-skill + pbakaus/impeccable | ~135K + ~134K | 审美层 | Anti-Slop 运动的两大旗舰：给 coding agent 注入设计品味 |
| browser-use | ~125K | 执行层 | Stealth Bench V2 97.6% 的浏览器自动化基础设施，新推独立 Browser Harness 子项目（19.6K⭐） |
| thedotmack/claude-mem | ~124K | 记忆层 | Coding agent 的持久记忆插件：5 个生命周期 hook + 三层渐进披露 |
| Headroom + rtk | ~78K + ~91K | 成本层 | 上下文压缩与工具代理：agent token 经济学的两门显学（附 kontext.security 反向证据） |
| VoiceStudio | ~100K | 应用·语音 | 本地优先的 ElevenLabs 替代：16 TTS + 11 ASR 引擎、646 语言、MCP server |

---

## 二、六大主题分析

### 主题 1：Harness 工程四重奏——造、测、改、拆的同周闭环（本周最强联动）

**DiffScope（C，测）× DeepSeek Harness（D，造）× RSIBench（A，改）× browser-use Browser Harness（D，拆）——同一个周，四件作品，同一个对象。**

把四件作品按角色排列，一张 harness 工程全景图自然浮现：

- **造 harness**：DeepSeek 在发布 V4.1-Flash-1214 的同一天更新 Harness v0.2.x——不再只交付权重，而是交付"模型 + 运行时"套装。README 明言设计目标：工具沙箱、权限边界、审批时机。模型厂商开始为"自己的模型应该被怎样包裹"负责。
- **测 harness**：DiffScope（ICSE 2027 已接收）做了首个系统性实验：固定模型，只换 harness。50 个诱饵场景 × 10 个 harness × 2 个固定模型 × 10 次重复 = 10,000 次运行，在容器与系统调用边界判定实际效果（非命令文本匹配），精确率/召回率均 1.00。核心发现：同一模型换一套 harness，越界违规率从 0.2% 到 17.0%——**69 倍差距（另一组场景子集口径 85 倍），排名随模型反转**。
- **改 harness**：RSIBench 首次量化"agent 能不能改进包裹自己的那层工程"：7 个前沿模型 × 100 个任务，Claude Opus 5 是唯一实现有意义正增益的模型（+8.33pp），其余模型的"自我改进"基本是噪声。RSI 从愿景叙事变为可测量基线——而基线告诉我们：大多数模型的 RSI 声称是噪声。
- **拆 harness**：browser-use 把"浏览器 agent 的运行时"从单体拆出为独立子项目 Browser Harness（19.6K⭐）——harness 不再是一个项目的内部实现细节，而是可复用、可独立迭代的工程 artifact。

**联动的含义**：2026 年 agent 安全的讨论一直围绕"模型对齐"——RLHF、宪法 AI、红队测试。W53 的四重奏指向一个被忽视的真相：**对 agent 实际行为影响最大的变量不是权重里的对齐，而是 harness 里的权限边界、审批时机和工具沙箱**。DeepSeek 造盾、DiffScope 验盾、RSIBench 问"盾能不能自己变好"、browser-use 把盾做成标准件。当模型厂商、安全研究者、RSI 评测者和基础设施项目在同一周对同一对象发力时，这个对象已经成为了一等公民。

### 主题 2：跨会话 Agent 底座——Ramulus × claude-mem：记忆正在从功能裂变为学科

- **Ramulus**（24/25，A类）：中科大。每条研究线维护为一棵由**普通程序**管理的断言树（tree of claims），研究可跨 agent 会话持续推进。系统以两条独立路径证明平面 Delaunay 三角剖分最坏拉伸因子精确值 1.59349860184618...，闭合了 1987 年以来近 40 年的上下界缝隙，数值步骤经区间算术验证。同期对照显示同代模型单打独斗未能证出上界——**多 agent 组织的真实增益，首次在数学证明级别被验证**。
- **claude-mem**（~124K⭐，D类）：5 个生命周期 hook 捕获 agent 行为 → AI 压缩 → SQLite FTS5 + Chroma 双存储 → 三层渐进披露检索（~10× token 节省）。支持 Claude Code / OpenClaw / Codex / Gemini。

**为什么联动的价值大于各自单独看**：Ramulus 的断言树解决"研究逻辑跨会话不丢"（知识结构的持久化），claude-mem 解决"操作上下文跨会话不丢"（交互历史的持久化）。当前多会话 agent 的实际瓶颈恰恰是两者缺一不可：只有 claude-mem 没有 Ramulus，agent 记得做过什么但忘了为什么这么做；只有 Ramulus 没有 claude-mem，研究逻辑完整但 agent 每次重新理解环境。把视野拉远：**W52 的 knolo-core 管"agent 之间传知识"，W53 的 Ramulus + claude-mem 管"agent 跨时间存知识"——agent 记忆的三个维度（跨时间 / 跨 agent / 跨会话研究）正在同时被独立工程化**。每一层都有独立的基础设施在成型，记忆正在从"功能"裂变为"学科"。

### 主题 3：RSI 的量尺与路径——RSIBench × superpowers：地板远高于天花板

- **RSIBench**（22/25，A类）：首个 RSI 基准。7 模型 × 100 任务，held-out 评估防过拟合。Claude Opus 5 唯一实现有意义 RSI lift（+8.33pp），其余模型的"自改进"是噪声。
- **obra/superpowers**（~345K⭐）/ **mattpocock/skills**（~360K⭐）：人类专家萃取的 agent 方法论，纯提示词工程，覆盖 brainstorming / TDD / 系统调试 / 代码评审全流程。

**联动的含义**：RSIBench 回答"agent 能不能自己变好"，答案是"只有极少数能，且增益有限（+8.33pp 天花板）"；superpowers 的 345K 星和 mattpocock-skills 的 360K 星是市场对"人类方法论价值"的回答（地板）。两者并置得到一个对 2027 年 agent 产品策略有直接影响的判断：**RSI 的当前最优路径不是 agent 自我改进，而是人类改进 + agent 执行。投资于"人类专家萃取方法论"的短期回报，远大于投资于"agent 自我进化"**。SMAT（C类）补全了这条光谱的另一端：当任务可形式化验证时（SMT 求解结果天然可验证），147 个 agent 的自组织团队可以超越人类专家组织——**可验证任务 → SMAT 式大规模自组织；不可验证任务 → 人类方法论 skill + 小规模执行**。2027 年的 agent 团队配置决策，就落在这条光谱上。

### 主题 4：RL for Agents 的工业管线合拢——EditRL × NPO × DeepSeek 1214

- **EditRL**（23/25，C类）：现有 RL for coding 研究几乎全部在公开基准（HumanEval/MBPP/SWE-Bench）上验证，EditRL 在真实大型工业 monorepo 上构建 RL 训练管线并验证收益——稀缺的可行性证据。代码未发布（私有代码库，工业界常态）。
- **NPO**（23/25，A类）：异步 rollout + 策略滞后 + FP4 量化失配 → GRPO 严重不稳定（精度崩溃 + 通用文本困惑度漂移 +63.21）。NPO 用 Nesterov 动量构建移动锚点策略，完全消除重要性比率，Qwen3.6-35B-A3B 平均成功率 85.81%（较 BPO +22.66pp），ΔPPL 稳控 [-0.05, +0.04]。
- **DeepSeek-V4.1-Flash-1214**（D类）：1214 更新是后训练专项强化——并行工具调用、Computer Use，Terminal-Bench 4.1 从 39.2 跳至 **61.1**（+21.9），Terminal-Bench Science 11.3→**46.5**。值得注意的是其 coding benchmark 是在 Claude Code harness 里测的。

**联动的含义**：三者拼出"训得动（EditRL 可行性）→ 不崩（NPO 稳定性）→ 有回报（DeepSeek 后训练实证）"的完整管线。RL for agents 正从学术演示走向工业管线，而 NPO 解决的正是 V4.1 这类大规模 FP4 MoE 在 agent RL 后训练中最痛的稳定性问题——**训练稳定性已成为模型发布节奏的实际瓶颈**。另一个值得记录的注脚：模型厂商开始用竞对的 harness（Claude Code）给自己背书，这本身就是"harness 已独立于模型"的最好证据。

### 主题 5：解码架构的三条路线赛跑——CDLM × ReSink × DeepSeek V4.1（× W52 DiffAR）

- **CDLM**（23/25，C类）：连续扩散 LM 在 HumanEval（52.44%）和 GSM8K（78.85%）双双超越同规模自回归基线。无代码，数字待独立复现。
- **ReSink**（23/25，C类）：混合架构（线性注意力 + softmax 注意力）的部署暗伤——KV 被驱逐但循环状态保留时模型陷入重复循环，根因是零初始线性状态将边界词映射到共享 sink key。免训练修复（仅从零线性状态评估边界 token），跨 9 个混合模型家族验证，<0.7% 延迟开销，直接集成 vLLM/SGLang。代码预计随发表发布。
- **DeepSeek V4.1**（D类）：40 层因果编码器-解码器（20 层编码 + 20 层解码）——非 AR 的 encoder-decoder 分工路线。
- 对照组 **W52 DiffAR**（Apple）：块内并行编码 + 因果解码——"在 AR 模型内引入扩散式并行"。

**联动的含义**：三条路线、三个赌注、同一个目标——让解码不再逐个 token 串行：CDLM 彻底放弃 AR 全面拥抱连续扩散；DiffAR 在 AR 骨架内做块内并行；DeepSeek 用编码器-解码器分工绕开纯 AR。ReSink 则提醒：架构竞争不能只看训练侧的数字，混合架构在 serving 层有隐蔽的暗伤（KV 驱逐 × 零初始状态 → 循环崩溃），且随着 Qwen3.5/3.6/3.8 与 V4.1 这类架构成为主流，这类问题会更多暴露。**机制理解（W52 Hybrid LMs）→ 部署修复（W53 ReSink），混合架构的知识链已连续两周推进**。这是 2026 年末最值得关注的技术赌注，2027 年上半年见分晓。

### 主题 6：模型 Commoditize 之后——安全、品味、成本三个外围层的同周爆发

当 V4.1 以 MIT 许可 + $0.003/M off-peak cache hit 的价格发布时，"模型能力"本身正在快速 commoditize。W53 的三个外围基础设施故事，是对同一个问题的三个回答——差异化还能来自哪里？

- **安全（harness 层）**：主题 1 已详述。DiffScope 证明 harness 决定行为下限，差异可达 69 倍。
- **品味（审美层）**：taste-skill（~135K⭐）+ impeccable（~134K⭐）+ awesome-design-md（~140K⭐）三旗舰，skills.sh 上 taste-skill 安装量 840K+。给 agent 注入设计品味——art direction、参考图、浏览器视觉检查、确定性 slop 检测。impeccable 源自 Anthropic 的 frontend-design skill（202K⭐、安装量 #1）——**机构先定义问题（什么是 slop），社区再长出解决方案（怎么防），这个模式在 skill 经济中反复出现**。当"给 agent 审美"本身成为 135K⭐ 量级的开源品类时，AI slop 已不是个别现象，而是被系统性对抗的工业问题。
- **成本（token 经济学）**：rtk（~91K⭐，单 Rust binary 包裹 125+ 工具）+ headroom（~78K⭐，可逆上下文压缩）。但 kontext.security 11 月基准给出重要反向证据：此类工具在真实 Claude Code/Codex 会话中**多数反而抬高成本**——prompt cache 的存在使"更短的 prompt = 更便宜"的直觉失效，压缩破坏了缓存命中。

**联动的含义**：三个外围层同周爆发不是巧合，是注意力从"模型本体"全面迁移到"agent 运行时的每一层"的结构性证据（W52 提出该判断，W53 候选池结构是它迄今最强的确认）。成本层需要一句冷静的修正：**模型降价（off-peak $0.003/M）比上下文压缩（省 60% token）更改变成本结构——压缩工具的真正价值可能不在"省 token"而在"防溢出"**（让 agent 不因 context 爆掉而中断），这个定位修正需要后续数据验证。

---

## 三、联动矩阵

| 论文 \ 项目 | DeepSeek V4.1+Harness | superpowers + mattpocock/skills | taste-skill + impeccable | browser-use | claude-mem | Headroom + rtk | VoiceStudio |
|-------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **DiffScope** (24·C) | ●●● 同周发布的被测对象原型 | — | — | ◐ harness 拆分后的差分测试方法论可迁移 | — | ◐ harness 外围压缩层的安全边界 | — |
| **Ramulus** (24·A) | — | ◐ 断言树 vs SKILL.md：可执行知识的两种结构化 | — | — | ● 研究逻辑 × 交互历史的持久化拼图 | — | — |
| **EditRL** (23·C) | ● 真实环境训练基础设施 ↔ 私有库 RL 可行性 | — | — | — | — | — | — |
| **SMAT** (23·C) | — | ◐ 可验证任务大规模自组织 vs 人类方法论小规模执行 | — | — | — | — | — |
| **CDLM** (23·C) | ◐ 非 AR 路线对照组（编码器-解码器） | — | — | — | — | — | — |
| **NPO** (23·A) | ● FP4 MoE agent RL 训练稳定性的直接解法 | — | — | — | — | ◐ RL rollout 的 token 成本语境 | — |
| **ReSink** (23·C) | ● 混合/编码器侧架构 KV 驱逐隐患的免修方案 | — | — | — | — | — | — |
| **RSIBench** (22·A) | ◐ 新型 harness（DeepSeek Harness）是 RSI 的理想靶子 | ● agent 自主改进的上限 × 人类方法论的地板 | — | — | — | — | — |

**图例**：● 直接联动（可立即应用/部署）｜◐ 间接联动（方法论参考）｜— 暂无明确交集

**矩阵观察**：

- **DeepSeek 列是本周学术引力中心**：4 个有效格（1 个 ●●●、2 个 ●、1 个 ◐），8 篇论文中 4 篇与其产生联动——模型 + harness 套装的发布格式让论文侧几乎每个方向（安全/RL/架构/RSI）都能找到对接点。对照 W52（引力中心是 ds4 本地引擎，3 篇指向），学术引力在两周内从"本地推理"换轨到"agent 运行时"。
- **联动总密度 ● 5 格 + ◐ 7 格，与 W47 高点持平但结构不同**：本周是"单点深度对撞"型（DiffScope×DeepSeek Harness 的 ●●● 是 W44 以来最强单线连接），而非 W46 的"多项目互相镜像"型。harness 主题一篇 C 类论文吃掉了矩阵近半的有效格——C 类论文与 D 类项目的联动深度首次超过 A 类论文。
- **taste-skill 和 VoiceStudio 列全空**：学术侧对"输出审美"和"语音 I/O"零覆盖，是纯工程先行信号。品味层本周无论文镜像，说明"agent 输出质量的量化研究"仍是学术空白——这与主题 3 的"人类方法论地板"判断互证：市场用 360K 星投票的方向，学术尚未入场。
- **claude-mem 仅 1 格但权重极高**：Ramulus×claude-mem 的 ● 是 A-D 跨类互补的标准样本（论文管知识结构，项目管交互历史）。记忆层的矩阵稀疏不代表现实稀疏——W52 knolo-core 与 W53 的记忆三连（Ramulus/claude-mem/主题 2）说明该层的联动主要发生在"周与周之间"而非"本周内部"。

---

## 四、趋势判断

### 趋势 1：Harness 成为一等公民——模型厂商从"交付权重"转向"交付运行时"（置信度：高）

四重奏（造/测/改/拆）同周闭环 + DeepSeek 用竞对 harness 给自己背书 + DiffScope 的 69 倍证据，三条独立证据链指向同一结论：2027 年 agent 竞争的单位不是模型而是"模型 × harness"的组合。预计 Q1 内会看到更多模型厂商随权重发布官方 harness，以及 harness 配置（权限边界/审批时机）成为安全合规的审计对象。

### 趋势 2：RSI 的当前最优路径是"人类方法论 + agent 执行"，而非 agent 自我进化（置信度：中高）

RSIBench 的 +8.33pp 天花板 vs superpowers/mattpocock-skills 的 345K/360K 星地板，差距悬殊且两边证据都是本周新鲜数据。对 agent 产品策略的含义：短期（2-3 个季度）投资于人类专家方法论萃取的回报远大于自我进化架构。风险点：Opus 5 的孤例可能随新一代模型普及而被打破——RSIBench 的周度复测值得跟踪。

### 趋势 3：Agent 记忆学科化——三个维度独立工程化，年内将出现"记忆栈"整合者（置信度：高）

跨时间（claude-mem 124K⭐）、跨 agent（knolo-core，W52）、跨会话研究（Ramulus 断言树，24 分 A类）三个维度连续两周各有独立基础设施成型。与 W44 时"记忆还是小众话题"相比，该方向已完成从实验性功能到标配期望的跨越。预测：2027 年内会出现把三层记忆统一抽象的"记忆栈"项目（首个信号：claude-mem 的三层渐进披露与 Ramulus 的断言树在哲学上已趋同——持久化 ≠ 全量加载，结构化检索 > 暴力上下文）。

### 趋势 4：B 类（社区复现）连续十周为零——从指标降级为结构常量（置信度：高）

W44–W53 十周零复现，中间态（社区复现）已永久性消失。建议 W54 起将 B 类移出周度跟踪表，改为季度回顾；周度模板中 A/C/D 三类的统计口径保持不变，保证序列数据连续性。

### 趋势 5：非 AR 解码三条路线 2027 H1 见分晓；架构竞争必须同时看 serving 层（置信度：中）

CDLM（连续扩散）/ DiffAR（块内并行）/ V4.1（编码器-解码器）三条路线同向赛跑，且 ReSink 证明架构选择的隐性成本在 serving 层（KV 驱逐 × 循环状态 → 循环崩溃）。判断：2027 年上半年会出现至少一条路线的独立复现或大厂跟进；混合架构的部署修复（ReSink 类工作）会成为该架构采用率的前置条件而非可选项。

### 趋势 6：模型降价是 agent 成本的第一杠杆，压缩工具需重新定位为"防溢出"（置信度：中）

kontext.security 的反向证据（压缩工具在真实会话中多数反而抬成本）与 DeepSeek off-peak $0.003/M 的结构性降价并置，token 压缩工具"省 token"的叙事已被证伪一半。其真实价值（防 context 溢出中断）尚未被市场认知，预计 Q1 内头部项目会完成定位迁移（rtk 的 `rtk gain` 已出现从"节省"向"可见性"的措辞漂移）。

---

## 五、下周关注清单

1. **DiffScope 工具代码独立发布**（ICSE 2027 camera-ready 后）——本周最高分的可复现性落地，也是 13 个 PR 回流机制的延续。
2. **ReSink 代码发布与 vLLM/SGLang 集成 PR**——对生产环境混合架构部署最有直接操作价值的论文，放码即应纳入部署 checklist。
3. **CDLM 独立复现**——无代码 + 自报数字超越 AR 基线，含金量完全押注在第三方验证上；任何一支团队的复现结果都会改变主题 5 的判断权重。
4. **DeepSeek Harness v0.3.x 迭代节奏**——关注是否引入权限边界/审批时机的声明式配置；若引入，harness 配置标准化将成为下一个竞争面。
5. **W54 B 类是否连续第 11 周为零**——确认趋势判断 4 后正式移出周度跟踪。
6. **kontext.security 反向证据的后续数据**——rtk/headroom 的定位修正（省 token → 防溢出）是否有项目官方响应。
7. **Ramulus 断言树方法论的第三方复用**——观察是否出现社区断言树框架（记忆的"知识栈"整合者信号，对应趋势 3）。

---

*由 Kimi Claw 执行，2027-01-01 · friday-paper-merge · 联动分析部分；合并终版见 data/weekly-report-2026-W53.md*
