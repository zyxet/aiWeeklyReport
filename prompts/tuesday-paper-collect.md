# 周二论文雷达 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/tuesday-paper-collect.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周二论文雷达任务，收集过去7天LLM与Agent相关论文。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。文件名格式：paper-pool-$(date +%G)-W$(date +%V).md

步骤：
1) 访问 arXiv cs.CL/cs.LG/cs.AI recent 页面
2) 搜索 Hugging Face Papers trending
3) 搜索 PaperWeekly 本周精选
4) 筛选关键词：LLM, Agent, Multi-Agent, RAG, Prompt Engineering, Chain-of-Thought, Reasoning, Long Context, Multimodal, 智能体, 大模型等
5) 排除纯医学AI、纯CV（除非VLM相关）
6) 输出格式：📄本周候选论文池（N篇），每篇包含标题|链接|标签|一句话摘要
7) 保存到 ~/.openclaw/workspace/intelligence-system/data/paper-pool-$(date +%G)-W$(date +%V).md
8) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id tuesday-paper-collect --status completed --output-file data/paper-pool-$(date +%G)-W$(date +%V).md --year $(date +%G)
9) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/paper-pool-*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 论文收集" && git push

注意：如果 arXiv API 返回 rate limit，改用 kimi_fetch 逐个抓取论文页面。

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id tuesday-paper-collect --task-name "周二论文雷达" --status completed --output-file data/paper-pool-*.md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id tuesday-paper-collect --task-name "周二论文雷达" --status error --output-file data/paper-pool-*.md --year $(date +%G) --note "失败原因简述"