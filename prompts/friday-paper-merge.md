# 周五论文-开源联动 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/friday-paper-merge.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周五论文-开源联动分析任务。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。
输入：data/paper-shortlist-$(date +%G)-W$(date +%V).md + data/os-shortlist-$(date +%G)-W$(date +%V).md
输出（三个文件，缺一不可）：
  ① output/paper-os-linkage-$(date +%G)-W$(date +%V).md —《论文-开源联动分类分析》
  ② data/weekly-report-$(date +%G)-W$(date +%V).md — 合并周报主文件（覆盖 17:00 初版）
  ③ output/weekly-report-paper-os-$(date +%G)-W$(date +%V).md — 合并周报 output/ 副本

步骤：
1) 读取 data/paper-shortlist-$(date +%G)-W$(date +%V).md 和 data/os-shortlist-$(date +%G)-W$(date +%V).md
2) 生成《论文-开源映射表》，分类标记：
   A类=论文+官方代码、B类=论文+社区复现、C类=论文先行、D类=项目先行
3) 生成《论文-开源联动分类分析》保存到 ~/.openclaw/workspace/intelligence-system/output/paper-os-linkage-$(date +%G)-W$(date +%V).md（含6大主题分析+联动矩阵+趋势判断）
4) 按A-D优先级排序生成合并周报《AI开源情报周报》，保存到 ~/.openclaw/workspace/intelligence-system/data/weekly-report-$(date +%G)-W$(date +%V).md（覆盖 17:00 初版）
5) 将合并周报复制保存到 ~/.openclaw/workspace/intelligence-system/output/weekly-report-paper-os-$(date +%G)-W$(date +%V).md
6) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-paper-merge --status completed --output-file data/weekly-report-$(date +%G)-W$(date +%V).md --year $(date +%G)
7) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/*.md output/*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 论文-开源联动" && git push

结尾问：需要我针对某篇论文或某个项目做深度技术分析吗？

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-paper-merge --task-name "周五论文-开源联动" --status completed --output-file data/weekly-report-$(date +%G)-W$(date +%V).md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id friday-paper-merge --task-name "周五论文-开源联动" --status error --output-file data/weekly-report-$(date +%G)-W$(date +%V).md --year $(date +%G) --note "失败原因简述"