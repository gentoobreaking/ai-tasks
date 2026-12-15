# SCOPE_v0.2_MULTI_ASSET.md — Cairn Research 多標的擴充規格(初版)

版本:v0.2-draft(**初版,資料來源多數尚待調查,實作中修正**)
前置閱讀:ARCHITECTURE.md、DATA_MODEL.md、RESEARCH_LOOP.md、IMPLEMENTATION_PLAN.md、PHASE0–3_TASKS.md
標記:`[暫定]` = 數值/設計需實測校準;`[待調查]` = 資料是否存在、是否可合法取得尚未確認;`[待決]` = 需使用者決定

---

## 1. 範圍變更

| 項目 | v0.1 | v0.2 |
|------|------|------|
| 標的 | 單一個股(2330) | 可自訂的自選清單:個股、ETF、指數(大盤)、期貨(夜盤)、必要的外部市場指標 |
| 輸出 | 個股研究備忘錄 | 個股備忘錄 + **每日盤前簡報 + 每日盤後簡報** |
| 研究角度 | 基本面為主 | 基本面 + 市場情境 + ETF 專屬(折溢價、資金流、持股異動) |
| 量化 | 無 | 確定性量化層(最後階段,見 §9) |

**不變的核心原則:** Evidence → Claim → Thesis、強制 `as_of`、append-only、數字只由程式填入並可追溯、資料不足標示 `INSUFFICIENT_DATA`、不下單、LLM 不決定數值與狀態。

**「給出建議」的定義:** 輸出為**有條件的研究結論**(偏多/中性/偏空/資料不足 + 依據 + 失效條件),不是交易指令。結論傾向(stance)由確定性規則計分決定,且**分階段開放**(§8.4):初期只輸出狀態摘要與訊號明細,不給單一方向;經前向校準並由使用者核可後才開啟方向性結論。LLM 只負責解讀與文字。

---

## 2. 初始自選清單

```yaml
# watchlist.yaml(可由 cairn watchlist 指令增修;此為初始內容)
version: 1
entries:
  - {symbol: "00406A", type: etf,   subtype: null, note: "主動式(發行:中國信託投信,依公開文章;以官方資料複核)"}
  - {symbol: "0050",   type: etf,   subtype: null}
  - {symbol: "0056",   type: etf,   subtype: null}
  - {symbol: "00878",  type: etf,   subtype: null}
  - {symbol: "00919",  type: etf,   subtype: null}
  - {symbol: "00947",  type: etf,   subtype: null, note: "台新IC設計動能(依搜尋結果標題;以官方資料複核)"}
  - {symbol: "2330",   type: stock, note: "使用者指定;使用者陳述 00406A 持股含 2330,以官方持股資料複核"}
  - {symbol: "2308",   type: stock}
  - {symbol: "2317",   type: stock}
context_instruments:      # 市場情境用,非研究標的
  - {symbol: "TAIEX",    type: index,   note: "加權指數"}
  - {symbol: "TX_NIGHT", type: futures, note: "台指期夜盤 [待調查]"}
  - {symbol: "US_INDEX", type: index,   note: "美股指數 [待調查:授權]"}
```

**規則:**
- ETF 的 `management_style`(主動/被動)、發行投信、追蹤指數、上市日,**一律以官方公開說明書或交易所/投信揭露複核後**寫入 `etf_profile`,並記錄 `verified_on` 與來源;未複核者標示 `UNVERIFIED`,相關規則視為 `NOT_EVALUABLE`。起草者未逐檔核對,以上備註僅為線索。
- 後續自訂:`cairn watchlist add <symbol> --type stock|etf|index|futures`、`remove`、`list`、`check`。
- **新增標的流程(`add` 必經):** 建立 `instrument` → 執行**資料可用性檢查**(`cairn watchlist check <symbol>`)→ 輸出缺口報告(哪些資料可由官方自動取得/只能由開放資料降級取得/無來源而成為缺口)→ 使用者確認後才啟用每日流程。不得因為資料缺失而靜默跳過。
- 清單變更寫 `audit_log`;停用標的不刪除歷史資料。

---

## 3. 資料模型調整

