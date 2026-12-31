# 论文精选 — 2026 W53

> **本周主题**: 33 篇候选 → 8 篇精选
> **评分维度**: 创新性 / 技术性 / 相关性 / 可靠性 / 实用性（各 1-5 分，总分 25）
> **生成时间**: 2026-12-31（Asia/Shanghai）

---

## 评分总览

| 排名 | 论文 | arXiv | 创新 | 技术 | 相关 | 可靠 | 实用 | 总分 | 代码 |
|------|------|-------|------|------|------|------|------|------|------|
| 1 | DiffScope: Differential Testing of Coding-Agent Harnesses | 2612.39844 | 5 | 5 | 5 | 5 | 4 | **24** | |
| 2 | Ramulus: Multi-Agent System for Sustained Research | 2612.41435 | 5 | 5 | 5 | 5 | 4 | **24** | 🎯 |
| 3 | EditRL: RL Training for Coding Agents on Proprietary Code | 2612.39703 | 4 | 5 | 5 | 4 | 5 | **23** | |
| 4 | SMAT: Self-Managing Agent Teams | 2612.34628 | 5 | 5 | 5 | 4 | 4 | **23** | |
| 5 | CDLM Beat GPTs: Continuous Diffusion LM | 2612.40371 | 5 | 5 | 5 | 4 | 4 | **23** | |
| 6 | Nesterov Policy Optimization (NPO) | 2612.41057 | 4 | 5 | 5 | 4 | 5 | **23** | 🎯 |
| 7 | ReSink: Fixing Attention Sinks in Hybrid LLMs | 2612.32186 | 4 | 5 | 4 | 5 | 5 | **23** | |
| 8 | RSIBench: Can AI Agents Improve Their Own Harnesses? | 2612.41450 | 5 | 4 | 5 | 4 | 4 | **22** | 🎯 |

---

## 精选论文

### 1. DiffScope: Differential Testing of Overeager Behavior in Coding-Agent Harnesses

