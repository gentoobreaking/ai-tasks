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
CREATE TYPE source_tier AS ENUM ('T0','T1','T2','T3');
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
  snapshot_uri     text NOT NULL,              -- object storage path
  supersedes       uuid REFERENCES evidence,   -- 重編/更正
  untrusted_flags  text[] DEFAULT '{}',        -- 例如 'possible_prompt_injection'
  effective_tier   source_tier,                -- 手動匯入升級用(T-006);NULL 表示以 source.tier 為準
  meta             jsonb NOT NULL DEFAULT '{}' -- 手動匯入:T-006 original_source/importer/imported_at/file_sha256
  -- CHECK (retrieved_at >= published_at - interval '1 day')  # 依 T-001 決議移出 DDL:
  -- 來源時間戳誤差會擋住合法資料;改由 Repository 層檢查並寫入 audit_log 警告(T-003)
);
CREATE UNIQUE INDEX ON evidence (source_id, source_url, content_hash);
CREATE INDEX evidence_symbol_published_at_idx ON evidence (symbol, published_at);   -- T-001 補
CREATE INDEX evidence_source_period_end_idx ON evidence (source_id, period_end);    -- T-001 補

-- T-006 手動匯入 Tier 規則：
-- 預設 source_id='manual_import' 且 effective_tier='T3'；僅當
-- (a) 提供原始檔 sha256、(b) 提供 importer/imported_at、(c) 聲明原始來源為
-- MOPS/官方並附官方 URL 時，才可標記 effective_tier='T1'（寫 audit_log）。
-- 所有 downstream（Validator 等）一律以 COALESCE(effective_tier, source.tier)
-- 判斷可信度，不得直接讀 source.tier（Repository.get_effective_tier）。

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
CREATE INDEX claim_symbol_metric_period_end_idx ON claim (symbol, metric, period_end);  -- T-001 補
CREATE INDEX claim_evidence_id_idx ON claim (evidence_id);                              -- T-001 補
CREATE INDEX claim_status_idx ON claim (status);                                        -- T-001 補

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

財務(金額一律以 TWD 整數存放,單位標記於 `unit`):`revenue_monthly`, `revenue_quarterly_single`, `gross_profit`, `operating_profit`, `gross_margin`, `operating_margin`, `net_income`, `eps`, `roe`, `free_cash_flow`, `operating_cash_flow`, `accounts_receivable`, `inventory`, `capex`, `total_equity`, `ar_days`, `inventory_days`
（T-007 擴展 2026-11-23：`gross_profit`/`operating_profit`/`total_equity` 為 T-008 指標（毛利率/營業利益率/ROE/PB）所需的原始 Claim 值；單季/時點口徑由 T-007 parser 產出,比率由 T-008 計算,職責不重疊）
估值:`pe`, `pb`, `dividend_yield`
市場:`close_raw`, `close_adj`, `volume`, `institutional_net_buy`, `margin_balance`
（`close_raw`：Phase 0 未還權之收盤價；除權息還原後為 `close_adj`，見 T-005/T-008）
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
- **MEDIUM**:≥1 個 T0/T1 的 VERIFIED 支持 Claim;已完成反證回合
- **LOW**:其餘

## 6. 不變條件(Invariants,供測試)

1. 任何 VERIFIED 數值 Claim 的 `evidence.source_id` tier ∈ {T0,T1}。
2. 任何 Research Version 引用的 Claim,其 `evidence.published_at <= research_version.as_of`。
3. Memo 中每一個數字都能對應到一個 VERIFIED Claim 或 Metrics Engine 輸出(含輸入 Claim 清單)。
4. 同一 `(symbol, metric, period, basis)` 的 VERIFIED Claim 若數值差異超過容差且無 `supersedes`,必須存在 contradiction 記錄。
5. `thesis_version` 雜湊鏈完整。
6. 任何 Thesis 狀態變更都有 `change_reason` 與至少一筆 `thesis_claim_link`。
