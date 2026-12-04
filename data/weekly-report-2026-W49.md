# AI 开源周报（2026 年第 W49 周）

> 生成时间：2026-12-04（周五 17:00）
> 覆盖周期：2026-11-28 ~ 2026-12-04
> 数据来源：周三开源短名单（5 项目）+ 周四论文短名单（8 篇）
> 本周结构：**A类 3 · B类 0 · C类 5 · D类 5**
> 本周主题：**执行层基础设施双雄** · **Weight-Space Programming 爆发** · **移动端 Agent 元年** · **AI 教育民主化**

---

## 本周概览

| # | 项目 | 分类 | 一句话 | 本周最大变化 |
|---|------|------|--------|-------------|
| 1 | minimind (jingyaogong) | 教育/模型 | 2 小时单卡从 0 训练 64M 大模型的纯 PyTorch 全管线 | ~73K ⭐，日增 ~600，GitHub 中文教育类项目天花板 |
| 2 | CLI-Anything (HKUDS) | 基础设施 | 让所有软件变成 Agent-Native 的 CLI 生成器 + CLI-Hub 市场 | ~68K ⭐，日增 ~330，HKUDS 又一个爆款 |
| 3 | colibri (JustVugg) | 推理引擎 | 纯 C 零依赖 MoE 推理引擎：25GB 内存跑 744B 模型 | ~52K ⭐，三个月 +32K，HN 900+ 分经典案例 |
| 4 | cursor/plugins (Cursor 官方) | 生态 | 90+ 官方插件的多插件市场仓 + 插件规范定义 | ~20.2K ⭐，Trending #5，IDE 插件生态的"分发战场" |
| 5 | Poki (JosssphZhou) | 移动端 Agent | 开源 iPhone GUI Agent：真机读屏、点击、输入、滑动 | ~2.5K ⭐，2 周从零到社区移植出现，AGPL-3.0 |

**本周趋势一句话**：Agent 的故事正在从"造大脑"转向"造手脚"——CLI-Anything 让一切软件可被 Agent 调用，cursor/plugins 定义了 Agent 的能力扩展标准，colibri 让 744B 模型在消费级硬件上跑起来，三者共同覆盖了 Agent 执行层的三个关键瓶颈（工具接口、能力封装、推理成本）；与此同时，Poki 把 Agent 的触角延伸到移动端真机，minimind 则把 LLM 训练从"读论文"变成"动手做"——**执行层基础设施 + 教育民主化 + 移动端拓荒，三条线在同一周交汇**。

---

## 论文-开源映射表（A-D 分类）

> 本周结构：**A类 3 · B类 0 · C类 5 · D类 5**

### A类：论文 + 官方代码（3 篇）— 可立即复现

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动方式 |
|------|------|---------|-------------|---------|
| Bench the Weights 🏆 | 24 | ✅ 论文页有 SOURCE CODE 链接 | **colibri** | 权重空间调试 ↔ 权重流式推理——同一枚硬币的两面：一个改权重，一个搬权重，都在突破"权重是黑盒"的默认假设 |
| PocketRL 🏆 | 23 | ✅ "We open-source our PocketRL code base" | **minimind** | $4.71 训 7B 模型 ↔ ¥3 训 64M 模型——"低成本训练"在不同 scale 上的呼应，共同指向"训练民主化" |
| WEBench | 20 | ✅ 数据链接公开 | **Bench the Weights** | 两篇同属 weight-space programming 但侧重不同——一个调 bug 一个做任务，互补勾勒新范式边界 |

### B类：论文 + 社区复现（0 篇）

连续第六周空缺（W44–W49 均为 0）。"全放/不放"两极分化持续固化，中间态仍然缺席。

### C类：论文先行（5 篇）— 代码未随论文发布

