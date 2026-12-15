# DATA_SOURCES_SPEC.md — Cairn Research 資料來源規格(v0.1)

版本:v0.1(初版,實作中修正)
本文件**取代**先前散見於各文件的資料來源核心規則;與其他文件衝突時,以本文件為準。

---

## 1. 核心規則(新版)

1. **優先使用官方資料;官方資料無法自動化取得時,降級到開放資料。**
2. **以完整完成專案目的為先。** 缺資料不阻擋流程:依來源鏈降級 → 仍缺則標示資料缺口(`INSUFFICIENT_DATA`)並繼續。資料來源品質可在日後逐步改善、替換,不需要改核心。
3. **全部資料自動化取得。** 標準流程(`cairn run daily|briefing|research`)不得出現人工步驟。
4. **只使用免費來源(已決定)。** 官方來源與開放資料來源都必須無需付費訂閱即可使用;免費註冊取得的 API key 與免費額度可接受,但須在 manifest 記錄額度並由 Gateway 強制遵守。若某資料沒有可靠的免費來源,就成為資料缺口,不以付費來源補。
5. **模組化。** 每個來源是一個可插拔模組;新增來源 = 新增模組 + manifest + 測試 + 設定,**核心程式碼零修改**。
6. **降級不降誠實度(底線,不因追求完成而放寬):**
   - 每筆資料保存原始快照、雜湊、保守的 `published_at`,可追溯;
   - 每個數字標示其來源等級,降級來源的數字在輸出中可見地標記;
   - 同一資料有多個來源時自動交叉驗證,差異留下紀錄;
   - **自動化不等於繞過限制**:站台以安全機制、robots、條款拒絕自動化存取時,該來源標為不可用並走下一個來源;不偽裝身分、不繞過驗證、不使用未授權鏡像;
   - 不編造端點與欄位:必須實測回應並存成 fixture 後才寫 parser。

---

## 2. 來源等級(Tier)

新增 **TD(開放資料)**。偏好順序:`T0 > T1 > TD > T2 > T3`。

| Tier | 定義 | 數值 Claim | 備註 |
|------|------|-----------|------|
| T0 | 官方結構化資料(交易所、期交所、MOPS 等官方直接提供) | 首選權威 | |
| T1 | 官方文件(法說會、年報、重大訊息原文、投信官方揭露) | 可 | |
| **TD** | **開放資料:免費、可程式存取、授權允許使用、可追溯到原始發布者,但非官方直接提供的第三方/社群/政府開放資料平台或 API(不含需付費訂閱者)** | **可,但須標示並受 §2.2 約束** | 官方無法自動取得時的降級來源 |
| T2 | 可靠媒體、研究機構 | 不可作為唯一來源 | 線索與定性 |
| T3 | 其他(論壇、社群、不明網域、未達條件的手動匯入) | 不可 | 僅線索 |

### 2.1 數值 Claim 的來源規則(取代原「只能 T0/T1」)
數值 Claim 的來源須為 **T0、T1 或 TD**。TD 來源的 Claim 帶 `basis.data_grade = "open_data"`。

### 2.2 TD 的約束
1. **標示:** 備忘錄與簡報中引用 TD 數值時,渲染器附上固定標記(例如〔開放資料〕),並在證據清單列出來源等級。
2. **高等級優先:** 同一 `(symbol, metric, period, basis)` 存在更高等級 Claim 時,讀取預設取較高等級(`resolve_preferred`);兩者差異超過容差 → 自動建立 `contradiction`(cause 預設傾向 `source_error`,較低等級視為可疑)。
3. **信心規則 [暫定]:**
   - HIGH:至少 1 個 T0/T1 支持 Claim(不變)
   - MEDIUM:至少 1 個 T0/T1;**或**至少 2 個獨立 TD 叢集的支持 Claim 且彼此交叉驗證一致
   - LOW:其餘(含僅有單一 TD 來源)
4. **品質監控:** 與 T0/T1 有重疊的資料,每日統計差異率;超過門檻 [暫定] → 該 TD 模組標為 `DEGRADED` 並告警,連續超標則自動停用為降級來源(仍可由使用者重新啟用)。**沒有重疊時不能只靠此項,須依 §2.3 的獨立驗證。**
5. **可替換:** TD 只是降級來源;日後取得官方自動化來源時,以模組替換或調整來源鏈即可,歷史 Claim 保留並保持原等級。

