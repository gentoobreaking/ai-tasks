---
github_issue: N/A
title: 持股頁分頁（個股行情/自訂檢視）+ 組合歷史走勢線
type: feat
priority: medium
status: done
depends_on:
- T043-my-holdings
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17

## 結案紀錄（2026-12-17）
- 三分頁＋自訂欄位（localStorage）＋組合歷史走勢線（日收盤價×當時持股）完成。
- 順帶修正隨選報價寫回（盤後不再每次重打 Fugle REST）。
---

# T046 - 持股頁分頁與組合歷史走勢

## 需求（承接 T043 保留項）
- 分頁：個股行情 / 自訂檢視
- 組合歷史走勢線

## 驗收標準
- [ ] 分頁：「持股明細 / 個股行情 / 自訂檢向」三個 tab
- [ ] 個股行情：持股標的的即時報價看板（價、漲跌%、量、市值），即時更新
- [ ] 自訂檢視：可勾選要顯示的欄位（自訂欄位組合），選擇當下即時生效
- [ ] 組合歷史走勢線：以「每日收盤價 × 當時持股股數」重算的歷史組合市值
      （資料來自 Fugle 日 K＋交易紀錄，非虛構），提供 1M/3M/6M 切換
- [ ] 後端 GET /api/holdings/history?range= ；短暫 in-memory cache 避免重複打 Fugle
- [ ] 無資料/無 key 時明確提示不 panic；測試 + node --check + live 驗證