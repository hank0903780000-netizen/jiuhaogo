# 揪好GO（jiuhaogo）— 給 Claude 的專案說明

這份檔案會在每次開新的 Claude Code 工作階段時自動讀入。
不管是從電腦（claude.ai/code、Claude Desktop）還是手機 Claude App 開的，Claude 都會先看懂這份說明，不必每次重新交代。

## 專案是什麼

- 寵物社交與地點探索 App（桃園公園、寵物友善地點、散步活動、配對）
- 產品方向與優先順序：見 `HOT-APP-ROADMAP.md`，新功能要先對照這份文件

## 目錄

| 路徑 | 內容 |
|---|---|
| `app/` | 主程式（純靜態 PWA，不用打包）：`index.html`、`js/*.mjs`、`data/*.json`、`sw.js` |
| `app/config.js` | 只放公開設定（Supabase URL、publishable key）；**絕不放 service_role 或任何密鑰** |
| `ios-app/` | Capacitor 包裝的 iOS 外殼；需要 Mac + Xcode，雲端工作階段無法建置 |
| `supabase/schema.sql` | 資料表、RPC、RLS 權限 |
| `tests/` | Node 內建測試（`node --test tests/`），需要 `@electric-sql/pglite` |
| `vercel.json` | 部署設定：把 `app/` 複製到 `public/app` |

## 本機預覽

```bash
npx serve app        # 或 python3 -m http.server -d app 8080
```

## 工作規則

- 介面文字、commit 說明、回覆一律用**繁體中文**
- 改動要小而完整；改了 `app/sw.js` 快取的檔案時，記得更新快取版本號
- 動到 `supabase/schema.sql` 時，逐條檢查 RLS，不能讓未登入者或非成員讀到私人資料
- 不要把示範帳號、假資料或沒反應的按鈕放進正式版

## 手機／電腦都能接著做的流程

1. 每個工作階段都在自己的 `claude/...` 分支上作業，做完 commit 並 push
2. 要上線時開 Pull Request，在 GitHub（手機 App 或網頁都可以）審核後合併到 `main`
3. 下一個工作階段（不論從哪台裝置開）都會從 GitHub 最新的程式碼開始

## 已知問題

- `tests/database.test.mjs` 會讀取 `supabase/parks.sql`，但目前 repo 裡沒有這個檔案，
  而且 repo 根目錄沒有 `package.json` 來安裝 `@electric-sql/pglite`，所以測試目前跑不起來