### 2.3 不依賴官方重疊的驗證(降級來源的核心保護)
TD 常在官方資料無法自動取得時才使用,此時沒有官方資料可比對。因此 TD 資料必須通過下列獨立驗證:
1. **雙來源互驗:** 同一資料集有兩個獨立 TD 來源(`meta.origin` 不同)時互相比對,差異超過容差 → 建立 `contradiction`,兩者皆不得提升信心。
2. **合理性檢查(Validator `V09_PLAUSIBILITY`,確定性):**

   | 類別 | 檢查 |
   |------|------|
   | 財報 | 資產 = 負債 + 權益;毛利 = 營收 − 營業成本;營業利益 = 毛利 − 營業費用(含其他營業項目時依科目勾稽);期初現金 + 淨變動 = 期末現金;單季還原後四季加總 = 全年累計 |
   | 價格 | 最低 ≤ 開盤、收盤 ≤ 最高;單日漲跌幅不超過該市場的漲跌幅限制(新上市首日等例外須明列);成交量與成交值非負;成交值與量 × 價在合理區間 |
   | ETF | 淨值 > 0;單位數 × 淨值 ≈ 規模(容差);折溢價絕對值超過極端門檻 [暫定] → 標為可疑 |
   | 序列 | 月營收年增率可由前期 Claim 重算;價量序列無缺漏交易日(對照交易日曆) |

   違反時:來源為 TD → Claim `REJECTED`(附失敗碼);來源為 T0/T1 → 保持狀態,建立 contradiction 並告警。檢查以 metric 為單位註冊,新增 metric 須同時註冊其合理性檢查,或明列「無可用檢查」。
3. **Golden 抽檢:** `cairn sources audit <id>` 以 golden dataset 比對該模組輸出,結果計入模組健康狀態。
4. **新模組 shadow 期間的人工抽樣:** 以少量手抄的官方值比對(僅供驗證,不是資料來源)。

---

## 3. 來源模組架構

### 3.1 目錄結構
```
engine/sources/<source_id>/
  manifest.yaml        # 宣告:身分、等級、能力、授權、限速、健康檢查
  provider.py          # 抓取(實作 SourceProvider 介面)
  parsers.py           # 原始文件 → 標準化 Claim(對應受控詞彙)
  fixtures/            # 實測回應樣本(含格式變更樣本)
  tests/               # 模組專屬測試
```
**模組負責把來源專屬欄位轉成 Cairn 的受控詞彙與標準單位(TWD 整數等);核心永遠看不到來源專屬欄位。**

### 3.2 manifest.yaml
```yaml
source_id: twse_openapi
display_name: TWSE 開放資料
version: 0.1.0
tier: T0
is_official: true
capabilities:                     # 此模組能提供的資料集
  - dataset: daily_price
    instruments: [stock, etf, index]
    metrics: [close_raw, volume]
    history: "待實測填寫"
    freshness: "待實測填寫"        # 例如收盤後多久可取得
    granularity: daily
auth: {type: none}                # none | api_key(env_var: ...;須為免費註冊取得)
cost: free                        # 必填且只能是 free;conformance 會檢查
quota: {requests_per_day: null, requests_per_minute: null}   # 免費額度,Gateway 強制遵守;null 表示來源未限制
rate_limit: {rps: 1, concurrency: 1}
retry: {max: 3, backoff: exponential}
cache_ttl_seconds: 300
license:
  summary: "待實測填寫"
  url: null
  commercial_use: unknown         # yes | no | unknown(unknown 時僅限個人使用)
  storage_allowed: unknown        # yes | no | unknown;是否允許保存原始內容
  snapshot_policy: full           # full | derived_only | none(須與 storage_allowed 一致)
  retention_days: null            # 保存期限;null 表示不限
  verified_on: null
terms_note: "robots/條款檢視結論"
published_at_rule: "如何決定 published_at(保守、較晚者;須標 estimated)"
schema_fingerprint: {...}         # 格式變更偵測用
health_check: {dataset: daily_price, probe: "2330"}
```
啟動時以 JSON Schema 驗證 manifest;不合格的模組拒絕載入並記錄。

