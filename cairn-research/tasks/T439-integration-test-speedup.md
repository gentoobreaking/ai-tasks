---
github_issue: N/A
title: 整合測試加速（目前 49 秒，目標 ≤30 秒）
type: test
priority: low
status: pending
depends_on:
- T424-cli-e2e-tests
- T429-golden-test-seeded-fixtures
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T439 - 整合測試加速

## 目標
把全套測試時間從目前約 49 秒降到 30 秒以內，同時維持測試隔離與 0 failed，讓 CI 與本機開發回饋更快。

## 現狀分析
- 2026-12-16 實測：`uv run pytest -q` → **620 passed、170 skipped、49.26 秒**（不含 coverage）。
- 最慢案例：
  - `tests/integration/test_llm_router_e2e.py::test_llm_call_written_error` 3.58s
  - `tests/unit/test_llm_router.py::test_cassette_replay_consistency` 3.51s
  - `tests/integration/test_append_only_hashchain.py::test_protected_tables_reject_update_and_delete` 0.81s setup
- 每個 integration test 的 `migrated_conn` 都重跑 `db/migrations/` 27 個 SQL；多數時間花在 DDL。
- 測試之間目前靠「每個測試一個乾淨 schema + rollback」隔離，不能為了加速而讓資料互相污染。

## 實作計畫
1. 先量測基準：`uv run pytest -q --durations=20`，記錄耗時與測試數。
2. 優先方案（低風險）：加入 `pytest-xdist` dev 依賴，確認 `pgserver` session fixture 在每個 worker 有獨立資料目錄；CI 與本機使用 `uv run pytest -q -n auto`。
   - 驗證每個 worker 的 DB 不共用、golden/seed 測試仍獨立。
3. 次要方案（若 xdist 仍有 30 秒以上）：
   - 將 `apply_migrations` 的 SQL 讀取/解析快取，避免每個測試重複讀 27 個檔案。
   - 評估 session-scoped template database（`CREATE DATABASE ... TEMPLATE`）或 session schema + savepoint，但必須保留現有 rollback 隔離語意。
4. 個別慢測試：
   - `test_llm_router_e2e` 的 sleep/timeout 以 monkeypatch 縮短，不打真實 API。
   - `test_cassette_replay_consistency` 的檔案 I/O 以 `tmp_path` 或記憶體 cassette 加速。
5. 在 CI 設定（T428）使用 `-n auto`，但保留單一 worker 的 `make test` 作為除錯模式。

## 驗收標準
- [ ] `uv run pytest -q -n auto` 在同一台機器上 ≤30 秒。
- [ ] 測試結果與單 worker 一致：passed/skipped 數量相同，0 failed、0 error。
- [ ] 每個 worker 使用獨立 PostgreSQL 資料目錄，無跨測試資料污染。
- [ ] golden seeded tests 在平行執行下仍全部通過（T429）。
- [ ] `pytest --durations=10` 沒有單一測試超過 2 秒（若無法達成，列出原因）。
- [ ] `pyproject.toml`/`uv.lock` 已加入 `pytest-xdist`（若採用）；`uv lock --check` 通過。
- [ ] CI 與本機指令在 README 更新（T435 可協助）。

## 備註
- 不可用 `--ignore`、`-k` 或放寬斷言來換速度。
- 若 xdist 與 pgserver 不相容，改用 session template DB；無論哪種方案，隔離性測試必須先寫。
- 對應 T418 的測試品質與 T428 的 CI 時間。
