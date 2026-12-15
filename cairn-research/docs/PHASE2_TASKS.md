# PHASE2_TASKS.md — Phase 2 實作指令:持續性研究記憶

版本:v0.1(**初版,實作中修正**)　範圍:T-201 ~ T-208
前置:Phase 1 驗收完成。全域規則沿用 PHASE0_TASKS.md §0 與 PHASE1_TASKS.md §0.1。

## 0. Phase 2 目標
Agent 隔天繼續研究時**不重頭開始、不無聲覆蓋舊結論**:有帳本的假設、版本化的研究、可重播的歷史視角、獨立的審查。

### 0.1 新增 migrations
- `<序號>_gate_request.sql`:`gate_request(request_id, kind, thesis_id, from_version, proposed_state, reason, payload jsonb, status[PENDING|APPROVED|REJECTED|EXPIRED], created_at, decided_at, decided_by, decision_note)`;append-only 但允許 `status/decided_*` 由 PENDING 轉出一次
- `<序號>_run_state.sql`:`run_state(symbol, last_ingest_cursor jsonb, last_run_at, last_version, updated_at)` 與 `run_log(run_id, symbol, as_of, started_at, finished_at, outcome, summary jsonb)`
- `<序號>_valuation_assumptions.sql`:`valuation_assumption_set(set_id, symbol, version, params jsonb, created_by, created_at, change_note, prev_hash, row_hash)`;append-only、hash chain
- `<序號>_thesis_proposal.sql`:`thesis_proposal(proposal_id, thesis_id?, kind[NEW|TRANSITION], payload jsonb, proposed_by, status, created_at)`
- (migration 序號依合併順序由 runner 分配,見 DATA_MODEL §7)

### 0.2 執行順序
```
T-201 → T-202 → T-203
  │       └→ T-206(估值)
  ├→ T-204 (可與 T-202 並行)
  └→ T-205 → T-207 → T-208
```

---

## T-201 Thesis FSM、條件評估器、信心規則

**目標:** 假設的狀態機由程式執行;LLM 只能「提案」。

**交付:** `engine/thesis/fsm.py`、`engine/thesis/conditions.py`、`engine/thesis/confidence.py`、`engine/thesis/proposals.py`

**指令:**
1. **條件 DSL**(`validation_conditions` / `invalidation_conditions` 的 JSON):
```json
{"all_of": [
  {"metric":"gross_margin","op":">=","value":"0.55","periods":2,"basis":{"single_quarter":true,"consolidated":true}},
  {"any_of":[ {"metric":"revenue_monthly_yoy","op":">","value":"0.10","periods":3} ]}
]}
```
   - 運算子:`> >= < <= == between`;邏輯:`all_of`/`any_of`/`not`
   - `periods`:要求最近 N 個期間皆成立(連續)
   - `value` 以字串 Decimal 表示;比較不使用 float
   - 評估器 `evaluate(cond, symbol, as_of, repo) -> EvalResult{satisfied: bool|UNKNOWN, details, input_claim_ids}`;缺資料 → `UNKNOWN`,**不得當作 false 或 true**
2. **FSM:** 實作 DATA_MODEL §5 的轉換表。`apply(proposal, as_of) -> TransitionResult`:
   - 提案包含:`thesis_id`、`to_state`、`reason`、`claim_ids`(引用)
   - 程式檢查:轉換合法;引用 Claim 皆 VERIFIED 且 `published_at <= as_of`;轉換前提(例如 → SUPPORTED 需 validation_conditions 評估為 satisfied;→ INVALIDATED 需 invalidation_conditions satisfied)
   - 不通過 → `Rejected(reason_code)`,寫 `audit_log`
3. **Gate 判定:** 依 RESEARCH_LOOP §13,屬「需人工」的轉換建立 `gate_request(PENDING)`,**狀態不變**,直到核准。Phase 2 提供 CLI:`cairn thesis gate list|approve <id>|reject <id> --note`;Bot 串接在 Phase 3 T-305。逾時(預設 72 小時)視為駁回並維持原狀態。
4. **信心等級**(依 DATA_MODEL §5,純程式):輸入為與 Thesis 版本連結的 Claim(stance=supports/contradicts)、是否完成反證回合(`counter_pass_done` 旗標)、OPEN 矛盾數。獨立來源以「不同 `source_id` 且不同發布者」計。LLM 無權指定信心。
5. **Thesis 建立:**
   - 初始假設集由使用者編輯 `theses/2330.yaml`(statement、kind、validation/invalidation 條件),以 CLI `cairn thesis seed theses/2330.yaml` 建立(版本 1,state=UNVERIFIED)
   - LLM 可提出 `NEW` 提案(寫入 `thesis_proposal`),**必須人工核准**才建立
