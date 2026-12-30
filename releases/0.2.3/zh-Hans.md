# aPaper 0.2.3

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ko.md)

aPaper 0.2.3 对科研工作台与研究助理进行了全核死锁彻查与故障隔离重构，大幅强化了 Windows 全盘路径与文件夹权限兼容性，修复了 Dogzee 账号登录/退出重置非 Dogzee 模型配置的问题，优化了 inoDive 一键填充视觉提示，并在 macOS Apple Silicon、Windows x64 与 Windows ARM64 三端全面启用紧凑二进制差分更新。

## 体验改进

- **三端紧凑二进制差分更新**　macOS Apple Silicon、Windows x64 与 Windows ARM64 的 0.2.2 用户现均可在应用内通过轻量二进制差分直接升级，大幅减少下载体积与等待时间。
- **inoDive 轻量一键填充提示**　在 inoDive 占位提示语末尾加入克制、略带透明感的右箭头提示，视觉更和谐自然，轻点即可一键填入。

## 问题修复

- **科研工作台与研究助理全核死锁根治**　编辑器、LaTeX 语法或磁盘异常不再卡死工作台或阻断向研究助理发送消息：发消息前改为限时收敛，并将结构化诊断信息随消息直接透传给研究助理协助修复。同时补齐 Windows 杀软/索引/同步盘瞬时锁文件退避、单条故障记录独立恢复、Core 锁异常自愈、项目文件夹外部改名自动重绑、知识库笔记 CRLF 保真以及前端组件级错误边界隔离。
- **Windows 全盘目录与文件夹权限兼容大修**　全面适配非系统盘、外接/映射/虚拟盘、受限管理员上级目录、OneDrive 云占位文件、`.lnk` 快捷方式及被占用文件等复杂场景下的文献导入与文献库打开，提供清晰本地化失败原因说明、文献库位置恢复引导与知识库「加入文献」一致体验。
- **Dogzee 登录/退出保留非 Dogzee 自定义模型**　登录或退出 Dogzee 账号时，不再无差别重置用户当前已配置的非 Dogzee 模型或推理强度设置。

## 下载与安装

- **macOS（Apple Silicon，macOS 14.6+）**：[下载 macOS 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper.dmg)，打开磁盘映像并将 aPaper 拖入「应用程序」。
- **Windows 10 / 11（x64）**：[下载 Windows x64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-x64-setup.exe)运行即可。
- **Windows 11（ARM64）**：[下载 Windows ARM64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-arm64-setup.exe)运行即可。

已安装 0.2.0–0.2.2 的 macOS 与 Windows 用户也可直接在应用内检查更新（原地升级并保留原有安装目录与数据）。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
