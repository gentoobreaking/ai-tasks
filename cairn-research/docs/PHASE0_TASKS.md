# PHASE0_TASKS.md — Phase 0 實作指令(給 Coding Agent)

版本:v0.1　範圍:IMPLEMENTATION_PLAN.md 的 T-001 ~ T-010(資料地基)
前置閱讀(必讀,衝突時以這些為準):ARCHITECTURE.md、DATA_MODEL.md、RESEARCH_LOOP.md、IMPLEMENTATION_PLAN.md(§5.1 已確認決策)

---

## 0. 全域規則(每個任務都適用)

### 0.1 你可以做與不可以做
- **只做 Phase 0。** 不實作 LLM、Planner、Researcher、Validator 的 LLM 部分、Control Plane。遇到需要它們的地方,留 `NotImplementedError` 與 TODO,不要自行擴充範圍。
- **不得編造任何財務數字。** 測試資料、golden dataset 的數值只能來自使用者提供或官方來源的實際快照。你不能憑記憶填入 2330 的任何數字(見 T-009)。
- **不得編造資料來源端點。** 任何 TWSE/TPEx/MOPS 的 URL、欄位名稱,必須先實際請求並檢視回應後才寫入程式,並把實測結果(HTTP 狀態、欄位清單、範例回應檔)存入 `engine/gateway/providers/<name>/FIXTURES/`。無法連線時**不要猜**:該來源標為 UNAVAILABLE,依來源鏈降級並記錄於 `docs/known_gaps.md`(見 DATA_SOURCES_SPEC.md)。
- **資料來源一律以 `DATA_SOURCES_SPEC.md` 的來源模組架構實作**(manifest、provider、parser、fixtures、conformance 測試);優先官方、降級開放資料(TD)、全自動;DS-001/DS-002 併入 T-004,DS-004 併入 T-005/T-006。
- 所有時間以 `timestamptz`(UTC 儲存)處理;來源若為台灣時間或民國年,在 parser 邊界轉換,內部一律西元年與 UTC。
- 金額內部一律以**原始單位的整數或 `Decimal`** 儲存,不使用 float 做財務運算。

### 0.2 技術約束
- Python ≥ 3.11、PostgreSQL ≥ 15。套件管理:`uv` 或 `pip-tools`(擇一,鎖定版本)。
- 型別:全面 type hints,`mypy --strict` 通過。格式:`ruff`。
- DB 存取:`psycopg`(v3)+ 手寫 SQL;**不使用 ORM**。Migration 工具:純 SQL 檔 + 簡單 runner(或 `yoyo` / `sqitch`,擇一),檔名 `NNNN_description.sql`。
- 測試:`pytest`;DB 測試使用實際 PostgreSQL(docker compose 或 testcontainers),**不使用 SQLite 替代**。
- 網路:所有對外請求只能經 Gateway;測試中一律使用錄製的 fixture,不打真實網路(另設標記 `@pytest.mark.live` 的手動測試)。

### 0.3 專案骨架(T-001 前先建立)
```
/engine/
  pyproject.toml            # 含 cairn CLI 進入點
  cli.py
  gateway/  store/  parsers/  metrics/  eval/
  gateway/providers/
/db/migrations/
/docs/                     # 放入四份規格
/tests/{unit,integration,fixtures}/
docker-compose.yml         # postgres + minio(S3 相容)
Makefile                   # make test / lint / migrate / up / down
```
`Makefile` 至少:`make up`、`make migrate`、`make test`、`make lint`、`make check`(= lint + mypy + test)。

### 0.3a 專案名稱與 CLI 慣例(已決定)

- **專案名稱:Cairn Research;repo 名稱 `cairn-research`**(本文件中的 `/engine/`、`/control-plane/` 等路徑皆為此 repo 根目錄下的相對路徑)。
- Python 發行名稱 `cairn-research`;TypeScript 套件名稱 `cairn-control-plane`。
- **統一 CLI:`cairn`**。於 `engine/pyproject.toml` 以 `[project.scripts] cairn = "engine.cli:main"` 註冊,子命令以註冊表(registry)方式擴充,每個任務自行註冊其子命令。
- T-001 的骨架須先建立 `cairn` 空殼(`cairn --help`、`cairn --version` 可用,`make check` 含 CLI 冒煙測試)。
- 既有 `python -m engine.*` 模組入口保留為內部實作,對使用者與文件一律以 `cairn` 為準。

