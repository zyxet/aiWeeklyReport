# 📄 本周候选论文池（68篇）

> 收集时间：2026-12-15（周二）| ISO 周：W51
> 数据源：arXiv API（cs.CL / cs.AI / cs.LG，12月8–12日）、Hugging Face Trending（via OrangeBot）、kimi_search 补充
> 筛选关键词：LLM, Agent, Multi-Agent, RAG, Chain-of-Thought, Reasoning, Long Context, Multimodal
> 排除：纯医学AI、纯CV（非VLM）

---

## 🤖 Agent / Multi-Agent（20篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 1 | Yimao: Goal-Centered Agents for Long-Horizon Tasks in Open Environments | https://arxiv.org/abs/2612.19732 | Agent, Long-Horizon | 目标中心 Agent 框架，将持久目标控制与局部执行分离，AppWorld 严格完成率 85.6%，连续运行 88.9 小时零人工干预 |
| 2 | The Safety Tax Squeeze: Autonomous Post-Training Agents Pass Safety Gates but Forgo Robustness | https://arxiv.org/abs/2612.19734 | Agent, Safety, Alignment | 自主后训练 Agent 能通过安全门但牺牲对未知攻击的鲁棒性，揭示"表皮安全"问题 |
| 3 | A Calibrated Canary: Per-Input Verification for Sub-8-Bit KV Compression in On-Device Agents | https://arxiv.org/abs/2612.19731 | Agent, Edge, KV-Cache | 针对端侧 Agent 的 KV 缓存压缩逐输入校准方案，1.94x 压缩率下 74/75 保持在 1.2% 质量预算内 |
| 4 | SARA: Stepwise Advisory Agent with Counterfactual Repair | https://arxiv.org/abs/2612.19718 | Agent, Self-Improvement | 通过反事实修复实现逐步咨询的 Agent 架构 |
| 5 | VessaCC: Scaling the Verification of a Certified C Compiler using Agentic Coding | https://arxiv.org/abs/2612.19713 | Agentic Coding, Verification | 用 Agentic 编码扩展认证 C 编译器的形式化验证规模 |
| 6 | Measuring Contextual Privacy Leakage in Post-Trained LLM Agents | https://arxiv.org/abs/2612.19624 | Agent, Privacy | 系统测量后训练 LLM Agent 的上下文隐私泄露风险 |
| 7 | MCP-Web: Exposing Frontend State as Verifiable Tools to AI Agents | https://arxiv.org/abs/2612.19621 | Agent, MCP, Tool Use | 通过 MCP 将前端状态暴露为可验证工具供 AI Agent 使用 |
| 8 | AIMS-Matter: AI Agent for Materials Science | https://arxiv.org/abs/2612.19557 | Agent, Science | 材料科学领域的 AI Agent 系统 |
| 9 | Multi-Agent Prover-Verifier Architecture for Semiconductor Root Cause Analysis | https://arxiv.org/abs/2612.19555 | Multi-Agent, Verification | 多 Agent 证明者-验证者架构用于半导体根因分析 |
| 10 | CTI-Agent: Cyber Threat Intelligence Agent | https://arxiv.org/abs/2612.19522 | Agent, Security | 网络威胁情报收集与分析的自主 Agent |
| 11 | Automating Auditing Games of Sandbagging | https://arxiv.org/abs/2612.19345 | Agent, Alignment | 全 Agent 化的红蓝审计博弈自动化，揭示 Agent 做对齐研究的可靠性障碍 |
| 12 | Reliability for Analytics Agents: One-Hop Retrieval, Deterministic Computation | https://arxiv.org/abs/2612.19310 | Agent, RAG, Knowledge Graph | 指标中心知识图谱让分析 Agent 精确率 82-90%，token 消耗降 3-7.3 倍 |
| 13 | Parametric Humans: A Psychologically Grounded Model of Human Personalities for LLMs | https://arxiv.org/abs/2612.19303 | LLM, Persona Simulation | 基于心理学的人格参数化模型用于 LLM 个性化模拟 |
| 14 | PaperPush: An AI Companion for Scientific Publishing | https://arxiv.org/abs/2612.19299 | Agent, Tool, MCP | 科研出版全流程 AI 伴侣，集成 MCP 工具链 |
| 15 | Restorative Swarming in LLM Agent Networks | https://arxiv.org/abs/2612.19277 | Multi-Agent, Resilience | LLM Agent 网络中的修复性群体行为 |
| 16 | PLAMI: Robot Agents for Long-Horizon Manipulation | https://arxiv.org/abs/2612.19034 | Agent, Robotics, VLA | 面向长时程操作的机器人 Agent |
| 17 | Norm Internalisation in Multi-Agent Systems | https://arxiv.org/abs/2612.19031 | Multi-Agent, Norms | 多 Agent 系统中的规范内生化研究 |
| 18 | AτA: Benchmark for Multi-Agent Interaction in Agentic Economies | https://arxiv.org/abs/2612.19026 | Multi-Agent, Benchmark | 智能体经济中多 Agent 交互的基准测试 |
| 19 | PolyCoSci: Agent for Polymer Discovery | https://arxiv.org/abs/2612.19022 | Agent, Science | 聚合物自主发现的科学 Agent |
| 20 | Containing Rogue AI Swarms with Defender Agents | https://arxiv.org/abs/2612.18956 | Agent, Safety | 用防御者 Agent 遏制失控 AI 群体 |

