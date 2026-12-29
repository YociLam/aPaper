# aPaper 0.2.1

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ko.md)

aPaper 0.2.1 focuses on reliable Windows PDF and book importing from any folder or drive, clearer model and task diagnostics, and Windows 10/11 desktop polish.

## Improvements

- **Windows installer elevation & localization.** The Windows NSIS installer now supports choosing per-user or all-users installation (with UAC elevation for drives such as `D:\`) and matches your system language automatically.
- **Actionable task & model failure reasons.** Activity and Notices now explains why Paper Insights or translations did not finish (including HTTP 429 quota exhaustion), grouping shared causes and offering one-click navigation to Model Settings.
- **Refined verification feedback.** Email verification code boxes now fuse smoothly into a brighter green completion bar once verified.

## Bug Fixes

- **Copy-from-anywhere PDF & book import.** Importing now copies readable files from OneDrive and other cloud-synced folders, `.lnk` shortcuts, symbolic links, Windows junctions, network UNC shares, mapped drives, and removable storage, accepts publisher permission-locked PDFs (empty open password) and recoverable XRef PDFs, tolerates transient Windows Defender scan locks during staging, and stabilizes Windows drag-and-drop and picker error reporting.
- **Download resilience on Windows.** Daily Reading, online PDF preview, and Deep Research downloads now retry transient Windows Defender file locks on save and accept recoverable publisher PDFs from the browser companion.
- **Model reasoning compatibility & Reader tab stability.** Fixed `capability_mismatch` errors when thinking levels are enabled on Zhipu (including Coding Plan Anthropic-compatible endpoints), Claude, and Gemini models, and fixed opening a second paper snapping back to the previously active Reader tab.
- **Seamless Research Workbench tour.** inoDive now creates or reuses the sample Research Workbench project automatically before Step 1 so the guided tour continues without interruption.
- **Windows 10/11 desktop polish.** Restored rounded window corners on Windows 10 (with older WebView2 fallback), removed the slow Windows 10 acrylic drag fallback, updated Windows system tray left-click to open aPaper directly (with Quick Panel in the right-click menu), and hid duplicate native WebView2 password reveal icons.

## Download and installation

On Windows 10 or Windows 11 (x64), [download the Windows x64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64-setup.exe) ([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64.msi)) and run it. Existing 0.2.0 Windows x64 users can also update directly in-app. Windows ARM64 and macOS 0.2.1 packages are published to this same release as their builds complete. See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