6. 每次狀態/信心變動寫入新 `thesis_version`,`change_reason` 必填,`thesis_claim_link` 至少一筆(不變條件 6)。

**測試:** DSL 解析與評估(含 UNKNOWN 傳遞、連續期間、between、巢狀邏輯);FSM 每條合法/非法轉換;Gate 建立與逾時;信心等級邊界案例;同輸入同輸出。
**驗收:** 不變條件 6 測試通過;LLM 路徑無法直接改變狀態(僅能提案)。

---

## T-202 版本管理與 diff

**目標:** 每次有實質變化才建立新研究版本,舊版保留,可比較。

**指令:**
1. `research_version` 建立流程 `create_research_version(symbol, as_of, memo, theses, valuation)`:
   - `thesis_snapshot`:當時每個 Thesis 的 `(thesis_id, version, state, confidence)`
   - `valuation`:T-206 輸出(含全部假設參數與 `assumption_set` 版本)
   - `memo_uri`:備忘錄存 Object Storage
   - `diff_from_prev`:見下;`prev_hash/row_hash` 沿用 T-002
2. **Diff schema:**
```json
{
  "thesis_changes": [{"thesis_id":"...","from":{"state":"UNDER_REVIEW","confidence":"LOW"},"to":{"state":"SUPPORTED","confidence":"MEDIUM"},"reason":"...","claim_ids":["..."]}],
  "claims_added": ["..."], "claims_superseded": ["..."],
  "metric_changes": [{"metric":"gross_margin","period":"2026Q3","from":"0.532","to":"0.548"}],
  "valuation_changes": {"base_target_from":"...","base_target_to":"...","pct":"..."},
  "new_contradictions": ["..."], "resolved_contradictions": ["..."]
}
```
3. **何時建立新版本(「實質變化」定義,可調設定):** (a) 任一 Thesis 狀態或信心變動;(b) 新增 ≥ 1 個 VERIFIED 的 T0/T1/TD Claim 且影響已連結 Thesis;(c) 估值基礎區間變動超過閾值(預設 ±5%,≥ ±15% 另需 Gate);(d) 新增或解決矛盾。否則**不建立版本**。
4. Diff 渲染成備忘錄的「與上版差異」段落(程式渲染,數字同樣用佔位符機制)。
5. `cairn versions show <symbol> [--v N]`、`cairn versions diff <symbol> N M`。

**測試:** 版本遞增與雜湊鏈;無變化不建立版本;各類變化觸發;diff 正確性;舊版可讀且不變。
**驗收:** 不變條件 3、4 測試通過。

---

## T-203 as_of 重播與前視違規檢查

**目標:** 能以過去任一 `as_of` 重現當時的**確定性視角**,並證明沒有前視。

**範圍界定:** LLM 輸出無法逐字重現,故重播對象為「確定性管線」:Claim 可見性、Metrics、Thesis 條件評估、Anomaly 規則(Phase 3)。已發佈的歷史備忘錄以保存版本為準,不重生成。

**指令:**
1. `engine/eval/replay.py`:`replay(symbol, as_of_list) -> ReplayReport`:對每個 as_of 計算可見 Claim 集、Metrics、Thesis 條件評估結果。
2. `check_temporal(claims_or_versions, as_of)`(T-010 已有基礎):擴充至掃描**每個 research_version 引用的所有 Claim、Metrics 輸入、Thesis 連結**。
3. 每日完整性任務 `cairn integrity run`:hash chain 驗證 + 全部 research_version 的前視掃描 + 不變條件 1–6 的 SQL 檢查;結果寫 `audit_log`,失敗非零 exit。
4. 重播一致性測試:對 5 個歷史 as_of,重播結果與「當時實際保存的 thesis_snapshot 的條件評估」比對(對確定性部分一致)。

**測試/驗收:** 重播任意 as_of 前視違規 = 0;完整性任務可偵測人工植入的違規(測試用)。

---

## T-204 Adversarial Reviewer

**目標:** 以不同模型家族審查推理,找出遺漏與過度推論。

