# docs/data_sources/availability_matrix.md — 資料可用性矩陣

調查日期：2026-11-27（Step 5）。本文件彙整 `docs/data_sources/*.md` 各來源調查結果，產出每個指標的來源、頻率、延遲、歷史範圍、授權、取得方式與 Tier 分級。

依據 SCOPE_v0.2_MULTI_ASSET.md §3.3、§11(S-002)、DATA_SOURCES_SPEC §5。

## 1. 資料可用性矩陣

| 指標 (metric) | 來源 | Tier | 頻率 | 延遲 | 歷史範圍 | 授權 | 取得方式 | 狀態 |
|---------------|------|------|------|------|----------|------|----------|------|
| 加權指數收盤 (`index_close`) | TWSE OpenAPI | T0 | 日 | 收盤後 | 上市初期 | 官方開放資料 | `STOCK_DAY` / `STOCK_DAY_ALL` | 可自動化 |
| 大盤成交值 (`index_volume_value`) | TWSE OpenAPI | T0 | 日 | 收盤後 | 上市初期 | 官方開放資料 | `STOCK_DAY_ALL` | 可自動化 |
| 加權指數報酬 (`index_return_1d`) | 衍生自 `index_close` | T0 | 日 | 收盤後 | 上市初期 | 官方開放資料 | 衍生計算 | 可自動化 |
| 大盤三大法人合計 (`inst_net_buy_market`) | TWSE OpenAPI `t187ap03_L_ci` | T0 | 日 | 隔日 | 當期 | 官方開放資料 | OpenAPI | 可自動化 |
| ETF 市價 (`etf_close`) | TWSE OpenAPI | T0 | 日 | 收盤後 | 上市初期 | 官方開放資料 | `STOCK_DAY` | 可自動化 |
| ETF 淨值 (`etf_nav`) | 投信官網 / TWSE | T1 | 日 | 依投信公布 | [待調查] | 投信揭露 | 各投信 provider (`etf_nav_ctbc`，manual_only) | 已實作 provider，待授權自動化 |
| ETF 折溢價 (`etf_premium_discount`) | 衍生自 `etf_close` / `etf_nav` | T1 | 日 | 依 NAV | [待調查] | 投信揭露 | 衍生計算 | 已實作 provider，需 NAV 與市價日期對齊 |
| ETF 追蹤誤差 (`etf_tracking_gap`) | 衍生自報酬序列 | T1 | 日 | 依 NAV | [待調查] | 投信揭露 | 衍生計算 | [待調查] |
| ETF 受益權單位數 (`etf_units_outstanding`) | 投信官網 / TWSE | T1 | [待調查] | [待調查] | [待調查] | 投信揭露 | 各投信 provider | [待調查] |
| ETF 規模 (`etf_aum`) | 單位數 × 淨值 | T1 | [待調查] | [待調查] | [待調查] | 投信揭露 | 衍生計算 | [待調查] |
| ETF 單位數變動 (`etf_units_change`) | 受益權單位數日差 | T1 | [待調查] | [待調查] | [待調查] | 投信揭露 | 衍生計算 | [待調查] |
| 台指期夜盤收盤 (`night_session_close`) | 期交所 | T0 | 日 | [待調查] | [待調查] | 期交所 | [待調查] | [待調查] |
| 夜盤 vs 日盤 (`night_session_vs_day_close`) | 衍生自夜盤/日盤 | T0 | 日 | [待調查] | [待調查] | 期交所 | 衍生計算 | [待調查] |
| 美股指數隔夜變動 (M06) | 無已知免費來源 | TD/T3 | [待決] | [待決] | [待決] | [待決] | [待決] | UNAVAILABLE (預設) |
| 匯率單日變動 (M07) | 無已知來源 | TD/T3 | [待調查] | [待調查] | [待調查] | [待調查] | [待調查] | [待調查] |
| 主力集中度/買賣家數 | 無官方結構化來源 | T2/T3 | [待調查] | [待調查] | [待調查] | [待調查] | [待調查] | 降為線索 |
| ETF 每日持股明細 (E06) | 投信官網 | T1 | [待調查:是否每日] | [待調查] | [待調查] | 投信揭露 | 各投信 provider | [待調查] |
| ETF 前十大權重 (E07) | 投信官網 | T1 | [待調查] | [待調查] | [待調查] | 投信揭露 | 各投信 provider | [待調查] |
| ETF 衍生品曝險 (E08) | 投信官網 | T1 | [待調查:是否公開] | [待調查] | [待調查] | 投信揭露 | 各投信 provider | [待調查] |
| 00406A 每日持股明細 (E06) | 中國信託投信官網 | T1 | 每日 | [待調查] | [待調查] | 投信揭露 | 各投信 provider (`etf_holdings_ctbc`，manual_only) | 已實作 provider，待授權自動化 |
| 00406A 期貨部位曝險 | 中國信託投信官網 | T1 | 每日 | [待調查] | [待調查] | 投信揭露 | 各投信 provider (`etf_holdings_ctbc`，manual_only) | 已實作 provider，待授權自動化 |
| 00406A 賣出買權部位 | 中國信託投信官網 | T1 | 每日 | [待調查] | [待調查] | 投信揭露 | 各投信 provider (`etf_holdings_ctbc`，manual_only) | 已實作 provider，待授權自動化 |
| 00406A 配息組成明細 | 投信配息公告 | T1 | 每次配息 | 配息後 | [待調查] | 投信揭露 | 手動匯入 | [待調查] |
| 00406A 淨值 (NAV) | 中國信託投信 / TWSE | T1 | 每日 | [待調查] | [待調查] | 投信揭露 | 各投信 provider (`etf_nav_ctbc`，manual_only) | 已實作 provider，待授權自動化 |
| 00406A 受益權單位數 | 中國信託投信 / TWSE | T1 | 定期 | [待調查] | [待調查] | 投信揭露 | 各投信 provider | [待調查] |
| 00406A 費用結構 | 公開說明書 | T3 | 基金存續期間 | 不頻繁 | [待調查] | 投信揭露 | 靜態文件 | 否 |

