---
github_issue: N/A
title: ETF 外部基本資料回填（規模/費用率/成立日/債券信用/經理人等 + 配息頻率/殖利率推導）
type: feat
priority: medium
status: pending
depends_on:
- T002-sqlite-schema-seed
- T010-import-institutional-shareholders-dividends
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T023 - ETF 外部基本資料回填

## 目標
回填「無法由站內計算」的進階屬性（規模、費用率、成立日、發行公司、債券年期、信用評等、主動式發行、
經理人、風險），並由既有配息資料推導配息頻率與殖利率，供 T022 advanced 打標與詳情頁顯示。
來源未串接前以手動 CSV importer 打通、預留 HTTP source 介面（同 T009/T010 模式）。

## 驗收標準
- [ ] schema 增補 `etfs.dividend_frequency TEXT`（冪等 migration；`ALTER TABLE ... ADD COLUMN` 包在「欄不存在才加」邏輯）。
- [ ] `ImportETFBasicCSV(ctx, reader)`：欄位 symbol/scale/expense_ratio/inception_date/issuer/bond_maturity/credit_rating/active_issuer/active_manager/risk_level；字段驗證、壞行跳過、回寫 etfs（同日冪等）。
- [ ] `InferDividendFrequency(ctx, symbol)`：由 dividends 的 ex_date 年度聚簇推導 月配(≥9)/季配(3–5)/年配(1)，回寫 `etfs.dividend_frequency`；無法判定留空。測試以 12 次/年→月配、3 次/年→季配。
- [ ] `LatestDividendYield(ctx, symbol)`：由 `dividend_yield` 取最新年度 `yield_pct`（T010 已彙總），供 advanced 殖利率分級讀取（不重複計算）。
- [ ] `risk_level` 對齊字典（低/中/高）；可由債券年期/信用或手動輸入。
- [ ] 只寫上述欄位；缺來源資料留空不臆造。
- [ ] 測試：固定 CSV 樣本斷言回填、壞行跳過；配息頻率推導各一例；殖利率讀回最新年度值。

## 備註
- 對應 plan.txt §二 2.1 advanced 細分、§八資料來源（發行公司／台灣指數公司／TWSE 概況）。
- 「標的指數」名稱來源若可得，於 T026 使用；本任務負責數值型基本資料。
- 個股（type=stock）這些欄大多不適用（規模/費用率/債券年期…），僅 issuer、風險、配息頻率可套用。