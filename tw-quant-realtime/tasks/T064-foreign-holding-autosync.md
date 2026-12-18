---
id: T064-foreign-holding-autosync
title: 外資持股比率自動回填（TWSE MI_QFIIS）
status: done
depends_on:
- T059-stock-data-sources-research
- T062-stock-institutional-t86-autosync
assignee: "pi with opencode"
created: 2026-12-18
updated: 2026-12-18
---

## 問題
個股「外資持股比率」沒有資料來源。T059 研究後續實測發現關鍵細節：
MI_QFIIS 的 `selectType=ALL` **回傳 0 筆**，必須逐「產業別代碼」（01–38）
查詢，合計 1,673 筆（上市全涵蓋）。

## 修法
- schema：新增 `foreign_holding`（symbol, date, issued_shares, foreign_shares, pct；
  PK(symbol,date)；pct=全體外資及陸資持股比率）
- store：`UpsertForeignHolding`（同日冪等）＋`GetForeignHoldings(symbol, limit)`
- importer/foreign.go：
  - 逐產業碼（01–38）抓 `fund/MI_QFIIS?date=&selectType=XX&response=json`
  - 欄位以回應 fields 為準找索引；千分位解析（持股比率为無千分位浮點）
  - 同一日期多次抓取結果合併（不同產業不重疊）；只寫入 universe 內 symbol
  - 單一產業失敗不中斷其他；全日無資料回明確錯誤
- main：`syncFundamentals` 增加外資持股步驟（與 T86/月營收同一 hook）
- api：`GET /api/assets/:symbol/foreign-holding?limit=`（近 N 日）
- 前端：個股補充資訊（T053）新增「外資持股」——最新日持股比率/持股股數/發行股數，
  以及與 5 個交易日前的比率差

## 已知限制（誠實記錄）
- **上櫃（TPEx）無對應來源**：實測 `mopsfin_t187ap06_O` 與統計頁皆不存在
  （soft-404），因此僅涵蓋上市（與 T062 三大法人同範圍）。
- MI_QFIIS 需 38 個請求（無 ALL 批量選項），每日一次可接受。

## 驗收
- [x] live log 見「外資持股回填完成 imported>0」
- [x] `GET /api/assets/2330/foreign-holding` 有當日資料
- [x] 個股補充資訊顯示外資持股比率與 5 日變化；ETF 不出現
- [x] 單測：產業碼走查、欄位以 fields 為準、千分位、全日無資料/單一失敗
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-18）
- 上市個股外資持股比率每日自動帶入；上櫃無來源（記錄在案）。