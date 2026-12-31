# CHANGELOG

本檔記錄 The Lab 的結構與首頁變動。個別頁面內容的修改記在該頁自己的版本號，這裡只記「加了哪頁、搬了哪頁、首頁怎麼變」。

格式：日期倒序，每筆用「新增／變更／搬移／移除」分類。
每一筆對應一個 GitHub Release：標題列寫 `vYYYY.MM.DD`（同一天第二次發布加 `.1`、`.2`），tag 與 Release 名稱相同，Release 說明就是該筆內容。

## v2027.01.01 — 新增跨年煙火動畫〈第 2027 盞燈〉（2027-01-01）

### 新增
- 新分類「創意與動畫」（`creative/`）。
- `creative/new-year-2027-fireworks.html`：〈第 2027 盞燈：揮別 2026 的跨年煙火〉v1.0。three.js 即時運算的煙火與無人機夜空秀，分十章、全長 3 分 10 秒，含配樂；22 種花型可在「自己放煙火」模式點選施放。單檔、不連外部資源。

### 變更
- `README.md`、`README.html`、`INDEX.md` 加入新分類與卡片，頁數改為 31。

## v2026.11.29.1 — Doc88 全能下載助手 v1.3.0（2026-11-29）

### 變更
- Doc88 全能下載助手頁升到 v1.3.0：
  - `extension.zip` 換成 v1.3.0（缺頁卡片與自動重試、跳頁、標題列說明圖標與內建互動示範、工具介面不再捲動）。
  - 「版本更新」新增 v1.3.0 一節；標題、分享預覽、下載鈕與頁尾的版本號同步。
  - 互動示範裡的工具視窗複本換成新標題列（品牌圖標、名稱與版本分兩列、說明圖標）與並排按鈕。
- `README.md`、`README.html`、`INDEX.md` 的版本同步為 v1.3.0。

## v2026.11.29 — 依主題分資料夾、首頁重做（2026-11-29）

### 搬移
- 根目錄的頁面與附件依主題搬進資料夾：`compliance/`、`compliance/references/`、`safety-testing/`、`drones/`、`ai-and-learning/`。
- 對外頁面一併歸位：`doc88_crewler/` → `tools/doc88_crewler/`，`PRIVACY_POLICY.html` → `policies/PRIVACY_POLICY.html`。
- 附屬資料夾跟著主頁面走：`bsmi-guide-files/`、`UL9540A-2026/`、`diagrams/`。

### 新增
- `README.html`：卡片式首頁，GitHub README 樣式標頭，每個連結一張主題底圖的水晶卡片。
- `index.html`：網站根網址導向 `README.html`。
- `404.html`：舊網址對照表，所有搬走的頁面、PDF、圖片與舊資料夾網址都自動導向新位置，讓已分享出去的連結繼續有效；根目錄不留轉址頁。頁面樣式與 README.html 一致（同款標頭列、毛玻璃卡片、淺／深色模式），顯示找不到的網址並提供回首頁與分類入口。
- `.nojekyll`：關閉 Jekyll，避免 `README.md` 被轉成與 `README.html` 同名的頁面。
- `INDEX.md`（完整檔案清單）、`CLAUDE.md`（維護規則）、本檔。
- `.gitattributes`：`CLAUDE.md`、`INDEX.md`、`CHANGELOG.md` 不放進 Release 的 Source code 壓縮檔（仍在 repo 內）。
- 原本沒列在首頁的 9 頁補上：Calm-Dashboard、Surge、drones、AI 協作除錯流程 ×2、精準提問力 ×2、無人機儀器清單查核 ×2。

### 變更
- `README.md` 改寫：分類導覽表、心智圖、每頁標籤與版本、延伸頁面摺疊、資料夾結構說明。
- `README.html` 所有連結改為新開分頁（頁內錨點除外）。
- 頁面內寫死的完整網址改成新路徑（通風扇認證準備引導、UL 9540A 互動教學）。
- Doc88 全能下載助手 v1.2.0 頁：
  - YouTube 影片換成五段互動示範。
  - 圖文步驟改成手繪示意動畫，不再用截圖。
  - 移除「減少動態」時關閉動效的 CSS。
