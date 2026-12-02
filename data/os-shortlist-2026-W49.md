# 开源情报短名单：2026-W49（周三深度筛选）

> **数据来源**: data/os-pool-2026-W49.md（周一情报池）
> **筛选时间**: 2026-12-02（周三）14:00 CST
> **筛选规则**: 实时验证 Star 数 / 技术测评 / 媒体 coverage；删除 Star < 100 且无 coverage 的项目
> **验证方式**: 多源交叉（GitHub Trending 归档、技术媒体、arXiv、趋势追踪站）

---

## 本周候选池 → 短名单结论

候选池共 5 个热点项目 + 5 条趋势信号。逐项目实时验证后：**5 个项目全部达标保留，0 淘汰**（均远超 Star ≥ 100 门槛且有实质 coverage）。

## 周三精选短名单

| # | 项目 | 实时 Star（验证） | 语言 | License | 一句话 | 深度验证摘要 |
|---|------|------------------|------|---------|--------|-------------|
| 1 | **CLI-Anything** (HKUDS) | ~68k（11/28 trending 归档 67,123，日增 ~330） | Python | Apache-2.0 | 让所有软件变成 Agent-Native 的 CLI 生成器 + CLI-Hub 社区市场 | ✅ 技术测评扎实：7 阶段流水线生成带测试的 CLI harness，40+ 预置（GIMP/Blender/LibreOffice）；✅ 媒体密集：MoKhames Repo of the Day (11/20)、Developers Digest、coddykit、arXiv 论文 (2606.03854)；⚠️ 增速极快（3 月创建至今 66k+），需观察社区 CLI 质量沉淀 |
| 2 | **minimind** (jingyaogong) | ~73k（11/28 归档 72,315，日增 ~600） | Python | Apache-2.0 | 2 小时单卡从 0 训练 64M 大模型的纯 PyTorch 教学级全管线 | ✅ 技术测评深：tokenizer/pretrain/SFT/LoRA/DPO/PPO/GRPO/agent RL/蒸馏全手写，minimind-3 (64M Dense + 198M MoE)；✅ coverage 广：explainx (11/17)、mrtechking (11/21)、ModelScope/掘金多篇；⭐ 教育价值极高，适合"LLM 原理第一课"选题 |
| 3 | **colibri** (JustVugg) | ~52k（11/3 实测 46,550 + 11 月日增 100~230；trendshift 61 天 +15,740） | C | Apache-2.0 | 纯 C 零依赖 MoE 推理引擎：VRAM/RAM/NVMe 分层流式加载，25GB 内存跑 744B 模型 | ✅ 技术硬：route→union→place→overlap→learn 五步路径，学习式热点 pin + 路由前视预取（71.6% 可预测），支持 GLM-5.2/5.3、DeepSeek V4 Flash、Kimi K3、Qwen3.6/3.8；✅ HN 900+ 分，coddykit/byteiota/dailyaiworld  hands-on 测评；⚠️ 冷缓存吞吐 0.05-0.1 tok/s，速度非其目标 |
| 4 | **cursor/plugins** (cursor 官方) | ~20.2k（12/1 trending #5，MoKhames Repo of the Day #6 确认） | TypeScript | MIT | Cursor 官方插件规范 + 90+ 官方插件的多插件市场仓 | ✅ 生态位独特：定义了 skill/rule/MCP/hook 打包标准，marketplace.json 清单机制；✅ coverage 稳定：Firecrawl (10/5)、hol.org (11/20)、Cursor 论坛；⭐ 选题角度：IDE 插件生态正成为新的"分发战场" |
| 5 | **Poki** (JosssphZhou) | ~2-3k（11/6 的 334 → 11/21 的 ~1,700 → 持续增长；2 周新项目） | Swift/TS | AGPL-3.0 | 开源 iPhone Agent：真机上读屏、点击、输入、滑动，跑真实 App | ✅ 新类目卡位：移动端 GUI Agent 的开源先锋（对比云端 computer-use）；自带模型 key（ChatGPT/Claude/API）、支付/删除有权限闸门、Dynamic Island 审批；✅ coverage 起量：explainx 专文 (11/21)、viralagent、skillsllm，社区 Windows 移植已出现；⚠️ 需 macOS/Windows + 真机 + 7 天签名续期，门槛偏高 |

## 淘汰记录

无。5 个候选全部满足保留条件（Star ≥ 100 且有 coverage）。

## 候选池信号处理

周一池中的趋势信号（ADE Index 榜首 Herdr 45.2k、Gemini 4 Neon 1M 上下文、hermes-agent 266.8k、Mika Android 端 5.7k 等）保持**观察池**状态，不进入本周短名单主体。其中两条建议周五报告时做背景引用：

- **Agentic coding 工具大爆发**（ADE Index 975 个工具）→ 可作为"为什么 CLI-Anything/cursor plugins 这类执行层基础设施值钱"的行业背景
- **移动端 Agent 起势**（Poki iPhone + Mika Android 双端出现）→ 可独立成一个"Phone-use Agent 开源元年"小专题

## 本周选题建议（供周五报告参考）

1. **主推**: minimind —— 星数最高、教育向、适合深度拆解"从零训练 LLM"的完整叙事
2. **技术硬核**: colibri —— 纯 C + 存储分层的设计哲学，工程审美极佳
3. **趋势观察**: CLI-Anything × cursor/plugins —— 执行层基础设施双雄，可合并成"Agent 需要的手和脚"专题
4. **新物种**: Poki —— 移动端 Agent 开源第一人，先发优势窗口正在关闭

---

*筛选：Kimi Claw | 2026-12-02 | W49 周三深度筛选 ✅*
