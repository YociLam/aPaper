# aPaper 0.2.2

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ko.md)

aPaper 0.2.2 では、Windows 10 / Windows 11 21H2 での PDF インポートおよび AI 読解失敗（error 32）を根治し、Windows アプリ内更新時の重複インストール問題を修正（元のドライブとフォルダを維持）、リサーチワークベンチの改行同期エラーと Windows システムトレイの操作性を改善しました。

## 改善

- **コンパクトなバイナリ差分エンジン**　アプリ内アップデーターをコンパクトなバイナリ差分形式へ刷新し、ドライブをまたぐ更新処理とロールバックの信頼性を強化しました。
- **aPaper ネイティブ調の Windows トレイ右クリックメニュー**　システムトレイアイコンの右クリックメニューを、テーマと角丸デザインに統一されたクイックアクションメニューへ刷新しました。

## バグ修正

- **Windows 10 / Win11 21H2 の PDF インポートおよび AI 読解失敗を根治**　新規作成した添付・スナップショットフォルダのハンドルが `DELETE` 権限を保持していたことで、Windows 10（1607–22H2）および Windows 11 21H2 カーネルがリネーム時に常に共有違反（`os error 32`）を返し約 0.6 秒でロールバックしていた致命的な互換性不具合を修正しました。
- **元のドライブ・フォルダでのインプレース更新**　0.2.0 や 0.2.1 からのアプリ内更新時に、`Program Files` へ重複コピーを作成せず、元のインストール先（`C:\`、`D:\aPaper`、`E:\aPaper`、カスタムパスなど）をそのまま上書き更新します。ユーザー単位のインストールでは不要な管理者プロンプトも表示されません。
- **リサーチワークベンチの改行保持と同期修正**　Windows の CRLF や混在改行を保持し、エディタスナップショット不一致や保存／アシスタント送信時の置換範囲エラーを解消するとともに、IME 変換と復旧ハンドオフを強化しました。
- **フォーカス連動のトレイ左クリック**　トレイアイコンの左クリックで aPaper 本体を前面表示し、すでに前面にある場合のみクイックパネルを開きます。

## ダウンロードとインストール

macOS 14.6 以降（Apple シリコン）では、[`aPaper.dmg`](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper.dmg) をダウンロードして **aPaper** を **アプリケーション** へドラッグしてください（既存の 0.2.0 / 0.2.1 ユーザーは軽量な差分パッチでアプリ内更新できます）。Windows 10 / Windows 11 では、[Windows x64 インストーラー](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-x64-setup.exe)または [Windows ARM64 インストーラー](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-arm64-setup.exe)を実行してください（既存の 0.2.0 / 0.2.1 Windows ユーザーも元のフォルダへアプリ内更新できます）。詳しくは[インストールガイド](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)をご覧ください。

## 変更履歴

すべての変更履歴は [CHANGELOG.md](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md) をご覧ください。
