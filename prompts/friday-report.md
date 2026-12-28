# 周五周报生成 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/friday-report.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周五周报生成任务，生成完整的 AI 开源周报。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。
输出：data/weekly-report-$(date +%G)-W$(date +%V).md

步骤：
1) 读取周三的 os-shortlist-$(date +%G)-W$(date +%V).md
2) 对每个项目深度扫描：GitHub README、技术文章、License、活跃度
3) 按模板生成《AI 开源周报》：重磅推荐、工具框架类、模型与算法类、数据观察、推荐阅读
4) 保存到 ~/.openclaw/workspace/intelligence-system/data/weekly-report-$(date +%G)-W$(date +%V).md
5) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-report --status completed --output-file data/weekly-report-$(date +%G)-W$(date +%V).md --year $(date +%G)
6) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/weekly-report-*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 生成" && git push

结尾问：需要我针对某个项目做深度技术分析吗？

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-report --task-name "周五周报生成" --status completed --output-file data/weekly-report-*.md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-report --task-name "周五周报生成" --status error --output-file data/weekly-report-*.md --year $(date +%G) --note "失败原因简述"