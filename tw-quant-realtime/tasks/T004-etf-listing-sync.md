---
github_issue: N/A
title: 交易所清單同步與新上市/下市偵測
type: feat
priority: high
status: done
depends_on:
- T002-sqlite-schema-seed
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T004 - 交易所清單同步與新上市/下市偵測

## 目標
從 TWSE/TPEx API 拉取 ETF 清單，與 DB 比對差異：新代碼自動插入並標「新上市」、消失代碼標「下市」並從顯示移除但保留歷史。模組路徑：`internal/sync/listing.go`、`internal/store/etfs.go`。

## 驗收標準
- [ ] 可從 TWSE OpenAPI 取得上市 ETF 清單、TPEx 取得上櫃 ETF 清單（代碼/名稱/上市別）
- [ ] 比對 DB `etfs`：新代碼 → INSERT 且 `is_new=1`、`is_delisted=0`，並記錄 `new_since`
- [ ] `is_new=1` 滿 30 天，下次同步自動清回 `is_new=0`
- [ ] DB 有但清單已消失的代碼 → 設 `is_delisted=1`；查詢/方格預設 `WHERE is_delisted=0` 過濾，歷史資料不刪
- [ ] 同步可重入且冪等（同日多次執行結果一致）
- [ ] 測試：以模擬清單「新增一隻、移除一隻、保持不變」斷言 is_new/is_delisted 正確翻號
- [ ] 抓取失敗（網路/HTTP 5xx）時回傳 error 但不汙染現有資料

## 備註
- 對應 plan.txt §六、§七自動維護需求
- 排程由 T018 呼叫；此任務只提供 `SyncListings(ctx)` 函式與 diff 邏輯
- 需對應規格：plan.txt §二 etfs、§七 新上市/下市