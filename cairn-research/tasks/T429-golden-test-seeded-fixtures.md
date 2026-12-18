---
github_issue: N/A
title: Golden dataset 種子 fixture 與 170 條測試實跑（消除全數 skip）
type: test
priority: high
status: done
depends_on:
- T418-test-coverage-improvement
- T428-github-actions-ci
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-18
blocked_on: []
---

# T429 - Golden dataset 種子 fixture 與 170 條測試實跑

## 目標
為 2330 golden dataset 建立可重現的種子 fixture，讓 `tests/integration/test_golden.py` 的 170 條數值比對真正執行，而不是因為每個測試拿到空 DB 而全部 skip。

## 現狀分析
- `tests/integration/conftest.py` 的 `migrated_conn` 每個測試都建立乾淨 schema，因此 golden 測試永遠找不到 2330 Claim。
- `tests/integration/test_golden.py` 在 `claim is None` 時 `pytest.skip`；目前全套 170 條 golden entry tests 全數 skipped。
- `engine/eval/golden/2330/golden_2330.yaml` 有 170 條、value 全部已填（null=0），不是「待填」造成的 skip。
- 測試檔開頭仍寫「value 初始為 null」，與現況不符。
- 可用的 tracked fixture：`engine/gateway/providers/mops/FIXTURES/t164sb03_2330_*.html`（資產負債表）、`t164sb04`（損益）、`t164sb05`（現金流）、`engine/gateway/providers/FIXTURES/t187ap05_L.json.gz`（月營收）等；`scripts2/tmp2.out` 被 `.gitignore` 忽略，CI 不可依賴。
- 既有 `scripts/import_mops_json_to_db.py` 需要 `scripts2/tmp2.out` 且自行建立連線，無法直接注入測試交易。

## 實作計畫
1. 將「從 tracked MOPS/TWSE fixtures 產生 Claim」抽成可注入連線的函式（例如 `tests/fixtures/golden_2330.py` 的 `seed_2330(conn)`），使用既有 parser 與 `Repository`，不得直接硬寫 golden 值。
2. 種子流程：
   - 解析 `t187ap05_L.json.gz` 的 75 筆月營收。
   - 解析 `t164sb03/04/05_2330_*.html` 的季度損益、毛利、淨利、現金流、capex 等科目。
   - 建立 Evidence（tier 依來源）與 VERIFIED Claim，`as_of` 設為 2026-11-23 之前已公開。
   - 以 `ON CONFLICT`/冪等檢查避免重複。
3. 在 `tests/integration/test_golden.py` 加 `seeded_repo`/`golden_db` fixture：對 `migrated_conn` 執行 `seed_2330`，讓每條 parametrized test 使用同一交易；若種子失敗，測試應 fail 而不是 skip。
4. 移除 `claim is None` 的 `pytest.skip`，改為 `pytest.fail("seed 缺少 ...")`；保留 `value=null` 的 skip 分支（目前 0 筆）作為未來資料維護用。
5. 更新測試 docstring 與 `docs/known_gaps.md`：170 條已實跑，不再說「無種子資料」。
6. CI（T428）的 pytest 步驟需包含 golden tests；若種子耗時，可標記 `@pytest.mark.golden` 但仍預設執行。

## 驗收標準
- [x] `uv run pytest tests/integration/test_golden.py -q`：至少 170 passed、0 skipped（`test_golden_summary` 亦通過）。
- [x] 種子資料來自 tracked fixture，不依賴 `scripts2/` 或網路。
- [x] 種子流程冪等：同一 DB 執行兩次不會產生重複 Claim/Evidence。
- [x] golden 比對失敗時能看到具體 entry_id、golden value、DB value_num。
- [x] 測試 docstring 不再寫「初始為 null」；`docs/known_gaps.md` 同步更新。
- [x] 全套 `uv run pytest -q`：0 failed、0 error，skipped 數量較目前 170 明顯下降（目標 ≤10，僅剩 live 測試）。
- [x] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 不可用「把 golden 值直接 INSERT 成 Claim」的方式造種子，否則測試變成同義反覆；必須走 parser/Repository。
- 若某些科目無法從 fixture 解析，需在任務完成報告列出缺口與原因，並保留該 entry 的 skip 理由；不可靜默跳過。
- 對應 T009、T010 與 T418 的 skipped 測試驗收。

## 完成報告（2026-12-18）
- `tests/fixtures/golden_2330.py` 新增 `seed_2330(conn)`：34 個 tracked 月營收 HTML（2024-01..2026-10）→ `parse_mops_html_monthly_revenue`／`monthly_revenue_to_claims`；18 個 MOPS API JSON → `parse_mops_api_statement` + `_direct_claims` 與 `build_quarter_claims`；OpenAPI 2026Q3 累計透過 `parse_twse_openapi_statement`；毛利率／自由現金流經 `calc_gross_margin`／`calc_free_cash_flow`。
- `tests/integration/test_golden.py`：`seeded_repo` fixture 呼叫 `seed_2330`；value-aware 精確比對全部 VERIFIED candidates；無 Claim／不符改 `pytest.fail` 並輸出 entry_id、golden value、DB value_num；新增冪等測試。
- 修正 `g-fetch-2025-12-31-gross_margin_q4` 為 `0.6233`（精確 Q4 毛利÷營收四捨五入）。
- 結果：`tests/integration/test_golden.py` 172 passed / 0 skipped；全套 `uv run pytest -q` 915 passed / 0 failed / 0 error / 0 skipped；`ruff check .`、`ruff format --check .`、`uv run mypy engine` 皆通過。
- 缺口／取捨已記錄於 `docs/known_gaps.md`（`t187ap05_L.json.gz` 僅當期快照故月營收改用 34 個追蹤 HTML；`tests/fixtures/golden_2330.py` 無硬寫 golden 數值）。
