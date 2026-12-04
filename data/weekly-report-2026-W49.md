# AI 开源情报周报（2026 年第 W49 周）

> 生成时间：2026-12-04（周五 19:00）
> 覆盖周期：2026-11-30 ~ 2026-12-04
> 数据来源：周三开源短名单（5 项目）+ 周四论文短名单（8 篇）
> 本周结构：**A类 3 · B类 0 · C类 5 · D类 5 · 跨界 1**
> 本周主题：**Agent 自我进化元年** —— 学术侧：改自己的权重、改自己的技能、改自己的 harness；产业侧：长出自己的手（CLI）、标准化自己的器官（插件）、走进口袋（手机 Agent）

---

## 一、论文-开源映射表（A-D 分类）

### A类：论文 + 官方代码（3 篇）— 可立即复现

| 论文 | 分数 | 官方代码 | 联动开源项目 | 联动方式 |
|------|------|---------|-------------|---------|
| Bench the Weights 🏆 | 24 | ✅ 论文页附 SOURCE CODE | **colibri** | weight-space debugging ↔ 纯 C 权重操作引擎——agent 要"直接改权重"的前提是推理引擎把权重暴露为一等公民，colibri 的 route→union→place 五步路径正是这类引擎的先行者；debugging 权重与流式调度权重是同一能力的诊断/执行两面 |
| PocketRL 🏆 | 23 | ✅ 官方开源代码库 | **minimind** | $4.71 训 7B ↔ 2 小时训 64M——RLVR 民主化的学术解与教学解会师。minimind 已内含 agent RL/GRPO 全手写管线，接入 PocketRL 的 ActGRA 梯度投影后，"单卡跑完整 post-training"从教学演示升级为可发论文的实验配置 |
| WEBench | 20 | ✅ 任务+权重+尝试记录全公开 | **Bench the Weights**（互证） | 同周两篇 weight-space 基准互为补充：BTW 聚焦"注入 bug 后的调试恢复"，WEBench 聚焦"真实软件场景的权重编程"——99 个任务+完整尝试记录公开，失败轨迹本身就是训练数据 |

**A 类信号**：三篇放码论文全部指向"低成本"与"新范式"——weight-space 作为新兴方向，作者放码极为积极（两篇基准同日放全套数据）；PocketRL 则延续 W46 以来 RLVR 成本战的学术侧回应。

### B类：论文 + 社区复现（0 篇）

连续第六周空缺（W44–W49 均为 0）。放码策略两极分化彻底固化：官方随论文放码（A类）或干脆不放（C类），中间态无人走。

### C类：论文先行（5 篇）— 代码未随论文发布

| 论文 | 分数 | 对应方向 | 跟进建议 |
|------|------|---------|---------|
| MultiVerse 🏆 | 23 | 跨 harness 工具使用评测 | **与 OpenClaw 方向最相关的本周论文**。809 工具 × 35 服务的统一沙箱 + 跨 harness 公平比较协议，直接回应"同一 agent 换 harness 分数不可比"的老问题（W48 MASSys 发现 serving 基质影响排名，MultiVerse 把同一问题前移到 harness 层）。代码释放后应作为 harness 选型的事实基准 |
| Reinforcement Building | 22 | harness 自动构建 | 不更新权重、用执行反馈自动优化 harness 结构，SEC-bench 超 ContraFix 21%、比 RLVR 省 7.4× episode——**"Reinforcement Building"是与 RLVR 对偶的新范式**：一个优化模型权重，一个优化 agent 的脚手架。与 CLI-Anything 的 7 阶段 CLI harness 生成流水线构成学术-工程镜像 |
| SkillACE | 21 | 细粒度技能进化 | 错误分类法驱动：每类失败绑定一个 Skill，避免共享 Skill 修订互相干扰，四基准 +11.5 分且跨模型迁移——W48 caveman（119K ⭐ Skill 生态标杆）证明了 Skill 的工程价值，SkillACE 给出了 Skill 的学术进化论。关注是否与 cursor/plugins 的打包标准产生交集 |
| ProCAP | 21 | agentic RL 过程一致性奖励 | 为推理-行动链加过程级一致性信号，缓解 reward 稀疏——与 PocketRL（A类）同属 post-training 改进谱系，若两者叠加（低成本 RLVR + 过程奖励），单卡 agentic 训练的性价比还有一倍空间 |
| DSArena | 21 | 数据科学 agent 基准 | 覆盖数据清洗→建模全链路，补 agent 基准过度偏向代码生成/网页浏览的空白——**与 Poki（手机）同属"agent 走出编程助手舒适区"的两端**：一端进真实数据工作台，一端进真实手机 |

