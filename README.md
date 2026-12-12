# 用 Angular 讀取網址查詢參數

> **歷史範例**　本專案僅供研究舊版 Angular 路由。相依套件仍有安全警示，請勿公開部署，也不要在查詢字串中放入敏感資料。

這份 2017 年的 Angular 5 練習用兩個網址呈現同一個元件。改變查詢字串，就能觀察 `abc` 與 `def` 在畫面上的變化。

| 本機路徑 | 預期畫面 |
| --- | --- |
| `/?abc=123&def=456` | `abc:123`、`def:456` |
| `/api?abc=red&def=blue` | `abc:red`、`def:blue` |

這裡的 `/api` 是前端路由。從 [路由對照表](src/app/app-routing.module.ts) 可以看到，兩條路徑都指向 [GetUriComponent](src/app/get-uri/get-uri.component.ts)。元件訂閱 `queryParams`，把兩個欄位交給 [頁面範本](src/app/get-uri/get-uri.component.html) 顯示。程式也會輸出網址到主控台，請使用測試值。

## 原始環境

[package.json](package.json) 記錄 Angular CLI 1.5.0。若已在隔離環境重建依賴，可用 `npm start` 啟動，將上表路徑接在 `http://localhost:4200` 後。

原始子目錄建置指令為 `ng build --prod --bh /geturltest/`。[.htaccess](.htaccess) 的 `RewriteBase` 使用這個子目錄，但改寫目標仍是根目錄的 `/index.html`，重現時應核對站台路徑。當年的瀏覽器相容設定保留在 [polyfills.ts](src/polyfills.ts)。
