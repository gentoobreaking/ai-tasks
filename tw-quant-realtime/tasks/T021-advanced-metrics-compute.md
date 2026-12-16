---
github_issue: N/A
title: 進階屬性計算與回填（台積電占比/集中度/漲跌幅/折溢價）
type: feat
priority: medium
status: pending
depends_on:
- T009-import-nav-holdings-industry
- T003-fugle-quote-provider
- T011-sse-stream
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T021 - 進階屬性計算與回填

## 目標
由站內既有資料（持倉、日 K／淨值、即時價）算出「可推導」的進階數值並回寫 `etfs` 對應欄位，
供 T022 打 advanced 分類與詳情頁顯示。模組路徑：`internal/metrics`、`internal/store`（回寫）。

## 驗收標準
- [ ] `ComputeTSMCWeight(ctx, symbol)`：由最新一期持倉取 2330 的 weight_pct；無 2330 持倉記 0（非 NULL），回寫 `etfs.tsmc_weight`。測試：植入 2330 權重 55% 的持倉 → `tsmc_weight=55`；無 2330 → 0。
- [ ] `ComputeConcentration(ctx, symbol)`：集中度 = 前 10 大成分股權重之和（%），回寫 `etfs.concentration`；不足 10 檔以全部計。測試給定持倉斷言具體數值。
- [ ] `ComputePerf(ctx, symbol)`：由 Fugle 歷史日 K（`FetchHistoricalCandles`，REST `.../historical/candles/{symbol}`）計算近 1 / 3 / 12 月收盤漲跌 %，回寫 `perf_1m/perf_3m/perf_1y`；歷史不足或抓取失敗留空不寫。測試以固定 candles 斷言三個值。
- [ ] `ComputePremiumDiscount(ctx, symbol, price, nav)`：折溢價 =（price − nav）/ nav × 100，回寫 `premium_discount`；nav≤0 留空。測試以 price/NAV 斷言正負值。
- [ ] `SyncAdvancedMetrics(ctx, symbols)`：走訪 symbols 逐檔計算回填；單檔失敗記錄 warn、不中斷整批。
- [ ] 只寫 `etfs` 既有欄位（tsmc_weight/concentration/perf_1m/perf_3m/perf_1y/premium_discount/volume），不動其他任務資料；不臆造缺資料值。
- [ ] 測試：以 `go test` 於暫存 DB 斷言上述各計算值與「缺資料留空」行為；≥3 個壞輸入/缺資料案例逐一斷言。

## 備註
- 對應 plan.txt §二 advanced 細分中「可計算項」；不可外部直取者（費用率/規模/成立日/發行公司/債券年期/信用/主動式發行/經理人/配息頻率/殖利率）由 T023 負責。
- 台積電占比/集中度為 ETF 語意；個股 symbol 不適用持倉推導 → 留空。
- 漲跌幅歷史來源優先 Fugle historical candles；若失敗以 nav_daily 序列為備援。