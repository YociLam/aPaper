# aPaper 0.2.5

[English](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/en.md) · [简体中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hans.md) · [繁體中文](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/zh-Hant.md) · [日本語](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ja.md) · [한국어](https://github.com/YociLam/aPaper/blob/main/releases/0.2.5/ko.md)

aPaper 0.2.5 全面加固智慧代理工具與問答可靠性，帶來深度代理容錯調度與斷點續傳更新，開放 40+ 新增跨學科開放取用出版商的應用程式內一鍵直下 PDF，升級全域搜尋（接入每日閱讀、修復 arXiv 編號檢索與 PDF 優先聚合搜尋），並深入打磨工作台體驗、知識庫沉澱卡片互動與全端右鍵選單。

## 新增功能

- **全域搜尋接入「每日閱讀」與 PDF 優先網路檢索**　在搜尋列的「網路」前新增「每日閱讀」分類並納入「全部」（於每日閱讀頁開啟搜尋時自動優先顯示）；修復帶空格 arXiv 編號（如 `arXiv 2612.14667`）檢索問題；網路來源升級為 PDF 優先的聚合檢索，並納入每日閱讀文獻包結果。
- **跨學科開放取用期刊應用程式內直下與大目錄篩選**　完整適配最新雲端全學科文獻庫，開放 40 餘個開放取用出版商網域的 App 內直接下載與本機快取，並最佳化大規模來源篩選體驗。
- **設定 › 網路與代理**　支援即時跟隨系統代理與 macOS PAC、信任系統根憑證、更新/文獻/依賴的自動代理與直連容錯切換，以及更新包 `Range` 斷點續傳。
- **知識庫沉澱卡片「補充要求」與多輪迭代修訂**　沉澱卡片底部新增選填「補充要求」輸入框；等待處理期間可透過「按要求調整」、下方輸入框或待發送佇列「引導」反覆提出需求並取得更新後的新卡片，直到點擊主按鈕才正式開始執行。

## 體驗改進

- **工作台建置出最新 PDF 後立即顯示**　手動編譯或研究助手觸發建置完成後，最新 PDF 會立即在預覽區打開。
- **工作台資源下載進度與提示**　下載 LaTeX（Tectonic）套件或選用字型時，左上角「任務與通知」即時顯示進度條與稍候提示。
- **全端與工作台右鍵選單圖示統一**　補齊工作台與各處右鍵選單語意圖示，與文獻庫保持一致。
- **內建託管模型分組預設同步**　同步內建模型分組策略至最新雲端設定。

## 問題修復

- **智慧代理穩定性與空白等待狀態修復**　修復同會話重複呼叫工具或研討時前期頻繁失敗的問題，並消除「等待你的回答」空白卡死與知識庫操作受阻現象。
- **修復執行中攜帶附件引導誤報忙碌**　執行中攜帶檔案、Skills 或長文觸發引導改為平滑銜接下一步，不再誤報「智慧代理正忙」。
- **修復代理環境下更新與資源下載失敗**　解決代理或 VPN 開啟時網頁正常但應用程式內更新與依賴拉取失敗的問題。

## 下載與安裝

- **Windows 10 / 11（x64）**：[下載 Windows x64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-x64-setup.exe)並執行。
- **Windows 11（ARM64）**：[下載 Windows ARM64 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper-0.2.5-b1016-windows-arm64-setup.exe)並執行。
- **macOS（Apple Silicon，macOS 14.6+）**：[下載 macOS 安裝程式](https://github.com/YociLam/aPaper/releases/download/v0.2.5-b1016/aPaper.dmg)，開啟磁碟映像並將 aPaper 拖曳至「應用程式」。

已安裝 0.2.0–0.2.4 的 macOS 與 Windows 使用者也可直接在應用程式內檢查更新（原地升級並保留既有目錄與資料）。參閱[安裝指南](https://github.com/YociLam/aPaper/blob/main/INSTALL.md)。

## 完整更新日誌

查看[版本歷史](https://github.com/YociLam/aPaper/blob/main/CHANGELOG.md)。
