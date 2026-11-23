---
github_issue: N/A
title: 籌碼資料 provider(三大法人、融資融券,docs/data_sources/flows.md)
type: feat
priority: medium
status: pending
depends_on:
- T005-twse-tpex-provider
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T108 - 籌碼資料 provider

## 目標
補齊 `market_flow` 角色所需資料，同時為 Phase 3 的 R07 做準備。交付三大法人/融資融券 provider、parser、`docs/data_sources/flows.md`。

## 驗收標準
- [ ] 沿用 T-005 流程：先調查官方來源（TWSE/TPEx 提供的三大法人買賣超、融資融券），存 fixture、寫 `docs/data_sources/flows.md`、更新 `source` 表
- [ ] Parser → Claim：`institutional_net_buy`（外資/投信/自營商分別以 `basis.investor_type` 區分）、`margin_balance`（融資、融券分別以 `basis.kind`）
- [ ] 單位：張或股，統一規則寫入 `docs/conventions.md`
- [ ] `published_at`：當日公告時間的保守估計並標記
- [ ] 測試/驗收：2330 近 60 個交易日資料可入庫、以 as_of 讀回；格式變更偵測有測試

## 備註
規格：PHASE1 T-108。資料為 R07（T-301）的輸入；`market_flow` 角色（T-105）的工具來源。調查與 licensed/限制註記沿用 T-005 的做法（先調查後實作、實測結果入 FIXTURES）。