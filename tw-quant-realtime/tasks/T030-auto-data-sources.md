---
github_issue: N/A
title: 自動資料來源 — 三大法人/大股東/配息/基本資料接 TWSE/函觀站
type: feat
priority: medium
status: done
depends_on:
- T010-import-institutional-shareholders-dividends
- T023-etf-basic-data-backfill
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T030 - 自動資料來源

## 目標
三大法人、大股東、配息、ETF 基本資料目前僅 CSV importer（T009/T010/T023），本任務接上實際 HTTP 來源，
讓詳情頁三大法人/大股東/配息殖利率/基本資料有真實資料。對應先前檢視 #7。

## 驗收標準
- [ ] 三大法人：接 TWSE 三大法人買賣 OpenAPI（外資/投信/自營，含ETF與個股）→ `institutional_trading`（每日/每檔）；沿用 T010 upsert 語意、壞值跳過。
- [ ] 大股東：接集保股權分散表或觀測站大股東持股 → `major_shareholders`（季度基準）。
- [ ] 配息/除權息：接 TWSE 除權息公告或發行公司 → `dividends`，並以 T010 `SummarizeDividendYield` 得年度殖利率（ETF 與個股同一表）。
- [ ] ETF 基本資料：接發行公司/台灣指數公司/TWSE 概況之「規模/費用率/成立日/發行公司/債券年期/信用/主動式發行/經理人」→ 沿用 T023 `UpsertETFBasic`；沿用 T023 CSV importer 為備援。
- [ ] 每來源置於可注入的 HTTP fetcher（URL/client 可測），經由 scheduler/手動 `POST /api/admin/batch` 驅動；單來源失敗不中斷其他。
- [ ] 欄位驗證、壞行跳過、同日冪等沿用既有 importer。
- [ ] 測試：以 mock 端點（httptest）回傳各來源真實形狀 JSON/CSV，斷言解析→對應表寫入與 `total_net`／殖利率/頻率推導正確。
- [ ] 目標來源以實際回應形狀為準（須先抓真實文件格式再實作，避免臆測欄名）。

## 備註
- 對應先前檢視 #7（僅 CSV importer）；詳細頁資料因此可自動更新。
- 三大法人/配息 TWSE/觀測站多為免費公開端點（無 key）；先確認端點與回應再實作。
- ETF 基本資料多來自發行公司官網，若無結構化來源，保留 CSV importer 為主要路徑並在此說明。