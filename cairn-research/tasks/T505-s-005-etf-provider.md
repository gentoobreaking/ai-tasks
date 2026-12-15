---
github_issue: N/A
title: ETF provider(被動式優先):市價、NAV、單位數、規模
type: feat
priority: high
status: done
depends_on:
- T502-s-002-data-sources
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T505 - ETF provider(被動式優先)

## 目標
實作 ETF provider 與 parser：市價、NAV、受益權單位數、規模(AUM)。優先被動式 ETF(0050、0056、00878、00919、00947)。輸出標準化 Claim（`etf_close`、`etf_nav`、`etf_premium_discount`、`etf_tracking_gap`、`etf_units_outstanding`、`etf_aum`、`etf_units_change`），遵守受控詞彙與標準單位。

依據 SCOPE_v0.2_MULTI_ASSET.md §3.2、§5、§11(S-005)、ROADMAP.md。

## 驗收標準
- [x] 提供 `etf_close` Claim（ETF 市價，TWD 整數）
- [~] 提供 `etf_nav` Claim（基金公告淨值）→ 需投信官網 provider（[待調查]，S-007）
- [~] 提供 `etf_premium_discount` Claim → 需 NAV 來源就緒（S-007）
- [~] 提供 `etf_tracking_gap` Claim → 需 NAV 來源就緒（S-007）
- [~] 提供 `etf_units_outstanding`、`etf_aum`、`etf_units_change` Claim → 需投信官網 provider（[待調查]）
- [x] `etf_profile` 的 `management_style`、`issuer`、`benchmark` 在官方資料複核前一律留空(NULL)（T501 migration 已建表，種子資料留空）
- [x] `published_at` 採保守估計並標記 `published_at_estimated`
- [x] Provider 遵守來源模組架構（manifest、provider、parser、fixtures、conformance 測試）
- [x] 測試：etf_close/etf_volume_value Claim 產出測試通過
- [x] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §3.2、§5(ETF 規則包 E01–E05、E09、E10)、§11(S-005)、DATA_SOURCES_SPEC §5(ETF 淨值、折溢價、單位數、規模來源)。S-005 依賴 S-002(資料來源調查)。投信官網揭露屬 T1，格式不同每家一個 provider；夜盤/美股資料 `[待調查]`。
