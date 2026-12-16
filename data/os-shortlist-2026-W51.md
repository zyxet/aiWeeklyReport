# 周三精选短名单 · 2026 W51

> 验证时间：2026-12-16 14:00 CST
> 数据来源：GitHub 实时 Star（star-history / ossradar / trendshift / GitHub 页面）、技术测评、媒体 coverage
> 筛选规则：删除 Star < 100 且无 coverage 的项目，保留 5–7 个

---

## 一、本周精选项目（7 个）

### 1. Niko1221/Strata — 消费级硬件本地大模型推理引擎
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~64,300**（GitHub 页面 12/14）｜周增 +6.7k，ossradar LLM 工具类周榜 **#1** |
| **语言/许可** | C++ / MIT |
| **技术测评** | quantaailabs 周报刊载（W49）；cldnavi 实测：RTX 5070 12GB 跑 125B MoE，Q2_0 写入 94 tok/s；ithub 评测收录；github-research.aiutil 给出「值得跟踪」评级 |
| **媒体 Coverage** | ✅ 多语言多家：quantaailabs（英文）、cldnavi（英文）、ithub.directory（英文）、github-research.aiutil（中文深度分析） |
| **一句话** | 让 12GB 消费级 GPU 跑 125B MoE 模型的推理引擎，Intel/AMD/NVIDIA/Apple 全平台，OpenAI + Anthropic 双 API 兼容，已接入 Claude Code / Codex / OpenClaw |

### 2. BaaRai/ARTEX — AI 自主渗透测试系统
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~32,100**（12/5 dot1q 数据）；12/1 为 28.3k，周增约 +2.3k |
| **语言/许可** | Python / AGPL-3.0 |
| **技术测评** | 每条发现附带请求/响应证据链；工具链含 secret key 劫持、钓鱼代理模块、无状态多 agent 架构；英文版基于上游 Autumn-27/ARTEX |
| **媒体 Coverage** | ✅ 极重：FBI FLASH 预警 + CERT-EU 告警 + AIVillage 讨论；中文侧 dot1q、xveil、1ai.net 三家详评 |
| **一句话** | 登顶 GitHub 的 AI 自动渗透测试平台，因能力过强已触发执法机构安全预警——技术价值与合规风险并存，值得关注但仅可在授权环境使用 |

### 3. thesysdev/openui — 生成式 UI 开放标准
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~23,400**（star-history 12/16）；12/5 GitHub Trending **#1**；周增 +1.2k |
| **语言/许可** | TypeScript / MIT |
| **技术测评** | TechPilot.ai 长文测评（1.0 版本：custom functions / actions / library.extend / message format）；capitalandcompute.net 深度解析；被 arXiv 论文（2610.32129）引用；OpenUI Lang 专为 LLM 流式输出设计的紧凑语言 |
| **媒体 Coverage** | ✅ 充足：TechPilot、capitalandcompute、Product Hunt 发布纪录、arXiv 学术引用、yanzhifeng 中文雷达 |
| **一句话** | 自称「Generative UI 的开放标准」，Thesys 公司维护（类比 Vercel 之于 Next.js），OpenUI Lang 让模型逐行输出 UI 而非 JSON，全框架覆盖 React/Vue/Svelte/Angular/SwiftUI |

### 4. stablyai/orca — 多 Agent 并行编排桌面端
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~15,100**（候选池 12/14 数据）；月增 +10,248 |
| **许可** | MIT |
| **技术测评** | 桌面端并行运行 Claude Code / Codex 等多个编码 agent，各占用独立 Git worktree；支持 Slack / Linear / GitHub 下任务，返回经过测试的 PR；协调器-工人模型 + 决策门控 |
| **媒体 Coverage** | ✅ 充足：TechCrunch Disrupt 2026 提及、openorchestrators.org 收录、linuxgista / digitaldears 多语言测评 |
| **一句话** | 把「一个屏幕上同时跑多个 AI 编码 agent」做成产品级体验，月增万星的增速说明多 agent 编排正在从概念进入日常使用 |