### 3.1 新增表(併入 Phase 0 的 T-001,見 PHASE0_TASKS.md)
```sql
CREATE TYPE instrument_type AS ENUM ('stock','etf','index','futures','fx');

CREATE TABLE instrument (
  symbol           text PRIMARY KEY,
  name             text,
  type             instrument_type NOT NULL,
  subtype          text,
  market           text NOT NULL,            -- 'TW' | 'US' ...
  currency         text NOT NULL,
  exchange         text,
  trading_sessions jsonb NOT NULL DEFAULT '[]',   -- 日盤/夜盤時段與時區
  active           boolean NOT NULL DEFAULT true,
  meta             jsonb NOT NULL DEFAULT '{}',
  created_at       timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE etf_profile (
  symbol           text PRIMARY KEY REFERENCES instrument,
  management_style text CHECK (management_style IN ('passive','active')),
  issuer           text,
  benchmark        text,
  listing_date     date,
  verified_on      date,
  source_note      text
);

CREATE TABLE trading_calendar (
  market           text NOT NULL,
  date             date NOT NULL,
  is_trading_day   boolean NOT NULL,
  session_notes    text,                     -- 補班日、颱風假、提早收盤等
  source           text NOT NULL,
  PRIMARY KEY (market, date)
);

CREATE TABLE watchlist_entry (
  symbol    text PRIMARY KEY REFERENCES instrument,
  priority  smallint NOT NULL DEFAULT 2,
  enabled   boolean NOT NULL DEFAULT false,  -- 通過可用性檢查並確認後才為 true
  note      text,
  added_at  timestamptz NOT NULL DEFAULT now()
);
```
- `evidence.symbol`、`claim.symbol`、`thesis.symbol`、`research_task.symbol`、`research_version.symbol` 皆改為 `REFERENCES instrument(symbol)`。
- `thesis.kind` 擴充:`premium_discount`、`fund_flow`、`holdings`、`exposure`、`market_regime`(ETF 與大盤假設用)。
- **交易日曆是必要基礎:** 「連續 N 日」、資料過期判定(DATA_STALE)、排程、盤前盤後 `as_of` 都以交易日曆為準。補班日、颱風假、提早收盤須有測試。

### 3.2 新增 metric 詞彙(受控,新增須走 schema 變更)
- 指數/市場:`index_close`、`index_volume_value`、`index_return_1d`、`night_session_close`、`night_session_vs_day_close`、`inst_net_buy_market`
- ETF:`etf_close`、`etf_nav`、`etf_premium_discount`、`etf_tracking_gap`、`etf_units_outstanding`、`etf_aum`、`etf_units_change`、`etf_holding_weight`、`etf_holding_change`、`etf_top10_weight`、`etf_derivative_notional`、`etf_derivative_exposure_ratio`
- 每個 metric 標明單位、基準日、是否為**估算**(`basis.estimated=true`);估算值不得當作官方數值引用,簡報需標示。

### 3.3 資料來源分級補充
(等級定義、TD 開放資料降級規則與來源模組架構,以 DATA_SOURCES_SPEC.md 為準。)
| 來源類型 | Tier | 備註 |
|----------|------|------|
| TWSE/TPEx 指數、ETF 行情與資訊(官方開放資料) | T0 | 以結構化 API/開放資料為準 |
| 期交所(TAIFEX)期貨行情與部位 | T0 | `[待調查]` 夜盤資料取得方式 |
| 投信官網揭露(淨值、持股、單位數) | T1 | 各投信格式不同,每家一個 provider;`[待調查]` |
| 美股指數/個股行情 | 待定 | `[待決]` 授權限制;不得以未授權抓取取代 |
| 新聞/RSS | T2 | 僅線索 |

**已知現況(2026-11 調查):** 以自動化方式讀取 TWSE 的 ETF 資訊網頁(`ETFortune`)時被站台以安全原因拒絕。**不得繞過**;該來源標為 UNAVAILABLE,改走官方開放資料/API 或降級開放資料(TD)模組,並在 `docs/data_sources/` 記錄結論。

---

## 4. 市場情境層(MarketContext)

**目標:** 每日由確定性程式產生「市場狀態」,作為個股與 ETF 研究的背景。

**輸入(皆為 Claim):** 加權指數日資料、大盤成交值、大盤三大法人買賣超、台指期夜盤(`[待調查]`)、美股主要指數隔夜變動(`[待調查]`)、匯率(`[待調查]`)。