| 命令 | 對應實作 | 任務 |
|------|----------|------|
| `cairn db migrate` | migration runner(`make migrate` 呼叫之) | T-001 |
| `cairn store verify` | hash chain 驗證 | T-002 |
| `cairn import --source … --symbol … --period … --file … --published-at … --importer …` | 手動匯入 | T-006 |
| `cairn run research --symbol 2330 --as-of <ISO8601\|now> --out memo.md --report report.json` | 端到端研究 | T-110 |
| `cairn run daily --symbol 2330` | 每日流程 | T-205 |
| `cairn thesis seed <yaml>` / `cairn thesis gate list\|approve <id>\|reject <id> --note …` | Thesis 管理與 Gate | T-201 |
| `cairn versions show\|diff …` | 研究版本 | T-202 |
| `cairn integrity run` | 每日完整性檢查 | T-203 |
| `cairn worker` | 研究任務 worker | T-303 |
| `cairn sources list\|status\|check\|test\|audit\|enable\|disable\|shadow\|promote …` | 來源模組管理 | T-004 |
| `cairn watchlist add\|remove\|list\|check …` | 自選清單 | S-001 |
| `cairn llm probe` | LLM 能力探測 | T-101 |
| `cairn run briefing --kind pre\|post` | 每日簡報 | S-011a |
| `cairn cost report` | 成本報告 | T-111 |
| `cairn health` | 健康檢查 | T-011 |
| `cairn eval <phase>` | 各階段評測 | 各 Phase |

### 0.4 每個 PR 的 Definition of Done
1. `make check` 通過
2. 對應的不變條件(DATA_MODEL §6)有測試,PR 說明列出
3. 新增資料來源已寫入 `source` 表(含 tier、授權註記)
4. 新增設定/閾值有版本與說明
5. 規格文件若有變動,同 PR 更新
6. PR 說明格式:`目標 / 變更 / 測試 / 對應驗收項 / 未完成項`

### 0.5 執行順序與依賴
```
T-001 → T-002 → T-003 ─┬→ T-004 ─┬→ T-005
                        │         └→ T-006 → T-007 → T-008 → T-009
                        └──────────────────────────→ T-010 (依賴 T-003、T-007)
```
一次只做一個任務,完成並通過驗收後才開始下一個。

---

## T-001 建立 migrations

**目標:** 依 DATA_MODEL.md §3 建立完整 schema。

**交付:**
- `/db/migrations/0001_init_types.sql`:enum(`source_tier`、`claim_status`、`extraction_method`、`thesis_state`、`confidence`)
- `0002_core_tables.sql`:`source`、`evidence`、`claim`
- `0003_thesis_tables.sql`:`thesis`、`thesis_version`、`thesis_claim_link`、`contradiction`
- `0004_ops_tables.sql`:`research_task`、`research_version`、`prediction`、`audit_log`
- Migration runner 與 `make migrate`,可重複執行(已套用的不重跑),附 `schema_migrations` 紀錄表

**指令:**
1. 逐字依 DATA_MODEL.md §3 建立 DDL。若發現規格自身的錯誤(例如 FK 順序、缺 index),**修正 DDL 並在 PR 說明列出差異與理由,同時更新 DATA_MODEL.md**,不要靜默偏離。
2. 補上規格未明列但必要的 index:`evidence(symbol, published_at)`、`evidence(source_id, period_end)`、`claim(symbol, metric, period_end)`、`claim(evidence_id)`、`claim(status)`。
3. `evidence` 的 `CHECK (retrieved_at >= published_at - interval '1 day')` 可能擋住合法資料(來源時間戳誤差)。**請改為不放進 CHECK**,改由 Repository 層檢查並寫入 `audit_log` 警告;在 PR 說明記錄此決定。
4. `claim` 的 `claim_value_chk` 保留。
5. 預設 `source` 種子資料(`0005_seed_sources.sql`):`twse_openapi`(T0)、`tpex_openapi`(T0)、`mops_financials`(T0)、`mops_monthly_revenue`(T0)、`mops_announcements`(T1)、`manual_import`(見 T-006:預設 T3,通過條件後才可升級)。`license_note` 欄位先寫 `TODO: verify`,由 T-005/T-006 實測後更新。

6. **標的抽象(依 SCOPE_v0.2_MULTI_ASSET.md §3.1,已決定納入 Phase 0):** 在 `0002_core_tables.sql` 內、`source`/`evidence`/`claim` 之前先建立 `instrument_type` enum、`instrument`、`etf_profile`、`trading_calendar`、`watchlist_entry`;`evidence.symbol`、`claim.symbol` 改為 `REFERENCES instrument(symbol)`;`thesis`、`research_task`、`research_version` 的 `symbol` 同樣加 FK。`thesis.kind` 的 CHECK 擴充為 `driver|risk|valuation|competition|premium_discount|fund_flow|holdings|exposure|market_regime`。種子資料(`0005_seed_sources.sql` 之外另設 `0007_seed_instruments.sql`)依 `watchlist.yaml` 初始內容建立 `instrument`,**`etf_profile` 的主動/被動、發行投信、追蹤指數在官方資料複核前一律留空(NULL)**,不得憑記憶填寫;`watchlist_entry.enabled` 預設 false。
7. `trading_calendar` 在 Phase 0 只建表與讀取介面(`Repository.is_trading_day(market, date)`、`prev_trading_day`、`next_trading_day`);資料來源與載入在 S-003。

