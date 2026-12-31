# 求职投递技能

一个端到端工作流：AI agent 帮一位候选人在聊天式招聘平台上找工作——收集候选人信息、按硬条件筛选岗位、读 JD 背后需求、
写个性化招呼语、原样发送、记日志、汇报回复。

源自一次真实的多日求职实跑：agent 按候选人定的规则执行，包括犯过的错
（模板招呼语、只看关键词读 JD、夸大话术、重复联系）和后来变成
`SKILL.md` 里规则的纠正。

## 目录
- `SKILL.md`——工作流本身（带 frontmatter 的 agent 技能格式）。
- `templates/candidate-brief.md`——要向候选人收集的信息。
- `templates/send-log.md`——只追加的发送/回复日志。
- `templates/verification-table.md`——批次审计表格式。
- `examples/greetings.md`——匿名招呼语范例及理由。

## 隐私
本包不含任何个人数据。候选人 brief、发送日志、简历留在候选人自己的
私有空间；公开的只有方法。发布你自己的版本前，grep 一遍姓名、投过的
公司、薪资、联系方式。

## License
MIT（建议，发布前确认）。

请合理使用，并遵守所用服务的规则。
