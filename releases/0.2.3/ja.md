# aPaper 0.2.3

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ko.md)

aPaper 0.2.3 では、リサーチワークベンチとリサーチアシスタントのデッドロック対策・障害分離を全面刷新し、Windows の全ドライブおよびフォルダ権限互換性を強化、Dogzee アカウントのサインイン・サインアウト時にカスタムモデル設定を保持するよう修正、inoDive の入力ヒントを洗練し、macOS Apple Silicon・Windows x64・Windows ARM64 の全プラットフォームでコンパクトなバイナリ差分更新を有効化しました。

## 改善点

- **全プラットフォームでのバイナリ差分更新**　macOS Apple Silicon、Windows x64、Windows ARM64 の 0.2.2 ユーザーは、アプリ内から軽量なバイナリ差分アップデートで迅速に更新できます。
- **inoDive の軽やかなワンクリック入力ヒント**　プレースホルダ末尾に自然な半透明の右矢印ヒントを追加し、候補プロンプトをワンクリックで入力しやすくしました。

## 不具合修正

- **リサーチワークベンチ＆アシスタントのデッドロック全面解消**　エディタ・LaTeX 構文・ディスク障害によってワークベンチが停止したり送信不能になる問題を解消しました。制限時間内で状態を収束させ、構造化診断情報をアシスタントへ渡して修復を支援します。Windows の一時ファイルロック再試行、レコード単位のクラッシュ復旧分離、ロックの自己回復、外部リネーム後の自動再接続、ナレッジノートの CRLF 保持、UI エラーバウンダリも追加しました。
- **Windows 全ドライブ・フォルダ権限互換性の刷新**　別ドライブ、制限された親フォルダ、OneDrive プレースホルダ、`.lnk` ショートカット、ロック中ファイルからのインポートやライブラリ起動を安定化し、分かりやすいエラー説明とライブラリ復旧ガイドを提供します。
- **Dogzee サインイン/サインアウト時のモデル設定保持**　Dogzee 以外のカスタムモデルや推論強度設定がリセットされないよう修正しました。

## ダウンロードとインストール

- **macOS（Apple Silicon、macOS 14.6+）**：[macOS インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper.dmg)してディスクイメージを開き、aPaper を Applications へドラッグしてください。
- **Windows 10 / 11（x64）**：[Windows x64 インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-x64-setup.exe)して実行してください。
- **Windows 11（ARM64）**：[Windows ARM64 インストーラをダウンロード](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-arm64-setup.exe)して実行してください。

0.2.0〜0.2.2 をご利用の方はアプリ内からそのままアップデートできます。詳細は[インストールガイド](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)をご覧ください。

## 全変更履歴

リリース履歴は[変更履歴](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)をご覧ください。
