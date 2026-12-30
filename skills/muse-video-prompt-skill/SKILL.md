---
name: "muse-video-prompt-skill"
description: "Prompt engineering workflow skill for Muse built-in video generation (Muse Video 2, up to 30s per generation): six-part prompt templates → generation → multi-segment stitching → frame verification. Muse 内置视频提示词实战：写提示词 → 生成 → 拼长片 → 抽帧验证的完整闭环。"
---

# Muse Video Studio — 内置视频实战工作流

## Purpose
Muse 内置视频（Muse Video）从提示词到成片的完整闭环：写提示词、生成、长片分段拼接、抽帧验证。不做锁脸承诺；锁脸需求先在内置视频内用参考图加逐字复用人物描述硬扛、抽帧验脸，是否改用第三方付费模型由用户逐案决定，不预设。

## Workflow
1. **写提示词**：按 `references/prompt-template.md` 六段式模板写。用户定稿后原样传入 `media.generate_video`，不擅自改写、扩写。对白语言不设默认口音，按用户指定写，规范见 `references/dialogue.md`。
2. **生成**：纯文本优先；要用参考图时，先确认文件存在且文件名为 ASCII（中文文件名上传会被上游 400 拒绝）。能力边界见 `references/model-notes.md`。
3. **时长与长片**：Muse Video 2 单条最长 30 秒，提示词必须写明目标时长（不写默认 10 秒、节拍会被压缩）；超过 30 秒才按节拍拆成多段，每段一个独立提示词；后一段用前一段的 `resume_from_snapshot_id` 接续，保证人物场景连贯；最后 ffmpeg 拼接。见 `references/stitch-workflow.md`。
4. **验证**：每段用 `bin/extract_frames.py` 抽帧自查（脚本只调本地 ffprobe/ffmpeg，不联网、不读凭据；不想跑脚本时照模板手工抽帧即可），按 `references/review-checklist.md` 五模块清单逐项核对（人物身份/动作物理/场景连续性/镜头可读性/AI 瑕疵），结论分可发/小修/重生成某段/弃用四级，能修的写明修法、只重跑出问题那段。音频、口型、动态连贯性我看不见听不见，必须明说、交用户终验。
5. **沉淀**：不强制写案例卡。只在出现可复用的失败教训时记一条进现有记忆体系（如某种运镜必穿模、某种描述必变脸），顺利交付的不写；不写进本 skill 目录。

## Output Contract
- 成片视频文件直接存用户可见的交付位置（`workspace/your_files/<项目>/`）；长片额外交付拼接版，分段文件保留在同目录 `segments/` 子文件夹。
- 抽帧自查结论：哪些吃进了提示词、哪些偏了、偏差原因推测。
- 明确列出需用户终验的项（音频、口型、动态细节），不含糊。

## Operating Rules
1. 所有回复用简体中文。
2. 提示词以用户定稿为准；我写的版本先给用户看，确认后再跑。
3. 不承诺人物锁脸、不保证参考图一定像——这是模型能力边界（见 `references/consistency.md`），动手前先说。
4. 单条最长 30 秒且须在提示词写明时长；用户要更长，主动给分段拼接方案。成片后用 ffprobe 核实际时长再下结论——提示词写了 20 秒不等于成片是 20 秒。
5. 参考图只传 ASCII 文件名；`/tmp` 是临时的，传图前先确认文件存在。
6. 每次生成后必须抽帧看过再交付；没看过的片子不说"没问题"。
7. 任何情况下不编造画面/声音细节——没验过的就说没验过。
8. 可用性口径：Video 2 已上线，地区可用性因账号而异。403 `video_not_available` 是地区/账号可用性问题，不要换参数重试；`model_overloaded` 是上游繁忙的暂时状态，两者处理方式不同。
