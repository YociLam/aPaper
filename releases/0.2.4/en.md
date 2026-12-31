# aPaper 0.2.4

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ko.md)

aPaper 0.2.4 delivers an urgent fix for PDF rendering on Windows 10/11 WebView2 and macOS 14.6–15, hardens conversation context compaction, introduces the streamlined global inoDive floating island and privacy consent flows, adds fast domestic mirrors and aPaper Cloud fallback for runtime dependencies, and refines Book Library, Research Workbench, and Settings.

## New Features

- **Global inoDive floating island & consent flows.** Streamlined Settings to a single calm range switch (`In aPaper only` / `Global companion`). In global mode, ino's floating island anchors cleanly to the top center of the active display on both macOS and Windows, paired with macOS screen-recording permission guidance and Windows one-time in-app consent.
- **Web-grounded Book Library metadata.** Automatically enriches book introductions and metadata from opening pages and web search when an AI model is configured, staying silent and error-free when no AI model is bound.
- **Manual browser extension setup in Settings.** Added a dedicated Manual Setup button in Settings › Configuration › Browser Use so users without store access can directly prepare and load the unpacked browser companion.

## Improvements

- **Runtime dependency mirrors & fallback.** Prioritized fast domestic mirrors for Workbench optional fonts and local Sherpa-ONNX ASR models, preserved upstream URLs with system proxy pass-through for LaTeX Tectonic preparation, and added automatic fallback to aPaper Cloud releases.
- **Calmer Research Workbench activity & command display.** Automatically folds successful Workbench command runs, hides recovered retry failures from agent activity lists, and reserves red failed headers on collapsed activity rows strictly for complete failures.

## Bug Fixes

- **PDF rendering & JBIG2/JPEG2000 decoding fix.** Switched production PDF.js and the Workbench geometry worker to the legacy polyfilled build, constrained Vite build targets, and enabled `'wasm-unsafe-eval'` in Tauri CSP (while continuing to block JS `'unsafe-eval'`). Resolves blank pages (“This page could not be rendered.”) on Windows 10/11 WebView2 < 147 and macOS 14.6–15 as well as blank or dropped JBIG2 scanned pages and JPEG2000 figures.
- **Context compaction reliability overhaul.** Eliminated six deterministic compaction failure modes: lowered compaction reasoning effort with increased output headroom, bounded and split oversized historical tool units within the eight-batch budget, added transient retry and overflow backoff, expanded multilingual checkpoint heading normalization with one-shot format recovery, stopped already-answered transient tool results from locking the retained tail, and preserved strictly smaller checkpoints under pressure.

## Download and installation

- **Windows 10 / 11 (x64):** [download the Windows x64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-x64-setup.exe) and run it.
- **Windows 11 (ARM64):** [download the Windows ARM64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-arm64-setup.exe) and run it.
- **macOS (Apple Silicon, macOS 14.6+):** [download the macOS installer](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper.dmg), open the disk image, and drag aPaper to Applications.

Existing 0.2.0–0.2.3 users on macOS and Windows can also update directly in-app (keeping their existing installation folder and data). See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
