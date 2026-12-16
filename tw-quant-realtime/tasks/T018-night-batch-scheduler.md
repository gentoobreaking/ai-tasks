---
github_issue: N/A
title: 日切 Batch、排程與分類重判
type: feat
priority: medium
status: done
depends_on:
- T004-etf-listing-sync
- T005-classification-tagger
- T009-import-nav-holdings-industry
- T010-import-institutional-shareholders-dividends
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T018 - 日切 Batch、排程與分類重判

## 目標
以 Go `time.Ticker` 定時執行日切 batch：清單同步、歷史資料匯入、分類重判，並可手動觸發。模組路徑：`internal/scheduler`。

## 驗收標準
- [ ] 排程器每日台股收盤後（可設定，預設 14:00, Asia/Taipei）執行一次 batch 全流程
- [ ] batch 依序呼叫：T004 listing sync → T010 importers → T009 importers → T005 RunTagger
- [ ] 另有「清單比對」以較高頻（如每小時）執行新上市/下市偵測
- [ ] 每步失敗有重試與錯誤記錄（寫入 log/status 表），失敗不中斷後續獨立步驟的可容錯部分
- [ ] batch 可手動觸發（`POST /api/admin/batch`）便於除錯
- [ ] 執行為冪等，可安全重跑
- [ ] 測試：以 fake importer 斷言執行順序、失敗重試、冪等重跑

## 備註
- 對應 plan.txt §七資料更新機制、§六每日收盤 batch
- 時區以 Asia/Taipei 為準
- 排程與「即時行情」（T003 provider）為兩條獨立生命線：batch 更新歷史、provider 推即時