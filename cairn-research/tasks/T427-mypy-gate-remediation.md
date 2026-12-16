---
github_issue: N/A
title: 修復 mypy 品質閘門（非法套件名、services/CLI 型別、階段性 baseline）
type: fix
priority: high
status: pending
depends_on:
- T420-telegram-gate-security-wiring
- T421-kpi-cli-regression-fix
- T422-event-prediction-cli-fix
- T423-watchlist-schedule-briefing-cli-fix
- T425-telegram-briefing-notifier
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T427 - 修復 mypy 品質閘門

## 目標
讓 `uv run mypy engine` 真正可執行並回傳 0，而不是第一步就被非法套件名中止；優先修好 services/CLI 的型別錯誤，其餘模組以可追蹤的階段性 baseline 管理，避免 `make check` 永遠紅燈。

## 現狀分析
- `uv run mypy engine` 立即失敗：`engine/eval/golden/2330/__init__.py` 讓 mypy 認為 `2330` 是套件名，錯誤訊息為「2330 contains __init__.py but is not a valid Python package name」。
- 排除 golden 目錄後：`uv run mypy engine --exclude 'engine/eval/golden'` 仍有 **348 errors / 47 files**。
- 錯誤最多的檔案（2026-12-16 實測）：
  - `engine/planner/planner.py` 44
  - `engine/services/research_service.py` 34
  - `engine/tests/mocks/mock_repository.py` 27
  - `engine/store/repository/instrument_repository.py` 25
  - `engine/agents/research_questions.py` 23
  - `engine/worker/budget.py` 22
- 其中已包含真實 bug：`engine/services/cli_commands.py:374` 的 `list_kpi_snapshots(symbol=...)`（由 T421 修復）。
- `Makefile` 的 `check` 目標與 `SECURITY.md` 都要求 mypy，但目前無法通過。

## 實作計畫
1. 移除 `engine/eval/golden/2330/__init__.py`（golden 資料以檔案路徑載入，不需要套件）；確認 `engine/eval/golden/__init__.py` 不影響 mypy。
2. 先讓 `engine/services/`、`engine/run.py`、`engine/store/repository/` 在 strict 模式下 0 errors；T421-T423 已修的 CLI bug 不得回歸。
3. 對其餘模組採階段性 baseline：
   - 在 `pyproject.toml` 的 `[[tool.mypy.overrides]]` 逐模組設定 `ignore_errors = true`，**不得**用全域 `ignore_errors`。
   - 每個 override 旁以註解標記目前錯誤數與追蹤任務（例如 `# TODO(T427-followup): 44 errors`）。
   - 在 `docs/known_gaps.md` 新增「mypy 階段性 baseline」表格：模組、錯誤數、原因、預計清理任務。
4. 修正 `engine/tests/mocks/mock_repository.py` 的 27 個錯誤（若 T436 決定刪除，則直接移除該檔並從 baseline 排除）。
5. 確認 `warn_unreachable = true` 保留；不可為了清零而關閉 strict 或 `warn_unreachable`。
6. 補一個 CI 可執行的最小驗證：`uv run mypy engine` 回傳 0；`Makefile` 的 `check` 不再因套件名中止。

## 驗收標準
- [ ] 不存在 `engine/eval/golden/2330/__init__.py`，且 golden 測試仍能載入 `golden_2330.yaml`。
- [ ] `uv run mypy engine` 回傳 0，無「not a valid Python package name」錯誤。
- [ ] `engine/services/`、`engine/run.py`、`engine/store/repository/` 沒有 `ignore_errors` override，且 strict 模式 0 errors。
- [ ] `pyproject.toml` 的每個 mypy override 都有錯誤數與追蹤註解；沒有全域 `ignore_errors = true`。
- [ ] `docs/known_gaps.md` 有 baseline 表格，總錯誤數與實際 `mypy` 輸出相符（扣除已忽略模組後為 0）。
- [ ] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。
- [ ] `make check` 可完整跑完（mypy + pytest）。

## 備註
- 本任務允許階段性豁免，但豁免必須可見、可追蹤、不得涵蓋新程式碼；T438 會再收斂 `type: ignore`。
- 若 348 個錯誤無法在一次 session 內清完，先完成 services/CLI/repository 與 baseline，剩餘以 T427-followup 任務處理（完成時在 known_gaps 建編號）。
- 對應 T418 的「品質閘門」與 T419 的格式閘門。
