# aPaper 0.2.2

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ko.md)

aPaper 0.2.2 fixes the Windows 10 / Windows 11 21H2 PDF import and AI paper reading failure (error 32), fixes Windows in-place upgrading (keeping your existing drive and folder without creating a duplicate installation), stabilizes Research Workbench editing on Windows line endings, and polishes the Windows system tray.

## Improvements

- **Compact binary delta engine.** Upgraded the in-app updater to compact binary deltas and hardened cross-drive staging and rollback so future updates are significantly smaller and safer.
- **Native Windows tray quick-action menu.** Right-clicking the Windows system tray icon now opens a clean, rounded, aPaper-styled menu that respects your theme and focus state.

## Bug Fixes

- **Windows 10 & Windows 11 21H2 PDF import and AI reading fix.** Fixed a Windows kernel sharing violation (`ERROR_SHARING_VIOLATION` / error 32) caused by holding `DELETE` access on newly created attachment and snapshot directories during staging-to-library rename, which caused PDF imports and AI paper reading to roll back after ~0.6 s on Windows 10 and Windows 11 21H2.
- **In-place Windows updates on your original drive.** Updating from an earlier version (including 0.2.0 and 0.2.1) now replaces your existing installation in place on its original drive and folder (`C:\`, `D:\aPaper`, `E:\aPaper`, or any custom path) instead of installing a second copy in `Program Files`, and per-user installations no longer trigger an unnecessary administrator prompt.
- **Research Workbench line endings & handoff stability.** Preserves Windows CRLF and mixed line endings without editor snapshot mismatches, fixes `Expected 1-256 actual replacement ranges` save/assistant errors, and hardens IME composition and recovery handoffs.
- **Focus-aware Windows tray left-click.** Left-clicking the tray icon now brings aPaper straight to the foreground, opening the Quick Companion only when the main window is already active in front.

## Download and installation

On macOS 14.6 or later (Apple silicon), [download `aPaper.dmg`](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper.dmg), open it, and drag **aPaper** to **Applications**; existing 0.2.0 and 0.2.1 macOS users can update directly in-app with a compact delta patch. On Windows 10 or Windows 11, download the installer for [Windows x64](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-x64-setup.exe) or [Windows ARM64](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-arm64-setup.exe) and run it (existing 0.2.0 and 0.2.1 Windows users can also update directly in-app in their original installation folder). See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