**輸出:** `market_context(as_of, session[pre|post], facts jsonb, flags[], input_claim_ids)`,append-only。

**市場規則 M01–M08 [暫定,閾值待校準]:**
| ID | 定義 | 資料 |
|----|------|------|
| M01 | 夜盤收盤相對日盤收盤漲跌幅 `|Δ| ≥ θ` | 夜盤、日盤期貨 |
| M02 | 加權指數收盤相對 60 日均線偏離 > kσ | 指數 |
| M03 | 大盤成交值 > 20 日均值 × m | 指數量能 |
| M04 | 大盤三大法人合計連續 N 日同向 | 法人大盤 |
| M05 | 加權指數近 N 日已實現波動率超過歷史百分位 p | 指數 |
| M06 | 美股主要指數隔夜變動 `|Δ| ≥ θ` | 美股 `[待決]` |
| M07 | 匯率單日變動 `|Δ| ≥ θ` | 匯率 `[待調查]` |
| M08 | 夜盤與美股方向背離(兩者同時可評估才判定) | 夜盤、美股 |

資料缺漏 → `NOT_EVALUABLE`,簡報必須列出缺口,不得推測。

---

## 5. ETF 規則包 E01–E10 [暫定]

**統一定義(寫入 `docs/conventions.md`,所有規則共用):**
- `premium_t = 市價_t / NAV_t − 1`(使用**基金公告淨值**;若僅有預估淨值,標示 `estimated` 並分開處理)
- `tracking_gap_t = r_price,t − r_nav,t`(同一交易日報酬,日期以台北交易日對齊;含海外成分之 ETF,時區造成的時間差須在規則中註明並以測試驗證)
- 價格與 NAV 的**公告時間不同**:`published_at` 依各自實際公告時間,避免前視。

| ID | 規則 | 適用 | 資料依賴 |
|----|------|------|----------|
| E01 | `|premium| > θ` | 全部 ETF | 市價、NAV |
| E02 | 折價(premium<0)且連續 N 日擴大 | 全部 | 同上 |
| E03 | 市價反彈領先 NAV:近 k 日市價報酬 − NAV 報酬 > θ,且前期處於折價 | 全部 | 同上 |
| E04 | `etf_units_change` 日變動 > θ%(申購/贖回壓力) | 全部 | 受益權單位數 `[待調查]` |
| E05 | AUM 單週變動 > θ% | 全部 | 規模 `[待調查]` |
| E06 | 單日持股新增/剔除,或權重變動 > θ pp | **主動式(00406A)** | 每日持股明細 `[待調查:是否每日揭露]` |
| E07 | 前十大權重和變動 > θ pp | 主動式 | 持股 |
| E08 | 衍生品名目曝險/淨值 變動 > θ | 含期貨/選擇權之 ETF | 部位資料 `[待調查:是否公開]` |
| E09 | 追蹤誤差(20 日滾動)> θ | 被動式 | 報酬序列 |
| E10 | 配息/除息事件前後的折溢價與填息追蹤 | 配息型 | 配息資料 |

**NAV 損益歸因(股票/期貨/選擇權)的限制:** 需要部位層級資料。若投信未公開,**只能做估算**(以持股與價格變動推估),必須標 `estimated`、揭露方法與誤差來源,不得當作官方歸因呈現。是否做、做到什麼程度,依調查結果決定。

**「主力集中度、買賣家數」:** 官方是否提供結構化資料 `[待調查]`;若僅有第三方彙整,降為 T2/T3 線索,不列入數值 Claim。

**ETF 的 Thesis 範例(類型:`premium_discount` 等,具體條件由使用者核可):** 折價是否持續擴大、折價是否反映額外賣壓、市價反彈是否領先淨值。系統只做**數據檢驗**:例如「折價連續擴大 N 日且單位數同步下降」成立與否;「市場過度悲觀」屬解釋性假設,只標為待驗證,不下定論。

---

## 6. 個股研究(2330、2308、2317)

