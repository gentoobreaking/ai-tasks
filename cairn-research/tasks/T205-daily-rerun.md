---
github_issue: N/A
title: 續跑機制與每日流程(engine.run daily,run_state/run_log)
type: feat
priority: medium
status: pending
depends_on:
- T202-research-versioning
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T205 - 續跑機制與每日流程

## 目標
隔日續跑，不重複、不覆寫。交付 CLI `python -m engine.run daily --symbol 2330`、migration `0010_run_state.sql`（run_state、run_log）。

## 驗收標準
- [ ] 流程 9 步：(1) 讀 run_state（cursor）→ (2) Gateway 增量取得新 Evidence（僅 cursor 之後）→ (3) parse → validate → 新 Claim 狀態更新 → (4) 若無新的 VERIFIED Claim → 記錄 run_log（outcome=NOOP），結束，不呼叫任何 LLM → (5) 評估全部 Thesis 條件 → 產生轉換提案（程式）→ (6) 若有提案或需要補充研究 → 觸發 run_role（受預算限制）→ Reviewer → Synthesizer → (7) FSM apply / Gate → (8) 依 T-202 判定是否建立新版本 → (9) 更新 run_state
- [ ] 冪等：以 `(symbol, as_of_bucket, input_hash)` 為 run key；重複執行不產生重複版本或重複 LLM 呼叫
- [ ] 中斷恢復：每步驟後更新 `run_log.summary`；重新啟動從未完成步驟繼續
- [ ] 不重複研究：已 DONE 的 research_task（Phase 3）與已處理的 Evidence 不再處理
- [ ] NOOP 路徑不得呼叫 LLM（以測試中 FakeLLM 呼叫計數 = 0 斷言）
- [ ] 測試：NOOP、增量、冪等、中斷恢復、重複執行
- [ ] 驗收：連續兩天（以合成資料模擬）執行：第二天沒有新證據 → 無新版本、無 LLM 呼叫；有新證據 → 新版本且舊版完整保留

## 備註
規格：PHASE2 T-205。對應 KPI：Thesis Stability（無新證據下狀態變動 = 0）。T-207 穩定性測試依賴本任務的執行框架。