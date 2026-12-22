# 📄 本周候选论文池（63篇）

> 收集时间：2026-12-22（周二）| ISO 周：W52
> 数据源：arXiv 网页抓取（cs.CL 前150条 / cs.AI 前100条 / cs.LG 部分，覆盖 12月18日（五）与 12月21日（一）两批次）
> 筛选关键词：LLM, Agent, Multi-Agent, RAG, Chain-of-Thought, Reasoning, Long Context, Multimodal
> 排除：纯医学AI、纯CV（非VLM）

---

## 🤖 Agent / Multi-Agent（17篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 1 | Can Misalignment Spiral out of Control in AI Agent Teams? | https://arxiv.org/abs/2612.31309 | Multi-Agent, Safety | 研究 AI 智能体团队中的对齐失误是否会级联放大至失控 |
| 2 | Decentralized Agent Swarms: How Do Agents Communicate and Coordinate? | https://arxiv.org/abs/2612.31265 | Multi-Agent | 探索无中心控制的智能体群体如何自发通信与协调 |
| 3 | Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs | https://arxiv.org/abs/2612.30197 | Agent, Safety | 用小模型对工具调用 LLM 进行自适应运行时监督 |
| 4 | DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents | https://arxiv.org/abs/2612.30014 | Agent, Reliability | 策略与运行约束双向协同优化，提升 LLM 智能体可靠性 |
| 5 | OS-Native Agents: Autonomous Task Management in the Dynamic Mobile World | https://arxiv.org/abs/2612.29976 | Agent, Mobile | 操作系统原生的移动端自主任务管理智能体 |
| 6 | Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets | https://arxiv.org/abs/2612.29781 | Agent, Math | 极小 token 预算下多模型智能体编排实现数学定理发现 |
| 7 | MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated MOF Discovery | https://arxiv.org/abs/2612.30384 | Agent, Science | 知识增强自进化智能体加速金属有机框架材料发现 |
| 8 | AlphaResearch: A Self-Evolving Agentic Approach for Alpha Mining and Optimization | https://arxiv.org/abs/2612.30481 | Agent, Finance | 自进化智能体框架进行量化因子挖掘与组合优化 |
| 9 | Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training | https://arxiv.org/abs/2612.29491 | Agent, Pre-training, ICLR 2027 | 从自然网页语料规模化构建长程智能体轨迹用于 mid-training |
| 10 | daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently | https://arxiv.org/abs/2612.29038 | Deep Research, Agent | 数据高效地激发模型深度研究（deep research）能力 |
| 11 | DeeperSWE: Same Repository, Deeper Tasks for Coding Agents | https://arxiv.org/abs/2612.30583 | Coding Agent, Benchmark | 同一代码仓库上设计更深任务的编码智能体评测集 |
| 12 | Branch where it Matters: Adaptive Beam Search for Efficient Agentic Search | https://arxiv.org/abs/2612.30423 | Agentic Search, Efficiency | 自适应束搜索让智能体检索只在关键处展开分支 |
| 13 | Same Question, Different Fault: Testing Agent Failure Attribution on Matched Traces | https://arxiv.org/abs/2612.30344 | Agent, Debugging | 在匹配轨迹上测试智能体失败归因能力 |
| 14 | AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents | https://arxiv.org/abs/2612.30089 | Agent, Memory, ICLR 2027 | 保留情感证据，为 LLM 智能体重建纵向上下文 |
| 15 | Compiling Natural Language Governance into Executable Enforcement Systems for AI Agents | https://arxiv.org/abs/2612.29911 | Agent, Governance | 将自然语言治理规则编译为智能体可执行的强制系统 |
| 16 | SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions | https://arxiv.org/abs/2612.31328 | Agent, RL | 从离线智能体交互中自监督提取在线 RL 策略 |
| 17 | Learning from What Users Do Not Say: Self-Evolving Assistants by Internalizing Latent Thoughts | https://arxiv.org/abs/2612.30186 | Agent, Self-Evolution, ICLR 2027 | 从用户未言明的行为中内化潜在意图，实现自进化助手 |

