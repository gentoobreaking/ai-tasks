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
| 進階屬性計算與回填（台積電占比/集中度/漲跌幅/折溢價） |
| 進階(advanced)分類標籤引擎（屬性:級距/值） |
| ETF 外部基本資料回填（規模/費用率/成立日/債券信用/經理人等 + 配息頻率/殖利率推導） |
| 個股（一般股票）清單同步與名稱補齊 |
| 個股即時訂閱強化 + 個股三大法人/配息來源 |
| 依「指數/成分組成」補強分類 |
| 自定義訂閱清單 + 即時訂閱收斂（預設 00406A） |
| 進階屬性/分類批次收斂（只跑訂閱清單∪自選、批次化、並發上限） |
| 上市清單同步穩健化（連續缺席才下市／改用证券清單端點） |
| 自動資料來源 — 三大法人/大股東/配息/基本資料接 TWSE/函觀站 |
| 個股 UX — ETF 全覽 + 個股搜尋/加入自選（不混入全覽方格） |
| CI + 靜態檢查 + 啟動 smoke（防止訂閱收斂回歸） |
| 維運 — alert_logs 保留清理 + DB 備份/Checkpoint |
| 技術分析後端 — K 線指標計算與 API（MA/RSI/MACD/KDJ/布林） |
| 技術分析前端 — 獨立儀表板（K線/均線疊加/指標子圖/期間切換） |
| 三大法人/配息/大股東資料來源（TWSE 端點探查＋可串接處接入或 CSV 匯入 CLI） |
| 即時（盤中）技術分析 — 分時 K 線 + SSE 即時價驅動 |
| 互動式圖表 — 可拖曳縮放＋左右平移 |
| 高股息 ETF — 依配息頻率分組 + 依近一年配息總額排序 |
| 高股息分類 — 依殖利率 % 排序（Fugle 現價計算） |
| 全宇宙 ETF 配息掃描 + wantgoo 交叉比對 |
| ETF 計算機 — 自選組合・投入金額・預估每月配息 |
| 自有持股 — 持股明細／交易紀錄／損益試算 |
| 自有持股 — 預計月配息欄位（個股+加總） |
| ETF 計算機／持股組合 localStorage 持久化 |
| 持股頁分頁（個股行情/自訂檢視）+ 組合歷史走勢線 |
| 技術分析 — MACD/RSI/KDJ 子圖顯示時間軸 |
| Yahoo 持股明細同步研究與實作 |
| 自有持股自動加入訂閱/監控（含高低水位預設） |
| 持股頁排版調整（摘要加總上方＋列雙軌） |
| 修正個股頁「← 回首頁」跳到分類頁的 bug |
| 配息頁小數精度修正＋全庫配息稽核 |
| 個股（stock）詳情頁 Overview 資料補全 |
| 持股頁雙軌列欄位對齊修正（L2 每個值對齊 L1 對應欄位下方） |
| 既有持股自動加入監控回填（T049 增量觸發補不到上線前持股） |
| 設定頁新增「告警保留時間」與「高/低水位預設值(%)」 |
| 最近告警支援單筆／多選批次刪除 |
| 個股資料來源全自動回補可行性研究（TWSE/TPEx/FinMind/Yahoo/TDCC 實測） |
| Makefile 產出 binary（固定路徑/名稱）＋ README 補建置與使用方式 |
| 任務書不進 code repo（symlink 誤追蹤修正） |
| 個股三大法人（上市）TWSE T86 自動回填 |
| 月營收自動回填（TWSE t187ap05_L ＋ TPEx mopsfin_t187ap05_O） |
| 外資持股比率自動回填（TWSE MI_QFIIS） |
| 公司基本資料自動回填（TWSE t187ap03_L＋TPEx mopsfin_t187ap03_O）→ 個股總覽 |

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
| | | |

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
| [T21-advanced-metrics-compute](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T021-advanced-metrics-compute.md) | 進階屬性計算與回填（台積電占比/集中度/漲跌幅/折溢價） | ✅ done |
| [T22-advanced-category-tagging](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T022-advanced-category-tagging.md) | 進階(advanced)分類標籤引擎（屬性:級距/值） | ✅ done |
| [T23-etf-basic-data-backfill](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T023-etf-basic-data-backfill.md) | ETF 外部基本資料回填（規模/費用率/成立日/債券信用/經理人等 + 配息頻率/殖利率推導） | ✅ done |
| [T24-stock-universe-sync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T024-stock-universe-sync.md) | 個股（一般股票）清單同步與名稱補齊 | ✅ done |
| [T25-stock-realtime-and-data](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T025-stock-realtime-and-data.md) | 個股即時訂閱強化 + 個股三大法人/配息來源 | ✅ done |
| [T26-classify-by-index-composition](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T026-classify-by-index-composition.md) | 依「指數/成分組成」補強分類 | ✅ done |
| [T27-custom-subscriptions-realtime](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T027-custom-subscriptions-realtime.md) | 自定義訂閱清單 + 即時訂閱收斂（預設 00406A） | ✅ done |
| [T28-advanced-batch-scoped](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T028-advanced-batch-scoped.md) | 進階屬性/分類批次收斂（只跑訂閱清單∪自選、批次化、並發上限） | ✅ done |
| [T29-listing-sync-robust](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T029-listing-sync-robust.md) | 上市清單同步穩健化（連續缺席才下市／改用证券清單端點） | ✅ done |
| [T30-auto-data-sources](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T030-auto-data-sources.md) | 自動資料來源 — 三大法人/大股東/配息/基本資料接 TWSE/函觀站 | ✅ done |
| [T31-stock-ux-search-favorites](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T031-stock-ux-search-favorites.md) | 個股 UX — ETF 全覽 + 個股搜尋/加入自選（不混入全覽方格） | ✅ done |
| [T32-ci-lint-startup-smoke](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T032-ci-lint-startup-smoke.md) | CI + 靜態檢查 + 啟動 smoke（防止訂閱收斂回歸） | ✅ done |
| [T33-ops-retention-backup](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T033-ops-retention-backup.md) | 維運 — alert_logs 保留清理 + DB 備份/Checkpoint | ✅ done |
| [T34-ta-backend-indicators](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T034-ta-backend-indicators.md) | 技術分析後端 — K 線指標計算與 API（MA/RSI/MACD/KDJ/布林） | ✅ done |
| [T35-ta-frontend-dashboard](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T035-ta-frontend-dashboard.md) | 技術分析前端 — 獨立儀表板（K線/均線疊加/指標子圖/期間切換） | ✅ done |
| [T36-data-sources-institutional-dividends](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T036-data-sources-institutional-dividends.md) | 三大法人/配息/大股東資料來源（TWSE 端點探查＋可串接處接入或 CSV 匯入 CLI） | ✅ done |
| [T37-realtime-ta-dashboard](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T037-realtime-ta-dashboard.md) | 即時（盤中）技術分析 — 分時 K 線 + SSE 即時價驅動 | ✅ done |
| [T38-interactive-chart-zoom-pan](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T038-interactive-chart-zoom-pan.md) | 互動式圖表 — 可拖曳縮放＋左右平移 | ✅ done |
| [T39-high-dividend-freq-group-and-sort](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T039-high-dividend-freq-group-and-sort.md) | 高股息 ETF — 依配息頻率分組 + 依近一年配息總額排序 | ✅ done |
| [T40-dividend-yield-sort](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T040-dividend-yield-sort.md) | 高股息分類 — 依殖利率 % 排序（Fugle 現價計算） | ✅ done |
| [T41-full-etf-dividend-scan-and-wantgoo-crosscheck](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T041-full-etf-dividend-scan-and-wantgoo-crosscheck.md) | 全宇宙 ETF 配息掃描 + wantgoo 交叉比對 | ✅ done |
| [T42-etf-calculator](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T042-etf-calculator.md) | ETF 計算機 — 自選組合・投入金額・預估每月配息 | ✅ done |
| [T43-my-holdings](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T043-my-holdings.md) | 自有持股 — 持股明細／交易紀錄／損益試算 | ✅ done |
| [T44-holdings-monthly-dividend-column](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T044-holdings-monthly-dividend-column.md) | 自有持股 — 預計月配息欄位（個股+加總） | ✅ done |
| [T45-calculator-persistence](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T045-calculator-persistence.md) | ETF 計算機／持股組合 localStorage 持久化 | ✅ done |
| [T46-holdings-tabs-and-history-chart](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T046-holdings-tabs-and-history-chart.md) | 持股頁分頁（個股行情/自訂檢視）+ 組合歷史走勢線 | ✅ done |
| [T47-oscillator-xaxis](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T047-oscillator-xaxis.md) | 技術分析 — MACD/RSI/KDJ 子圖顯示時間軸 | ✅ done |
| [T48-yahoo-portfolio-sync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T048-yahoo-portfolio-sync.md) | Yahoo 持股明細同步研究與實作 | ✅ done |
| [T49-holdings-auto-subscribe-watch](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T049-holdings-auto-subscribe-watch.md) | 自有持股自動加入訂閱/監控（含高低水位預設） | ✅ done |
| [T50-holdings-layout-two-line](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T050-holdings-layout-two-line.md) | 持股頁排版調整（摘要加總上方＋列雙軌） | ✅ done |
| [T51-detail-back-home-bug](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T051-detail-back-home-bug.md) | 修正個股頁「← 回首頁」跳到分類頁的 bug | ✅ done |
| [T52-dividend-display-precision-audit](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T052-dividend-display-precision-audit.md) | 配息頁小數精度修正＋全庫配息稽核 | ✅ done |
| [T53-stock-overview-completeness](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T053-stock-overview-completeness.md) | 個股（stock）詳情頁 Overview 資料補全 | ✅ done |
| [T54-holdings-dual-row-column-alignment](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T054-holdings-dual-row-column-alignment.md) | 持股頁雙軌列欄位對齊修正（L2 每個值對齊 L1 對應欄位下方） | ✅ done |
| [T55-holdings-watch-backfill](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T055-holdings-watch-backfill.md) | 既有持股自動加入監控回填（T049 增量觸發補不到上線前持股） | ✅ done |
| [T57-settings-retention-watch-defaults](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T057-settings-retention-watch-defaults.md) | 設定頁新增「告警保留時間」與「高/低水位預設值(%)」 | ✅ done |
| [T58-alert-manual-delete](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T058-alert-manual-delete.md) | 最近告警支援單筆／多選批次刪除 | ✅ done |
| [T59-stock-data-sources-research](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T059-stock-data-sources-research.md) | 個股資料來源全自動回補可行性研究（TWSE/TPEx/FinMind/Yahoo/TDCC 實測） | ✅ done |
| [T60-makefile-binary-and-readme-usage](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T060-makefile-binary-and-readme-usage.md) | Makefile 產出 binary（固定路徑/名稱）＋ README 補建置與使用方式 | ✅ done |
| [T61-repo-hygiene-tasks-not-tracked](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T061-repo-hygiene-tasks-not-tracked.md) | 任務書不進 code repo（symlink 誤追蹤修正） | ✅ done |
| [T62-stock-institutional-t86-autosync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T062-stock-institutional-t86-autosync.md) | 個股三大法人（上市）TWSE T86 自動回填 | ✅ done |
| [T63-monthly-revenue-autosync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T063-monthly-revenue-autosync.md) | 月營收自動回填（TWSE t187ap05_L ＋ TPEx mopsfin_t187ap05_O） | ✅ done |
| [T64-foreign-holding-autosync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T064-foreign-holding-autosync.md) | 外資持股比率自動回填（TWSE MI_QFIIS） | ✅ done |
| [T65-stock-profile-autosync](https://github.com/gentoobreaking/ai-tasks/blob/main/tw-quant-realtime/tasks/T065-stock-profile-autosync.md) | 公司基本資料自動回填（TWSE t187ap03_L＋TPEx mopsfin_t187ap03_O）→ 個股總覽 | ✅ done |

**✅ done: 64 | 🔧 in-progress: 0 | ⏭️ skip: 0 | 📋 pending: 0**

> 自動生成於 2026-12-19 02:39
