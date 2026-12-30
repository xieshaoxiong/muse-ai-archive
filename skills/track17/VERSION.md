# track17 Skill 版本与审查记录

- 来源：GitHub dvcrn/openclaw-skills-marketplace，路径 plugins/f-liva--17track/skills/17track
- 仓库 commit：931184f93d78d90841bc66971fde8cc00539e027（下载时 main）
- 安装日期：2026-12-24（用户明确同意第三方代码静态审查后安装）
- 文件：SKILL.md、README.md、scripts/track17.py（1586行）、scripts/track17-daily-report.py（185行）
- sha256：track17.py 55244fc014ff8e313d980f2b15f1600f0398c6b7109fcfd1f64542ca93c59d07；track17-daily-report.py ad703bebaf260040a7240060276d79a66abbcb7be698c174c2370f3eb634402a
- 许可：MIT（README 声明）
- 不跑更新检查；升级需重新静态审查。

## 静态审查结论（2026-12-24，通过）

- 联网：仅 api.17track.net/track/v2.2（register/gettrackinfo/getquota/stoptrack/retrack/changeinfo，HTTPS POST，Token 走 17token 请求头）与 res.17track.net 承运商列表 JSON。无其他域名、无遥测、无更新检查。
- 读环境变量：TRACK17_TOKEN、TRACK17_WEBHOOK_SECRET、TRACK17_DATA_DIR、TRACK17_WORKSPACE_DIR、CLAWDBOT_WORKSPACE_DIR、TRACK17_LANG。Token 只从环境变量读，不落盘、不回显（SKILL.md 亦要求不回显）。
- 写文件范围：数据目录内 SQLite（track17.sqlite3）、inbox/processed（webhook 载荷）、cache/carriers.json。删除仅限自身数据（remove 删 DB 行、webhook 载荷移入 processed、过期载荷清理）。
- 无 subprocess/eval/exec/混淆/base64 载荷（daily-report 的 subprocess 仅以 sys.executable 调用同目录 track17.py 的 sync/remove，参数固定）。
- 风险点（可接受，已约束）：① webhook-server 可监听端口（默认 127.0.0.1:8789）——本地约束不启用；② SKILL.md 原触发描述过宽——已追加本地约束仅明确要求时调用；③ 数据目录自动探测依赖父目录名 skills，本机安装路径不符——固定 TRACK17_DATA_DIR。
- 依赖：Python 3 标准库，零外部依赖。
