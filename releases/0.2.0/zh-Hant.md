# aPaper 0.2.0

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.0/ko.md)

aPaper 0.2.0 全面重構了原生桌面工作空間，讓文獻閱讀、檢索、知識沉澱與論文寫作彼此聯通，一氣呵成。

## 新功能

- **inoDive 原文伴讀**　在 PDF 原文頁面上即時圈畫重點、分段講解，並支援語音伴讀與自訂轉寫服務。
- **原生離線譯文與智慧投影**　全新原生譯文引擎提供雙欄對照閱讀，問答與導師回覆中的引文可直接精準投影至譯文段落。
- **知識庫 2.0 與互動時間線**　按研究領域沉澱卡片與發現，支援任意節點間的跨領域雙向連結、全域知識圖譜、單領域多條時間線切換，以及按年份、階段與泳道聚焦；並支援直接將有價值的對話沉澱至知識庫。
- **論文洞察**　依所選語言產生結構化論文速覽，涵蓋核心問題、方法路徑、關鍵證據、適用邊界、核心數據與推薦閱讀路徑。
- **學術圓桌**　由主持智能體統籌多角色專家展開多輪研討，依目標推進或追加輪次，並可聯動深度文獻檢索補充外部證據。
- **深度文獻檢索**　在問答、學術圓桌與知識庫中直接發起多源文獻檢索，從問題出發發現本地資料庫以外的相關研究。
- **內建 LaTeX 科研工作台**　整合 LaTeX 編輯器、即時 PDF 預覽、變更審閱與內建編譯引擎，無需額外設定即可完成論文撰寫與修訂。
- **全新原生支援 Windows 10/11（x64 與 ARM64）**　除 macOS 外，aPaper 現已正式推出原生 Windows 用戶端，同時提供標準 Intel/AMD（x64）與 ARM64 安裝檔。
- **macOS 舊庫一次性自動遷移**　macOS 版 0.2.0 首次啟動時，若偵測到原先「文件/aPaper」目錄下的舊版文獻庫，將在背景靜默、一次性自動匯入文獻、資料夾、標籤與 PDF 附件，原目錄不會被修改或刪除。

## 體驗改進

- **安裝包大幅瘦身**　移除舊版翻譯執行環境並精簡內建資源，macOS 安裝包體積縮減近半，啟動與文獻切換更加流暢。
- **匯入與遷移最佳化**　支援 PDF、資料夾與 Zotero 文獻庫匯入，提供更快的預覽掃描與即時取消回應。
- **全新公告中心與更新機制**　支援分類瀏覽更新公告與社群動態，並由全新桌面核心提供簽名校驗的應用內更新能力。

## 升級說明

- **完整包升級**　由於 0.2.0 切換至全新桌面架構，0.1.x 升級至 0.2.0 不提供差分補丁。macOS 使用者可透過應用內完整更新包升級，或直接下載下方 DMG 取代安裝。
- **重新登入**　從 0.1.x 升級至 0.2.0 後，如使用帳號功能，請重新登入一次。

## 下載與安裝

在配備 Apple 晶片且執行 macOS 14.6 或更新版本的 Mac 上，[下載 macOS DMG](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper.dmg)，開啟後將 aPaper 拖入「應用程式」。從舊版本手動升級時，請先結束 aPaper 再取代已安裝版本；若原先「文件/aPaper」目錄下有文獻庫，0.2.0 首次啟動時會自動完成一次性匯入。

在 Windows 10/11 電腦上，一般 Intel/AMD 電腦請下載 [Windows x64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-x64.msi)），ARM64 電腦請下載 [Windows ARM64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64-setup.exe)（[MSI](https://github.com/YociLam/aPaper/releases/download/v0.2.0-b1011/aPaper-0.2.0-b1011-windows-arm64.msi)），執行後依提示完成安裝即可。參閱[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新記錄

查看[版本歷程](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
