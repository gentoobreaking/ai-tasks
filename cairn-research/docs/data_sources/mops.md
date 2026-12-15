# docs/data_sources/mops.md — MOPS / TWSE OpenAPI 財報與月營收調查

調查日期：2026-11-22（Step 5）。所有端點皆實際請求後才寫入程式；樣本存於
`engine/gateway/providers/FIXTURES/`（TWSE OpenAPI）與
`engine/gateway/providers/mops/FIXTURES/`（MOPS HTML）。

## 1. 結論（先講重點）

| 資料 | 自動化來源 | 狀態 |
|---|---|---|
| 資產負債表 | TWSE OpenAPI `t187ap07_L_ci` | 可自動化（T0） |
| 綜合損益表（累計） | TWSE OpenAPI `t187ap06_L_ci` | 可自動化（T0） |
| 月營收（當月） | TWSE OpenAPI `t187ap05_L` | 可自動化（T0），僅當月 |
| 重大訊息（當日） | TWSE OpenAPI `t187ap04_L` | 可自動化（T0/T1），僅當日 |
| 現金流量表 | MOPS HTML `t164sb05` | 可自動化（T2/MOPS） |
| 歷史月營收 | MOPS HTML `t05st10_ifrs` | 可自動化（T2/MOPS） |

**MOPS 自動化已開放。** 依 PHASE0 附錄 A/C 更新規定（2026-11-24）：golden 數值必須由腳本從官方財報/MOPS 抄錄，Agent 不得代填，可自動化爬取 MOPS 官方網頁（`https://mops.twse.com.tw/`、`https://mopsov.twse.com.tw/`），不採用 FinMind、Goodinfo、鉅亨網等第三方資料。

## 2. TWSE 官方 OpenAPI（自動化來源）

Base：`https://openapi.twse.com.tw/v1/opendata/`；回應為 JSON 陣列（全市場）。

### 2.1 資產負債表 `t187ap07_L_ci`

- 必要欄位：`出表日期`、`年度`、`季別`、`公司代號`、`公司名稱`、`流動資產`、
  `非流動資產`、`資產總計`、`流動負債`、`非流動負債`、`負債總計`、`權益總計` 等 30 欄。
- 期間：`年度`（民國）+ `季別` → 季末時點（例：`115`/`3` → 2026-09-30）。
- 單位：新台幣**仟元**（字串含 `.00`）。
- 更新：每季財報公告後；`出表日期` 為資料集出表日（非公司公告日）。

### 2.2 綜合損益表 `t187ap06_L_ci`

- 必要欄位：`出表日期`、`年度`、`季別`、`公司代號`、`營業收入`、`營業成本`、
  `營業毛利（毛損）`、`營業利益（損失）`、`稅前淨利（淨損）`、`本期淨利（淨損）`、
  `基本每股盈餘（元）` 等 33 欄。
- 口徑：**年初至季末累計**（單季還原由 T-007 負責）。
- 單位：仟元；EPS 為元。
- 注意：空字串代表該科目不適用/未揭露，parser 轉為 `None`，不得當 0。

### 2.3 月營收 `t187ap05_L`

- 必要欄位：`出表日期`、`資料年月`（民國 `11510`）、`公司代號`、`公司名稱`、
  `營業收入-當月營收`、`營業收入-上月營收`、`營業收入-去年當月營收`、
  `累計營業收入-當月累計營收`、`累計營業收入-去年累計營收`、增減百分比、`備註`。
- 單位：仟元。
- **限制：僅當月。** 2026-11-22 實測 `?date=`、`?year=&month=`、`?yyyymm=` 皆無效，
  永遠回最新月份。歷史月營收只能手動匯入。

### 2.4 重大訊息 `t187ap04_L`

- 必要欄位：`出表日期`、`發言日期`、`發言時間`、`公司代號`、`公司名稱`、
  `主旨 `（注意尾端空白）、`符合條款`、`事實發生日`、`說明`。
- 時間：`發言日期`（民國 `1151121`）+ `發言時間`（`54035` → 05:40:35，台北時間）。
- 內容：`說明` 為多行原文（CRLF），Phase 0 只入庫原文、不做 Claim 擷取。
- **限制：僅當日**（`t187ap04_L` 為每日公告彙總）。

## 3. MOPS HTML（手動匯入格式）

### 3.1 個股財報三表

- 資產負債表：`https://mopsov.twse.com.tw/mops/web/t164sb03?...`（合併）
- 綜合損益表：`t164sb04`（同時有單季與累計欄位）
- 現金流量表：`t164sb05`（僅累計）
- 表頭：`會計項目 | 115年第3季 | 114年第3季 | 115年01月01日至115年09月30日 | ...`
- 資產負債表每個期間有「金額 / %」兩欄；現金流量表只有「金額」一欄。
- 單位：新台幣仟元（頁面標示）。
- 科目名稱以 MOPS 原文為準（資產負債表為「資產總額/負債總額/權益總額」，
  與 OpenAPI 的「資產總計/負債總計/權益總計」不同）。

