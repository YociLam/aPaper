# aPaper 0.2.4

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ko.md)

aPaper 0.2.4 は、Windows 10/11 WebView2 および macOS 14.6–15 における PDF 描画不具合を緊急修正し、会話コンテキスト圧縮の信頼性を全面強化、グローバル ino フローティングアイランドと権限案内、ランタイム依存の高速ミラーと aPaper Cloud フォールバック、図書ライブラリ・ワークベンチ・設定の改善をお届けします。

## 新機能

- **グローバル ino フローティングアイランドと権限フロー**　設定を 1 行のシンプルな切替に整理しました。グローバルモードでは macOS / Windows のアクティブディスプレイ上部中央に自然に配置され、macOS 画面収録権限と Windows 同意フローを備えています。
- **Web 連携による図書ライブラリメタデータ補完**　AI 設定時に冒頭ページと Web 検索から正確な書誌情報と概要を補完し、未設定時は静かに動作します。
- **設定画面にブラウザ拡張「手動セットアップ」を追加**　ストアへアクセスできない環境でも、設定 › 構成 › ブラウザ利用からローカル拡張を直接読み込めます。

## 改善点

- **ランタイム依存の高速ミラーと自動フォールバック**　ワークベンチフォントとローカル Sherpa-ONNX 音声モデルで高速ミラーを優先し、公式 URL と LaTeX 準備時のプロキシ透過を維持しつつ aPaper Cloud への自動フォールバックを追加しました。
- **ワークベンチ操作表示の洗練**　成功したコマンド実行を自動的に折りたたみ、再試行で回復したエラーを非表示にし、折りたたみ時の赤色エラー表示を完全失敗のみに限定しました。

## 不具合修正

- **PDF 描画および JBIG2 / JPEG2000 デコード修正**　本番用 PDF.js とワークベンチ用ワーカーをレガシー polyfill ビルドへ移行し、CSP で `'wasm-unsafe-eval'` のみを許可しました。旧版 Windows WebView2（147 未満）や macOS 14.6–15 の白紙描画エラーと、JBIG2 スキャンページ・JPEG2000 図版の欠落を解消します。
- **コンテキスト圧縮の信頼性全面強化**　推論モデルの出力上限超過、大きなツール結果による予算超過、見出し検証の厳格化、一時的通信エラー、既消費ツール結果によるロックなど 6 つの失敗要因を解消しました。

## ダウンロードとインストール

- **Windows 10 / 11（x64）**：[Windows x64 インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-x64-setup.exe)して実行してください。
- **Windows 11（ARM64）**：[Windows ARM64 インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-arm64-setup.exe)して実行してください。
- **macOS（Apple Silicon、macOS 14.6 以降）**：[macOS インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper.dmg)し、ディスクイメージを開いて aPaper をアプリケーションへドラッグしてください。

既存の 0.2.0–0.2.3 ユーザーはアプリ内からそのままアップデートできます（インストール先とデータは保持されます）。詳しくは[インストールガイド](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)をご覧ください。

## 全変更履歴

リリース履歴は[変更履歴](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)をご参照ください。
