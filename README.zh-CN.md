# Focus 1.2.1

[English](README.md)

Focus 是一款可置顶、可缩放的 Windows 番茄钟。支持简体中文和英文。

## 安装

1. 从 [GitHub Releases](https://github.com/ouo-here/Focus-timer/releases/tag/v1.2.1) 下载 `Focus-1.2.1-win-x64-Setup.exe` 和 `SHA256SUMS.txt`。
2. 在下载目录打开 PowerShell，用 `Get-FileHash .\Focus-1.2.1-win-x64-Setup.exe -Algorithm SHA256` 核对哈希。结果应与 `SHA256SUMS.txt` 一致，大小写可以不同。
3. 双击安装程序，安装后从 Windows 开始菜单打开 **Focus**。适用于 Windows 11 x64。安装不需要管理员权限或开发人员模式。

安装包未做代码签名，Windows SmartScreen 可能显示未知发布者。SHA-256 用于核对下载文件。文件不匹配时请停止安装，从原发布页重新下载。

## 使用

- 专注时会显示当前轮次和下一段休息。前三轮结束后自动短休息，第 4 轮后自动长休息。
- 右下角可以拖动缩放。最小窗可按住圆环、倒计时或空白处移动。
- 点击语录按钮，从 40 条双语哲学短句中抽取一条。鼠标停在卡片上时，卡片会保留。专注与休息结束时交替显示语录和活动提醒，自定义文案可替换自动语录。
- 「主窗材质」可选实体渐变或静态玻璃。分享版没有屏幕捕获功能。
- 在「设置」调整 Focus 音量，或开启登录 Windows 后自动启动。卸载程序会保留本地统计和偏好。

- 打开「专注统计」可以查看月历、当前连续天数和历史最长天数。
