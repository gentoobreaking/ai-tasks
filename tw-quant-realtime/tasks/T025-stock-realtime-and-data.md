---
github_issue: N/A
title: 個股即時訂閱強化 + 個股三大法人/配息來源
type: feat
priority: medium
status: pending
depends_on:
- T011-sse-stream
- T010-import-institutional-shareholders-dividends
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T025 - 個股即時訂閱強化 + 個股三大法人/配息來源

## 目標
縮短自選個股「新增後要多快有即時價」的延遲（事件驅動重訂閱），並補個股三大法人與配息資料來源，
使個股也能套用詳情頁資料與監控告警（告警引擎已泛型）。

## 驗收標準
- [ ] realtime 重訂閱延遲改善：新增/刪除 watchlist 後主動觸發 provider 重訂閱（縮短 reloadEvery，或由 `/api/watchlist` 寫入時發 signal 給 realtime），使個股即時價在數秒內可見（原為 5s ticker + 啟動訂閱）。
- [ ] 個股三大法人 importer：接 TWSE 三大法人 OpenAPI（外資/投信/自營，含一般股）或 CSV，欄位對齊 `institutional_trading`（每日/每檔）；壞行跳過、同日冪等。
- [ ] 個股配息 importer：來源（TWSE 除權息公布或 CSV）→ `dividends`；並可用 `SummarizeDividendYield`（T010）得年度殖利率（個股與 ETF 同一表）。
- [ ] 詳情頁三大法人/配息分頁對個股有資料（沿用 T015 端點，符合同一 schema）。
- [ ] 個股監控告警：告警引擎對個股 symbol 同樣生效（不需改動 engine，驗證即可）。
- [ ] 測試：mock TWSE 三大法人回應斷言 `total_net` 與寫入；個股配息 CSV → dividends + 殖利率彙總；重訂閱 signal 不遺阻塞。

## 備註
- 對應 plan §七「分類頁可視 symbol」、§六三大法人/配息（T009/T010 目前 ETF 面向）。
- 個股 NAV/持倉不適用 → 詳情頁「淨值/成分股」分頁對個股顯示「不適用」而非空白錯誤（T014/T015 前端或 API 端處理）。
- 相關「依指數/成分補強判類」另見 T026。