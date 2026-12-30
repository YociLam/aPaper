# aPaper 0.2.2

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.2/ko.md)

aPaper 0.2.2 根治了 Windows 10 / Windows 11 21H2 文獻匯入與 AI 閱讀失敗（error 32）問題，修復了 Windows 應用程式內更新重複安裝副本的問題（完整保留原磁碟與安裝路徑），並修復科研工作台在 Windows 換行符號下的同步錯誤與系統匣互動細節。

## 體驗改進

- **緊湊二進位差分更新引擎**　將應用程式內更新引擎升級為緊湊二進位差分格式，並強化跨磁碟安裝切換與檔案鎖定回滾機制，讓後續更新更輕量穩健。
- **Windows 系統匣原生風格右鍵選單**　右鍵點擊 Windows 右下角系統匣圖示時，現顯示符合 aPaper 視覺語言與深淺主題的圓角快捷選單。

## 問題修復

- **根治 Windows 10 / Win11 21H2 文獻匯入與 AI 閱讀失敗**　修復新建正式附件/快照資料夾控制碼持有 `DELETE` 權限時，Windows 10（1607–22H2）與 Windows 11 21H2 核心在跨資料夾重新命名階段固定回傳共用衝突（`os error 32`）的缺陷，消除匯入 PDF 後約 0.6 秒回滾失敗與 AI 讀論文快照建立異常。
- **Windows 原地升級並保留原磁碟與資料夾**　從 0.2.0、0.2.1 等舊版本進行應用程式內更新時，現會準確識別並原地覆蓋原有安裝資料夾（無論位於 `C:\`、`D:\aPaper`、`E:\aPaper` 或任意自訂路徑），不再在 `Program Files` 重複安裝第二份副本；目前使用者安裝無需再彈出系統管理員權限提示。
- **科研工作台換行符號與編輯同步修復**　完整保留 Windows CRLF 與混合換行符號，解決「編輯器無法確認目前文字」及儲存/助理傳送錯誤，並強化輸入法組字與錯誤恢復。
- **Windows 系統匣左鍵焦點感知**　左鍵單擊系統匣圖示直接喚起 aPaper 主視窗，僅當主視窗已位於前景時展開快捷面板。

## 下載與安裝

在 macOS 14.6 及以上（Apple silicon）電腦上，[下載 `aPaper.dmg`](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper.dmg) 並將 **aPaper** 拖入**應用程式**即可，已安裝 0.2.0 / 0.2.1 的 macOS 使用者可直接在應用程式內透過輕量差分包更新。在 Windows 10 / Windows 11 上，請依架構下載 [Windows x64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-x64-setup.exe)或 [Windows ARM64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.2-b1013/aPaper-0.2.2-b1013-windows-arm64-setup.exe)執行，既有 0.2.0 / 0.2.1 Windows 使用者亦可直接在應用程式內原地升級。參見[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日誌

檢視[版本歷史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
