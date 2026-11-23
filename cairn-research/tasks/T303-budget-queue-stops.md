---
github_issue: N/A
title: 預算、佇列與停止條件(Control Plane TS + Python worker,雙層強制)
type: feat
priority: medium
status: pending
depends_on:
- T302-gap-analysis-planner
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T303 - 預算、佇列與停止條件

## 目標
雙層預算強制 + PostgreSQL 任務佇列 + 停止條件；壓力測試下預算上限 100% 被遵守，無失控迴圈。交付 `/control-plane/`（TS：排程器、佇列管理、預算監控）與 `engine/worker/`（budget.py、worker 主程式）。

## 驗收標準
- [ ] 分工（§0.1 [暫定]）：Control Plane（TS）負責排程、任務佇列所有權、預算硬上限、Human Gate 與 Bot、稽核彙總、worker 啟停；Python Research Engine worker 以 `python -m engine.worker` 執行，從 PostgreSQL 佇列領取任務（`FOR UPDATE SKIP LOCKED`），在預算內執行，更新狀態；通訊透過 PostgreSQL（任務表、`task_event` 事件表）與 worker stdout JSON 事件，不建立額外 RPC 服務
- [ ] TS 排程器：`daily`（收盤後）、`weekly`、事件觸發（新 Evidence 進入且 R09 命中）；排程設定檔版本化
- [ ] TS 佇列管理：優先級排序（P0 > P1 > P2 > P3，同級依 score）、併發上限（預設 1~2 個 worker）、每日上限（`daily_cap`：tokens、tasks、費用）
- [ ] TS 預算硬上限：worker 啟動時帶入任務預算（`budget` JSON）；Control Plane 監控 `llm_call` 與 `audit_log`（searches/fetches 計數）；超限或 `wall_seconds` 逾時 → 終止 worker，任務標 `ABANDONED`（`abandon_reason='budget_exceeded|timeout'`）並寫 `task_event`
- [ ] 每日預算耗盡 → 停止領取任務（P0 例外額度：每日保留 20% 給 P0 [暫定]）
- [ ] 費用警示：達日上限 80% 推播（經 T-305 通道）
- [ ] Python `BudgetGuard`（沿用 T-101 `BudgetHandle`）：涵蓋 tokens、searches、fetches、steps、wall_seconds、depth、children；每次 LLM/工具呼叫前檢查
- [ ] 停止條件（任一成立即停）：預算耗盡、`completion_criteria` 達成、連續 2 輪無新增 VERIFIED Claim、`depth ≥ max_depth`（預設 3）
- [ ] 衍生子任務：限制 `max_children`（預設 5）與總深度；子任務繼承父任務剩餘預算的一部分（預設 ≤ 40%）；子任務也走 dedup
- [ ] `completion_criteria` 評估器（程式）：`numeric_validation_passed`（任務內新 Claim 全數通過 T-103 且 V04 重算一致）；`evidence_sources_attached`（每個 finding 至少一個 VERIFIED Claim）；`alternative_explanations_reviewed (>=N)`（hypotheses 中 status 為 supported/refuted/undetermined 的數量 ≥ N）；`thesis_impact_assessed`（已產生 Thesis 提案或明確「無影響」記錄，含理由與引用）
- [ ] 未完成即停止 → `ABANDONED`，把未解問題寫為 Gap（`ABANDONED_TASK`）供下次分析
- [ ] 測試：預算每一維度的超限；wall 逾時終止；失控迴圈壓力測試（FakeLLM 持續要求更多搜尋/衍生子任務，斷言 100% 在上限內停止）；每日上限；P0 保留額度；子任務深度與數量上限
- [ ] 驗收：壓力測試中預算上限 100% 被遵守，無失控迴圈

## 備註
規格：RESEARCH_LOOP §5、PHASE3 §0.1/T-303、§5.1 決策 1（T-303/T-305/T-401 以 TS 實作）。P0 保留比例、預算數字、子任務預算比例 [暫定]，依 Phase 1~2 實測修正後回寫文件。BudgetGuard 與 T-101 BudgetHandle 為同一介面（向下兼容）。