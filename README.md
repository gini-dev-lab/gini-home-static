# GINI 首頁靜態部署檔

此倉庫保存已建置的首頁靜態資源，供 Flutter App 的 WebView 或靜態網站伺服器使用。它不包含 Flutter App、網頁原始碼、原專案 Git 歷史、案場 API 網址、登入憑證或真實營運資料。

網頁在 App 中透過 `FlutterBridge` 向 Flutter 取得資料並回傳操作；實際 API 主機及授權由 App 和後端處理。直接在瀏覽器開啟時使用 `demo-data/` 的空白範例，可透過 Demo 面板模擬資料；這些不是實際案場資訊，畫面的狀態文字也不代表真實工況。

## 檔案結構

- `index.html`、`_expo/`、`fonts/`、`favicon.ico`：可部署的靜態頁面及資源。
- `layouts/`：兩份不含實際案場資訊的首頁版型範例，可依案場新增或調整。
- `menus/menu.json`：所有專案共用的原生選單預設。
- `menus/projects/EXAMPLE.json`：虛構的專案選單範例，可複製並以實際專案名稱命名。
- `demo-data/`：只供瀏覽器預覽的空值範例，不提供給 App 作為營運資料。
- `THIRD_PARTY_NOTICES.md`、`THIRD_PARTY_LICENSES/`：建置時使用的第三方授權資訊。
- `.nojekyll`：讓 GitHub Pages 正常提供底線開頭的 `_expo/` 資料夾。

## 預覽與部署

在此資料夾啟動靜態 HTTP 伺服器：

```bash
python3 -m http.server 8080
```

開啟 `http://localhost:8080/?site=site_001`，或將靜態檔複製到 HTTPS 網站、S3 加 CDN、GitHub Pages 等服務。支援部署在網址子目錄，網址以 `/` 結尾，例如 `https://example.com/home/?site=site_001`；請一併保留 `_expo/`、`fonts/`、`layouts/` 和 `demo-data/` 的相對位置。

可將公開版型與 App 真實資料分開管理：此倉庫中的 `layouts/` 僅為範例，修改前請確認公開內容；App 實際資料由後端授權並透過 Bridge 回傳。`site` 只能選版型，不能作為資料授權或案場隔離機制。

## 不同專案的選單

新版 PVMS App 建立 Home 時，先以登入的專案名稱讀取 `menus/projects/<專案名稱>.json`；沒有此檔、檔案無效或無法載入時，改讀 `menus/menu.json`；兩者都不可用才使用打包在 App 的內建選單。例如 `HONGLONG` 對應 `menus/projects/HONGLONG.json`。檔名區分大小寫，只接受英數、底線及連字號；其他名稱直接使用共用選單。

專案檔是完整選單，不會和共用選單合併。可複製共用版並調整項目與排序；`projects/EXAMPLE.json` 是只顯示少數項目的虛構範例。未列出登出時 App 會補回。選單項目仍由 App 依現有角色、案場例外及功能開關過濾，不能藉 JSON 授予權限、指定任意原生路由或新增 App 不認識的功能 ID。

`type: native` 對應 App 已支援的原生操作；`type: webview` 需填寫與 App 首頁相同 HTTPS 來源的 `web_url`。不要放 Token、帳號、個資或實際營運資料，此倉庫為公開倉庫。選單路徑方案需要含對應程式的新版 App；舊版 App 不會因這裡出現檔案而自動啟用。

## 更新與限制

這是編譯後的 JavaScript 靜態部署品，不是原始碼；要修改頁面功能，請在來源專案修改、建置並重新整理部署品。JS 雖經壓縮，內容與 Bridge 訊息仍可被檢視。網址、程式與 JSON 均不得放入 Token、密碼或個資。

Flutter 現行版本要求可信 HTTPS 來源與 Bridge v1；本機備援另由 App 打包。要使用新的線上版本仍需部署並在 App 設定其網址。GitHub Pages 的首頁與範例版型已做瀏覽器檢查；iPhone／Android 實機、正式 API 與 S3 部署尚未驗證。
