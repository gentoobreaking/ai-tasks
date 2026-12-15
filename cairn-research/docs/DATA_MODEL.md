# DATA_MODEL.md — Evidence / Claim / Thesis Schema (v0.1)

## 1. 資料流

```
Source → Evidence(原始快照) → Claim(原子主張) → Thesis(假設) → Research Version(研究版本)
```

## 2. 時間模型(Bitemporal)

每筆 Evidence / Claim 具備三種時間,**不可混用**:

| 欄位 | 意義 |
|------|------|
| `period_start`, `period_end` | 資料所屬期間(事件時間),如 2026Q3 |
| `published_at` | 來源公開時間 |
| `retrieved_at` | 系統取得時間 |

### as_of 查詢規則(強制)
- 所有讀取 API **必須**帶 `as_of`(timestamptz),不得有預設「現在」的隱式行為。
- 重播(replay)語意:只回傳 `published_at <= as_of` 的資料;重編資料以 `supersedes` 鏈取 `published_at <= as_of` 中最新者。
- 即時語意:`as_of = now()`,同時要求 `retrieved_at <= as_of`。
- 驗證器檢查每個 Research Version 引用的所有 Claim 皆滿足其 `as_of`。

## 3. Schema(PostgreSQL)

```sql
CREATE TYPE source_tier AS ENUM ('T0','T1','TD','T2','T3');  -- TD=開放資料(降級來源),見 DATA_SOURCES_SPEC §2
CREATE TYPE claim_status AS ENUM ('PROPOSED','VERIFIED','REJECTED','SUPERSEDED','INSUFFICIENT_DATA');
CREATE TYPE extraction_method AS ENUM ('parser','llm','manual');

CREATE TABLE source (
  source_id        text PRIMARY KEY,           -- e.g. 'twse_openapi', 'mops_financials'
  name             text NOT NULL,
  tier             source_tier NOT NULL,
  is_official      boolean NOT NULL,
  update_frequency text,
  history_range    text,
  license_note     text,
  rate_limit_note  text
);

CREATE TABLE evidence (
  evidence_id      uuid PRIMARY KEY,
  source_id        text NOT NULL REFERENCES source,
  source_url       text NOT NULL,
  source_type      text NOT NULL,              -- financial_statement | monthly_revenue | filing | news | transcript | price ...
  symbol           text,                       -- e.g. '2330'
  period_start     date,
  period_end       date,
  published_at     timestamptz NOT NULL,
  retrieved_at     timestamptz NOT NULL,
  content_hash     text NOT NULL,              -- sha256 of raw snapshot
  snapshot_uri     text,                       -- object storage path;snapshot_policy=derived_only 時為 NULL(見 DATA_SOURCES_SPEC §3.6)
  supersedes       uuid REFERENCES evidence,   -- 重編/更正
  untrusted_flags  text[] DEFAULT '{}',        -- 例如 'possible_prompt_injection'
  meta             jsonb NOT NULL DEFAULT '{}',-- served_by, fallback_depth, published_at_estimated 等
  CHECK (retrieved_at >= published_at - interval '1 day')
);
CREATE UNIQUE INDEX ON evidence (source_id, source_url, content_hash);

CREATE TABLE claim (
  claim_id          uuid PRIMARY KEY,
  evidence_id       uuid NOT NULL REFERENCES evidence,
  symbol            text NOT NULL,
  metric            text NOT NULL,             -- 受控詞彙,見 §4
  period_start      date,
  period_end        date,
  value_num         numeric,                   -- 數值型 claim
  value_text        text,                      -- 定性 claim
  unit              text,                      -- 'TWD'(整數,全專案統一) | 'percent' | 'ratio' ...
  basis             jsonb DEFAULT '{}',        -- {"cumulative":false,"consolidated":true,"adjusted":true}
  span_ref          jsonb NOT NULL,            -- {"page":12,"offset":[340,412],"quote_hash":"..."} 或 parser 欄位路徑
  extraction_method extraction_method NOT NULL,
  status            claim_status NOT NULL DEFAULT 'PROPOSED',
  validator_report  jsonb,
  proposed_by       text NOT NULL,             -- agent/role/run id
  created_at        timestamptz NOT NULL DEFAULT now()
);
-- 數值型 claim 必須有 value_num 與 unit;定性 claim 必須有 value_text
ALTER TABLE claim ADD CONSTRAINT claim_value_chk CHECK (
  (value_num IS NOT NULL AND unit IS NOT NULL) OR value_text IS NOT NULL
);

CREATE TABLE thesis (
  thesis_id    uuid PRIMARY KEY,
  symbol       text NOT NULL,
  statement    text NOT NULL,
  kind         text NOT NULL CHECK (kind IN ('driver','risk','valuation','competition')),
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TYPE thesis_state AS ENUM ('UNVERIFIED','UNDER_REVIEW','SUPPORTED','CHALLENGED','INVALIDATED');
CREATE TYPE confidence AS ENUM ('LOW','MEDIUM','HIGH');

CREATE TABLE thesis_version (
  thesis_id        uuid NOT NULL REFERENCES thesis,
  version          int  NOT NULL,
  state            thesis_state NOT NULL,
  confidence       confidence NOT NULL,        -- 由規則計算,見 §5
  validation_conditions   jsonb NOT NULL,      -- 量化驗證條件
  invalidation_conditions jsonb NOT NULL,      -- 量化失效條件
  as_of            timestamptz NOT NULL,
  reassessed_at    timestamptz NOT NULL,
  change_reason    text NOT NULL,
  prev_hash        text,                       -- hash chain
  row_hash         text NOT NULL,
  PRIMARY KEY (thesis_id, version)
);

CREATE TABLE thesis_claim_link (
  thesis_id  uuid NOT NULL,
  version    int  NOT NULL,
  claim_id   uuid NOT NULL REFERENCES claim,
  stance     text NOT NULL CHECK (stance IN ('supports','contradicts','context')),
  PRIMARY KEY (thesis_id, version, claim_id),
  FOREIGN KEY (thesis_id, version) REFERENCES thesis_version
);

CREATE TABLE contradiction (
  contradiction_id uuid PRIMARY KEY,
  claim_a uuid NOT NULL REFERENCES claim,
  claim_b uuid NOT NULL REFERENCES claim,
  detected_by text NOT NULL,                   -- 'rule' | 'llm'
  cause text CHECK (cause IN ('definition','period','source_error','restatement','real_divergence','unknown')),
  status text NOT NULL CHECK (status IN ('OPEN','RESOLVED','ACCEPTED_UNRESOLVED')),
  resolution_note text,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE research_task (
  task_id        uuid PRIMARY KEY,
  symbol         text NOT NULL,
  priority       text NOT NULL CHECK (priority IN ('P0','P1','P2','P3')),
  trigger        text NOT NULL,                -- scheduled | event | hypothesis | anomaly_rule:<id>
  question       text NOT NULL,
  spec           jsonb NOT NULL,               -- required_evidence, actions, completion_criteria
  dedup_key      text NOT NULL,
  budget         jsonb NOT NULL,               -- {"tokens":..,"searches":..,"wall_seconds":..}
  status         text NOT NULL,                -- QUEUED|RUNNING|VALIDATING|DONE|FAILED|ABANDONED
  as_of          timestamptz NOT NULL,
  created_at     timestamptz NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ON research_task (dedup_key) WHERE status IN ('QUEUED','RUNNING','VALIDATING');

CREATE TABLE research_version (
  symbol       text NOT NULL,
  version      int  NOT NULL,
  as_of        timestamptz NOT NULL,
  memo_uri     text NOT NULL,
  thesis_snapshot jsonb NOT NULL,              -- 當時所有 thesis_version 指標
  diff_from_prev  jsonb,
  valuation    jsonb,                          -- Metrics Engine 輸出,含假設參數
  prev_hash    text,
  row_hash     text NOT NULL,
  PRIMARY KEY (symbol, version)
);

CREATE TABLE prediction (
  prediction_id uuid PRIMARY KEY,
  symbol        text NOT NULL,
  research_version int NOT NULL,
  target_metric text NOT NULL,                 -- e.g. 'EPS_FY2027', 'price_change_90d'
  forecast      jsonb NOT NULL,                -- 點估與區間
  horizon_end   date NOT NULL,
  registered_at timestamptz NOT NULL DEFAULT now(),
  data_snapshot_uri text NOT NULL,             -- 當時資料快照
  realized      jsonb,
  scored_at     timestamptz
);

CREATE TABLE audit_log (
  log_id bigserial PRIMARY KEY,
  ts timestamptz NOT NULL DEFAULT now(),
  trace_id uuid NOT NULL,
  actor text NOT NULL,
  action text NOT NULL,
  detail jsonb NOT NULL
);
```

