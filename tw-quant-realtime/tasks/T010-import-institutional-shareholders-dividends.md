---
github_issue: N/A
title: 歷史資料匯入 — 三大法人、大股東、配息與年化殖利率
type: feat
priority: medium
status: done
depends_on:
- T002-sqlite-schema-seed
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T010 - 歷史資料匯入 — 三大法人、大股東、配息與年化殖利率

## 目標
實作四個 importer（三大法人、大股東、配息、年度殖利率彙總）。模組路徑：`internal/importer`。

## 驗收標準
- [ ] `ImportInstitutional`：寫入 institutional_trading(symbol,date,foreign_net,trust_net,dealer_net,total_net)，同日冪等
- [ ] `ImportShareholders`：寫入 major_shareholders(symbol,shareholder_name,shares,pct,change_shares,as_of_date)
- [ ] `ImportDividends`：寫入 dividends(symbol,ex_date,cash_dividend,stock_dividend,dividend_type)
- [ ] `SummarizeDividendYield`：彙總 dividend_yield(symbol,year,total_cash,yield_pct)，yield_pct=年度總現金股利/年度參照價
- [ ] 三大法人來源 TWSE OpenAPI（外資/投信/自營）；大股東來源集保股權分散表；來源未串接前可用 CSV
- [ ] 欄位驗證與壞行跳過，記錄 warn 不中斷
- [ ] 測試：固定樣本斷言 total_net 計算、年化殖利率彙總（具體數值）；≥3 個壞輸入案例斷言跳過

## 備註
- 對應 plan.txt §二 2.8–2.10、§六 三大法人/大股東/配息/整年殖利率
- 配息頻率（月/季/年配）可由 ex_date 分布推導，亦可併入 dividends 標記供 advanced 維度
- 供 T015 前端頁籤使用