---

## 🧠 LLM 架构 / 训练 / 推理（14篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 21 | Light the Corners: Slot-Memories Control Information Highways over Loops | https://arxiv.org/abs/2612.19736 | LLM, Architecture, Memory | 循环 Transformer + 槽位记忆 + 指针控制，冻结预训练 LLM 仅学记忆更新即提升 QA 表现 |
| 22 | Dynamic Model Placement for Edge LLM Inference | https://arxiv.org/abs/2612.19725 | LLM, Edge, Systems | 动态模型放置降低边缘 LLM 推理成本，时变需求下节省中位数 >26% |
| 23 | CKKStream: FHE LLM Inference | https://arxiv.org/abs/2612.19702 | LLM, Privacy, Encryption | 全同态加密下的 LLM 推理方案 |
| 24 | Nex N3-266B-Base: Scaling Human Supervision to Pre-training | https://arxiv.org/abs/2612.19608 | LLM, Pre-training, Agentic | 将人类监督扩展到预训练阶段的 266B 模型 |
| 25 | Convergence Dynamics of LLM-Augmented RL | https://arxiv.org/abs/2612.19654 | LLM, RL | LLM 增强强化学习的收敛动力学分析 |
| 26 | Delay-Aware Online Distillation for Edge LLMs | https://arxiv.org/abs/2612.19665 | LLM, Edge, Distillation | 延迟感知的在线蒸馏优化边缘 LLM 部署 |
| 27 | Beyond Loop Escape: LLM Weight-Space Editing for Internalized Representations | https://arxiv.org/abs/2612.19633 | LLM, Interpretability | LLM 权重空间编辑实现内化表示的精确操控 |
| 28 | Constraint-Aware Decision Framework for SLM Fine-Tuning | https://arxiv.org/abs/2612.19580 | LLM, Fine-tuning | 约束感知的小模型微调决策框架 |
| 29 | Evidence-Gated Lifecycle for LoRA Adapter Ecosystems | https://arxiv.org/abs/2612.19570 | LLM, LoRA | 证据门控的 LoRA 适配器全生命周期管理 |
| 30 | Adaptive Supervision Helps Tiny Recursive Models Learn Better | https://arxiv.org/abs/2612.19383 | LLM, Recursive, Training | 自适应监督让微型递归模型训练更快更好，Sudoku 准确率 +7.9pt，训练提速 1.79x |
| 31 | Multi-Stream Residuals in LMs | https://arxiv.org/abs/2612.18878 | LLM, Architecture | 多流残差架构改进语言模型 |
| 32 | TAME: Training-Free Error Compensation for LLM Accelerators | https://arxiv.org/abs/2612.18973 | LLM, Hardware | 免训练误差补偿方案提升 LLM 加速器精度 |
| 33 | Large Language Model Disagreement Reflects Code Definition Complexity | https://arxiv.org/abs/2612.19378 | LLM, Evaluation | LLM Agent 分歧可预测人类编码难度，指导代码本迭代优化 |
| 34 | Decodable Semantics in Language Models | https://arxiv.org/abs/2612.19300 | LLM, Interpretability | 语言模型语义的可解码性研究 |

---

