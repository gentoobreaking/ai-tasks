---
github_issue: N/A
title: Memo 追溯率檢查器(100% 規則,TraceReport)
type: feat
priority: high
status: pending
depends_on:
- T106-synthesizer-renderer
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T107 - Memo 追溯率檢查器

## 目標
以程式確認備忘錄 100% 可追溯。交付 `engine/agents/traceability.py`（TraceReport）。

## 驗收標準
- [ ] 解析渲染後 Markdown 的所有數字 token（含百分比、金額、倍數、小數）；排除：日期、期間名稱、章節編號、證據清單表格中的 ID
- [ ] 每個數字必須對應到：該句引用的 Claim 的格式化值，或 `metric_refs` 的 Metrics 輸出（格式化值）；找不到 → 違規
- [ ] 檢查每個 Claim 引用的來源 tier（數值引用須 T0/T1）與 `published_at <= as_of`
- [ ] 輸出 `TraceReport`：總數字數、已對應數、違規清單、數值來源 tier 分布
- [ ] 違規 > 0 → 備忘錄不得標為「已發佈」，CLI 非零 exit
- [ ] 作為 CI 檢查整合至 T-110 的端到端測試
- [ ] 測試：植入未引用數字、錯誤對應、百分比格式差異、日期誤判、tier 違規
- [ ] 驗收：追溯率 100%，違規 0（對 T-110 產出的備忘錄）

## 備註
規格：PHASE1 T-107、DATA_MODEL §6 不變條件 3（Memo 中每個數字都能對應到 VERIFIED Claim 或 Metrics Engine 輸出）。對應 KPI：Numeric Traceability = 100%（RESEARCH_LOOP §12）。