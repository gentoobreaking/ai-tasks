---
github_issue: N/A
title: 修復事件觸發與預測追蹤 CLI（event placeholder、prediction 子命令消失）
type: fix
priority: high
status: pending
depends_on:
- T401-scheduling-event-triggers
- T402-prediction-forward-tracking
- T415-project-structure-refactor
- T420-telegram-gate-security-wiring
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T422 - 修復事件觸發與預測追蹤 CLI

## 目標
補回 T415 重構時遺失的 `event` 與 `prediction` CLI 行為：事件建立研究任務與 P0 推播、預測 register/realized/list/score 的完整前向追蹤流程。

## 現狀分析
- `engine/services/cli_commands.py:349-352` 的 `cmd_event` 只印 placeholder，沒有建立 `TaskIn`、沒有寫 `task_event`、沒有 P0 推播。
- Event parser 只保留 `--symbol`、`--event-type`；舊版還有 `--question`、`--priority`、`--as-of`（`git show 7f573f6^:engine/run.py` 約 500-650 行）。
- `cmd_prediction`（`cli_commands.py:355-368`）只支援單一 register，直接呼叫 `repo.put_prediction`；舊版有 `register/realized/list/score` 四個子命令，並使用 `engine.metrics.prediction` 的 `register_prediction`、`record_realized`、`compute_brier_score`、`compute_interval_hit_rate`、`error_analysis`。
- Parser 缺少 `prediction` 子命令與 `--research-version`；目前 `research_version=1` 寫死。
- 舊版 event 的 dedup_key 為 `sha256(symbol:event_type:as_of)[:16]`，P0 會經 Notifier 推播；重構後全部消失。

## 實作計畫
1. 補回 event parser：`--question`（required）、`--priority`（預設 P2）、`--as-of`（預設 now）。
2. `cmd_event`：
   - 以 `_parse_as_of` 計算 as_of，建立穩定 dedup_key。
   - 建立 `TaskIn(status="QUEUED", trigger="event", spec={"event_type": ...})`，寫入 `repo.put_task` 與 `repo.write_task_event`。
   - `priority == "P0"` 時建立 `GateMessage(msg_type="p0_signal")`，經 T420 factory 推播；未設定憑證時印出提示且不視為失敗。
   - 重複事件（同 dedup_key）需維持冪等，不得建立重複任務。
3. 補回 prediction parser：`register/realized/list/score` 與 `--research-version`、`--prediction-id`、`--realized`、`--scored-at`、`--symbol`。
4. `cmd_prediction` 改用 `engine.metrics.prediction` 的函式；`list` 以表格輸出，`score` 輸出 Brier score、區間命中率、到期數與品質問題數。
5. 補測試：`tests/unit/test_event_cli_args.py`、`tests/unit/test_prediction_cli_args.py` 驗證 parser；`tests/integration/test_event_prediction_cli.py` 驗證任務建立、dedup、P0 推播呼叫、prediction 四子命令。
6. E2E 由 T424 的 CLI 測試框架統一覆蓋，本任務先提供可被呼叫的穩定介面。

## 驗收標準
- [ ] `event --symbol 2330 --event-type monthly_revenue --question "..." --priority P0` 會建立 1 筆 task 與 1 筆 task_event，並呼叫 Notifier 一次（以 fake 驗證）。
- [ ] 同 symbol/event_type/as_of 連續執行兩次，task 數量不增加（冪等）。
- [ ] 未設定 Telegram 憑證時，P0 event 仍成功建立任務，並印出「未設定憑證，已略過推播」，回傳 0。
- [ ] `prediction register --research-version 2 ...` 寫入的 research_version 為 2，不是寫死 1。
- [ ] `prediction realized`、`prediction list`、`prediction score` 皆可執行，且 score 輸出包含 Brier score 與區間命中率。
- [ ] 新增測試覆蓋 event 與 prediction 全部子命令；`uv run pytest -q` 0 failed、0 error。
- [ ] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- P0 推播使用 T420 的 `build_notifier_from_env()`，不要在 `cli_commands.py` 內重建 Notifier。
- 若 `TaskIn` 的 dedup 約束在 DB 層已存在，仍需在 CLI 層捕捉 unique violation 並回傳既有任務。
- 對應 T401/T402 驗收與 `docs/RESEARCH_LOOP.md` 事件／預測章節。
