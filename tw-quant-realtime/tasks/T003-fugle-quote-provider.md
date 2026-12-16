---
github_issue: N/A
title: Fugle 行情 Provider（REST/WS）與 MarketProvider 介面
type: feat
priority: high
status: done
depends_on:
- T001-go-backend-skeleton
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T003 - Fugle 行情 Provider（REST/WS）與 MarketProvider 介面

## 目標
定義 `MarketProvider` 抽象介面與資料模型，並實作 Fugle REST（分 K/快照）與 WebSocket（即時報價）。模組路徑：`internal/market`（interface 與型別）、`internal/market/fugle.go`（實作）。

## 驗收標準
- [ ] 型別 `MarketQuote`（symbol/name/type/price/open/high/low/prev_close/tick_volume/total_volume/is_simtrade/ts）、`IntradayBar`、`AssetType`
- [ ] `MarketProvider` 介面：`Name() string`、`FetchIntradayBars(ctx, symbol) ([]IntradayBar, error)`、`Subscribe(ctx, symbols, out chan<- MarketQuote) error`
- [ ] Fugle REST：以 `fugle.api_key` 抓個股/ETF 分 K，回傳 `[]IntradayBar`
- [ ] Fugle WebSocket：`Subscribe` 開啟連線、heartbeat、斷線 exponential backoff 重連；事件轉 `MarketQuote` 送入 `out`
- [ ] 試撮（盤前 08:30–09:00、盤後 13:25–13:30）標記 `is_simtrade=true`
- [ ] `Subscribe` 的讀 loop 採「最新值覆蓋/非阻塞投遞」，避免下游慢時阻塞上游
- [ ] 單元測試以 fake provider 驗證介面契約；指出切換 Shioaji 時的 sidecar 只需再實作同名介面

## 備註
- Fugle 底層為 JSON over WS/REST，Go 可用 `coder/websocket` 或 `gorilla/websocket` 直連，無需官方 SDK
- 日後 Shioaji 改為 Python Sidecar 吐相同 JSON，本介面不動
- 無 Fugle key 時應可啟動（provider 為 no-op 或 log 警告），不阻塞其他任務