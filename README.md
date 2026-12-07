# Jacfit Knowledge Base Client

使用原生 HTML、CSS、JavaScript 與 Firebase Authentication 的知識庫前端，提供 AI 問答與文件閱讀。
兩頁共用登入狀態；問答頁在目前登入期間保留最近四輪成功對話，登出後清除對話脈絡。

## 快速開始

### 1. 確認環境與所需套件

需要 Node.js 22+ 與 npm。在終端機確認版本：

```powershell
node --version
npm --version
```

以下套件已宣告在 `package.json`，實際安裝版本由 `package-lock.json` 鎖定。
執行下一步的 `npm ci` 即可一起安裝，**不需要逐一安裝或全域安裝**。

| 類別 | 套件 | 宣告版本 | 用途 |
| --- | --- | --- | --- |
| 執行相依套件 | `markdown-it` | `14.3.3` | 解析 Markdown 文件 |
| 執行相依套件 | `dompurify` | `3.4.17` | 清理渲染內容中的不安全標記 |
| 執行相依套件 | `highlight.js` | `11.11.1` | 程式碼語法上色 |
| 執行相依套件 | `mermaid` | `11.17.2` | 渲染支援的流程圖 |
| 開發相依套件 | `esbuild` | `0.25.12` | 打包 Reader 與測試程式；執行 build 必須安裝 |
| 開發相依套件 | `@playwright/test` | `1.58.2` | 執行瀏覽器回歸測試 |

`katex` 是間接相依套件，透過 `overrides` 固定為 `0.18.2`，同樣由 npm 自動安裝。
Firebase SDK 由 `www.gstatic.com` 載入，不在 npm 套件清單內；正式登入與讀取文件需要網路及有效帳號。
瀏覽器測試另需安裝 Google Chrome，平常閱讀文件不需執行測試。

### 2. 安裝並建置

先進入此 Repository 根目錄，確認目前資料夾內有 `package.json` 與 `package-lock.json`，依序執行：

```powershell
npm ci --include=dev --ignore-scripts
npm run build
npm run preview
```

每一步成功後再執行下一步：

- `npm ci` 依鎖定版本重新安裝套件，會重建既有的 `node_modules/`。首次下載需要網路。
- `--include=dev` 確保安裝 `esbuild` 等開發相依套件，即使環境設有 `NODE_ENV=production` 或 `omit=dev`。
- `--ignore-scripts` 不執行套件安裝生命週期腳本；明確執行的 `npm run build` 仍會運作。請保留平台所需的 optional dependencies。
- build 成功後會顯示 `Reader built locally: reader/assets/reader.js`；打包結果不納入 Git，也不會部署網站或後端。
- Preview 啟動後請保留終端機執行，結束時按 `Ctrl+C`。

首次取得專案或 `package-lock.json` 更新後，請重新安裝；Reader 程式更新後請重新 build。

### 3. 開啟與閱讀

| 頁面 | 本機網址 |
| --- | --- |
| AI 問答與登入 | <http://127.0.0.1:31337/> |
| 文件閱讀 | <http://127.0.0.1:31337/reader.html> |

先在問答頁登入，再點「文件閱讀」。入口在同一個分頁導航，可使用瀏覽器上一頁／下一頁。
未指定文件時，Reader 在登入與清單驗證完成後開啟知識庫根目錄的 `README.md`；若不存在，請從清單選擇文件。
此處的預設文件來自知識庫 API，與本機這份專案 README 不同。

不要直接以 `file://` 開啟 HTML，否則無法正常載入 Firebase 設定與模組。
Preview 只監聽本機 `127.0.0.1`，僅供本機開發使用。

## 常見問題

### build 顯示 `Cannot find package 'esbuild'`

表示建置腳本找不到本機的 `esbuild`。常見原因是跳過安裝、安裝失敗，或安裝時省略開發相依套件。
`npm run build` 不會自動安裝套件；只複製程式或 clone Repository 也不會取得 `node_modules/`。

在專案根目錄重新執行：

```powershell
npm ci --include=dev --ignore-scripts
npm ls esbuild --include=dev --depth=0
npm run build
```

