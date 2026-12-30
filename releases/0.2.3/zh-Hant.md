# aPaper 0.2.3

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.3/ko.md)

aPaper 0.2.3 對科研工作台與研究助理進行了全核死鎖徹查與故障隔離重構，大幅強化 Windows 全磁碟路徑與資料夾權限相容性，修復 Dogzee 帳號登入/登出重設非 Dogzee 模型設定的問題，最佳化 inoDive 一鍵填入視覺提示，並在 macOS Apple Silicon、Windows x64 與 Windows ARM64 三端全面啟用緊湊二進位差分更新。

## 體驗改進

- **三端緊湊二進位差分更新**　macOS Apple Silicon、Windows x64 與 Windows ARM64 的 0.2.2 使用者現均可在應用程式內透過輕量二進位差分直接升級，大幅縮減下載體積。
- **inoDive 輕量一鍵填入提示**　在 inoDive 預留提示語末尾加入克制、微透明的右箭頭提示，視覺更和諧自然，輕點即可一鍵填入。

## 問題修復

- **科研工作台與研究助理全核死鎖根治**　編輯器、LaTeX 語法或磁碟異常不再卡死工作台或阻斷傳送訊息，改為限時收斂並將結構化診斷資訊隨訊息直接傳遞給研究助理協助修復。同步補齊 Windows 防毒/索引/同步盤瞬時佔用退避、單條故障記錄獨立恢復、Core 鎖異常自癒、專案外部更名自動重綁、知識庫筆記 CRLF 保真以及介面元件級錯誤邊界。
- **Windows 全磁碟目錄與資料夾權限相容大修**　全面適配跨磁碟機、受限管理員上層目錄、OneDrive 雲端預留位置檔案、`.lnk` 捷徑及被佔用檔案等複雜情境的文獻匯入與資料夾開啟，提供清晰在地化失敗說明與位置恢復引導。
- **Dogzee 登入/登出保留非 Dogzee 自訂模型**　登入或登出 Dogzee 帳號時，不再無差別重設使用者既有的非 Dogzee 模型或推理強度設定。

## 下載與安裝

- **macOS（Apple Silicon，macOS 14.6+）**：[下載 macOS 安裝包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper.dmg)，開啟磁碟映像並將 aPaper 拖入「應用程式」。
- **Windows 10 / 11（x64）**：[下載 Windows x64 安裝包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-x64-setup.exe)執行即可。
- **Windows 11（ARM64）**：[下載 Windows ARM64 安裝包](https://github.com/YociLam/aPaper/releases/download/v0.2.3-b1014/aPaper-0.2.3-b1014-windows-arm64-setup.exe)執行即可。

已安裝 0.2.0–0.2.2 的 macOS 與 Windows 使用者也可直接在應用程式內檢查更新（原地升級並保留原有安裝路徑與資料）。參見[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日誌

查看[版本歷史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