### 3.3 介面(擴充 T-004 的 Provider)
```python
class SourceProvider(Protocol):
    source_id: str
    def capabilities(self) -> list[Capability]: ...
    def fetch(self, req: FetchRequest) -> list[RawDocument]: ...
    def detect_schema_change(self, doc: RawDocument) -> SchemaCheck: ...
    def health(self) -> HealthStatus: ...        # HEALTHY | DEGRADED | UNAVAILABLE
class SourceParser(Protocol):
    def parse(self, doc: RawDocument) -> list[ClaimIn]: ...   # 輸出標準化 Claim,確定性
```

### 3.4 發現與註冊
- Python entry points 群組 `cairn.sources` + 掃描 `engine/sources/*`;
- 設定檔 `sources.yaml` 決定哪些模組啟用、各資料集的來源鏈與模式;
- 新模組不需修改任何既有檔案(以測試證明,見 §8)。

### 3.5 `sources.yaml`
```yaml
modules:
  twse_openapi:     {enabled: true,  mode: active}
  mops_financials:  {enabled: true,  mode: active}
  # od_example:     {enabled: true,  mode: shadow}   # 新來源先 shadow
datasets:
  daily_price:
    chain: [twse_openapi, tpex_openapi]        # 依市場路由;各模組自宣告適用範圍
  monthly_revenue:
    chain: [mops_monthly_revenue]              # 之後可加 TD 模組作為第二順位
failover:
  on: [error, timeout, schema_change, empty, unavailable]
  circuit_breaker: {failures: 3, cooldown_minutes: 30}
crosscheck:
  enabled: true
  sample_rate: 0.2                             # 主/次來源同時可用時的抽樣比對比例 [暫定]
  tolerance: {amount: exact, ratio: 1e-6}
freshness_sla: {daily_price: "收盤後 N 小時", ...}   # [待實測]
```

### 3.6 取得流程(Gateway)
`fetch_dataset(dataset, instrument, period, as_of)`:
1. 依來源鏈順序嘗試(跳過 `UNAVAILABLE` 或斷路器開啟者);
2. 失敗類型(錯誤、逾時、格式變更、空結果、被站台拒絕)→ 記錄 `source_attempt`(寫 `audit_log`)→ 換下一個來源;
3. 成功 → 快照、雜湊、Evidence 入庫(`meta` 記錄 `served_by`、`fallback_depth`、`published_at_estimated`); 依 manifest 的 `snapshot_policy` 保存(`full`:完整快照;`derived_only`:僅保存雜湊、必要欄位與衍生 Claim,`snapshot_uri` 為 NULL;`none`:不保存,只供即時顯示,不得作為 Evidence);
4. 全部失敗 → 回傳 `GAP(dataset, instrument, period, reasons[])`,上層標示 `INSUFFICIENT_DATA` 並繼續;缺口寫入 `data_gap` 紀錄供簡報列出。

### 3.7 健康與斷路器
- 狀態:`HEALTHY` / `DEGRADED`(成功但格式警告、延遲異常、交叉驗證差異偏高)/ `UNAVAILABLE`。
- 斷路器:連續失敗達門檻 → 冷卻期間跳過;冷卻後以探測請求恢復。
- CLI:`cairn sources list | status | check <id> | test <id> | audit <id> | enable <id> | disable <id> | shadow <id> | promote <id>`。

### 3.8 全自動與手動匯入
- 標準流程全自動,由排程拉取。
- `manual_import` **非標準流程,預設停用**(`manual_import.enabled: false`),僅供開發除錯與災難回復;標準流程不得依賴它;其資料維持 T3,除非符合既有升級條件(附原始檔雜湊、匯入者、官方原始 URL)。
- Golden dataset 是人工抄錄的**驗證基準**,不是資料來源,不受「全自動」限制。

### 3.9 新增來源的流程
1. **調查**:實測端點與回應、授權、限速、更新時點,存 fixture,寫 `docs/data_sources/<id>.md`;
2. 寫 `manifest.yaml`;
3. 實作 `provider.py`、`parsers.py`;
4. 建 fixtures(含格式變更樣本);
5. 通過 **conformance 測試**(`cairn sources test <id>`);
6. 在 `sources.yaml` 設為 `mode: shadow`:並行抓取與交叉比對、**不入主鏈**,觀察 N 天 [暫定:10 個交易日];
7. 差異率與穩定度達標 → 由使用者以 `cairn sources promote <id>` **人工確認**改為 `mode: active`(寫入 `audit_log`;不自動晉升)。

