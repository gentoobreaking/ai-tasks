---
github_issue: N/A
title: REST API — watchlist 與監控水位告警引擎
type: feat
priority: high
status: done
depends_on:
- T003-fugle-quote-provider
- T006-api-assets-categories
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T007 - REST API — watchlist 與監控水位告警引擎

## 目標
提供自選股 CRUD 與高低監控水位，並實作告警引擎（比對即時價觸發）。模組路徑：`internal/api/watchlist.go`、`internal/alert/engine.go`。

## 驗收標準
- [ ] `GET /api/watchlist`、`POST /api/watchlist`、`PUT /api/watchlist/:symbol`、`DELETE /api/watchlist/:symbol`，欄位 high_price/low_price/enabled/cooldown_min/note
- [ ] 新增/編輯時驗證：low_price < high_price，否則 400
- [ ] 告警引擎訂閱即時 quote，比對 `price >= high_price`（觸發 high）或 `price <= low_price`（觸發 low）
- [ ] 觸發即寫入 `alert_logs`（symbol/trigger/price/fired_at/tg_status）
- [ ] cooldown：同 symbol 同方向在 cooldown_min 內不重複觸發（比對 last_alert_at）
- [ ] 引擎僅對 `enabled=1` 的自選股作用
- [ ] 測試：模擬 quote 穿越高低水位，斷言各觸發一次且冷卻內第二次不觸發；負面測試 low>=high 請求被拒
- [ ] 單一通知路徑：同一事件僅由本引擎觸發一次，無其他重複路徑

## 備註
- 對應 plan.txt §二 watchlist、§四監控水位
- 告警引擎實際送 Telegram 由 T008 透過介面注入，避免此任務直接依賴網路
- 依賴 T003 provider；無即時資料時引擎應可啟動不 panic