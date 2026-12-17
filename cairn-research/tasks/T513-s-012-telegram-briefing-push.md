---
github_issue: N/A
title: Telegram 簡報推播(Python Notifier;一般通知;不需核准)
type: feat
priority: high
status: in-progress
depends_on:
- T511-s-011a-briefing-template
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T513 - Telegram 簡報推播

## 目標
以 Python Notifier 實作 Telegram 簡報推播（一般通知，不需核准；與 Gate 共用 Notifier 但分開頻道/標籤）。Phase 3 的 TS 版接手後可替換實作。

依據 SCOPE_v0.2_MULTI_ASSET.md §8.5(輸出與儲存)、§11(S-012)、ROADMAP.md。

## 驗收標準
- [x] 以 Python Notifier 實作 Telegram 推播（Bot API，按鈕回呼成熟）；通道以 `Notifier` 介面抽象，LINE 作為第二個實作
- [x] 推播內容為簡報摘要（一般通知，不需核准；與 Gate 共用 Notifier 但分開頻道/標籤）
- [x] CLI：`cairn briefing show --date …` 可查詢已存簡報
- [x] 測試：推播訊息格式正確；頻道與 Gate 通道分離；非白名單使用者被拒(T-305 安全規則)
- [ ] `make check` 全綠

## 備註
- 2026-12-16 由 T425 補完 Telegram 推播實作（Bot API sendMessage、錯誤處理、`build_briefing_notifier_from_env`、httpx.MockTransport 測試與頻道分離）；仍缺 LINE 第二實作與 `make check` 全綠，狀態改回 in-progress。
規格：SCOPE_v0.2 §8.5(與 Telegram 推播摘要)、§11(S-012)、ROADMAP.md(T-305 決議：先實作 Telegram，通道以 Notifier 介面抽象，LINE 之後再補)。S-012 依賴 S-011a(簡報範本版)。
