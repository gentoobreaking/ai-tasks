---
github_issue: N/A
title: Metrics Engine 基礎指標與 auto_verify(Phase 0 暫代 Validator)
type: feat
priority: high
status: pending
depends_on:
- T007-financials-parser
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T008 - Metrics Engine 基礎指標

## 目標
確定性指標計算；輸入只能是 VERIFIED Claim（Phase 0 暫以 parser 產生者 + auto_verify）。交付 `engine/metrics/`、`engine/metrics/registry.py`、`engine/store/auto_verify.py`。每個指標為純函式，輸入 Claim 列表，輸出 `MetricResult` 並附 `input_claim_ids`。

## 驗收標準
- [ ] `auto_verify.py`：parser Claim 通過程式檢查（schema/受控詞彙、來源 tier 為 T0/T1 或合格 effective_tier、`span_ref` 欄位路徑存在、`published_at <= as_of`）後標為 `VERIFIED`；檔頭與文件明確註明「Phase 0 暫時性驗證，T-103 完成後移除」
- [ ] 成長率 YoY、QoQ、MoM：以 Decimal 計算；明確處理分母為 0 或負值（回傳 `UNDEFINED` 並附原因，不拋例外也不回傳 NaN）
- [ ] 毛利率、營業利益率、淨利率
- [ ] 應收帳款天數、存貨天數：公式與平均/期末口徑寫入 docs，並固定一種
- [ ] 營業現金流 / 淨利
- [ ] 基本估值倍數 `pe`、`pb`、`dividend_yield`：需要價格與股數/股利 Claim；資料不足 → `INSUFFICIENT_DATA`
- [ ] 單季還原由 T-007 提供，本模組只消費（不在本模組重做還原）
- [ ] 衍生 Claim 寫回方案擇一並寫入 PR 說明：建議「衍生 Claim + `basis.inputs=[claim_ids]`」以滿足不變條件 3；若採 `computed` extraction_method 需 migration 並更新 DATA_MODEL.md
- [ ] 還原權值價格：依除權息資料計算還原價序列；資料不足 → 輸出 `INSUFFICIENT_DATA`，並在 `docs/known_gaps.md` 記錄
- [ ] 容差規則集中於設定檔（預設：比率 1e-6 絕對誤差；金額精確相等）
- [ ] 測試：每個指標以手算案例驗證（測試檔內附算式註解）；邊界（分母 0、負值、缺資料）；同輸入重複計算結果一致；輸出必含 `input_claim_ids`
- [ ] 驗收：對 T-009 golden dataset 的比對測試通過

## 備註
規格：PHASE0 T-008。估值與情境分析是 Metrics Engine 的模組（確定性），不是 Agent（ARCHITECTURE §5 末）；完整估值情境見 T-206。本任務為 T-301 異常規則與 Phase 2 條件評估提供 metric 來源。