---
github_issue: N/A
title: 歷史資料匯入 — 淨值、成分股、成分股進出、行業分類
type: feat
priority: medium
status: done
depends_on:
- T002-sqlite-schema-seed
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T009 - 歷史資料匯入 — 淨值、成分股、成分股進出、行業分類

## 目標
實作四個 importer（nav_daily、holdings、holdings_changes、holding_industries），資料來源以發行公司/指數公司公告，未串接前可用手動 CSV 匯入。模組路徑：`internal/importer`。

## 驗收標準
- [ ] `ImportNav`：寫入 nav_daily(symbol,date,nav,prev_nav,change_pct)；change_pct 由前後 nav 計算
- [ ] `ImportHoldings`：寫入 holdings(symbol,holding_symbol,holding_name,weight_pct,industry,as_of_date)，同日覆蓋冪等
- [ ] `DetectHoldingChanges`：比對兩期 holdings，產生 holdings_changes（in/out 與 weight_before/weight_after、detected_date）
- [ ] `SummarizeIndustries`：由 holdings 依 industry 彙總 weight_pct 寫入 holding_industries
- [ ] 每個 importer 有欄位驗證與壞行跳過（記錄 warn log，不中斷整批）
- [ ] 測試：以固定 CSV 樣本，斷言進出偵測（一隻進、一隻出、一隻調權）與行業彙總百分比正確；≥3 個壞輸入案例逐一斷言跳過

## 備註
- 對應 plan.txt §二 2.4–2.7、§六 每日淨值/成分股/進出/行業
- 來源未定前先以 CSV importer 打通，介面預留 HTTP source
- 行業標籤沿用台灣股市產業分類（如半導體、金融、航運…），供 T014 圓餅圖使用