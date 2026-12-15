# docs/data_sources/twse_tpex.md — TWSE / TPEx 來源調查實測記錄

調查日期：2026-11-22（Step 5）。所有端點皆實際請求後才寫入程式；回應樣本存於
`engine/gateway/providers/twse/FIXTURES/`、`engine/gateway/providers/tpex/FIXTURES/`。

## TWSE

### 1. 個股日價量歷史（主要來源）

- 端點：`https://www.twse.com.tw/rwd/zh/afterTrading/STOCK_DAY`
- 參數：`date=YYYYMMDD`（任一月）、`stockNo=<代號>`、`response=json`
- 回應：JSON `{stat, date, title, fields, data, notes, total}`
  - `fields`：`['日期','成交股數','成交金額','開盤價','最高價','最低價','收盤價','漲跌價差','成交筆數','註記']`
  - `data`：每列 10 個字串；日期為民國年 `115/11/02`；數字含千分位
  - `stat`：`OK` 或 `很抱歉，沒有符合條件的資料!`
- 單位：成交股數（股）、成交金額（元）、價格（元，上市報價到元）
- 更新頻率：日頻；歷史範圍可回溯至上市初期（按月請求）
- 限制/禮節：robots.txt（2026-11-22 檢查）為 `Allow: /`（僅 Disallow /epaper/、/FTSE/）；
  需帶瀏覽器 User-Agent，否則回應 anti-bot HTML 頁面；已實作 UA 與 JSON 解析失敗偵測
- 授權：TWSE 官方網站資料；`license_note` 先記 `TODO: verify`（由使用者確認後更新）

### 2. 全市場當日快照（輔助來源）

- 端點：`https://openapi.twse.com.tw/v1/exchangeReport/STOCK_DAY_ALL`
- 回應：JSON 陣列，每檔一筆：`Date`（民國 `1151120`）、`Code`、`Name`、`TradeVolume`（股）、
  `TradeValue`（元）、`OpeningPrice`、`HighestPrice`、`LowestPrice`、`ClosingPrice`、`Change`、`Transaction`
- 限制：**僅當日**，無歷史區間；單一回應約 5 MB（1,000+ 檔）
- 其他 OpenAPI：`BWIBBU_ALL`（本益比/股價淨值比/殖利率，`Date/Code/Name/PEratio/DividendYield/PBratio`）——
  T-008 估值倍數的資料來源候選（Phase 0 先不用）
- 注意：OpenAPI 無 User-Agent 時 `STOCK_DAY`（個股）端點回 302/HTML，故個股歷史一律走 rwd 端點

## TPEx

### 上櫃每日收盤

- 端點：`https://www.tpex.org.tw/openapi/v1/tpex_mainboard_daily_close_quotes`
- 回應：JSON 陣列（實測 13,807 檔），每筆：`Date`（民國 `1151120`）、`SecuritiesCompanyCode`、
  `CompanyName`、`Close`、`Open`、`High`、`Low`、`Average`、`TradingShares`（股）、
  `TransactionAmount`（元）、`TransactionNumber`、`LatestBidPrice`、`LatesAskPrice` 等
- 單位：價格到分（兩位小數，如 `8.19`）；與上市「到元」不同
- 限制：**僅當日**；TPEx 網站 rwd 歷史端點（/rwd/zh/afterTrading/*）2026-11-22 實測全面 404

## 已知缺口（docs/known_gaps.md 同步）

1. **上櫃個股歷史區間**：OpenAPI 僅當日；rwd 端點 404 → 上櫃歷史回補走 T-006 手動匯入。
2. **上市個股當日快照累積**：STOCK_DAY_ALL 每日抓取可累積歷史，但回填過去區間仍需手動匯入。
3. **除權息資料**：兩個來源皆未提供 → `close_adj` 留待 T-008 以除權息資料計算，資料不足記缺口。
4. **暫停交易/無成交**：`收盤價`/`成交股數` 為 `--` 或空值 → 該日不產出 Claim（決策見 engine/parsers/market.py）。
5. **published_at 估計**：日成交資料無來源公開時間欄位 → 保守取「隔日 00:00 台北時間」並標記
   `published_at_estimated`（Gateway 寫入 audit_log）。

## 對 source 表的註記更新

以 `gateway.yaml`（版本化）經 `sync_source_table` 於 Gateway 啟動時寫入 `source` 表；
不改動已套用的 migration（checksum 鎖定）。`license_note` 待使用者確認授權細節後更新。