**測試(integration):**
- 在空 DB 執行全部 migration 成功;重跑不報錯
- 每個 CHECK/FK/UNIQUE 至少一個違反案例被拒絕(含:引用不存在的 `instrument` 被拒)
- enum 值與規格一致

**驗收:** `make migrate && make test` 通過;DB 結構與規格一致(附 `\d+` 輸出或 schema dump 於 PR)。

---

## T-002 Append-only triggers 與 hash chain

**目標:** 資料庫層強制不可變,並提供雜湊鏈驗證工具。

**交付:**
- `0006_append_only.sql`
- `engine/store/hashchain.py` 與 CLI:`cairn store verify`

**指令:**
1. **禁止 UPDATE/DELETE** 的表:`evidence`、`thesis_version`、`research_version`、`audit_log`、`thesis_claim_link`。以 `BEFORE UPDATE OR DELETE` trigger 拋出例外。
2. `claim`:僅允許更新 `status` 與 `validator_report`,且 `status` 轉換限於:`PROPOSED→VERIFIED|REJECTED|INSUFFICIENT_DATA`、`VERIFIED→SUPERSEDED`。其餘欄位變更或其他轉換一律拒絕;禁止 DELETE。
3. `prediction`:僅允許更新 `realized`、`scored_at`,且只能由 NULL 設為非 NULL 一次。
4. `thesis_version` / `research_version` 的 hash chain:
   - `row_hash = sha256(canonical_json(row_without_row_hash) || prev_hash)`
   - canonical_json:鍵排序、UTF-8、無多餘空白、`Decimal`/時間以固定字串格式
   - 同一 `thesis_id`(或 `symbol`)內 `prev_hash` 必須等於前一版本的 `row_hash`;第一版 `prev_hash IS NULL`
   - 由 Repository 計算並寫入;DB trigger 再驗證 `prev_hash` 與前一版一致
5. `hashchain verify`:遍歷所有鏈,重算並比對,輸出第一個斷裂位置與非零 exit code。

**測試:**
- 對每張受保護表嘗試 UPDATE/DELETE → 失敗
- `claim` 合法與非法 status 轉換
- 手動以超級使用者繞過 trigger 竄改一列後,`verify` 能偵測並指出位置
- **不變條件 5**(hash chain 完整)測試通過

**驗收:** 上述測試全過;文件註明如何在維運上(備份還原、緊急修正)處理 append-only(只能以新版本補正,不可改舊列)。

---

## T-003 Repository API

**目標:** 所有讀寫的唯一入口;所有讀取強制 `as_of`。

**交付:** `engine/store/repository.py`、`engine/store/models.py`(dataclass/pydantic 模型)

**介面(必須提供,簽名可微調但語意不變):**
```python
class Repository:
    # 寫入
    def register_source(self, src: SourceDef) -> None
    def put_evidence(self, ev: EvidenceIn) -> EvidenceRecord          # 去重:(source_id, source_url, content_hash)
    def put_claim(self, c: ClaimIn) -> ClaimRecord                    # 預設 status=PROPOSED
    def set_claim_status(self, claim_id: UUID, status: ClaimStatus, report: dict) -> None
    def append_audit(self, trace_id: UUID, actor: str, action: str, detail: dict) -> None

    # 讀取 — as_of 為「必填、無預設值」的關鍵字參數
    def get_evidence(self, *, as_of: datetime, symbol: str, source_type: str | None = None,
                     period_end: date | None = None) -> list[EvidenceRecord]
    def get_claims(self, *, as_of: datetime, symbol: str, metric: str | None = None,
                   period_end: date | None = None, status: ClaimStatus | None = VERIFIED,
                   live: bool = False) -> list[ClaimRecord]
    def latest_evidence_version(self, *, as_of: datetime, source_id: str, source_url: str) -> EvidenceRecord | None
```

**指令:**
1. `as_of` 必須是 timezone-aware datetime;傳入 naive datetime 或 `None` 直接拋 `ValueError`。不得提供預設值或讀取「現在」的隱式行為。
2. 語意依 DATA_MODEL §2:
   - 重播(`live=False`):`published_at <= as_of`
   - 即時(`live=True`):再加 `retrieved_at <= as_of`
   - 重編:沿 `supersedes` 鏈,取 `published_at <= as_of` 中最新的一版;被取代的舊版在 as_of 之後才被取代者,仍應在較早的 as_of 下可見
