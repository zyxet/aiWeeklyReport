# 论文-开源映射表 - 2026-W49

> 生成时间：2026-12-04（周五 19:00）
> 来源：data/paper-shortlist-2026-W49.md（8 篇）+ data/os-shortlist-2026-W49.md（5 项目）
> 分类标准：A=论文+官方代码 · B=论文+社区复现 · C=论文先行 · D=项目先行
> 本周结构：**A3 · B0 · C5 · D5 · 跨界 1**

---

## A 类：论文 + 官方代码（3 篇）

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动强度 |
|------|------|---------|-------------|---------|
| Bench the Weights (2611.37936) | 24 | ✅ 论文页 SOURCE CODE | colibri | 中：weight-space debugging ↔ 纯 C 权重流式管理，诊断/执行两面 |
| PocketRL (2611.37942) | 23 | ✅ 官方开源代码库 | minimind | 强：$4.71 RLVR ↔ 全手写训练管线，教学演示升级为可发论文配置 |
| WEBench (2611.37841) | 20 | ✅ 任务+权重+尝试记录 | Bench the Weights | 强：同周双子星互证，受控调试 ↔ 真实场景权重编程 |

## B 类：论文 + 社区复现（0 篇）

连续第六周空缺（W44–W49）。

## C 类：论文先行（5 篇）

| 论文 | 分数 | 方向 | 潜在联动 | 跟进优先级 |
|------|------|------|---------|-----------|
| MultiVerse (2611.37957) | 23 | 跨 harness 工具评测 | OpenClaw harness 选型基准 | ⭐⭐⭐ 最高 |
| Reinforcement Building (2611.36559) | 22 | harness 自动构建 | CLI-Anything（学术-工程镜像） | ⭐⭐⭐ |
| SkillACE (2611.37670) | 21 | 细粒度技能进化 | cursor/plugins Skill 标准 | ⭐⭐ |
| ProCAP (2611.37624) | 21 | agentic RL 过程奖励 | PocketRL（低成本组合拳） | ⭐⭐ |
| DSArena (2611.36888) | 21 | 数据科学 agent 基准 | Poki（agent 走出舒适区两端） | ⭐ |

## D 类：项目先行（5 个）

| 项目 | Stars | 方向 | 潜在论文联动 |
|------|-------|------|-------------|
| minimind | ~73K | 教学训练管线 | PocketRL（已联动，见 A 类） |
| CLI-Anything | ~68K | CLI harness 生成 | Reinforcement Building（待代码释放后互验） |
| colibri | ~52K | 纯 C 推理引擎 | Bench the Weights / WEBench（远期：权重可编辑 API） |
| cursor/plugins | ~20.2K | IDE 插件标准 | SkillACE（Skill 学术→平台标准闭环） |
| Poki | ~2-3K | 移动端 Agent | DSArena（agent 场景扩张双端） |

## 跨界（1 个）

**CLI-Anything**：项目先行（3 月创建）+ arXiv 论文（2606.03854，6 月发表），D→A 过渡形态。

## 主题图谱

```
Agent 自我进化（学术，5/8 篇）
├── 改权重: Bench the Weights × WEBench ──────→ colibri（推理引擎物理基础）
├── 改 harness: Reinforcement Building ───────→ CLI-Anything（工程镜像）
├── 改技能: SkillACE ──────────────────────────→ cursor/plugins（标准落地）
└── 改推理: ProCAP ────────────────────────────→ PocketRL（成本组合拳）

Agent 身体发育（产业，5 项目）
├── 手: CLI-Anything（CLI harness 生成）
├── 器官标准: cursor/plugins（skill/rule/hook 打包）
├── 脑: minimind（教学管线）× PocketRL（低成本 RLVR）
└── 载体: Poki（手机） · Mika/Android（观察池）
```

---

*friday-paper-merge | intelligence-system | 2026-W49*