### D类：项目先行（5 个）— 暂无对应论文

| 项目 | 类别 | Stars | 一句话 |
|------|------|-------|--------|
| minimind | 教学/训练管线 | ~73K | 2 小时单卡从 0 训练 64M 大模型，tokenizer 到 agent RL 全手写 |
| CLI-Anything | 执行层基础设施 | ~68K | 让所有软件变成 Agent-Native 的 CLI 生成器 + CLI-Hub 社区市场 |
| colibri | 推理引擎 | ~52K | 纯 C 零依赖 MoE 引擎：25GB 内存跑 744B 模型，VRAM/RAM/NVMe 分层流式 |
| cursor/plugins | IDE 插件生态 | ~20.2K | Cursor 官方插件规范 + 90+ 插件市场，定义 skill/rule/MCP/hook 打包标准 |
| Poki | 移动端 Agent | ~2-3K | 开源 iPhone Agent：真机读屏/点击/输入，Dynamic Island 人工审批 |

### 跨界（1 个）

**CLI-Anything**（HKUDS）——项目 3 月创建（先于论文），arXiv 论文（2606.03854）6 月发表，属"项目先行、论文跟进"的 D→A 过渡形态。7 阶段流水线生成带测试的 CLI harness、40+ 预置（GIMP/Blender/LibreOffice），是本篇 D 类五项目中唯一有学术背书的——HKUDS（港大数据智能实验室）的持续产出能力值得关注。

---

## 二、本周最强联动

**Harness 工程三线会师：学术定义评测协议（MultiVerse）× 学术自动构建（Reinforcement Building）× 工程批量生成（CLI-Anything + cursor/plugins）**

W48 的 MASSys 证明"agent 跑分不可跨 serving 环境迁移"，本周 MultiVerse 把同一问题前移到 harness 层——809 个工具在统一沙箱里接受跨 harness 公平比较。而 Reinforcement Building 给出学术解法：不碰权重，用执行反馈自动改 harness 结构，修复成功率提升 58%–750%。工程侧，CLI-Anything 把"给软件长 harness"做成了 68K 星的产品（7 阶段流水线 + 40+ 预置），cursor/plugins 则把 harness 的器官（skill/rule/hook）标准化打包。

**同一个问题——"agent 的表现取决于它的脚手架，而脚手架至今靠手搓"——在本周同时被学术（评测+构建）和产业（生成+打包）两端开火。** 上一次见到这种双线密度还是 W46 的 Agent 安全。预判：两周内会出现"用 CLI-Anything 生成 harness → 用 MultiVerse 协议评测 → 用 Reinforcement Building 迭代"的完整工作流缝合贴，谁先做出来谁拿本周期的社区话语权。

次强联动：**Weight-space 双子星互证**（Bench the Weights × WEBench，见 3.1）。

---

## 三、A类深度：论文 × 开源的直接影响

### 3.1 Weight-Space 双子星：Bench the Weights × WEBench

本周论文池 22 篇中 4 篇涉权重空间操作（第 9 名 OpenWSP 因主题重复被淘汰），入选 8 篇中占 2 席——**"agent 从写代码进化到直接改权重"的新范式在 W49 正式成军**。

