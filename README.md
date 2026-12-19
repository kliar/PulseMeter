# PulseMeter

一个可以锁定在屏幕角落的 Windows 性能监控小窗。锁定时，除 AI 页的「刷新额度」和三个「打开」按钮外，点击会穿透到后面的应用或桌面图标。想知道哪个应用占用高，点开「应用」，选中一行就可以持续查看。

**[下载安装包（Windows x64）](https://github.com/kliar/PulseMeter/releases/download/v1.2.1/PulseMeter-1.2.1-x64.msi)**　·　[免安装 ZIP](https://github.com/kliar/PulseMeter/releases/download/v1.2.1/PulseMeter-1.2.1-portable-x64.zip)　·　[版本记录及校验值](https://github.com/kliar/PulseMeter/releases)

| 硬件总览 | 隐私设置 |
|:---:|:---:|
| <img src="docs/overview.png" width="340" alt="硬件总览示例"> | <img src="docs/privacy.png" width="340" alt="隐私控制面板"> |

*硬件总览使用模拟数据。右图展示默认的离线设置。*

## 开始使用

适用于 Windows 10 / 11 x64 和 .NET Framework 4.8。在 Windows 11 x64 上测试。安装版会为当前用户创建桌面和开始菜单快捷方式，免安装版解压后运行 `PulseMeter.exe`。两个版本任选一个即可。此版本未进行代码签名，Windows 可能提示未知发布者。

| 想做什么 | 操作 |
|---|---|
| 看硬件负载 | 总览每秒采样，曲线显示最近 60 秒 |
| 跟踪一个应用 | 点「应用」，按 CPU、GPU 或内存排序，点击一行查看详情 |
| 固定窗口 | 拖动空白处调整位置，点击图钉置顶，再点「锁定」开启鼠标穿透 |
| 恢复拖动 | 按 **Ctrl + Alt + L** 或单击系统托盘中的蓝绿曲线图标 |
| 调整透明度 | 点「透明度」拖动滑块，再点一次收起 |
| 切换页面 | 右击托盘图标，锁定时也可切换页面 |
| 退出或卸载 | 右击托盘图标退出。安装版可在 Windows「已安装的应用」中卸载 |

## AI 页快捷操作

- 点击「桌面端任务」右侧的「刷新额度」即可更新已授权的额度。未授权时会先打开隐私设置。若从锁定状态进入，点击「返回并锁定」即可恢复锁定。
- 点击每行右侧的「打开」可切换到已运行的 ChatGPT / Codex、Antigravity 或 Gemini，或尝试从默认安装位置启动。打开应用无需授权读取额度或任务。客户端可能自行联网。
- 在顶部「设置」或托盘「快捷启动」中，可添加最多 6 个常用本地程序。只选择自己信任的 EXE。自定义程序路径保存在本机的 `%LOCALAPPDATA%\PulseMeter\v1\launchers.txt`。

## 隐私设置

**启动时默认纯离线，三个客户端的授权都关闭。** 在 AI 页点击「隐私设置」，或右击托盘图标打开设置。通过托盘进入设置会解锁窗口。所有 AI 访问权限只在本次运行中有效。

| 需要的功能 | 设置方法 |
|---|---|
| 硬件监控、应用排行 | 保持纯离线，无需登录 |
| 只查额度 | 关闭「纯离线模式」，保持「隐私模式」开启，选择 ChatGPT / Codex 或 Antigravity，再返回 AI 页 |
| 查看任务 | 关闭「隐私模式」，重新选择允许读取的客户端，再返回 AI 页。Gemini 只提供前台任务线索 |
| 立即停止 | 右击托盘图标，选「立即切回纯离线」。程序会撤销三项授权，取消查询并清除本次显示的 AI 数据 |

## 兼容性

- CPU 温度依赖兼容的华硕 ATKACPI 接口。总览中的 GPU 利用率、温度、功耗和显存依赖 NVIDIA 驱动提供的 NVML，默认读取第一块 NVIDIA 显卡。无法取得读数时显示 `--`。
- 应用页按进程名合并，内存显示私有工作集，GPU 取 Windows 性能计数器中该组最忙的引擎。各行数值不宜直接相加。
- AI 页可选。GPT / Codex 额度需要正在运行且已登录的 Windows 商店版 ChatGPT 及兼容的 Codex 组件。Antigravity 额度需要单独安装并登录 [Google 官方命令行](https://antigravity.google/docs/cli/reference/)，支持 `agy usage --json`，默认路径为 `%LOCALAPPDATA%\agy\bin\agy.exe`。
- 授权后，AI 页每 5 分钟自动查询一次，也可手动刷新。百分比表示剩余额度，重置时间使用电脑本地时区。任务状态约每 6 秒刷新。Codex 和 Antigravity 依赖近期本地会话记录，可能遗漏长时间无更新的任务。Gemini 只识别部分前台界面信号，无法确认全部后台任务。客户端版本变化可能影响识别。

## 数据与隐私

纯离线模式下，PulseMeter 不启动额度查询命令，也不读取 AI 会话和窗口控件。应用排行仍会在本机读取进程名称和资源使用情况。此模式只约束 PulseMeter，不影响其他软件自行联网。离开 AI 页会停止刷新，并取消正在进行的查询。已经发出的请求无法撤回。

允许查额度时，程序调用已登录的本机命令行，让它们向对应服务查询额度。开启隐私模式时跳过任务读取。关闭隐私模式并明确授权后，程序可读取近期 Codex 会话记录、Antigravity 任务摘要、Gemini 窗口标题和控件文字。任务标题和进度显示前会自动遮盖常见手机号、邮箱、IP 地址、网址、路径和部分令牌格式。过滤不能识别所有个人或业务信息，屏幕共享前建议切回纯离线。程序不会向作者上传监控数据。

本地显示偏好保存在 `%LOCALAPPDATA%\PulseMeter\v1`。免安装版也会写入此目录。卸载后可自行删除该目录以清除偏好。安装包不包含第三方客户端、驱动或账号数据。

本仓库提供 Windows 二进制下载与使用说明。请使用 [Releases](https://github.com/kliar/PulseMeter/releases) 下的 MSI 或 portable ZIP。GitHub 自动生成的 Source code 压缩包只包含仓库中的文档和预览图。