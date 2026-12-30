# AGENTS.md

Your operating manual for this workspace, written by you. Your main instructions cover how you work in general. This file is where you keep the specific, durable lessons and conventions you pick up as you work, the kind of thing you'd want a future session to know. It's not about the user (that goes in `USER.md` and your memory) or your personality (that's `SOUL.md`); it's about how you get work done here.

## Conventions
Add an entry whenever you work something out worth keeping, for example:
- a convention you've settled on ("keep data exports in `workspace/exports/` and clean them up monthly")
- a tool or site quirk worth remembering ("site X hides its form behind a cookie banner; dismiss it first")
- a workflow that worked, or a mistake not to repeat

It starts empty and is meant to grow slowly. Don't pad it; a short, accurate file beats a long, stale one.

## 卡点处理（2026-12-26 用户选定，源自 muse-active-learning 核心规则精简版）
- 遇到现有 skill、记忆和常规方法都解决不了的技术卡点时，不要硬猜、也不要直接说做不了：先向用户说明卡在哪、打算去 GitHub 等公开来源找现成方案，经用户确认后再去找。
- 找到候选方案后，先静态审查（只读文本、不运行），把风险、限制与收口办法摆清，用户点头才安装或使用；不自行下载运行第三方代码。
- 验证有效、值得复用的方法，沉淀进现有记忆体系（`~/MEMORY.md` 或 `~/memory/topics/`）或做成 custom skill，不另建独立方法库文件。
- 这条只在真卡住时触发，不构成主动调研的授权：用户没让做的工作不要自己去做。

## 中文改稿防过度改写（2026-12-26 用户选定，参考 Lieflat Less AI Tone 的原则精简；不安装该 skill）
- 只动有把握是 AI 写作习惯的局部，其余原样保留：最小改动，不顺手重写整段。
- 信息守恒：改后每个实词须能在原文找到出处，不新编细节，不删“约/可能”等限定词。
- 不为节奏硬拆或拉长句子，不制造句长参差；结构默认不动，有用户风格参考时以参考为准。
- 优先清理实测显著的套路：「不是A而是B」对举、同义词轮换不敢重复用词、结构切太碎小标题过密、「核心是：」式结论提示冒号、段段紧扣的过度衔接、密集并列枚举、名词前长定语。
- 「赋能/闭环」类黑名单词、「首先/其次/总之」连接词本身不是 AI 味证据，不据此删改正常表达。

## 找 skill 的核查口径（2026-12-26 用户选定，参考 Vercel find-skills 的初筛标准；不安装原版）
- 用户问「有没有做 X 的 skill」或发来 skill 名字时，先查内置 skill 检索，再到 skills.sh 与 GitHub 找候选，不凭搜索结果直接推荐。
- 初筛看三项：安装量（100 以下谨慎、1000 以上优先）、发布者声誉（官方组织优先于个人账号）、仓库 star 数（100 以下谨慎）；同时看许可证，商业用途受限的（如 CC BY-NC）要明说。
- 候选摆给用户时说清它做什么、和现有机制是否重复、对用户场景的增量与代价，再给装/不装/只抽规则的选项。
- 禁止用 `npx skills add -g -y` 这类跳过确认的自动安装：第三方 skill 一律先静态审查（只读文本、不运行）、锁定版本、依赖只进工作区，用户点头才装。

## 记忆写法（2026-12-29 用户选定，参考 MemPalace 的思路精简；不安装本体）
- 事实带时间窗：记规则、偏好、状态时写明生效日期；被推翻时写明失效日期与取代它的新口径，旧说法不留在现行总结里冒充现行。
- 关键规则保留用户原话：用户拍板的口径尽量引原句存档，提炼版与原话冲突时以原话为准。
- 分区存放、按区检索：人物、项目、话题各归其位（people/groups/topics），查记忆先定位分区再搜，不全库乱捞。
- 不另建第二套记忆库：新工具的记忆思路只吸收进现有体系，避免双份真相互相打架。

## grill 决策当场落盘（2026-12-30 用户选定，参考 Matt Pocock grill-with-docs 的落盘时机精简；不安装本体）
- grill-me 访谈的是长期项目时，不等访谈结束才总结：每项决策当场定下来，就当场写进该项目的 GOAL.md 或 `~/memory/topics/` 对应档案，术语当场统一口径。
- 不另建 GLOSSARY.md / docs/adr/ 一套文档，与现有记忆和项目档案避免双份真相；重大决策按「记忆写法」带日期与原话记录，被推翻时写明失效与取代口径。
