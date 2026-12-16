---
github_issue: N/A
title: 前端 — Telegram 與通知設定頁
type: chore
priority: medium
status: done
depends_on:
- T008-telegram-notify
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T017 - 前端 — Telegram 與通知設定頁

## 目標
Telegram 通知設定頁：Bot Token、Chat ID、預設 cooldown、測試訊息。路由 `/settings`，呼叫 T008 settings API。

## 驗收標準
- [ ] 路由 `/settings` 表單：bot_token、chat_id、預設 cooldown_min
- [ ] 載入時帶入現有設定（`GET /api/settings/telegram`）；bot_token 顯示為遮蔽值，不得明文回顯
- [ ] 儲存（PUT）成功顯示成功提示；失敗顯示 Telegram API 錯誤訊息
- [ ] 「發送測試訊息」按鈕呼叫 `POST /api/settings/telegram/test`，顯示送達結果
- [ ] 表單驗證 chat_id 格式、cooldown 為正整數
- [ ] 未設定 token 時能導引使用者（提示尚未設定，告警將無法送達）

## 備註
- 對應 plan.txt §四監控水位與 Telegram 通知、§十 /settings
- 安全性：token 為機敏，本機單機使用；UI 不回顯明文
- 依賴 T008