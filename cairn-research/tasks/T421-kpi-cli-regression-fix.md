---
github_issue: N/A
title: 修復 KPI CLI 回歸（show 型別錯誤、compute/alert/snapshot placeholder、list/gate 消失）
type: fix
priority: high
status: pending
depends_on:
- T403-kpi-dashboard-alerts
- T415-project-structure-refactor
- T420-telegram-gate-security-wiring
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T421 - 修復 KPI CLI 回歸

## 目標
補回 T415 重構時從 `engine/run.py` 搬到 `engine/services/cli_commands.py` 卻遺失的 KPI 子命令行為，讓 `cairn kpi show/compute/alert/snapshot/list/gate` 真正可執行，並修正 `show` 的執行期 TypeError。

## 現狀分析
- `engine/services/cli_commands.py:374` 呼叫 `service.list_kpi_snapshots(symbol=args.symbol, limit=args.limit)`；但 `engine/services/kpi_service.py:17-23` 的簽名只有 `kpi_name`、`limit`，執行即 `TypeError`。
- `kpi compute`（`cli_commands.py:378-380`）、`kpi alert`（382-384）、`kpi snapshot`（386-388）目前只印 `（placeholder）` 並回傳 0。
- Parser 只保留 `show/compute/alert/snapshot`；舊版 `kpi list`、`kpi gate` 與 `show/compute` 的 `--golden-path` 消失，`alert` 的 `--as-of` 也不見。
- 舊版完整實作可對照 `git show 7f573f6^:engine/run.py` 的 `_cmd_kpi`（約 1230-1330 行）：`compute_all`、`persist_snapshots`、`dashboard_as_dict`、`format_dashboard`、`evaluate_alerts`、`dispatch_alerts`、`upsert_kpi_snapshot`、`list_valuation_gates`。
- `kpi_snapshot` 表沒有 symbol 欄位（`db/migrations/0025_kpi_snapshot.sql`），因此 `show --symbol` 應是「計算該 symbol 的 dashboard」，不是查 snapshot 表。

## 實作計畫
1. 修正 `KPIService`：`list_kpi_snapshots` 保持 `kpi_name`/`limit`；另加 `compute_dashboard`、`persist_dashboard`、`list_valuation_gates` 等服務方法，CLI 不再直接碰 metrics 函式。
2. `cmd_kpi show`：依 `--as-of`、`--symbol`、`--golden-path` 呼叫 `compute_all`，以 `format_dashboard` 或 `dashboard_as_dict` 輸出；不得呼叫 `list_kpi_snapshots(symbol=...)`。
3. `cmd_kpi compute`：計算後 `persist_snapshots`，輸出寫入筆數與 dashboard。
4. `cmd_kpi alert`：`evaluate_alerts` 後 `--dry-run` 印 JSON；非 dry-run 經 T420 factory 取得 Notifier，未設定憑證時回傳 1 並印出告警內容，不可假裝成功。
5. `cmd_kpi snapshot`：以 `--target`（保留 `--kpi-target` 別名）解析 JSON，呼叫 `repo.upsert_kpi_snapshot`。
6. 補回 `kpi list`（依 `--kpi-name` 過濾）與 `kpi gate`（依 `--symbol` 過濾）子命令與 parser 參數。
7. 補測試：`tests/unit/test_kpi_cli_args.py` 驗證所有子命令參數；新增 `tests/integration/test_kpi_cli.py` 以 pgserver + `Repository` 驗證 show/compute/snapshot/list/gate 的輸出與 DB 寫入；alert dry-run 用 fake Notifier。

## 驗收標準
- [ ] `uv run python -m engine.run kpi show --symbol 2330 --as-of 2026-09-30 --json` 不再拋 `TypeError`，輸出可解析 JSON。
- [ ] `kpi compute` 會實際寫入至少 1 筆 `kpi_snapshot`（以 seeded fixture 驗證），並印出寫入筆數。
- [ ] `kpi alert --dry-run` 輸出 JSON；非 dry-run 在無 `TELEGRAM_BOT_TOKEN`/白名單時回傳 1，且有明確錯誤訊息。
- [ ] `kpi snapshot --kpi-name X --kpi-value '{"v":1}' --target '{"t":2}' --met` 寫入成功，查詢 `kpi list --kpi-name X` 可看到該筆。
- [ ] `kpi gate --symbol 2330` 可列出估值閘門紀錄（空清單時回傳 0 並印「無估值閘門紀錄」）。
- [ ] 新增測試至少覆蓋上述 6 個子命令；`uv run pytest -q` 0 failed、0 error。
- [ ] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 本任務只修 KPI；event/prediction 與 watchlist/schedule/briefing 分別由 T422、T423 處理。
- 與 T420 的 Notifier factory 介面耦合；T420 完成後再開工。
- 對應 T403 驗收與 `docs/RESEARCH_LOOP.md §12`。
