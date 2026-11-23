---
github_issue: N/A
title: 研究品質儀表板(KPI)與告警通道(對照 RESEARCH_LOOP §12)
type: feat
priority: low
status: pending
depends_on:
- T401-scheduling-event-triggers
- T402-prediction-forward-tracking
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
blocked_on:
- "Phase 3 總驗收通過（PHASE3_TASKS.md T-307 全項達成）"
- "Phase 4 詳細規格補齊（目前僅 IMPLEMENTATION_PLAN.md 计划級描述，無對應 PHASE4_TASKS.md）"
---

# T403 - KPI 儀表板與告警

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

## 目標
研究品質儀表板（RESEARCH_LOOP §12 全部 KPI）與告警通道落地。功能設計預先定義如下，解鎖即可開工。

## 驗收標準
- [ ] KPI 呈現：Evidence Coverage 100%（有 VERIFIED Claim 對應的結論比例）；Numeric Traceability 100%；Numerical Accuracy 0（容差內，對 golden dataset 重算誤差）；Temporal Violations 0；Contradiction Recall ≥ 90%；Thesis Stability 0（無新證據下狀態變動次數）；Validator Rejection Rate（監控趨勢）；Novelty & Usefulness ≥ 70%（人工抽評）；Forecast Calibration 優於基準；Cost per Stock-Day 在預算內
- [ ] 儀表板資料來源：`audit_log`、`llm_call`、`thesis_version`、`research_version`、`prediction`、`contradiction`、`signal`；查詢一律經 Repository 強制 `as_of`
- [ ] 告警通道：接 T-305 `Notifier`；P0 例外額度與日上限 80% 警示（T-303）
- [ ] 驗收：儀表板呈現全部 KPI 當前值；告警可達（測試環境驗證）

## 備註
規格：RESEARCH_LOOP §12、ARCHITECTURE §9、IMPLEMENTATION_PLAN.md §Phase 4。Phase 4 總驗收（連續 30 個交易日穩定運行、單股單日成本在預算內）由 T-401/T-402/T-403 共同承擔。看得到的人 ≠ 動手的人：告警必須主動推播到維護者（手機），不停留在 console。