沿用 PHASE1–3 的個股流程。調整點:
- Thesis 以標的為單位,每檔各有 `theses/<symbol>.yaml`;**現有 `theses_2330_DRAFT.yaml` 的閾值只適用 2330 草稿,不得套用到其他標的**。
- 指標與規則 R01–R10 依標的資料可用性評估;閾值需**逐檔校準**(T-306),不共用。
- **2330 為工程參考標的:** Phase 0 的 golden dataset 與 `theses_2330_DRAFT.yaml` 沿用 2330;2308、2317 在 Phase 1 之後逐檔建立各自的 Thesis 與校準,不套用 2330 的閾值。
- 與 ETF 的連結:自選清單中 ETF 的成分股若包含自選個股(例如使用者指出 00406A 持有 2330),簡報中交叉標示,並可追蹤「ETF 持股異動 → 個股」的關聯;一律以官方持股資料為準,`[待調查]`。

---

## 7. 成本與規模

標的數量 N 直接放大 LLM 與資料成本。控管:
1. **規則先行、LLM 後行:** 所有標的每日先跑確定性規則;無 Signal、無新 VERIFIED Claim 的標的不呼叫 LLM(沿用 T-205 NOOP 原則)。
2. **預算分層:** 每日總預算 → 依 `priority` 分配至標的 → 任務預算。`daily_cap` 需隨自選清單大小調整,並設定「單一標的當日上限」。
3. **標的上限:** 初期啟用標的上限 [暫定:12 檔含 ETF],超過需明確提高上限並重新估算成本。
4. **簡報不重複研究:** 簡報只彙整已入庫的結論與 Signal,不另起搜尋(搜尋由 Planner 任務產生)。

---

## 8. 每日簡報

**簡報 v1 為「範本 + 確定性資料」版,不使用 LLM**(渲染器 T-106a、追溯檢查 T-107);LLM 解讀(S-011b)於 Phase 1/2 之後以可選方式加入,且仍須通過追溯檢查。

### 8.1 排程(以交易日曆為準)
| 簡報 | 觸發 | `as_of` | 說明 |
|------|------|---------|------|
| 盤後 | 各資料源**就緒檢查**通過(指數、個股、ETF 淨值、法人等公告時間不同,不固定單一時間) | 觸發當下 | 就緒條件寫入設定;逾時未就緒者在簡報中列為缺口並發出簡報,不無限等待 |
| 盤前 | 夜盤與美股資料就緒、且在開盤前 [暫定:台北時間 08:30 為最晚產出時點] | 觸發當下 | 缺夜盤或美股 → 簡報標示缺口 |

非交易日不產出簡報(由交易日曆判定)。

### 8.2 盤後簡報結構
1. 市場總覽:大盤、成交值、法人、MarketContext 旗標
2. 自選清單逐檔卡片:價量、法人(個股)、ETF 折溢價與規模、當日 Signal、Thesis 狀態變化
3. ETF 專區:折溢價與 Tracking Gap、單位數/規模變化、(主動式)持股異動
4. 風險與矛盾:OPEN 矛盾、異常、Gate 待核准事項
5. 資料缺口(**必列**)
6. 明日觀察清單:條件式(「若 X 發生則留意 Y」),附觸發條件的量化定義

### 8.3 盤前簡報結構
1. 昨日盤後結論回顧(引用已存簡報,不重算)
2. 隔夜與夜盤:夜盤、美股、匯率(各自標示資料時間與缺口)
3. 今日關注:公告/除息/法說會/重大訊息(R09)
4. 條件式研究結論(§8.4)
5. 資料缺口

### 8.4 結論傾向(stance):分階段開放
**原則:未校準的計分不輸出單一方向。**
- **階段 1(預設):** 簡報只輸出「狀態摘要與訊號明細」:每個標的與大盤列出各計分項(相關 Thesis 狀態與信心、有效 Signal、MarketContext 旗標)的加減分與引用 Claim,以及資料不足項;**不輸出偏多/偏空**,並標示「未校準」。
- **階段 2(經前向校準並由使用者核可後才開啟):** 開啟 `偏多 / 中性 / 偏空 / 資料不足`。開啟條件(全部成立,門檻 [暫定]):
  1. stance 已持續事前登記(寫入 `prediction`,`target_metric='stance:<symbol>'`,含登記當時的資料快照、評估期間與評估指標);
  2. 累積至少 N 個交易日的紀錄 [暫定:60] 與足夠樣本;
  3. 校準報告(命中率、相對基準、各分數區間的實際分布)經使用者核可;
  4. 簡報須附該階段的前向命中率與樣本數。
