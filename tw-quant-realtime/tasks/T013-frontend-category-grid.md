---
github_issue: N/A
title: 前端 — 分類方格頁（無搜尋/篩選）
type: feat
priority: medium
status: done
depends_on:
- T012-frontend-home-categories
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T013 - 前端 — 分類方格頁（無搜尋/篩選）

## 目標
依使用者需求實作分類方格頁：新頁顯示，上方僅「回首頁」按鈕與分類標題，下方直接方格格，**不放搜尋列與篩選列**。路由 `/category/:dimension/:value`。

## 驗收標準
- [ ] 路由 `/category/:dimension/:value` 為獨立分頁（點分類從首頁進來）
- [ ] 頁面上方**僅有**「回首頁」按鈕 + 分類標題（如「半導體」「槓桿反向」），別無其他控制項
- [ ] 下方直接為方格網格（grid card）呈列該分類全部標的（呼叫 `GET /api/assets?dimension=&value=`）
- [ ] 方格內容包含：代碼、名稱、即時價、漲跌幅、市值/淨值變化、新上市標記（is_new）
- [ ] **不得出現搜尋輸入框與篩選列**（嚴謹驗收項）
- [ ] 點方格 → 跳 `/detail/:symbol`
- [ ] 方格即時價以 SSE 更新
- [ ] 回首頁按鈕清楚可見並返回 `/`

## 備註
- 對應 plan.txt §五分類頁 UI 規範——這是使用者明確且嚴格的 UX 要求
- 方格建議響應式 grid（minmax），本機瀏覽器使用
- 「無搜尋/篩選」為硬性需求，驗收時逐項確認