### Append-only 強制
- `evidence`、`claim`(除 `status`、`validator_report` 由 Validator 角色更新外)、`thesis_version`、`research_version`、`prediction`(除結算欄位)皆以 trigger 禁止 UPDATE/DELETE。
- `thesis_version` 與 `research_version` 以 `prev_hash` / `row_hash` 形成雜湊鏈,啟動時檢查完整性。

## 4. Claim `metric` 受控詞彙(初版)

財務(金額一律以 TWD 整數存放,單位標記於 `unit`):`revenue_monthly`, `revenue_quarterly_single`, `gross_margin`, `operating_margin`, `net_income`, `eps`, `roe`, `free_cash_flow`, `operating_cash_flow`, `accounts_receivable`, `inventory`, `capex`, `ar_days`, `inventory_days`
估值:`pe`, `pb`, `dividend_yield`
市場:`close_adj`, `volume`, `institutional_net_buy`, `margin_balance`
定性:`mgmt_guidance`, `capacity_statement`, `customer_demand_statement`, `competitor_progress`, `policy_event`, `risk_event`

新增 metric 須走 schema 變更,不得由 LLM 自由創造。

## 5. Thesis 狀態機與信心規則

```
UNVERIFIED ──開始蒐證──▶ UNDER_REVIEW
UNDER_REVIEW ──達成 validation_conditions──▶ SUPPORTED
UNDER_REVIEW ──出現未解決矛盾/反證──▶ CHALLENGED
SUPPORTED ──出現反證或矛盾──▶ CHALLENGED
CHALLENGED ──反證被駁回/解決──▶ SUPPORTED 或 UNDER_REVIEW
任一 ──觸發 invalidation_conditions──▶ INVALIDATED(終態,需新 Thesis 取代)
```