| 论文 | 分数 | 对应方向 | 跟进建议 |
|------|------|---------|---------|
| MultiVerse 🏆 | 23 | 可信工具使用基准 | 35 服务 × 809 工具 + 跨 harness 统一评测，与 CLI-Anything/cursor plugins 的"工具面标准化"形成学术-工程呼应。关注沙箱环境代码释放 |
| Reinforcement Building | 22 | Agent Harness 自动构建 | 核心范式：不更新权重，用执行反馈自动优化 harness 结构，SEC-bench 修复成功率提升 58%-750%。直接关联 cursor/plugins 的 harness 标准化 |
| SkillACE | 21 | Agent 技能进化 | 以错误分类法组织 Skill 修订，避免互相干扰，跨模型迁移。与 cursor/plugins 的技能打包标准在方法论上同构 |
| ProCAP | 21 | Agentic RL 过程一致性 | 推理-行动链自洽性奖励，不看结果看过程。RLVR 低成本化（PocketRL）+ 过程奖励（ProCAP）= agentic RL 民主化拼图 |
| DSArena | 21 | 数据科学 Agent 基准 | 覆盖数据清洗到建模全链路，弥补现有基准偏代码/网页的空白。对 Dify/Sim 类平台有直接参考价值 |

### D类：项目先行（5 个）— 暂无对应论文

| 项目 | 类别 | Stars | 一句话 |
|------|------|-------|--------|
| minimind | 教育/训练 | ~73K | 从零训练 LLM 的全管线教学项目 |
| CLI-Anything | 执行基础设施 | ~68K | 让所有软件 Agent-Native 的 CLI 生成器 |
| colibri | 推理引擎 | ~52K | 纯 C MoE 推理，分层流式加载 |
| cursor/plugins | IDE 生态 | ~20.2K | Cursor 官方插件市场 + 规范 |
| Poki | 移动端 Agent | ~2.5K | 开源 iPhone GUI Agent |

**本周最强联动**：**Bench the Weights + WEBench（学术：权重空间编程）× colibri（工程：权重流式推理）**——学术界在教 Agent 直接读写神经网络权重（3/22 篇入选论文涉及），工程界在把 744B 权重当作可流式数据搬运（colibri 的分层缓存）。两个方向看似相反——一个深入权重内部，一个把权重当外部数据——但共享同一个信念：**权重不是黑盒，是可编程对象**。这个范式一旦成立，"模型编辑"将不再意味着微调，而是直接操作。

---

## 🔥 重磅推荐

### minimind — 73K 星的 LLM 教育民主化：从零训练一个 64M 大模型只要 2 小时 + ¥3

