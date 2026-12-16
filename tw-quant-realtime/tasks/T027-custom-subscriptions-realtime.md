---
github_issue: N/A
title: 自定義訂閱清單 + 即時訂閱收斂（預設 00406A）
type: feat
priority: high
status: done
depends_on:
- T002-sqlite-schema-seed
- T011-sse-stream
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T027 - 自定義訂閱清單 + 即時訂閱收斂

## 目標
即時行情改為訂閱一份**自定義訂閱清單**（可介面增刪），不再訂全宇宙（避免超過 Fugle 免費層每連線 symbol 上限與過量推播）。
預設清單含 **00406A**（首次建立時預設寫入，可增刪）。模組路徑：`internal/store`、`internal/realtime`、`internal/api/subscriptions.go`、`internal/scheduler`、`web/dist`。

## 驗收標準
- [ ] schema 新增 `subscriptions(symbol TEXT PRIMARY KEY, created_at TEXT)`，migration 冪等（`CREATE TABLE IF NOT EXISTS`／`addColumnIfMissing` 同模式）。
- [ ] store：`ListSubscriptions(ctx)`、`AddSubscription(symbol)`、`RemoveSubscription(symbol)`、`ReplaceSubscriptions([])`、`EnsureDefaultSubscriptions(ctx)`（表空時寫入預設 `00406A`，冪等）。
- [ ] realtime `symbolSet()` 改為 **`subscriptions ∪ watchlist`**，並套用 `fugle.subscription_limit`（預設 200）上限；不再包含全 ETF/全 stocks 宇宙。
- [ ] 啟動時（migrate 後）呼叫 `EnsureDefaultSubscriptions`；HTTP server 以 DB 版 `symbolSet()` 取代目前讀全表（`ListETFRefs`）版本。
- [ ] API：`GET /api/subscriptions`、`POST /api/subscriptions {symbol}`（驗證 symbol 存在於 etfs 或可 EnsureAsset）、`DELETE /api/subscriptions/{symbol}`；錯誤碼 400/404 明確。
- [ ] 前端：設定頁 `#/settings` 內嵌或新增 `#/subscriptions` 管理自定義訂閱清單（列出＋新增＋刪除；首次提示預設 `00406A`），連結自 topbar。
- [ ] 預設清單預設定義 **00406A**（作為唯一預設項，使用者可自行增刪其他）。
- [ ] 測試：空表→預設僅 00406A；加/刪/取代正確；`symbolSet = subs ∪ watchlist` 且超上限被截斷；fake provider 斷言 realtime 僅訂閱清單內 symbol；API CRUD／400／404。
- [ ] live：以 .env 啟動，`provider 訂閱標的 count = 清單數（含 00406A）`，SSE 僅收到清單 symbol 快照。

## 備註
- 對應先前檢視 #1（即時訂閱全宇宙超過 Fugle 免費層上限與過量推播）。00406A 為預設訂閱項。
- 上線保護：subscription_limit 需可調；超過上限以「自選優先、再依清單序」截斷。
- ETF 全覽方格改由 REST（T006）＋SSE 快照提供，不需即時全訂；個股全覽/搜尋另見 T031。