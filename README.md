# 文件夹夹 · FolderDock

Windows x64 常驻文件面板。把鼠标移到屏幕右侧中段，或按 **Ctrl + Shift + D**，即可浏览常用文件夹、搜索、预览和拖放文件。

**[下载安装版 Windows x64](https://github.com/sasa233333a/FolderDock/releases/latest/download/FolderDock-Setup-x64.exe)** · [下载便携版 ZIP](https://github.com/sasa233333a/FolderDock/releases/latest/download/FolderDock-win-x64.zip) · [更新说明与历史版本](https://github.com/sasa233333a/FolderDock/releases)

## 首次使用

推荐环境为 Windows 11 x64 和 .NET Framework 4.8。

- **安装版**　双击 `FolderDock-Setup-x64.exe`，按中文向导安装。默认安装到当前用户目录，无需管理员权限，可选桌面快捷方式与登录启动。可从 Windows「设置 → 应用」卸载。
- **便携版**　完整解压 `FolderDock-win-x64.zip` 到可写的本地目录，双击 `FolderDock.exe`。请保留同目录下的其他文件。

从便携版切换时，请使用默认安装位置。向导会识别正在运行的副本和已有的登录启动项。两种版本共用本机的收藏、标签和偏好设置。卸载安装版时保留这些数据。

## 更新

右键系统托盘图标选择「检查更新」，或进入「设置 → 关于」。默认每天检查一次正式版，发现更新时提示，由你确认下载和安装。可选择预览版、跳过版本或延后一天提醒。

从 1.3.0 版开始，内置更新器会校验发布签名和版本。成功升级后可在原安装位置回退到上一版。更新前请保存工作，关闭预览和任务窗口。

安装程序旁的 `.exe.sha256` 提供安装版校验值。`SHA256SUMS.txt` 和 `.zip.sig` 对应便携版 ZIP，两种版本均使用该 ZIP 进行内置更新。Windows 可执行文件尚未进行 Authenticode 签名。

本仓库仅提供 Windows 发行包与更新说明。GitHub 自动生成的 Source code 压缩包只包含本页说明。