## 2. Tier 分級說明

依 DATA_SOURCES_SPEC §2 偏好順序：`T0 > T1 > TD > T2 > T3`。

- **T0**：官方結構化資料（TWSE/TPEx 開放資料、期交所）
- **T1**：官方文件（投信官網揭露：NAV、單位數、持股）
- **TD**：開放資料（免費的第三方/社群/政府開放資料平台）
- **T2**：可靠媒體（僅線索與定性，不得作為財務數值唯一來源）
- **T3**：其他（不明來源，僅線索）

## 3. 無法連線 / 條款不明 → UNAVAILABLE

依 SCOPE_v0.2 §3.3、DATA_SOURCES_SPEC §3.9、§4：
- TWSE ETFFortune 網頁：2026-11 期間被站台以安全原因拒絕 → **UNAVAILABLE**，不得繞過
- 美股指數：無已知官方免費自動化來源，授權 `[待決]` → **UNAVAILABLE** (預設)
- 匯率：無已知來源 → **UNAVAILABLE** (預設)

降級來源記錄於 `docs/data_sources/`，流程不停工；缺口在簡報中列為資料缺口（SCOPE §8.2/§8.3）。

## 4. 對應 fixture 目錄

每個新來源的 fixture（實測回應樣本）存於 `engine/gateway/providers/<name>/FIXTURES/`：

| 來源 | fixture 目錄 | 狀態 |
|------|-------------|------|
| twse_openapi | `engine/gateway/providers/twse/FIXTURES/` | 已存在 (T-005) |
| tpex_openapi | `engine/gateway/providers/tpex/FIXTURES/` | 已存在 (T-005) |
| mops_financials | `engine/gateway/providers/mops/FIXTURES/` | 已存在 (T-006) |
| etf_nav (各投信) | `engine/gateway/providers/etf/FIXTURES/` | 待建立 |
| taifex_night | `engine/gateway/providers/taifex/FIXTURES/` | 待建立 |
| us_stock_free | `engine/gateway/providers/us_stock/FIXTURES/` | 待建立 |

## 5. source 表註記更新

`gateway.yaml` 為版本化來源；Gateway 啟動時 `sync_source_table` 寫入 `source` 表。

| source_id | tier | is_official | license_note | rate_limit_note | history_range |
|-----------|------|-------------|--------------|-----------------|---------------|
| twse_openapi | T0 | true | TODO: verify | TODO: verify | 上市初期 |
| tpex_openapi | T0 | true | TODO: verify | TODO: verify | 上櫃初期 |
| mops_financials | T0 | true | TODO: verify | robots 限制 | 當期 |
| mops_monthly_revenue | T0 | true | TODO: verify | robots 限制 | 當月 |
| mops_announcements | T1 | true | TODO: verify | robots 限制 | 當日 |
| etf_nav_<投信> | T1 | false | 待確認 | 待確認 | [待調查] |
| taifex_night | T0 | true | 待確認 | 待確認 | [待調查] |
| us_stock_free | TD | false | 待決 | 待確認 | [待調查] |
