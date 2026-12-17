---
github_issue: N/A
title: mypy 階段性 baseline 收斂（清除 T427 overrides）
type: refactor
priority: medium
status: pending
depends_on:
- T427-mypy-gate-remediation
- T436-dead-code-cleanup
- T438-type-ignore-exception-cleanup
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-17
updated: 2026-12-17
blocked_on: []
---

# T440 - mypy 階段性 baseline 收斂（T427-followup）

## 目標
逐模組清除 T427 在 `pyproject.toml` 建立的 mypy `ignore_errors` baseline overrides，讓 strict 模式（保留 `warn_unreachable = true`）真正覆蓋整個 `engine`，且不新增 `type: ignore` 或放寬設定。

## 現狀分析
- T427（2026-12-17）已讓 `uv run mypy engine` 回傳 0：`engine/services/`、`engine/run.py`、`engine/store/repository/` 為 strict 0 errors；其餘 34 個模組共 175 errors 以逐模組 `[[tool.mypy.overrides]]` 的 `ignore_errors = true` 階段性豁免，錯誤數與追蹤見 `docs/known_gaps.md`「mypy 階段性 baseline」表格。
- `engine/tests/mocks/mock_repository.py`（32 errors）為未被引用的 dead code，將由 T436 刪除/搬移；其餘 errors 以 `engine/planner`、`engine/worker`、`engine/integrity`、`engine/versions`、`engine/agents`、`engine/gateway/providers`、`engine/thesis`、`engine/metrics`、`engine/parsers` 等模組為主。
- `T438` 會先收斂 `type: ignore` 與 `except Exception`，可能同步降低部分模組錯誤數。

## 實作計畫
1. 依 `docs/known_gaps.md` 表格逐模組修正型別，優先從錯誤數少或共用介面（`object` → 具體型別、`Any` 收斂）著手；每次修正後同步刪除或降低 `pyproject.toml` 對應 override 的錯誤數註解。
2. 若某模組已 0 errors，移除其 `[[tool.mypy.overrides]]`；不得加入新的模組 override。
3. 保留 `strict = true` 與 `warn_unreachable = true`；不得以新增 `# type: ignore` 或 `cast` 掩蓋可由型別修正的問題（例外需附理由）。
4. 更新 `docs/known_gaps.md`「mypy 階段性 baseline」表格與 `pyproject.toml` 註解，確認剩餘錯誤數與實際輸出相符。
5. 以 `uv run mypy engine`、`uv run ruff check .`、`uv run ruff format --check .`、`uv run pytest -q` 驗證。

## 驗收標準
- [ ] `pyproject.toml` 沒有 `[[tool.mypy.overrides]]` 的 `ignore_errors = true`（或僅剩經使用者核可且附期限/理由的極少數豁免）。
- [ ] `uv run mypy engine` 在 strict + `warn_unreachable = true` 下回傳 0，且無模組被 `ignore_errors` 隱藏。
- [ ] `docs/known_gaps.md`「mypy 階段性 baseline」表格已更新為全部清除或與實際剩餘錯誤一致。
- [ ] `uv run ruff check .`、`uv run ruff format --check .` 通過。
- [ ] `uv run pytest -q`：0 failed、0 error。

## 備註
- T427 原始基線：348 errors / 47 files（含非法套件名與 golden `__init__.py`）；T427 修正 services/CLI/repository 與 Golden package 後剩 175 errors / 34 files 進入 baseline。
- 若 T436 已刪除 `engine/tests/mocks/mock_repository.py`，記得移除其 override 與表格列。
