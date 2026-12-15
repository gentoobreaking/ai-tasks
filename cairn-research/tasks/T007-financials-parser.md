---
github_issue: N/A
title: 財報/月營收 parser(累計→單季、單位、合併/個體、民國年、重編)
type: feat
priority: high
status: done
depends_on:
- T006-mops-provider
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-23
---

# T007 - 財報 Parser

## 目標
將財報與月營收轉為 Claim，正確處理台股財報慣例。交付 `engine/parsers/financials.py`、`engine/parsers/monthly_revenue.py`、`engine/parsers/units.py`、`engine/parsers/calendar_tw.py`。

## 驗收標準
- [x] 累計→單季還原（損益與現金流量項目）：Q1=Q1 累計；Q2=上半年−Q1；Q3=前三季−上半年；Q4=全年−前三季；還原時所有被減項取自同一重編版本口徑，並在 Claim `basis` 記錄所用 evidence_id
- [x] 缺任一前期資料 → 該單季輸出 `INSUFFICIENT_DATA` Claim（`value_text='INSUFFICIENT_DATA'`，附缺少項目），不得以估算補齊
- [x] 時點項目（資產負債表：應收帳款、存貨等）不做相減，直接取期末值
- [x] EPS：不以累計相減推算單季 EPS（股數變動會造成誤差）；優先採用財報揭露的單季 EPS；若無 → 標記 `INSUFFICIENT_DATA`
- [x] 單位：辨識財報揭露單位（元/千元/百萬元），一律換算為 `unit='TWD'` 的整數（以 Decimal 計算，結果必須為整數，否則視為解析錯誤並拒絕）；比率類用 `percent`/`ratio`；`TWD_thousand` 不得出現在任何 Claim
- [x] `docs/conventions.md` 建立並寫入 TWD 整數慣例
- [x] `basis.consolidated` 必填；合併與個體兩者不得混用
- [x] `calendar_tw.py`：民國年/西元年轉換、季別與 `period_start/period_end` 計算集中一處
- [x] 月營收：當月、去年同月、累計；`published_at` 依 T-004 規則（次月 10 日前，保守較晚估計並標記；來源有實際公告時間則用之）
- [x] 重編：相同公司與期間出現新版本 → 新 Evidence 的 `supersedes` 指向舊版；Claim 由新 Evidence 產生；舊 Claim 在下游流程標 `SUPERSEDED` 的標記函式與測試（Phase 0 不實作自動觸發的 LLM 流程）
- [x] 每個 Claim 的 `span_ref` 必須包含 parser 欄位路徑（表名/科目代碼或標題文字/列索引）與原始字串，供日後 Span match 驗證
- [x] `extraction_method='parser'`；`proposed_by='parser:<name>@<version>'`
- [x] 測試：以 fixture 驗證每個科目對應的 Claim；單季還原的四季案例（含缺資料案例、重編案例）；單位與民國年案例；同一輸入重複解析結果完全相同（determinism）；Parser 輸出經 `Repository.put_claim` 通過約束
- [x] 驗收：近 8 季 2330 財報可轉為完整單季 Claim 集（缺漏者明確標示 `INSUFFICIENT_DATA`）

## 備註
規格：PHASE0 T-007、ARCHITECTURE §6 台股資料處理注意事項（累計數、單位、重編 supersedes 鏈、民國年、月營收次月 10 日前公告）。單季還原結果是 T-008 Metrics Engine 的輸入前提；金額內部一律以整數/Decimal 儲存，不用 float。

> 完成紀錄（2026-11-23）：
> - 單季還原/時點/EPS/單位/民國年/span_ref/basis/proposed_by 全部落實於
>   `engine/parsers/financials.py`、`monthly_revenue.py`、`units.py`；慣例寫入 docs/conventions.md。
> - 受控詞彙擴展 gross_profit/operating_profit/total_equity（T-008 原始值輸入），DATA_MODEL §4 已同步。
> - 重編標記：`engine/store/supersede.py`（VERIFIED→SUPERSEDED，受 DB trigger 限制）。
> - 「近 8 季」驗收：真實 fixture 可得 2026Q3（MOPS 單季/OpenAPI 累計）與 2025Q3（MOPS 單季欄位）有值；
>   其餘季度缺前期累計資料 → 明確 INSUFFICIENT_DATA 並列 missing（不得估算補齊）。
>   累計相減的四季數學以合成 Statement 單元測試完整覆蓋（Q1/Q2/Q3/Q4、跨 evidence、同 evidence）。
