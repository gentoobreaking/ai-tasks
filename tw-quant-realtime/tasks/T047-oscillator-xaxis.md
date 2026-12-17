---
github_issue: N/A
title: 技術分析 — MACD/RSI/KDJ 子圖顯示時間軸
type: feat
priority: low
status: done
depends_on:
- T035-ta-frontend-dashboard
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17

## 結案紀錄（2026-12-17）
- 子圖 X 軸完成；日K→MM-DD、分時→HH:mm；隨視窗縮放平移更新。
---

# T047 - 指標子圖 X 軸（日期）

## 需求
MACD、RSI、KDJ 三個子圖目前只有 Y 軸刻度，沒有 X 時間軸（K 線主圖已有）。

## 驗收標準
- [ ] 三個子圖底部加入日期刻度（與主圖同規則：依可見視窗取 ~5 個等距刻度，
      標 MM-DD 或 HH:mm）
- [ ] 拉桿縮放/平移後標籤跟著視窗更新（沿用 anaView 切片）
- [ ] node --check；手動驗證與主圖刻度對齊