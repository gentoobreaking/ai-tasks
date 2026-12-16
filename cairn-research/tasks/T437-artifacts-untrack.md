---
github_issue: N/A
title: 執行期產物 .artifacts 退出版控（70 個檔案）與 gitignore 補強
type: chore
priority: low
status: pending
depends_on: []
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T437 - 執行期產物 .artifacts 退出版控

## 目標
把執行期產生的 `.artifacts/`（offset、snapshot、text、briefing）從 git 追蹤中移除，加入 `.gitignore`，避免產物污染版控與不必要的 diff。

## 現狀分析
- `git ls-files .artifacts | wc -l` → **70** 個檔案（約 280 KB）。
- 內容包含 `.artifacts/offset/` 4 個、`.artifacts/snapshots/` 62 個、`.artifacts/text/` 4 個。
- `.gitignore` 目前沒有 `.artifacts/`；只忽略 `.coverage`、`.env`、`.venv`、快取等。
- 程式預設寫入 `.artifacts/snapshots`（`engine/run.py:67`）與 `.artifacts`（`engine/parsers/text_extract.py:26`），屬執行期資料。
- 測試沒有依賴 tracked `.artifacts` 檔案（僅 `test_briefing_notifier.py` 使用字串路徑，不會讀檔）。

## 實作計畫
1. `.gitignore` 新增：
   - `.artifacts/`
   - `coverage.xml`、`htmlcov/`
   - `.pytest_cache/`、`.mypy_cache/`、`.ruff_cache/`（若尚未存在）
2. `git rm -r --cached .artifacts`，保留工作區檔案（若本機仍需使用），commit 後確認 `git ls-files .artifacts` 為空。
3. 檢查是否有測試/腳本依賴 tracked 產物；若有，改用 `tmp_path` 或在測試 fixture 現場產生。
4. 更新 `docs/known_gaps.md` 或 README 的 artifacts 說明：執行期產物不進版控，必要 fixture 放 `tests/fixtures/` 或 `FIXTURES/`。
5. 確認 `.gitignore` 不會誤忽略原始碼中的 `FIXTURES/` 或 `engine/eval/golden/`。

## 驗收標準
- [ ] `.gitignore` 含 `.artifacts/`，且 `git check-ignore .artifacts/...` 命中。
- [ ] `git ls-files .artifacts` 輸出為空。
- [ ] `git ls-files | wc -l` 較目前 436 減少 70（或因其他任務變動有合理差異）。
- [ ] 全套測試仍通過，沒有測試因缺少 tracked `.artifacts` 而失敗。
- [ ] 沒有誤刪 `FIXTURES/`、`engine/eval/golden/` 或測試 fixture。
- [ ] `uv run pytest -q`：0 failed、0 error。

## 備註
- 這是版控清理，不需要刪除使用者本機的 `.artifacts` 檔案；只取消追蹤。
- 若某些 snapshot 是 golden/評測必需，先移到 `tests/fixtures/` 並更新測試路徑，再取消追蹤。
- 與 T429 的 golden fixture 路徑需協調，避免把種子資料放進 `.artifacts/`。
