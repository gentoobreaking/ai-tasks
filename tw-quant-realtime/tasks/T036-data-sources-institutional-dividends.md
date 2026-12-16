---
github_issue: N/A
title: 三大法人/配息/大股東資料來源（TWSE 端點探查＋可串接處接入或 CSV 匯入 CLI）
type: feat
priority: medium
status: done
depends_on:
- T010-import-institutional-shareholders-dividends
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T036 - 三大法人/配息/大股東資料來源

## 目標
讓詳情頁的三大法人、配息、大股東不再空白（全新 DB 無資料）。先探查 TWSE/相關公開端點的真實格式再實作；不可用則提供 CSV 匯入 CLI＋範例檔，並由排程/手動批次帶入。模組路徑：`internal/importer`、`cmd/import`。

## 驗收標準
- [ ] 探查並記錄 TWSE per-stock 三大法人（外資/投信/自營）與除權息端點的真實回應格式（以 curl/python 實測，不得臆造欄名）。
- [ ] 若端點可用：實作可注入 fetcher（URL/client 可測）→ 沿用 T010 importer 寫入 institutional_trading / dividends，並以 httptest mock 斷言解析→寫入。
- [ ] 若端點不可用：提供 `cmd/import` 子命令吃 CSV（institutional / shareholders / dividends），沿用 T009/T010 importer；並附 data/samples/ 範例 CSV。
- [ ] 三大法人同日冪等、壞值跳過；配息寫入後跑 `SummarizeDividendYield` 得年度殖利率（ETF 與個股同一表）。
- [ ] 由日切批次或 `POST /api/admin/batch` 驅動（若為 HTTP 來源）。
- [ ] live：任一 ETF/個股詳情頁三大法人/配息有真實值。

## 備註
- 對應先前檢視「大多資訊空值」；先前實測顯示三個候選端點非三大法人/除權息用途，需重新定位正確 per-stock 端點。
- 大股東來源（集保股權分散）多為 CSV/腐敗端點，優先 CSV 匯入路徑。
- 不得臆造欄名；先探真實格式再寫 parser。