### 3.10 Conformance 測試(每個模組必過)
- manifest 通過 schema 驗證,授權與限速欄位完整;
- fixtures 解析結果確定性(同輸入同輸出),輸出皆為受控詞彙與標準單位;
- 格式變更樣本觸發 `SchemaChangeError`,不靜默入庫;
- 限速、重試、快取行為符合 manifest(以 mock 驗證);
- `published_at` 規則不早於實際公開時間、不以 `retrieved_at` 回填歷史資料;
- 快照雜湊穩定;
- 模組不直接使用網路函式庫(必須經 Gateway 提供的 HTTP 用戶端);
- 被拒絕(403/安全頁)時回報 `UNAVAILABLE`,不重試繞過;
- `cost: free` 與 `quota` 欄位存在,額度用盡時回報 `UNAVAILABLE(quota)`、當日不再請求,並依來源鏈降級。
- `license.storage_allowed` 與 `snapshot_policy` 欄位存在且一致(`storage_allowed: no` 時 `snapshot_policy` 不得為 `full`);
- 該模組涵蓋的每個 metric 都已註冊 V09 合理性檢查(或明列「無可用檢查」)。

---

## 4. 合法與倫理底線
- 授權記錄於 manifest;`commercial_use: unknown` 時僅限個人使用(符合目前用途);改變用途須重審所有模組授權。
- 遵守 robots、條款、限速;使用誠實的 User-Agent。
- **對外請求防護(SSRF):** Gateway 的 HTTP 用戶端只允許 `https`(manifest 明確宣告者除外)、只允許 manifest 與 `domain_tiers.yaml` 允許清單內的網域、解析後封鎖私有與保留位址(RFC1918、loopback、link-local、雲端 metadata 位址)、限制重導次數與目標、限制回應大小與逾時;Agent 工具(`web_search`、`fetch_document`)一律經此用戶端,不得自帶網路函式庫。
- 站台拒絕自動化存取 → 不使用;不以「完成專案」為由繞過。
- 開放資料中介的風險(延遲、錯誤、停服、條款變更)以交叉驗證、健康監控與可替換設計處理。

---

## 5. 各資料集的初始來源鏈(**全部待調查實測**,不代表已驗證)

| 資料集 | 官方候選(T0/T1) | 降級候選(TD) | 來源全失敗時 |
|--------|------------------|---------------|-------------|
| 交易日曆 | 交易所公告 | 待調查 | 缺口 |
| 個股/ETF 日價量 | TWSE / TPEx | 待調查 | 缺口 |
| 加權指數、大盤成交值 | TWSE | 待調查 | 缺口 |
| 三大法人(個股、大盤) | TWSE / TPEx | 待調查 | 缺口 |
| 融資融券 | TWSE / TPEx | 待調查 | 缺口 |
| 月營收 | MOPS | 待調查 | 缺口 |
| 財報 | MOPS | 待調查 | 缺口 |
| 重大訊息 | MOPS | 待調查 | 缺口 |
| 除權息/配息 | TWSE / MOPS | 待調查 | 缺口 |
| ETF 淨值、折溢價 | 投信揭露(T1)/ TWSE | 待調查 | 缺口 |
| ETF 單位數、規模 | 投信揭露 / TWSE | 待調查 | 缺口 |
| ETF 持股明細(主動式) | 投信揭露 | 待調查 | 缺口 |
| 台指期日盤/夜盤 | 期交所 | 待調查 | 缺口 |
| 美股指數 | 無已知官方免費自動化來源 | 免費來源待調查 | 缺口(簡報標示) |
| 匯率 | 待調查 | 待調查 | 缺口 |
| 新聞 RSS(線索) | 公司公告為 T1 | 合法 RSS 為 T2 | 缺口 |

「降級候選」限於免費來源,例如政府開放資料平台、社群維護或提供免費額度的台股資料 API 等;**例如 FinMind 之類的服務僅為調查候選,覆蓋範圍、延遲、授權與可靠度必須實測確認後才可採用**。

