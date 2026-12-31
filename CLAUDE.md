# CLAUDE.md — The Lab（GitHub Pages 靜態站）

`Lance1102/the-lab`，分支 `main`，網址 `https://lance1102.github.io/the-lab/`。
一頁一個主題的互動教學與工具頁（產品驗證、安規試驗、無人機、AI 協作），全部是自包含的靜態 HTML，沒有建置流程。
繼承全域規則（UTF-8 無 BOM、程式碼與終端禁 emoji、封存不刪除、push 前先問），本檔只寫本 repo 特有的事。

## 結構

| 位置 | 放什麼 |
|---|---|
| `compliance/` | 法規、標示與認證準備（BSMI、RoHS、品名標示、能源效率、水類產品）；`references/` 放參考 PDF 與圖檔，`bsmi-guide-files/` 放範本 |
| `safety-testing/` | 安規試驗（IEC 60335、PCB 針焰、突波、防火門、UL 9540A）；`UL9540A-2026/` 放影片與 3D 模擬 |
| `drones/` | 無人機安規、資安、儀器清單、簡報；`diagrams/` 是兩個 Dashboard 共用的示意圖 |
| `ai-and-learning/` | AI 協作方法、進修課程 |
| `tools/` | 自製工具的說明頁（`doc88_crewler/`：Doc88 瀏覽器擴充的安裝頁與 `extension.zip`） |
| `creative/` | 創意與動畫（跨年煙火〈第 2027 盞燈〉；單檔由外部專案建置後複製進來，不在這裡手改） |
| `policies/` | 對外政策文件（OrbitFlow 隱私權政策） |
| 根目錄 | `README.md`、`README.html`（卡片首頁）、`INDEX.md`、`index.html`（導向 README.html）、`404.html`、`.nojekyll`、`LICENSE` |

**根目錄只放上表列的檔案，不放任何主題頁或轉址頁**（使用者要求）。舊網址全靠 `404.html` 的對照表導向新位置。

## 新增或修改一頁時

1. 依主題放進對應資料夾；新主題才開新資料夾（ASCII 小寫、連字號）。檔名沿用既有風格即可，但一旦公開就不要改名。
2. 頁面要的圖片、影片、範本放在該頁旁邊的子資料夾，用**相對路徑**引用；不要寫死 `https://lance1102.github.io/the-lab/...` 或 `raw.githubusercontent.com` 的完整網址（搬家時會斷）。
3. 同步三處清單，內容要一致：
   - `README.md`：展示用，分類段落裡加一個 `###` 項目（標題連結、標籤／版本、說明）。
   - `README.html`：同分類加一張卡片（主題底圖、標籤、說明）。
   - `INDEX.md`：表格加一列（分類、標題、路徑、類型、版本／日期）。
4. `CHANGELOG.md` 加一筆，推送後建同名的 GitHub Release（tag `vYYYY.MM.DD`，說明取該筆內容；見 CHANGELOG 開頭）。

## 搬移或改名既有頁面時

- 已公開的網址可能被分享出去，**一定要留轉址**：把「舊路徑 → 新路徑」加進 `404.html` 的 `MAP`（key 用未編碼的原始路徑，從站台根算起，不含 `/the-lab/`）。HTML、PDF、圖片都用這個方法；**不在舊路徑放轉址頁**，避免根目錄又堆滿檔案。
  - 原理：GitHub Pages 找不到檔案時回傳 `404.html`，頁首的腳本查表後立刻 `location.replace` 到新址，網址的 `?` 與 `#` 會保留。
  - 舊的整個資料夾網址（例：`doc88_crewler/`、`doc88_crewler`）也要各加一筆。
- 搜尋整個 repo 有沒有頁面用完整網址指向舊路徑，一併改掉。

## 使用者訂下的需求與設計慣例（2026-11-29 多輪討論）

