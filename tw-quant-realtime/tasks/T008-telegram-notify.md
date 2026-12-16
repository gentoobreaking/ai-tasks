---
github_issue: N/A
title: Telegram 通知模組與設定
type: feat
priority: medium
status: done
depends_on:
- T007-api-watchlist-alert-engine
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T008 - Telegram 通知模組與設定

## 目標
實作 Telegram Bot 通知，並提供設定 API 供前端設定頁使用。模組路徑：`internal/notify/telegram.go`、`internal/api/settings.go`。

## 驗收標準
- [ ] `Notifier` 介面 `Send(ctx, chatID, text) error`；Fugle 無關，純 Telegram Bot API `sendMessage`
- [ ] 告警引擎（T007）透過注入 Notifier 送達；送達後回寫 `alert_logs.tg_status=sent`，失敗 `failed`
- [ ] `GET /api/settings/telegram`、`PUT /api/settings/telegram`：bot_token、chat_id、預設 cooldown_min；token 存入設定不外洩於 GET（回傳時遮蔽）
- [ ] `POST /api/settings/telegram/test`：送一則測試訊息，回傳 Telegram API 結果
- [ ] 發送失敗（網路/429/invalid token）時記錄 log 並設 tg_status=failed，不使主流程崩潰
- [ ] 測試：以 mock Telegram server 斷言 sendMessage 請求格式與 tg_status 回寫；負面測試：無效 token 回失敗且不 panic

## 備註
- 對應 plan.txt §四監控水位與 Telegram 通知
- bot_token 存放本機設定檔或 DB；僅本機使用
- 送達路徑唯一：僅由告警引擎 → Notifier，避免雙重通知