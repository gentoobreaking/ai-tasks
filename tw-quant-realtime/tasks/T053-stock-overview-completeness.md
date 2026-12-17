---
github_issue: N/A
title: 個股（stock）詳情頁 Overview 資料補全
type: feat
priority: medium
status: done
depends_on:
- T014-asset-detail
- T043-my-holdings
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17

## 結案紀錄（2026-12-17）
- 個股隱藏 ETF 專屬欄位＋補充資訊（報價/持股/監控/訂閱/三大法人/大股東/配息）。
---

# T053 - 個股 Overview 補全

## 需求
`#/detail/00406A/overview` 等個股頁面資料仍不完整（原 overview 以 ETF 視角設計）。

## 驗收標準
- [ ] 盤點現有 overview 區塊，區分 ETF/stock 適用性
- [ ] 個股補：所屬分類、三大法人、大股東、配息（若有名案）、即時報價、
      監控/訂閱狀態、自有持股（若持有：股數/均成本/損益）——皆用真實資料，
      無資料如實顯示「—」
- [ ] 測試/實測（00406A、2330 各一）