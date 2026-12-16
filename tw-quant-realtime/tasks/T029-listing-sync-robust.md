---
github_issue: N/A
title: 上市清單同步穩健化（連續缺席才下市／改用证券清單端點）
type: feat
priority: medium
status: done
depends_on:
- T004-etf-listing-sync
- T024-stock-universe-sync
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T029 - 上市清單同步穩健化

## 目標
現有清單來源 `STOCK_DAY_ALL`／`tpex_mainboard_daily_close_quotes` 是「當日有成交」快照，停牌/零成交會**被誤判下市**（從方格短暫消失）。
本任務讓下市判定穩健：連續 N 次同步缺席才標 `is_delisted`，或改用「上市證券本事清單」端點。對應先前檢視 #6/#8。

## 驗收標準
- [ ] 新增「清單存在性」追蹤：`etfs` 補 `miss_count`（或另表），單次同步缺席 +1、出現歸 0；達 `fugle.absence_delist`（預設 3）次才置 `is_delisted=1`。
- [ ] 或实证可用的「上市證券清單」端點（非成交快照；TWSE / TPEx 正式 list）取代成交快照做存在性比對；兩者擇一實現並註明取代表據。
- [ ] ETF 仍以 `00` 前綴、個股 4 位非 00 過濾；新上市/回復上市語意不變（T004）。
- [ ] 方格/查詢仍只列「非下市」；新上市滿期清回邏輯不變。
- [ ] 測試：模擬清單連續缺席 1、2 次不斷市、第 3 次才 delist；出現一次即歸零；「暫無成交但仍在清單（若採 list 端點）」不觸發 delist。
- [ ] 若採替代端點：以 mock 端點回傳測試斷言 parse 與過濾。

## 備註
- 對應先前檢視 #6（誤判下市）、#8（TPEx 抓 13801 再過濾笨重）。
- 保留現有 `STOCK_DAY_ALL`/`tpex_mainboard` 作為「成交資料」用途，「存在性」改由穩健來源判定。