**輸入:** `MemoDraft`、其引用的 Claim 清單(含 tier 與 stance)、Thesis 提案、Metrics 摘要。
**輸出 schema:**
```json
{"issues":[{
  "type":"unsupported|overreach|missing_alternative|missing_counter|numeric_doubt|temporal_doubt|source_weak",
  "severity":"blocking|major|minor",
  "target":{"section":"summary","block_index":2},
  "claim_ids":["..."],
  "note":"自由文字",
  "needed_evidence":["metric 或查詢描述"]
}]}
```
**指令:**
1. 使用 `reviewer` role(T-101 啟動檢查已確保異質家族)。
2. 處理規則:
   - `blocking` → 備忘錄標記 `REVIEW_BLOCKED`,觸發**一次**修訂(Synthesizer 帶 issues 重產 draft);仍有 blocking → 發佈時於文首列出未解問題,且相關 Thesis 的信心上限降為 LOW
   - `major`/`minor` → 附於備忘錄「審查意見」段落
3. Reviewer 無權修改 Claim、Thesis、Metrics;其輸出只能引用既有 claim_id(程式驗證)。
4. 評測集 `eval/reviewer/`:植入 10 個缺陷草稿(未引用結論、過度推論、遺漏明顯替代解釋、使用 T2 當數值依據、引用未來資料等),計算偵測率。

**測試:** schema、處理規則、不存在的 claim_id 被丟棄。
**驗收:** 植入缺陷偵測率 ≥ 80%(live);無 blocking 漏放到發佈狀態。

---

## T-205 續跑機制與每日流程

**目標:** 隔日續跑,不重複、不覆寫。

**CLI:** `cairn run daily --symbol 2330`

**流程:**
```
1 讀 run_state(cursor)
2 Gateway 增量取得新 Evidence(僅 cursor 之後)
3 parse → validate → 新 Claim 狀態更新
4 若無新的 VERIFIED Claim → 記錄 run_log(outcome=NOOP),結束(不呼叫任何 LLM)
5 評估全部 Thesis 條件 → 產生轉換提案(程式)
6 若有提案或需要補充研究 → 觸發 run_role(受預算限制)→ Reviewer → Synthesizer
7 FSM apply / Gate
8 依 T-202 判定是否建立新版本
9 更新 run_state
```
**指令:**
1. 冪等:以 `(symbol, as_of_bucket, input_hash)` 為 run key;重複執行不產生重複版本或重複 LLM 呼叫。
2. 中斷恢復:每步驟後更新 `run_log.summary`;重新啟動從未完成步驟繼續。
3. 不重複研究:已 DONE 的 research_task(Phase 3)與已處理的 Evidence 不再處理。
4. `NOOP` 路徑不得呼叫 LLM(以測試中 FakeLLM 呼叫計數 = 0 斷言)。

**測試:** NOOP、增量、冪等、中斷恢復、重複執行。
**驗收:** 連續兩天(以合成資料模擬)執行:第二天沒有新證據 → 無新版本、無 LLM 呼叫;有新證據 → 新版本且舊版完整保留。

---

## T-206 估值情境模組(確定性)

**目標:** 合理價值/買進區間由程式從明確假設計算,不由 LLM 估算。

**指令:**
1. **假設集** `valuation_assumption_set`:由使用者以 YAML 維護(`valuations/2330.yaml`),CLI 匯入形成新版本(hash chain):
```yaml
symbol: "2330"
scenarios:
  bear: {eps_growth: "-0.05", pe: {basis: "percentile", value: 20}}
  base: {eps_growth: "0.12",  pe: {basis: "percentile", value: 50}}
  bull: {eps_growth: "0.25",  pe: {basis: "percentile", value: 80}}
eps_base: {source: "ttm_eps", as_of_rule: "latest_verified"}
pe_history_window_years: 5
margin_of_safety: "0.15"
```
2. 計算:以 TTM EPS(由已驗證單季 EPS 加總,缺任一季 → `INSUFFICIENT_DATA`)× (1+成長) × 歷史本益比百分位 → 各情境價值;價格區間 = 情境價值 ×(1 ± 安全邊際)的規則寫入 docs。
3. 輸出含:所有參數、輸入 Claim ID、使用的 assumption_set 版本;寫入 `research_version.valuation`。
4. LLM 可提出「假設建議」(`thesis_proposal` 類型),**須人工修改 YAML 匯入才生效**。
5. 敏感度表(EPS 成長 × PE)由程式產生。

**測試:** 手算案例、缺資料、百分位計算、版本鏈、參數變更造成估值變更並可在 diff 看到。
**驗收:** 估值區間變動超過 ±15% 時建立 Gate(接 T-201)。

---

## T-207 Thesis 穩定性測試套件

**目標:** 證明「沒有合理理由不會改變觀點」。