### 3.2 月營收 `t05st10_ifrs`

- `POST https://mopsov.twse.com.tw/mops/web/ajax_t05st10_ifrs`（`co_id`/`year`/`month`）
- 直式 key-value：`本月`、`去年同期`、`增減金額`、`增減百分比`、`本年累計`、`去年累計`。
- 單位：新台幣仟元；另含「備註 / 營收變化原因說明」。

### 3.3 重大訊息 `t05st01`

- 列表頁：`公司代號 / 公司名稱 / 發言日期 / 發言時間 / 主旨`，無完整 `說明` 內文。
- Phase 0 只入庫原文；完整內文需另存公告頁面（同樣受 robots 限制，手動下載）。

## 4. 格式變更偵測（結構指紋）

`engine/gateway/providers/twse_openapi.py` 以三層指紋判斷：

1. **必要欄位存在性**：每個 dataset 一組 `required_keys`（見上）。
2. **列數範圍**：財報/月營收 800–2,000 列；重大訊息 0–10,000 列。
3. **關鍵欄位格式**：`出表日期` 必須民國 7 碼、`資料年月` 民國 5 碼、
   `年度/季別` 為數字、重大訊息 `主旨 ` 非空。

任一不符 → `SchemaChangeError`，整批不入庫並寫 `audit_log.schema_change_detected`。
MOPS HTML 手動匯入則以 `parse_document` 解析失敗視為格式變更（Gateway validator
與 manual_import 共用同一 parser）。

## 5. 手動匯入 CLI

```bash
python -m engine.gateway.manual_import \
  --source mops_financials --symbol 2330 --period 2026Q3 \
  --file t164sb05_2330_115Q3.html \
  --published-at 2026-11-14T18:00:00+08:00 --importer alice \
  --original-source MOPS \
  --original-url https://mopsov.twse.com.tw/mops/web/t164sb05
```

- `source_id` 一律 `manual_import`；`source_type` 由 `--source` 決定。
- 流程：讀檔 → sha256 → 以 `parse_document` 解析/驗證 → 快照 → Evidence + audit
  同一交易入庫（失敗不留部分資料）。
- `meta` 記錄 `original_source`、`original_url`、`importer`、`imported_at`、
  `file_sha256`、`file_name`、`logical_source`、`period`、`declared_official`。
- **Tier**：預設 `T3`；僅當 (a) sha256（工具必算）、(b) importer/imported_at、
  (c) 聲明原始來源為 MOPS/官方且 URL host 為 `twse.com.tw`/`tpex.org.tw` 時，
  升級 `T1` 並寫 `audit_log.manual_import.tier_upgrade`；未達條件但有聲明則寫
  `tier_declined`。Validator 一律用 `Repository.get_effective_tier()`。

## 6. 已知不穩定處 / 缺口

1. **MOPS robots 全面禁止自動化**：歷史月營收、現金流量表、公告內文只能手動匯入。
2. **TWSE OpenAPI 僅當期**：月營收/重大訊息無歷史參數；每日快照可累積，但無法回填。
3. **`出表日期` 非公告日**：財報/月營收的 `published_at` 以出表日當天 23:59:59
   台北時間保守估計，並標記 `published_at_estimated`（寫 audit_log）。
4. **WAF**：`mops.twse.com.tw` 對非瀏覽器流量回安全性頁面；即使 robots 允許也不可依賴。
5. **科目名稱不一致**：OpenAPI 與 MOPS HTML 的總計科目名稱不同，parser 保留原文，
   T-007 對照時須用各自名稱。

## 7. 爬取禮節

- 僅 TWSE OpenAPI 允許自動化：`rate_limit_rps: 1`、`max_concurrency: 1`、
  `cache_ttl_seconds: 3600`（gateway.yaml）。
- 帶瀏覽器 User-Agent；避開 09:00–15:00 台北交易尖峰與財報截止日前一晚。
- 失敗以指數退避重試（Gateway 內建），4xx 不重試。
- 不繞過 WAF、不偽造 cookie、不使用第三方鏡像。

## 8. source 表註記

`gateway.yaml` 為版本化來源；Gateway 啟動時 `sync_source_table` 寫入 `source` 表。
`mops_financials`/`mops_monthly_revenue`/`mops_announcements` 標記
`access: manual_only`，`license_note` 說明 robots 限制；`manual_import` 預設 T3。
