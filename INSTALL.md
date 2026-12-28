# Installation / 安装

## Requirements

- **macOS:** Apple silicon Mac running macOS 14.6 or later.
- **Windows:** Windows 10 or Windows 11 (64-bit x64 or ARM64).

## Install

When installers are available in [Releases](https://github.com/YociLam/aPaper/releases):

### macOS

1. Download **aPaper.dmg**. GitHub's Source code archives are repository snapshots, not the App.
2. Open the disk image and drag aPaper to Applications.
3. Eject the disk image and open aPaper from Applications.

To verify a download, run `shasum -a 256 aPaper.dmg` and compare the result with `SHA256SUMS` for that release. Signing and Apple notarization status are stated in the release notes.

If macOS blocks an explicitly unnotarized release, verify the download and use the per-app **Open Anyway** option in System Settings → Privacy & Security if offered. For a malware or damaged-app warning, contact [support](mailto:contact@apaper.ai).

### Windows

1. Download the setup installer matching your PC architecture: **x64** (`*-windows-x64-setup.exe`, standard Intel/AMD PCs) or **ARM64** (`*-windows-arm64-setup.exe`, Windows on Arm PCs). MSI packages are also provided in the same release.
2. Run the installer and follow the on-screen prompts.
3. To verify a download in PowerShell, run `Get-FileHash <installer-file> -Algorithm SHA256` and compare with `SHA256SUMS`.

If Windows SmartScreen prompts on an unsigned release, verify the SHA-256 checksum first, then click **More info → Run anyway** if you trust the download.

For manual updates, save your work and quit aPaper before replacing or reinstalling it. Keep backups of important research data.

## 中文说明

系统要求：
- **macOS**：Apple 芯片 Mac，要求 macOS 14.6 或更高版本。
- **Windows**：Windows 10 或 Windows 11（x64 或 ARM64）。

### macOS 安装

[Releases](https://github.com/YociLam/aPaper/releases) 提供安装包后，下载 **aPaper.dmg**，打开磁盘映像，将 aPaper 拖到 Applications，推出映像，再启动应用。GitHub 的 Source code 压缩包是仓库快照，不是安装包。

如需校验文件，运行 `shasum -a 256 aPaper.dmg`，与对应版本的 `SHA256SUMS` 比较。对于明确标注为未公证的版本，如 macOS 阻止打开，核对下载后可使用系统设置 → 隐私与安全性中针对单个应用的“仍要打开”。如提示恶意软件或应用损坏，请联系[支持](mailto:contact@apaper.ai)。

### Windows 安装

在 [Releases](https://github.com/YociLam/aPaper/releases) 中选择与电脑架构对应的安装程序：普通 Intel/AMD 电脑请下载 **x64**（`*-windows-x64-setup.exe`），ARM64 电脑请下载 **ARM64**（`*-windows-arm64-setup.exe`）；同一次发布也提供对应的 `.msi` 安装包。双击运行并按提示完成安装即可。

如需校验文件，可在 PowerShell 中运行 `Get-FileHash <安装包文件名> -Algorithm SHA256`，与 `SHA256SUMS` 核对。未签名版本首次运行如遇 Windows SmartScreen 提示，核对哈希无误后可点击「更多信息 → 仍要运行」。

手动更新前，请保存工作并退出应用。重要研究资料请保留备份。
