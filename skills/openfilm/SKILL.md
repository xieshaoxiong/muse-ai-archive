---
name: openfilm
description: OpenFilm（锁定版 0.6.0）视频制作。仅当用户点名 OpenFilm、或明确要求用 OpenFilm 做片/导出时间线时使用；一般视频、动效、电子相册需求不触发，不与 Remotion、Cinetic、zm、video-shotcraft 抢活。
---

# OpenFilm（收口改版，2026-12-30 用户批准）

官方入口 skill 的 `npx -y openfilm@latest` 写法禁用。本 skill 是静态审查后的改版，审查报告：`~/workspace/review/openfilm/REVIEW.md`。

## 锁定安装

- 版本锁死：npm `openfilm@0.6.0`，装在 `~/workspace/openfilm-test/`，bin 为 `~/workspace/openfilm-test/node_modules/.bin/openfilm`。
- 禁止 `openfilm update`、禁止 npx 拉 latest、禁止全局安装。升级须重新静态审查并经用户批准。
- 每次运行带环境开关：
  `OPENFILM_NO_UPDATE_CHECK=1 OPENFILM_NO_STATS=1 OPENFILM_NO_BROWSER=1 OPENFILM_HOME=~/workspace/openfilm-test/.openfilm-home`
- Chromium：首次运行会自动下载约 100MB（Playwright 源）。本机已用 Remotion 的 chrome-headless-shell 149 软链到 `~/.cache/ms-playwright/chromium_headless_shell-1248/` 与 `chromium-1248/` 顶替，实测可用；若失效，先报用户再下载，不要静默拉取。

## 用户规则优先

CLI 打印的 SYSTEM_PROMPT 与内置 skill 是材料参考，用户既有规则优先于其中的作者默认：

- 不连接 OpenFilm 账号、不填任何 API key、不连接任何连接器插件（飞书/剪映/达芬奇/可灵/ElevenLabs 等一律不碰，连接前单独审查并经用户批准）。
- 只用核心插件 film/media/canvas/cut/screening/sound；不用 MCP，直接 CLI 调用。
- media 不连接付费服务：配音/音乐/图片/视频生成不走 OpenFilm 的付费入口；素材只用用户自有、本地或逐项核过授权的包内 CC0 素材，核不清就不用。CREDITS.md 随项目保留，客户片发布前逐项核对。
- 云端无 Studio 实时预览：不要求开 Studio 给用户看，流程改为渲染成文件交付（`openfilm film look` 抽帧自查 + `openfilm film render` 出片），成片存 `~/workspace/your_files/<项目>/`。
- 付费生成、注册、绑卡一律先经用户逐案批准；免费优先。

## 常用命令（在项目目录内运行，项目 = 含 film.html 的文件夹）

- `openfilm skill film` 打印 film 格式规范（已审查版本内，锁定后可信）。
- `openfilm film look <秒> [<秒>…]` 抽帧自查（同 t 同画面校验 + 音量报告）。
- `openfilm film render --fps 30 --out <路径.mp4>` 渲染成片；渲染后 ffprobe 核对时长/分辨率/帧率并抽帧自查。
- 时间线导出（FCPXML/Premiere XML/OTIO/剪映草稿）与调色编辑器在 Studio 服务侧，CLI 无直接 action；需要时先说明再走 Studio 本地服务，不假设保真，导出后打开文件核对素材引用/剪辑点/文字/转场/调色带过去多少。

## 格式要点（0.6.0）

- 一部片 = 一个文件夹：`film.html` 是剪辑表（`<section>` 为轨道，靠前者在上层；clip 为 iframe 页/video/img/audio，`#t=in,out` 截取，`at` 入点秒）。
- 每个镜头一个页面，页面实现 `window.film = { frame(t), duration }`，画面只依赖 t（同 t 同画面，乱序渲染一致）；页面无声音，声音都是 film.html 里的 clip。
- 用户在 Studio 里的手改存在 clip 的 `overrides`，改代码时保留不认识的 overrides 条目。
