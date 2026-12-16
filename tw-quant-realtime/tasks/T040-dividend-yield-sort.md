---
github_issue: N/A
title: 高股息分類 — 依殖利率 % 排序（Fugle 現價計算）
type: feat
priority: medium
status: done
depends_on:
- T039-high-dividend-freq-group-and-sort
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T040 - 高股息分類：殖利率 % 排序

## 目標
在高股息分類頁的排序再加「依殖利率%」：
殖利率 = 近一年現金股利總和（T039 已算）/ 現價 ×100。
現價來源：Fugle REST 快照（即時快取缺價時隨選補抓，不汙染即時快取）。

## 驗收標準
- [ ] API /api/assets：`?sort=div_yield` 依殖利率排序；回應加 `div_yield`（%）。
     無現價的 symbol 殖利率記 0、排序沉底（不臆造）。
- [ ] 隨選補抓：僅在 sort=div_yield 時、僅對缺價 symbol（上限 40 檔）併發抓 Fugle 快照。
- [ ] 前端高股息頁排序加「依殖利率%」；卡片有價時顯示「殖利率 x.x%」。
- [ ] 測試：api 層排序/殖利率計算測試；node --check；live 端點數字正確。

## 備註
- 殖利率以「最近收盤/現價」為基準，非除息前基準價（TWSE 官方殖利率算法未納入）。
- 沿用 T039 的 div_1y（近一年現金股利總和，元）。