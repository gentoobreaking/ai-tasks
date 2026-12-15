# docs/data_sources/etf.md — ETF 淨值、折溢價、單位數來源調查

調查日期：2026-11-27（Step 5）。所有端點皆實際請求後才寫入程式；樣本存於
`engine/gateway/providers/etf/FIXTURES/`（待建立）。

## 1. 結論（先講重點）

| 資料 | 自動化來源 | Tier | 狀態 |
|------|-----------|------|------|
| ETF 市價（收盤） | TWSE OpenAPI `STOCK_DAY_ALL` / rwd `STOCK_DAY` | T0 | 可自動化 |
| ETF 淨值 (NAV) | 投信官網揭露 / TWSE | T1 | 已實作 provider (`etf_nav_ctbc`)，標記 manual_only，待授權核驗後自動化 |
| ETF 折溢價 | 衍生自 市價 ÷ NAV − 1 | T1 | 已實作 provider，需 NAV 與市價日期對齊 |
| ETF 受益權單位數 | 投信官網揭露 / TWSE | T1 | [待調查] 公布頻率與時點未確認 |
| ETF 規模 (AUM) | 單位數 × 淨值 | T1 | 衍生指標 |
| ETF 單位數變動 | 受益權單位數日差 | T1 | [待調查] 是否每日揭露 |

## 2. TWSE ETF 市價

上市 ETF 與個股共用 TWSE `STOCK_DAY`（個股歷史）與 `STOCK_DAY_ALL`（全市場當日快照）。詳見 `docs/data_sources/twse_tpex.md`。

- 上市 ETF 代號範例：0050、0056、00878、00919、00947
- 上櫃 ETF：TPEx rwd 歷史端點 2026-11-22 實測全面 404，僅 OpenAPI 當日快照可用
- 單位：價格到元（上市）或到分（上櫃，與上市不同）

## 3. ETF 淨值 (NAV) 與 折溢價

**NAV 來源：** 投信官網每日揭露「基金淨值」。各投信格式不同，每家需獨立 provider。

**折溢價計算：** `premium_t = 市價_t / NAV_t − 1`（SCOPE_v0.2 §5 統一定義）。

- 市價與 NAV 公告時間不同：`published_at` 依各自實際公告時間，避免前視
- 僅有預估淨值時：標示 `estimated` 並分開處理，不得當作公告淨值
- 目前 **無官方統一結構化 NAV API**，各投信官網爬取受 robots/條款限制
- TWSE ETFFortune 網頁自動化讀取 2026-11 期間被站台以安全原因拒絕（SCOPE §3.3）→ 標示 **UNAVAILABLE**，不得繞過

**已知缺口：**
1. 各投信 NAV 揭露格式不統一，需逐家建 provider（SCOPE §5）
2. 受益權單位數是否每日公開 `[待調查]`
3. 主動式 ETF (00406A) 持股明細 [已實作 provider `etf_holdings_ctbc`]，標記 manual_only，待授權核驗後自動化

## 4. source 表註記與授權與限速

- `etf_nav_twse` / `etf_nav_<投信>`：tier T1，**授權**待投信官網條款確認後填寫；`license_note` 待使用者確認，**限速**依各投信官網 robots.txt（預設 1 rps）
- `etf_fortune_twse`：tier UNAVAILABLE（站台安全拒絕），不進入主鏈，**授權** N/A，**限速** N/A

## 6. 主動式 ETF 專屬來源：00406A 中國信託台灣收益成長主動式 ETF

### 6.1 標的基本資訊
| 項目 | 內容 |
|------|------|
| 代號 | 00406A |
| 名稱 | 主動中信台灣收益 |
| 發行投信 | 中國信託投信 |
| 掛牌日期 | 2026-06 |
| 策略類型 | 主動選股 + 臺股期貨部位 + 掩護性買權（Covered Call） |
| 市場 | TWSE 上市 |

### 6.2 資料來源清單（投信與交易所官方一手資料，優先級最高）

| 採集項目 | 具體欄位 | 來源類型 | 採集頻率 | 可自動化 | 備註 |
|----------|---------|---------|---------|---------|------|
| 每日持股明細 | 股票代號、名稱、權重、股數 | 中國信託投信官網 | 每日 | 已實作 provider `etf_holdings_ctbc`，標記 manual_only | 對應 E06 |
| 期貨部位 | 臺股期貨多單口數、名目曝險 | 中國信託投信官網 | 每日 | 已實作 provider `etf_holdings_ctbc`，標記 manual_only | 策略槓桿觀察 |
| 選擇權部位 | 賣出買權部位、負向權重 | 中國信託投信官網 | 每日 | 已實作 provider `etf_holdings_ctbc`，標記 manual_only | 權利金收取觀察 |
| 配息分配 | 每單位配息金額、來源比重（股利/資本利得/權利金/平準金） | 投信配息公告 | 每次配息 | [待調查] | 避免誤判「配息高」 |
| 淨值 (NAV) | 基金每日淨值 | 中國信託投信 / TWSE | 每日 | 已實作 provider `etf_nav_ctbc`，標記 manual_only | 計算折溢價前提 |
| 受益權單位數 | 總單位數、變動 | 中國信託投信 / TWSE | 定期 | [待調查] | 計算 AUM |
| 費用結構 | 經理費、保管費、交易/結算成本、風險揭露 | 公開說明書 | 基金存續期間 | 否 | 靜態文件，不頻繁變動 |

### 6.3 採集欄位設計（Claim metric 規劃）

| metric | 說明 | 單位 | 來源 |
|--------|------|------|------|
| etf_nav | ETF 每日淨值 | TWD | 投信官網 / TWSE |
| etf_premium_discount | 折溢價 = 市價 ÷ NAV − 1 | % | 衍生計算 |
| etf_holdings_detail | 每日持股明細（前十大權重） | JSON | 投信官網 |
| etf_futures_exposure | 期貨多單口數與名目曝險 | 口數/名目金額 | 投信官網 |
| etf_option_short | 賣出買權部位與負向權重 | 口數/名目金額 | 投信官網 |
| etf_distribution | 配息組成明細（各來源比重） | JSON | 配息公告 |
| etf_expense_ratio | 經理費與總費用率 | % | 公開說明書 |

### 6.4 冷啟動處理原則
00406A 於 2026 年 6 月掛牌，歷史數據較短。系統應：
- 在資料欄位標註 `sample_maturity: short_history`（歷史樣本短）
- 降低單一區間回測的權重
- 提高「反對證據」與「假設失效條件」的檢核門檻

### 6.5 已知限制
- 中國信託投信官網（ctbcbank.com）具反爬機制（202 擋截），直接抓取可能受阻
- 各投信 NAV 與持股揭露格式不同，若無官方結構化 API，需改走手動匯入（manual_only）
- TWSE ETFFortune 網頁 2026-11 期間被站台以安全原因拒絕 → UNAVAILABLE，不得繞過

## 5. 已知不穩定處 / 缺口

| 項目 | 說明 |
|------|------|
| NAV 各投信格式不同 | 每家一個 provider，格式變更偵測需與 T-006 MOPS 共享經驗 |
| 受益權單位數更新時點 | `[待調查]`；公布後 T+1 仍可能有延遲 |
| 折溢價日期對齊 | 市價與 NAV 公開時間不同，以各自 `published_at` 避免前視 |
| 海外成分 ETF 時區差 | 含海外成分之 ETF，時區造成的時間差須在規則中註明並以測試驗證 |