- **計分:** `stance.yaml`(版本化)明列各項權重與門檻;資料不足項超過門檻 → `資料不足`;每個結論附**失效條件**(量化,可由程式檢查)。權重與門檻為 [暫定],不宣稱預測效力。
- LLM 只能撰寫解讀文字;數字以佔位符渲染並經 T-107 追溯檢查。

### 8.5 輸出與儲存
- `briefing(briefing_id, kind[pre|post], as_of, trading_date, content_uri, stance_snapshot jsonb, input_claim_ids, gaps jsonb, prev_hash, row_hash)`,append-only、hash chain;**與 `research_version` 分開**(簡報是時點產物,研究版本是假設演進)。
- 產出 Markdown;並以 Telegram 推播摘要(一般通知,不需核准;與 Gate 共用 `Notifier` 但分開頻道/標籤)。
- CLI:`cairn run briefing --kind pre|post [--date YYYY-MM-DD]`、`cairn briefing show --date …`。

---

## 9. 量化層邊界(最後階段)

**確定性工具(不用 LLM):** 報酬、已實現波動、相關係數、beta、最大回撤、滾動統計、簡易因子暴露、事件研究、規則回測引擎。

**必守規則:**
1. **假設事前登記:** 回測前先寫入 `quant_hypothesis`(假設、參數、評估指標、樣本切分),參數雜湊鎖定;看到結果後改參數視為新假設並**累計嘗試次數**。
2. **揭露嘗試次數:** 報告必須列出相關假設的總嘗試數,提示多重檢定風險。
3. **成本模型:** 手續費、證交稅、滑價 `[暫定]`,以設定檔版本化;無成本的績效不得呈現。
4. **樣本外:** walk-forward 或明確的樣本內/外切分;只報告樣本外結果為主要結論。
5. **還原權值與倖存者偏誤:** 價格序列使用還原價;標的池不得事後挑選;資料不足 → `INSUFFICIENT_DATA`。
6. **LLM 邊界:** LLM 可提出假設與解讀結果,不得修改已登記參數、不得自行打出績效數字(同樣用佔位符)。
7. **不以回測績效證明預測力;** 預測力僅看前向追蹤。

---

## 10. 優先順序建議與分期

**建議順序(由穩到不確定):**

| 順位 | 內容 | 理由 |
|------|------|------|
| 1 | 大盤 + 自選個股/ETF 的官方價量與法人 → **盤後簡報 v1(範本版,不依賴 LLM)** | 資料來源最官方、最穩;最快得到可用成果並驗證整條管線 |
| 2 | 被動式 ETF(0050、0056、00878、00919、00947)的 NAV、折溢價、規模/單位數 → E01–E05、E09、E10 | 資料多為標準化揭露;折溢價是你關心的核心指標之一 |
| 3 | 台指期夜盤 → **盤前簡報成型** | 夜盤是盤前最關鍵的訊號;期交所屬官方來源,取得方式需先調查 |
| 4 | 主動式 ETF(00406A)的持股與衍生品曝險 → E06–E08 | 價值高,但資料是否每日、是否含衍生品部位**最不確定**,依調查結果決定做到哪裡 |
| 5 | 美股 | 僅限免費來源,可靠性、延遲與額度需實測,放後面;無可靠免費來源時盤前簡報照常產出並標示缺口 |
| 6 | 量化層 | 依賴前面累積的乾淨資料與前向紀錄;過早做容易過擬合 |

**與既有 Phase 的關係:** Phase 0 照常進行(加入 `instrument`/`trading_calendar`/`watchlist`,見 T-001 修改);Phase 1–3 的個股流程不變,僅標的泛化。新增工作以 **S 系列任務**列於下,穿插於 Phase 1 之後。

---

## 11. 新增任務(S 系列,草案)

