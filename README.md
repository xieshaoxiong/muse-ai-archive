# Muse AI 档案 — 脱敏版（可公开）

版本日期：2026-12-30。这是用户 Xie 的 AI 助手「Muse」的记忆与技能档案快照，目的是让其他 AI agent（Grok bot、Codex、Claude、Gemini、Antigravity、豆包、WorkBuddy、Kimi、MiniMax、DeepSeek 等）读完后能接手工作、保持默契。

## 怎么用

- 能读 GitHub 仓库/链接的 agent：从 README 开始，按 BOOTSTRAP.md 的阅读顺序读。
- 能读本地文件/仓库的 agent：把本目录作为工作区，入口文件 AGENTS.md / CLAUDE.md / GEMINI.md 都会指向 BOOTSTRAP.md。这三个入口是兼容性冗余——不同 agent 的入口约定不同，本档案不保证某个 agent 必然自动读取某个文件名；若未自动加载，请手动打开 BOOTSTRAP.md。
- 只能粘贴文本的聊天型 agent：直接粘贴或上传 MASTER.md（单文件全量版）。详见 COMPATIBILITY.md。

## 目录

- `BOOTSTRAP.md` 接手指令与核心规则
- `MASTER.md` 单文件全量版（接手指令+核心记忆+规则合并）
- `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` 入口文件（指向 BOOTSTRAP.md）
- `memory/` 记忆档案（核心记忆、用户档案、工作规则、话题档案、人物档案、每日记录）
- `skills/` 技能文档（每个技能的 SKILL.md 及同目录文档；不含依赖包与运行环境）
- `projects/STATUS.md` 项目状态与待办
- `REBUILD.md` 无法靠档案迁移的运行状态与重建清单
- `COMPATIBILITY.md` 各 agent 兼容性说明
- `REDACTION_LOG.md` 脱敏/剔除记录

## 重要说明

- 本档案是 2026-12-30 的快照，记忆每天在变；接手时先向用户确认最新状态，档案与用户当下说法冲突时以用户为准。
- 密钥、API key、token、密码、验证码不进档案（两套都不含）。
- 本脱敏版已替换手机号、邮箱、账号标识、编号类信息，详见 REDACTION_LOG.md。
- 能否「无缝」取决于接手 agent 的工具能力（浏览器、定时任务、文件系统等），档案只能迁移记忆、规则与技能文档，运行状态需按 REBUILD.md 重建。本档案不承诺任何 agent 必然无缝接手。
