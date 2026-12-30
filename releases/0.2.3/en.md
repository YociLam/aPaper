# aPaper 0.2.3

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ko.md)

aPaper 0.2.3 completes a full liveness and fault-isolation overhaul for Research Workbench and Research Assistant, overhauls Windows all-drive and folder-permission compatibility, preserves custom models across Dogzee sign-in and sign-out, refines the inoDive inline fill cue, and delivers compact binary delta updates across macOS Apple Silicon, Windows x64, and Windows ARM64.

## Improvements

- **Compact binary delta updates across all platforms.** Existing 0.2.2 users on macOS Apple Silicon, Windows x64, and Windows ARM64 can now update in-app via compact binary deltas instead of downloading full installers.
- **Refined inoDive inline fill cue.** Added a lightweight, semi-transparent right-arrow affordance at the trailing edge of the inoDive placeholder prompt so suggested prompts can be filled cleanly with one click.

## Bug Fixes

- **Research Workbench & Assistant deadlock overhaul.** Editor, LaTeX syntax, or filesystem errors no longer lock up Research Workbench or block sending messages to Research Assistant. Turn preparation now finishes within bounded timeouts and passes structured diagnostics straight to the Assistant so it can help resolve issues. Also added Windows transient antivirus/index/sync-lock backoff, per-record crash recovery isolation, poison-resilient Core locks, automatic reconnection when a project folder is renamed externally, CRLF preservation in Knowledge notes, and component-level UI error boundaries.
- **Windows all-drive & folder-permission compatibility.** Overhauled Windows path, permission, and import handling across custom drives, restricted parent folders, OneDrive cloud placeholders, `.lnk` shortcuts, and locked files, with clear localized failure explanations, library-location recovery guidance, and Knowledge Base "Add to Library" parity.
- **Preserve custom models across Dogzee sign-in and sign-out.** Signing in or signing out of a Dogzee account no longer overwrites or resets non-Dogzee model configurations or reasoning-effort settings.

## Download and installation

- **macOS (Apple Silicon, macOS 14.6+):** [download the macOS installer](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper.dmg), open the disk image, and drag aPaper to Applications.
- **Windows 10 / 11 (x64):** [download the Windows x64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-x64-setup.exe) and run it.
- **Windows 11 (ARM64):** [download the Windows ARM64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-arm64-setup.exe) and run it.

Existing 0.2.0–0.2.2 users on macOS and Windows can also update directly in-app (keeping their existing installation folder and data). See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
