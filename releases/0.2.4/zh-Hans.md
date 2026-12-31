# aPaper 0.2.4

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ko.md)

aPaper 0.2.4 紧急修复 Windows 10/11 与 macOS 14.6–15 下文献 PDF 无法绘制的问题，全面大修对话上下文压缩稳定性，上线全新精简版全局 ino 灵动岛与权限授权流程，为工作台字体、语音识别模型与 LaTeX 依赖接入国内镜像加速与 aPaper Cloud 保底机制，并进一步打磨图书库、工作台与设置体验。

## 新增功能

- **全局 ino 灵动岛与隐私授权引导**　设置页收口为单行简洁的「仅 aPaper 内 / 全局陪伴」开关；开启全局陪伴后，ino 灵动岛自动贴合当前聚焦屏幕顶部居中显示（同时支持 macOS 与 Windows），并补齐 macOS 屏幕录制权限引导与 Windows 首次使用授权确认。
- **图书库联网 AI 元数据与简介补全**　结合图书前几页正文与联网检索精准提取元数据与简介；未配置 AI 模型时保持静默无报错。
- **设置页新增「手动添加扩展」入口**　在「设置 › 配置 › 浏览器使用」中新增快捷入口，方便无法访问浏览器应用商店的用户一键准备并加载本地浏览器扩展。

## 体验改进

- **内置依赖国内镜像主源与 Cloud 保底**　工作台可选字体与本地语音识别（Sherpa-ONNX）模型优先直连高速国内镜像源，保留原上游地址并支持 LaTeX 准备阶段系统代理透传，异常时自动回落至 aPaper Cloud 保底。
- **工作台命令与操作记录更克制**　自动折叠已成功的命令执行结果；隐藏已通过重试恢复的失败尝试，且折叠态操作条仅在全部失败时才标红显示「失败」。

## 问题修复

- **PDF 绘制与扫描件/高清插图解码紧急修复**　生产端全面切换至带完整 polyfill 的 legacy 版 PDF.js 与 Workbench 几何 worker，收敛前端构建目标并在 CSP 中仅开放 WebAssembly 解码（`'wasm-unsafe-eval'`，继续严禁 JS `'unsafe-eval'`）。彻底修复旧版 Windows WebView2（< 147）与 macOS 14.6–15 打开文献提示「此页无法绘制。」的问题，同时解决 JBIG2 扫描件与 JPEG2000 插图空白或丢图。
- **对话上下文压缩可靠性大修**　一次修复 6 类确定性压缩失败根因：压缩请求自动降级思考强度并提升输出余量、对超大单轮工具结果做有界裁剪/拆分并收敛在 8 批内、为瞬态网络/限流/超长提供可取消重试、兼容多语言与带编号标题格式并增加 1 次格式纠错重试、不再因已消费的瞬态工具结果锁死压缩区，并在有效降容时保留新检查点。

## 下载与安装

- **Windows 10 / 11（x64）**：[下载 Windows x64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-x64-setup.exe)运行即可。
- **Windows 11（ARM64）**：[下载 Windows ARM64 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-arm64-setup.exe)运行即可。
- **macOS（Apple Silicon，macOS 14.6+）**：[下载 macOS 安装包](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper.dmg)，打开磁盘映像并将 aPaper 拖入「应用程序」。

已安装 0.2.0–0.2.3 的 macOS 与 Windows 用户也可直接在应用内检查更新（原地升级并保留原有安装目录与数据）。参见[安装指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日志

查看[版本历史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
