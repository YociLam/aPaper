# aPaper 0.2.4

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.4/ko.md)

aPaper 0.2.4 緊急修復 Windows 10/11 與 macOS 14.6–15 下文獻 PDF 無法繪製的問題，全面強化對話上下文壓縮穩定性，推出精簡版全域 ino 靈動島與權限授權流程，為工作台字體、語音辨識模型與 LaTeX 依賴接入高速鏡像與 aPaper Cloud 保底機制，並進一步打磨圖書庫、工作台與設定體驗。

## 新增功能

- **全域 ino 靈動島與隱私授權引導**　設定頁收斂為單行簡潔的「僅 aPaper 內 / 全域陪伴」開關；開啟全域陪伴後，ino 靈動島自動貼合目前聚焦螢幕頂部置中顯示（支援 macOS 與 Windows），並補齊 macOS 螢幕錄製權限與 Windows 首次授權確認。
- **圖書庫聯網 AI 中繼資料與簡介補全**　結合圖書前幾頁內文與聯網檢索精準擷取中繼資料與簡介；未設定 AI 模型時保持靜默無報錯。
- **設定頁新增「手動新增擴充功能」入口**　在「設定 › 配置 › 瀏覽器使用」新增捷徑，方便無法連線商店的使用者直接載入本機瀏覽器擴充功能。

## 體驗改進

- **內建依賴高速鏡像與 Cloud 保底**　工作台字體與本機語音辨識（Sherpa-ONNX）模型優先使用高速鏡像，保留原上游網址並支援 LaTeX 準備階段系統代理透傳，異常時自動回落至 aPaper Cloud 保底。
- **工作台命令與操作紀錄更克制**　自動摺疊成功完成的命令輸出；隱藏已透過重試恢復的失敗嘗試，且摺疊態操作列僅在完全失敗時才標紅顯示「失敗」。

## 問題修復

- **PDF 繪製與掃描件/高畫質插圖解碼緊急修復**　正式版全面切換至含完整 polyfill 的 legacy 版 PDF.js 與 Workbench 幾何 worker，收斂前端建置目標並在 CSP 中僅開放 WebAssembly 解碼（`'wasm-unsafe-eval'`）。徹底修復舊版 Windows WebView2 與 macOS 14.6–15 開啟文獻提示「此頁無法繪製。」的问题，同時解決 JBIG2 掃描件與 JPEG2000 插圖空白或遺漏。
- **對話上下文壓縮可靠性大修**　一次修復 6 類確定性壓縮失敗根因：壓縮自動降級思考強度並提高輸出餘量、有界裁剪與拆分超大工具結果、新增瞬態錯誤與超長重試、放寬多語言與編號標題辨識並支援格式修正重試、不再因已消費的瞬態結果鎖死壓縮區，並保留有效降容檢查點。

## 下載與安裝

- **Windows 10 / 11（x64）**：[下載 Windows x64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-x64-setup.exe)執行即可。
- **Windows 11（ARM64）**：[下載 Windows ARM64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper-0.2.4-b1015-windows-arm64-setup.exe)執行即可。
- **macOS（Apple Silicon，macOS 14.6+）**：[下載 macOS 安裝檔](https://github.com/YociLam/aPaper/releases/download/v0.2.4-b1015/aPaper.dmg)，開啟磁碟映像並將 aPaper 拖入「應用程式」。

已安裝 0.2.0–0.2.3 的 macOS 與 Windows 使用者也可直接在應用程式內檢查更新（原地升級並保留原有安裝目錄與資料）。參見[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日誌

查看[版本歷史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
