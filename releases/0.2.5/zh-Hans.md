# aPaper 0.2.5

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ko.md)

aPaper 0.2.5 全面加固智能体工具与问答可靠性，带来深度代理/梯子容灾调度与断点续传更新，放行 40+ 新增跨学科开放获取出版商的 App 内一键直下 PDF，升级全局搜索（接入每日阅读、修复 arXiv 号检索与 PDF 优先聚合搜索），并深度打磨工作台体验、知识库沉淀卡片交互与全端右键菜单。

## 新增功能

- **全局搜索接入「每日阅读」与 PDF 优先网络检索**　在搜索栏的「网络」前新增「每日阅读」分类并接入「全部」（在每日阅读页面打开搜索时自动优先展示）；修复带空格 arXiv 编号（如 `arXiv 2612.14667`）无法检索的问题；网络来源升级为可直接点击下载打开 PDF 优先的聚合检索，并纳入每日阅读文献包结果。
- **跨学科开放获取期刊应用内直下与大目录筛选**　全面适配最新云端全学科文献库，放行 40 余个开放获取出版商域名（含 Springer Link 多跳与 MDPI 重定向链路）的 App 内直接下载与本地缓存，并优化大规模来源筛选体验。
- **设置 › 网络与代理**　支持实时跟随系统代理与 macOS PAC、系统根证书信任、更新/文献/依赖的自动代理与直连容灾切换，以及应用更新包的 `Range` 断点续传。
- **知识库沉淀卡片「补充要求」与多轮迭代修订**　沉淀卡片底部新增可选「补充要求」输入框（与研讨卡片一致）；当沉淀卡片、研讨卡片或确认卡片等待处理时，可通过「按要求调整」、下方输入框直接发言或待发送队列「引导」反复提出新要求并获得调整后的新卡片，直到点击主按钮才真正开始执行。

## 体验改进

- **工作台构建出最新 PDF 后直接展示**　无论是手动编译还是研究助手触发的构建，生成最新 PDF 后都会立即在预览区打开，不再藏在项目文件夹中。
- **工作台资源下载进度与提示**　工作台拉取 LaTeX（Tectonic）宏包或可选字体时，左上角「任务与通知」实时展示下载进度条与稍候提示。
- **全端与工作台右键菜单图标对齐**　为工作台及应用各处右键菜单补齐语义图标，与文献库保持统一视觉规范，并清理冗余弹层包装。
- **内置托管模型分组默认配置同步**　将客户端内置默认模型分组策略同步至最新云端配置。

## 问题修复

- **智能体稳健性与空白等待状态修复**　修复同一会话中重复调用工具或研讨时前几次频繁失败的问题，消除因静默续步异常导致的「等待你的回答」无内容弹出且无法完成知识库操作的卡死现象。
- **修复运行中带附件引导误报「智能体正忙」**　在智能体运行或卡片等待期间，携带文件、Skills 或长文本触发引导不再被误判忙碌拒绝，而是平滑衔接至下一步继续处理。
- **修复开启代理/梯子时更新与资源下载失败**　解决部分用户在代理环境下网页可访问但 App 内更新包、文献或依赖拉取失败的问题。

## 下载与安装

- **Windows 10 / 11（x64）**：[下载 Windows x64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-x64-setup.exe)运行即可。
- **Windows 11（ARM64）**：[下载 Windows ARM64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-arm64-setup.exe)运行即可。
- **macOS（Apple Silicon，macOS 14.6+）**：[下载 macOS 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper.dmg)，打开磁盘映像并将 aPaper 拖入「应用程序」。

已安装 0.2.0–0.2.4 的 macOS 与 Windows 用户也可直接在应用内检查更新（原地升级并保留原有安装目录与数据）。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
