---
github_issue: N/A
title: SSE 推播串流與前端接線
type: feat
priority: medium
status: done
depends_on:
- T003-fugle-quote-provider
- T007-api-watchlist-alert-engine
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T011 - SSE 推播串流與前端接線

## 目標
建立 SSE 端點，將即時報價與告警事件推播給前端；多分頁只連本機，不打上游。模組路徑：`internal/hub/hub.go`、`internal/api/stream.go`。

## 驗收標準
- [ ] `GET /api/stream?symbols=0050,2330` 建立 SSE，Content-Type `text/event-stream`
- [ ] 訂閱 provider（T003）的 quote 依 symbols 過濾後以 `data: {json}\n\n` 推播，事件型別依序含 quote
- [ ] 告警事件（高/低水位觸發）也經由 SSE 推播（事件型別 alert）
- [ ] hub 維護 client 集合，支援多 client 廣播、斷線清理、心跳註解（heartbeat 註解）
- [ ] 上游快照採用「最新值覆蓋」，慢 client 不阻塞 provider
- [ ] 新連線先送當前快照再進即時串流（重整頁面不留空白）
- [ ] 測試：以 fake provider + 多 client，斷言廣播、斷線清理、心跳發送

## 備註
- 對應 plan.txt §九 SSE、§七 即時
- SSE 單向推報價與告警最輕量，優於 WebSocket
- 前端接線（EventSource）在 T012 起各頁使用