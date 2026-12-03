# 论文精选短名单 - 2026-W49

> **生成时间**: 2026-12-03 (Thursday)
> **来源**: paper-pool-2026-W49.md（22 篇候选）
> **筛选**: 按评估打分表排序，保留 Top 8
> **论文池覆盖区间**: 2026-11-24 ~ 2026-12-01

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

### 1. Bench the Weights: Can AI Agents Debug Neural Networks?

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37936](https://arxiv.org/abs/2611.37936) |
| **作者** | Chaipat Tirapongprasert, Rajarshi Das, Parijat Dube |
| **评分** | **24 / 25** |
| **一句话摘要** | 基准测试AI智能体在权重空间直接调试神经网络的能力：42个被注入bug的预训练网络，最强agent(GPT-6.2 Astra)平均恢复80%性能。 |
| **代码** | ✅ 开源（论文页有SOURCE CODE链接） |

**评分细项**: 创新性 5 | 技术性 5 | 相关性 5 | 可靠性 5 | 实用性 4

**入选理由**: 开辟"weight-space debugging"全新评测维度，横跨19个前沿模型，揭示agent能定位bug但常误撤销正确修改的有趣失败模式。对agent能力边界研究有重要参考价值。

---

### 2. MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37957](https://arxiv.org/abs/2611.37957) |
| **作者** | Chieh-Jen Wang, Yuan Tian, Jialong Wu 等 |
| **评分** | **23 / 25** |
| **一句话摘要** | 可信工具使用基准：模拟35个真实服务共809个工具，支持跨harness统一评测agent任务委派能力。 |
| **代码** | 🔶 待确认（论文提及自包含沙箱环境，未明确GitHub链接） |

**评分细项**: 创新性 4 | 技术性 5 | 相关性 5 | 可靠性 5 | 实用性 4

**入选理由**: 与 OpenClaw/Agent 周报方向高度契合。35个服务×809个工具的规模化设计加上跨harness公平比较协议，解决了agent评测中harness差异导致的不公平比较问题。

---

### 3. PocketRL: Low-Cost Memory-Efficient RLVR Training

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37942](https://arxiv.org/abs/2611.37942) |
| **作者** | Stephen Chung 等 |
| **评分** | **23 / 25** |
| **一句话摘要** | 单张RTX 5090仅8小时$4.71即可RLVR训练7B模型，通过梯度投影+16位权重训练将内存占用降低84%。 |
| **代码** | ✅ 开源（"We open-source our PocketRL code base"） |

**评分细项**: 创新性 5 | 技术性 5 | 相关性 4 | 可靠性 4 | 实用性 5

**入选理由**: RLVR训练成本一直是post-training的核心瓶颈。PocketRL将7B模型训练成本压到个位数美元，让更多研究团队能负担RLVR实验，实用价值极高。ActGRA梯度投影方法具有技术新颖性。

---

### 4. Reinforcement Building: Toward Self-Improving Harnesses for Defensive Software Security Agents

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.36559](https://arxiv.org/abs/2611.36559) |
| **作者** | Amine Lbath 等 |
| **评分** | **22 / 25** |
| **一句话摘要** | 无需更新权重，通过执行反馈自动构建防御agent的harness结构，修复成功率提升58%-750%。 |
| **代码** | 🔶 待确认 |

**评分细项**: 创新性 5 | 技术性 4 | 相关性 4 | 可靠性 5 | 实用性 4

**入选理由**: 提出了"Reinforcement Building"范式——用强化学习思想自动优化agent harness（agents/tools/edges/memory），而非优化模型权重。在SEC-bench上超越ContraFix 21%，比RLVR少7.4倍训练episode达到同等成功率。

---

### 5. SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37670](https://arxiv.org/abs/2611.37670) |
| **作者** | (Qwen Team 相关) |
| **评分** | **21 / 25** |
| **一句话摘要** | 从agent失败中归纳自适应错误分类法，每类错误绑定一个细粒度Skill，四基准平均提升11.5分且跨模型迁移。 |
| **代码** | 🔶 待确认 |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 4

**入选理由**: 解决了agent技能进化中"共享Skill修订互相干扰"的核心问题。以错误类别为组织单元，使每条修正只影响同类别失败，避免不同错误混在一起导致的退化。技能还可跨LLM迁移。

---

### 6. ProCAP: Process Consistency for Agentic Reinforcement Learning

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37624](https://arxiv.org/abs/2611.37624) |
| **作者** | (未完整提取) |
| **评分** | **21 / 25** |
| **一句话摘要** | 为agentic RL引入过程一致性奖励，约束推理与行动间的逻辑连贯性，多基准平均提升8.4分。 |
| **代码** | 🔶 待确认 |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 4

**入选理由**: 针对agentic RL中reward稀疏的问题，提出过程级别的consistency信号，不仅看结果还看推理-行动链是否自洽。这是agentic RL方向的重要改进。

---

### 7. DSArena: Evaluating Data Science Agents on Real-World Data Tasks

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.36888](https://arxiv.org/abs/2611.36888) |
| **作者** | (未完整提取) |
| **评分** | **21 / 25** |
| **一句话摘要** | 数据科学agent基准：覆盖真实数据分析全链路任务，评测多步推理与工具调用能力。 |
| **代码** | 🔶 待确认 |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 5 | 可靠性 4 | 实用性 4

**入选理由**: 数据科学是agent落地的核心场景之一。DSArena提供了从数据清洗到建模的完整评测链路，弥补了现有agent基准过度偏向代码生成/网页浏览的空白。

---

### 8. WEBench: A Benchmark for Weight-Space Programming on Real-World Software

| 项目 | 信息 |
|------|------|
| **arXiv** | [2611.37841](https://arxiv.org/abs/2611.37841) |
| **作者** | (未完整提取) |
| **评分** | **20 / 25** |
| **一句话摘要** | 权重空间编程基准：99个真实任务，评测agent直接读写神经网络权重完成自修复的能力。 |
| **代码** | ✅ 有数据链接（"Tasks, weights, and attempt records are at this https URL"） |

**评分细项**: 创新性 4 | 技术性 4 | 相关性 4 | 可靠性 4 | 实用性 4

**入选理由**: 与 Bench the Weights 同属weight-space编程新兴方向但侧重不同——WEBench聚焦真实软件场景的权重修改任务。两篇互为补充，共同勾勒这一新范式的边界。

---

## 淘汰论文一览

| # | 论文 | arXiv | 总分 | 淘汰原因 |
|---|------|-------|------|----------|
| 9 | OpenWSP: An Open Framework for Weight-Space Programming | 2611.36676 | 19 | 与 WEBench/Bench the Weights 主题重复，作为框架论文优先级低于基准 |
| 10 | G-Skill: Group-Invariant Skill Induction for Agentic Systems | 2611.36935 | 19 | 与 SkillACE 主题重复，SkillACE 结果更强 |
| 11 | A2Optimizer: Agentic AI based Serving-Stack Optimizer | 2611.36831 | 19 | 偏系统工程/推理优化，与周报核心方向相关性较低 |
| 12 | AutoAlphaBench: Autonomous Research in Quantitative Factor Discovery | 2611.37610 | 18 | 领域较窄（量化金融），通用性有限 |
| 13 | DefenseComposer: Defense Stacking against Indirect Prompt Injection | 2611.37071 | 18 | 安全方向，相关但优先级低于入选论文 |
| 14 | ChainVul: LLM-Oriented Vulnerability Benchmark with Root Cause Chains | 2611.37035 | 18 | 安全评测方向，相关性一般 |
| 15 | LegalReasoningBench: Can an LLM Reason Like a Lawyer? | 2611.37706 | 18 | 法律垂直领域，NeurIPS 2026已接收但通用性有限 |
| 16 | Coding Agents Are Zero-Shot Coordinators | 2611.37528 | 17 | 有趣的发现型论文但深度有限 |
| 17 | When Does Document Assessment Help RAG? | 2611.37839 | 17 | RAG评估方向，增量贡献 |
| 18 | KVFocus: Perturbation-Theoretic KV Cache Reuse | 2611.36349 | 17 | 推理优化方向，偏系统而非智能体 |
| 19 | Reassessing Chain-of-Thought Gains: Requested vs Forced Answers | 2611.37660 | 17 | 方法论讨论，对实践指导有限 |
| 20 | CogACT2: Simple VLA for Generalist Robot Manipulation | 2611.37948 | 17 | ⚠️ 论文池标题与实际arXiv内容不符（池记录为"Think in Percentiles"，实际为VLA机器人论文），且VLA方向与核心方向偏离 |
| 21 | MOPA: Multi-Signal Optimization with Probabilistic Advantage | 2611.37385 | 17 | post-training优化，方向相关但结果增量有限 |
| 22 | Multi-Agent Stance Diversity Collapse | 2611.37216 | 16 | 现象观察型论文，缺乏可操作的解决方案 |

---

## 本周趋势观察

1. **Weight-Space Programming 爆发**: 22篇中4篇涉及权重空间操作（Bench the Weights / WEBench / OpenWSP），标志着agent从"写代码"进化到"直接改权重"的新范式。
2. **Agent 自我进化成为主线**: SkillACE / G-Skill / Reinforcement Building 均指向同一方向——让agent通过执行经验自动改进自身（无需更新模型参数）。
3. **Harness 工程受关注**: MultiVerse 的跨harness评测和 Reinforcement Building 的harness自动构建，说明社区已意识到harness对agent表现的关键影响。

---

*由周四论文精选任务自动生成 | 22篇候选 → 8篇精选*
