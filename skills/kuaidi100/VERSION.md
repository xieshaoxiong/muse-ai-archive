# kuaidi100-skill
- 来源：ClawHub https://clawhub.ai/kuaidi100-api/kuaidi100-skill （发布者 kuaidi100-api / 快递100API），官方文档 https://api.kuaidi100.com/document/skills-product-docs
- 版本：1.1.2（MIT-0），下载日期 2026-12-24
- 文件 sha256（与 ClawHub 清单一致）：SKILL.md 4dbd2977…、script/kuaidi100.js 5fd018eb…、config.json 21f213f1…
- 静态审查：脚本仅 HTTPS GET api.kuaidi100.com/stdio/*；只读 ../config.json 与环境变量 KUAIDI100_API_KEY；无 Key 时传 key=null 走每日10次免费额度；无写文件/命令执行/遥测/更新检查/混淆。参数在 query string 中（含手机号时只传后四位）。
- 本地改动：SKILL.md 末尾追加使用约束（仅明确要求时触发、每日≤8次定时查询）。
- 不跑更新检查；升级需重新静态审查。
