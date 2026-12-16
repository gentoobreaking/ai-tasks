---
github_issue: N/A
title: 技術分析前端 — 獨立儀表板（K線/均線疊加/指標子圖/期間切換）
type: feat
priority: medium
status: done
depends_on:
- T034-ta-backend-indicators
- T031-stock-ux-search-favorites
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T035 - 技術分析前端（獨立儀表板）

## 目標
建立獨立「技術分析」頁，繪製 K 線圖與均線疊加、MACD/RSI/KDJ 子圖，可切換期間，並從詳情頁與方格/自選進入。路由 `#/analysis/:symbol`。

## 驗收標準
- [ ] 路由 `#/analysis`（無 symbol 時提示選擇或帶入最近檢視標的）與 `#/analysis/:symbol`。
- [ ] K 線圖（SVG 自繪）＋ MA5/10/20/60 疊加。
- [ ] 指標子圖：MACD（DIF/DEA/柱）、RSI(14)、KDJ（K/D/J）。
- [ ] 期間切換 1M/3M/6M/1Y（呼叫 `/api/assets/:symbol/ta?range=`）。
- [ ] 入口：ETF 詳情頁「技術分析」按鈕；方格/自選卡片可進入（連結或選單）。
- [ ] 標的顯示現價/漲跌（沿用即時價機制）。
- [ ] 測試：`node --check web/dist/app.js` 通過；手動驗收（開啟頁、切換期間、圖表有值）。

## 備註
- 依賴 T034 API；前端自繪 SVG，不引入繪圖庫，維持無建置。
- 「獨立頁 + 詳情入口」為使用者確認之擺放方式。