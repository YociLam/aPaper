# aPaper 0.2.0

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ko.md)

aPaper 0.2.0 rebuilds the native desktop workspace from the ground up so reading, literature search, knowledge building, and manuscript writing work together in one connected flow.

## New Features

- **inoDive guided reading.** Read alongside ino directly on the PDF page with synchronized passage marks, section explanations, and voice narration options.
- **Native offline translation & smart projection.** Read papers in side-by-side bilingual layout powered by the native translation engine, with in-reply citations projecting directly onto translated passages.
- **Knowledge 2.0 & interactive timelines.** Organize notes across research domains, link ideas and findings across domains with bidirectional backlinks, explore a global cross-domain knowledge graph, trace idea evolution on multi-timeline views with year, era, and track focus, and capture insights directly from conversations into your knowledge base.
- **Paper Insight.** Generate structured overviews covering the core question, method, key evidence, limitations, quantitative takeaways, and reading path in your chosen language.
- **Academic Roundtable.** Convene multi-role research panels where the host dynamically coordinates multiple rounds of discussion, cross-checks evidence with Deep Literature Search, and synthesizes findings.
- **Deep Literature Search.** Launch multi-source academic searches directly from your questions, roundtable discussions, or knowledge notes to discover papers beyond your local library.
- **Built-in LaTeX Research Workbench.** Edit manuscripts alongside live PDF preview, citation verification, change review, and an integrated TeX engine without external LaTeX setup.
- **Native Windows 10/11 support (x64 & ARM64).** aPaper now ships natively for both standard Intel/AMD x64 PCs and Windows on Arm devices alongside macOS.
- **One-time automatic library migration on macOS.** On first launch of aPaper 0.2.0 on macOS, if a previous library exists under `~/Documents/aPaper`, your papers, folders, tags, and PDF attachments are imported once silently in the background without modifying or deleting the original folder.

## Improvements

- **Significantly lighter download.** Removing legacy translation runtimes and streamlining bundled resources cuts the macOS installer footprint nearly in half while speeding up launch and paper switching.
- **Expanded import & sync workflows.** Import existing collections via PDFs, folders, or Zotero libraries with faster preview and responsive cancellation.
- **Updated announcement center & in-app updater.** Browse categorized release notes and community announcements in-app, with signed update verification built into the new desktop core.

## Upgrade Notes

- **Full-package upgrade.** Because 0.2.0 transitions to the new desktop architecture, delta patches from `0.1.x` are not provided. Existing macOS users can update via the full update package or install the new DMG directly.
- **Account sign-in.** After upgrading from `0.1.x`, please sign in again once if you use an account.

## Download and installation

On an Apple silicon Mac running macOS 14.6 or later, [download the macOS DMG](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper.dmg), open it, and drag aPaper into Applications. To update manually from an earlier version, quit aPaper and replace the installed copy. Your existing library in `~/Documents/aPaper` (if present) will be imported automatically once on first launch of 0.2.0.

On Windows 10 or Windows 11, download the [Windows x64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64-setup.exe) ([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64.msi)) for standard Intel/AMD PCs, or the [Windows ARM64 installer](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64-setup.exe) ([MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64.msi)) for ARM64 PCs, then run the installer. See the [installation guide](https://github.com/YociLam/aPaper/blob/main/INSTALL.md).

## Full changelog

See the [full changelog](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) for the release history.