### 5. RinDig/icm-architect — 流程即 Agent 架构
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~12,000**（star-history 12/16）；采集日（12/7）约 7,316，单周近翻倍 |
| **语言/许可** | Python / MIT |
| **技术测评** | 将一个流程/想法/问题设计为 ICM 工作区：编号文件夹承载顺序、层级结构承载上下文、Markdown 承载状态；Build + Restructure 双模式；兼容 Codex / Gemini CLI / Claude Code |
| **媒体 Coverage** | ✅ 充足：GitHub Trending 日榜 #1（12/7）、oschina 热榜详文、CNBlogs 收录、trendshift 追踪 |
| **一句话** | 把文件夹结构本身变成 agent 的可执行架构——可能是「Agent Skill」这个新品类里增长最快的项目，本质是在解决 agent 执行多步骤任务时的状态管理问题 |

### 6. HKUDS/Game-Anything — 万物皆可游戏的教育引擎
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~4,800**（12/10 gh-proxy 数据，4 天内达成） |
| **语言/许可** | Node.js / Python / MIT |
| **技术测评** | 港大数据智能实验室（HKUDS，DeepTutor 51.9k star 同组）出品；`ga` CLI  harness + 16 个首发游戏 + Playwright 视觉校验 + Agent Environment API（GymEnv/PettingZoo），人和 AI agent 都能玩 |
| **媒体 Coverage** | ✅ 中等：gh-proxy 英文报道、GitHub 官方 README 高活跃（30 merged PRs / 18 contributors 首周） |
| **一句话** | 把任何知识点变成可玩的浏览器游戏，同时是人的学习工具和 AI agent 的训练环境——HKUDS 在教育 agent 赛道连续出爆款后的又一力作 |

### 7. PromptPartner/agentsmith — 证据驱动 Coding Agent Harness ⚠️ 边缘保留
| 维度 | 数据 |
|---|---|
| **实时 Star** | **~226**（skillsllm 收录数据），增长平缓 |
| **许可** | MIT |
| **技术测评** | 核心主张「Proof Before Done」：要求 agent 提供执行证据而非声称完成；State Dec 2026 精简规则集 |
| **媒体 Coverage** | ⚠️ 有限：skillsllm 收录、biapy bookmarks 提及，无主流媒体报道 |
| **一句话** | 解决 agent「说做了但没做」的信任问题，方向有真实价值；但当前社区规模和媒体声量明显弱于前 6 位，后续如增长停滞可考虑移出 |
| **保留理由** | Star > 100 且有一定收录 coverage，符合筛选规则；方向（agent 可验证性）在本周主题下具有差异化价值 |

---

## 二、本周淘汰项目（1 个）

| 项目 | 淘汰原因 |
|---|---|
| OutSourcing-business/OutSourcing | 声称「ultra token-efficient full-stack agent harness」，但多轮搜索均无法确认实时 Star ≥ 100，且无直接媒体 coverage 或技术测评。暂不符合筛选标准，待后续观察。 |

---

## 三、本周主题观察

本周候选池呈现一个清晰信号：**Agent 基础设施正在分层成熟**。

- **执行层**：Strata（本地推理引擎）解决「agent 算力从哪来」
- **编排层**：orca（多 agent 并行）解决「多个 agent 怎么协作」
- **架构层**：icm-architect 解决「agent 的状态怎么组织」
- **交互层**：openui 解决「agent 的输出怎么呈现给人」
- **验证层**：agentsmith 解决「agent 的结论怎么信」
- **应用层**：Game-Anything 和 ARTEX 分别代表教育游戏化和安全测试两个落地方向

五层基础设施在一周内同时出现在 Trending 上，说明 agent 生态正从「单点工具」进入「堆栈建设」阶段。
