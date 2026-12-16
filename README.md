# TimeCtrl · Windows 灵动岛番茄钟

从待办开始一轮专注，收起主窗口，抬头就能看到还剩多久。点开屏幕顶部的灵动岛，还能勾选待办、查看下一场日程。

**[下载 Windows 安装包（138 MB）](https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.13/TimeCtrl-0.1.0-beta.13-win-x64-Setup.exe)**　·　[查看更新日志](https://github.com/Mooa-sys/TimeCtrl/releases/tag/v0.1.0-beta.13)　·　[下载 Beta.5 操作演示（MP4）](https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.5/TimeCtrl-Beta.5-Interactions.mp4)

**v0.1.0-beta.13**　·　Windows 10 / 11 x64　·　无需登录 GitHub

<a href="https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.5/TimeCtrl-Beta.5-Interactions.mp4">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/beta5-home-dark.png">
    <img src="media/beta5-home-light.png" alt="TimeCtrl 首页示例。左侧月历标出待办和日程，右侧显示今日清单、摄影展票根和正在运行的番茄钟。点击下载 Beta.5 操作演示。" width="100%">
  </picture>
</a>

## Beta.13 · 回来后查看错过的提醒

电脑唤醒或重新打开 TimeCtrl 后，灵动岛会汇总过去 24 小时内错过且仍然有效的提醒。点击黄点或黄色波形，逐条查看待办和日程。

| 一次查看错过的提醒 | 选择多久后再提醒 |
| :---: | :---: |
| ![灵动岛汇总了两条错过的提醒](media/beta13-summary.png) | ![在通知列表里选择稍后提醒的间隔](media/beta13-snooze.png) |

现在不方便处理，可以点「稍后提醒」，选择 5 分钟、10 分钟、30 分钟或 1 小时。待办和日程原定的时间保持不变。

## 先安排今天，再开始专注

**记下待办。** 按 <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd>，输入「明天下午三点看样片」。确认识别出的时间后保存。计划有变，把首页的普通待办拖到日历上的新日期就能改期。

**安排一段时间。** 在「添加日程」里输入「明天下午三点到五点开会」，TimeCtrl 会填好明天的 15:00–17:00。票面背景随开始时段变化。点击票面可编辑时间和地点，撕下票根就能标记完成。

**把计时放到顺手的位置。** 从待办开始专注后，按住灵动岛上的时间或波形左右拖动，重启后它会记住位置。悬停查看任务和进度，关掉主窗口也能继续计时、接收提醒。

## 回顾今天和近 7 天的专注时间

在「番茄钟」里点 **7 天**，查看每天的专注时长和日均值。切回 **今天**，可以按时段查看，也可以打开 **任务排行**。暂停和休息的时间不计入专注。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="media/beta5-week-dark.png">
  <img src="media/beta5-week-light.png" alt="番茄钟与近 7 天回顾示例。左侧倒计时剩余 18 分 42 秒，右侧显示每天的专注时长和日均 74 分钟。" width="100%">
</picture>

## 备份和换机

在「设置 → 数据与备份」中，可以为每日备份和手动备份指定额外的保存位置。换电脑时，点「导出文件」，把生成的 `.sqlite3` 文件复制到新电脑，再从「导入数据」选择文件。

**确认导入会替换本机数据。** 请先核对预览中的备份日期、任务数、日程数和专注记录数。TimeCtrl 会在替换前备份当前数据。导出文件含有明文个人数据，请妥善保管。

## 安装与更新

- **第一次使用**　运行 [Windows x64 安装包](https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.13/TimeCtrl-0.1.0-beta.13-win-x64-Setup.exe)，从开始菜单打开 **TimeCtrl**。想先试用示例数据，可以打开独立的 **TimeCtrl（测试）**。
- **备份与更新**　待办、日程和专注记录保存在本机。升级前先保存编辑内容，在「设置 → 数据与备份」点击「立即备份」，再到「设置 → 关于 TimeCtrl」点击「检查更新」。
- **从 Beta.1 升级**　备份和检查更新都在「设置 → 系统与数据」。
- **收到新版提示**　Beta.13 每 24 小时最多自动检查一次。设置入口出现红点后，可在「关于 TimeCtrl」手动下载，查看进度、速度和预计剩余时间。下载和安装都由你确认。
- **下载中断**　可在「关于 TimeCtrl」重试。如果仍然失败，从托盘退出 TimeCtrl，再运行本页的安装包。

内测安装包尚未进行代码签名。可下载 [SHA-256 校验文件](https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.13/TimeCtrl-0.1.0-beta.13-win-x64-Setup.exe.sha256) 核对安装包。

[历次发布](https://github.com/Mooa-sys/TimeCtrl/releases)　·　[反馈问题](https://github.com/Mooa-sys/TimeCtrl/issues)　·　[下载 44 秒产品短片（Alpha.46）](https://github.com/Mooa-sys/TimeCtrl/releases/download/v0.1.0-beta.1/TimeCtrl-Demo-1080p.mp4)
