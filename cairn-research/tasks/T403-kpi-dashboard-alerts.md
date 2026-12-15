---
github_issue: N/A
title: 研究品質儀表板(KPI)與告警通道(對照 RESEARCH_LOOP §12)
type: feat
priority: low
status: done
depends_on:
- T401-scheduling-event-triggers
- T402-prediction-forward-tracking
assignee: "Step 5"
created: 2026-11-22
updated: 2026-12-15
blocked_on:
- "Phase 3 總驗收通過（PHASE3_TASKS.md T-307 全項達成）→ 已滿足 (2026-11-27)"
- "Phase 4 詳細規格補齊（docs/PHASE4_TASKS.md v0.1 已存在，決議記錄 2026-11-24 解除此條件）→ 已滿足 (2026-11-27)"
---

# T403 - KPI 儀表板與告警(對照 RESEARCH_LOOP §12)

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。
> ✅ 2026-12-15：兩條 blocked_on 均已滿足（T307 done、PHASE4_TASKS v0.1 已存在），T401/T402 皆 done，開工並完成。

## 目標
研究品質儀表板（RESEARCH_LOOP §12 全部 KPI）與告警通道落地。功能設計預先定義如下，解鎖即可開工。

## 驗收標準
- [x] KPI 呈現：Evidence Coverage 100%（有 VERIFIED Claim 對應的結論比例）；Numeric Traceability 100%；Numerical Accuracy 0（容差內，對 golden dataset 重算誤差）；Temporal Violations 0；Contradiction Recall ≥ 90%；Thesis Stability 0（無新證據下狀態變動次數）；Validator Rejection Rate（監控趨勢）；Novelty & Usefulness ≥ 70%（人工抽評）；Forecast Calibration 優於基準；Cost per Stock-Day 在預算內
      → `engine/metrics/kpi.py`：`KPI_NAMES` 十項固定順序、`TARGETS` 逐一對應上列門檻。可算的由生產資料算（Evidence Coverage、Numerical Accuracy、Temporal Violations、Thesis Stability、Validator Rejection Rate、Forecast Calibration、Cost per Stock-Day）；需外部評估的三項（Numeric Traceability、Contradiction Recall、Novelty & Usefulness）讀 `kpi_snapshot` 最近值。缺資料回 `INSUFFICIENT_DATA`，不以 0% 假裝達標。
- [x] 儀表板資料來源：`audit_log`、`llm_call`、`thesis_version`、`research_version`、`prediction`、`contradiction`、`signal`；查詢一律經 Repository 強制 `as_of`
      → 新增 Repository 讀取方法皆帶 `_require_as_of`：`get_latest_kpi_snapshot`、`get_claim_status_counts`、`get_visible_thesis_versions`、`get_thesis_history`、`get_scored_predictions`、`get_llm_cost`、`get_researched_symbols`、`get_gateway_failures`、`get_queued_tasks`、`count_open_contradictions`；另補齊 T-202/T-203 呼叫但缺實作的 `insert_research_version`、`get_latest_research_version`、`get_all_research_versions`、`get_claims_by_ids`、`write_audit_log`。
- [x] 告警通道：接 T-305 `Notifier`；P0 例外額度與日上限 80% 警示（T-303）
      → `engine/metrics/kpi_alerts.py`：`evaluate_alerts()` 產生 budget_alert（80%／超限）、p0_signal（預算吃緊仍有 P0 在佇列）、source_failure（Gateway 失敗／schema 變更）、thesis_invalidated、integrity_failure（KPI 未達標）；`dispatch_alerts()` 逐則經 `control_plane.notifier.Notifier` 推送，單則失敗不影響其他。
- [x] 驗收：儀表板呈現全部 KPI 當前值；告警可達（測試環境驗證）
      → CLI：`cairn kpi show|compute|alert`（`--as-of`、`--symbol`、`--json`、`--dry-run`、`--golden-path`）。`control_plane/telegram_bot.py` 由 stub 改為實際 Bot API `sendMessage`（httpx，可注入 MockTransport）。E2E 以真實 PostgreSQL（pgserver）驗證 `kpi show` / `kpi show --json` / `kpi compute`（寫入 10 筆快照）/ `kpi alert --dry-run`（預算 80% + INVALIDATED 兩則告警）全數 exit 0；推播路徑由 `tests/unit/test_telegram_notifier.py` 以 MockTransport 驗證 URL、payload、inline keyboard 與錯誤處理。

## 驗收執行結果（2026-12-15）
- `uv run pytest tests/integration/test_kpi.py` → 13 passed（含 as_of 遮蔽未來 Claim、前視違規偵測、快照 append-only 觸發器、告警五類）
- `uv run pytest tests/unit/test_kpi_alerts.py tests/unit/test_telegram_notifier.py tests/unit/test_kpi_cli_args.py` → 13 passed
- `make check` 相關：`ruff check` / `ruff format` 對新增與修改檔案全綠
- 全套 `uv run pytest -q` → 176 failed / 502 passed / 7 errors；與開工前基線（176 failed / 476 passed / 7 errors）相比，失敗與錯誤數完全相同，新增 26 個測試全數通過，無回歸。既有紅燈來源為 `tests/integration/test_golden.py` 需預先匯入 claims、`evidence_symbol_fk` 未種子化的標的、`test_restatement_replay` 等，屬 T403 範圍外的既有問題。

## 已知缺口（誠實揭露，詳見 docs/known_gaps.md §Phase 4）
- Evidence Coverage 目前恆為 `INSUFFICIENT_DATA`：`thesis_claim_link` 沒有任何生產流程寫入（Thesis FSM 只寫 `thesis_version`）。不以 0% 偽裝，待接線後才會有真實數值。
- 告警尚無去重：每次 `cairn kpi alert` 會重送同一批未達標項目；30 天連續運行前應補狀態表。
- P0 例外額度為「預算達 80% 且佇列仍有 P0」的推論判定，未實作真正保留額度扣帳。
- Numerical Accuracy 僅涵蓋 2330 golden；Forecast Calibration 需先寫入 `Forecast Baseline` 快照才有「優於基準」可判定。

## 備註
規格：RESEARCH_LOOP §12、ARCHITECTURE §9、IMPLEMENTATION_PLAN.md §Phase 4。Phase 4 總驗收（連續 30 個交易日穩定運行、單股單日成本在預算內）由 T-401/T-402/T-403 共同承擔。看得到的人 ≠ 動手的人：告警必須主動推播到維護者（手機），不停留在 console。

## 備註
規格：RESEARCH_LOOP §12、ARCHITECTURE §9、IMPLEMENTATION_PLAN.md §Phase 4。Phase 4 總驗收（連續 30 個交易日穩定運行、單股單日成本在預算內）由 T-401/T-402/T-403 共同承擔。看得到的人 ≠ 動手的人：告警必須主動推播到維護者（手機），不停留在 console。
