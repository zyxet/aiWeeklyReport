# 论文池 2026-W53（周二论文雷达）

> **本周候选论文池（33篇）**｜收集时间：2026-12-29 10:00 (Asia/Shanghai)
> 覆盖窗口：2026-12-21 ~ 2026-12-28 提交（arXiv 本周 listing + HF Papers 12-25 批次热榜）
> 来源：arXiv cs.CL / cs.LG / cs.AI recent 页面（本周 737 / 1494 / 1608 条）、Hugging Face Papers trending（12-25 周末批次，RSIBench 领跑）、PaperWeekly（本周未检索到新一期，跳过）
> 排除规则：纯医学 AI、纯 CV（VLM 相关保留）
> 备注：HF 主页直连失败，热榜数据经 Hub API 镜像源交叉核对（ruiapp / crosswalk / chatpaper / frankbueltge，票数一致）；RSI（递归自我改进）主题本周扎堆，占热榜近半

## 🤖 Agent / 智能体

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 1 | RSIBench: Can AI Agents Improve Their Own Harnesses? | https://arxiv.org/abs/2612.41450 | Agent, RSI, Benchmark | 首个系统评测 AI 智能体能否改进自身运行脚手架（harness）的基准，HF 12-25 批次票王（~189 票）。 |
| 2 | 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements | https://arxiv.org/abs/2612.41291 | Coding Agent, Benchmark | 评测编程智能体在需求持续变更下构建可玩 3D 游戏的能力，HF 热榜第 1（~235 票）。 |
| 3 | WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration? | https://arxiv.org/abs/2612.39766 | Coding Agent, Browser, Benchmark | 给智能体浏览器访问权和 16 小时，要求离线重建整站（70 站点、46916 隐藏测试），最好模型仅 26.1% 通过率。 |
| 4 | DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses | https://arxiv.org/abs/2612.39844 | Coding Agent, Testing | 差分测试编码智能体 harness 的"过度积极"行为（如擅自重构、越权执行）。 |
| 5 | EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback | https://arxiv.org/abs/2612.39703 | Coding Agent, RL | 用静态分析+执行反馈的 RL 让编码智能体适配私有代码库。 |
| 6 | BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests | https://arxiv.org/abs/2612.40707 | Agent, Benchmark | 从自然语言描述自动构建可执行的智能体基准，降低基准开发成本。 |
| 7 | A Good Hunch: Search Agents Write Part of the Answer Before They See a Result | https://arxiv.org/abs/2612.40000 | Search Agent, Reasoning | 搜索智能体在拿到检索结果前先写下"直觉答案"，反而提升多跳问答表现。 |
| 8 | RL from Outcomes Underpays Checking Evidence in Tool-Using Agents | https://arxiv.org/abs/2612.40924 | Tool Use, RLHF, Agent | 基于结果的 RL 奖励会低估"查证证据"行为，导致工具型智能体偷懒。 |
| 9 | Omni-Agent: Harnessing Agents for Any Modality | https://arxiv.org/abs/2612.35524 | Agent, Multimodal | 统一任意模态（医学体数据、地震信号、雷达等）的智能体框架。 |

## 🔗 Multi-Agent / 自组织与自我改进

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 10 | Self-Managing Agent Teams Achieve Collective Intelligence (SMAT) | https://arxiv.org/abs/2612.34628 | Multi-Agent, Self-Organizing | 无中央规划者的自管理智能体团队（最多 147 个 agent），3 小时从零造出超越 SMT-COMP 2026 全部赛道冠军的求解器。 |
| 11 | Organizational AGI: From Autonomous Agents to Self-Evolving Organizations | https://arxiv.org/abs/2612.31967 | Multi-Agent, Organization | 借鉴人类组织（角色、共享记忆、运行规则）构建可自演化的组织级 AGI，HF 热榜第 4（~62 票）。 |
| 12 | Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate | https://arxiv.org/abs/2612.39353 | RSI, Multi-Agent | 上海 AI Lab 的通用递归自我改进平台，统一"演化循环+门控"机制，HF 热榜第 5。 |
| 13 | RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents | https://arxiv.org/abs/2612.41368 | RSI, Agent | 让通用智能体演化、扩展并最终内化自身 harness 的 RSI 框架，HF 热榜第 9。 |
| 14 | Ramulus: A Multi-Agent System for Sustained Research | https://arxiv.org/abs/2612.41435 | Multi-Agent, Research | 面向持续性科研任务的多智能体系统，强调长周期任务中的分工与上下文延续。 |
| 15 | A Cost Audit of Model Calls, Consensus and Review in an Open-Source Agent System | https://arxiv.org/abs/2612.40969 | Multi-Agent, Cost, Efficiency | 审计开源多智能体系统中模型调用、共识与互审的成本结构，指出共识机制的浪费点。 |
| 16 | State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs | https://arxiv.org/abs/2612.40097 | Multi-Agent, Handoff | 研究智能体间交接（handoff）时，用自然语言传递状态如何重塑后续任务执行。 |

