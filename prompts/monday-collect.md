# 周一情报收集 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/monday-collect.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周一情报收集任务，搜索本周 LLM 和 AI Agent 领域的开源项目。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。文件名格式：os-pool-$(date +%G)-W$(date +%V).md

步骤：
1) 使用 web_search 搜索本周 LLM/AI Agent 开源项目
2) 按三段式格式输出《周一开源项目速览》
3) 保存到 ~/.openclaw/workspace/intelligence-system/data/os-pool-$(date +%G)-W$(date +%V).md
4) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id monday-collect --status completed --output-file data/os-pool-$(date +%G)-W$(date +%V).md --year $(date +%G)
5) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/os-pool-*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 开源情报池" && git push

结尾问：需要我针对某个项目做深度技术分析吗？

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id monday-collect --task-name "周一情报收集" --status completed --output-file data/os-pool-*.md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id monday-collect --task-name "周一情报收集" --status error --output-file data/os-pool-*.md --year $(date +%G) --note "失败原因简述"