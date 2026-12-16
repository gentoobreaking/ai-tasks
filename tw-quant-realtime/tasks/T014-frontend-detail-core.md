---
github_issue: N/A
title: 前端 — 詳情頁（總覽 / 成分股 / 淨值）
type: feat
priority: medium
status: done
depends_on:
- T013-frontend-category-grid
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T014 - 前端 — 詳情頁（總覽 / 成分股 / 淨值）

## 目標
實作 ETF 詳情頁三個頁籤與「返回分類頁」。路由 `/detail/:symbol`，以 tab 切換。

## 驗收標準
- [ ] 路由 `/detail/:symbol`，採頁籤：總覽、產業與成分股、淨值（三大法人/大股東/配息由 T015 續）
- [ ] 詳情頁有「返回分類頁」按鈕，回到上次瀏覽的分類頁
- [ ] **總覽**：基本資訊（代碼/名稱/型態/發行公司/規模/費用率/成立日/風險）+ 分類標籤 + 進階指標（折溢價、成交量、台積電占比、集中度、近 1/3/12 月、債券年期/信用、主動式發行/經理人）
- [ ] **產業與成分股**：行業佔比圖 + 成分股持倉表 + 成分股進出紀錄表（呼叫 /industries、/holdings、/holdings/changes）
- [ ] **淨值**：每日淨值折線圖（呼叫 /nav；無圖表庫以簡易 SVG/canvas 自繪）
- [ ] 總覽提供即時價以 SSE 更新
- [ ] 資料載入失敗顯示明確錯誤而非白畫面

## 備註
- 對應 plan.txt §六詳情頁
- 圖表自繪（SVG）避免重型依賴，維持「無建置」原則
- 返回分類頁需記住來源分類（history state 或 sessionStorage）