## 🧠 Reasoning / CoT / 训练方法

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 17 | Continuous Diffusion Language Models Can Beat GPTs on Intelligence Tasks | https://arxiv.org/abs/2612.40371 | Diffusion LM, Reasoning | 连续扩散语言模型在智力任务上首次超越同规模 GPT 式自回归模型。 |
| 18 | Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs | https://arxiv.org/abs/2612.40806 | Reasoning, Metacognition | 引入元认知重平衡探索-利用权衡，改善 LLM 深思链的探索效率。 |
| 19 | Beyond Consensus: Anchoring Self-Evolving Reasoning in Code Execution | https://arxiv.org/abs/2612.40227 | Reasoning, Self-Evolving | 用代码执行锚定自演化推理，突破多智能体"共识即上限"的瓶颈。 |
| 20 | Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | https://arxiv.org/abs/2612.41432 | Reasoning, Architecture | LLM 直接编写 Transformer 权重（循环权重空间编程），解决长算法推理任务。 |
| 21 | Nesterov Policy Optimization | https://arxiv.org/abs/2612.41057 | RL, Post-Training | 将 Nesterov 动量引入策略优化，HF 热榜在榜（~14 票），后训练新配方。 |
| 22 | Data-Centric Reward Model Debiasing | https://arxiv.org/abs/2612.40318 | RLHF, Reward Model | 数据中心的奖励模型去偏方法，缓解 RM 的位置偏置与长度偏置。 |
| 23 | Auditing LLM-as-a-Judge Biases in Decision Models | https://arxiv.org/abs/2612.41429 | LLM-as-Judge, Evaluation | 审计 LLM 裁判在决策模型评测中的系统性偏置。 |

## 🔍 RAG / Long Context / Agent Memory

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 24 | Learning What to Remember: Dedicated Memory Writers for Long-Term AI Agents (MemoraX W1) | https://arxiv.org/abs/2612.37536 | Agent Memory, Long-Term | 9B 专用记忆写入模型决定"记什么、怎么记"，八项公开记忆基准最高分，HF 12-24 单日票王。 |
| 25 | What Matters Under a Token Budget? Conversational Memory Retrieval | https://arxiv.org/abs/2612.40094 | Memory, Token Budget | 在 token 预算约束下系统研究对话记忆检索：什么该记、什么该丢。 |
| 26 | HandyMem: Live Conversational Memory for Edge Devices | https://arxiv.org/abs/2612.39825 | Memory, Edge, Efficient | 端侧设备的实时对话记忆系统，轻量到可跑在手机端。 |
| 27 | Memory in the Last Place: Stored Records for Coding Agents | https://arxiv.org/abs/2612.41406 | Coding Agent, Memory | 为编码智能体设计"最后才看"的存储记录机制，分离即时上下文与长期档案。 |
| 28 | GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval | https://arxiv.org/abs/2612.40121 | RAG, GraphRAG | 不用图数据库实现 GraphRAG：双索引三元组检索替代昂贵的图存储。 |
| 29 | ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM | https://arxiv.org/abs/2612.32186 | Long Context, Hybrid LLM, KV Cache | 揭示混合（线性注意力+softmax）LLM 中保留循环状态为何破坏注意力汇聚点，HF 热榜第 3（~79 票）。 |

## 👁️ Multimodal / VLM

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 30 | 360°-JEPA: Towards Predictive Multimodal Understanding in 360° Scenes | https://arxiv.org/abs/2612.22573 | VLM, Spatial Intelligence | 面向 360° 场景的 JEPA 预测式多模态理解，HF 月度榜第 1（周热榜在榜）。 |
| 31 | Is Multimodal Robustness Really Multimodal? Auditing Modality Utility under Text Degradation | https://arxiv.org/abs/2612.39838 | VLM, Robustness | 审计多模态鲁棒性：文本退化时模型是真在用视觉，还是在赌文本先验。 |
| 32 | LiveDraft: Speculative Revision for Streaming Vision-Language Inference | https://arxiv.org/abs/2612.40183 | VLM, Streaming, Inference | 流式 VLM 推理的投机式修订，降低视觉语言模型的流式响应延迟。 |

## ⚖️ 评估方法

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|------------|
| 33 | PeerEval: Ranking LLMs Through LLM-Generated Peer Review | https://arxiv.org/abs/2612.39779 | Evaluation, Peer Review | 开源工具包/榜单：让 LLM 互相写同行评审并排名，提供新的模型评估视角。 |