**首頁**
- `README.html` 是網站首頁（根網址經 `index.html` 導過去）。
  - 開頭仿 GitHub repo 的 README 標頭列：左邊「README」分頁（書本圖示、作用中底線）與「MIT license」分頁（連 `LICENSE`），右邊是編輯鉛筆（連 GitHub 編輯 `README.md`）與目錄清單圖示。
  - 每個連結做成**水晶卡片**：毛玻璃半透明面板，背後是**符合該頁主題的底圖**（內嵌 SVG 自繪，依分類配色）。卡片上有標籤、版本／日期、標題、說明與延伸頁連結。
  - 分類、標題、說明要和 `README.md`、`INDEX.md` 一致。
  - 頁面上所有連結（卡片、延伸頁、參考文件、標頭列、頁尾）一律 `target="_blank" rel="noopener"` 新開分頁；只有頁內錨點（`#分類`、目錄）留在原頁。
- `README.md` 給 GitHub repo 頁面看，要用豐富的 Markdown 元素：置中標頭與徽章、分類導覽表、mermaid 心智圖、每頁標籤與版本、`<details>` 摺疊延伸頁、`> [!TIP]`／`> [!NOTE]` 提示框、資料夾結構、回到頂端連結。連結用完整的 Pages 網址，點了直接開線上頁面。
- 標題與說明要重新修飾成好懂的一句話，不要只重複檔名。

**頁面**
- 有版本的頁面，標題、首頁卡片與清單都**帶版本號與日期**（例：Doc88 全能下載助手 v1.2.0 · 2026-11-29）。
- 操作說明**不用截圖與外部影片**：
  - 圖文步驟改用內嵌 SVG／HTML 畫的示意圖，加游標點擊、目標外框、編號標籤的動畫。
  - 功能示範影片改成可互動的動畫：分段、可暫停、可上一段／下一段、可點段落跳轉、捲進畫面才播。
  - 列印時顯示每段的最終畫面，外加文字說明。
- 示意圖只畫通用的假介面：**不放真實的已安裝擴充、書籤、網址列或任何個人資訊**。
- **動效一律開啟**：不寫用 `prefers-reduced-motion` 關掉動畫的 CSS（全域規則）。
- 外連資源越少越好；新內容用內嵌 SVG，不用 emoji 當圖示。
- 手機版不能出現撐高或跳動：動畫區在不同狀態下高度要固定，浮出的提示要疊在上面，不要把版面往下推。

**網址**
- 使用者曾把根目錄的網址分享給別人，**舊網址必須持續有效**。做法見下一節「搬移或改名既有頁面時」。
- 已知限制：用 `raw.githubusercontent.com/...` 分享的檔案網址無法轉址，搬了就會失效；`404.html` 轉址只在 GitHub Pages 上有效，本機 `python -m http.server` 不會用它。

**流程**
- 本地工作副本在 `P:\__CodingBase__\AI_Develop_WorkSpace\__Web_and_Browser\the-lab`。
- 改完先自己看過桌機、手機、列印的截圖，再給使用者確認；**使用者點頭才 commit 與 push**。
- push 後等 Pages 建置完，到線上網址驗證：頁面、下載檔、舊網址轉址都要試。

## 驗證

- 用本機 HTTP 伺服器（repo 根目錄 `python -m http.server`）開頁面，相對連結才會正確；`file://` 下 404 導向不會動作。
- 交付型 HTML 依全域 GWR-1：桌機、手機、列印三態都看過，console 零錯誤。
- 推上 GitHub 後等 Pages 建置完（`gh api repos/Lance1102/the-lab/pages/builds/latest`），再到線上網址確認。

## 注意

- 這是公開 repo：不要放客戶資料、內部文件、個人資訊或有版權疑慮的內容（例如下載的書籍）。
- `.gitattributes` 把 `CLAUDE.md`、`INDEX.md`、`CHANGELOG.md` 設為 `export-ignore`：檔案仍在 repo，但 Release 附的 Source code 壓縮檔不含它們。新增維護用檔案時一併加進去。
- 有 `.nojekyll`，GitHub 不會跑 Jekyll；`README.md` 只在 GitHub repo 頁面顯示，網站首頁是 `README.html`。
- 修改既有 HTML 時保留它原本的行尾（有些檔是 CRLF）；`sed -i` 會把 CRLF 變 LF，改用 Edit 工具或以 `newline=''` 讀寫。
