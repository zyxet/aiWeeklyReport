# 周四论文精选 — cron prompt 备份

> 备份时间：2026-12-28（2027 初始化时统一更新为 ISO 周年 %G）
> 应用方式：`openclaw cron edit <job-id> --message "$(cat prompts/thursday-paper-filter.md 中分隔线后的内容)"`
> ⚠️ `--message @file` 不支持文件引用语法，必须用 $(cat ...) 展开

---

执行前请先读取 ~/.openclaw/workspace/intelligence-system/logs/execution-log-$(date +%G).md，确认本周前置任务状态。

执行周四论文精选任务。

【周号规范】统一使用 ISO 标准周号：$(date +%V)。
输入：data/paper-pool-$(date +%G)-W$(date +%V).md
输出：data/paper-shortlist-$(date +%G)-W$(date +%V).md

步骤：
1) 读取 ~/.openclaw/workspace/intelligence-system/data/paper-pool-$(date +%G)-W$(date +%V).md
2) 对每篇候选论文：
   - 用 kimi_fetch 访问 arxiv.org/abs/xxxx.xxxxx 提取信息
   - 生成中文一句话摘要（50字内）
   - 按论文评估打分表评分（每项1-5分，总分25分）
   - 检查是否有开源代码，标记论文+代码双料项目
3) 按总分排序保留6-8篇
4) 保存到 ~/.openclaw/workspace/intelligence-system/data/paper-shortlist-$(date +%G)-W$(date +%V).md
5) 更新执行日志：python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id thursday-paper-filter --status completed --output-file data/paper-shortlist-$(date +%G)-W$(date +%V).md --year $(date +%G)
6) Git 提交：cd ~/.openclaw/workspace/intelligence-system && git add data/paper-shortlist-*.md logs/execution-log-*.md && git commit -m "周报 W$(date +%V) 论文精选" && git push

最后暂停并提示：【人工介入点】请确认以上短名单，回复'继续'以执行下一步，或回复'删除X'/'深入解读X'调整。

【日志更新规范】
- 任务成功完成后，执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id thursday-paper-filter --task-name "周四论文精选" --status completed --output-file data/paper-shortlist-*.md --year $(date +%G)
- 如果任务失败（网络错误、API 限制、文件未生成等），执行：
  python3 ~/.openclaw/workspace/intelligence-system/scripts/update-log.py --date $(date +%Y-%m-%d) --task-id thursday-paper-filter --task-name "周四论文精选" --status error --output-file data/paper-shortlist-*.md --year $(date +%G) --note "失败原因简述"