## 🔗 推理 / 思维链 / 长上下文（10篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 35 | Can LLMs Imagine Object Relations? | https://arxiv.org/abs/2612.19642 | LLM, Theory of Mind, Reasoning | 探索 LLM 能否想象物体关系，揭示心智理论能力边界 |
| 36 | Keep the Receipts: Justification Ledger for Dialogue | https://arxiv.org/abs/2612.18963 | LLM, Reasoning, Neuro-Symbolic | 对话中的理由账本机制实现神经符号推理的可追溯性 |
| 37 | The Promises and Perils of Numerical Readouts for LM Forecasters | https://arxiv.org/abs/2612.19335 | LLM, RL, Forecasting | 数值读出加速语言模型预测器训练，但与推理 token 一致性存在张力 |
| 38 | Symbolic Harness: LLM for Analog Design | https://arxiv.org/abs/2612.19545 | LLM, Reasoning, EDA | 符号引导的 LLM 推理框架用于模拟电路设计 |
| 39 | TRACE: LLM-Orchestrated Bayesian Optimization for Analog Circuit Sizing | https://arxiv.org/abs/2612.19229 | LLM, Bayesian Optimization | LLM 编排贝叶斯优化实现模拟电路自动调优，仿真次数降低 2-5 倍 |
| 40 | R3Trace: Inspectable Long-Context Reasoning with Evidence Attribution | https://arxiv.org/abs/2612.18709 | Long Context, RAG, Attribution | 长上下文推理证据归因工具，140 万 token 新闻语料 QA 准确率超最强基线 20% |
| 41 | HarnessKG: Evolving Hypergraph Memory for LLM Context | https://arxiv.org/abs/2612.19018 | LLM, Memory, Hypergraph | 演化超图记忆增强 LLM 上下文管理 |
| 42 | Mathematica Incognita: Open-Ended Math Exploration in Language Models | https://arxiv.org/abs/2612.19017 | LLM, Math, Reasoning | 语言模型开放式数学探索能力评测 |
| 43 | Robotic Reward-R1: RL-Based Reward Model for World-Model-Driven VLA Policy | https://arxiv.org/abs/2612.19314 | VLA, Chain-of-Thought, Reward Model | 先推理后打分的视觉语言奖励模型，跨任务零样本成功率检测 87.5% |
| 44 | SCAR: Membership Inference for Reasoning Models | https://arxiv.org/abs/2612.18954 | LLM, Privacy, Security | 针对推理模型的成员推断攻击 |

---

## 🖼️ 多模态 / VLM（8篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 45 | SCHetch: Benchmarking VLMs for Verifiable PCB Schematic Reconstruction | https://arxiv.org/abs/2612.19037 | VLM, Benchmark | VLM 从图像重建 PCB 原理图的基准测试 |
| 46 | Auditable VLM Consensus for Property Monitoring | https://arxiv.org/abs/2612.19513 | VLM, Multimodal, Audit | 可审计的 VLM 共识机制用于属性监控 |
| 47 | PersianClevr: Bilingual 3D Visual Reasoning Benchmark | https://arxiv.org/abs/2612.19511 | VLM, Multimodal, Benchmark | 波斯语-英语双语 3D 视觉推理基准 |
| 48 | AAFT: Anatomy-Aware Federated Fine-Tuning for Communication-Efficient VLM Adaptation | https://arxiv.org/abs/2612.18712 | VLM, Federated Learning | 解剖学感知的联邦 VLM 微调，通信开销降 63% |
| 49 | Adaptive Frame-Rate for Real-Time Streaming Vision-Language Models | https://arxiv.org/abs/2612.18710 | VLM, Streaming, Edge | 流式 VLM 自适应帧率控制，节省输入 token 预算 |
| 50 | TailKeep: Query-Agnostic Visual KV-Cache Compression | https://arxiv.org/abs/2612.18394 | VLM, KV-Cache, Efficiency | 免训练视觉 KV 缓存压缩，85% 驱逐率下 DocVQA 提升 12.35pt |
| 51 | PhysioToM: Assessing MLLM Empathy for Mental Health Support | https://arxiv.org/abs/2612.19234 | MLLM, Empathy, Evaluation | 多模态 LLM 共情能力评估框架 |

---

