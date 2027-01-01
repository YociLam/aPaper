# aPaper 0.2.5

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ko.md)

aPaper 0.2.5 strengthens agent execution and inquiry reliability, introduces a live proxy-aware network scheduler with resumable update downloads, enables direct in-app PDF downloads across newly added cross-disciplinary open-access publishers, upgrades global search with Daily Reading and arXiv ID lookup, and refines Research Workbench, Knowledge Distillation cards, and context menus.

## New Features

- **Daily Reading in Global Search & PDF-first Web Search.** Added a dedicated **Daily Reading** scope ahead of Web (included in All and automatically prioritized while browsing Daily Reading), fixed space-separated arXiv ID lookups (such as `arXiv 2612.14667`), and upgraded Web search to PDF-first federated lookup combining cached Daily Reading literature packs with academic APIs.
- **Cross-disciplinary open-access PDF support & catalog filters.** Expanded verified in-app PDF download support to 40+ open-access publisher hosts (including multi-hop Springer Link and MDPI redirects) matching the latest Daily Reading catalog expansion, along with refined large-catalog source filters.
- **Settings › Network & Proxy.** Added live system proxy and macOS PAC awareness, automatic proxy-to-direct failover across updates, paper downloads, and Workbench dependencies, OS root-certificate trust, and resumable `Range` update downloads.
- **Iterative card revision & optional Knowledge requirements.** Added an optional **Additional requirements** field at the bottom of the Knowledge Distillation card; while any Knowledge, Discussion, or Confirmation card waits, you can refine it repeatedly via **Revise card**, the composer, or queued **Guide** messages until you start the task.

## Improvements

- **Immediate PDF preview after Workbench builds.** Newly built PDFs in Research Workbench now open directly in the preview pane for both manual and Assistant-triggered builds instead of staying tucked away in the project folder.
- **Live Workbench resource download progress.** Downloading LaTeX (Tectonic) packages or optional Workbench fonts now reports live progress bars and status notices in the top-left **Tasks & Notifications** indicator.
- **Unified context menu icons across the app.** Aligned Research Workbench and app-wide context menus with the Library's semantic icon treatment and cleaned up redundant portal wrappers.
- **Up-to-date managed model group defaults.** Synchronized the bundled model-group policy defaults with the latest cloud configuration.

## Bug Fixes

- **Agent reliability & silent recovery.** Fixed repeated-invocation tool and discussion failures in the same session, eliminated empty "Waiting for your answer" stalls when an inquiry continuation failed silently, and improved recovery across turns.
- **Unblocked mid-run guidance with attachments.** Sending guidance carrying files, Skills, or longer text while an agent reply is active now continues seamlessly at the next safe step instead of returning a false "Agent is busy" error.
- **Proxy and VPN download failures.** Fixed in-app update and resource downloads failing when a local proxy or VPN was active even while browser downloads succeeded.

## Download and installation

- **Windows 10 / 11 (x64):** [download the Windows x64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-x64-setup.exe) and run it.
- **Windows 11 (ARM64):** [download the Windows ARM64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-arm64-setup.exe) and run it.
- **macOS (Apple Silicon, macOS 14.6+):** [download the macOS installer](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper.dmg), open the disk image, and drag aPaper to Applications.

Existing 0.2.0–0.2.4 users on macOS and Windows can also update directly in-app (keeping their existing installation folder and data). See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
