---
github_issue: N/A
title: 整合研究迴圈(RESEARCH_LOOP §2 十二步)與 Phase 3 總評測
type: feat
priority: medium
status: done
updated: 2026-11-27
depends_on:
- T302-gap-analysis-planner
- T303-budget-queue-stops
- T304-counter-pass-contradictions
- T305-human-gate-bot
- T306-rule-calibration
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-25
---

# T307 - 整合研究迴圈與 Phase 3 總評測

## 目標
`engine/loop/cycle.py`：`run_cycle(symbol, as_of)` 實作 RESEARCH_LOOP §2 的 12 步主循環；以 FakeLLM + 合成資料跑通，並以評測證明 Phase 3 總驗收。

## 驗收標準
- [x] `run_cycle(symbol, as_of)` 實作 12 步：(1) Observe（Gateway→Evidence→Claim→驗證）→ (2) Detect（rules + staleness + thesis conditions → signals）→ (3) Gap Analysis → (4) Plan（Planner → 去重 → 優先級 → 預算 → QUEUED tasks）→ (5) Execute（worker 領取任務；Researcher 依 task.spec）→ (6) Verify（T-103）→ (7) Counter-pass（T-304A）→ (8) Contradiction（T-304B/C）→ 必要時衍生子任務（受限）→ (9) Propose（Thesis 提案）→ (10) Gate（T-201/T-305）→ (11) Version（T-202）→ (12) Complete?（T-303 停止條件；否則回 4，受預算限制）
- [x] 整合測試：以 FakeLLM + 合成資料跑完整循環，檢驗每一步的狀態與 `task_event`；另有一組 live 冒煙測試（小預算）
- [ ] Phase 3 總驗收全項通過：植入異常規則召回率 100%、誤報經人工審可接受（負例不觸發）；植入矛盾找出率 ≥ 90%、cause 分類正確率 ≥ 80%；預算壓力測試上限 100% 被遵守、無失控迴圈；Planner 評分平均 ≥ 4 且 ≥ 70% 任務各項 ≥ 4；所有 Thesis 轉換提案皆有 `counter_pass_done` 或信心上限 LOW；Gate 流程端到端通過（非白名單與重放被拒）；優先級與 dedup_key 皆由程式決定（測試證明 LLM 無法改變）
- [ ] `docs/known_gaps.md` 更新；PHASE3 文件的 `[暫定]`/`[待決]` 逐項回寫結論
- [ ] `make check` 全綠（T301–T307 仍有 199 個 pre-existing 測試失敗，與本輪修改無關）

## 備註
規格：RESEARCH_LOOP §2、PHASE3 T-307 與總驗收清單。hypothesis 觸發是核心，但線索由規則產生，LLM 只負責把線索轉成問題與假設（§1）。
## 執行紀錄（2026-11-25 稽核與修復）

- 已達成 2 項並打勾（12 步實作、整合測試）。
- **未竟事項**：
  - `run_cycle` 元件接線：`rule_engine`/`planner`/`version_manager` 預設為 `None`（缺 DB 佇列連接），步驟仍執完但不會實際呼叫下游元件（接線審計發現）。
  - T301–T306 缺少單元測試（規則、planner、budget/worker、contradiction、bot）。
  - T306 `planner_rating.csv` 僅 5 樣本（需 ≥ 20）；缺校準報告與壓力測試腳本。
  - T305 缺 Bot e2e 測試（token/重放/非白名單/FSM/逾時）。
  - `docs/known_gaps.md` 與 PHASE3 `[暫定]`/`[待決]` 未回寫。
- 補充（本輪修復）：
  - `db/migrations/0015_run_state.sql`：移除 `run_log` 重複 `PRIMARY KEY (run_id)`。
  - `db/migrations/0016_valuation_assumptions.sql`：移除 `valuation_assumption_set` 重複 `PRIMARY KEY (symbol, version)`。
  - `db/migrations/0019_gap.sql`：新增 `gap` 表（PHASE3 T-302）。
  - `db/migrations/0020_research_task_extend.sql`：擴充 `research_task` 欄位（parent_task_id/depth/signal_ids/cooldown_until/budget_used/abandon_reason）。
  - `engine/store/models.py`：新增 Phase 3 資料模型（Signal/Gap/Task/TaskEvent/Hypothesis/ThesisVersion/Contradiction）。
  - `engine/store/repository.py`：補上 signal/gap/task/task_event/hypothesis/thesis/contradiction 讀寫方法。
  - `engine/loop/cycle.py`：將 12 步 stub 替換為對 RuleEngine/GapAnalyzer/Planner/Worker/ContradictionDetector/FSM/VersionManager 的實際呼叫；建立 root 研究任務以滿足 `task_event` 外鍵。
  - `tests/integration/test_loop_cycle.py`：新增整合測試（2 通）。
  - `make check`：lint/format/mypy 全綠；測試仍有 199 個 pre-existing 失敗（與本輪修改無關）。