---
id: T065-stock-profile-autosync
title: 公司基本資料自動回填（TWSE t187ap03_L＋TPEx mopsfin_t187ap03_O）→ 個股總覽
status: done
depends_on:
- T059-stock-data-sources-research
- T062-stock-institutional-t86-autosync
assignee: "pi with opencode"
created: 2026-12-18
updated: 2026-12-18
---

## 問題
個股總覽缺公司層級資訊：公司全名、董事長、產業別、地址。T059 研究實測兩個來源
可用，但**欄位命名不同**：TWSE `t187ap03_L` 用中文鍵、TPEx `mopsfin_t187ap03_O`
用英文鍵；兩邊「產業別」都是代碼（01/33…），需要代碼→名稱對照。

## 修法
- schema：新增 `stock_profile`（symbol PK：full_name/short_name/industry/chairman/gm/
  address/tax_id/capital/listed_date/website；只存個股適用欄位）
- 產業代碼→名稱對照表（35 碼）：**由官方資料本身 join 導出**（t187ap05_L 的
  「公司代號＋中文產業名」× t187ap03_L 的「代號＋代碼」），非手寫臆測；
  17 碼有「金融業／金融保險業」兩種官方縮寫，取較完整者
- store：`UpsertStockProfile`（冪等）＋`GetStockProfile(symbol)`
- importer/company.go：兩個 fetcher 各自映射到同一 record（中文鍵／英文鍵兩套對映）；
  民國日期 19620209 → 1962-02-09；實收資本額為元；只寫入 universe 內 symbol
- main：`syncFundamentals` 增加公司基本資料步驟
- api：`GET /api/assets/:symbol` 詳情回傳加上 `profile`（symbol, full_name, industry,
  chairman, address, tax_id, capital, website, listed_date；無資料時不帶該鍵）
- 前端：個股補充資訊（T053）新增 公司全名／董事長／產業別／實收資本額(億元)／
  統一編號／網址；ETF 不出現（detail 的 type 判斷已在 T053 處理）

## 驗收
- [x] live log 見「公司基本資料回填完成 imported>0」
- [x] `GET /api/assets/2330` 含 profile（台積電：全名/董事長/產業別/地址…）
- [x] 個股補充資訊顯示上述欄位；ETF 不出現
- [x] 單測：中文鍵/英文鍵兩映射、民國日期、代碼→名稱、未知 symbol 略過、冪等
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-18）
- 上市＋上櫃公司基本資料全自動帶入；產業對照表由官方資料導出。