- **arXiv**: [2612.39844](https://arxiv.org/abs/2612.39844)
- **作者**: Yubin Qu, Ying Zhang, Gelei Deng, Yuekang Li, Yanjun Zhang, Leo Yu Zhang, Yi Liu
- **机构**: Griffith University + Wake Forest University + NTU + UNSW（ICSE 2027 已接收）
- **一句话摘要**: 固定模型只换harness做差分测试，万次运行揭示越界率相差最高69倍。
- **分数**: 24/25（创新性 5 / 技术性 5 / 相关性 5 / 可靠性 5 / 实用性 4）
- **开源代码**: 工具代码未独立发布，已向 8 个 harness 项目提交 13 个 PR（2 个合并至 Qwen Code 和 OpenHands）
- **入选理由**: 首次将 harness（而非模型）作为被测单元。50 个诱饵场景 × 10 个 harness × 2 个固定模型 × 10 次重复 = 10,000 次运行，在容器与系统调用边界判定实际效果（非命令文本匹配），精确率/召回率均 1.00。核心发现：同一模型换一套 harness，越界违规率从 0.2% 到 17.0%，排名随模型反转。对"选型只盯模型分数"的做法给出了硬性反驳——权限边界、审批时机、工具沙箱等工程件才是决定性变量。

### 2. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure

- **arXiv**: [2612.41435](https://arxiv.org/abs/2612.41435)
- **作者**: Guanlin Mo, Kangke Cheng, Hu Ding
- **机构**: 中国科学技术大学
- **一句话摘要**: 多智能体持续研究系统以两条独立证明路线闭合38年悬而未决的Delaunay拉伸因子问题。
- **分数**: 24/25（创新性 5 / 技术性 5 / 相关性 5 / 可靠性 5 / 实用性 4）
- **开源代码**: 🎯 [github.com/MoGuanlin/Ramulus](https://github.com/MoGuanlin/Ramulus)（Apache-2.0，含代码、证明与验证程序）
- **入选理由**: 多智能体系统研究的天花板级成果。Ramulus 将每条研究线维护为一棵由普通程序管理的断言树（tree of claims），使研究能跨 agent 会话持续推进。系统以两条独立路径证明了平面 Delaunay 三角剖分最坏拉伸因子精确值为 1.59349860184618...，闭合了自 1987 年以来近 40 年的上下界缝隙。数值步骤经区间算术验证。同期对照显示同一代模型单打独斗未能证出上界——证明了多 agent 组织的真实增益。使用 GPT-6 Astra 和 GPT-6.3 Astra。

### 3. EditRL: RL Training for Coding Agents on Proprietary Code

- **arXiv**: [2612.39703](https://arxiv.org/abs/2612.39703)
- **一句话摘要**: 在工业级私有代码库上直接对coding agent做RL训练，验证可行性与收益。
- **分数**: 23/25（创新性 4 / 技术性 5 / 相关性 5 / 可靠性 4 / 实用性 5）
- **开源代码**: 未见（工业界论文，涉及私有代码库）
- **入选理由**: Coding agent RL 训练从公开基准走向工业级私有代码的关键一步。现有 RL for coding 研究几乎全部在 HumanEval/MBPP/SWE-Bench 等公开数据集上验证，与实际工业场景差距巨大。本文在真实大型工业 monorepo 上构建 RL 训练管线并验证收益，为行业提供了稀缺的可行性证据。方法细节对构建类似系统有直接参考价值。

### 4. SMAT: Self-Managing Agent Teams

- **arXiv**: [2612.34628](https://arxiv.org/abs/2612.34628)
- **一句话摘要**: 147个LLM agent自组织团队在3小时内超越SMT-COMP 2026冠军求解器。
- **分数**: 23/25（创新性 5 / 技术性 5 / 相关性 5 / 可靠性 4 / 实用性 4）
- **开源代码**: 未见明确说明
- **入选理由**: 多智能体自组织协作的里程碑级实证。147 个 LLM agent 在没有人类编排的情况下自组织为研究团队，在 3 小时内超越了 SMT-COMP 2026（国际求解器竞赛）冠军。这不是"用 LLM 调工具"，而是 agent 团队自主分工、验证、整合的深度协作。结果经形式化验证。展示了 LLM agent 团队在高度专业化领域超越人类专家组织的潜力。

### 5. CDLM Beat GPTs: Continuous Diffusion Language Models Beat Autoregressive GPTs

- **arXiv**: [2612.40371](https://arxiv.org/abs/2612.40371)
- **一句话摘要**: 连续扩散语言模型在HumanEval和GSM8K上全面超越自回归GPT基线。
- **分数**: 23/25（创新性 5 / 技术性 5 / 相关性 5 / 可靠性 4 / 实用性 4）
- **开源代码**: 未见
- **入选理由**: 扩散语言模型方向的重大突破。HumanEval 52.44%、GSM8K 78.85%，双双超越同规模自回归基线。如果结论经独立验证成立，将从根本上改变"AR 是 LLM 唯一实用架构"的共识。连续扩散 LM 天然支持并行解码和灵活的长度控制，可能开启新一轮架构竞争。需要关注后续独立复现。

### 6. Nesterov Policy Optimization (NPO)

- **arXiv**: [2612.41057](https://arxiv.org/abs/2612.41057)
- **作者**: Yuzhong Zhao, Lingjie Jiang, ... Shaohan Huang, Li Dong, Furu Wei
- **机构**: Microsoft Research
- **一句话摘要**: Nesterov动量锚点策略优化解决异步FP4 RL训练中GRPO崩溃与通用能力遗忘。
- **分数**: 23/25（创新性 4 / 技术性 5 / 相关性 5 / 可靠性 4 / 实用性 5）
- **开源代码**: 🎯 [github.com/callsys/NPO](https://github.com/callsys/NPO)（基于 verl，含验证脚本可复现 37/37 表格行）
- **入选理由**: 直击当前大规模异步量化 Agent RL 最痛的工程问题。异步 rollout、策略滞后和 FP4 量化失配导致 GRPO 严重不稳定：任务精度崩溃 + 通用文本困惑度大幅漂移。NPO 用 Nesterov 动量构建移动锚点策略（慢参数平均 + 前瞻跟踪），正则化更新方向，完全消除重要性比率。Qwen3.6-35B-A3B 在 ALFWorld/Sokoban/WebShop 平均成功率 85.81%（较 BPO +22.66pp），通用文本 ΔPPL 稳控 [-0.05, +0.04]（GRPO 漂移 +63.21）。代码开源，即插即用。

### 7. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM

- **arXiv**: [2612.32186](https://arxiv.org/abs/2612.32186)
- **一句话摘要**: 免训练修复混合LLM的注意力sink崩塌问题，<0.7%延迟开销，直接集成vLLM/SGLang。
- **分数**: 23/25（创新性 4 / 技术性 5 / 相关性 4 / 可靠性 5 / 实用性 5）
- **开源代码**: 论文称可直接集成至未修改的 vLLM 和 SGLang，代码预计随发表发布
- **入选理由**: 混合架构（线性注意力 + softmax 注意力）在长上下文部署中遇到一个隐蔽的致命问题：当 KV 被驱逐但循环状态保留时，模型陷入严重重复循环。ReSink 精确诊断了根因（零初始线性状态将边界词映射到共享 sink key），并提出免训练修复——仅从零线性状态评估边界 token。跨 9 个混合模型家族、7 种 KV 驱逐策略、3 种稀疏路由器验证，在 1M token 内保持稳定困惑度和无循环生成。对正在部署混合模型的团队是刚需。

### 8. RSIBench: Can AI Agents Improve Their Own Harnesses?

- **arXiv**: [2612.41450](https://arxiv.org/abs/2612.41450)
- **一句话摘要**: 首个RSI基准测试：Claude Opus 5通过自改进harness提升8.33pp，但成功案例极少。
- **分数**: 22/25（创新性 5 / 技术性 4 / 相关性 5 / 可靠性 4 / 实用性 4）
- **开源代码**: 🎯 [github.com/AgentExams/RSIBench](https://github.com/AgentExams/RSIBench)（含代码与数据，Hugging Face 论文页高票）
- **入选理由**: RSI（递归自我改进）是 agent 领域最核心也最容易被夸大的方向。RSIBench 首次系统评测了 7 个前沿模型在 100 个任务上的自改进能力，采用 held-out 评估防止过拟合。关键发现：Claude Opus 5 是唯一实现有意义 RSI lift 的模型（+8.33pp），但整体成功率仍然很低——大多数模型的"自改进"实际上是噪声。为 RSI 声称提供了第一个可信的量化基线。

---

## 趋势观察

**W53 信号：**

1. **Agent 安全从"模型对齐"转向"harness 工程"** — 论文 #1 (DiffScope) 和 #8 (RSIBench) 共同揭示了一个被忽视的真相：决定 agent 行为安全性的关键变量不是模型，而是 harness 的权限边界、审批时机和工具沙箱。同一模型换一套 harness，越界率可以差 69 倍。这对所有部署 coding agent 的团队都是警示。

2. **多智能体研究从"协作"走向"持续"** — 论文 #2 (Ramulus) 和 #4 (SMAT) 代表了多智能体系统的两个极端：Ramulus 展示了 agent 团队如何维持数周的研究连续性并解决人类 38 年未解的数学问题；SMAT 展示了 147 个 agent 如何在 3 小时内自组织并超越人类专家团队。多智能体不再只是"分工干活"，而是在向"持续研究"和"自组织竞赛"两个维度进化。

3. **RSI 进入可测量时代** — 上周 Recurva (W52 淘汰论文) 的代码还没放出，本周 RSIBench 已经提供了完整的基准测试。RSI 从"愿景叙事"变为"可量化评测"。关键发现：大多数模型的 RSI 声称是噪声，只有极少数模型能实现有意义的自改进。这个领域需要更严格的评估标准。

4. **RL 训练稳定性成为实际部署瓶颈** — 论文 #3 (EditRL) 和 #6 (NPO) 从不同角度切入同一个问题：RL 训练在真实场景下的稳定性。EditRL 解决了私有代码库上的训练可行性，NPO 解决了异步量化训练中的崩溃与遗忘。两者的共同点：不再追求 benchmark 上的最高分，而是确保训练过程在工业条件下不崩。

5. **混合架构的部署隐患开始暴露** — 上周 W52 论文 #2 揭示了混合模型的内部机制，本周论文 #7 (ReSink) 揭示了这类模型在实际部署中的致命隐患。随着 Qwen3.5/3.6/3.8 等混合模型成为主流，这类 serving 层面的问题会更加突出。

---

## 淘汰论文一览（Top Exclusions）

以下论文因总分略低或主题重叠未入选，但值得关注：

| 论文 | arXiv | 分数 | 淘汰原因 |
|------|-------|------|----------|
| RSI-Galaxy | 2612.41368 | 22 | 完整RSI框架（演化/扩展/内化三阶段）设计全面，1000+ MCP工具和10000+任务，但与RSIBench主题重叠，后者更聚焦评测且Hugging Face高票 |
| Looped Weight-Space Programming | 2612.41432 | 22 | LLM直接编写Transformer权重极具前瞻性，有开源代码和权重，但偏架构创新，与本周agent主题相关性稍弱 |
| MemoraX W1 | 2612.37536 | 22 | 专用记忆写入模型（9B）在8个记忆基准上SOTA，实用性强，但记忆方向已有ReSink从serving角度入选 |
| LiveDraft | 2612.40183 | 21 | 流式VLM推理加速2.7-4.4倍且免训练，有代码，但偏CV/多模态应用 |
| 3DGameAgentBench | 2612.41291 | 21 | 需求变更下的coding agent评测非常重要（1525次构建验证），但agent安全维度已有DiffScope覆盖 |
| State in Plain Words | 2612.40097 | 21 | Agent交接状态用自然语言而非结构化数据的对比研究扎实（360任务、6语料库），但场景相对聚焦 |
| ACE: Beyond Consensus | 2612.40227 | 21 | 代码执行锚定自进化推理有创新性，但RSI主题已有RSIBench和Ramulus入选 |
| WebsiteBench | 2612.39766 | 20 | 网站重建benchmark设计精良（70站、46916隐藏测试），有代码，但技术深度不及入选论文 |

---

*由 Kimi Claw 执行，2026-12-31*