---

## 6. 新增任務(D 系列)

| ID | 任務 | 依賴 |
|----|------|------|
| DS-001 | 來源模組框架:manifest schema、註冊表(entry points + 目錄掃描)、`sources.yaml` 載入、來源鏈解析、斷路器、`source_attempt` 紀錄、`data_gap` 紀錄(**併入 Phase 0 的 T-004**) | T-003 |
| DS-002 | Conformance 測試套件與 `cairn sources` CLI(list/status/check/test/enable/disable/shadow)(併入 T-004) | DS-001 |
| DS-003 | 交叉驗證與 `resolve_preferred`、TD 品質監控、自動降級停用 | DS-001、T-103 |
| DS-004 | 將 T-005、T-006 的 provider 以模組形式實作並設定來源鏈 | DS-001 |
| DS-005 | 依調查結果新增開放資料(TD)模組(每個資料集至少評估一個) | DS-002、S-002 |
| DS-006 | 排程拉取與資料就緒檢查(與 T-401、S-011 協作) | DS-001 |
| DS-007 | 合理性檢查 V09:規則註冊表與各資料集的檢查(併入 T-103a) | T-103a |

---

## 7. 對其他規格的調整(已同步)
- ARCHITECTURE §6、D-8、新增 D-11;DATA_MODEL(`source_tier` 加 `TD`、`evidence.meta`、不變條件 1、信心規則);RESEARCH_LOOP(Validator 的 tier 檢查、KPI);IMPLEMENTATION_PLAN(決策 #2、風險表);PHASE0(T-004~T-006、附錄);PHASE1(V02、T-107、T-109、驗收);PHASE2/3(提及 T0/T1 處);SCOPE_v0.2(來源表、S-002)。

---

## 8. 驗收
- [ ] **模組可插拔:** 測試中新增一個假來源目錄(含 manifest、fixtures)並於 `sources.yaml` 啟用,**無需修改任何既有程式檔**即可被載入並通過 conformance。
- [ ] **自動降級:** 對主來源注入錯誤、逾時、格式變更、空結果、403 各一次,自動切到次來源;Evidence 的 `meta.served_by` 與 `fallback_depth` 正確;輸出中 TD 數值帶標記。
- [ ] **交叉驗證:** 主/次來源皆可用且差異超過容差 → 自動建立 `contradiction`;`resolve_preferred` 取較高等級。
- [ ] **全自動:** 在乾淨環境執行 `cairn run daily` 全程無人工輸入。
- [ ] **不繞過:** 模擬站台安全頁/403,模組回報 `UNAVAILABLE`,無重試繞過行為。
- [ ] **全來源失敗:** 輸出 `INSUFFICIENT_DATA` 與缺口紀錄,流程繼續,簡報列出缺口。
- [ ] **Shadow 模式:** shadow 模組的資料不進入主鏈,但產生比對報告。
- [ ] 手動匯入預設停用,且標準流程的所有測試在其停用下通過。
- [ ] **合理性檢查:** 植入的 TD 錯誤(違反會計恆等式、漲跌停、OHLC 關係、ETF 規模勾稽)被 V09 擋下 100%。
- [ ] **快照政策:** `derived_only` 與 `none` 來源不保存原始內容,Evidence 與追溯檢查仍可運作。
- [ ] **SSRF:** 指向 `localhost`、`169.254.169.254`、`file://`、私有位址與 DNS rebinding 樣本的請求全數被拒。
- [ ] **晉升:** shadow 轉 active 只能由 `cairn sources promote` 觸發,並留有稽核紀錄。

---

## 9. 待決/待調查
1. **[已決定]** 只使用免費來源:官方來源與 TD 都不含付費訂閱;免費註冊的 API key 與免費額度可用,但須遵守額度。
2. **[暫定]** TD 信心規則(§2.2.3)、交叉驗證抽樣率與容差、品質監控門檻、shadow 觀察期。
3. **[待調查]** 各資料集的實際來源、授權、更新時點(§5 全表)。
4. **[已決定,待調查]** 美股資料僅限免費來源;若無可靠的免費自動化來源,盤前簡報的美股區塊標示資料缺口。免費來源常見限制為延遲、額度與歷史範圍,需實測。
