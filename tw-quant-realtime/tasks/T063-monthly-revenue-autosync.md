---
id: T063-monthly-revenue-autosync
title: 月營收自動回填（TWSE t187ap05_L ＋ TPEx mopsfin_t187ap05_O）
status: done
depends_on:
- T059-stock-data-sources-research
- T062-stock-institutional-t86-autosync
assignee: "pi with opencode"
created: 2026-12-18
updated: 2026-12-18
---

## 問題
個股基本面資料（月營收）目前完全沒有來源。T059 研究實測 TWSE 與 TPEx 的月營收
OpenAPI **欄位結構完全一致**（中文鍵），各一次請求即可覆蓋全市場。

## 修法
- schema：新增 `monthly_revenue`（symbol, year_month YYYY-MM, revenue/prev_month/
  prev_year/mom_pct/yoy_pct/cum_revenue/cum_prev_year/cum_yoy_pct；PK(symbol,year_month)；
  單位千元，與來源一致）
- store：`UpsertMonthlyRevenue`（同日冪等）＋`GetMonthlyRevenue(symbol, limit)`
- importer `revenue.go`：
  - TWSE `t187ap05_L`（上市）與 TPEx `mopsfin_t187ap05_O`（上櫃）兩個 fetcher，
    共用同一套中文欄位解析（欄位以名稱為準、不寫死索引）
  - 民國「資料年月」(11511) → `2026-11`；千分位/空值解析
  - 只寫入 universe 內的 symbol（SymbolSet 一次載入）
  - 單一來源失敗不中斷另一個（各別記 Warn）
- main：`syncFundamentals` 於啟動與每日批次執行（與 T86 同一 hook，
  scheduler `WithInstitutionalSync` 更名為 `WithFundamentalsSync` 統一外部公開資料回填）
- api：`GET /api/assets/:symbol/revenue`（近 N 月，預設 24、上限 60）
- 前端：個股詳情頁新增「月營收」分頁（僅個股顯示），表格顯示年月/當月營收/
  月增率/年增率/累計營收/累計年增率；ETF 不顯示該分頁

## 驗收
- [x] live log 見「月營收回填完成 imported>0」
- [x] `GET /api/assets/2330/revenue` 有 2026-11 資料（台積電）
- [x] 個股詳情頁有「月營收」分頁且正確顯示；ETF 詳情頁無該分頁
- [x] 單測：民國年月轉換、千分位/空值、未知 symbol 略過、同日冪等
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-18）
- 上市＋上櫃月營收全自動帶入（每日日切批次）。