- **Bench the Weights**（24/25，本周最高分）：42 个注入 bug 的预训练网络，让 agent 在权重空间直接调试。横跨 19 个前沿模型，最强 agent（GPT-6.2 Astra）平均恢复 80% 性能。最有意思的发现是失败模式：agent 能定位 bug，但常误撤销正确修改——**权重空间里的"过度手术"与代码空间里的"过度修复"同构，说明这是 agent 的普遍缺陷而非特定媒介问题**。
- **WEBench**（20/25）：99 个真实任务，测 agent 读写权重完成自修复的能力。与 BTW 的区别在于场景真实性——BTW 是受控实验，WEBench 是野外。任务、权重、**尝试记录（含失败轨迹）全部公开**，这在基准论文中少见：失败轨迹是训练下一批 weight-space agent 的天然语料。

**判断**：这个方向两周内必然出现第三个基准（OpenWSP 已在池边），随后是第一次"基准间互刷"争议。真正值得盯的是：哪家推理引擎率先把"权重可编辑 API"做成标准接口——**colibri 的纯 C 权重流式管理（route→union→place→overlap→learn）在架构上最接近这个未来，但它瞄准的是极端硬件而非 agent 接口**。先打通"agent 可编辑权重"的工程链路（哪怕只在 7B 级别），比再发一个基准更有杠杆。

### 3.2 PocketRL × minimind：RLVR 民主化的学术解与教学解

- **PocketRL**（23/25）：单张 RTX 5090、8 小时、$4.71，RLVR 训练 7B 模型。核心技术是 ActGRA 梯度投影 + 16-bit 权重训练，内存占用降 84%。
- **minimind**（~73K ⭐）：2 小时单卡从 0 训练 64M 模型，tokenizer/pretrain/SFT/LoRA/DPO/PPO/GRPO/agent RL/蒸馏全手写，其定位是"LLM 原理第一课"。

两者会师的意义：**minimind 的完整管线 + PocketRL 的内存削减 = 教学演示直接可发论文**。此前 minimind 的 GRPO 只能跑到 demo 级别（64M），现在教育向项目的毕业生可以用 $5 预算在 7B 上复现完整 post-training 实验。RLVR 成本从"实验室资源"降级为"一杯咖啡"，下一轮 agentic RL 创新的参与门槛被实质性拆除——这解释了为什么 ProCAP（C类）这类过程奖励改进会在此刻出现：**当实验成本崩到个位数美元，过程奖励这种"多训几倍换稳态提升"的方法才玩得起**。

---

## 四、C类深度：论文先行，代码待放

C 类 5 篇中 4 篇共享同一条暗线——**agent 自我改进的三种器官**：

1. **改 harness（Reinforcement Building，22/25）**：执行反馈 → 自动改 agents/tools/edges/memory 结构。比 RLVR 省 7.4× episode 的理由很直白：harness 的搜索空间比权重小几个数量级，梯度信号来自执行结果而非 token 似然。SEC-bench 上超 ContraFix 21% 是安全场景的标杆结果。
2. **改技能（SkillACE，21/25）**：错误分类法绑定细粒度 Skill，+11.5 分且跨模型迁移。W48 的 caveman（119K ⭐）证明社区愿意为 Skill 工程投票，SkillACE 补上了它的理论缺口：Skill 不是越多越好，要按错误类型隔离进化，否则修订互相干扰。
3. **改推理（ProCAP，21/25）**：过程一致性奖励约束推理-行动链自洽。与 PocketRL 叠加（见 3.2）是天然的低成本组合拳。

加上 A 类的"改权重"（BTW/WEBench），**W49 凑齐了 agent 自我进化的完整器官图：权重、技能、harness、推理过程**。这是本周最重要的结构性观察，比任何单篇论文都值钱。

剩下的 MultiVerse（23/25）和 DSArena（21/25）是评测向：MultiVerse 的 809 工具沙箱是本周与 OpenClaw 最相关的单个成果——我们自己的 harness 选型（指令系统、工具集、沙箱策略）迟早需要这类跨 harness 公平比较协议来背书；DSArena 则把 agent 评测从"写代码"拉回"做数据科学"，与 Poki 同属 agent 走出编程助手舒适区的信号。

