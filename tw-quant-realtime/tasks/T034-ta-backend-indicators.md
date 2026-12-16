---
github_issue: N/A
title: 技術分析後端 — K 線指標計算與 API（MA/RSI/MACD/KDJ/布林）
type: feat
priority: medium
status: done
depends_on:
- T021-advanced-metrics-compute
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T034 - 技術分析後端（K 線指標計算與 API）

## 目標
以 Fugle 歷史日 K（`FetchDailyCandles`，timeframe=D）為來源，於 Go 後端計算常用技術指標，並以 REST 供前端 K 線圖/均線/指標子圖使用。模組路徑：`internal/ta`、`internal/api`。

## 驗收標準
- [ ] `internal/ta` 純函式：`MA(bars, n)`、`RSI(bars, 14)`、`MACD(bars, 12,26,9)`、`KDJ(bars, 9,3,3)`、`BOLL(bars, 20, 2)`；各回傳對齊序列（不足期數以 nullptr/nil 前導，行為一致可測）。
- [ ] MACD 回傳 DIF/DEA/Hist 三序列；KDJ 回傳 K/D/J；BOLL 回傳 Mid/Upper/Lower。
- [ ] 單測以固定 OHLC 樣本斷言具體數值（容差 1e-6 或註明精度）：MA 收斂、RSI(14) 已知案例、MACD/KDJ/布林上下軌。
- [ ] `GET /api/assets/:symbol/ta?range=1M|3M|6M|1Y`：回傳 `{symbol, range, candles:[{date,o,h,l,c,v}], ma:{5,10,20,60}, rsi, macd:{dif,dea,hist}, kdj:{k,d,j}, boll:{mid,upper,lower}}`。
- [ ] range 映射到日 K 取數視窗（1M≈21、3M≈63、6M≈126、1Y≈245，依實際交易日調整）。
- [ ] 無 Fugle key 或取數失敗 → 回空資料＋明確訊息，不 panic、不 500。
- [ ] 測試：fake DailyFetcher/httptest 驗證 API 串接與空窗行為。

## 備註
- 指標為使用者指定「全套」；此任務只做後端計算與 API，前端繪圖在 T035。
- 依賴 T021 的 FetchDailyCandles；無需新 DB 表。
- RSI/MACD/KDJ/BOLL 公式以通用定義為準，單測鎖定數值。