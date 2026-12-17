---
id: T059-stock-data-sources-research
title: 個股資料來源全自動回補可行性研究（TWSE/TPEx/FinMind/Yahoo/TDCC 實測）
status: done
depends_on:
- T036-data-sources-institutional-dividends
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題（使用者提問）
1. 個股頁面資料仍不完整，是否可以用這些頁面當資料來源？
   - https://www.twse.com.tw/zh/products/securities/etf/products/content.html?00406A
   - https://tw.stock.yahoo.com/quote/00406A.TW/profile
2. 日後個股相關資訊全自動回補，資料來源有哪些？

## 實測結論（2026-12-17，逐端點實際打過）

| 資料 | 來源 / 端點 | 實測 | 結論 |
|---|---|---|---|
| 個股三大法人（上市） | `https://www.twse.com.tw/fund/T86?date=YYYYMMDD&selectType=ALL&response=json` | 200、1.94MB JSON，逐檔「外陸資/投信/自營商/合計」買賣超 | ✅ **可全自動，一次抓全市場** |
| 三大法人市場總計 | `.../fund/BFI82U?response=json&dayDate=&type=day` | 200 JSON | ✅ |
| 外資持股比率（上市） | `.../fund/MI_QFIIS?response=json` | 200 JSON | ✅ |
| 公司基本資料（上市） | `https://openapi.twse.com.tw/v1/opendata/t187ap03_L` | 200、776KB，公司全名/董事長/產業別/地址/統一編號/實收資本額 | ✅ |
| 公司基本資料（上櫃） | `https://www.tpex.org.tw/openapi/v1/mopsfin_t187ap03_O` | 200、944KB | ✅ |
| 月營收（上市/上櫃） | `t187ap05_L` / `mopsfin_t187ap05_O` | 200 JSON | ✅ |
| 配息 | FinMind `TaiwanStockDividend` | 免費層實測 200 success（逐檔） | ✅ 已在使用（T036/T041） |
| ETF 基本資料 | `t187ap47_L` | 200、180KB | ✅ 已在使用（T023） |
| 上櫃三大法人（逐檔） | TPEx OpenAPI | 嘗試的路徑皆回傳首頁 HTML（soft-404） | ❌ 上櫃無 OpenAPI 逐檔法人 |
| 大股東 | 集保 TDCC opendata | 404 | ❌ 維持 CSV 匯入（T009/T010） |
| Yahoo 個股資料 | `query1.finance.yahoo.com` quoteSummary | 401 Invalid Crumb（需 cookie+crumb） | ❌ 不可直接用（與 T048 的 403 結論一致） |
| TWSE ETF 產品頁 | 該 HTML 頁本身 | 靜態頁、無資料端點；其內容即出自 t187ap47_L 等 OpenAPI | 頁面不是來源，直接用 OpenAPI 更好 |
| MOPS 財報 | mops.twse.com.tw | 首頁 302 → /mops；財報需表單 POST、非 JSON | ⚠️ 成本高，暫不考慮 |

## 結論／建議（實作順序）
1. **個股三大法人（上市）接 TWSE T86**：本專案目前只有 CSV 匯入（T009），這是
   「個股頁面資料不完整」的最大缺口；T86 單次請求即可覆蓋全市場，接進
   `internal/importer`＋日切批次即可全自動（上櫃另尋管道）。
2. **公司基本資料**：`t187ap03_L`（上市）＋`mopsfin_t187ap03_O`（上櫃）→ 可回填
   公司全名/董事長/產業/地址，補個股總覽。
3. **月營收**：`t187ap05_L`＋`mopsfin_t187ap05_O` → 個股基本面補充。
4. 外資持股比率（MI_QFIIS）：價值中等，可與 1 合併做。
5. 上櫃三大法人逐檔、TDCC 大股東、MOPS 財報、Yahoo：維持現狀（CSV 匯入或不做）。

## 結案紀錄（2026-12-17）
- 研究完成，端點全部實測驗證；實作部分列為後續任務（T062 起），
  依使用者決策範圍再動工。