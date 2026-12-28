# aPaper 0.2.0

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ko.md)

aPaper 0.2.0 はネイティブデスクトップ環境を刷新し、論文の精読、文献検索、知識整理、原稿執筆をひとつの流れでつなげます。

## 新機能

- **inoDive ガイド読書**　PDF 原文上で重要箇所をマークしながら段階的に解説し、音声読み上げやカスタム文字起こし設定にも対応します。
- **ネイティブ・オフライン対訳と引用投影**　新しいネイティブ翻訳エンジンによる見開き対訳を提供し、回答内の引用から該当する訳文へそのまま移動できます。
- **ナレッジベース 2.0 とインタラクティブタイムライン**　研究領域ごとにノートや発見を整理し、領域をまたぐ双方向リンクと全体知識グラフで関連を可視化します。1 つの領域に複数のタイムラインを作成・切り替えでき、年・時代・トラック単位のフォーカスや会話からの直接蓄積にも対応します。
- **論文インサイト**　選択した言語で、核心的な課題、手法、主要な根拠、適用範囲、定量結果、推奨読書ルートを構造化して要約します。
- **学術ラウンドテーブル**　進行役エージェントが複数の専門視点による多段階ディスカッションを統括し、必要に応じてディープ文献検索で外部根拠を補います。
- **ディープ文献検索**　質問、ラウンドテーブル、ナレッジベースから複数の学術ソースを横断検索し、手元のライブラリにない関連研究を発見できます。
- **LaTeX コンパイル内蔵リサーチワークベンチ**　LaTeX エディタ、リアルタイム PDF プレビュー、変更レビュー、内蔵コンパイラを備え、外部環境を構築せずに論文を執筆できます。
- **Windows 10/11（x64・ARM64）ネイティブ対応**　macOS に加え、Intel/AMD（x64）および ARM64 向けのネイティブ Windows 版インストーラを提供します。
- **macOS 既存ライブラリの自動移行（初回のみ）**　macOS 版 0.2.0 の初回起動時に `~/Documents/aPaper` に既存のライブラリが見つかった場合、論文・フォルダ・タグ・PDF 添付ファイルをバックグラウンドで一度だけ自動的に読み込みます。元のフォルダは変更・削除されません。

## 改善

- **インストーラの大幅軽量化**　旧翻訳ランタイムを撤去し内蔵リソースを最適化したことで、macOS インストーラ容量を約半分に削減し、起動と論文切り替えを高速化しました。
- **取り込み・移行の改善**　PDF・フォルダ・Zotero ライブラリの取り込みを強化し、高速なプレビューと即時のキャンセルに対応しました。
- **お知らせセンターとアプリ内更新**　カテゴリ別のお知らせ閲覧に対応し、新しいデスクトップ基盤による署名検証付きアップデートを備えました。

## アップグレード時の注意

- **完全版パッケージでの更新**　0.2.0 は新しいデスクトップ基盤への移行となるため、0.1.x からの差分パッチは提供されません。アプリ内の完全版アップデート、または下記の DMG から更新してください。
- **再ログイン**　0.1.x からの移行後、アカウント機能をご利用の場合は一度再ログインしてください。

## ダウンロードとインストール

macOS 14.6 以降の Apple シリコン搭載 Mac で [macOS 用 DMG をダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper.dmg)し、開いて aPaper を「アプリケーション」にドラッグします。旧版から手動で更新する場合は aPaper を終了してから置き換えてください。`~/Documents/aPaper` に既存ライブラリがある場合、0.2.0 初回起動時に一度だけ自動移行されます。

Windows 10/11 では、一般的な Intel/AMD PC 向けに [Windows x64 インストーラ](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64.msi)）、ARM64 PC 向けに [Windows ARM64 インストーラ](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64.msi)）をダウンロードして実行してください。[インストールガイド](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)も参照してください。

## 変更履歴

[すべての変更履歴](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)を確認できます。