**仓库**: [jingyaogong/minimind](https://github.com/jingyaogong/minimind) · **License**: Apache-2.0 · **语言**: Python
**本周Stars**: ~73K ⭐（日增 ~600）| **创建**: 2024-07-27

**" LLM 原理第一课"的终极答案。** 这不是一个模型，是一门课程——用纯 PyTorch 从零手写 tokenizer、预训练、SFT、LoRA、DPO、PPO/GRPO、Agentic RL、模型蒸馏的完整训练管线。全部核心算法不依赖任何高层抽象，每一行代码都能看懂。

**当前版本 minimind-3**（2026-04-01 发布）：
- **Dense 版**: 64M 参数（8 层，hidden size 768，RMSNorm，SwiGLU，RoPE + YaRN），词表 6,400
- **MoE 版**: 4 experts，总参数 198M，激活 64M
- **训练成本**: 单张 RTX 3090 约 2 小时，云 GPU 成本约 ¥3
- **推理兼容**: Ollama 直接 `ollama run jingyaogong/minimind-3`，vLLM 可 serve，提供 OpenAI 兼容 API server

**管线覆盖**：

```
tokenizer 训练 → 预训练 (pretrain_t2t_mini.jsonl 1.2GB)
→ SFT 全量微调 (sft_t2t_mini.jsonl 1.7GB / 完整版 14GB)
→ DPO 偏好优化 (dpo.jsonl 54MB)
→ PPO/GRPO 强化学习 (rlaif.jsonl 24MB)
→ LoRA / Agentic RL / 模型蒸馏
```

**扩展生态**：MiniMind-V（视觉版）、MiniMind-O（全模态 Omni 版）、MiniMind-dLM（扩散语言模型）、MiniMind-Linear（线性注意力版）——一个 64M 底座上长出了整个技术树。

**学术认可**：项目已被多篇论文引用——ICML 2025（预训练泛化能力）、TMC 2025（联邦学习）、IACR ePrint 2026（密码学专家）；清华大学出版社《从零开始写大模型》教材以 MiniMind 为参考实现。已有医疗（ECG-Expert-QA）、法律（LegalEval-Q）领域的衍生基准。

**为什么重要**：73K 星使 minimind 成为 GitHub 中文教育类项目的天花板。它的价值不在于模型本身（64M 确实很小），而在于**"把 LLM 训练从读论文变成跑代码"**——你在 2 小时内亲眼看到 loss 下降、模型从胡言乱语到能对齐指令。这种体验是任何论文和教程给不了的。本周论文 PocketRL（$4.71 训 7B）从学术侧证明"训练成本可以被压低一个数量级"，minimind 从工程侧证明"训练门槛可以被压到一张消费级显卡"——两者共享同一个信念：**理解大模型的最好方式是亲手训一个**。

**风险**：64M 模型的实际能力有限，不要期望它替代任何生产级模型；完整训练数据（14GB SFT）下载需要耐心和存储空间；PyTorch 版本依赖未完全锁定（requirements.txt 中 torch 版本被注释掉），环境配置可能踩坑。

---

## 工具框架类

### CLI-Anything — HKUDS 的 68K 星爆款：让所有软件 Agent-Native

**仓库**: [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · **License**: Apache-2.0 · **语言**: Python
**本周Stars**: ~68K ⭐（日增 ~330）| **创建**: 2026-03 | **官网**: [clianything.cc](https://clianything.cc)

**核心命题**：世界上 99% 的软件没有 API，只有 GUI。AI Agent 想帮你操作 GIMP、Blender、LibreOffice——但 agent 不会点鼠标。CLI-Anything 的答案：**给任何软件自动生成一个 CLI**。

**7 阶段流水线**：

1. 静态分析：解析软件二进制/源码结构
2. 动态插桩：运行时观察用户操作路径
3. LLM 意图映射：把 GUI 操作翻译成结构化命令
4. CLI 骨架生成
5. 测试与验证
6. 文档自动生成
7. 发布到 CLI-Hub

**使用方式**（Claude Code 插件）：
```
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
/cli-anything ./gimp    # 指向任何软件，自动生成完整 CLI
```

也支持独立安装：`pip install cli-anything-hub`，然后 `cli-hub list / search / install / launch`。

**CLI-Hub**：预置 40+ 常用软件的 CLI harness（GIMP、Blender、LibreOffice、Shotcut 等），社区可提交自己的 CLI。最近（2026-04）SKILL.md 文件统一到 `skills/` 目录，支持 `npx skills add HKUDS/CLI-Anything --skill <skill-name> -g -y` 一键安装。

**演示场景**：CAD 构建、3D 场景、图表生成、游戏玩法、字幕处理——覆盖创意生产力全家桶。

**为什么重要**：68K 星、4 个月从 0 到 66K+ 的增速、HKUDS（港大数据科学实验室）的学术背书——这个项目切中了 Agent 生态最大的瓶颈：**Agent 不缺大脑，缺的是能调用的工具面**。MCP 解决了"怎么调工具"，CLI-Anything 解决了"怎么造工具接口"。两者叠加，意味着任何软件——哪怕是一个 1995 年的桌面应用——都可以在几分钟内变成 Agent 可调用的服务。本周论文 MultiVerse（23 分🏆）从学术侧证明 harness 差异会显著影响 agent 表现，Reinforcement Building（22 分）证明 harness 结构可以被自动优化——CLI-Anything 恰好在工程侧提供了 harness 生成的工业化方案。学术在问"什么样的 harness 最好"，工程在答"任何软件都可以有 harness"。

**风险**：社区 CLI 质量参差不齐（生成 ≠ 好用）；部分 CLI 依赖 LLM 意图理解，复杂软件的操作路径可能不准；HKUDS 近期项目极多（LightRAG、nanobot、OpenHarness），维护带宽需观察。

### cursor/plugins — Cursor 官方的插件生态野心：90+ 插件定义 IDE Agent 标准

**仓库**: [cursor/plugins](https://github.com/cursor/plugins) · **License**: MIT · **语言**: TypeScript
**本周Stars**: ~20.2K ⭐ | **Trending**: #5（12/1）

**这不是一个插件，是一个操作系统。** cursor/plugins 是 Cursor IDE 的官方插件仓库，包含 90+ 官方维护的插件，定义了 skill/rule/MCP/hook 的打包标准和 marketplace.json 清单机制。

**插件类型四层**：
- **Skill**：过程性知识（怎么做某件事），遵循 Agent Skills 开放标准
- **Rule**：项目级规则约束
- **MCP Server**：外部工具连接
- **Hook**：生命周期钩子（pre/post 命令执行）

**生态信号**：
- 2026-01 起 Cursor 支持 `/add-plugin` 命令安装第三方插件市场
- 2026-03 Cursor 2.6 发布 Team Marketplaces，支持组织级插件市场管理
- 兼容 Claude Code 插件格式（同一 marketplace 机制）
- Agent Plugins 1.0 开放标准（2026-08）六客户端支持：ChatGPT、Codex、Cursor、GitHub Copilot、Kiro、VS Code

**为什么重要**：20K 星对官方仓库而言不算惊人，但信号意义远大于数字——**Cursor 正在把自己从"AI 编辑器"重新定位为"Agent 平台"**。当 OpenAI 的 Codex 有 90+ 插件、Claude Code 有 MCP 生态、GitHub Copilot 有 30+ 验证扩展时，Cursor 的 90+ 官方插件是在说："我们不只做编辑器，我们做一个 Agent 能力的分发网络。"本周论文 SkillACE（21 分）证明 Skill 可以通过错误分类法自动进化，Reinforcement Building（22 分）证明 harness 可以自动构建——cursor/plugins 提供的正是这些学术构想的工程载体：**一个标准化的 Skill/Hook 打包和分发协议**。

**风险**：Cursor 被 SpaceX 收购（8/14，$60B）后的战略方向可能调整；插件质量依赖官方维护节奏；与 Claude Code 插件格式的"兼容"更多是表面映射，深层语义可能有差异。

---

## 模型与算法类

### colibri — 52K 星的纯 C 推理引擎：25GB 内存跑 744B 模型，存储即内存

**仓库**: [JustVugg/colibri](https://github.com/JustVugg/colibri) · **License**: Apache-2.0 · **语言**: C（零依赖，无 BLAS，无 Python runtime）
**本周Stars**: ~52K ⭐（trendshift 61 天 +15,740）| **发布**: 2026-07-10 | **HN**: 900+ 分

**一个 C 文件一个模型家族。** 这是 colibri 最极端的设计决策——每个支持的模型对应一个独立的 C 文件，共享头文件，无外部依赖。Python 只做 setup、launcher、converter 和 API gateway，运行时纯 C。

**核心创新：把存储当内存用。**

传统推理：把模型全部加载到 VRAM/RAM → 需要 H100 集群或 600GB+ 内存。
colibri：VRAM 放热专家，RAM 放温专家，NVMe SSD 流式加载冷专家 → 25GB RAM 跑 744B GLM-5.2。

**分层架构五步走**：

```
Route（路由决策）→ Union（专家并集）→ Place（放置策略）
→ Overlap（计算/加载重叠）→ Learn（学习式热点 pin）
```

关键技术细节：
- **JIT for weights**：像编译器 JIT 编译热路径一样，colibri 根据路由热度决定哪些专家驻留 VRAM/RAM/磁盘
- **Per-layer LRU cache**：每层独立缓存，冷热分层
- **Router-lookahead 预取**：GLM-5.2 路由 71.6% 可预测下一层，提前加载
- **单次 pread**：一个专家的三矩阵一次读取，减少 I/O 往返
- **多 SSD 加速**：两块 NVMe 独立控制器并行读，实测 +37.5% decode 速度
- **使用学习**：`.coli_usage` 文件每轮对话更新，越用越快

**已支持 9 个模型家族**：

| 模型 | 参数量 | 特性 |
|------|--------|------|
| GLM-5.2 / 5.3 | 744B | 旗舰 MoE |
| GLM-5.3-Flash | 321B | 含视觉 |
| Kimi K3 | 2.8T | 最大支持 |
| DeepSeek V4 Flash | 284B | — |
| DeepSeek V4.1 Flash | 552B | 含视觉 |
| Qwen3.8-Flash-Next | 125B + 51B n-gram | — |
| Qwen3.6 | 35B-A3B | — |
| Inkling | 975B | — |
| OLMoE | 7B | 最小可用 |

**诚实的性能声明**：冷缓存吞吐 0.05-0.1 tok/s——**不是交互式可用的**。热缓存或更好硬件可达数 tok/s。项目明确声明"对速度不设 SLA，对语义给硬保证"——宁可慢，不改精度。默认策略绝不静默改变模型输出。

**为什么重要**：colibri 把"大模型推理"的硬件门槛从"数据中心"拉到了"高配台式机"。52K 星 + HN 900+ 分说明社区对这个方向的渴望远超预期。它的哲学——**"存储是内存层级的一部分"**——理论上可以将任何 MoE 模型的推理成本降低到接近硬件 I/O 极限。本周论文 Bench the Weights（24 分🏆）和 WEBench（20 分）从学术侧提出了 weight-space programming 的范式——直接操作神经网络权重完成任务——colibri 从工程侧证明了"权重可以流式搬运、分层缓存、按需加载"。两者共同指向一个未来：**权重的存储、传输和计算之间的边界正在消融**。

**风险**：0.05-0.1 tok/s 的冷启动速度对绝大多数场景不可用；仅支持 MoE 架构（Dense 模型无法受益）；需要 NVMe SSD + 25GB RAM 的最低配置；纯 C 代码的维护性和社区贡献门槛较高。

---

## Agent 新物种

### Poki — 2.5K 星的开源 iPhone Agent：免越狱、免硬件、真机操控

**仓库**: [JosssphZhou/poki](https://github.com/JosssphZhou/poki) · **License**: AGPL-3.0-only · **语言**: Swift/TypeScript/Rust
**本周Stars**: ~2.5K ⭐（2 周从 0 到社区移植出现）| **创建**: 2026-11-05 | **官网**: [poki.bot](https://poki.bot)

**让 AI Agent 像你一样用 iPhone。** Poki 是开源的 on-device iPhone GUI Agent——不是云端模拟器，是真机：读屏幕（accessibility tree + 截图 + OCR）、模拟点击/输入/滑动、跑真实 App。无需越狱，无需外接硬件。

**架构**：

- **iPhone 端**：Swift 原生应用，内嵌 WebDriverAgent (XCTest) 自动化会话，通过开发者模式 + 免费 Apple Account 签名安装
- **Mac/PC 端**：Rust bridge + Node.js MCP Server，暴露标准 MCP 工具给 Claude Code / Codex / 任何 MCP 客户端
- **模型**：自带 key——ChatGPT、Claude、OpenAI API、任何兼容端点
- **审批闸门**：支付、删除、发送、安全字段输入由固定规则表拦截，通过 Dynamic Island Live Activity 弹审批

**Demo 场景**：创建 Notes 条目（标题 + 购物清单三行）→ 打开 Notes 验证——最小闭环测试。

**社区反响**：2 周内出现了 Windows 移植版（scy7796/poki-for-windows），从 macOS-only 扩展到 Windows PC 操控 iPhone。GitHub Trending 多次上榜。

**为什么重要**：Poki 把"phone-use agent"从云端（Grok Bot、Claude Computer Use 跑模拟器）拉到了真机+本地。2.5K 星看着小，但考虑到项目仅 2 周大、需要 macOS + Xcode + 真机 + 7 天签名续期的门槛，这个增速非常健康。**移动端 Agent 的开源先锋卡位正在发生**——结合周一情报池中的 Mika（Android 端 5.7K ⭐），双端开源 Agent 在同一周出现，"Phone-use Agent 开源元年"的信号已经足够强。

**局限与风险**：仅竖屏中文界面经过充分验证；免费 Apple ID 签名 7 天过期需手动续期；需要 macOS 15+ + Xcode + USB 线缆 + iPhone 开发者模式——门槛不低；AGPL-3.0 对商业闭源集成不友好；屏幕内容发送到模型服务商有隐私风险。

---

## 数据观察

### 论文代码开放率：3/8（37.5%），回落至 W46 水平

| 周 | A类 | C类 | 开放率 |
|---|-----|-----|--------|
| W46 | 3 | 5 | 37.5% |
| W47 | 5 | 3 | 62.5% |
| W48 | 5 | 3 | 62.5% |
| W49 | 3 | 5 | 37.5% |

开放率从 W47-W48 的 62.5% 回落至 37.5%。C 类 5 篇中 3 篇涉 Agent harness/技能进化方向——这类工作通常包含更多工程 know-how，代码释放更谨慎。关注 MultiVerse 的沙箱环境和 Reinforcement Building 的 harness 构建工具链的后续释放。

### Weight-Space Programming：从 0 到 3 篇只用了两周

周四 22 篇候选中 3 篇直接涉及权重空间操作（Bench the Weights / WEBench / OpenWSP，另有 1 篇淘汰但同方向），说明这个方向已经从"奇思妙想"变为"可被基准测试的正经子领域"。两篇入选论文（24 分 + 20 分）都获得了较高评分，且都有开源代码——**权重空间操作是少有的"论文分数高 + 代码立即放"的新方向**。结合 colibri 的权重流式加载（工程侧），"权重的编程化"正在同时从学术和工程两侧推进。

### Agent 执行层基础设施：Star 数说明一切

| 项目 | Stars | 方向 |
|------|-------|------|
| CLI-Anything | ~68K | 工具接口生成 |
| cursor/plugins | ~20.2K | 能力扩展标准 |
| colibri | ~52K | 推理成本压缩 |
| Poki | ~2.5K | 移动端操控 |

四个项目覆盖了 Agent 执行层的四个维度（接口、标准、成本、平台），总星数 ~143K。**Agent 基础设施的星数总和已经超过了绝大多数 Agent 本体项目**——社区正在用 star 投票确认：下一个价值创造点不在"更聪明的 Agent"，而在"更好用的 Agent 手脚"。

### 移动端 Agent 双端开花

周一情报池记录了两个信号：Poki（iPhone，2.5K ⭐）+ Mika（Android，5.7K ⭐）。两个开源移动端 Agent 在同一周内出现，且都选择"真机 + 本地"路线而非"云端 + 模拟器"——与 Grok Bot 的 cloud computer-use 形成路线分歧。**真机路线的优势是隐私和延迟，劣势是扩展性和维护成本**。这个赛道值得持续跟踪。

---

## 推荐阅读

1. **[colibri 技术详解（oflight, 2026-09-14）](https://www.oflight.co.jp/en/columns/colibri-moe-local-inference-pure-c-2026)** — 纯 C 引擎的存储层级设计哲学，VRAM/RAM/NVMe 三层架构的完整拆解
2. **[minimind 训练指南（explainx, 2026-11-17）](https://explainx.ai/blog/minimind-train-64m-llm-from-scratch-github-guide-2026)** — 从 clone 到 chat UI 的完整实操指南，含每步耗时和成本估算
3. **[CLI-Anything 技术测评（developersdigest, 2026-05-24）](https://www.developersdigest.tech/blog/github-trending-cli-anything-2026-05-24)** — 7 阶段流水线和 CLI-Hub 生态的最完整第三方测评
4. **[Bench the Weights（arXiv 2611.37936）](https://arxiv.org/abs/2611.37936)** — 权重空间调试基准：42 个注入 bug 的预训练网络，最强 agent 恢复 80% 性能
5. **[PocketRL（arXiv 2611.37942）](https://arxiv.org/abs/2611.37942)** — $4.71 在 RTX 5090 上完成 RLVR 训练 7B 模型，梯度投影 + 16-bit 权重训练
6. **[Poki 安装实操（explainx, 2026-11-21）](https://explainx.ai/blog/poki-open-source-iphone-gui-agent-claude-code-install-2026)** — 从 USB 配对到 MCP 注册的全流程，含权限审批机制详解

---

*由 friday-report 任务生成 | intelligence-system*
*数据源：data/os-shortlist-2026-W49.md + data/paper-shortlist-2026-W49.md*
*分类统计：A3 · B0 · C5 · D5*