3. `put_evidence`:
   - 內容雜湊以原始位元組計算 sha256;相同 `(source_id, source_url, content_hash)` 回傳既有紀錄(冪等)
   - 若 `retrieved_at < published_at - 1 day`,寫一筆 `audit_log` 警告(見 T-001 第 3 點),不拒絕
   - 快照上傳至 Object Storage 的責任在 Gateway;Repository 在 `snapshot_policy=full` 時驗證 `snapshot_uri` 非空(`derived_only` 時必須為 NULL 且 `meta.record_hash` 存在)
4. `put_claim`:驗證 `metric` 屬 DATA_MODEL §4 受控詞彙(以程式常數維護,附測試確保與文件同步);數值 Claim 必須有 `value_num` + `unit`。
5. 讀取結果不得包含 `REJECTED` / `SUPERSEDED` Claim,除非明確指定 `status`。
6. 所有寫入在單一交易內;失敗全數回滾。

**測試:**
- 缺 `as_of`/naive `as_of` → `ValueError`
- 三個時間軸案例:同一資料在 as_of 之前/之後可見性不同
- 重編鏈案例:v1 在 t1 公開,v2 在 t2 公開;as_of∈[t1,t2) 取 v1,as_of≥t2 取 v2
- `live` 與非 `live` 差異
- 冪等寫入、非法 metric、值欄位約束
- **不變條件 2** 的查詢層基礎測試

**驗收:** 不存在任何不帶 `as_of` 的讀取路徑(以測試掃描公開方法簽名確認)。

---

## T-004 Data Gateway 框架

**目標:** 所有對外資料請求的單一入口,負責抓取、快取、限速、快照、來源登錄與時間戳。

**交付:** `engine/gateway/core.py`、`engine/gateway/provider.py`(介面)、`engine/gateway/snapshot.py`、`engine/gateway/ratelimit.py`

**介面:**
```python
class Provider(Protocol):
    source_id: str
    def fetch(self, req: FetchRequest) -> list[RawDocument]: ...
    def detect_schema_change(self, doc: RawDocument) -> SchemaCheck: ...

@dataclass
class RawDocument:
    source_url: str
    content: bytes
    content_type: str
    published_at: datetime        # 來源公開時間(無法取得時必須明確標記 published_at_estimated=True)
    retrieved_at: datetime        # Gateway 取得時間(系統時鐘,UTC)
    period_start: date | None
    period_end: date | None
    meta: dict
```

**指令:**
1. Gateway 對每個 `RawDocument`:計算 sha256 → 上傳快照到 Object Storage(S3 相容;開發用 MinIO),key 規則 `snapshots/{source_id}/{yyyy}/{mm}/{content_hash}` → 呼叫 `Repository.put_evidence`。
2. **`published_at` 規則:** 優先使用來源提供的時間;若來源沒有,使用保守估計並標記 `published_at_estimated`(寫入 `meta`)。估計值必須取**較晚**的合理時間(例如月營收取「次月 10 日」),避免前視偏誤。禁止以 `retrieved_at` 回填過去資料的 `published_at`,除非確實無法判斷,且需標記。
3. 限速:每個 provider 獨立設定(請求/秒、併發上限),可由設定檔覆寫;遵守來源的 `Retry-After`。
4. 重試:指數退避 + 抖動,上限次數可設;區分可重試(5xx、逾時)與不可重試(4xx)。
5. 快取:同一 `(source_id, url, params)` 在 TTL 內不重複請求;TTL 依 provider 設定。
6. Schema 偵測:每個 provider 提供 `detect_schema_change`;偵測到異常 → **不入庫**,寫 `audit_log`(action=`schema_change_detected`)並拋出 `SchemaChangeError`,同時輸出告警(Phase 0 先以 log + 非零 exit code,告警通道留給 Control Plane)。
7. 所有請求與結果寫 `audit_log`(trace_id、provider、url、狀態、耗時、content_hash)。
8. 設定檔 `gateway.yaml`:每個 source 的 tier、rate limit、TTL、重試設定、授權註記;啟動時與 `source` 表同步。
9. **來源模組框架(併入本任務,依 DATA_SOURCES_SPEC §3):** manifest schema 驗證、註冊表(entry points 加目錄掃描)、`sources.yaml` 載入、來源鏈解析與自動降級、斷路器、額度(quota)強制、`snapshot_policy`(full/derived_only/none)、`source_attempt`(寫 `audit_log`)與 `data_gap` 紀錄(以 `<序號>_source_ops.sql` migration 建表)、conformance 測試套件與 `cairn sources` 指令(DS-001、DS-002)。
10. **受控 HTTP 用戶端與 SSRF 防護:** 只允許 https(manifest 明確宣告者除外)、網域允許清單、解析後封鎖私有與保留位址(RFC1918、loopback、link-local、雲端 metadata)、限制重導次數與目標、回應大小與逾時;Gateway 外不得直接使用網路函式庫。測試須含指向 `localhost`、`169.254.169.254`、`file://` 與 DNS rebinding 樣本的案例。