---

## 🧠 LLM 架构 / 训练 / 推理（11篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 18 | DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training | https://arxiv.org/abs/2612.30244 | Pre-training, AAAI 2027 | 难度感知的模型增长策略实现高效 LLM 预训练 |
| 19 | Why Does Rewriting Pretraining Data Improve Generalization? | https://arxiv.org/abs/2612.30115 | Pre-training Data | 系统解释重写预训练数据为何能改善泛化 |
| 20 | TriAD: A Tri-Mode Autoregressive-Diffusion Language Model | https://arxiv.org/abs/2612.29567 | Architecture | 自回归与扩散统一的三模态语言模型架构 |
| 21 | Easy Scaling with Batched Transformers | https://arxiv.org/abs/2612.31170 | Architecture, Scaling | 批处理 Transformer 简化大规模训练扩展 |
| 22 | Drifting and Merging: The Dynamics of LLM Degeneration | https://arxiv.org/abs/2612.30866 | LLM Analysis, ICLR 2027 | 分析 LLM 输出退化的漂移与合并动力学机制 |
| 23 | Native Sparse DeltaNet: Scaling Recurrent State via Hardware-Aligned Paging | https://arxiv.org/abs/2612.30355 | Architecture, Long Context | 硬件对齐分页机制扩展线性注意力的循环状态 |
| 24 | Hallucination Detection in Diffusion Language Models via Sparse Token Informativeness | https://arxiv.org/abs/2612.28946 | Diffusion LM | 利用稀疏 token 信息量检测扩散语言模型幻觉 |
| 25 | How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory | https://arxiv.org/abs/2612.28608 | Hybrid LM, Memory | 揭示混合语言模型如何结合注意力与循环状态做上下文记忆 |
| 26 | Cannot Forget, Cannot Stop: Rounding to Nearest Stalls the Recurrent State of Hybrid Reasoning Models | https://arxiv.org/abs/2612.29580 | Hybrid Model, Quantization | 最近舍入量化会阻塞混合推理模型的循环状态 |
| 27 | Content or Position? How Task Sharing Changes State Tracking Inside Language Models | https://arxiv.org/abs/2612.31118 | Interpretability | 任务共享如何改变 LM 内部状态追踪的内容与位置编码 |
| 28 | jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities | https://arxiv.org/abs/2612.31221 | Embedding, Multimodal | Jina v5.1 全模态嵌入模型，跨任务跨模态统一提升 |

---

