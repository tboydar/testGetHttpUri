# 用 Angular 讀取網址查詢參數

> **歷史範例**　本專案僅供研究舊版 Angular 路由。相依套件仍有安全警示，請勿公開部署，也不要在查詢字串中放入敏感資料。

這份 2017 年的 Angular 5 練習用兩個網址呈現同一個元件。改變查詢字串，就能觀察 `abc` 與 `def` 在畫面上的變化。

| 本機路徑 | 預期畫面 |
| --- | --- |
| `/?abc=123&def=456` | `abc:123`、`def:456` |
| `/api?abc=red&def=blue` | `abc:red`、`def:blue` |

這裡的 `/api` 是前端路由。從 [路由對照表](src/app/app-routing.module.ts) 可以看到，兩條路徑都指向 [GetUriComponent](src/app/get-uri/get-uri.component.ts)。元件訂閱 `queryParams`，把兩個欄位交給 [頁面範本](src/app/get-uri/get-uri.component.html) 顯示。程式也會輸出網址到主控台，請使用測試值。

## 比較缺少參數、空字串與重複參數

[元件](src/app/get-uri/get-uri.component.ts) 雖然將 `abc` 初始值寫成 `'empty'`，訂閱收到資料時卻會直接以 `params['abc']` 覆寫它。可以用下列網址思考畫面需要保留哪些差異。

| 測試路徑 | 預期資料語意 |
| --- | --- |
| `/?def=blue` | 沒有提供 `abc`，可顯示預設值 |
| `/?abc=&def=blue` | 明確提供空字串，是否接受應由欄位規則決定 |
| `/?abc=red&abc=blue` | 同一個名稱出現兩次，應先決定保留多值或只接受單值 |

如果要延伸這份練習，可用 [Angular ParamMap](https://angular.dev/api/router/ParamMap) 的 `has()` 判斷參數是否存在，用 `getAll()` 讀出所有同名值。這些是延伸設計，原始範例只將欄位交給範本插值。

## 原始環境

[package.json](package.json) 記錄 Angular CLI 1.5.0。若已在隔離環境重建依賴，可用 `npm start` 啟動，將上表路徑接在 `http://localhost:4200` 後。

原始子目錄建置指令為 `ng build --prod --bh /geturltest/`。[.htaccess](.htaccess) 的 `RewriteBase` 使用這個子目錄，但改寫目標仍是根目錄的 `/index.html`，重現時應核對站台路徑。當年的瀏覽器相容設定保留在 [polyfills.ts](src/polyfills.ts)。