**測試:**
- 使用假 provider:限速、重試、快取、冪等入庫、快照雜湊與內容一致
- `published_at_estimated` 規則
- schema 異常時不入庫、有 audit、拋對應例外
- Gateway 外不得有其他模組直接使用 `requests`/`httpx`(以 import 掃描測試強制)

**驗收:** 以假 provider 完成端到端:抓取 → 快照 → Evidence 入庫 → 以 as_of 讀回。

---

## T-005 TWSE/TPEx provider

**目標:** 取得上市/上櫃市場資料(價格、成交量等 Phase 0 所需項目)。

**指令:**
1. **先調查,後實作。** 查閱 TWSE 與 TPEx 官方開放資料(OpenAPI 或開放資料平台),實際請求 2330 與一檔上櫃股票的樣本,將回應存為 fixture,記錄:端點、更新頻率、可取得歷史範圍、欄位、單位、限制、授權條款。把這份調查寫入 `docs/data_sources/twse_tpex.md`,並更新 `source` 表的 `license_note`、`rate_limit_note`、`history_range`。
2. 實作 provider(`engine/gateway/providers/twse.py`、`tpex.py`),輸出 `RawDocument`,`period_*` 與 `published_at` 依規則設定(日資料:收盤後公告時間的保守估計並標記)。
3. Parser(`engine/parsers/market.py`):轉為 Claim(`close_adj` 先不做,Phase 0 先 `close_raw`、`volume`;**還原權值**留給 T-008 以除權息資料計算,若來源未提供除權息資料,記錄為 Phase 0 的已知缺口,不要自行估算)。
4. 民國年與千分位、全形字元處理。停牌/無成交日的處理方式寫入文件並測試。
5. 若調查發現某資料並無官方結構化來源,記錄於 `docs/data_sources/`,並依 DATA_SOURCES_SPEC §3.9 調查並新增開放資料(TD)模組作為降級來源(先 shadow);**不得以規避站台限制的方式取得**。

**測試:** fixture-based parser 測試;空值/停牌/格式變更樣本;`detect_schema_change` 案例。
**驗收:** 2330 任一區間的日價量可入庫並以 as_of 讀回;`docs/data_sources/twse_tpex.md` 完成。

---

## T-006 MOPS provider 與手動匯入

**目標:** 取得財報、月營收(與重大訊息的基本抓取);標準流程全自動;另提供**預設停用**的手動匯入應急工具。

**指令:**
1. **先調查,後實作。** 實際檢視 MOPS 財報、月營收、重大訊息的取得方式(結構化下載或頁面),存 fixture,寫入 `docs/data_sources/mops.md`:取得方式、欄位、單位、更新時點、已知不穩定處、爬取禮節(限速、User-Agent、避開尖峰)。**尊重網站條款與 robots 規範**;若條款不允許自動化存取,該來源標為 UNAVAILABLE,改走來源鏈的降級來源,並記錄於 `docs/known_gaps.md`,不因此停工。
2. 實作 provider:
   - 財報(資產負債表、綜合損益表、現金流量表,合併報表為主,個體報表可選)
   - 月營收
   - 重大訊息(Phase 0 僅抓取與入庫原文,不做 Claim 擷取)
3. **格式變更偵測**(必做):以結構指紋(必要欄位存在性、表格列數範圍、關鍵標題文字)判斷;異常 → `SchemaChangeError`。附「格式被改動」fixture 測試。
4. **手動匯入路徑(非標準流程,預設停用 `manual_import.enabled=false`;僅供開發除錯與災難回復,標準流程不得依賴)**(`engine/gateway/manual_import.py`):
   - CLI:`cairn import --source mops_financials --symbol 2330 --period 2026Q3 --file <path> --published-at <ISO8601> --importer <name>`
   - 流程:計算原始檔 sha256 → 快照 → Evidence 入庫,`source_id` 為 `manual_import`,`meta` 記錄 `original_source`(使用者聲明的來源)、`importer`、`imported_at`、`file_sha256`
   - **Tier 規則:** 預設 T3。僅當 (a) 提供原始檔雜湊、(b) 提供匯入者與時間、(c) 使用者聲明原始來源為 MOPS/官方且附原始 URL 時,才可標記 `effective_tier=T0/T1`;此升級須寫入 `audit_log`。Repository/Validator 一律使用 `effective_tier`。(若需要,新增 migration 增加 `evidence.effective_tier` 欄位並同步更新 DATA_MODEL.md。)
   - 匯入檔經過與自動抓取**相同**的 parser,不得有旁路。