套件檢查應列出 `esbuild@0.25.12`；檢查時也加上 `--include=dev`，避免 `omit=dev` 隱藏已安裝的開發套件。
若安裝指令失敗，請先處理該步的錯誤，再執行 build；不要只重跑 build。
若仍缺少套件，可用下列指令檢查是否省略了開發或平台相依套件：

```powershell
npm config get omit
$env:NODE_ENV
```

請保留完整的安裝錯誤訊息供排查，不需要先改動 `package.json` 或刪除 lockfile。

### Preview 顯示 `EADDRINUSE`／連接埠被占用

預設使用 `31337`，可能與 VS Code Live Server 衝突。可改用其他連接埠：

```powershell
npm run preview -- 31339
```

接著開啟 <http://127.0.0.1:31339/> 或 <http://127.0.0.1:31339/reader.html>。
若使用其他靜態伺服器，仍須先 build；本專案 Preview 的公開檔案限制不會自動套用到其他伺服器。

### 頁面能開啟，但無法登入或讀取文件

- 尚未登入：由「返回 AI 問答」登入後再開啟文件閱讀。
- `401`／`403`：確認帳號狀態與公司文件權限；登入成功不代表具備文件存取權。
- Firebase 設定或網域錯誤：依下節核對設定，尤其是實際使用的 `127.0.0.1` 或 `localhost`。
- 單檔載入失敗：使用「重新載入文件」；`429` 時需等待伺服器冷卻時間。

## Firebase 與後端設定

使用既有公司環境閱讀文件時，先核對既有設定；本機安裝與 build 不需要重新部署後端。
建立或維護環境時，確認以下項目：

1. Firebase Console 的 Authentication > Sign-in method 已啟用 Email/Password。
2. Authentication > Settings > Authorized domains 已加入正式網站網域及實際使用的本機主機名稱（`127.0.0.1`／`localhost`）。
3. `config/firebaseConfig.json` 的 `projectId` 與問答後端 `knowledgeBaseAgent` 所在的 Firebase 專案相同；問答頁使用 `us-central1` 區域。
4. 問答後端已部署，且 Functions 的 `GEMINI_API_KEY` secret 已設定。
5. Reader 的文件 API 目前固定指向 `source-c3817` 專案，定義於 `reader/document-api.js`；更換 Firebase 設定檔不會自動切換文件 API。

Firebase Web API key 是用戶端識別設定，不是 Admin SDK 私密金鑰。
請勿在此專案加入 Firebase Admin 憑證、服務帳戶私鑰或後端 secret。
本 Repository 不含文件 Cloud Function 原始碼；公司 Membership、文件 ACL 與撤權必須由後端驗證。

## 測試

先完成套件安裝，並確認 Google Chrome 已安裝（Playwright 使用 `channel: 'chrome'`）：

```powershell
npm test
```

`npm test` 會 build、執行 Node 單元測試、建立測試專用 bundle，再跑 Chrome 回歸測試，不需另跑一次 build。
只執行 Node 單元測試可用 `npm run test:unit`。
測試獨占 `127.0.0.1:31338`，與手動 Preview 分開，不沿用其他 checkout 的伺服器；若被占用，請先釋放該埠。
測試使用合成 Firebase／Function 回應，不需真實帳號，也不呼叫正式服務。
測試結果與報告輸出到 `test-results/`、`playwright-report/`，不納入 Git。

## 文件閱讀器技術說明

### 文件 API、導覽與權限

`reader.html` 沿用 Q&A 的 Firebase Authentication；問答頁的「文件閱讀」入口在同一個 Tab 導航，保留瀏覽器 History，可使用上一頁／下一頁返回。未登入時不呼叫私人文件 API，請由「返回 AI 問答」登入。登入只證明身分，公司 Membership／文件 ACL 必須由後端驗證。

Reader 先 GET `https://us-central1-source-c3817.cloudfunctions.net/getKnowledgeBaseFiles?includeContent=false`，建立可收合的資料夾清單；未指定文件時，登入與清單驗證完成後預設載入根目錄 `README.md`，其他文件選取後才 GET `https://us-central1-source-c3817.cloudfunctions.net/getKnowledgeBaseFile`。URLSearchParams 編碼 Metadata Map 的完整 `path`；成功回應採使用者確認的 `{ file: { path, bytes, updated, content } }`，檢查回傳路徑與選取項目完全相同，再交給既有 Markdown／DOMPurify／Mermaid Renderer。正文不再全量下載，也沒有 Bulk Fallback；不直接取得 GCS Object 或 Signed URL。

