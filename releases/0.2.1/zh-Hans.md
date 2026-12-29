# aPaper 0.2.1

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ko.md)

aPaper 0.2.1 重点修复 Windows 文献/书籍跨路径导入、模型思考参数兼容与 Windows 10/11 桌面体验，并补齐清晰的失败原因提示。

## 体验改进

- **Windows 安装包支持提权与系统语言匹配**　NSIS 安装向导现支持选择为当前用户或所有用户安装（适配 `D:\` 等需要管理员权限的路径），并自动匹配系统语言。
- **任务与模型失败原因直达提示**　研究洞察或译文未完成时，「任务与通知」会明确告知原因（含 HTTP 429 额度耗尽），合并同类原因并支持一键直达模型设置。
- **邮箱验证码融合动效优化**　验证码校验通过后，六个输入框会更自然丝滑地融合为更清亮绿色的通过状态条。

## 问题修复

- **任意来源复制导入文献与书籍**　支持从 OneDrive/云盘同步目录、`.lnk` 快捷方式、符号链接、目录联接、局域网 UNC 共享、映射盘与移动存储直接复制入库；兼容无打开密码的出版商权限限制 PDF 与可恢复 XRef 的 PDF；自动重试 Windows Defender 实时扫描造成的临时占用，并修复 Windows 拖拽抖动与选择器报错吞没问题。
- **Windows 下载保存更稳健**　每日阅读、在线预览与深度检索落盘时自动重试 Windows Defender 临时锁冲突，浏览器伴侣下载同步兼容出版商权限限制 PDF。
- **模型思考兼容与阅读器切页修复**　修复智谱（含 Coding Plan Anthropic 兼容端点）、Claude、Gemini 开启思考强度时报错 `capability_mismatch` 的问题，并修复已有标签页时打开第二篇文献弹回旧标签的问题。
- **科研工作台引导不断流**　inoDive 引导科研工作台时会自动创建或复用示例项目，全程顺畅衔接。
- **Windows 10/11 桌面体验修复**　修复 Windows 10 窗口尖角（并兼容旧版 WebView2）、移除导致 Win10 拖动卡顿的亚克力回退、托盘左键点击改为直接打开主窗口（右键保留快捷面板入口），并隐藏 WebView2 密码框重复显示的小眼睛图标。

## 下载与安装

在 Windows 10 / Windows 11（x64）电脑上，[下载 Windows x64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64.msi)）运行即可；已安装 0.2.0 的 Windows x64 用户也可直接在应用内检查更新。Windows ARM64 与 macOS 0.2.1 安装包会在构建完成后陆续补充至同一发布页。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
