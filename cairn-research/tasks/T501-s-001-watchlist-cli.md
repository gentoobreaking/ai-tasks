---
github_issue: N/A
title: cairn watchlist 指令與可用性檢查骨架(資料表已併入 T001)
type: feat
priority: high
status: done
updated: 2026-11-27
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T501 - cairn watchlist 指令與可用性檢查骨架

## 目標
實作 `cairn watchlist add|remove|list|check <symbol> --type stock|etf|index|futures` CLI，與自選清單可用性檢查骨架。`instrument`、`etf_profile`、`trading_calendar`、`watchlist_entry` 表已由 T001 建立，本任務只負責 CLI 介面與 `watchlist check` 的骨架（不入庫資料來源，僅報告哪些資料可取得、哪些為缺口）。

依據 SCOPE_v0.2_MULTI_ASSET.md §2、§11(S-001)、ROADMAP.md 任務索引。

## 驗收標準
- [ ] `cairn watchlist add <symbol> --type stock|etf|index|futures`：建立 `instrument` 紀錄，寫入 `watchlist_entry` (enabled=false，需通過可用性檢查後才為 true)，並寫 `audit_log`
- [ ] `cairn watchlist remove <symbol>`：停用標的（不刪除歷史資料），寫 `audit_log`
- [ ] `cairn watchlist list`：列出所有條目（symbol、type、enabled、priority、note、added_at）
- [ ] `cairn watchlist check <symbol>`：輸出缺口報告（哪些資料可由官方自動取得 / 只能由開放資料降級取得 / 無來源而成為缺口），不靜默跳過
- [ ] `watchlist_entry.enabled` 預設 false；僅通過可用性檢查並由使用者確認後才為 true
- [ ] 測試：`add`/`remove`/`list`/`check` 各正常運作；重複 `add` 被拒絕；引用不存在的 `instrument` 被 FK 拒絕
- [ ] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §2、§11(S-001)、PHASE0_TASKS.md §0.3a CLI 慣例。`etf_profile` 的主動/被動、發行投信、追蹤指數在官方資料複核前一律留空(NULL)，不得憑記憶填寫。