Reader 不顯示或請求 `AGENTS.md`、`analysis-reprt`／`analysis-report`（含 `.md` 與同名資料夾下文件）、`00_AI檢索地圖與回答規則.md`；名稱比對不分英文字母大小寫，套用到所有資料夾。這些項目先從 Metadata Map 排除，直接網址與相對連結也無法載入；此呈現規則不取代後端權限檢查。根目錄 `README.md` 不存在時保留清單選擇，空清單則顯示 Empty；不改開子資料夾 README。預設文件以 `replaceState` 更新同一筆 History，已指定的文件與 Fragment 不被覆蓋。

`analysis-report-ai/` 整個資料夾及所有下層文件也完全排除，不建立資料夾導覽或請求正文；即使位於其他資料夾內、使用不同英文大小寫，或透過 Reader 直接網址／相對連結存取，同樣不渲染。

### 請求、重試與快取

兩頁共用 `firebase-auth.js` 與 SDK Persistence。請求使用 `user.getIdToken()`、Bearer Header、`cache: "no-store"` 與禁止 Redirect。總操作期限維持 30 秒，每次嘗試最多 10 秒，涵蓋 Token、Headers、Body；最多兩次自動重試。只有 Network／Timeout／429／502／503／504 會重試，採 250–500 ms、500–1000 ms 指數退避與 Jitter，且不早於有效 Retry-After。退避可取消並受總期限限制。其他 HTTP、Schema／大小錯誤、使用者取消與身分切換不自動重試。跨來源 Retry-After 需由後端 Expose-Headers 暴露。

一般單檔失敗保留 Sidebar，提供「重新載入文件」；載入中仍能導覽或取消，不需刷新整頁。401／403 清空私人清單與 Cache，顯示重新登入／無權限訊息。429 的手動重試按鈕會等待伺服器冷卻時間。Markdown 解析前讓出主執行緒，Mermaid 延後處理而不阻擋文字。上方顯示完整資料夾／文件路徑（省略 `.md`），「重新整理文件清單」在同一列右側；更新時間使用 Asia/Taipei，格式為 `YYYY-MM-DD HH:mm:ss`，來源只有分鐘時保留 `HH:mm`。不顯示載入診斷或 bytes。

正文只留在目前 Auth Session 的逐檔記憶體 Cache，TTL 五分鐘，命中不延長期限；上限 20 Entries／4 MiB 估計 UTF-16 記憶體（正文、路徑與固定 Entry 預算）。相同文件 Single-flight，一位等待者離開只取消自己的訂閱，最後一位離開才取消共用請求。Metadata Refresh 先隱藏舊內容，成功後只恢復 `updated`／`bytes` 相符且未過期的 Entry。失敗 Promise 不保留。登出、換帳號、401／403、Pagehide／BFCache 清理與背景回前景的期限核對保留。前端無法即時收回已取得或複製的內容，Cache 不能替代 Server-side Authorization。

### 內容限制與導覽連結

API 驗證最多 1000 份文件、單檔宣告／UTF-8 大小 600,000 bytes、既有 Renderer 的 150,000 字元上限；Metadata 串流上限 32 MiB，單檔 JSON 串流上限 1 MiB（含 JSON Escaping 空間）。不合法 Schema、重複路徑、Traversal、無效 Unicode／UTF-8 或缺少正文會拒絕。Cache-Control 明確不含 `no-store` 時拒絕顯示；標頭缺少時顯示待核對警告。Cache-Control 是 CORS Safelisted Header，與 Retry-After 不同。實際公司資料大小與成功回應標頭仍待合法 Session 核對。

完整 `path` 保留大小寫與 Unicode 作為暫時 Document ID，相對連結只能指向可信 Metadata Map。`?source=knowledge&doc=...#...` 保留跨文件、Heading、Back／Forward 與 Refresh；重新命名或搬移會讓舊連結失效。合成範例保留於 `reader.html?doc=guide.md`、`?doc=safety.md` 與既有連結範例書籤；正式文件即使名為 `guide.md` 也以 `source=knowledge` 區別。只有根目錄 `README.md` 作為未指定文件時的預設內容，子資料夾 README 仍以完整路徑導航。

