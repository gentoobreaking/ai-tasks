---
github_issue: N/A
title: 整合研究迴圈(RESEARCH_LOOP §2 十二步)與 Phase 3 總評測
type: feat
priority: medium
status: pending
depends_on:
- T302-gap-analysis-planner
- T303-budget-queue-stops
- T304-counter-pass-contradictions
- T305-human-gate-bot
- T306-rule-calibration
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T307 - 整合研究迴圈與 Phase 3 總評測

## 目標
`engine/loop/cycle.py`：`run_cycle(symbol, as_of)` 實作 RESEARCH_LOOP §2 的 12 步主循環；以 FakeLLM + 合成資料跑通，並以評測證明 Phase 3 總驗收。

## 驗收標準
- [ ] `run_cycle(symbol, as_of)` 實作 12 步：(1) Observe（Gateway→Evidence→Claim→驗證）→ (2) Detect（rules + staleness + thesis conditions → signals）→ (3) Gap Analysis → (4) Plan（Planner → 去重 → 優先級 → 預算 → QUEUED tasks）→ (5) Execute（worker 領取任務；Researcher 依 task.spec）→ (6) Verify（T-103）→ (7) Counter-pass（T-304A）→ (8) Contradiction（T-304B/C）→ 必要時衍生子任務（受限）→ (9) Propose（Thesis 提案）→ (10) Gate（T-201/T-305）→ (11) Version（T-202）→ (12) Complete?（T-303 停止條件；否則回 4，受預算限制）
- [ ] 整合測試：以 FakeLLM + 合成資料跑完整循環，檢驗每一步的狀態與 `task_event`；另有一組 live 冒煙測試（小預算）
- [ ] Phase 3 總驗收全項通過：植入異常規則召回率 100%、誤報經人工審可接受（負例不觸發）；植入矛盾找出率 ≥ 90%、cause 分類正確率 ≥ 80%；預算壓力測試上限 100% 被遵守、無失控迴圈；Planner 評分平均 ≥ 4 且 ≥ 70% 任務各項 ≥ 4；所有 Thesis 轉換提案皆有 `counter_pass_done` 或信心上限 LOW；Gate 流程端到端通過（非白名單與重放被拒）；優先級與 dedup_key 皆由程式決定（測試證明 LLM 無法改變）
- [ ] `docs/known_gaps.md` 更新；PHASE3 文件的 `[暫定]`/`[待決]` 逐項回寫結論
- [ ] `make check` 全綠

## 備註
規格：RESEARCH_LOOP §2、PHASE3 T-307 與總驗收清單。hypothesis 觸發是核心，但線索由規則產生，LLM 只負責把線索轉成問題與假設（§1）。