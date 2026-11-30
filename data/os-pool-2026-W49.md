# 周一开源项目速览 · 2026 W49（11.24–11.30）

## 一、本周热点项目

**1. CLI-Anything（HKUDS，67.7k stars，Python）**
本周 GitHub Trending 榜首级别项目。"Making ALL Software Agent-Native"——通过 CLI-Hub 将任意软件包装为 agent 可调用的工具，11/29 单日 +561 stars。由香港大学数据科学实验室出品，代表了"agent-native 改造"从理念走向工程落地：不是给 agent 写新工具，而是让存量 CLI 工具即插即用。

**2. minimind（jingyaogong，72.6k stars，Python）**
"两小时从 0 训出你的 64M 大模型"——一个极致精简的 LLM 训练项目，11/29 单日 +395 stars。从数据预处理到预训练到推理全流程不到 3000 行代码，让你在一台消费级 GPU 上完整体验"造一个 GPT"。教育意义大于实用意义，但它把 LLM 训练的门槛拉到了前所未有的低度。

**3. colibri（53.9k stars，C）**
分层 MoE 推理引擎——热专家驻留 GPU（CUDA/Vulkan），温专家放 RAM，冷专家从 NVMe 流式加载。用 C 从零实现，目标是在你已有的硬件上跑前沿 MoE 模型。和上周 W48 关注的消费级推理优化一脉相承，但思路更激进：不再追求"装得下"，而是追求"调度得好"。

**4. cursor/plugins（20.2k stars，TypeScript）**
Cursor 插件规范与官方插件集正式开源。编辑器 agent 的插件生态从封闭走向开放，规格定义 + 参考实现同步放出。这是 Cursor 生态首次将插件接口标准化，对第三方扩展和竞品兼容都有深远影响。

**5. Poki（开源 iPhone Agent，11/21 发布）**
跑在真机 iPhone 上的开源 agent，能操作真实 App——点击、输入、滚动。用户自带 API key，敏感操作会暂停等待确认。通过 Claude Code 或 tethered PC 安装。与 Android 端的 Mika（5.7k stars）一起，标志着移动端 on-device agent 开始形成跨平台开源生态。

## 二、领域趋势观察

**1. "Agent-Native" 成为改造存量软件的新范式。** CLI-Anything 的爆发说明开发者不想为每个工具写 MCP server，而是想要一个通用适配层把已有的 CLI 工具直接变成 agent 武器库。这和 OmniRoute 在网关层做的事异曲同工——都在回答同一个问题：存量世界如何被 agent 低成本接管。

**2. MoE 推理优化进入"分层调度"时代。** colibri 的热/温/冷三级专家路由是一个重要信号——与其把整个模型塞进显存，不如让活跃专家常驻、冷专家按需流式加载。这条路线如果跑通，意味着 DeepSeek V4 / Qwen3.8 级别的大 MoE 在个人工作站上的可用性将质变。

**3. Agent 安全对抗全面升温。** 开源的 agentic 渗透框架 ARTEX 被证实用于真实攻击——从 GitHub 扫描凭据到窃取 Azure Key Vault 数据只需约 5 分钟。Chainalysis 披露被"offensive agentic techniques"入侵。安全社区反应同样迅速：一份报告盘点了 54 个开源 AI 安全工具。Agent 的攻防正在镜像当年 Web 安全的演化路径。

**4. 微型 LLM 训练的民主化拐点。** minimind 把"从零训一个 LLM"压缩到两小时 + 单张消费级 GPU。越来越多的人开始意识到：理解 LLM 最好的方式不是读论文，而是亲手训一个。这类项目正在培养下一代 ML 工程师。

## 三、值得关注的信号

- **ADE Index**：一个收录了 975 个 agentic coding 工具的可排序索引，目前榜首是 Herdr（45.2k stars）。工具数量的爆炸式增长意味着整合与筛选将成为下一个痛点。
- **Gemini 4 Neon**（11/18 发布）：1M token 上下文，AA Coding Agent Index 得分 58.6 登顶，比 Carbon 快 3 倍且便宜 60%。中端模型在 coding agent 场景上已经开始反杀旗舰。
- **hermes-agent 突破 266.8k stars**："The agent that grows with you"，持久化通用 agent 方向增长最猛的项目，可能很快超过 AutoGPT 成为 GitHub 上 star 最多的 agent 项目。
- **opencode 达 229.8k stars**：开源 coding agent 的头部选手，与 Claude Code 的功能差距在快速缩小。
- **Google A2UI 1.0**（11/11 官宣）：生成式 UI 协议首个稳定版，agent 与用户交互的协议层开始标准化。
- **Tencent Hy4**：腾讯开源权重旗舰，主打 agentic 能力，加入与 DeepSeek、Z.ai、阿里 Qwen 的开源权重竞争。

---
*收集时间：2026-11-30 10:00 CST · 来源：GitHub Trending、Kimi Search、jscpd Trending、社区评测文章*
