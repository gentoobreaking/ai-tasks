---
github_issue: N/A
title: TWSE/TPEx 市場資料 provider 與日價量 parser(gateway/providers/)
type: feat
priority: high
status: done
depends_on:
- T004-data-gateway
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T005 - TWSE/TPEx provider

## 目標
取得上市/上櫃市場資料（價格、成交量等 Phase 0 所需項目）。交付 `engine/gateway/providers/twse.py`、`engine/gateway/providers/tpex.py`、`engine/parsers/market.py`、`docs/data_sources/twse_tpex.md`。

## 驗收標準
- [x] 先調查、後實作：實際請求 2330 與一檔上櫃股票的樣本，回應存為 fixture；記錄端點、更新頻率、可取得歷史範圍、欄位、單位、限制、授權條款
- [x] `docs/data_sources/twse_tpex.md` 完成；`source` 表的 `license_note`、`rate_limit_note`、`history_range` 依實測更新
- [x] provider 輸出 `RawDocument`；`period_*` 與 `published_at` 依 T-004 規則設定（日資料：收盤後公告時間的保守估計並標記）
- [x] Parser（`engine/parsers/market.py`）轉為 Claim：`close_raw`、`volume`；`close_adj` 留給 T-008 以除權息資料計算；來源未提供除權息資料則記錄為 Phase 0 已知缺口（docs/known_gaps.md），不得自行估算
- [x] 民國年、千分位、全形字元處理；停牌/無成交日的處理方式寫入文件並有測試
- [x] 若調查發現某資料並無官方結構化來源：停下回報，不繞道爬取非官方站台（PHASE0 附錄 C）
- [x] 測試：fixture-based parser 測試；空值/停牌/格式變更樣本；`detect_schema_change` 案例
- [x] 驗收：2330 任一區間的日價量可入庫並以 as_of 讀回

## 備註
規格：PHASE0 T-005。任何 URL、欄位名稱必須先實際請求並檢視回應後才寫入程式，實測結果（HTTP 狀態、欄位清單、範例回應）存入 `engine/gateway/providers/<name>/FIXTURES/`。適用 PHASE0 §0 全域規則：不得編造數字與端點、測試一律 fixture、`make check` 全綠。
**PR 說明（commit T005）——調查結論與實作要點：**
- 調查（2026-11-22 實測）：TWSE 個股歷史日價量走 `www.twse.com.tw/rwd/zh/afterTrading/STOCK_DAY`
  （官方網站結構化 JSON、robots.txt Allow /、一次整月、需瀏覽器 UA）；`openapi.twse.com.tw` 的
  `STOCK_DAY_ALL`/`BWIBBU_ALL` 可用但那 `STOCK_DAY` 個股端點回 302/HTML → 僅當日全市場快照。
  TPEx：`openapi/v1/tpex_mainboard_daily_close_quotes` 可用（僅當日）；rwd 歷史端點全面 404
  → 上櫃歷史區間記為已知缺口（走 T-006 手動匯入）。
- `engine/parsers/calendar_tw.py`：民國年轉換（含 7 位格式）、季別期間計算。
- `engine/parsers/market.py`：TWSE 10 欄列 / TPEx entry → TradeQuote → close_raw + volume Claim；
  千分位/全形（NFKC）正規化；停牌（收盤 '--'）不產 Claim；上櫃報價到分（TWD 小數）。
  規格詞彙新增 `close_raw`（Phase 0 未還權收盤價），DATA_MODEL §4 已同步。
- `engine/gateway/providers/{twse,tpex}.py`：http_get 可注入（測試走 fixture 不打網路）；
  每列一筆 RawDocument；published_at 保守估計「隔日 00:00 台北」+ meta 標記
  published_at_estimated（Gateway 寫 audit_log）。
- 測試：真實 fixture 解析（數值斷言 2330.00 / 41,165,068 股）、determinism、欄位數錯誤、
  停牌日、schema 變更樣本攔截、無資料空結果、端到端入庫 + as_of 讀回 + estimated audit=15 筆。
- 來源註記：以 gateway.yaml + sync_source_table 更新（不改已套用的 migration checksum）。
