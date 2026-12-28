# aPaper 0.2.0

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ko.md)

aPaper 0.2.0 全面重构了原生桌面工作空间，让文献阅读、检索、知识沉淀与论文写作彼此联通，一气呵成。

## 新功能

- **inoDive 原文伴读**　在 PDF 原文页面上实时圈画重点、分段讲解，并支持语音伴读与自定义转写服务。
- **原生离线译文与智能投影**　全新原生译文引擎提供双栏对照阅读，问答与导师回复中的引文可直接精准投影至译文段落。
- **知识库 2.0 与交互时间线**　按研究领域沉淀卡片与发现，支持任意节点间的跨领域双向连接、全域知识图谱、单领域多条时间线切换，以及按年份、阶段与泳道聚焦；并支持直接将有价值的对话沉淀到知识库。
- **论文洞察**　按所选语言生成结构化论文速览，涵盖核心问题、方法路径、关键证据、适用边界、核心数据与推荐阅读路径。
- **学术圆桌**　由主持智能体统筹多角色专家开展多轮研讨，根据目标推进或追加轮次，并可联动深度文献检索补充外部证据。
- **深度文献检索**　在问答、学术圆桌与知识库中直接发起多源文献检索，从问题出发发现本地资料库之外的相关研究。
- **内置 LaTeX 科研工作台**　集成 LaTeX 编辑器、实时 PDF 预览、改动审阅与内置编译引擎，开箱即可完成论文撰写与修改。
- **全新原生支持 Windows 10/11（x64 与 ARM64）**　除 macOS 外，aPaper 现已正式推出原生 Windows 客户端，同时提供标准 Intel/AMD（x64）与 ARM64 安装包。
- **macOS 旧库一次性自动迁移**　macOS 版 0.2.0 首次启动时，若检测到原先「文稿/aPaper」目录下的旧版文献库，将在后台静默、一次性自动导入文献、文件夹、标签与 PDF 附件，原目录不会被修改或删除。

## 体验改进

- **安装包大幅瘦身**　移除旧版翻译运行环境并精简内置资源，macOS 安装包体积缩减近半，启动与文献切换更加流畅。
- **导入与迁移优化**　支持 PDF、文件夹与 Zotero 文献库导入，提供更快的预览扫描与即时取消响应。
- **全新公告中心与更新机制**　支持分类浏览更新公告与社区动态，并由全新桌面核心提供签名校验的应用内更新能力。

## 升级说明

- **完整包升级**　由于 0.2.0 切换至全新桌面架构，0.1.x 升级至 0.2.0 不提供差分补丁。macOS 用户可通过应用内完整更新包升级，或直接下载下方 DMG 替换安装。
- **重新登录**　从 0.1.x 升级至 0.2.0 后，如使用账号功能，请重新登录一次。

## 下载与安装

在搭载 Apple 芯片且运行 macOS 14.6 或更高版本的 Mac 上，[下载 macOS DMG](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper.dmg)，打开后将 aPaper 拖入「应用程序」。从旧版本手动升级时，请先退出 aPaper 再替换已安装版本；若原先「文稿/aPaper」目录下有文献库，0.2.0 首次启动时会自动完成一次性导入。

在 Windows 10/11 电脑上，普通 Intel/AMD 电脑请下载 [Windows x64 安装程序](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64.msi)），ARM64 电脑请下载 [Windows ARM64 安装程序](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64.msi)），运行后按提示安装即可。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
