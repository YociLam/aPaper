# aPaper 0.2.1

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.1/ko.md)

aPaper 0.2.1 重點修復 Windows 文獻/書籍跨路徑匯入、模型思考參數相容性與 Windows 10/11 桌面體驗，並提供更明確的失敗原因提示。

## 體驗改進

- **Windows 安裝程式支援提權與系統語言符合**　NSIS 安裝精靈現可選擇為目前使用者或所有使用者安裝（相容 `D:\` 等需管理員權限的路徑），並自動符合系統語言。
- **任務與模型失敗原因明確提示**　研究洞察或譯文未完成時，「任務與通知」會直接顯示原因（含 HTTP 429 額度用盡），合併相同原因並支援一鍵前往模型設定。
- **信箱驗證碼融合動效最佳化**　驗證碼通過後，六個輸入框會自然順暢地融合為清亮綠色的通過狀態列。

## 問題修復

- **任意來源複製匯入文獻與書籍**　支援從 OneDrive/雲端同步資料夾、`.lnk` 捷徑、符號連結、目錄聯接、網路 UNC 共用、對應磁碟與外接儲存直接複製入庫；相容無開啟密碼的出版商權限限制 PDF 與可復原 XRef 的 PDF；對 Windows Defender 即時掃描鎖定自動重試，並修復 Windows 拖曳與檔案選擇器錯誤回報。
- **Windows 下載儲存更穩定**　每日閱讀、線上預覽與深度檢索儲存時自動重試 Windows Defender 暫時鎖定衝突，瀏覽器伴侶同步相容出版商權限限制 PDF。
- **模型思考相容與閱讀器分頁修復**　修復智譜、Claude、Gemini 開啟思考強度時出現 `capability_mismatch` 的問題，並修復已有分頁時開啟第二篇文獻彈回舊分頁的問題。
- **科研工作台引導不中斷**　inoDive 引導科研工作台時會自動建立或重複使用範例專案，流程不中斷。
- **Windows 10/11 桌面體驗修復**　修復 Windows 10 視窗尖角（含舊版 WebView2 相容）、移除造成 Win10 拖曳卡頓的壓克力回退、系統匣左鍵點擊改為直接開啟主視窗（右鍵保留快捷面板入口），並隱藏 WebView2 密碼欄重複的小眼睛圖示。

## 下載與安裝

在 Windows 10 / Windows 11（x64）電腦上，[下載 Windows x64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.1-b1012/aPaper-0.2.1-b1012-windows-x64.msi)）執行即可；已安裝 0.2.0 的 Windows x64 使用者也可直接在應用程式內檢查更新。Windows ARM64 與 macOS 0.2.1 安裝包會在建置完成後陸續補齊至同一發佈頁。參閱[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日誌

檢視[版本歷史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
