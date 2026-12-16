---
github_issue: N/A
title: 測試與錯誤處理整合
type: test
priority: high
status: done
depends_on:
- T015-frontend-detail-institutional-dividend
- T017-frontend-telegram-settings
- T018-night-batch-scheduler
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T019 - 測試與錯誤處理整合

## 目標
補齊決策性測試與整體錯誤處理，確保全鏈路可靠。以 `go test` + 手動 e2e checklist 驗證。

## 驗收標準
- [ ] 告警引擎（T007）測試：穿越高低水位、cooldown、enabled 過濾、負面輸入（low>=high）
- [ ] importer（T009/T010）測試：進出偵測、年化殖利率彙總具體數值、壞輸入跳過
- [ ] tagger（T005）測試：疊加標籤、留白、manual 不被覆蓋
- [ ] listing sync（T004）測試：新上市/30天/下市翻號
- [ ] SSE（T011）測試：廣播、斷線清理、快照初始化
- [ ] API 整合測試：以暫存 DB 起 server，跑主要 endpoint
- [ ] 錯誤處理規範：上游網路失敗、DB 鎖、畸形 JSON 皆有明確 log 與非 200，不 panic
- [ ] 手動 e2e checklist（README 引用）：開啟首頁→進分類方格→進詳情→設水位→模擬觸發→收到 Telegram

## 備註
- 對應 plan.txt §十一 T019
- 品質門檻：`go vet` / `go test ./...` 全綠
- 前端驗證以手動 checklist 為主（無自動化框架）