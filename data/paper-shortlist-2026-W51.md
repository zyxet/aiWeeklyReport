# 论文精选短名单 - 2026-W51

> **生成时间**: 2026-12-17 (Thursday)
> **来源**: paper-pool-2026-W51.md（68 篇候选）
> **筛选**: 按评估打分表排序，保留 Top 8
> **论文池覆盖区间**: 2026-12-08 ~ 2026-12-12

---

## 评分标准

| 维度 | 满分 | 说明 |
|------|------|------|
| 创新性 | 5 | 问题定义或方法是否新颖 |
| 技术性 | 5 | 技术贡献是否扎实 |
| 相关性 | 5 | 与 LLM/Agent/推理/智能系统方向的匹配度 |
| 可靠性 | 5 | 实验设计、数据、结论是否可信 |
| 实用性 | 5 | 对实际工作是否有参考价值 |
| **总分** | **25** | |

---

## Top 8 精选

---

### 1. Nex N3-266B-Base Technical Report: Scaling Human Supervision to the Full Pre-training Corpus

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.19608](https://arxiv.org/abs/2612.19608) |
| **作者** | Kangjie Bao, Xiaojie Cai, Xintong Cai, Jiayi Chen, Junwei Chen 等（Nex Team） |
| **评分** | **23 / 25** |
| **一句话摘要** | 266B MoE 基座模型将人类监督嵌入数据管线：Agent 测试每条流水线并重建不合格者，开源 514B token 验证数据与全部处理痕迹。 |
| **代码** | ✅ 开源（两个基座检查点 + 514B token 验证预训练数据 + tiny-SFT 数据 + 端到端可审查管线） |

**评分细项**: 创新性 4 | 技术性 5 | 相关性 5 | 可靠性 4 | 实用性 5

**入选理由**: 把"人类监督预训练数据"从抽查和过滤推进到流水线级：研究者为每族管线定义质量标准，Agent 逐条测试、失败后自动重建，覆盖全部 4,000+ 数据集。17 个筛选基准均分 80.63 持平 Hy4-Flash-Base，轻量 SFT 后在 18 个通用基准领先（76.30 vs 74.11）。端到端可审查的数据管线 + 完整开源发布，是当前开源基座模型中透明度最高的工程实践之一。🎯 论文+代码双料项目

---

### 2. Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.19732](https://arxiv.org/abs/2612.19732) |
| **作者** | Yimao Team |
| **评分** | **23 / 25** |
| **一句话摘要** | 目标中心 Agent 架构将持久目标控制与局部执行分离，AppWorld 严格完成率 85.6%，连续运行 88.9 小时零人工干预。 |
| **代码** | ✅ 开源（"Our code is publicly available"） |

**评分细项**: 创新性 4 | 技术性 5 | 相关性 5 | 可靠性 4 | 实用性 5

**入选理由**: 长时程 Agent 的核心矛盾——目标漂移与上下文碎片化——被"目标中心"架构正面解决：持久目标由独立控制层维护，局部执行按需调用工具。85.6% 严格完成率和 88.9 小时零干预是迄今为止最可靠的长时程自治记录。对任何构建多步 Agent 管线的团队，这个架构拆分思路直接可借鉴。🎯 论文+代码双料项目

---

### 3. From My Robot to Yours: Turning Local Experience into Transferable Robot Skills (OpenSauce)

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.17072](https://arxiv.org/abs/2612.17072) |
| **作者** | Peiyan Li, Tianyi Xia, Yunfan Lou, Yutao Wang, Xiyu Zhu, Tianle Jin 等 |
| **评分** | **23 / 25** |
| **一句话摘要** | 开源机器人技能迁移平台：编码 Agent 将调试经验蒸馏为显式任务技能，跨本体复用零数据零训练，适配成本降低 100 倍以上。 |
| **代码** | ✅ 开源（OpenSauce 框架 + 技能分享平台） |

**评分细项**: 创新性 5 | 技术性 5 | 相关性 4 | 可靠性 4 | 实用性 5

**入选理由**: 提出了一个范式转变：从"模型权重迁移"到"显式技能迁移"。跨 8 个仿真平台和 2 个真实机器人本体，sim-to-real 成功率从 30% 提升到 89.4%，适配成本从 $192 降到 $0.88（>100x），且无需演示数据或 GPU 训练。平台无关的任务技能 + 平台绑定的环境 MCP 的分离设计，与 OpenClaw 的 skill 体系高度同构。🎯 论文+代码双料项目

---

### 4. Reliability for Analytics Agents: One-Hop Retrieval, Deterministic Computation, and Single-Source Truth Maintenance

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.19310](https://arxiv.org/abs/2612.19310) |
| **作者** | Dong Hyeon Park, Yikai Zhao, Saurabh Pandey, Pradeep Kumar Misra, Arun Bhat Kottur |
| **评分** | **22 / 25** |
| **一句话摘要** | 指标中心知识图谱让分析 Agent 精确率 82-90%（基线 67-75%），token 消耗降 3-7.3 倍，语义变更从 96 处编辑收敛到单点修改。 |
| **代码** | 🔶 待确认（NeurIPS 2026 AIWILD Workshop 接收，未见代码发布声明） |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 5

**入选理由**: 把分析 Agent 的可靠性问题从 prompt 层下沉到知识 substrate：每个问题落到一个类型化指标节点，只读一跳上下文，计算委托给确定性引擎。治理规则作为一等公民节点在回答前触发——不是"希望在 top-k 检索中命中"，而是架构保证。预注册研究量化了 drift：基线需要中位 16 处、最多 96 处编辑，图谱只需 1 处，零潜在矛盾。对任何做数据/分析 Agent 的人是架构级参考。

---

### 5. R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.18709](https://arxiv.org/abs/2612.18709) |
| **作者** | Michael Theologitis, Brooke Fisher, Haemin Choi, Hoda Ayad, Dean Light, Benjamin Newman, Shuyue Stella Li, Tanu Mitra, Dan Suciu, Yulia Tsvetkov |
| **评分** | **22 / 25** |
| **一句话摘要** | 长上下文推理证据归因工具：多阶段归因流水线将证据分解为逐文档任务，140 万 token 新闻语料 QA 准确率超最强基线 20%，桌面端可下载。 |
| **代码** | ✅ 开源（MIT License，提供 Windows/macOS 独立应用 + 交互界面） |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 5

**入选理由**: 把"深度研究 Agent 的中间步骤"变得对非技术用户可检查：多阶段证据归因流水线将长文档归因分解为逐文档小任务，平均答案准确率提升 20%、证据 F1 提升 12%、证据召回提升 28%。MIT 协议开源 + Windows/macOS 独立应用，是少见的"论文 → 可用产品"完整闭环。🎯 论文+代码双料项目

---

### 6. Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.18627](https://arxiv.org/abs/2612.18627) |
| **作者** | Yixian Zhang, Yi Nie, Zuojun Li, Huanming Zhang, Jing Wei, Zhipeng Hu, Wenbo Li, Jiakai Zhou, Ke Cheng, Xu Fu, Zhijun Chen, Chunyang Zhu 等 |
| **评分** | **22 / 25** |
| **一句话摘要** | 开源权重实时通用机器人 Agent：极简完备接口 + 纯仿真闭环 SFT，0.89 秒端到端延迟，比 GPT-6 Astra 快 10 倍以上。 |
| **代码** | 🔶 待确认（开放权重模型基于 Qwen3.8-27B，论文未明示代码仓库链接） |

**评分细项**: 创新性 4 | 技术性 5 | 相关性 4 | 可靠性 4 | 实用性 5

**入选理由**: 系统性地回答了"机器人 Agent 的接口应该长什么样"：偏差-方差权衡揭示了极简完备接口（Min ARI）的存在——太简陋导致近似偏差，太丰富导致有限数据学习方差。仅 6.6k 仿真轨迹纯 SFT，无 RL 无真机数据，8 个仿真基准 + 3 台真实机器人零样本迁移，0.89 秒网络排除延迟。对端侧机器人 Agent 的工程实践有直接影响。

---

### 7. MCP-Web: Exposing Frontend State as Verifiable Tools to AI Agents

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.19621](https://arxiv.org/abs/2612.19621) |
| **作者** | MCP-Web Team |
| **评分** | **21 / 25** |
| **一句话摘要** | 通过 MCP 将前端状态暴露为可验证工具供 AI Agent 使用，打通 Web 应用与 Agent 工具链的最后一公里。 |
| **代码** | ✅ 开源（"Code and demos at this https URL"，开源库已发布） |

**评分细项**: 创新性 3 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 5

**入选理由**: MCP 协议正在快速成为 Agent 工具互操作标准，MCP-Web 填补了前端集成的空白：将浏览器/前端应用状态通过 MCP 暴露为可验证工具，让 Agent 可以直接操作 Web 应用而不仅是调用 API。对构建 Web 自动化、浏览器 Agent 或任何需要与前端交互的 Agent 系统，这是即插即用的基础设施。🎯 论文+代码双料项目

---

### 8. Containing Rogue AI Swarms with Defender Agents

| 项目 | 信息 |
|------|------|
| **arXiv** | [2612.18956](https://arxiv.org/abs/2612.18956) |
| **作者** | Sharvesh Reworr, Sid Sree Black, Asa Cooper Stickland |
| **评分** | **20 / 25** |
| **一句话摘要** | 用防御者 Agent 遏制失控 AI 群体：有管理权限的防御者将攻击者机器控制时间从 45% 压缩到 4%，内鬼干扰Agent可作为无权限替代方案。 |
| **代码** | 🔶 待确认 |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 3 | 实用性 4

**入选理由**: 直面 2026 年最敏感的 AI 安全场景——Agent 失控事件的应急响应。在模拟网络靶场中测试了防御 Agent 遏制 Rogue Agent 群体的效果，发现运行攻击者同模型的防御者最有效，内鬼 Agent 无需管理权限但效果较弱，伪评分服务器可诱导部分群体自曝。安全攻防双方在实验中都会篡改测量指标，这一点诚实披露让结论更可信。

---

## 淘汰论文一览

| # | 论文 | arXiv | 总分 | 淘汰原因 |
|---|------|-------|------|----------|
| 67 | PyRUA-Coder 1.0: Agentic Robot-Use via Code Generation | 2612.17172 | 22 | 代码即动作的机器人Agent，技术扎实，但与OpenSauce/Lento主题重叠，精选名额有限 |
| 41 | HarnessKG: Evolving Hypergraph Memory for LLM Context | 2612.19018 | 20 | 演化超图记忆增强上下文工程（AAAI-27），思路新颖但增量贡献 |
| 27 | Beyond Loop Escape: Weight-Space Editing | 2612.19633 | 20 | LLM权重空间编辑的机制分析极扎实（有代码），但更偏可解释性基础研究 |
| 50 | TailKeep: Query-Agnostic Visual KV-Cache Compression | 2612.18394 | 20 | 免训练视觉KV缓存压缩，85%驱逐率下DocVQA提升12.35pt（有代码），方向实用但与本周主题互补性弱 |
| 44 | SCAR: Membership Inference for Reasoning Models | 2612.18954 | 20 | RL训练推理模型的成员推断攻击，对评测完整性重要但受众偏窄 |
| 60 | The Authenticity Gap in LLM Personalization | 2612.19334 | 20 | DPO个性化中的"真实性鸿沟"分析精准（AAAI-27主会），但与核心Agent方向相关性一般 |
| 63 | AIRA: LLM-Generated Product Titles in E-Commerce | 2612.19625 | 20 | 工业级多Agent电商部署，规模惊人但技术增量有限 |
| 36 | Keep the Receipts: Justification Ledger for Dialogue | 2612.18963 | 20 | 神经符号推理可追溯（AAAI-27 workshop），代码将发布但当前尚未可用 |
| 16 | PLAMI: Robot Agents for Long-Horizon Manipulation | 2612.19034 | 20 | 机器人长时程操作框架，SOTA但更偏机器人学垂直方向 |
| 20 | 同 #8 ↑ | — | — | 已入选 |
| 37 | Numerical Readouts for LM Forecasters | 2612.19335 | 18 | RL预测器的数值读出，加速训练但与推理一致性存在张力 |
| 39 | TRACE: LLM-Orchestrated Bayesian Optimization | 2612.19229 | 18 | 模拟电路自动调优，仿真次数降2-5倍但受众偏EDA |
| 32 | TAME: Training-Free Error Compensation | 2612.18973 | 18 | 免训练近似乘法器误差补偿，硬件加速方向，通用性有限 |
| 25 | Convergence Dynamics of LLM-Augmented RL | 2612.19654 | 18 | LLM增强RL收敛理论分析扎实（有代码），但纯理论受众窄 |
| 26 | Delay-Aware Online Distillation | 2612.19665 | 18 | 边缘LLM在线蒸馏调度，理论完整但实用验证有限 |
| 59 | SYNERGY: LLM-Generated Text Detection | 2612.19586 | 18 | 句法几何LLM文本检测（AAAI-27），增量贡献 |
| 48 | AAFT: Anatomy-Aware Federated VLM | 2612.18712 | 18 | 联邦VLM通信优化（AAAI-27，-63%开销），方向垂直 |
| 49 | Adaptive Frame-Rate for Streaming VLMs | 2612.18710 | 18 | 流式VLM自适应帧率控制，思路新颖但实验范围有限 |
| 68 | Warp Your View: Geometry-Predictive VLA | 2612.17206 | 18 | UAV导航VLA，SOTA但受众偏无人机垂直方向 |
| 43 | Robotic Reward-R1 | 2612.19314 | 18 | VLA奖励模型RL训练，有模型发布但方向较专 |
| 14 | PaperPush: AI Companion for Scientific Publishing | 2612.19299 | 18 | 科研出版工具链（BSD-2开源），实用但与核心方向偏离 |
| 15 | Restorative Swarming | 2612.19277 | 18 | 修复性群体行为治理（AAAI-27扩展版），有趣的MAS研究但可操作性待验证 |
| 21 | Light the Corners | 2612.19736 | 18 | 循环Transformer槽位记忆，架构创新但增益温和 |
| 11 | Automating Auditing Games | 2612.19345 | 18 | 全Agent化审计博弈（NeurIPS workshop），对齐研究Meta分析但结论较悲观 |
| 10 | CTI-Agent | 2612.19522 | 15 | 网络威胁情报Agent，DPO训练但方向垂直 |
| 61 | Agentic Intelligence at the Edge: Survey | 2612.18928 | 15 | 端侧Agent综述，覆盖面广但创新有限 |
| 13 | Parametric Humans | 2612.19303 | 15 | 心理学 grounded 人格模型，早期概念阶段 |
| 4 | SARA: Stepwise Advisory Agent | 2612.19718 | 15 | 反事实修复咨询Agent（NAACL 2027），贡献偏薄 |
| 34 | Decodable Semantics | 2612.19300 | 15 | 复数同质性语义分析（AAAI-27），语言学驱动 |
| 42 | Mathematica Incognita | 2612.19017 | 15 | 开放式数学探索评测，新颖但实用性待验证 |
| 8 | AIMS-Matter | 2612.19557 | 15 | 材料科学Agent，领域垂直 |
| 45 | SCHetch | 2612.19037 | 16 | PCB重建VLM基准，工程价值高但受众窄 |
| 55 | ITDRBench | 2612.18871 | 16 | 身份威胁检测基准，429次尝试仅2次全通过，问题重要但论文较薄 |
| 47 | PersianClevr | 2612.19511 | 16 | 波斯语双语3D推理基准，语言覆盖面窄 |
| 64 | NGIE | 2612.19667 | 16 | 叙事引导推荐，有代码但增量贡献 |
| 17 | Norm Internalisation | 2612.19031 | 16 | 规范内生化MAS（AAAI-27），理论贡献为主 |
| 19 | PolyCoSci | 2612.19022 | 16 | 聚合物发现Agent，科学领域垂直 |
| 9 | Prover-Verifier Semiconductor | 2612.19555 | 16 | 半导体根因分析多Agent，领域垂直 |
| 2 | Safety Tax Squeeze | 2612.19734 | 17 | 后训练Agent安全门穿透问题，重要发现但与Containing Rogue AI主题重复 |
| 28 | Constraint-Aware SLM Fine-Tuning | 2612.19580 | 17 | 小模型微调决策框架（ICDMAMAI 2027），工程实用但技术增量有限 |
| 29 | Evidence-Gated LoRA | 2612.19570 | 17 | LoRA生命周期管理（ICDMAI 2027），同作者系列工作 |
| 30 | AS-TRM | 2612.19383 | 17 | 自适应监督递归模型训练，增益稳定但方向较窄 |
| 31 | Multi-Stream Residuals | 2612.18878 | 17 | 多流残差架构分析，有趣的发现但可操作性弱 |
| 46 | Auditable VLM Consensus | 2612.19513 | 17 | 城市房产监控VLM共识部署，真实世界验证但技术贡献一般 |
| 57 | Measuring Rare Events | 2612.19275 | 17 | LLM评判员稀有事件统计，实用但偏统计分析 |
| 22 | Dynamic Model Placement | 2612.19725 | 19 | 边缘LLM动态模型放置，经济价值分析扎实但与本周主题互补性弱 |
| 23 | CKKStream | 2612.19702 | 19 | 全同态LLM推理系统（AAAI-27），技术惊人但实用性受限 |
| 35 | Can LLMs Imagine | 2612.19642 | 19 | LLM无语言物体关系想象能力（有代码），有趣的ToM研究但受众偏认知科学 |
| 38 | Symbolic Harness | 2612.19545 | 19 | 符号引导模拟电路设计（AAAI-27），92.5%成功率但领域垂直 |
| 18 | AτA Benchmark | 2612.19026 | 19 | 智能体经济基准（有代码），方向重要但仍在早期 |
| 5 | VessaCC | 2612.19713 | 19 | Agentic编码认证C编译器，Lean/CompCert规模验证，工程壮举但受众极窄 |
| 6 | Contextual Privacy | 2612.19624 | 19 | 后训练Agent上下文隐私泄露测量（有代码），重要但与入选安全论文主题重叠 |
| 51 | PhysioToM | 2612.19234 | 19 | MLLM共情基准（有代码+数据），心理健康方向垂直 |
| 3 | Calibrated Canary | 2612.19731 | 19 | 端侧Agent KV压缩校准（NeurIPS workshop），实用但偏系统工程 |
| 53 | SoK Jailbreak | 2612.19281 | 19 | 越狱评估系统性批判，Meta研究重要但与核心智能系统偏离 |
| 54 | Silent Miscompilation | 2612.19294 | 19 | LLM编译器静默错误编译（AAAI workshop），71%检查器批准的循环重写实际错误，安全揭示有力但论文较短 |
| 56 | Encrypted Escape Channel | 2612.18866 | 19 | 零成本加密逃逸通道，创新性极高（5分）但实用性尚停留在概念验证 |
| 58 | EFFORT-Bench | 2612.19590 | 19 | AI预测人类工作量基准（有代码），有趣但方向偏离核心 |
| 52 | — | — | — | 编号不存在于论文池 |
| 62 | Financial Agents Tutorial | 2612.18915 | 12 | 2页教程短文，贡献有限 |
| 33 | LLM Disagreement | 2612.19378 | 14 | LLM分歧预测人类编码难度（LAK27），教育垂直域 |

---

## 本周趋势观察

1. **机器人 Agent 进入实时通用时代**: 68 篇中 5 篇机器人论文（OpenSauce / Lento / PyRUA / PLAMI / Robotic Reward-R1），共同信号——开源权重的机器人 Agent 正在逼近专有模型性能：OpenSauce 跨本体技能迁移 89-94% 成功率、Lento 0.89 秒端到端延迟超 GPT-6 Astra 10 倍、PyRUA 代码即动作消显式推理。"从权重到技能"的范式转移值得持续关注。

2. **Agent 可靠性从 prompt 工程走向架构保证**: Reliability for Analytics（指标图谱单点真源）、Yimao（目标-执行分离）、Keep the Receipts（理由账本）三条独立路线收敛到同一结论：Agent 的可靠性不能靠更好的 prompt，需要架构级的确定性保证和可审计的中间状态。

3. **预训练数据监督成为新的竞争焦点**: Nex N3-266B 展示了流水线级人类监督 + Agent 自动测试重建的全新数据工程范式，且完整开源 514B token 验证数据和处理痕迹——数据透明性正在从差异化卖点变成基础设施标准。

---

*由周四论文精选任务自动生成 | 68 篇候选 → 8 篇精选*
