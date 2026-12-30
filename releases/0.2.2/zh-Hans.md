# aPaper 0.2.2

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ko.md)

aPaper 0.2.2 根治了 Windows 10 / Windows 11 21H2 文献导入与 AI 阅读失败（error 32）问题，修复了 Windows 应用内更新重复安装副本的问题（完整保留原盘符与安装路径），并修复了科研工作台在 Windows 换行符下的同步报错与托盘交互细节。

## 体验改进

- **紧凑二进制差分更新引擎**　将应用内更新引擎升级为紧凑二进制差分格式，并加固跨盘安装切换与文件占用回滚机制，让后续版本更新体积大幅缩减且更稳健。
- **Windows 托盘原生风格右键菜单**　右键点击 Windows 右下角托盘图标时，现展示匹配 aPaper 视觉语言与深浅主题的圆角快捷菜单。

## 问题修复

- **根治 Windows 10 / Win11 21H2 文献导入与 AI 阅读必败**　定位并修复了新建正式附件/快照目录句柄持有 `DELETE` 权限时，Windows 10（1607–22H2）及 Windows 11 21H2 内核在跨目录重命名阶段固定返回共享冲突（`os error 32`）的缺陷，彻底消除导入 PDF 后约 0.6 秒回滚失败以及 AI 读论文无法建立快照的问题。
- **Windows 原地升级并保留原盘符与目录**　从 0.2.0、0.2.1 等旧版本执行应用内更新时，现会准确识别并原地覆盖原有安装目录（无论位于 `C:\`、`D:\aPaper`、`E:\aPaper` 或任意自定义路径），不再在 `Program Files` 重复复制安装第二份副本；当前用户安装无需再弹出管理员提权提示。
- **科研工作台换行符与编辑同步修复**　完整保留 Windows CRLF 与混合换行符，解决「编辑器无法确认当前文本」及保存/助理发送时的 `Expected 1-256 actual replacement ranges` 报错，并加固中文输入法组合态与错误恢复。
- **Windows 托盘左键焦点感知**　左键单击托盘图标直接唤起 aPaper 主窗口，仅当主窗口已处于前台时展开快捷面板。

## 下载与安装

在 macOS 14.6 及以上（Apple silicon）电脑上，[下载 `aPaper.dmg`](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper.dmg) 打开后将 **aPaper** 拖入**应用程序**即可，已安装 0.2.0 / 0.2.1 的 macOS 用户可直接在应用内通过轻量差分包更新。在 Windows 10 / Windows 11 上，请按架构下载 [Windows x64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-x64-setup.exe)或 [Windows ARM64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-arm64-setup.exe)运行，已有 0.2.0 / 0.2.1 Windows 用户也可直接在应用内原地升级至原目录。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
