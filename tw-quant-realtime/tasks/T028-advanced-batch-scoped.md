---
github_issue: N/A
title: 進階屬性/分類批次收斂（只跑訂閱清單∪自選、批次化、並發上限）
type: feat
priority: high
status: done
depends_on:
- T027-custom-subscriptions-realtime
- T022-advanced-category-tagging
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T028 - 進階屬性/分類批次收斂

## 目標
修正「進階屬性/分類批次對全宇宙逐支打日 K + N+1 查詢」的成本問題：改為僅處理 **T027 訂閱清單 ∪ 自選**，
並行日 K 抓取加並發上限、批量查詢 taming（快照）。對應先前檢視 #2/#3。

## 驗收標準
- [ ] `SyncAdvancedMetrics` 與 `RunAdvancedTagger`／`RunEnhancedTagger`（日切/手動路徑）之驅動集合改為 `subscriptions ∪ watchlist`（T027 的收斂 symbolSet），不再 iter 全宇宙。
- [ ] metrics 日 K 抓取加入並發上限（例如 errgroup/worker pool，預設 4），總量受清單大小而非宇宙限制；單支失敗不中斷、記錄 skipped。
- [ ] 三大指標（perf / 台積電占比 / 集中度）**排除個股**（type=stock 不計算持倉推導項；perf 僅對 ETF 或使用者明確訂閱者計算）。
- [ ] RunAdvancedTagger / RunEnhancedTagger 以集合式查詢擷取所需列（一次多 symbol），或以記憶體快照取代逐支 N+1；指標項只處理收斂集合。
- [ ] 個股不進 advanced 值回填（多為 ETF 語意），留白；不影響 ETF。
- [ ] 測試：fake daily fetcher 斷言只對收斂集合呼叫；並發不超過上限（以計數器驗證）；個股 symbol 不被寫入 perf/tsmc；批次耗時可觀測（log printed processed/updated）。
- [ ] live：`POST /api/admin/batch` 於 200 檔清單下數秒內完成、log 見 updated/skipped 合理、無 Fugle 429。

## 備註
- 對應先前檢視 #2/#3；依賴 T027 的清單收斂。
- 目標是把「每小時/每日批次」從數千次呼叫降到 O(清單大小)。
- env/免費層保護：daily 抓取上限受清單規模，不隨宇宙膨脹。