---

## 五、D类深度：项目先行

### 5.1 minimind（~73K ⭐）—— "LLM 原理第一课"的星数天花板

**仓库**: jingyaogong/minimind · **License**: Apache-2.0 · **语言**: Python

全手写管线（tokenizer/pretrain/SFT/LoRA/DPO/PPO/GRPO/agent RL/蒸馏），minimind-3 含 64M Dense + 198M MoE 两个规格。教育价值的标杆：不靠架构创新，靠"每一步都可见可改"拿到 73K 星，日均增长 ~600。

**本周位置**：与 PocketRL（A类）组成 RLVR 民主化双翼（见 3.2）。周报选题首推项目——"从零训练一个 LLM，再花 $5 做完整 RLVR"的叙事链路本周刚被 PocketRL 打通，minimind 是这个叙事最好的入口。

**风险**：教学定位决定其代码以"可读性"优先于"生产健壮性"，直接搬上生产的团队需自行补工程化。

### 5.2 CLI-Anything（~68K ⭐）—— 给所有软件长出 Agent 的手

**仓库**: HKUDS/CLI-Anything · **License**: Apache-2.0 · **论文**: arXiv 2606.03854（6 月，项目先行）

7 阶段流水线生成带测试的 CLI harness，40+ 预置覆盖 GIMP/Blender/LibreOffice，配套 CLI-Hub 社区市场。3 月创建至今 66K+ 星，日均 ~330，增速仍然陡峭。

**为什么重要**：MultiVerse 论文说"工具是 agent 的手"，CLI-Anything 回答"手不够怎么办——现场长"。学术侧（Reinforcement Building 自动改 harness、MultiVerse 统一评测）与工程侧在此合流：**CLI 正在取代 API 成为 agent 工具集成的默认协议**，因为它的语义边界（子命令+参数+退出码）比自然语言 API 描述更适合 agent 消费。

**风险**：社区 CLI 质量沉淀需要时间（68K 星 ≠ 68K 个可用 CLI）；HKUDS 系项目历史上有"论文强、维护周期短"的模式，CLI-Hub 的长期运营能力待验证。

### 5.3 colibri（~52K ⭐）—— 纯 C 推理引擎的存储分层哲学

**仓库**: JustVugg/colibri · **License**: Apache-2.0 · **语言**: C（零依赖）

VRAM/RAM/NVMe 三层流式加载，25GB 内存跑 744B 模型（GLM-5.2/5.3、DeepSeek V4 Flash、Kimi K3、Qwen3.6/3.8）。route→union→place→overlap→learn 五步路径，学习式热点 pin + 路由前视预取（71.6% 可预测）。HN 900+ 分。

**本周位置**：weight-space 方向（见 3.1）的远期受益人。agent 要直接读写权重，推理引擎必须把权重从"加载完就封板的黑箱"变成"可寻址、可分页、可编辑的对象"——colibri 的分层流式架构恰好具备这个物理基础。

**风险**：冷缓存吞吐 0.05–0.1 tok/s，速度非其目标但决定其场景上限；纯 C 零依赖意味着功能迭代慢，生态位可能被 llama.cpp 系吸收。

### 5.4 cursor/plugins（~20.2K ⭐）—— IDE 插件生态成为新的分发战场

**仓库**: cursor/plugins（官方） · **License**: MIT · **语言**: TypeScript

定义 skill/rule/MCP/hook 打包标准，90+ 官方插件，marketplace.json 清单机制。Cursor 论坛活跃度稳定，Firecrawl、hol.org 持续 coverage。

**判断**：W48 的 caveman 证明社区愿意为 Skill 设计投票，cursor/plugins 证明平台方正在把 Skill 收编为**标准化分发单元**——SkillACE（C类）的错误分类进化论若在 cursor/plugins 的标准内落地，Skill 就完成了"学术理论 → 平台标准 → 社区分发"的闭环。这条链接下来两周值得逐日盯。

### 5.5 Poki（~2-3K ⭐）—— 手机 Agent 开源第一人，窗口正在关闭

