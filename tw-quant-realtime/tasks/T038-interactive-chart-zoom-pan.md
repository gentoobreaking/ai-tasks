---
github_issue: N/A
title: 互動式圖表 — 可拖曳縮放＋左右平移
type: feat
priority: medium
status: done
depends_on:
- T035-ta-frontend-dashboard
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T038 - 互動式圖表（拖曳縮放 / 平移 / 滾輪縮放）

## 目標
讓技術分析圖支援互動：滑鼠按壓左右拖曳平移視窗、滾輪或雙指縮放、支援 reset。維持現有 K 線/均線/指標子圖與 hover 數值。

## 驗收標準
- [ ] K 線主圖支援「按住拖曳水平平移」與「滾輪縮放」；縮放/平移以「可見根數視窗」表達。
- [ ] MACD/RSI/KDJ 子圖共用同一縮放/平移狀態（連動）。
- [ ] 提供縮放/平移狀態提示與 reset 按鈕；數值提示（hover）仍正確。
- [ ] 拖曳/縮放不影響每 tick K 線更新（即時分時模式仍可運作，取視窗末段）。
- [ ] 測試：`node --check web/dist/app.js`；手動驗收（拖曳/縮放/reset）。

## 備註
- 前端自繪 SVG，無繪圖庫；需維護 visibleStart/visibleEnd 或 transform 並重繪。
- 取數仍沿用現有 /api/assets/:symbol/ta；縮放為前端視窗，不回灌後端。