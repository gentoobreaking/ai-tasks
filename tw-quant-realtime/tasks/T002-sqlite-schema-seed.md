---
github_issue: N/A
title: SQLite Schema、Migration 與分類字典 seed
type: feat
priority: high
status: done
depends_on:
- T001-go-backend-skeleton
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-15
---

# T002 - SQLite Schema、Migration 與分類字典 seed

## 目標
建立 plan.txt §二 的 11 張表 DDL、冪等 migration 機制，並 seed 分類字典。模組路徑：`internal/store/schema.sql`、`internal/store/migrate.go`、`internal/store/seed_categories.go`。

## 驗收標準
- [ ] `schema.sql` 以 `CREATE TABLE IF NOT EXISTS` 建立：etfs、watchlist、alert_logs、nav_daily、holdings、holdings_changes、holding_industries、institutional_trading、major_shareholders、dividends、dividend_yield、categories、etf_categories
- [ ] 主鍵與外鍵如 plan：etfs.symbol(PK)；nav_daily 主鍵 (symbol,date)；holdings 主鍵 (symbol,holding_symbol,as_of_date)；etf_categories 主鍵 (symbol,category_id)
- [ ] migration 為冪等（重複執行不報錯、不毀資料）；啟動時自動 `migrate(db)`
- [ ] 開啟 `PRAGMA foreign_keys=ON` 與 WAL 模式
- [ ] seed 寫入 categories 四大維度選項：market（上市/上櫃）、form（股票型/債券型/主動式/槓桿反向/期貨型/平衡型/海外成分）、direction（16 個投資方向）、advanced（配息頻率/殖利率/發行公司/規模/費用率/成立年限/近1月/3月/1年漲跌/風險/折溢價/成交量/台積電占比/集中度/債券年期/信用/主動式發行公司/經理人），各帶 display_order
- [ ] 測試：以 `go test` 開暫存 DB，斷言 13 張表皆存在且 categories 種子列數正確

## 備註
- DDL 對應 plan.txt §二各表欄位；本機 SQLite 單檔
- seed 只寫 categories 字典（分類選項），不寫 etf_categories 關聯（由 T005 tagger 產生）