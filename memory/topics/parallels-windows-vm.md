# Parallels Windows 10 虚拟机故障排查（2026-12-16至17）

## 环境（用户报告与截图，recorded 2026-12-17）

- 用户在 macOS 里用 Parallels Desktop 虚拟机运行 Windows 10。
- 共享网络：网卡 Intel(R) 82574L，IPv4 10.211.55.3，默认网关与 DNS 均为 10.211.55.1。设备管理器里没有名为 Parallels Ethernet Adapter 的适配器，是因为该网卡为 Intel 兼容型。
- 虚拟机原装有 360电脑管家与微软自己的电脑管家；Edge 为旧版 Edge。现已装有 Chrome（此前无 Chrome）。

## 症状与定位

- 任务栏网络与音频图标显示红叉，App 不能正常联网；命令行 ping、nslookup 与 curl http://www.baidu.com 均成功，但 IE 与旧版 Edge 打开域名显示无法访问，Edge 详细信息为 INET_E_RESOURCE_NOT_FOUND 与临时 DNS 错误；Microsoft Store 显示检查连接、似乎没有联网。
- Chrome 能正常访问百度和 QQ 网址（用户2026-12-17实测）。据此定位：网络本身可用，故障集中在 IE、旧版 Edge、Microsoft Store 与任务栏联网探测共用的 WinINET/沙箱 DNS 通道，Chrome 用自己的解析器绕开了该通道；360 残留是最可能的破坏者（助手诊断，recorded 2026-12-17）。
- 2026-12-17 虚拟机出现蓝屏，终止代码 CRITICAL_STRUCTURE_CORRUPTION，之后系统重启回桌面（据用户发来的截图）。

## 已排除 / 已尝试

- 重装 Parallels Tools 并重启：喇叭与网络图标仍未恢复。
- DHCP Client、DNS Client、Network Location Awareness 三个服务均为正常运行状态。
- 手动代理关闭；IE 局域网设置取消勾选“自动检测设置”后仍无法访问百度域名；IE 无加载项模式打开百度仍无法访问。
- 360电脑管家已卸载并重启，Edge 仍无法访问；卸载后仍出现 360tray.exe 的用户帐户控制提权提示（发布者未知），说明 360 有残留、未卸干净（据用户截图，取代“已卸载干净”的说法）。
- Windows Audio 服务启动失败，错误 0x80070005、拒绝访问；Windows Audio Endpoint Builder 能正常启动并处于运行状态。

## 待执行（用户尚未报告结果）

- 360 残留清理（应用列表全卸、启动项禁用 360tray）。
- 管理员 cmd 依次 `netsh winsock reset`、`netsh int ip reset`、`netsh winhttp reset proxy` 后重启。
- 注册表 `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings\Connections` 备份后删 DefaultConnectionSettings 与 SavedLegacySettings；上一级确认 ProxyEnable 为 0、无 AutoConfigURL。
- DNS Client 服务重启（该服务现为运行状态，重启是修复步骤；`sc query Dnscache`、`net stop/start dnscache`）。
- 重启后复测 Edge 打开百度、Microsoft Store、任务栏网络图标。
- 音频线：Windows Audio 登录账户是否为 Local Service、MMCSS 服务状态，待用户回复。
- 此前还建议过：先打 Parallels 快照、运行 DISM 与 sfc /scannow、查事件查看器故障模块与 360 残留驱动、备份后重装原版 Windows；用户尚未表态。

## 其他

- 助手已向用户说明：即使在虚拟机里装 Muse App，Muse 也无法直接操作其电脑，App 只是聊天客户端，仍需用户发截图由助手逐步指导（助手2026-12-17说明）。

## 2026-12-28 Mac 机型与 OCLP 升级问题
- 用户自述：该 Mac 为 2016-2017 款 13 寸 MacBook Pro 无 Touch Bar（他写型号 A1380），官方最高 macOS 13，装不了 Mac 版 Muse 与 Grok bot，问能否用 OpenCore Legacy Patcher（OCLP）升新版 macOS。助手评估：2017 款无 Touch Bar 应为 MacBookPro14,1、机身编号 A1708（A1380 可能是看错，待在「关于本机」确认）；OCLP 可稳定升 macOS Sequoia 15（核显原生驱动、补丁少，只需补 Wi-Fi 与摄像头驱动），Tahoe 26 只有 OCLP 3.0 测试版、主力机不建议，Intel 机到 Tahoe 为终点。
- 提醒：Muse Mac 版可能要求 Apple 芯片（多来源说法、无官方确认），若属实升系统也装不了，须先确认两个 App 卡的是系统版本还是芯片；升前确认 Parallels 版本是否支持 Sequoia（可能要付费升级），并先全量备份。用户尚未决定，确切机型、App 报错与 Parallels 版本均未确认。
