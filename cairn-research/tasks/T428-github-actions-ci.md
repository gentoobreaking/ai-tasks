---
github_issue: N/A
title: 建立 GitHub Actions CI 品質閘門（ruff、mypy、pytest、uv lock）
type: chore
priority: high
status: pending
depends_on:
- T424-cli-e2e-tests
- T427-mypy-gate-remediation
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T428 - 建立 GitHub Actions CI 品質閘門

## 目標
新增 GitHub Actions CI，讓 format/lint/type/test/lock 檢查在每次 push 與 PR 自動執行，避免「本機綠、遠端紅」或「任務標 done 但閘門其實沒跑」。

## 現狀分析
- 專案沒有任何 `.github/` 目錄，也沒有 CI 設定。
- `Makefile` 的 `check` 目標存在，但依賴人工執行；且 mypy 目前在第一步就失敗。
- `pyproject.toml` 已有 pytest、ruff、mypy 設定，`uv.lock` 已提交。
- 測試使用 `pgserver` 啟動真實 PostgreSQL，不需要 Docker service；CI 需確認 Ubuntu 上可下載/執行 PostgreSQL binary。
- 目前全套測試 620 passed / 170 skipped（golden 尚無種子資料；T429 會處理）。

## 實作計畫
1. 新增 `.github/workflows/ci.yml`：
   - trigger：`push`（main）與 `pull_request`。
   - `ubuntu-latest`、Python 3.11。
   - 使用 `astral-sh/setup-uv`（啟用 cache）與 `uv sync --dev`。
   - 步驟依序：
     1. `uv lock --check`
     2. `uv run ruff check .`
     3. `uv run ruff format --check .`
     4. `uv run mypy engine`
     5. `uv run pytest -q`
2. 先不設 coverage `fail_under`（T433 再加入），但可加 `--cov=engine --cov=control_plane --cov-report=term-missing` 方便觀察。
3. 設定 `timeout-minutes`（建議 20）與 concurrency（同一 branch 取消舊 run）。
4. 若 `pgserver` 在 CI 需要額外環境變數或初始化，於 workflow 補上並在註解說明；不得跳過 integration tests。
5. 在 `README.md` 增加 CI badge 與「本機如何重現 CI」段落（T435 會做最終文件校對）。

## 驗收標準
- [ ] `.github/workflows/ci.yml` 存在，且包含 lock/ruff/mypy/pytest 五個步驟。
- [ ] CI 在目前 HEAD 上 green（不得使用 `continue-on-error` 掩蓋失敗）。
- [ ] CI 會實際執行 integration tests（log 可看到 pgserver 啟動與 620+ passed）。
- [ ] `uv lock --check` 在 CI 與本機皆通過。
- [ ] PR 分支的 CI 會觸發；main push 也會觸發。
- [ ] `README.md` 有 CI badge 與本機重現指令。
- [ ] 在 GitHub branch protection 建議中列入「CI 必須 green 才能 merge」（文件即可，若無 repo 權限不需實際設定）。

## 備註
- T429 完成後，CI 需新增 golden seeded job 或把種子 fixture 納入一般 pytest；本任務先確保現有測試全跑。
- T433 完成後，CI 再加 coverage `fail_under`，避免本任務被覆蓋率門檻阻塞。
- 若 GitHub Actions 費用/權限受限，先以 `act` 或本機 `make check` 驗證 workflow 語法，但不可因此省略 CI。