5. 更新 `source` 表的授權與限制註記。

**測試:** fixture parser;格式變更偵測;手動匯入的 tier 升降規則與 audit;匯入檔與自動抓取走同一 parser 的測試。
**驗收:** 2330 最近至少一份財報與近 12 個月月營收可入庫並讀回;格式變更測試能攔截;`docs/data_sources/mops.md` 完成。

---

## T-007 財報 Parser

**目標:** 將財報與月營收轉為 Claim,正確處理台股財報慣例。

**交付:** `engine/parsers/financials.py`、`engine/parsers/monthly_revenue.py`、`engine/parsers/units.py`、`engine/parsers/calendar_tw.py`

**必須處理(每項都要有測試):**
1. **累計 → 單季還原(損益與現金流量項目)**
   - Q1 = Q1 累計;Q2 = 上半年 − Q1;Q3 = 前三季 − 上半年;Q4 = 全年 − 前三季
   - 還原時所有被減項必須取自**同一重編版本口徑**;若同期間有不同版本,以 as_of 可見的最新版為準,並在 Claim `basis` 記錄所用 evidence_id
   - 缺任一前期資料 → 該單季輸出 `INSUFFICIENT_DATA` Claim(`value_text='INSUFFICIENT_DATA'`,附缺少項目),**不得以估算補齊**
2. **時點項目**(資產負債表:應收帳款、存貨等)不做相減,直接取期末值。
3. **EPS:** 不以累計相減推算單季 EPS(股數變動會造成誤差);優先採用財報揭露的單季 EPS;若無,標記 `INSUFFICIENT_DATA`。
4. **單位(已決定):** 辨識財報揭露單位(元/千元/百萬元),**一律換算為 `unit='TWD'` 的整數**(以 Decimal 計算,結果必須為整數,否則視為解析錯誤並拒絕)。比率類用 `percent`/`ratio`。此慣例寫入 `docs/conventions.md`;`TWD_thousand` 不得出現在任何 Claim。
5. **合併 vs 個體:** `basis.consolidated` 必填;兩者不得混用。
6. **民國年/西元年轉換**、季別與期間起訖日(`period_start/period_end`)計算,集中於 `calendar_tw.py`。
7. **月營收:** 當月、去年同月、累計;`published_at` 依 T-004 規則(次月 10 日前,以保守較晚時間估計並標記,若來源有實際公告時間則用之)。
8. **重編:** 相同公司與期間出現新版本 → 新 Evidence 的 `supersedes` 指向舊版;Claim 由新 Evidence 產生,舊 Claim 在下游流程中標 `SUPERSEDED`(Phase 0 實作標記函式與測試,不實作自動觸發的 LLM 流程)。
9. 每個 Claim 的 `span_ref` 必須包含 parser 欄位路徑(表名/科目代碼或標題文字/列索引)與原始字串,供日後 Span match 驗證。
10. `extraction_method='parser'`;`proposed_by='parser:<name>@<version>'`。

**測試:**
- 以 fixture 驗證每個科目對應的 Claim
- 單季還原的四季案例(含缺資料案例、重編案例)
- 單位與民國年案例
- 同一輸入重複解析結果完全相同(determinism)
- Parser 輸出經 `Repository.put_claim` 通過約束

**驗收:** 近 8 季 2330 財報可轉為完整單季 Claim 集(缺漏者明確標示 `INSUFFICIENT_DATA`)。

---

## T-008 Metrics Engine 基礎指標

**目標:** 確定性指標計算,輸入只能是 VERIFIED Claim(或 Phase 0 暫以 parser 產生者,見下)。

**交付:** `engine/metrics/` 與 `engine/metrics/registry.py`