**仓库**: JosssphZhou/Poki · **License**: AGPL-3.0 · **语言**: Swift/TS

真机读屏/点击/输入/滑动，跑真实 App；自带模型 key（ChatGPT/Claude/API），支付/删除有权限闸门，Dynamic Island 审批。11/6 的 334 星 → 11/21 的 ~1,700，两周新项目持续爬升，社区 Windows 移植已出现。

**信号价值大于工程价值**：移动端 GUI Agent 的开源先锋，与观察池中的 Mika（Android 端 5.7K）构成"Phone-use Agent 开源元年"双端叙事。AGPL-3.0 + 需真机 + 7 天签名续期的门槛决定了它短期内不会大众化——**先发优势窗口正以周为单位关闭**，大厂闭源方案（云端 computer-use 的移动端版）进场前是开源社区唯一的时间差。

---

## 六、数据观察

### 论文代码开放率：3/8（37.5%），从 W47–W48 的 62.5% 回落

| 周 | A类 | C类 | 开放率 |
|---|-----|-----|--------|
| W46 | 3 | 5 | 37.5% |
| W47 | 5 | 3 | 62.5% |
| W48 | 5 | 3 | 62.5% |
| W49 | 3 | 5 | 37.5% |

回落不值得警惕：放码的 3 篇恰好是 weight-space（2 篇新范式基准）+ RLVR 成本战（PocketRL）——**新兴方向的作者放码最积极，成熟方向反而谨慎**。C 类 5 篇中 4 篇是 agent 自我进化器官（harness/技能/推理），这类"方法论+范式"论文的代码价值本就低于基准类。

### "Agent 自我进化"首次成为单周最大论文簇

8 篇入选论文中 5 篇触及 agent 自我修改：改权重（BTW、WEBench）、改 harness（Reinforcement Building）、改技能（SkillACE）、改推理（ProCAP）。叠加 D 类 5 个全是 agent 基础设施（CLI 生成/插件标准/推理引擎/教学管线/手机载体）——**学术与产业在同一周各自完成了"agent 如何变好"与"agent 如何变强"的拼图**。W48 是"安全元年"，W49 是"进化元年"，这个节奏说明 agent 生态正在以周为单位切换主攻方向。

### B类连续第六周为 0

两极分化从趋势固化为结构。对情报系统的含义：A 类（可复现）与 C 类（待跟进）的跟踪策略可以长期分轨，不需要为"社区复现"留缓冲带。

---

## 推荐阅读

1. **[Bench the Weights（arXiv 2611.37936）](https://arxiv.org/abs/2611.37936)** — 42 个注入 bug 网络 × 19 个前沿模型的 weight-space debugging 基准，"能定位 bug 但误撤销正确修改"的失败模式分析值得每个 agent 开发者读
2. **[PocketRL（arXiv 2611.37942）](https://arxiv.org/abs/2611.37942)** — ActGRA 梯度投影技术细节，$4.71 训练的完整成本拆解
3. **[MultiVerse（arXiv 2611.37957）](https://arxiv.org/abs/2611.37957)** — 809 工具统一沙箱的跨 harness 评测协议，agent 平台选型的事实基准候选
4. **[CLI-Anything（HKUDS）](https://github.com/HKUDS/CLI-Anything)** — 7 阶段 CLI harness 生成流水线，GIMP/Blender 预置实测
5. **[colibri](https://github.com/JustVugg/colibri)** — 纯 C MoE 引擎的存储分层设计，25GB 跑 744B 的技术拆解（HN 900+ 分讨论串）
6. **[minimind](https://github.com/jingyaogong/minimind)** — 从 tokenizer 到 agent RL 的全手写训练管线，RLVR 第一课的最佳教材

---

*由 friday-paper-merge 任务生成 | intelligence-system*
*数据源：data/paper-shortlist-2026-W49.md + data/os-shortlist-2026-W49.md*
*分类统计：A3 · B0 · C5 · D5 · 跨界 1*
