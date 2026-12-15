---
github_issue: N/A
title: 交易日曆 provider 與測試(補班、颱風假、提早收盤)
type: feat
priority: high
status: done
depends_on:
- T501-s-001-watchlist-cli
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T503 - 交易日曆 provider 與測試

## 目標
實作交易日曆 provider 與 `Repository.is_trading_day(market, date)`、`prev_trading_day`、`next_trading_day` 讀取介面。Phase 0 的 `trading_calendar` 表已由 T001 建立，本任務負責 provider 載入、讀取與測試（補班日、颱風假、提早收盤）。

依據 SCOPE_v0.2_MULTI_ASSET.md §3.1、§11(S-003)、ROADMAP.md 任務索引。

## 驗收標準
- [x] 交易日曆 provider：載入 `trading_calendar` 表（market、date、is_trading_day、session_notes、source），支援 TW/US 等市場
- [x] `Repository.is_trading_day(market, date)`：判斷是否為交易日
- [x] `Repository.prev_trading_day(market, date)`：取得前一個交易日
- [x] `Repository.next_trading_day(market, date)`：取得下一個交易日
- [x] 補班日、颱風假、提早收盤的 `session_notes` 正確處理；非交易日不產出簡報（與 S-011a 協作）
- [x] 測試：交易日/非交易日判定；連續 N 個交易日計算；補班日（原非交易日變為交易日）；颱風假（原交易日變為非交易日）；提早收盤標示
- [x] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §3.1(交易日曆是必要基礎)、§11(S-003)。S-003 依賴 S-001（watchlist 骨架）。交易日曆資料來源與載入在 S-003 內完成（非 TWSE/TPEx provider，屬日曆專屬）。
