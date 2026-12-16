---
github_issue: N/A
title: Yahoo 持股明細同步研究與實作
type: feat
priority: low
status: in_progress
depends_on:
- T043-my-holdings
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

# T048 - 從 tw.stock.yahoo.com/portfolios 同步持股

## 需求
研究是否能從 Yahoo 股市「持股明細」同步到本系統自有持股（例如做一個同步按鈕）。

## 驗收標準
- [ ] 研究紀錄：實際探測 Yahoo 端點（認證/cookie/crumb 需求）並記錄可行/不可行
- [ ] 若不可行：提供誠實替代方案（Yahoo CSV 手動匯入按鈕或貼上 JSON），
      並在使用者介面標註限制
- [ ] 若可行：實作同步按鈕（設定頁或持股頁），含錯誤處理與 dry-run 預覽
- [ ] 測試/手動驗證；文件更新

## 備註
- 不得臆造端點格式；先探真實格式（含需要登入的 401/307 回應）再決定。
- 個資 considerations：Yahoo 持股屬使用者個資，僅本機處理、不上傳。