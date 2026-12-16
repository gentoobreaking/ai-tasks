---
github_issue: N/A
title: 覆蓋率補強：versions／worker／thesis／integrity／LLM providers／agents
type: test
priority: medium
status: pending
depends_on:
- T429-golden-test-seeded-fixtures
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T432 - 覆蓋率補強：versions／worker／thesis／integrity／LLM providers／agents

## 目標
補齊版本管理、Worker、Thesis CLI、Integrity CLI、LLM provider 與 reviewer agent 的測試，讓這些目前 0% 的模組有基本的行為保護。

## 現狀分析
2026-12-16 實測 0% 模組：

| 模組 | Stmts |
|---|---|
| `engine/versions/manager.py` | 102 |
| `engine/versions/run.py` | 53 |
| `engine/worker/run.py` | 39 |
| `engine/thesis/run.py` | 106 |
| `engine/integrity/run.py` | 96 |
| `engine/llm/providers/anthropic.py` | 31 |
| `engine/llm/providers/openai.py` | 25 |
| `engine/agents/reviewer.py` | 48 |
| `engine/parser_pipeline.py` | 8 |
| 群組合計 | **11.1%（66/592）** |

- `engine/versions/manager.py` 含版本 diff、估值變動閾值、Gate 條件，屬核心邏輯但完全沒測。
- `engine/thesis/run.py`、`versions/run.py`、`worker/run.py` 是 CLI 入口，與 `engine.run` 並存；需確認是否 deprecated（T436）。
- `engine/llm/providers/*` 是外部 API adapter，應以 fake transport 測試，不打真實 API。
- `engine/agents/reviewer.py` 需與 researcher 不同家族；測試可用 fake router。

## 實作計畫
1. `VersionManager`：
   - 無實質變化 → `created=False`。
   - Thesis/Claim/Metric/Valuation 變更 → `created=True`，diff 欄位正確。
   - 估值變動 ±5% / ±15% 邊界與 Gate 條件。
   - `claims_superseded`、`new_contradictions`、`resolved_contradictions` 的計算。
2. CLI 入口（`thesis/run.py`、`versions/run.py`、`worker/run.py`）：
   - 以 monkeypatch `Repository`/`Worker`/`VersionManager` 測 `main()` 的參數解析、成功/失敗 exit code、缺 `CAIRN_DSN`。
   - 若 T436 決定移除/合併，則測試改為覆蓋保留的等價路徑。
3. `integrity/run.py`：補 hash chain 檢查成功、斷鏈、空 DB、輸出格式。
4. `llm/providers/anthropic.py`、`openai.py`：以 `httpx.MockTransport` 測成功、HTTP 錯誤、格式錯誤、timeout；斷言 request payload 與 usage/cost 解析。
5. `agents/reviewer.py`：fake router 回傳結構化問題清單；測空清單、格式錯誤、不同家族檢查。
6. `parser_pipeline.py`：補空輸入、正常 pipeline、單一 parser 失敗的容錯。

## 驗收標準
- [ ] 上表所有 0% 模組至少達 70%。
- [ ] 群組合計 ≥75%（以 `coverage json` 計算）。
- [ ] `VersionManager` 的 ±5% / ±15% 邊界有明確斷言。
- [ ] LLM provider 測試全用 fake transport，不發真實 API；`pytest -m "not live"` 可執行。
- [ ] 每個 CLI 入口至少有成功、失敗、缺 DSN 三個案例。
- [ ] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若 T436 移除 legacy CLI，本任務需同步調整測試，避免測試已刪除的入口。
- `engine/tests/mocks/mock_repository.py`（265 stmts、0%）不列入本任務；由 T436 決定刪除或移到 `tests/mocks/`。
- 與 T430、T431 合計支撐 T433 的總覆蓋率門檻。
