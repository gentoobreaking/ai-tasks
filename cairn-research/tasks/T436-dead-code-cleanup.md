---
github_issue: N/A
title: 重複抽象層與 dead code 清理（abstract_repository、engine/tests mock、legacy CLI）
type: refactor
priority: medium
status: pending
depends_on:
- T427-mypy-gate-remediation
- T434-config-env-alignment
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T436 - 重複抽象層與 dead code 清理

## 目標
移除或整併沒有被使用的重複抽象層、測試 mock 與 legacy CLI 入口，降低維護負擔與 mypy/coverage 噪音。

## 現狀分析
- `engine/store/repository/abstract_repository.py`（123 行）沒有任何 import；實際被 `Repository` 與 `MockRepository` 繼承的是 `engine/store/abstract_repository.py`（454 行）。`engine/store/repository/__init__.py` 的 docstring 仍列重複檔。
- `engine/tests/mocks/mock_repository.py`（265 行）沒有任何 importer，覆蓋率 0%，卻被 mypy 掃到（27 errors）。
- `engine/thesis/run.py`、`engine/versions/run.py`、`engine/worker/run.py` 覆蓋率 0%，與 `engine.run` CLI 並存；需確認是否 deprecated。
- `engine/gateway/snapshot.py` 的 `S3SnapshotStore` 是否保留由 T434 決定；本任務不重複處理。
- `.artifacts/` 的清理由 T437 處理。

## 實作計畫
1. 刪除 `engine/store/repository/abstract_repository.py`；更新 `engine/store/repository/__init__.py` docstring，只指向 `engine/store/abstract_repository.py`。
2. `engine/tests/mocks/mock_repository.py` 二選一：
   - 移動到 `tests/mocks/mock_repository.py`，修正型別並在至少 1 個單元測試實際使用；或
   - 直接刪除，並移除 `engine/tests/` 空套件。
   - 不可保留「0% 且無人使用」的檔案。
3. Legacy CLI 入口決策：
   - 對 `engine/thesis/run.py`、`engine/versions/run.py`、`engine/worker/run.py` 建立處置表：保留（由 T432 補測試）或移除（功能已由 `engine.run` 覆蓋）。
   - 若移除，更新 README、`pyproject.toml` scripts、任何 `python -m engine.*` 文件與測試。
4. 以 `rg` 確認沒有殘留 import、docstring 或測試引用；更新 `docs/known_gaps.md` 的 dead code 段落。
5. 執行 `uv run mypy engine` 與 `uv run pytest -q`，確認刪除後沒有回歸。

## 驗收標準
- [ ] 全 repo 只剩一個 `AbstractRepository` 定義（`engine/store/abstract_repository.py`）。
- [ ] `engine/store/repository/abstract_repository.py` 已刪除，docstring 不再提及。
- [ ] `engine/tests/mocks/mock_repository.py` 已刪除或移到 `tests/mocks/` 且被至少 1 個測試使用；`engine/tests/` 不再有無人使用的生產套件。
- [ ] `engine/thesis/run.py`、`engine/versions/run.py`、`engine/worker/run.py` 皆有明確處置（保留且有測試，或移除且文件更新）。
- [ ] `rg "repository.abstract_repository|engine.tests"` 無殘留引用。
- [ ] `uv run mypy engine` 回傳 0；`uv run pytest -q` 0 failed、0 error；ruff 通過。

## 備註
- 刪除檔案前先確認沒有動態 import（`importlib`、字串路徑）。
- 若 `MockRepository` 對 T430/T432 的測試有價值，優先移到 `tests/mocks/` 並修正，而不是直接刪除。
- 與 T427 的 mypy baseline 互動：刪除後記得同步移除對應 override/錯誤數。