### 正式環境驗證狀態

單檔成功回應格式曾由使用者提供實際欄位確認，尚未以有效登入狀態獨立驗證完整成功流程。
本 Repository 不含該 Cloud Function Source；公司 Membership／Document ACL、撤權、GCS 保護與成功回應的 Cache／CORS／效能仍待驗證。
匿名 GET 401 與預檢 204 不代表完整授權驗收；模擬測試效能不代表正式環境改善證明。

### 內容呈現與 Preview 保護

Mermaid 僅接受保守子集：`flowchart`／`graph` 加方向、純文字矩形節點、`-->`、單行 `accTitle`／`accDescr`、行註解；可用換行或分號分隔。
來源樣式、click、class、init／config、HTML、未知圖型與未支援語法均拒絕，保留原因、相鄰文字替代與原始圖碼。
來源政策先於 Mermaid Parser／Host DOM；仍保留 strict、SVG Sanitization、無權限 Sandbox 與 CSP。
此有限語法與測試語料不構成任意網路 Markdown 的安全保證。

Preview 使用明確的公開檔案 Allowlist、解析後的實體路徑核對；不提供工作樹、node_modules 或測試原始碼。
只有 Playwright 的明確 `--test` 模式允許單一測試 bundle。手動 Preview 預設不提供該 bundle；這項保護不適用於其他 Live Server。
Preview 僅供本機開發，不能作為 Production Server。

TOC 以最後一個跨越閱讀線的 H2／H3 為 current；首個 H2 之前無 current。捲動只更新呈現，不修改 URL、History 或焦點。
文件開頭的平面 Frontmatter 會顯示為「文件資訊（文件自述）」欄位表格，包含中文欄名、文字值與路徑／對象清單；狀態不推論為已驗證。
支援 `---` 包住的文字欄位、帶引號的文字陣列與 `-` 清單，以及以 `title:` 開頭的相同欄位區塊。
複雜 YAML、重複欄位或格式錯誤保留原本的安全 Markdown 呈現，不執行其中的 HTML／連結，也不新增 YAML 套件。
手機「瀏覽文件與章節」預設收合；Escape 關閉並回到開關，選章節則回到正文標題。
圖表預設 100% 適合寬度；放大後在圖內捲動或用方向鍵平移。「展開圖表」使用同一個 iframe，Escape／關閉後回到原按鈕。

## 開發與維護

`styles/tokens.css` 是兩頁共用的顏色、Radius、字型、Sidebar 寬度、Control Height 與 Focus Ring；
`styles/brand.css` 統一品牌元件的 SVG 尺寸、字體層級、間距與 Mobile 比例。
原始 SVG 以 `index.html` 為準，Reader 保留相同路徑，Regression Test 核對兩份標記以防偏離。
`styles.css` 保留聊天版面，`reader/reader.css` 保留文章、TOC、Code／Table Overflow 與 Mermaid 版面。
支援 `moveBefore()` 的瀏覽器以原生移動保留 Expanded Diagram 的 iframe Document；其他瀏覽器沿用 srcdoc Reload，安全限制相同。

原始 Mermaid 來源政策、Preview 路徑大小寫與 TOC 的回歸案例保留於 `tests/known-issues.spec.js`，已移除預期失敗標記。

未新增遠端字型；實際字體依系統安裝的 Font Stack 回退，測試另檢查 Chrome 的 Platform Fonts。

### 編輯與提交規格

根目錄 `.editorconfig` 統一 UTF-8、LF、Tab 縮排（4 字元寬）、檔尾換行與移除行尾空白。
Markdown 使用 2 空白縮排並保留行尾空白，避免改變清單與強制換行語意；不另設定行寬限制。
`.gitattributes` 將 Git 的文字檔案簽出統一為 LF，避免 Windows 的 `core.autocrlf` 覆寫設定。
請使用支援 EditorConfig 的編輯器或擴充套件；此設定不會自動格式化整個 Repository，
也不負責 JavaScript 引號、分號或程式邏輯檢查。

`node_modules/`、`reader/assets/`、`tests/assets/`、`test-results/`、`playwright-report/` 皆為本機產物，不提交 Git。審核暫存、私人文件與 Obsidian 筆記也不納入 Repository。提交規範見 `AGENTS.md`。