**指令:**
1. **Phase 0 的 Claim 狀態:** 尚無 LLM Validator。parser 產生的 Claim 由 `engine/store/auto_verify.py` 在通過下列程式檢查後標為 `VERIFIED`:schema/受控詞彙、來源 tier(T0/T1/TD 或合格的 effective_tier)、`span_ref` 欄位路徑存在、`published_at <= as_of`。此為 T-103 的子集;**在檔頭與文件明確註明「Phase 0 暫時性驗證」**。
2. 指標(每個都是純函式,輸入為 Claim 列表,輸出為 `MetricResult` 並附 `input_claim_ids`):
   - 成長率:YoY、QoQ、MoM(以 Decimal,明確處理分母為 0 或負值:回傳 `UNDEFINED` 並附原因,不拋例外也不回傳 NaN)
   - 毛利率、營業利益率、淨利率
   - 應收帳款天數、存貨天數(公式與平均/期末口徑寫入 docs,並固定一種)
   - 營業現金流 / 淨利
   - 基本估值倍數:`pe`、`pb`、`dividend_yield`(需要價格與股數/股利 Claim;資料不足 → `INSUFFICIENT_DATA`)
   - 單季還原由 T-007 提供,本模組只消費
3. 輸出可寫回為衍生 Claim(`extraction_method='manual'` 不適用;新增 `computed` 方法需 migration 並更新 DATA_MODEL.md),或僅作為 Metrics 輸出並保存輸入清單。**擇一並寫入 PR 說明**;建議採「衍生 Claim + `basis.inputs=[claim_ids]`」以滿足不變條件 3。
4. 還原權值價格:依除權息資料計算還原價序列;若資料不足,輸出 `INSUFFICIENT_DATA`,並在 `docs/known_gaps.md` 記錄。
5. **容差規則** 集中於設定檔(預設:比率 1e-6 絕對誤差;金額精確相等)。

**測試:**
- 每個指標以手算案例(測試檔內附算式註解)驗證
- 邊界:分母 0、負值、缺資料
- 同輸入重複計算結果一致
- 輸出必含 `input_claim_ids`

**驗收:** 對 T-009 golden dataset 的比對測試通過。

---

## T-009 2330 Golden dataset 與比對測試

**目標:** 以人工核對過的數字作為正確性基準。

**重要:你不得自行填入任何數值。**

**指令:**
1. 建立 `engine/eval/golden/2330/` 結構與 schema:
```yaml
# golden_2330.yaml
symbol: "2330"
entries:
  - id: g001
    metric: revenue_quarterly_single
    period: "2025Q2"
    basis: {consolidated: true, cumulative: false}
    value: null            # 由使用者填入
    unit: "TWD"            # 金額一律為 TWD 整數
    source_ref:            # 使用者填入原始來源與頁碼/表格位置
      url: null
      locator: null
    verified_by: null      # 使用者姓名縮寫
    verified_on: null      # 日期
```
2. 產出 `docs/golden_dataset_howto.md`:說明使用者如何從官方財報/MOPS 逐項抄錄並填寫;列出**建議涵蓋清單**(近 5 年:月營收若干月份、各季單季營收、毛利率、營業利益率、淨利、單季 EPS、期末應收帳款與存貨、營業現金流、至少一次重編案例、至少一次民國年與累計還原的邊界季度如 Q4)。
3. 比對測試 `tests/integration/test_golden.py`:
   - 讀取 golden 檔,`value` 為 `null` 的條目 → `pytest.skip`,輸出「尚待填寫」摘要
   - 有值者:從 DB(經 Repository,帶 `as_of`)取出對應 Claim 或 Metrics 結果,精確比對
4. 在 PR 說明與終端輸出中**明確列出:已填寫條目數 / 總數**。Phase 0 驗收需要使用者完成填寫**最小集(≥ 12 條關鍵項目:各取近期數季的單季營收、毛利率、淨利、單季 EPS、期末應收帳款與存貨、營業現金流,以及至少一個 Q4 還原案例與一個重編案例)**,其餘逐步擴充;資料可信度另以 DATA_SOURCES_SPEC §2.3 的合理性檢查與雙來源互驗補強;在此之前,驗收狀態標為「待使用者提供 golden 值」,不得宣稱通過。

**驗收:** 比對框架完成;使用者填寫後全數通過、誤差 0。

---

## T-010 重編與 as_of 重播測試

**目標:** 驗證雙時間軸與重編邏輯正確,**無前視**。

**指令:** 建立 `tests/integration/test_restatement_replay.py` 與可重用的 `engine/eval/replay.py`(Phase 2 會擴充)。

**測試情境(使用合成但結構真實的 fixture,明確標註為 synthetic,不冒充真實公司數字):**
1. **重編基本案例:** 同期財報 v1 於 t1 公開、v2 於 t2 公開(`supersedes=v1`)。
   - as_of < t1 → 無資料
   - t1 ≤ as_of < t2 → v1 與由其導出的 Claim/Metrics
   - as_of ≥ t2 → v2 與由其導出的 Claim/Metrics;v1 Claim 為 `SUPERSEDED` 時,以 as_of 讀取較早時間點仍可見 v1(驗證「狀態」不會污染歷史視角——若現行設計做不到,在 PR 提出並修正設計與 DATA_MODEL.md)
