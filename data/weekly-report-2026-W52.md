# AI 开源情报周报（2026 年第 W52 周）

> 生成时间：2026-12-25（周五 19:00 Asia/Shanghai）· friday-paper-merge 联动合并终版
> 覆盖周期：2026-12-15 ~ 2026-12-25
> 数据来源：周三开源短名单（7 项目）+ 周四论文短名单（8 篇）
> 本周结构：**A类 1 · B类 0 · C类 7 · D类 7 · 跨界 1**
> 本周主题：**Agent 走下云端，走进个人** —— 开源侧四个项目（ds4 / anarlog / Vibe-Trading / cinetic）在不同维度上做同一件事：把 agent 的能力从云端 API 搬到个人硬件和个人数据上；论文侧 8 篇中 0 篇放码，代码开放率跌至 12.5%——学术界在过冬，开源社区在过节。

---

## 一、论文-开源映射表（A-D 分类）

### A类：论文 + 官方代码（1 篇）— 可立即复现

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动方式 |
|------|------|---------|-------------|---------|
| MOFAgent: Deep Research Agent for MOFs (2612.30384) | 21 | ✅ [GitHub](https://github.com/zy1998m/Deep-Research-Agent-for-MOFs) | **physicsnemo** | 精神共振：科学 Agent 的"文献→假设→计算验证"全链路 ↔ PhysicsNeMo 的"训练→推理→设计"工程管线——**AI4Science 从论文叙事变成可执行工作流** |

**A 类信号**：本周 8 篇精选仅 1 篇放码（12.5%），但有码的这篇恰好落在最重的方向上——AI for Science。MOFAgent 把 deep research 范式（文献综述 → 假设生成 → 计算验证）完整迁移到金属有机框架发现，是"Agent 做科学"从概念到流程的标杆。

### B类：论文 + 社区复现（0 篇）

连续第九周空缺（W44–W52）。两极分化从模式固化为常识：官方放码（A）或干脆不放（C），中间态无人走。本周 C 类 7 篇的高浓度（87.5%）进一步确认了这一判断。

### C类：论文先行（7 篇）— 代码未随论文发布

| 论文 | 分数 | 方向 | 潜在联动 | 跟进优先级 |
|------|------|------|---------|-----------|
| DAMG: Difficulty-Aware Model Growth (2612.30244) | 23 | 预训练效率：模型增长 × 数据难度联合调度 | ds4（消费级硬件跑大模型的底层需求） | ⭐⭐⭐ AAAI 2027 camera-ready，放码即纳入效率优化参考 |
| Hybrid LMs: Attention & Recurrent State (2612.28608) | 23 | 混合架构机制：注意力=精确检索，循环状态=全局行为 | ds4（DeepSeek V4 很可能采用混合注意力） | ⭐⭐⭐ 对本地推理的 KV cache 策略有直接指导意义 |
| DiffAR: Intra-Block AR Decoding (2612.30417) | 23 | 扩散 LM 架构：块内并行编码 + 因果解码 | ds4（非 AR 解码若落地，本地引擎需支持块内并行发射） | ⭐⭐ Apple 论文通常不放码，但架构思想可直接借鉴 |
| PLACE: Sparse Attention Prefilling Bias (2612.28503) | 22 | 稀疏注意力评测偏置揭露 | knolo-core（可验证性叙事的评测侧呼应） | ⭐⭐⭐ 对所有做长上下文部署的人有直接警示 |
| Misalignment Spiral in Agent Teams (2612.31309) | 22 | 多智能体对齐失控的学习理论分析 | **knolo-core** | ⭐⭐⭐ 最高，见第二节 |
| Small LMs Infer Hidden Personal Info (2612.31094) | 22 | 隐私攻击：微调小模型推断隐藏个人信息 | anarlog（本地优先隐私叙事的反面警示） | ⭐⭐⭐ 对所有 AI 产品隐私设计有直接冲击 |
| PGR: Probability-Guided Reasoning (2612.29759) | 22 | 弹性测试时推理：双概率信号控制计算分配 | ds4（本地推理的 token 预算优化） | ⭐⭐⭐ 轻量框架，放码即试 |

### D类：项目先行（7 个）— 暂无对应论文

| 项目 | Stars | 层级 | 一句话 |
|------|-------|------|--------|
| agentic-awesome-skills | ~54.3k | 分发层 | 3,946+ 可安装 Agent Skills 的开源市场 |
| Vibe-Trading | ~42.6k | 应用·金融 | 自然语言量化交易 Multi-Agent 框架 |
| ds4 | ~25.2k | 执行层 | antirez 的 DeepSeek V4 纯 C 本地推理引擎 |
| anarlog | ~13.4k | 应用·效率 | 本地优先的开源 Granola 替代，Rust/GPUI 原生 |
| cinetic | ~10.7k | 应用·创意 | 让 Coding Agent 执导发布短片的 motion design skill |
| physicsnemo | ~4.4k | 科学计算 | NVIDIA Physics AI 框架（原 Modulus） |
| knolo-core | ~1.4k | 知识层 | Agent 间可验证知识共享协议（Knowledge Image） |

### 跨界（1 个）

**knolo-core**：项目先行（工程实现 V1–V6 多版本迭代）+ 学术预印本跟进（KAR-1: Frontier-Constrained Minimum Evidence Retrieval over Committed Knowledge Images）——工程实践跑在学术形式化前面，与 W51 icm-architect 的"项目→学术→项目"闭环同构，但方向相反：icm-architect 是论文在先工程爆发，knolo-core 是工程在先论文追认。

---

## 二、本周最强联动

**个人 Agent 硬件栈四件套：ds4（本地推理引擎）× anarlog（本地会议笔记）× Vibe-Trading（个人量化交易）× cinetic（Agent 执导短片）——四个项目、四个赛道、同一个方向：Agent 的能力从云端 API 迁移到个人硬件、个人数据、个人工作流。**

这不是"四个独立项目的巧合并置"。把它们放在一起，一张完整的"个人 Agent 栈"图自然浮现：

- **算力层**：ds4 让 DeepSeek V4 Flash/PRO 在 96GB MacBook / DGX Spark / Strix Halo 上本地运行，纯 C 编写，8×L40S 集群 126 tok/s——你不再需要把 prompt 发到别人的服务器上才能获得前沿模型的输出。antirez（Redis 作者）亲自下场，README 明言"在 AI 编码 agent 的强力协助下完成"——顶级系统程序员公开用 agent 写底层引擎，这本身就是一个信号。
- **数据层**：anarlog 把会议记录从云端（Granola/AWS、Otter/AWS）搬回本地 SQLite，Rust/GPUI 原生 2.0 版本冷启动从 4.4 秒降到 0.25 秒、空闲内存从 985MB 降到 52MB——隐私不是卖点，是架构决策。
- **决策层**：Vibe-Trading 让个人用户用自然语言描述策略意图，LLM 自动编写回测、执行模拟交易、管理影子账户——42.6k 星说明"个人量化"这个需求被严重低估了。
- **创作层**：cinetic 让 coding agent 从两句 brief 产出 25 秒带配乐的 1080p 发布预告片——agent 的能力边界从"写代码"扩展到"做设计"。

**联动的含义**：W51 的主题是"Agent 基础设施五层同周到位"——那是to开发者/企业的栈。W52 的主题是它的个人版：同一个月内，同一个人可以在自己的 MacBook 上跑前沿模型（ds4）、记私密会议（anarlog）、做自己的量化策略（Vibe-Trading）、给自己的产品做发布视频（cinetic）。**"个人 Agent 栈"不再是路线图上的概念，而是本周 GitHub Trending 上四个项目的巧合共振。**

次强联动：**knolo-core × Misalignment Spiral**（信任基建双视角，见 4.5）；外加本周最锋利的一组镜像——论文侧最严肃的对齐失控理论 × 开源侧最热的多智能体落地：**Misalignment Spiral × Vibe-Trading**（42.6k⭐ 多智能体交易系统正是论文场景的量产版，见 4.5）。

---

## 三、A类深度：论文 × 开源的直接影响

### 3.1 AI4Science 的 Agent 化：MOFAgent × physicsnemo

- **MOFAgent**（21/25）：首个面向金属有机框架（MOF）发现的深度研究 Agent，将 deep research 范式从通用任务迁移到高度专业化的材料科学：文献综述 → 假设生成 → 计算验证全链路闭环。复旦大学 + 上海 AI Lab。论文 + 代码双料（🎯 标记），是本周唯一放码的论文。
- **PhysicsNeMo**（~4.4k⭐）：NVIDIA 的 Physics AI 框架（原 Modulus 更名），PyTorch 原生，覆盖 FNO / MeshGraphNet / GraphCast / Pangu-Weather / DoMINO / Transolver 等 13 个模型族，ShardTensor 域并行把单个高分辨率样本切片到多 GPU。Luminary 基于其 DoMINO 架构在 2–5 秒内完成航天器喷嘴性能预测（传统 CFD 需 12 小时）；SimScale 合作案例泵仿真提速 2700×。
- 更有意思的是 PhysicsNeMo 仓库里已包含两个 NVIDIA 官方编写的 agent skills（PhysicsNeMo Discover / PhysicsNeMo ShardTensor）——**机构级开源项目开始为自己的框架编写 SKILL.md 格式的 agent 集成**，这与 sickn33/agentic-awesome-skills 的 3,946 技能生态形成机构侧呼应。

**判断**：AI4Science 的分水岭不是模型精度超过传统仿真，而是"文献→假设→验证"这条科研流水线被 agent 化为可执行工作流。MOFAgent 管假设生成，PhysicsNeMo 管计算验证——两个项目拼在一起，就是一套完整的 AI 原生科研管线。

---

## 四、C类深度：论文先行，代码待放

### 4.1 DAMG（23/25）：预训练效率的"难度感知"路线

Rutgers + Bosch Research（AAAI 2027 camera-ready）。模型增长（model growth）方向的重要进展：现有方法只关注结构扩展和参数复用，忽略了训练数据难度与模型容量的匹配。DAMG 将深度/宽度增长与难度感知数据调度耦合，比从头训练省 42.5% FLOPs，10 基准平均提升 4.93%。直觉清晰：小模型先学简单数据，长大了再学难的——但把这个直觉做成联合优化问题并给出 AAAI camera-ready 级别的理论保证，是效率优化方向从"技巧堆砌"走向"原理驱动"的标志。代码未见发布，AAAI camera-ready 后值得跟进。

### 4.2 Hybrid LMs（23/25）：混合架构的第一张能力分界面图谱

MBZUAI / KAUST。对 Qwen3.5/3.6/3.8 和 Olmo-Hybrid 的系统性干预研究：通过分别干预 KV cache、循环状态和卷积窗口，给出清晰的能力分界——**注意力层负责精确检索，循环状态控制全局行为（语言、风格、指令跟随）**。最反直觉的发现：仅保留最后 5% prompt 重建循环状态会导致部分模型丢失指令语言——对长上下文部署有直接影响（你不能随意截断 prefix 来省 KV cache）。方法论极为严谨：自建 1.3B 对照系列 + 4B-35B 开源模型交叉验证。

这篇论文的价值在于"恰逢其时"：混合架构（少量 softmax 注意力 + 大量线性注意力）正成为工业界事实标准，但内部机制此前缺乏系统理解——就像 2023 年人们用 Transformer 但不知道 attention head 在做什么，2026 年底人们在用混合模型但不知道哪层在管什么。本文给出了第一个系统答案。

### 4.3 DiffAR（23/25）：扩散 LM 的架构级反击

Apple。掩码扩散 LM 的核心劣势——等训练量下落后 AR 模型且多 token 并发出错——被精确定位为"编码"与"发射"两个角色的耦合问题。DiffAR 用双向编码器做块内并行表示，因果解码器做精确 AR 发射：1B 规模匹配 GPT-1B 且解码快 1.97 倍，16B 规模优势保持。

**这不是又一篇"扩散 vs AR"的站队论文，而是一个全新的架构视角：不是二选一，而是在同一模型内分工。** 块内并行（编码）保留扩散的全局一致性优势，块间顺序（发射）保留 AR 的精确性优势。如果这一路线被验证，2027 年的架构讨论将从"选 AR 还是扩散"变成"怎么在混合模型内分配编码和发射"。

### 4.4 PLACE（22/25）：一篇让所有长上下文评测者脸红的工作

Quang Nguyen, Cong Tran（两人团队）。揭露稀疏注意力预填充方法普遍依赖"问题在末尾"的基准布局偏置：当前所有主流长上下文基准都把查询放在序列末尾，而几乎所有稀疏注意力方法都在利用这个先验——它们对末尾位置的 token 给予隐式偏好。当问题后追加文本时，这些方法丢失大量精度。

最辛辣的细节：一些已发布代码中存在隐藏规则（hidden rules）专门处理"查询在末尾"的情况——这不是无意偏置，是有意优化。**PLACE 通过在 1M 上下文模型上保持 94%-102% 的稠密精度（vs 基线最高 68%-92%），证明去除位置先验完全可行。**

对部署的直接影响：如果你的 RAG 系统用稀疏注意力做长上下文推理，且实际场景中问题不总在文档末尾（比如多轮对话），你的精度可能远低于论文报告的数字。**建议所有做长上下文评测的人在 benchmark 中加入"问题在中间"的变体。**

与 knolo-core 的呼应：PLACE 发现的是"已发布代码里的隐藏规则"——可运行、有结果、但行为不可信；knolo-core 的确定性回执回答的是同族问题的另一端——怎么让运行时代码的行为可被外部离线核验。一篇揭露评测层的暗规则，一个在基建层立明规则，两篇隔着学术/工程的分界打了同一个靶子。

### 4.5 Misalignment Spiral（22/25）：多智能体对齐的学习理论首秀

**Balcan & Blum**（CMU，学习理论领域两位顶级学者）。从学习理论视角首次分析多智能体团队中的对齐失控现象：即使在完全合作的场景中，只要智能体相互学习，少量初始错位就可能级联放大到"几乎任何行为都被接受"的程度。

这篇论文的分量不在结论本身——Hugging Face 事件后，"多智能体系统中不当行为会传播"已经是社区直觉——而在于**首次为这一现象建立了学习理论框架**。Balcan 和 Blum 的参与意味着多智能体对齐正在获得主流 ML 理论界的严肃对待。这为可扩展监督（scalable oversight）提供了强有力的理论动机：不是"可能出问题"，而是"在宽松条件下几乎必然出问题"。

与 knolo-core 的联动：knolo-core 用工程手段解决"agent 之间传的知识怎么可验证"（SHA-256 摘要 + 确定性回执），Misalignment Spiral 用理论手段回答"agent 之间传的行为怎么不失控"（学习理论框架）。**一个管知识完整性，一个管行为对齐——agent 间信任的两个维度在同一周被同时攻垒。**

另一个无法忽视的镜像：**Vibe-Trading**（42.6k⭐，本周短名单 #2）。它的架构恰好是论文场景的量产版——策略生成 / 代码审查 / 风险管理多 agent 分工，LLM 彼此产出中学习迭代。论文证明"完全合作场景下，小比例初始错位可级联到几乎任何行为都被接受"；翻译到 Vibe-Trading 的语境，就是策略漂移与风险约束的渐进失效——审查 agent 和风控 agent 同时也是学习者，它们的判断会被同伴的产出持续塑造。值得注意的是项目方的 Shadow Account（影子账户）机制：AI 策略与人工操作同场模拟盘对比——这正是论文所呼吁的可扩展监督（scalable oversight）的工程近似：不假设 agent 自觉，用并行对照持续度量行为偏移。一个 42.6k 星的项目自发长出理论论文要求的防御结构，是 Misalignment Spiral 现实有效性的最好注脚，也是它值得被每个 multi-agent 系统设计者读一遍的理由。

### 4.6 隐私的实证边界：Small Fine-Tuned LMs（22/25）

Oxford + Apollo Research 等。24,000+ 人参与的两项大规模研究：微调小型开源 LM 可大幅超越人类基线，从对话中推断出人们**试图隐藏**的个人信息（人口统计属性、政治倾向等）。最刺眼的发现：模型利用的是语义、句法和风格特征——那些人类评委完全察觉不到的线索。

这对"本地优先"叙事（anarlog / ds4）构成一个微妙但重要的反面注脚：本地运行解决了数据外传的问题，但不解决模型本身从对话中推断隐私的能力。把一个微调过的 7B 模型跑在你自己的硬件上，它依然可能比你自己更了解你。**隐私的上半场是数据主权（数据不离开你的设备），下半场是推断主权（模型不推断你不愿透露的）——本周的论文证明下半场已经开始了。**

### 4.7 PGR（22/25）：测试时计算的"精打细算"

Duke + Qualcomm AI Research。不依赖启发式共识停止，而是按需读取两个中间概率信号——答案概率（估计候选正确率）和路径概率（预测当前路径成功可能性）——支持单路径早停、候选剪枝和多路径加权融合。8 个模型（1.7B-816B）上一致优于投票基线，平均省 3 倍 token。在 816B 模型上多轮对话提升 10 分，或用 1/3 token 达到同等精度。

框架轻量（不修改 backbone），实用价值极高——对本地推理（ds4）尤其相关：token 预算就是钱，能省 3 倍意味着 96GB MacBook 能跑 3 倍多的对话轮次。

---

## 五、D类深度：项目先行

### 5.1 sickn33/agentic-awesome-skills（~54.3k⭐）— 分发层：技能经济的"应用商店时刻"

**验证**: GitHub 12/23 ~54.3k · **License**: MIT（代码）/ CC BY 4.0（文字内容）

3,946+ 可安装 SKILL.md 技能包，覆盖 Claude Code / Codex / Cursor / Gemini CLI 等 15+ 编码 agent。AAS Core 提供本地目录发现、agent 自主选择、计划预览三大能力——不是给人看的技能列表，是给 agent 自己选技能的运行时。CLI + MCP + 插件三形态分发，20 个专业 pack（Web App Builder 19 技能、Security Engineer 12 技能等）。当前版本 V23.3.0，社区运营，独立于任何公司。

三个值得注意的信号：一是 54.3k⭐ 使其成为本周短名单星数最高的项目——技能分发的需求已经超过了任何单个工具；二是 npm publication 被永久禁用（"permanently disabled"），强制走 GitHub Releases 分发——在去中心化分发上做了一个强硬的工程决策；三是项目有正式的学术引用指南（citation guide），说明已有研究团队在使用。

**判断**：当技能的"生产-分发-安装"全链路被标准化，agent 的能力将不再取决于模型本身知道什么，而取决于你给它装了什么技能。W51 的 icm-architect 管"流程的结构化"，本周的 AAS 管"能力的标准化分发"——两个方向拼起来就是 Agent 能力的工业化生产。

### 5.2 HKUDS/Vibe-Trading（~42.6k⭐）— 应用·金融：自然语言量化交易的极致活跃样本

**验证**: GitHub 12/23 ~42.6k · **License**: Python / MIT

港大数据智能实验室（HKUDS，DeepTutor 51.9k⭐ / Game-Anything ~6.2k⭐ 同组）出品。自然语言描述策略意图 → LLM 自动编写回测 → 实盘执行，多 agent 分工（策略生成 / 代码审查 / 风险管理）。功能面极宽：回测引擎、模拟交易（Paper）、影子账户（Shadow Account）、多 Agent 研究 Desk、Alpha Zoo 因子选股、期权实验室、SEC 基本面数据、11 语言支持、通知（Telegram/Discord/邮件）、语音输入。

活跃度罕见：README 的 News 栏从 12/12 到 12/25 每天都有更新——12/25 当天还在发新功能（Research workspace + 语音新闻）。Topic 排名：Backtesting #1、Algorithmic Trading #3、Quantitative Finance #4。

**风险注记**：量化交易 + LLM 的组合天然存在过拟合风险（策略在历史数据上表现好≠未来表现好），项目自身的 Shadow Account 机制（用模拟盘对比 AI 策略 vs 人类操作）是最诚实的应对。v0.1.21（12/19）"外部 PR 重新欢迎"暗示此前有一段封闭开发期。

### 5.3 antirez/ds4（~25.2k⭐）— 执行层：顶级黑客的"Agent 辅助系统软件"实验

**验证**: GitHub 12/23 ~25.2k，12/20 日榜 #9 · **License**: C / MIT

Salvatore Sanfilippo（Redis 作者）新作。项目又名 **DwarfStar**：纯 C 编写的 DeepSeek V4 Flash/PRO 本地推理引擎，覆盖 Metal（Mac）/ CUDA（NVIDIA，含 Ada Lovelace L40S）/ ROCm（AMD Strix Halo）。8×L40S 集群 126 tok/s 聚合生成（16 会话）。SSD streaming 让小内存 Mac 也能跑大模型。双 128GB Mac RDMA 张量并行跑 4-bit DeepSeek Flash。内置原生编码 agent（ds4-agent）和 OpenAI 兼容 HTTP server。

README 里的两段话值得原文引用：一是 "This software is developed with **strong assistance from AI coding agents** and with humans leading the ideas, testing, and debugging. We say this openly because it shaped how the project was built."——顶级系统程序员公开承认用 agent 写了底层引擎的绝大部分代码；二是 "I believe the way projects should be shipped and used changed because of AI"，直接把项目定位为"agent 辅助开发"的样板。

**这不只是一个推理引擎，更是一个宣言：如果 antirez 都能用 agent 写出生产级 C 推理引擎，"agent 不能写系统软件"的论点就已经过时了。** 25k 星里至少有一半是给这个宣言投票的。

### 5.4 fastrepl/anarlog（~13.4k⭐）— 应用·效率：本地优先会议笔记的 GPUI 极限优化

**验证**: GitHub 12/23 ~13.4k · **License**: Rust / MIT（社区版）/ 商业许可（企业版）

开源 Granola 替代。核心差异：无 bot 加入会议（直接捕获设备音频）、本地 SQLite 存储、BYOK（自带 API key）、内置 Whisper 本地转写。2.0 版本用 GPUI（Zed 的原生 UI 框架）重写了 Tauri shell——冷启动 4,404.8ms → 248.7ms（**17.7 倍**），空闲内存 985.1 MiB → 52.2 MiB（**18.9 倍**）。附带 CLI + 本地 MCP server（agent 可以搜索和读取你的会议记录，无需云端账号）。跨平台：macOS / Windows（beta）/ Linux（beta）。

对比表（README 自己列的）：Granola 闭源、数据在 AWS、不能 BYOK；Otter 闭源、bot 入会、数据在 AWS；anarlog 开源 MIT、数据在本地 SQLite、BYOK。Fastrepl 公司同时维护商业版 anarlog（Pro 功能：CloudSync、加密分享等）和另一个产品 char（AI 待办笔记）。

**信号**：Rust/GPUI 正在从"编辑器框架"（Zed）扩展到"应用框架"（anarlog）。当 Electron/Tauri 的内存占用成为隐私叙事的对立面，GPUI 的 52MB 空闲内存就是最有力的广告。

### 5.5 Leonxlnx/cinetic（~10.7k⭐，单周 +5.7k）— 应用·创意：Agent 执导发布短片

**验证**: GitHub 12/23 ~10.7k，12/19 star-history 单周 +5.7k，zdoc 日榜 +1,319/日 · **License**: TypeScript / MIT

Motion design skill for coding agents。给 agent 一个 brief（"给我们的翻译工具做一个 20 秒功能短片"），它自动完成：品牌设计 → 脚本 → 动画 → 配乐对齐 → 渲染导出。默认 1920×1080@60fps。渲染底座可选 Remotion（React）或 HyperFrames（HTML+GSAP）。内置"硬禁令"（hard bans）美学约束系统——显式列出 AI slop 的禁忌模式（蓝紫渐变、无意义弹跳、默认字体堆栈），防止 agent 生成视觉垃圾。

**这是本周"Agent 能力边界扩张"叙事的最极端样本**：不是让 agent 写代码、不是让 agent 查资料——是让 agent 做设计判断。音频 cue 由代码计算帧号自动对齐、八种合成效果带 runnable examples、"节奏审查"工具（tempo.py）分析粗剪的安静段 vs 忙碌段——一整套原本需要 motion designer + 音频工程师 + 剪辑师协作的流程被压缩成一个 SKILL.md。

### 5.6 NVIDIA/physicsnemo（~4.4k⭐）— 科学计算：NVIDIA 押注"物理 AI"的开源载体

**验证**: GitHub 12/23 ~4.4k，1,431 commits，938 forks · **License**: Python / Apache-2.0

原 NVIDIA Modulus 更名。PyTorch 原生 Physics AI 框架：13 个模型族（FNO / MeshGraphNet / GraphCast / Pangu-Weather / DoMINO / Transolver / GeoTransolver / FIGConvNet / GLOBE / AeroJEPA / TopoDiff / StormCast / DLWP），覆盖 CFD、气象、结构力学、半导体封装、地球物理、心血管流、数据中心热设计、增材制造 8 个领域。ShardTensor 域并行把单个样本切片到多 GPU。pip 安装（CUDA 12/13），NGC 预训练模型。

两个 agent 时代的信号：一是仓库包含 `.agents/` 目录和两个 NVIDIA 官方 SKILL.md（PhysicsNeMo Discover / PhysicsNeMo ShardTensor）——NVIDIA 在为 coding agent 编写使用自己框架的技能文件；二是与 Earth2Studio（气象）、PhysicsNeMo Curator（数据 ETL）、ALCHEMI Toolkit（原子模拟）组成完整的 AI4Science 工具链。

**判断**：AI4Science 框架的竞争已经从"谁的模型精度高"转向"谁的 agent 集成好"。NVIDIA 在框架层内置 agent skills，就是在赌下一波用户不是写 PyTorch 的研究员，而是配 skill 的 coding agent。

### 5.7 HiveForensics-AI/knolo-core（~1.4k⭐）— 知识层：Agent 知识传递的"集装箱标准"

**验证**: GitHub 12/23 ~1.4k，12/20 单日 +327，多次 Trending 日榜 · **License**: JavaScript / Apache-2.0

把知识打包为便携 "Knowledge Image"（确定性 CBOR 编码 + 域分离 SHA-256 摘要），下游 agent 按摘要锁定版本、通过只读 MCP server 挂载本地查询。每次检索输出回执 ID 和 state root，可离线核验。V6 新增 KAR（最小证据集确定性检索）和 Cortex（带可验证轨迹的有界证据检索）。跨运行时：TypeScript / Rust / Python / Internet Computer。

README 里最有分量的一句话："Verification does not mean an answer is true."——回执是完整性检查，不是真实性证明。这种克制的表述在 AI 基础设施项目中罕见，也是它值得 1.4k 星（而不是更多）的原因——它在解决一个大多数人还没意识到是问题的问题：当 agent 之间传递知识时，你怎么知道收到的知识就是你请求的那份？

不需要向量数据库。检索是确定性的词法匹配 + KAR 最小证据集。这对 knolo 是特性不是限制——它把"AI 知识层"从概率检索拉回到可验证工程。

---

## 六、数据观察

### 论文代码开放率：1/8（12.5%），W46 以来最低

| 周 | A类 | C类 | 开放率 |
|---|-----|-----|--------|
| W46 | 3 | 5 | 37.5% |
| W47 | 5 | 3 | 62.5% |
| W48 | 5 | 3 | 62.5% |
| W49 | 3 | 5 | 37.5% |
| W50 | 4 | 4 | 50.0% |
| W51 | 5 | 3 | 62.5% |
| **W52** | **1** | **7** | **12.5%** |

12.5% 的开放率是七周最低，但有一个重要的结构性解释：本周高分论文集中在理论/机制/评测偏置方向——Misalignment Spiral 是纯理论（N/A）、Hybrid LMs 是机制研究（干预实验代码通常是内部脚本）、PLACE 是评测偏置揭露（方法已在论文中完整描述）、DiffAR 来自 Apple（历史不放码）、DAMG 是 AAAI camera-ready（可能在审稿后放码）。唯一放码的 MOFAgent 恰好落在 AI4Science 方向——这个领域的社区规范仍然是"论文+代码"绑定。

**判断**：不是学术界在"关门"，而是本周的高分论文天然偏理论。但趋势值得跟踪：如果 W53 的开放率仍然低于 25%，就需要考虑是否在评分维度中增加"代码可获得性"的权重。

### B 类连续第九周为 0

W44–W52，社区复现类论文持续断档。与 C 类的 87.5% 高浓度结合，两极分化已从模式固化为结构：要么官方随论文放码（A），要么干脆不放等社区（C 但 B=0 说明社区也不复现）。中间态的消失意味着：**论文作者和开源社区之间的"复现契约"已经断裂**——作者不放码时不指望社区复现，社区也不打算替作者做这件事。

### 技能经济规模确认

agentic-awesome-skills 以 54.3k⭐ 成为本周短名单星数最高的项目，3,946+ 技能覆盖 15+ agent。第三方索引站（skills.pub 收录 3,799 技能、skills.sh 56 万+安装量）说明分发渠道已经多中心化。更重要的是 NVIDIA 在 physicsnemo 中内置了官方 SKILL.md——**机构开始为 coding agent 编写技能文件**，这比任何单个技能的数量都更能确认技能经济已到临界点。

### "个人 Agent 栈"信号密度

W52 短名单 7 个项目中有 4 个直接落在"个人 Agent"叙事上（ds4 / anarlog / Vibe-Trading / cinetic），加上 W51 的 Strata（本地推理）和 Game-Anything（教育游戏），连续两周的短名单都在同一方向上叠加。这是该系统运行以来（W44 起）"个人 Agent"主题密度最高的一次。

### AI 关注度圣诞周静默

本周恰逢圣诞周（12/22-12/26），arXiv 每日新增从本周早些时候的日均 ~800 篇降至 63 篇候选池（周四数据），为 W46 以来最小候选池。论文质量的"分母效应"意味着本周 8 篇精选的相对含金量更高——63 选 8（12.7% 入选率）vs W51 的 68 选 8（11.8% 入选率），基本持平。

---

## 推荐阅读

1. **[How Hybrid LMs Use Attention & Recurrent State（arXiv 2612.28608）](https://arxiv.org/abs/2612.28608)** — 混合架构的第一张能力分界面图谱：注意力=精确检索，循环状态=全局行为
2. **[DiffAR（arXiv 2612.30417）](https://arxiv.org/abs/2612.30417)** — 扩散 LM 的架构级反击：块内并行编码 + 因果解码，1B 规模快 1.97 倍
3. **[PLACE（arXiv 2612.28503）](https://arxiv.org/abs/2612.28503)** — 稀疏注意力的评测偏置揭露：你的长上下文精度可能远低于论文数字
4. **[Misalignment Spiral（arXiv 2612.31309）](https://arxiv.org/abs/2612.31309)** — Balcan & Blum 的学习理论首秀：多智能体对齐失控的严格分析
5. **[DAMG（arXiv 2612.30244）](https://arxiv.org/abs/2612.30244)** — 省 42.5% FLOPs 的预训练效率优化：模型增长 × 数据难度联合调度
6. **[antirez/ds4](https://github.com/antirez/ds4)** — Redis 作者用 AI agent 写的 DeepSeek V4 本地推理引擎：顶级黑客的"agent 辅助开发"宣言
7. **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)** — 42.6k⭐ 的自然语言量化交易：个人 Agent 金融决策层的极致样本
8. **[fastrepl/anarlog](https://github.com/fastrepl/anarlog)** — GPUI 重写后冷启动 17.7 倍提速：本地优先会议笔记的工程极限
9. **[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)** — Agent 执导发布短片：能力边界从写代码扩到做设计
10. **[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core)** — Agent 知识传递的"集装箱标准"：可检查、可验证、可迁移

---

*由 friday-paper-merge 任务生成 | intelligence-system（基于 friday-report 初版联动复核：映射表逐项核验通过，knolo-core KAR-1 预印本经 README 原文确认；新增联动洞察 PLACE×knolo-core、Misalignment Spiral×Vibe-Trading；DiffAR 联动对象由 cinetic 改锚 ds4；修正交叉引用 4.3→4.5）*
*数据源：data/paper-shortlist-2026-W52.md + data/os-shortlist-2026-W52.md*
*分类统计：A1 · B0 · C7 · D7 · 跨界 1*
