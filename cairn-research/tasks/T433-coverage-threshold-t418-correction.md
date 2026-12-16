---
github_issue: N/A
title: 設定覆蓋率門檻並修正 T418 驗收（63% 實況、170 skipped、無 CI 門檻）
type: test
priority: medium
status: pending
depends_on:
- T430-cli-services-control-coverage
- T431-provider-parser-coverage
- T432-version-worker-thesis-coverage
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T433 - 設定覆蓋率門檻並修正 T418 驗收

## 目標
在覆蓋率補強後設定可持續的 coverage gate，並誠實修正 T418「已達 80%／skipped 減半」與實況不符的任務紀錄，避免未來再用不實勾選結案。

## 現狀分析
- 2026-12-16 實測：`uv run pytest -q --cov=engine --cov=control_plane` → **620 passed、170 skipped、總覆蓋率 63.15%**（6004/9507）。
- 24 個檔案 0% 覆蓋；T430-T432 完成後應大幅改善。
- `pyproject.toml` 沒有 `[tool.coverage.*]` 設定，也沒有 `fail_under`；CI 尚未存在（T428）。
- T418 任務書 `status: done`，但驗收「覆蓋率 80%+」「skipped 減少 50% 以上」「CI 覆蓋率檢查」皆未達成；commit `792a154` 訊息稱 63%→64%，與實測不符。
- T419 格式閘門已於 `e11f0fe` 真正通過，不需重開；本任務只處理 T418。
- 170 skipped 全為 golden 測試；T429 完成後應降至 ≤10（僅 live/條件式測試）。

## 實作計畫
1. 在 `pyproject.toml` 新增：
   - `[tool.coverage.run] source = ["engine", "control_plane"]`
   - `[tool.coverage.report] show_missing = true`, `fail_under = 75`
   - 若最後總覆蓋率 ≥80%，將 `fail_under` 設為 80；否則先設 75，並在 known_gaps 記錄往 80 的差距與後續任務。
2. 更新 `.github/workflows/ci.yml`（T428）的 pytest step 加上 `--cov=engine --cov=control_plane --cov-report=term-missing`，讓 `fail_under` 生效。
3. 驗證門檻：`uv run pytest -q --cov=engine --cov=control_plane` 回傳 0；刻意把 `fail_under` 調高 1% 時應失敗（手動驗證後改回）。
4. 修正 T418 任務書：
   - `status` 改為 `pending` 或 `in-progress`（不可維持 done）。
   - 未達項目保持未勾選，新增「2026-12-16 實測 63.15%／170 skipped」註記。
   - 在「相關 commit」註明 `792a154` 的 63%→64% 說法不準確，實際以本次量測為準。
5. 更新 `docs/known_gaps.md`：
   - 新增 coverage 現況、門檻、未達 80% 的原因與後續任務編號。
   - 移除「T418 已完成 80%」類型敘述（若有）。
6. 確認全套 skipped ≤10；若仍 >10，逐一列出原因與是否為 live/條件式，不得用 `--ignore` 掩蓋。

## 驗收標準
- [ ] `pyproject.toml` 有 `[tool.coverage.run]` 與 `[tool.coverage.report]`，`fail_under` 至少 75。
- [ ] `uv run pytest -q --cov=engine --cov=control_plane` 通過且總覆蓋率 ≥75%。
- [ ] CI 的 pytest step 會套用 coverage 門檻，低於門檻時 CI 失敗。
- [ ] T418 任務書不再標 `done`，未達驗收保持未勾選並有實測註記。
- [ ] `docs/known_gaps.md` 的 coverage 段落與實測數字一致。
- [ ] 全套 skipped ≤10，且每個 skip 都有明確原因（live/外部依賴）。
- [ ] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若 T430-T432 後總覆蓋率仍低於 75%，本任務應先補測試而不是降低門檻；75% 是下限，80% 是 T418 原目標。
- 覆蓋率設定只影響 `pytest --cov`；一般 `pytest` 不應變慢或失敗。
- 對應 T418、T419 與 `docs/known_gaps.md` 的品質章節。