**測試:**
1. 同資料同設定連跑兩次:狀態/信心/版本不變
2. 加入與所有 Thesis 無關的 Evidence:Thesis 全無變動
3. 加入僅 T3 來源的支持性 Claim:信心不提升
4. 加入一個 T0 反證 Claim:相關 Thesis 轉為 CHALLENGED(或依條件),且產生 diff
5. 反證被標記為 REJECTED 後:狀態不應因該反證而改變
6. LLM 輸出改為任意內容(以 FakeLLM 隨機化):FSM 結果仍只取決於程式規則與引用 Claim

**驗收:** 全數通過;「無新證據時 Thesis 狀態變動 = 0」。

---

## T-208 Phase 2 整合評測與文件

**指令:**
1. 以 2330 合成資料模擬 10 個連續交易日(含:一次財報重編、一次反證、一次估值假設變更),自動化執行 `daily`,輸出時間軸報告。
2. 更新 `docs/known_gaps.md`、本文件未決問題。

**Phase 2 總驗收:**
- [ ] 隔日續跑不重複、不覆寫(版本 vN+1,vN 保留)
- [ ] 重播任一 as_of,前視違規 = 0
- [ ] 無新證據時 Thesis 狀態變動 = 0
- [ ] 不變條件 3、4、6 測試通過;完整性任務可偵測植入違規
- [ ] Reviewer 植入缺陷偵測率 ≥ 80%
- [ ] 估值假設全部有版本、可追溯

---

## 附錄:Phase 2 未決問題
1. 「獨立來源」的判定(不同 source_id 是否足夠,或需判定轉載)。
2. 條件 DSL 是否需要支援「相對變化」(例如較前期變動 ≥ X pp)。
3. 初始 Thesis 集合內容(由使用者提供 2330 的 5~8 個假設)。
4. 實質變化閾值是否合適,需以實際運行資料調整。
5. Gate 逾時時間與提醒頻率。

---

## 決議記錄(2026-11-22,與使用者確認)

| 原未決# | 決議 |
|---------|------|
| 1 獨立來源定義 | **採「發布者網域 + 轉載偵測(內容相似度)」**,新增任務 T-209(見下) |
| 2 DSL 相對變化 | 預設:本期不支援,需要時再擴充(實作中視 Thesis 需求調整) |
| 3 初始 Thesis | **由起草者提供候選 `theses_2330_DRAFT.yaml`,使用者審閱修改後核可**;T-201 須新增 `condition_mode: manual` 支援(定性假設,所有狀態變更需 Gate) |
| 4 實質變化閾值 | 採預設(±5% 建版本、±15% 需 Gate),實作中依運行資料調整 |
| 5 Gate 逾時 | **72 小時逾時,24/48 小時提醒**,逾時視為駁回並維持原狀態 |

### T-201 補充:`condition_mode`
- `auto`:依 validation/invalidation 條件評估(既有設計)
- `manual`:條件為 null;程式**不自動轉換**狀態,任何轉換提案一律建立 `gate_request`,核准後才套用;仍需引用 Claim 與 `change_reason`
- 衍生 Metrics:`theses_2330_DRAFT.yaml` 使用的 `revenue_monthly_yoy`、`ocf_to_net_income`、`capex_to_revenue`、`fcf_ttm`、`pe_percentile_5y` 等須在 Metrics registry 註冊(T-008/T-206 補齊),未註冊者評估為 `UNKNOWN`

### T-209 來源獨立性與轉載偵測(新增)

**目標:** 信心等級中的「獨立來源數」以**證據叢集**計算,避免同一來源被轉載多次而灌水。

**指令:**
1. 新增 `evidence_cluster(cluster_id, evidence_id, method, similarity, created_at)`(append-only,衍生資料);migration 編號採實作時下一個可用編號。
2. 叢集規則(任一成立即歸同叢集):
   - 同一發布者網域(`domain_tiers.yaml` 正規化後)
   - 文字相似度 ≥ θ:文字以 NFKC 正規化、去除站台樣板後,取字元 5-gram shingles,以 MinHash/SimHash 計算相似度 [暫定 θ=0.8,待評測調整]
   - 明確的轉載標記(如標題或首段註明轉載自某來源)→ 歸入被轉載者所在叢集
3. T0/T1 官方文件各自獨立成叢集(不與媒體合併)。
4. `confidence.py`(T-201)的「獨立來源」改為不同叢集數。
5. 評測集:≥ 10 組植入轉載/改寫(含完全轉載、標題改寫、節錄、翻譯不處理並標記為已知限制)與 ≥ 10 個非轉載的相似主題文章(負例)。

**測試/驗收:** 植入集上 precision 與 recall 皆 ≥ 90%;θ 與樣板處理規則寫入 `docs/known_gaps.md`;翻譯與語意層改寫的轉載偵測列為已知限制。
