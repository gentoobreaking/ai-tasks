---
github_issue: N/A
title: 修復自選清單、排程與簡報 CLI（enable/run placeholder、briefing 空內容）
type: fix
priority: high
status: pending
depends_on:
- T401-scheduling-event-triggers
- T415-project-structure-refactor
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T423 - 修復自選清單、排程與簡報 CLI

## 目標
補回 T415 重構時遺失的 `watchlist enable`、`schedule run`、`briefing run/show` 行為，讓自選清單生命週期、排程立即執行與簡報產出真正可用。

## 現狀分析
- `engine/services/cli_commands.py:270` 的 `watchlist enable` 只印 placeholder，沒有檢查 instrument、沒有寫入 `enabled=True`、沒有 audit log。
- `watchlist add`（231-268）沒有檢查重複 instrument、沒有為 ETF 建立 `etf_profile`、`subtype` 傳空字串而非 `None`；`remove` 直接覆寫 priority=0，與舊版行為不同。
- `cmd_schedule` 的 `enable/disable` 使用 `args.name`，但 parser 的 `schedule enable/disable` 沒有 `--name` 參數（`cli_commands.py:155-160`），執行即 `AttributeError`。
- `schedule run`（343-345）只印 placeholder；舊版會呼叫 `run_research_pipeline`、使用 fake LLM 與 FilesystemSnapshotStore，並依 trace 結果回傳 0/1。
- `briefing run`（290-306）以 `content_uri=""` 寫入 DB，沒有產生 markdown 檔；`briefing show` 固定查 `kind="pre"`，且 parser 的 `show` 沒有 `--kind`。
- 舊版完整實作可對照 `git show 7f573f6^:engine/run.py` 的 `_cmd_watchlist`、`_cmd_briefing`、`_cmd_schedule`。

## 實作計畫
1. `cmd_watchlist`：
   - `add`：先 `get_instrument`，已存在則回傳 1；ETF 建立 `EtfProfileIn`；寫 audit_log。
   - `remove`：instrument 不存在則回傳 1；停用並寫 audit_log。
   - `enable`：instrument 不存在則回傳 1；寫入 `enabled=True`、保留優先級、寫 audit_log。
   - `list`：空清單印「自選清單為空」；表格含 type/enabled/priority/note。
2. `cmd_schedule`：
   - 補 `--name`（choices: daily/weekly）到 enable/disable/run。
   - `run` 呼叫 `run_research_pipeline`，以 `LLMRouter(mode="fake")`、`FilesystemSnapshotStore(base_dir=Path(".artifacts/snapshots"))`、`load_gateway_config()`；輸出驗證統計與 trace 結果。
3. `cmd_briefing`：
   - `run` 依 kind/date 產生 markdown（至少含市場總覽、自選清單、ETF、風險/矛盾、資料缺口、明日觀察），寫入 `.artifacts/briefings/{kind}_{date}.md`，計算 prev_hash 後 upsert，`content_uri` 不可為空。
   - `show` 補 `--kind`（預設 post，與舊版一致），讀取檔案內容輸出；檔案不存在回傳 1。
4. 補測試：watchlist add/remove/enable/list/check、schedule enable/disable/run、briefing run/show；使用 pgserver + monkeypatch fake LLM/snapshot，避免真實網路。

## 驗收標準
- [ ] `watchlist add` 重複 symbol 回傳 1 且不覆寫；ETF 會建立 etf_profile。
- [ ] `watchlist enable --symbol 2330` 後 `watchlist list` 顯示 `enabled=True`，且 audit_log 有 `watchlist_enable`。
- [ ] `schedule enable --name daily`、`schedule disable --name daily` 不再 `AttributeError`。
- [ ] `schedule run --name daily --symbol 2330` 會實際執行研究流程，並依 trace 結果回傳 0/1。
- [ ] `briefing run --kind pre --date 2026-12-16` 產生 `.artifacts/briefings/pre_2026-12-16.md`，內容非空，DB `content_uri` 指向該檔。
- [ ] `briefing show --kind pre --date 2026-12-16` 印出檔案內容；查無資料回傳 1。
- [ ] 新增測試覆蓋上述命令；`uv run pytest -q` 0 failed、0 error。
- [ ] `ruff check .` 與 `ruff format --check .` 通過。

## 備註
- `briefing run` 目前是範本版，不接 LLM；T425 只負責 Telegram 推播，不改變內容產生流程。
- 與 T424 CLI E2E 測試共用 pgserver fixture；請保留可注入 fake router/snapshot 的介面。
- 對應 S-001、S-011a、T401 驗收。
