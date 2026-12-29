# aPaper 0.2.1

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ko.md)

aPaper 0.2.1 は、Windows でのあらゆるフォルダ・ドライブからの確実な文献インポート、モデル推論パラメータの互換性、および Windows 10/11 デスクトップ体験の改善に注力したリリースです。

## 改善

- **Windows インストーラーの権限昇格と多言語対応**　NSIS インストーラーで現在ユーザー／全ユーザー向けインストール（`D:\` などへの UAC 昇格対応）を選択でき、システム言語に自動で一致します。
- **失敗理由の明確化**　研究インサイトや翻訳が完了しなかった際、アクティビティと通知に具体的な理由（HTTP 429 クォータ超過など）を表示し、モデル設定へワンクリックで移動できます。
- **メール認証コードの完了アニメーション改善**　認証完了時に 6 つの入力枠が滑らかに一体化し、明るい緑色の完了バーへ遷移します。

## 不具合修正

- **あらゆる場所からの PDF・書籍インポート**　OneDrive やクラウド同期フォルダ、`.lnk` ショートカット、シンボリックリンク、ジャンクション、UNC 共有、外部ストレージから直接コピー取り込み可能になり、出版社による権限制限 PDF や修復可能な XRef の PDF、Windows Defender の一時ロックにも対応しました。
- **Windows ダウンロードの安定化**　デイリーリーディング、オンラインプレビュー、ディープリサーチの保存時に Windows Defender の一時ロックを自動リトライします。
- **モデル推論互換とリーダーのタブ安定化**　Zhipu・Claude・Gemini で推論レベルを有効にした際の `capability_mismatch` を修正し、2 つ目の文献を開いた際に前のタブへ戻る不具合を修正しました。
- **リサーチワークベンチ案内の継続性向上**　inoDive の案内開始時にサンプルプロジェクトを自動作成・再利用します。
- **Windows 10/11 デスクトップ修正**　Windows 10 の角丸復元、ドラッグ時の遅延原因となっていたアクリルフォールバックの削除、トレイ左クリックで直接ウィンドウを開く動作、WebView2 パスワード欄の重複アイコン解消を行いました。

## ダウンロードとインストール

Windows 10 / Windows 11（x64）では [Windows x64 インストーラー](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64.msi)）をダウンロードして実行してください。0.2.0 Windows x64 ユーザーはアプリ内アップデートも利用できます。Windows ARM64 および macOS 0.2.1 パッケージはビルド完了次第、同じリリースへ追加されます。詳しくは[インストールガイド](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)をご覧ください。

## 全変更履歴

リリース履歴は[変更履歴](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)を参照してください。
