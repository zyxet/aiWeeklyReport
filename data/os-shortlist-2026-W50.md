# 开源情报短名单：2026-W50（周三深度筛选）

> **数据来源**: data/os-pool-2026-W50.md（周一情报池）
> **筛选时间**: 2026-12-09（周三）14:00 CST
> **筛选规则**: 实时验证 Star 数 / 技术测评 / 媒体 coverage；删除 Star < 100 且无 coverage 的项目
> **验证方式**: 多源交叉（GitHub 趋势追踪站、技术媒体、官方 README、产品测评站）

---

## 本周候选池 → 短名单结论

候选池共 6 个热点项目 + 4 条趋势信号。逐项目实时验证后：**6 个项目全部达标保留，0 淘汰**（全部远超 Star ≥ 100 门槛，且均有实质媒体/社区 coverage）。

## 周三精选短名单

| # | 项目 | 实时 Star（验证） | 语言 | License | 一句话 | 深度验证摘要 |
|---|------|------------------|------|---------|--------|-------------|
| 1 | **stablyai/orca** | ~158k（12/5 验证 157.7k，周增 ~15k） | TypeScript | MIT | 30+ CLI coding agent 的统一桌面调度台，git worktree 并行隔离 + 多 agent 产出 diff 择优合并 | **Verified**。ADE 品类开创者，总星 GitHub 开发者工具增长史前列。Coverage: TheBenchMarque 作者档案（12/5，158k）、bicarait 生产架构拆解（10月）、Starpace 日榜 #1、ProductHunt 上榜。本周新增社区插件市场，生态从工具向平台进化。iOS/Android 伴侣 App 远程监工。 |
| 2 | **pingdotgg/t3code** | ~92k（agentlist 近期；11/23 验证 74.3k，单日曾 +1,200） | TypeScript | MIT | Coding agent 的开源 control plane，桌面起线程、手机批下一步 | **Verified**。T3 宇宙新作，支持 Claude Code/Codex/Cursor/OpenCode 等全部主流 agent。Coverage: openpick.ing、Trendshift、捉虫/庄懂技术周刊收录。模型无关纯调度层，靠 iOS/Android/Web 三端体验建立粘性，"手机批 agent"使用范式本身成为话题。 |
| 3 | **elementalsouls/Claude-BugHunter** | ~30.8k（12月上旬，周增 +10.7k，全球榜 #1297） | SKILL.md bundle | MIT | Claude 驱动的自动化漏洞挖掘 agent，24 类核心漏洞模式 | **Verified**。85 skills + 16 slash commands + 681 个已披露报告模式（608 个可审计引用）。Coverage: daily.dev 收录（11/26）、多个 awesome-skills 目录。安全方向本周增长最猛，企业身份+基础设施攻击矩阵 + Burp MCP 集成。 |
| 4 | **mattpocock/skills** | ~28.8万（10/12 验证 287,856，24,159 forks） | Markdown/TS | MIT | TypeScript 大神把自己的 .claude 目录开源，反 vibe coding 的 20+ 个精小技能 | **Verified**。SKILL.md 事实标准参考实现，skills.sh 市场 2,760 万+ 安装。Coverage: TRAE 官方社区专帖、CSDN 深度解读、mer.vin（9/4-6 重返 trending，单日 +2,200）、kunalganglani 长文（10/12）。v1.3.1（10/4）。"个人技能库公开化"成为 2026 技能目录周期的持久范式。 |
| 5 | **firecrawl/firecrawl** | ~153k（7月验证；多源 131k–177k 区间，持续增长） | TypeScript | MIT | 网页→LLM-ready 数据的 knowledge infrastructure，80k+ 企业使用 | **Verified**。YC 孵化，2025/8 Series A $14.5M。官方 README 已改为 "knowledge infrastructure... Alexandria 图书馆"，定位转变属实。Coverage: brightdata/doolpa(85/100)/espressio/toptierproxy 多篇测评，7月 trending #1，1.25M+ 开发者。v4.3 Agent 端点异步批处理。反爬对抗是已知短板。 |
| 6 | **VoltAgent/awesome-design-md** | ~13.7万（VoltAgent org 页 137k；github.hot 12月 107.4k） | Markdown | MIT | 73 个品牌设计系统的 DESIGN.md，agent 生成风格一致 UI | **Verified**。Google Stitch 引入的 DESIGN.md 格式社区旗舰库。Coverage: remio.ai（9/2，trending #11）、daily.dev（4/5）、tenten/university 完整解析、zread、Context7 收录。补 agent 工具链"品味层"空白，"design as code"里程碑。 |

