---
name: "reach-lite"
description: "免登录只读渠道精简版：B站搜索/详情、V2EX 热门/节点/帖子、YouTube 搜索/详情/字幕。用户要求查这三个平台、或浏览器读不到时才用，不做强制路由。"
---

# reach-lite — 免登录只读渠道（精简版）

2026-12-26 用户选定：不装 Agent Reach 本体，只保留 B站搜索/详情、V2EX、YouTube 字幕三条免登录渠道，自行实现。YouTube 走工作区 `.venv` 里的 yt-dlp（锁定 2026.8.19），其余走公开接口直连。

## 命令

脚本：`~/workspace/custom-skills/reach-lite/scripts/reach_lite.py`

- `bili-search <关键词> [数量]` — B站视频搜索：标题 / UP主 / 播放量 / 时长 / 链接
- `bili-read <BV号或链接>` — B站视频详情。view 接口被风控返回验证页时如实报错，用 pagelist 给分P时长兜底
- `v2ex-hot [数量]` / `v2ex-node <节点名> [数量]` / `v2ex-read <帖子链接或id>` — V2EX 公开 API（域名白名单、响应上限 1MiB）
- `yt-search <关键词> [数量]` / `yt-read <链接或id>` / `yt-subtitle <链接或id> [语言]` — YouTube 搜索、详情、字幕纯文本（优先人工字幕，其次原语言自动字幕，不取机器翻译轨）

## 边界

- **免登录、只读**：不碰任何平台的登录态与 cookie，不发帖、不评论、不点赞、不私信。
- **已排除**：B站字幕与浏览器登录复用（Agent Reach 原版会静默复制 SESSDATA，越过免登录边界）；YouTube 语音转录（需 Groq/OpenAI 付费 Key）；小红书、Boss、Reddit、X、Instagram 等一切需登录渠道。
- **不做 MUST USE 路由**：只在用户明确要求查这三个平台、或浏览器/搜索读不到时才用；简单问题不要拖进多平台抓取，省算力。
- 找机型样片时只收能确定是该机型拍摄的素材，排除其他型号、机身展示与出物帖（用户既定口径）。
- 接口被风控、限流或返回验证页时如实报告，不换参数反复重试，不假装成功。
