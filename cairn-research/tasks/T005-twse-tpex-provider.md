---
github_issue: N/A
title: TWSE/TPEx 市場資料 provider 與日價量 parser(gateway/providers/)
type: feat
priority: high
status: pending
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
- [ ] 先調查、後實作：實際請求 2330 與一檔上櫃股票的樣本，回應存為 fixture；記錄端點、更新頻率、可取得歷史範圍、欄位、單位、限制、授權條款
- [ ] `docs/data_sources/twse_tpex.md` 完成；`source` 表的 `license_note`、`rate_limit_note`、`history_range` 依實測更新
- [ ] provider 輸出 `RawDocument`；`period_*` 與 `published_at` 依 T-004 規則設定（日資料：收盤後公告時間的保守估計並標記）
- [ ] Parser（`engine/parsers/market.py`）轉為 Claim：`close_raw`、`volume`；`close_adj` 留給 T-008 以除權息資料計算；來源未提供除權息資料則記錄為 Phase 0 已知缺口（docs/known_gaps.md），不得自行估算
- [ ] 民國年、千分位、全形字元處理；停牌/無成交日的處理方式寫入文件並有測試
- [ ] 若調查發現某資料並無官方結構化來源：停下回報，不繞道爬取非官方站台（PHASE0 附錄 C）
- [ ] 測試：fixture-based parser 測試；空值/停牌/格式變更樣本；`detect_schema_change` 案例
- [ ] 驗收：2330 任一區間的日價量可入庫並以 as_of 讀回

## 備註
規格：PHASE0 T-005。任何 URL、欄位名稱必須先實際請求並檢視回應後才寫入程式，實測結果（HTTP 狀態、欄位清單、範例回應）存入 `engine/gateway/providers/<name>/FIXTURES/`。適用 PHASE0 §0 全域規則：不得編造數字與端點、測試一律 fixture、`make check` 全綠。