| ID | 任務 | 依賴 |
|----|------|------|
| S-001 | `cairn watchlist` 指令與可用性檢查骨架(資料表已併入 T-001) | T-001 |
| S-002 | **資料來源調查(調查先行;無法連線或條款不明的來源標 UNAVAILABLE 並降級,不停工):** TWSE/TPEx(指數、ETF 淨值/折溢價/單位數)、TAIFEX(夜盤、部位)、投信揭露(7 檔 ETF 涉及的各家)、美股、主力集中度/買賣家數;產出 `docs/data_sources/*.md` 與**資料可用性矩陣**(每個指標:來源、頻率、延遲、歷史範圍、授權、取得方式) | T-004 |
| S-003 | 交易日曆 provider 與測試(補班、颱風假、提早收盤) | S-001 |
| S-004 | 指數/大盤 provider + parser;法人大盤 | S-002、S-003 |
| S-005 | ETF provider + parser:市價、NAV、單位數、規模(被動式優先) | S-002 |
| S-006 | 期貨夜盤 provider + parser | S-002 |
| S-007 | ETF 持股/衍生品部位 provider(依調查結果決定範圍) | S-002 |
| S-008 | 美股 provider(依授權決定;未決前以介面 + 假資料開發) | S-002 |
| S-009 | MarketContext 計算 + M01–M08 | S-004、S-006 |
| S-010 | ETF 規則包 E01–E10 + 校準資料集 | S-005 |
| S-011a | 簡報渲染與排程:範本版、就緒檢查、`briefing` 表、`stance` 階段 1 明細(**不用 LLM**) | S-003、S-004、S-005、T-106a、T-107 |
| S-011b | 簡報 LLM 解讀(可選;仍須通過追溯檢查) | S-011a、T-106b |
| S-012 | Telegram 簡報推播(一般通知;以 Python Notifier 實作,Phase 3 的 TS 版接手) | S-011a |
| S-013 | 量化層(§9) | 前述全部 |

---

## 12. 對既有規格的影響清單
1. **PHASE0 T-001:** 加入 §3.1 的表與 FK。(已同步修改)
2. **T-005/T-006 的資料調查** 範圍擴大到指數、ETF、期貨,合併進 S-002。
3. **RESEARCH_LOOP 預算:** `daily_cap` 需隨標的數調整(§7)。
4. **Planner/Gap Analysis:** 以標的為單位運作,Staleness 以交易日曆計算。
5. **Thesis `kind` 擴充**(§3.1)。
6. **Golden dataset:** Phase 0 以 2330 為主;之後補 2308、2317 與至少一檔 ETF 的 NAV/折溢價(使用者從官方公告抄錄)。

---

## 13. 驗收(新增部分)
- [ ] 交易日曆:補班日、颱風假、提早收盤測試通過;非交易日不產出簡報
- [ ] 新增標的必經可用性檢查,缺口報告明確;未通過者不得 `enabled`
- [ ] 盤後簡報:數字追溯 100%(T-107 違規 0);資料缺漏一律列為缺口,**無補值**
- [ ] ETF 折溢價與 Tracking Gap:對使用者提供的官方公告值 golden 比對,誤差 0(容差內);日期對齊與時區案例有測試
- [ ] 估算類指標一律標 `estimated`,簡報可見
- [ ] 簡報 v1(範本版):無 LLM 呼叫、數字追溯 100%;stance 未校準階段不輸出單一方向,只列各項計分明細;校準後方向性結論附前向命中率與失效條件;資料不足時輸出 `資料不足`
- [ ] 簡報逾時未就緒時仍能產出並標示缺口,不無限等待
- [ ] 成本:自選清單全數啟用時,單日成本在預算內;無新證據時不呼叫 LLM

---

## 14. 待決/待調查清單
1. **[已決定]** 工程參考標的維持 2330(已加入自選清單;使用者指出 00406A 持股含 2330)。2308、2317 的 golden 值與 Thesis 於後續階段另行建立。
2. **[待調查]** 各 ETF 的主動/被動屬性、發行投信、追蹤指數(以官方資料複核)。
3. **[待調查]** 每日持股明細是否每日公開(主動式 ETF)、衍生品部位是否公開、受益權單位數與規模的公布頻率與時點。
4. **[待調查]** 期交所夜盤資料的取得方式與歷史範圍。
5. **[已決定,待調查]** 美股資料僅限免費來源;若無可靠免費自動化來源,盤前簡報的美股區塊僅能標示資料缺口。
6. **[待調查]** 主力集中度、買賣家數是否有官方結構化來源。
7. **[待決]** 各簡報的最晚產出時點、資料就緒條件。
8. **[暫定]** 所有閾值(M、E 規則與 stance 權重)需以歷史資料校準後由使用者核可。
9. **[待決]** 啟用標的數量上限與每日費用上限。