---

## 深度拆解（Top 3）

### 1. stablyai/orca —— ADE 品类的「最终形态」猜想

orc 验证了 2026 下半年最重要的开发者工具命题：**当 CLI coding agent 数量过剩，稀缺的是调度层**。

- **架构**：每个 agent 独占 git worktree 物理隔离 → fan-out 一条 prompt 到多 agent → diff 对比择优合并。失败 agent 的 worktree 直接丢弃，状态零污染。
- **数据**：总星 ~158k，周增 ~15k，Starpace/GitHub trending 双榜常驻。
- **生态拐点**：本周社区插件市场上线（orca-community-plugins），从工具向平台进化——这是 star 增长能持续的核心论据。
- **风险**：多 agent 并行带来的 token 成本翻倍；合并冲突仍需人工兜底。

### 2. pingdotgg/t3code —— 「control plane」层的标准之争

- **定位**：不造 agent、不做模型，只做调度 + 跨端体验。支持的 agent 列表（Claude Code/Codex/Cursor/OpenCode/Grok Build/Antigravity/Kiro/Pi/Muse Code/fx + 任意 ACP agent）本身就是行业格局快照。
- **增长质量**：11/23 单日 +1,200 星、周 +11.7k，增速全榜第二且无任何安全/合规争议加持，纯产品驱动。
- **范式意义**："桌面起线程 → 手机批下一步"把 agent 监工从坐姿解放出来；这个使用范式正在独立成为话题。
- **对照**：与 orca 形成 ADE 双雄——orca 赢在并行实验，t3code 赢在体验闭环。

### 3. elementalsouls/Claude-BugHunter —— 安全 agent 化的陡峭曲线

- **实质**：不是扫描器，是 Claude skill bundle——85 个技能覆盖侦察/利用/报告全流程，681 个已披露报告模式让产出可对照真实 CVE。
- **爆发动力**：agent 写代码能力越强，"agent 找漏洞"的杠杆就越大；这是能力溢出效应的典型样本。
- **争议**：作者仅建议授权目标，但 +10.7k/周 的增长说明灰色使用客观存在，合规边界是本项目最大风险点。

---

## 趋势信号交叉验证（保留入库）

| # | 信号 | 本周验证 |
|---|------|----------|
| 1 | 智能体集中再爆发（Claude Code 破百万安装、Codex 开源、OpenCode 周增 4k、国内通义灵码/字节 TRAE 跟进） | ✅ 持续，t3code 支持列表即证据 |
| 2 | ADE 成为新基建（orca/t3code/temporal-top 三国杀） | ✅ 本周最猛主线，双项目入短名单 |
| 3 | 智能体安全方向崛起 | ✅ Claude-BugHunter +10.7k/周 直接验证 |
| 4 | Agent 数据层战争（Firecrawl vs Bright Data vs Crawl4AI vs Playwright MCP） | ✅ Firecrawl README 定位转变 + $14.5M 融资佐证 |

---

## 下周观察

1. **orca 社区插件市场**首批第三方插件质量——决定平台化叙事成色
2. **Claude-BugHunter** 是否会出合规声明或被 GitHub 介入
3. **t3code** 周增能否维持 10k+ 进入 10 万俱乐部倒计时
4. **Firecrawl Alexandria** 具体形态（"一切图书馆"是产品还是营销）

---

> **入池**: `data/paper-pool-2026-W50.md`（周二论文池，已就绪）
> **本周周报**: `report-2026-W50.md`（周五生成）
> **上周短名单**: `data/os-shortlist-2026-W49.md`（CLI-Anything / DeepTutor / Speculate / Trace / OpenViking）
