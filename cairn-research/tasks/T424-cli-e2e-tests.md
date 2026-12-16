---
github_issue: N/A
title: 建立 CLI E2E 測試框架與回歸案例（kpi/event/prediction/watchlist/schedule/briefing）
type: test
priority: high
status: pending
depends_on:
- T421-kpi-cli-regression-fix
- T422-event-prediction-cli-fix
- T423-watchlist-schedule-briefing-cli-fix
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T424 - 建立 CLI E2E 測試框架與回歸案例

## 目標
建立可直接執行 `engine.run.main([...])` 的整合測試框架，覆蓋所有 CLI 子命令，讓 T415 這類「重構後功能默默消失」的回歸在 CI 中立即失敗。

## 現狀分析
- 目前 CLI 測試多為 argparse 參數檢查（如 `tests/unit/test_kpi_cli_args.py`），沒有實際執行命令。
- `tests/integration/conftest.py` 只有 `pg_uri`、`conn`、`migrated_conn`，沒有可直接注入 `Repository` 的 fixture。
- `engine/run.py::main` 會自己讀 `CAIRN_DSN`、建立 `Repository`，並在 `finally` 呼叫 `repo.close()`；直接呼叫會 commit 測試交易，破壞 `migrated_conn` 的 rollback 隔離。
- T415 重構造成 `kpi show` TypeError、event/schedule/briefing placeholder，現有測試完全沒抓到。

## 實作計畫
1. 在 `tests/integration/conftest.py` 新增：
   - `repo(migrated_conn)` fixture：`Repository(migrated_conn)`，測試結束不 close（由 conn rollback）。
   - `cli_env(pg_uri)` fixture：設定 `CAIRN_DSN`、`LLM_MODE=fake`，清理 Telegram 相關環境變數。
   - `run_cli` helper：以 monkeypatch 將 `engine.run.Repository` 換成回傳 `repo` 的 factory，並將 `repo.close` 換成 no-op；再呼叫 `engine.run.main(argv)`。
2. 建立 `tests/integration/test_cli_e2e.py`，至少涵蓋：
   - `kpi show/compute/snapshot/list/gate`（含 `--json`）。
   - `event`（P0 與非 P0、重複 dedup）。
   - `prediction register/realized/list/score`。
   - `watchlist add/list/enable/check/remove`。
   - `schedule list/enable/disable/run`。
   - `briefing run/show`。
   - `thesis backfill-claim-links`（可選，確認既有命令未回歸）。
3. 每個案例斷言：exit code、關鍵 stdout、DB 狀態（task/claim/kpi_snapshot/briefing 等），以及錯誤情境（不存在 symbol、缺參數、未設定憑證）。
4. 將 `run_cli` 也用於至少一個 `--help`/parser smoke test，確保所有子命令仍被注册。
5. 測試不得發真實網路請求；Notifier 以 fake 或 monkeypatch 取代，LLM 固定 fake。

## 驗收標準
- [ ] `tests/integration/test_cli_e2e.py` 至少 20 個測試案例，涵蓋上述所有子命令。
- [ ] 每個 CLI 子命令至少有一個成功案例與一個失敗/邊界案例。
- [ ] `kpi show` 回歸案例會在舊程式碼（`TypeError`）上失敗，在新程式碼上通過。
- [ ] `event` 重複執行兩次只建立 1 筆 task。
- [ ] `briefing run` 產生的檔案存在且內容非空。
- [ ] `uv run pytest tests/integration/test_cli_e2e.py -q`：0 failed、0 error。
- [ ] 全套 `uv run pytest -q`：0 failed、0 error。
- [ ] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 此框架是 T430 覆蓋率補強與 T428 CI 的基礎。
- 若 monkeypatch `Repository` 造成型別問題，可在測試中使用 `cast` 或 Protocol，但不得放寬生產程式碼型別。
- 對應 T415 的回歸教訓：驗收必須測「命令行為」，不能只測 argparse。
