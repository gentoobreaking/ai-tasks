---
id: T062-stock-institutional-t86-autosync
title: 個股三大法人（上市）TWSE T86 自動回填
status: done
depends_on:
- T059-stock-data-sources-research
- T036-data-sources-institutional-dividends
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 問題
個股頁「三大法人」目前只有 CSV 匯入（T009/T036），沒有自動來源——這是以後
「個股頁資料不完整」的最大缺口。T059 研究實測：TWSE T86 三大法人買賣超日報
單一請求即可覆蓋全市場（約 1.9MB JSON、無金鑰）。

## 修法
- store：新增 `SymbolExists`（判斷 symbol 是否在 universe，避免 FK 失敗與宇宙污染）。
- importer `t86.go`：
  - `T86Fetcher`（BaseURL/HTTP 可注入供測試）→ `FetchT86(ctx, YYYYMMDD)`
  - `ImportT86Latest(ctx, st, fetch, from, lookbackDays, logger)`：由参考日向前回溯
    （預設 7 天）找第一個有資料的交易日再匯入；無資料回明確錯誤
  - 欄位以回應的 `fields` 為準找索引（不寫死位置）：外陸資買賣超(不含外資自營商)、
    投信買賣超、自營商買賣超、三大法人買賣超（缺項由前三者加總）
  - 單位「股」與既有 CSV 一致；同日冪等（UpsertInstitutional）
- main：`runStartupSync` 結尾跑一次；排程每日批次亦跑（scheduler 新增
  `WithInstitutionalSync` hook，與 WithAdvancedSync 同模式）。
- 上櫃（TPEx）無 OpenAPI 逐檔端點（T059 實測），故只涵蓋上市；上櫃維持 CSV 匯入。

## 驗收
- [x] live 啟動日誌見「三大法人回填完成 imported>0」
- [x] `/api/assets/2330/institutional` 有資料、個股詳情頁三大法人分頁不再空白
- [x] 重跑冪等（同日覆寫不複製）
- [x] 單測：解析（含千分位/空值/缺 total 加總）、回溯取最近交易日、未知 symbol 略過
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-17）
- T86 自動回填上線；上市個股與 ETF 三大法人改為日切批次自動帶入。