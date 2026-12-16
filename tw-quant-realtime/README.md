# tw-quant-realtime

## 已實作功能

| 功能 |
|------|
| Go 後端骨架與 config 載入 |
| SQLite Schema、Migration 與分類字典 seed |
| Fugle 行情 Provider（REST/WS）與 MarketProvider 介面 |
| 交易所清單同步與新上市/下市偵測 |
| 分類引擎（名稱/指數打標）與手動覆寫 API |
| REST API — assets 與 categories |
| REST API — watchlist 與監控水位告警引擎 |
| Telegram 通知模組與設定 |
| 歷史資料匯入 — 淨值、成分股、成分股進出、行業分類 |
| 歷史資料匯入 — 三大法人、大股東、配息與年化殖利率 |
| SSE 推播串流與前端接線 |
| 前端 — 首頁與分類入口 |
| 前端 — 分類方格頁（無搜尋/篩選） |
| 前端 — 詳情頁（總覽 / 成分股 / 淨值） |
| 前端 — 詳情頁（三大法人 / 大股東 / 配息與年化殖利率） |
| 前端 — 自選股與監控水位管理頁 |
| 前端 — Telegram 與通知設定頁 |
| 日切 Batch、排程與分類重判 |
| 測試與錯誤處理整合 |
| README、部署與維運文件 |

## Skip 項目

| Task | 說明 |
|------|------|
| | |

## 開發中

| Task | 名稱 | 說明 |
|------|------|------|
| | | |

## 待實作

| Task | 名稱 | 說明 |
|------|------|------|
| [T21-advanced-metrics-compute](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T021-advanced-metrics-compute.md) | 進階屬性計算與回填（台積電占比/集中度/漲跌幅/折溢價） | |
| [T22-advanced-category-tagging](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T022-advanced-category-tagging.md) | 進階(advanced)分類標籤引擎（屬性:級距/值） | |
| [T23-etf-basic-data-backfill](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T023-etf-basic-data-backfill.md) | ETF 外部基本資料回填（規模/費用率/成立日/債券信用/經理人等 + 配息頻率/殖利率推導） | |
| [T24-stock-universe-sync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T024-stock-universe-sync.md) | 個股（一般股票）清單同步與名稱補齊 | |
| [T25-stock-realtime-and-data](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T025-stock-realtime-and-data.md) | 個股即時訂閱強化 + 個股三大法人/配息來源 | |
| [T26-classify-by-index-composition](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T026-classify-by-index-composition.md) | 依「指數/成分組成」補強分類 | |

## Task 列表

| # | 名稱 | 狀態 |
|---|------|------|
| [T1-go-backend-skeleton](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T001-go-backend-skeleton.md) | Go 後端骨架與 config 載入 | ✅ done |
| [T2-sqlite-schema-seed](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T002-sqlite-schema-seed.md) | SQLite Schema、Migration 與分類字典 seed | ✅ done |
| [T3-fugle-quote-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T003-fugle-quote-provider.md) | Fugle 行情 Provider（REST/WS）與 MarketProvider 介面 | ✅ done |
| [T4-etf-listing-sync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T004-etf-listing-sync.md) | 交易所清單同步與新上市/下市偵測 | ✅ done |
| [T5-classification-tagger](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T005-classification-tagger.md) | 分類引擎（名稱/指數打標）與手動覆寫 API | ✅ done |
| [T6-api-assets-categories](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T006-api-assets-categories.md) | REST API — assets 與 categories | ✅ done |
| [T7-api-watchlist-alert-engine](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T007-api-watchlist-alert-engine.md) | REST API — watchlist 與監控水位告警引擎 | ✅ done |
| [T8-telegram-notify](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T008-telegram-notify.md) | Telegram 通知模組與設定 | ✅ done |
| [T9-import-nav-holdings-industry](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T009-import-nav-holdings-industry.md) | 歷史資料匯入 — 淨值、成分股、成分股進出、行業分類 | ✅ done |
| [T10-import-institutional-shareholders-dividends](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T010-import-institutional-shareholders-dividends.md) | 歷史資料匯入 — 三大法人、大股東、配息與年化殖利率 | ✅ done |
| [T11-sse-stream](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T011-sse-stream.md) | SSE 推播串流與前端接線 | ✅ done |
| [T12-frontend-home-categories](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T012-frontend-home-categories.md) | 前端 — 首頁與分類入口 | ✅ done |
| [T13-frontend-category-grid](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T013-frontend-category-grid.md) | 前端 — 分類方格頁（無搜尋/篩選） | ✅ done |
| [T14-frontend-detail-core](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T014-frontend-detail-core.md) | 前端 — 詳情頁（總覽 / 成分股 / 淨值） | ✅ done |
| [T15-frontend-detail-institutional-dividend](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T015-frontend-detail-institutional-dividend.md) | 前端 — 詳情頁（三大法人 / 大股東 / 配息與年化殖利率） | ✅ done |
| [T16-frontend-watchlist-page](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T016-frontend-watchlist-page.md) | 前端 — 自選股與監控水位管理頁 | ✅ done |
| [T17-frontend-telegram-settings](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T017-frontend-telegram-settings.md) | 前端 — Telegram 與通知設定頁 | ✅ done |
| [T18-night-batch-scheduler](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T018-night-batch-scheduler.md) | 日切 Batch、排程與分類重判 | ✅ done |
| [T19-testing-error-handling](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T019-testing-error-handling.md) | 測試與錯誤處理整合 | ✅ done |
| [T20-docs-deployment](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T020-docs-deployment.md) | README、部署與維運文件 | ✅ done |
| [T21-advanced-metrics-compute](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T021-advanced-metrics-compute.md) | 進階屬性計算與回填（台積電占比/集中度/漲跌幅/折溢價） | 📋 pending |
| [T22-advanced-category-tagging](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T022-advanced-category-tagging.md) | 進階(advanced)分類標籤引擎（屬性:級距/值） | 📋 pending |
| [T23-etf-basic-data-backfill](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T023-etf-basic-data-backfill.md) | ETF 外部基本資料回填（規模/費用率/成立日/債券信用/經理人等 + 配息頻率/殖利率推導） | 📋 pending |
| [T24-stock-universe-sync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T024-stock-universe-sync.md) | 個股（一般股票）清單同步與名稱補齊 | 📋 pending |
| [T25-stock-realtime-and-data](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T025-stock-realtime-and-data.md) | 個股即時訂閱強化 + 個股三大法人/配息來源 | 📋 pending |
| [T26-classify-by-index-composition](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T026-classify-by-index-composition.md) | 依「指數/成分組成」補強分類 | 📋 pending |

**✅ done: 20 | 🔧 in-progress: 0 | ⏭️ skip: 0 | 📋 pending: 6**

> 自動生成於 2026-12-16 11:00
