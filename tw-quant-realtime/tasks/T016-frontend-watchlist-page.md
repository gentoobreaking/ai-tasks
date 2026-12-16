---
github_issue: N/A
title: 前端 — 自選股與監控水位管理頁
type: feat
priority: medium
status: done
depends_on:
- T007-api-watchlist-alert-engine
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T016 - 前端 — 自選股與監控水位管理頁

## 目標
自選股與高低監控水位管理介面。路由 `/watchlist`，呼叫 T007 的 watchlist API。

## 驗收標準
- [ ] 路由 `/watchlist` 列出目前自選股（`GET /api/watchlist`）含即時價（SSE）
- [ ] 新增自選股（POST）：可輸入代碼並於選股清單搜尋納入
- [ ] 編輯（PUT）、刪除（DELETE）自選股
- [ ] 水位設定表單：high_price、low_price、enabled 開關、cooldown_min
- [ ] 表單驗證 low < high（前後端一致），錯誤顯示於欄位
- [ ] 顯示最近告警紀錄（可調 alert_logs）含 Telegram 送達狀態
- [ ] 操作後清單即時更新（樂觀或重新抓取）

## 備註
- 對應 plan.txt §二 watchlist、§四監控水位
- 此頁是使用者設「高低股值」的主要入口
- 依賴 T007 API；SSE 來自 T011