## 🔗 推理 / 思维链 / 长上下文（14篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 29 | CoTWatch: Activation Oracles as Chain-of-Thought Monitors | https://arxiv.org/abs/2612.30946 | CoT, Monitoring | 用激活预言机监控思维链的忠实性与质量 |
| 30 | Thinking Fast When You Have No Time: Training Reasoning LLMs Under Time Constraints | https://arxiv.org/abs/2612.29871 | Reasoning, ICLR 2027 | 在严格时间约束下训练会推理的 LLM |
| 31 | Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning | https://arxiv.org/abs/2612.30147 | RL, Reasoning | 信用分配引导的脚手架增强 LLM 推理强化学习 |
| 32 | Probability-Guided Reasoning: A New Elastic Test-Time Reasoning Paradigm | https://arxiv.org/abs/2612.29759 | Test-Time Reasoning | 概率引导的弹性测试时推理新范式 |
| 33 | CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness | https://arxiv.org/abs/2612.29399 | CoT, ICLR 2027 | 干预式思维链忠实度测量的效度标准 |
| 34 | Recurva: Explicit Recursive Self-Improvement via Nested Loops | https://arxiv.org/abs/2612.29132 | Self-Improvement | 嵌套循环实现显式递归自我改进 |
| 35 | TTS-Route: Query-Adaptive Test-Time Scaling Graphs on the Fly | https://arxiv.org/abs/2612.29495 | Test-Time Scaling, ICLR 2027 | 按查询自适应构建测试时扩展计算图 |
| 36 | KNIT: Recovering the Passage That Top-k Truncation Cuts | https://arxiv.org/abs/2612.30020 | RAG, Long Context | 恢复被 top-k 截断丢弃的关键段落信息 |
| 37 | MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay | https://arxiv.org/abs/2612.30181 | Memory | 方差优先保留回放对抗长期记忆构建中的静默遗忘 |
| 38 | EvoLog: Tracking Knowledge Evolution with Logs for Retrieval-Augmented Generation | https://arxiv.org/abs/2612.30707 | RAG | 用演化日志追踪知识版本变化，提升 RAG 时效性 |
| 39 | When Does Reranking Resolve Conflicts in Conversational Memory? | https://arxiv.org/abs/2612.30091 | Memory | 系统研究重排序何时能解决对话记忆中的冲突 |
| 40 | The Dimensional Cost of Context in Language Models | https://arxiv.org/abs/2612.28600 | Long Context | 分析语言模型上下文窗口的维度成本 |
| 41 | EnergyGradMem: Learning an Energy Function for Test-Time Memory Writing | https://arxiv.org/abs/2612.28909 | Memory | 学习能量函数决定测试时记忆写入时机 |
| 42 | Delta Steering: Can RLVR Math Reasoning Transfer Across Models? | https://arxiv.org/abs/2612.29747 | RLVR, Reasoning | 研究 RLVR 数学推理能力能否跨模型迁移 |

---

## 🖼️ 多模态 / VLM（6篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 43 | TraceConf: Visually Traceable and Calibrated Confidence in Multimodal Large Language Models | https://arxiv.org/abs/2612.30194 | MLLM, ICLR 2027 | 视觉可追溯且校准的多模态 LLM 置信度 |
| 44 | Coherent but Wrong: Internal Incoherence and Transcript Reliance in Vision-Language Models | https://arxiv.org/abs/2612.29826 | VLM | 揭示 VLM 内部表征不一致与对转录文本的依赖 |
| 45 | Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation | https://arxiv.org/abs/2612.29722 | MLLM, Evaluation | 同一图像不同任务表述导致 MLLM 评测排名翻转 |
| 46 | Linear Token Unlearning: A Zero-Dependency Framework for Multimodal LLM Unlearning | https://arxiv.org/abs/2612.30720 | Multimodal, Unlearning | 零依赖线性 token 遗忘框架用于多模态 LLM |
| 47 | Towards End-to-End Conversational Multi-Talker Speech-to-Speech Translation | https://arxiv.org/abs/2612.30247 | Speech, ICLR 2027 | 端到端会话式多说话人语音到语音翻译 |
| 48 | Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks | https://arxiv.org/abs/2612.28729 | Speech LM | 边说边听的全双工 4B 语言模型 |

---

## 🔒 安全 / 对齐（5篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 49 | Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense | https://arxiv.org/abs/2612.29739 | LLM Security | 开源权重 LLM 能力保留型负载注入的漏洞表征与防御 |
| 50 | Defense Against Latent Adversarial Behaviors in Open-Weight LLMs | https://arxiv.org/abs/2612.29727 | LLM Safety | 防御开源 LLM 权重中潜藏的对抗行为 |
| 51 | Usersonas: How Language Models Hold and Use Information About the User | https://arxiv.org/abs/2612.29034 | Privacy, User Modeling | 研究 LM 如何持有和利用用户个人信息 |
| 52 | Small Fine-Tuned Language Models Can Be Used to Infer Hidden Personal Information from People | https://arxiv.org/abs/2612.31094 | Privacy | 小型微调模型即可推断用户隐藏个人信息，隐私风险警示 |
| 53 | Entropy-Weighted Window Coverage for Auditing Language Model Watermarks | https://arxiv.org/abs/2612.29372 | Watermark | 熵加权窗口覆盖审计 LM 文本水印检测器 |

