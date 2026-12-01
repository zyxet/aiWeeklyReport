# 📄 本周候选论文池（22篇）

> **收集时间**: 2026-12-01（周二）| **覆盖区间**: 2026-11-24 ~ 2026-12-01 | **周次**: W49
> **来源**: arXiv API（cs.CL recent + 3 组关键词搜索：LLM+Agent / Multi-Agent+LLM / RAG+LLM）
> **注意**: HuggingFace Papers 页面网络超时未能访问；PaperWeekly 本周精选未检索到新一期；cs.AI/cs.LG 通过关键词搜索覆盖
> **筛选规则**: 保留 LLM / Agent / RAG / CoT / Reasoning / Long Context / Multimodal(VLM) 相关；排除纯医学 AI、纯 CV（非 VLM）、纯领域应用

---

## 🤖 Agent 系统与智能体（10 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 1 | MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses | [arxiv.org/abs/2611.37957](https://arxiv.org/abs/2611.37957) | Agent, Tool-Use, Benchmark | 面向真实任务委托场景的工具使用基准，系统评测 LLM Agent 在 harness 下的可信委托能力 |
| 2 | Bench the Weights: Can AI Agents Debug Neural Networks? | [arxiv.org/abs/2611.37936](https://arxiv.org/abs/2611.37936) | Agent, Weight-Space, Debugging | 让 AI Agent 直接调试神经网络权重——诊断 misbehavior 并修复模型，开辟 agent 调试模型的新范式 |
| 3 | Generalization, Explainability and Limitation of Weight-Space Programming | [arxiv.org/abs/2611.37841](https://arxiv.org/abs/2611.37841) | Weight-Space, Agent, Analysis | 系统性分析权重空间编程的泛化能力、可解释性与局限，为 agent 操作模型权重提供理论参考 |
| 4 | OpenWSP: How Much Weight Can Your LLM Bench? | [arxiv.org/abs/2611.36676](https://arxiv.org/abs/2611.36676) | Weight-Space, Benchmark | 权重空间理解基准：测试 LLM "看到"神经网络权重后能做什么，量化模型级理解能力 |
| 5 | SkillACE: Fine-Grained Agent Skill Evolution via Adaptive Error Taxonomy | [arxiv.org/abs/2611.37670](https://arxiv.org/abs/2611.37670) | Agent, Skill Evolution, Self-Improvement | 基于自适应错误分类法的细粒度 Agent 技能进化框架，从失败中提取结构化知识实现持续自我改进 |
| 6 | G-Skill: Graph-Grounded Skill Evolution for Agentic RL | [arxiv.org/abs/2611.36935](https://arxiv.org/abs/2611.36935) | Agent, RL, Skill Graph | 将技能组织为图结构并通过 Agentic RL 驱动进化，实现长程任务中技能的高效积累与迁移 |
| 7 | ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic RL | [arxiv.org/abs/2611.37624](https://arxiv.org/abs/2611.37624) | Agent, RL, Credit Assignment | 将长程 Agentic RL 的信用分配分解为多个层次，缓解稀疏奖励下长链任务的学习困难 |
| 8 | DSArena: Evaluating LLMs as Data Science Agents | [arxiv.org/abs/2611.36888](https://arxiv.org/abs/2611.36888) | Agent, Benchmark, Data Science | 评测 LLM 作为数据科学 Agent 的端到端能力：从数据清洗、特征工程到建模与解释 |
| 9 | A2Optimizer: Accelerating LLM Serving with Agents | [arxiv.org/abs/2611.36831](https://arxiv.org/abs/2611.36831) | Agent, Systems, Serving | 用 Agent 加速 LLM 推理服务：自动调优批处理、调度与内存管理，提升服务吞吐量 |
| 10 | AutoAlphaBench: Can an Agent Find Alpha that Survives the Future? | [arxiv.org/abs/2611.37610](https://arxiv.org/abs/2611.37610) | Agent, Financial, Benchmark | 量化投资基准：评测 Agent 能否发现跨时间段稳健的 alpha 信号而非过拟合历史数据 |

## 🔐 Agent 安全（3 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 11 | Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents | [arxiv.org/abs/2611.36559](https://arxiv.org/abs/2611.36559) | Agent, Security, Self-Improvement | 自动构建防御性安全 Agent 的 harness：优化器模型提议编辑 agent/工具/委派边/记忆，验证门控保留改进，修复成功率提升 58%-750% |
| 12 | DefenseComposer: Defense Stacking Against Indirect Prompt Injection | [arxiv.org/abs/2611.37071](https://arxiv.org/abs/2611.37071) | Agent Security, Prompt Injection, Defense | 多层防御叠加策略对抗间接提示注入攻击，系统比较不同防御组合在 agent 场景下的有效性 |
| 13 | ChainVul: A Vulnerability Benchmark for LLM and Agent | [arxiv.org/abs/2611.37035](https://arxiv.org/abs/2611.37035) | Agent, Security, Benchmark | LLM/Agent 漏洞基准：覆盖从模型层到工具链的多种攻击向量，评测端到端安全性 |

## 🔄 Multi-Agent（2 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 14 | Redundancy Is Not Independence: Measuring and Delaying Opinion Homogenization in Multi-Agent LLM Systems | [arxiv.org/abs/2611.37216](https://arxiv.org/abs/2611.37216) | Multi-Agent, Diversity, Safety | 25 个 persona Agent 在 3 种网络结构下讨论 4 个争议话题：群体交互导致观点同质化远超个体独处，prompt 策略只能延迟不能阻止——多 Agent 安全机制的独立性假设被系统打破 |
| 15 | Coding Agents Are Zero-Shot Coordinators | [arxiv.org/abs/2611.37528](https://arxiv.org/abs/2611.37528) | Multi-Agent, Coding, Coordination | 编码 Agent 无需训练即可充当零样本协调者：自发分配子任务、解决依赖冲突，展现涌现的多 Agent 协作能力 |

## 🔍 RAG 检索增强（2 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 16 | A Single Pass Captures the Gain of Document Assessment in RAG | [arxiv.org/abs/2611.37839](https://arxiv.org/abs/2611.37839) | RAG, Efficiency, Document Assessment | 单次评估 pass 即可捕获 RAG 文档评估的全部收益，多次判断/额外角色/答案投票只增加调用次数不带来可靠增益——在固定检索器和生成器下回答"评估到底需要多少工作量" |
| 17 | KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG | [arxiv.org/abs/2611.36349](https://arxiv.org/abs/2611.36349) | RAG, KV Cache, Efficiency, NeurIPS 2026 | 扰动理论驱动的 token 风险评分用于 RAG 场景 KV cache 选择性复用：一阶分析追踪复用误差传播，2.22× TTFT 加速仅牺牲 18% 质量 |

## 🧠 Reasoning / CoT / 推理（2 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 18 | Spontaneous Reasoning Reorders Language Models' Gains from Chain-of-Thought | [arxiv.org/abs/2611.37660](https://arxiv.org/abs/2611.37660) | CoT, Reasoning, Analysis | 发现模型自发推理能力会重排 CoT 带来的收益——CoT 增益取决于模型已有的内在推理水平，为推理增强策略提供新的分析视角 |
| 19 | Can an LLM Reason Like a Lawyer? | [arxiv.org/abs/2611.37706](https://arxiv.org/abs/2611.37706) | Reasoning, Legal, Evaluation | 系统评测 LLM 是否能像律师一样推理：法律推理链的构建、先例引用与论证结构分析 |

## ⚡ 训练与后训练（3 篇）

| # | 标题 | 链接 | 标签 | 一句话摘要 |
|---|------|------|------|-----------|
| 20 | Think in Percentiles: Truncation-Robust Value Estimation in Post-Training | [arxiv.org/abs/2611.37948](https://arxiv.org/abs/2611.37948) | Post-Training, RL, Value Estimation | 百分位数思考：截断鲁棒的价值估计方法改进 LLM 后训练中的 RL 信号，缓解 outlier 奖励对价值函数的扭曲 |
| 21 | Reconciling Conflicting Signals in LLM Post-Training | [arxiv.org/abs/2611.37385](https://arxiv.org/abs/2611.37385) | Post-Training, Alignment, Analysis | 分析并调和 LLM 后训练中的冲突信号：不同奖励源/偏好数据之间的不一致性及解决策略 |
| 22 | PocketRL: Training 7B LM with RL on One RTX 5090 | [arxiv.org/abs/2611.37942](https://arxiv.org/abs/2611.37942) | RL, Efficient Training, Democratization | 单张 RTX 5090 上用 RL 训练 7B 模型：极限显存优化 + 梯度检查点 + off-policy 复用，让个人研究者也能跑 RL post-training |

---

## ❌ 排除记录（9 篇）

| 标题 | 排除原因 |
|------|---------|
| ICUGuardian: ICU Monitoring Clinical Agent | 纯医学 AI（ICU 监测） |
| ReGeNet: Multimodal Intent-Based Networking | 网络工程领域应用 |
| Wireless-OptSG: Multi-Agent Wireless Optimization | 通信领域优化应用 |
| RTLDetective: Agentic RTL Debugging | 硬件 EDA 领域（过于专门） |
| VLM Product Ranking in E-commerce | 电商搜索排序（领域应用） |
| JAMN Bot: University RAG Chatbot | 教育行政领域应用 |
| MAASAI: Multi-Agent Astronomy | 天文领域应用 |
| Validating Multi-Model AI-Generated Acceptance Criteria | 软件工程需求验证（领域应用） |
| Machine Learning-Driven RAG System Design (Chemistry) | 化学领域应用 |

---

## 📊 本周趋势观察

1. **Agent 的自我改进成为主线**：SkillACE（错误分类驱动技能进化）、G-Skill（图结构技能图）、Reinforcement Building（自动构建防御 harness）三篇论文从不同角度切入"agent 如何让自己变得更好"——从手写 prompt 到自动进化，harness 工程正在从手艺活变成可学习的目标
2. **权重空间编程（Weight-Space Programming）集中爆发**：Bench the Weights、OpenWSP、Generalization of WSP 三篇论文同时出现在同一周，LLM 直接"看懂并修改"神经网络权重的新范式正在从概念走向可评测
3. **多 Agent 的独立性假设继续被拆解**：上周 Persuasion from Within 展示恶意 Agent 的内部攻击，本周 Redundancy Is Not Independence 证明即使是良性 Agent 群体也会自然走向观点同质——"多 Agent 天然更安全"的叙事正在遭受系统性打击
4. **RAG 效率优化进入理论驱动阶段**：KVFocus 用扰动理论分析 KV cache 复用误差的传播路径，A Single Pass 用对照实验回答"文档评估到底需要多少 pass"——RAG 优化从经验调参转向理论指导
5. **RL post-training 民主化**：PocketRL 把 7B RL 训练压到单张消费级 GPU，结合上周的 efficient RL 趋势，个人研究者距离"自己做 RL post-training"越来越近
