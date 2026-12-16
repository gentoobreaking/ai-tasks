---
github_issue: N/A
title: 高股息 ETF — 依配息頻率分組 + 依近一年配息總額排序
type: feat
priority: medium
status: done
depends_on:
- T036-data-sources-institutional-dividends
- T035-ta-frontend-dashboard
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T039 - 高股息分類：配息頻率分組 + 配息總額排序

## 背景
分類 → ETF → 高股息 頁面已可區分個股/ETF（84a4c12/34d69bb）。本任務補上使用者要求的兩件事：
依「月配/季配」分類、依「配息總報酬」排序。真實來源：FinMind `TaiwanStockDividend`
（per-symbol JSON，已實測 200 有資料；bulk 需贊助等級故逐檔抓）。

## 驗收標準
- [ ] `internal/finmind`：FinMind 客戶端，`TaiwanStockDividend` 逐檔抓取（含 httptest 測試）。
- [ ] importer：逐檔抓→UpsertDividend→InferDividendFrequency 回寫 dividend_frequency。
- [ ] mux /api/assets：`?freq=月配|季配|年配` 過濾、`?sort=dividend` 依近一年現金股利總和排序；
      回傳加 `div_freq`、`div_1y`、`div_cnt`。
- [ ] 前端高股息頁：配息頻率 chips（全部/月配/季配/年配）＋排序切換（代號/近一年配息），卡片顯示徽章。
- [ ] 每日批次自動同步高股息集合（非致命、失敗只警告）。
- [ ] 測試：finmind/importer/store/api 全綠；node --check；live 端點有 div_1y 且排序正確。

## 備註
- 只抓 direction=高股息 的 ETF（29 檔），FinMind free tier 逐檔可負荷；不做 bulk。
- 半配（2 次/年）等不明確頻率沿用現行「留空不臆測」行為。
- 殖利率（需基準價）不納入本次，仍只呈現「近一年現金股利總和（元）」。