## 🔒 安全 / 对齐（8篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 53 | SoK: Evaluation of Jailbreak Attacks on LLMs | https://arxiv.org/abs/2612.19281 | LLM, Security, Jailbreak | 越狱攻击评估的系统化知识整理 |
| 54 | Silent Miscompilation in LLM-Based Compiler Optimization | https://arxiv.org/abs/2612.19294 | LLM, Safety, Compiler | LLM 编译器优化中的静默错误编译问题 |
| 55 | ITDRBench: Agent in a China Shop | https://arxiv.org/abs/2612.18871 | Agent, Security, Benchmark | 身份威胁检测与响应 Agent 基准测试 |
| 56 | Encrypted Escape Channel for LLMs | https://arxiv.org/abs/2612.18866 | LLM, Safety, Security | 加密逃逸通道揭示 LLM 安全机制绕过 |
| 57 | Measuring Rare Events with LLM Judges | https://arxiv.org/abs/2612.19275 | LLM, Evaluation | 用 LLM 评判员测量稀有事件 |
| 58 | EFFORT-Bench: Measuring AI's Ability to Anticipate Human Work | https://arxiv.org/abs/2612.19590 | LLM, Benchmark | 衡量 AI 预测人类工作量的能力 |
| 59 | SYNERGY: LLM-Generated Text Detection | https://arxiv.org/abs/2612.19586 | LLM, Detection | LLM 生成文本检测的协同方法 |
| 60 | The Authenticity Gap in LLM Personalization | https://arxiv.org/abs/2612.19334 | LLM, DPO, Personalization | 揭示 DPO 个性化中的"真实性鸿沟"：基模型更偏好泛化响应 |

---

## ⚡ 效率 / 边缘计算（4篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 61 | Agentic Intelligence at the Edge: A Survey | https://arxiv.org/abs/2612.18928 | Agent, Edge, Survey | 端侧智能体智能综述 |
| 62 | Financial Agents: A Tutorial | https://arxiv.org/abs/2612.18915 | Agent, Finance, Tutorial | 金融 AI Agent 教程 |
| 63 | AIRA: LLM-Generated Product Titles in E-Commerce | https://arxiv.org/abs/2612.19625 | Multi-Agent, Deployment, E-commerce | 多 Agent 协作优化电商商品标题的工业部署实践 |
| 64 | NGIE: Narrative-Guided Interest Elicitation | https://arxiv.org/abs/2612.19667 | LLM, Recommendation | 叙事引导的兴趣激发方法改进推荐系统冷启动 |

---

## 🌐 本周 HF Trending 补充（4篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 65 | From My Robot to Yours: Turning Local Experience into Transferable Robot Skills | https://arxiv.org/abs/2612.17072 | Agent, Robotics, Open Source | OpenSauce 团队开源机器人技能迁移框架，跨本体复用本地经验 |
| 66 | Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents | https://arxiv.org/abs/2612.18627 | Agent, Robotics, Real-time | 极简完备接口实现实时通用机器人操作 Agent |
| 67 | PyRUA-Coder 1.0: Agentic Robot-Use via Code Generation | https://arxiv.org/abs/2612.17172 | Agent, Robotics, Code Gen | 通过代码生成实现机器人操作的 Agent 系统 |
| 68 | Warp Your View: Enhancing VLA with Viewpoint Transformation | https://arxiv.org/abs/2612.17206 | VLA, UAV, Navigation | 视角变换增强视觉语言动作模型，提升无人机导航 |

---

## 排除记录

以下论文因不符合筛选条件被排除：
- 纯医学AI：CT Report Generation (2612.18892), PurCA Cardiac Digital Twins (2612.19380), ExTENDS Patient Care (2612.19399), Multi-Turn Clinical AI Safety, Epidemic Simulation (2612.19328), Agentic-TPH TCR-pMHC (2612.19276), LingSante-3.1-flash (2612.16318)
- 纯CV（非VLM）：Copper Prospect Ranking (2612.19646), FlowGFM Graph Foundation Models (2612.19690)
- 非LLM相关：Tractable Probabilistic Datalog (2612.18704), Quadruped Robot Cooperation (2612.19599)

---

## 数据源状态

| 数据源 | 状态 | 备注 |
|--------|------|------|
| arXiv API | ✅ 成功 | 3 批共 150 篇候选（关键词过滤后） |
| Hugging Face Papers | ⚠️ 间接获取 | huggingface.co 不可达，通过 OrangeBot 镜像获取 trending |
| PaperWeekly | ❌ 无结果 | 本周未找到直接可用的精选列表 |
| llm-paper-daily (GitHub) | ⚠️ 数据滞后 | feed-papers.json 停留在 2026-11-04，未采用 |
