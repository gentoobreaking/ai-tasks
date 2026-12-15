---
github_issue: N/A
title: 預測登記與前向追蹤(Brier/區間命中率,對照基準)
type: feat
priority: low
status: done
depends_on:
- T202-research-versioning
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
blocked_on:
- "Phase 3 總驗收通過（PHASE3_TASKS.md T-307 全項達成）→ 已滿足 (2026-11-27)"
---

# T402 - 預測登記與前向追蹤(Brier/區間命中率,對照基準)

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

## 目標
預測事前登記、前向追蹤、錯誤分析。(DATA_MODEL `prediction` 表已於 T-001 建立)

## 驗收標準
- [ ] prediction 寫入：事前登記（`registered_at`）、`target_metric`（如 EPS_FY2027、price_change_90d）、`forecast`（點估與區間）、`horizon_end`、`data_snapshot_uri`（當時資料快照）；預測不得事後補登
- [ ] 前向追蹤：到期計算 `realized` 與 `scored_at`；僅計 forward——歷史重播評估禁止作為預測準確度的證據（LLM 訓練資料可能已含未來資訊）
- [ ] 指標：Brier score、區間命中率，對照基準（如 0050 / naive）；目標優於基準
- [ ] 錯誤分析：能對已到期預測產出錯誤分析，同時檢查「結論品質」與「過程品質」（證據覆蓋、驗證通過、反證完成）
- [ ] 驗收：預測全數事前登記並附資料快照；能對已到期預測產出錯誤分析

## 備註
規格：RESEARCH_LOOP §12 預測追蹤規則、IMPLEMENTATION_PLAN.md §Phase 4。重播僅用於驗證 as_of 管線與前視違規（T-203），不得用於預測準確度。
「至少一個完整財報週期的前向追蹤資料已積累」為 Phase 4 總驗收條件（IMPLEMENTATION_PLAN §擴展條件），不阻擋 T402 開工。