- 所有轉換由 Thesis FSM(程式)依規則執行;LLM 只能提交「轉換提案 + 引用 Claim」。
- **P0 事件導致的轉換進入 `INVALIDATED` 或 `SUPPORTED→CHALLENGED` 需人工確認**(Gate)。
- `validation_conditions` / `invalidation_conditions` 必須量化,例:

```json
{"all_of":[{"metric":"gross_margin","op":">=","value":0.55,"periods":2,"basis":"single_quarter"}]}
```

### 信心等級(規則,不由 LLM 自評)
- **HIGH**:≥2 個獨立來源的 VERIFIED 支持 Claim,其中 ≥1 來自 T0/T1;已完成反證回合;無 OPEN 矛盾
- **MEDIUM**:≥1 個 T0/T1 的 VERIFIED 支持 Claim;**或**≥2 個獨立 TD 叢集的 VERIFIED 支持 Claim 且交叉驗證一致 [暫定];已完成反證回合
- 僅有單一 TD 來源者為 LOW
- **LOW**:其餘

## 6. 不變條件(Invariants,供測試)

1. 任何 VERIFIED 數值 Claim 的 `evidence.source_id` tier ∈ {T0,T1,TD};tier 為 TD 者 `basis.data_grade='open_data'`。
2. 任何 Research Version 引用的 Claim,其 `evidence.published_at <= research_version.as_of`。
3. Memo 中每一個數字都能對應到一個 VERIFIED Claim 或 Metrics Engine 輸出(含輸入 Claim 清單)。
4. 同一 `(symbol, metric, period, basis)` 的 VERIFIED Claim 若數值差異超過容差且無 `supersedes`,必須存在 contradiction 記錄。
5. `thesis_version` 雜湊鏈完整。
6. 任何 Thesis 狀態變更都有 `change_reason` 與至少一筆 `thesis_claim_link`。

## 7. 全表索引與 migration 規則

本文件 §3 只定義最初的資料表;其後各階段新增的表分散在各文件。下表是**全表索引**(新增表時須同步更新)。**migration 檔案是 schema 的單一真相;文件只固定檔名,序號依合併順序由 runner 分配。**

| 表 | 階段 | 定義位置 |
|----|------|----------|
| source、evidence、claim、thesis、thesis_version、thesis_claim_link、contradiction、research_task、research_version、prediction、audit_log | Phase 0 | 本文件 §3 |
| instrument、etf_profile、trading_calendar、watchlist_entry | Phase 0 | SCOPE_v0.2 §3.1、PHASE0 T-001 |
| data_gap(欄位於實作時定義並回寫)、source_attempt(寫入 audit_log,無獨立表) | Phase 0 | DATA_SOURCES_SPEC §3.6、PHASE0 T-004 |
| llm_call、text_artifact | Phase 1 | PHASE1 §0.2 |
| evidence_flag | Phase 1 | PHASE1 T-104 |
| gate_request、run_state、run_log、valuation_assumption_set、thesis_proposal | Phase 2 | PHASE2 §0.1 |
| evidence_cluster | Phase 2 | PHASE2 T-209 |
| signal、task_event、explanation_candidate;research_task 增欄 | Phase 3 | PHASE3 §0.2 |
| research_task 租約欄位(lease_owner、lease_expires_at、attempts、max_attempts、contract_version) | Phase 3 | CONTROL_PLANE_CONTRACT §3 |
| briefing、market_context | M2、M5 | SCOPE_v0.2 §8.5、§4 |
| quant_hypothesis(欄位於實作時定義並回寫) | M9 | SCOPE_v0.2 §9 |

補充:
- stance 的前向追蹤使用既有 `prediction` 表(`target_metric='stance:<symbol>'`),見 SCOPE_v0.2 §8.4。
- **Phase 0 已固定的 migration:** `0001_init_types`、`0002_core_tables`、`0003_thesis_tables`、`0004_ops_tables`、`0005_seed_sources`、`0006_append_only`、`0007_seed_instruments`;其後依合併順序分配序號。
- 名詞與「缺資料」狀態對照見 GLOSSARY.md。
