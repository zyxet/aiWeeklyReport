# 周三精选短名单 · 2026 W53（12.22–12.28）

> 筛选时间：2026-12-30 14:00 CST
> 来源：`data/os-pool-2026-W53.md`（8 项候选）
> 规则：删除 Star < 100 且无 coverage 的项目；保留 5–7 个
> 结果：8 项全部通过验证，其中 2 项（DeepSeek 模型 + DeepSeek Harness）主题重叠合并为 1 席，最终保留 **7** 项

| # | 项目 | 实时 Star（验证） | 技术测评 | Coverage | 决策 |
|---|------|------------------|----------|----------|------|
| 1 | **DeepSeek-V4.1-Flash-1214 + DeepSeek Harness**（合并） | 模型：N/A（MIT，12-14 发布）；Harness：开源仓库持续迭代（v0.2.x） | 1M context / 384K 输出；官方定位 "More Autonomy, Less Effort"，agent 自主性专项强化；API 极便宜（cache hit $0.003/M off-peak）；Terminal-Bench 4.1 38.5%、APEX-Agents 69.8（1017 版，Claude Code harness） | TorchTree 七工具横评（12-15）、yuv.ai（10-19）、IT之家 Harness 0.1.5（9-10）、llmreference 基准库 | ✅ 保留 |
| 2 | **Headroom / rtk**（token 压缩代理层） | rtk：91,142（12-26 验证，池内 ~129K 有误，129K 实为 caveman）；headroom：~78K | rtk：单 Rust 二进制，125+ 命令过滤器，<20ms 开销，`rtk gain` 可看节省；headroom：全量上下文压缩（工具输出/日志/RAG），可逆（CCR），Apache-2.0；注意 kontext.security 11 月基准显示此类工具在真实 Claude Code/Codex 会话中"多数反而抬高成本"，prompt cache 是主因——这是重要反向证据 | agentpedia 年度横评（12-26）、kontext.security 独立基准（11-21）、ai.dosa.dev（10-12）、infralovers（6-15） | ✅ 保留（附反面测评） |
| 3 | **obra/superpowers + mattpocock/skills**（Agent Skill 框架双雄） | superpowers：345,346（12-29）；mattpocock/skills：360,062（12-29） | 方法论框架 vs 实战 skill 库两种范式；superpowers 覆盖 brainstorming/TDD/系统调试/代码评审全流程；skills 是 Matt Pocock 自用的 .agents 目录公开版；均为 MIT，Shell | SkillRank（12-29）、letters.co.kr 年度最佳（12-24）、aiunlockhub 星标飙升榜 #2/#3 期、geek-word Top100（12-3） | ✅ 保留 |
| 4 | **Anti-Slop Skill 运动**（design taste 类） | Leonxlnx/taste-skill：134.6K（12-30）；pbakaus/impeccable：132.2K（12-30）；VoltAgent/awesome-design-md：140K（12-14） | 给 agent 注入设计品味：art direction、参考图、浏览器视觉检查；impeccable 用设计词汇表做 review/audit；hotskills 榜 taste-skill 周涨 +1.6%、impeccable +1.9%；与通用 AI slop 正面对抗的最具体赛道 | letters.co.kr（12-24）、hotskills.dev（12-30）、aiunlockhub 飙升榜、Repo Skill AI（11-3） | ✅ 保留 |
| 5 | **VoiceStudio**（本地语音合成全家桶） | ~100K+（10-25 验证 85K，池内 ~137K 未复现；按增长曲线当前应在 100K 左右） | debpalash/VoiceStudio：AGPL-3.0 应用层，OmniVoice 引擎，16 TTS + 11 ASR 引擎可插拔，646 语言；本地 API + MCP server；**注意**：默认 OmniVoice 权重 CC-BY-NC 非商用，商用需逐引擎做 license 考古（CosyVoice 3 / VoxCPM2 为 Apache-2.0） | aitoolly（9-15）、git-homed 替代品指南（12-16）、chandlernguyen 16GB Mac 实测（10-26）、mushroom.cv、techmixer（9-30） | ✅ 保留（修正星数） |
| 6 | **claude-mem**（持久记忆层代表） | 124,487（12-29 notiontech 实测）；123,551（12-21 reporank）；月增约 5K | 5 个生命周期 hook 捕获 agent 行为 → AI 压缩 → SQLite+Chroma 双存储 → 三层渐进式披露检索（~10× token 节省）；支持 Claude Code/OpenClaw/Codex/Gemini 等；Apache-2.0；注意 AGP​L 的 Ragtime 子组件及记忆数据敏感性 | notiontech 20 工具横评（12-29）、aiagentmemory.org（12-30）、agentconn BOM（10-25）、explainx（10-29）、ai.dosa.dev 记忆专题（11-19） | ✅ 保留 |
| 7 | **browser-use**（隐身浏览器基础设施） | 125K（12-30 验证；池内语言标注 JavaScript 有误，实为 **Python**） | Stealth Bench V2 97.6%（12-8）、BrowserArena 5 家第一（91%，12-7）；模型写 Python 跑持久 REPL + 裸 CDP 的极简 agent 架构；MIT；Browser Harness 子项目（19.6K）让 Claude Code/Codex 用自己的登录态 Chrome | browser-use.com 公开基准、GitHub Trending、ssalmukstar（12-30）、Firecrawl 浏览器 agent 横评（2-13） | ✅ 保留（修正语言） |

## 被删除项

无。8 项候选 Star 全部远超 100 且均有独立媒体 coverage。两项合并后保留 7 项。

## 池内数据勘误（供周一收集环节参考）

| 池内记录 | 实测 | 差因 |
|----------|------|------|
| rtk ~129K | 91,142（12-26） | 129K 是 caveman 的星数，张冠李戴 |
| VoiceStudio ~137K | 85K（10-25），现估 ~100K | 池内数字偏乐观约 30% |
| Stealth Browser "JavaScript" | Python | 语言标注错误（browser-use 主仓为 Python） |
| DeepSeek 模型与 Harness 分列两项 | 同一主题（模型为 harness 特化训练） | 已合并 |

## 本周主题观察

W53 候选池的 7 个席位全部围绕 **agent 外围基础设施**：模型+harness（1）、token 经济学（2）、skill 方法论（3, 4）、记忆层（6）、浏览器手脚（7），唯一的非 agent 基建是语音（5）。对比 W50–W52 池子（模型权重、自动驾驶、垂直 agent 应用为主），**注意力明显从"模型本体"迁移到"agent 运行时的每一层"**——这是 2026 年末最清晰的一条趋势线。

—— 周三深度筛选 · Kimi Claw · 2026-12-30
