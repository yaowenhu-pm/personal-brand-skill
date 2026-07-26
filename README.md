# personal-brand-skill

一个可直接复用的 Agent Skill：**用 AI 把简历、个人主页和全平台身份打磨成一套自洽的个人品牌系统**。

来自一次真实的约 10 小时 Claude Code 会话（2026-07-26）：从"往 docx 简历里补一段实习经历"开始，最终完成了——

- 简历三轮迭代：docx 增补 → 全面审校 → LaTeX 重写单页版 → 两轮外部评审的批判性采纳
- 个人主页完整重构：四版设计方向试错 → 参照站风格移植 → framework-free 实现 → 深浅色 / 移动端 / 部署验证
- GitHub 账号改名的全量迁移善后（Pages 仓库、README 链接、CORS 白名单、OAuth 白名单）
- 全平台头像 / 昵称 / 简介 / 域名 / 邮箱的统一策略

## 使用

把 [SKILL.md](SKILL.md) 放进你的 Agent Skills 目录（Claude Code：`~/.claude/skills/personal-brand-builder/SKILL.md`，或项目内 `.claude/skills/`），对 AI 说"帮我改简历 / 做个人主页 / 统一个人品牌"即可触发。

Skill 遵循 [Agent Skills](https://agentskills.io) 开放标准，兼容 Claude Code 及其他支持 SKILL.md 的智能体。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 可复用的 skill：四个工作流 + 审校清单 + 迁移清单 + 命令速查 |
| `docs/session-transcript.md` | 产出本 skill 的完整对话记录（整理脱敏版，166 段） |

## 对话记录说明

`docs/session-transcript.md` 保留了全部用户消息与助手文字回复，按时间顺序排列，可以看到每个决策的来龙去脉——包括三次被否掉的设计方案、两轮外部评审的逐条判断、以及账号改名踩的所有坑。已移除：手机号、微信号、内部平台链接、系统提示与工具调用细节。

## 成果

- 主页：https://yaowenhu-pm.github.io
- 简历与主页内容同源，全平台身份统一为 `胡耀文-PM` / `yaowenhu-pm`

## License

MIT
