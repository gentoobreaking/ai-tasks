---
github_issue: N/A
title: 維運 — alert_logs 保留清理 + DB 備份/Checkpoint
type: chore
priority: medium
status: done
depends_on:
- T007-api-watchlist-alert-engine
- T018-night-batch-scheduler
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T033 - 維運（保留清理 + 備份）

## 目標
補上維運面：`alert_logs` 只增不砍需 retention；SQLite WAL 需備份/checkpoint。對應先前檢視 #9。

## 驗收標準
- [ ] retention：新增清理（排程每日或手動批次一併）刪除 `alert_logs` 超過 `alert.retention_days`（預設 90 天）的紀錄；`POST /api/admin/batch` 亦含此步。
- [ ] `alert_logs` count 抽查下降；清理冪等、可重跑。
- [ ] DB：提供 `Checkpoint(ctx)`（WAL → 主檔 `PRAGMA wal_checkpoint(TRUNCATE)`）供備份前呼叫；並於批次或排程尾聲可選執行。
- [ ] README/維運段補：SQLite 備份步驟（停止服務 → 複製 `.db`；或 checkpoint 後複製）、日誌輸出與輪轉建議。
- [ ] 測試：插入舊/新告警 → retention 只刪舊的；Checkpoint 冪等。
- [ ] 不刪除 watchlist 的 `last_alert_at`（僅清理 alert_logs 歷史表）。

## 備註
- 對應先前檢視 #9；保持「自選股水位持續有效」不受清理影響。