---

## 📊 评测（5篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 54 | The Cost of Comparing Coupled Generators for LLM-as-a-Judge Evaluation | https://arxiv.org/abs/2612.30229 | LLM-as-Judge, ICLR 2027 | 分析 LLM-as-Judge 中比较耦合生成器的成本 |
| 55 | Rethinking Item Response Theory for LLM Evaluation with Item-Marginalized Maximum Likelihood | https://arxiv.org/abs/2612.29610 | Evaluation, ICLR 2027 | 用项目边缘化最大似然重审 IRT 在 LLM 评测中的应用 |
| 56 | LLMs Judge You Harshly When You Speak Figuratively | https://arxiv.org/abs/2612.29571 | Evaluation, ICLR 2027 | LLM 评判员对比喻性语言的严苛偏差 |
| 57 | A Black-box Test for Assessing Concept Learning in LLMs | https://arxiv.org/abs/2612.31278 | Evaluation | 黑盒测试评估 LLM 的概念学习深度 |
| 58 | Do Large Language Models Read Mental States Consistently? | https://arxiv.org/abs/2612.28693 | ToM, AAAI Workshop | 用"眼神读心"测试评估 LLM 心智状态识别的一致性 |

---

## ⚡ 效率 / 推理加速（5篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 59 | QuotaAccept: Exact and Optimal Sequential Verification for Multi-Candidate Speculative Decoding | https://arxiv.org/abs/2612.31275 | Speculative Decoding | 多候选推测解码的最优顺序验证，每轮多接受 6.2%–13.8% 草稿 token |
| 60 | Baton: Cross-Model Cache Reuse for Hybrid Language Models | https://arxiv.org/abs/2612.30710 | Inference, Cache | 混合语言模型的跨模型缓存复用 |
| 61 | DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models | https://arxiv.org/abs/2612.30417 | Decoding, Diffusion | 块内自回归解码加速扩散语言模型 |
| 62 | Padding-Aware Adaptive Speculative Decoding for Efficient Deterministic LLM Serving | https://arxiv.org/abs/2612.31105 | Speculative Decoding | 填充感知自适应推测解码实现确定性高效服务 |
| 63 | On the Bias of Sparse Attention Prefilling: Where the Question Sits Decides the Score | https://arxiv.org/abs/2612.28503 | Sparse Attention | 稀疏注意力预填充的位置偏差：问题所在位置决定注意力分数 |

---

## 排除记录

以下论文因不符合筛选条件被排除：
- 纯医学AI：RIGI-1 Hill-Climbing Medicine (2612.30445), Ask Less Ask Right Clinical LLM Agents (2612.30413), ClinTRACE (2612.29148), LLM-PROMs Vision Health (2612.30914), Clinical Arena 指南检索 (2612.29127)
- 纯CV / 非LLM核心：DispatchEvolve 打车调度 (2612.31313), CaRP 解析置信度基准 (2612.31361), Optimal Sequential Calibration 纯理论 (2612.31356), SCD 基因表达 (2612.31348), Image2MUA 神经信号生成 (2612.30364)
- 其他：DARL 文档标记生成 (2612.30164, ECCV, 偏OCR), Nepal TTS 小语种 (2612.31279), Pólya Grammars 形式语言 (2612.31121)

---

## 数据源状态

| 数据源 | 状态 | 备注 |
|--------|------|------|
| arXiv 网页抓取 | ✅ 成功 | cs.CL 前150条 + cs.AI 前100条 + cs.LG 部分，覆盖 12.18（五）与 12.21（一）两批次 |
| Hugging Face Papers | ❌ 不可达 | huggingface.co 连续 4 次网络失败，本周无 HF trending 补充 |
| PaperWeekly | ❌ 无结果 | kimi_search 未检索到本周有效精选列表 |