2. **單季還原跨版本:** Q3 單季 = 前三季(v2) − 上半年(v1),應被判定為口徑不一致 → 輸出 `INSUFFICIENT_DATA` 或強制使用同版本口徑;預期行為寫入測試與 docs
3. **前視偵測:** 刻意建立一個 `published_at` 晚於 as_of 的 Claim 並嘗試被 Metrics 使用 → 必須被擋下(`TemporalViolation`),實作 `check_temporal(claims, as_of)` 函式並測試
4. **月營收 `published_at` 保守估計**不造成前視:as_of 在實際公告前(但在期間結束後)時,該月營收不可見
5. **取得時間 vs 公開時間:** `retrieved_at` 晚於 `published_at` 的資料,在 `live=True` 與 `live=False` 下的可見性差異
6. 以 Phase 0 全流程跑一次「對 2330 任選 3 個歷史 as_of 重播」,輸出各 as_of 可見的資料清單,斷言 **前視違規 = 0**(以 `check_temporal` 掃描)

**驗收:** 以上全數通過;不變條件 1、2、5 的整合測試通過。

---

## T-011 維運基礎

**目標:** 依 OPERATIONS.md 建立可重現的執行環境與備份還原。

**指令:**
1. `docker-compose.yml`:postgres、minio(含初始化 bucket 與版本控制);`make up` / `make down`。
2. 備份與還原腳本:`make backup`(pg_dump 加物件儲存同步)、`make restore-drill`(在乾淨環境還原並執行 `cairn store verify` 與 `cairn integrity run`)。
3. 結構化 JSON 日誌(含 trace_id),不記錄密鑰;健康檢查 `cairn health`。
4. 密鑰載入規則:環境變數檔權限 0600,附 `.env.example`,`.gitignore` 排除真實檔案。

**測試/驗收:** 還原演練在乾淨環境通過;以測試掃描日誌,不含密鑰;服務不可用時 `cairn health` 回傳非零。

---

## 附錄 A — 需要使用者提供或決定的事項

| 項目 | 何時需要 | 說明 |
|------|----------|------|
| 金額單位慣例 | 已決定 | `TWD` 整數(千元/百萬元於 parser 邊界換算) |
| Object Storage | T-004 前 | 開發用 MinIO(docker compose)即可;正式環境由使用者決定 |
| Golden 數值 | T-009 | 由使用者從官方財報抄錄,Agent 不得代填 |
| 網路出口 | T-005/T-006 | 若執行環境無法連官方站台,該來源標為 UNAVAILABLE 並依來源鏈降級,記錄於 known_gaps,不停工;所有來源皆不可用時以 `INSUFFICIENT_DATA` 繼續;不得繞過站台限制 |
| 資料來源條款疑慮 | T-005/T-006 | 任何條款不明或禁止自動化,先回報 |

## 附錄 B — Phase 0 總驗收清單

- [ ] T-001 migrations 可重複執行,schema 與規格一致
- [ ] T-002 append-only 與 hash chain 驗證通過,竄改可被偵測
- [ ] T-003 無任何不帶 `as_of` 的讀取路徑
- [ ] T-004 假 provider 端到端通過,Gateway 外無直接網路請求
- [ ] T-005 TWSE/TPEx 資料可入庫,`docs/data_sources/twse_tpex.md` 完成
- [ ] T-006 MOPS 與手動匯入可用,格式變更可攔截,`docs/data_sources/mops.md` 完成
- [ ] T-007 單季還原、單位、合併/個體、民國年、重編皆有測試
- [ ] T-008 指標比對通過,輸出含 `input_claim_ids`
- [ ] T-009 golden dataset 由使用者填寫並全數通過(誤差 0)
- [ ] T-010 重編與重播測試通過,前視違規 = 0
- [ ] T-011 備份還原演練通過、日誌無密鑰、`cairn health` 正常運作
- [ ] 不變條件 1、2、5 的測試通過
- [ ] `docs/conventions.md`、`docs/known_gaps.md` 已建立
- [ ] `make check` 全綠

## 附錄 C — 遇到下列情況時請停下並回報,不要自行決定
1. 規格之間互相矛盾,或規格與實際資料來源的現實不符
2. (已調整)單一來源無法連線或條款不明確:標 UNAVAILABLE、降級、記錄缺口,**不停工**;僅當某資料為任務驗收所必需、且來源鏈全部不可用時才回報
3. 需要引入規格未列出的新依賴、新服務或新資料來源
4. 需要偏離「不可變、強制 as_of、數字須可追溯且標示來源等級」三項核心原則
