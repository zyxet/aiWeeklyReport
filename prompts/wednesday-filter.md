# 周三深度筛选 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/wednesday-filter.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周三深度筛选任务，从候选池验证项目并生成短名单。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。
输入：data/os-pool-$(date +%G)-W$(date +%V).md
输出：data/os-shortlist-$(date +%G)-W$(date +%V).md

步骤：
1) 读取 ~/.openclaw/workspace/intelligence-system/data/os-pool-$(date +%G)-W$(date +%V).md
2) 对每个项目验证实时 Star 数、技术测评、媒体 coverage
3) 删除 Star < 100 且无 coverage 的项目，保留 5-7 个
4) 输出《周三精选短名单》表格
5) 保存到 ~/.openclaw/workspace/intelligence-system/data/os-shortlist-$(date +%G)-W$(date +%V).md
6) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id wednesday-filter --status completed --output-file data/os-shortlist-$(date +%G)-W$(date +%V).md --year $(date +%G)
7) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/os-shortlist-*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 深度筛选" && git push

最后说明：【人工介入点】请确认以上短名单后，回复'继续'以执行下一步。

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id wednesday-filter --task-name "周三深度筛选" --status completed --output-file data/os-shortlist-*.md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id wednesday-filter --task-name "周三深度筛选" --status error --output-file data/os-shortlist-*.md --year $(date +%G) --note "失败原因简述"