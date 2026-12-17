---
id: T058-alert-manual-delete
title: 最近告警支援單筆／多選批次刪除
status: done
depends_on:
- T016-frontend-watchlist-page
- T033-ops-retention-backup
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題（使用者詢問）
監控頁「最近告警／尚無告警」**只有列出、沒有任何刪除介面**（單筆與多筆都無法刪）。
保留時間自動清理（T033/T057）只會處理過期紀錄，使用者想手動清掉時沒有辦法。

## 修法
- store：`DeleteAlerts(ctx, ids []int64) (int, error)`——依 id 刪除 alert_logs，
  回傳實際刪除筆數（批次、單筆皆可；id 清單為空視為 no-op）。
- api：
  - `DELETE /api/alerts/:id`（單筆）
  - `POST /api/alerts/delete`（body `{"ids":[1,2,3]}`，多選批次）
- 前端監控頁「最近告警」：每列加 checkbox ＋列尾刪除鈕；表頭加全選＋
  「刪除所選 (n)」；單筆刪除與批次刪除皆有確認對話框；刪完重新載入，
  清空後顯示「尚無告警」。

## 驗收
- [x] 單筆刪除 → 該列消失、DB 少一筆
- [x] 多選＋全選＋批次刪除 → 只有選中的被刪
- [x] 刪完回到「尚無告警」提示
- [x] 空清單呼叫不誤刪其他資料
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-17）
- 完成；單筆 + 多選批次刪除介面上線。