# PHASE3_TASKS.md — Phase 3 實作指令:自主研究

版本:v0.1(**初版,多處為暫定設計,實作中必須依實測修正**)　範圍:T-301 ~ T-307
前置:Phase 2 驗收完成。全域規則沿用 PHASE0_TASKS.md §0、PHASE1_TASKS.md §0.1。
標記:`[暫定]` = 數值/選擇需實測校準;`[待決]` = 需人工決定。
名詞:任務層的「候選解釋」(`explanation_candidate`)不同於 Thesis(長期假設帳本),見 GLOSSARY.md。

## 0. Phase 3 目標與架構決策

**目標:** 系統能自己發現異常 → 提出可驗證的研究問題 → 在預算內蒐證與找反證 → 提案更新假設,全程可稽核且不失控。

### 0.1 Control Plane(TypeScript)與 Python 的分工 [暫定](介面契約見 CONTROL_PLANE_CONTRACT.md;TS 專案於本 Phase 開始時才建立)
- **Control Plane(TS):** 排程、任務佇列所有權、預算硬上限、Human Gate 與 Bot、稽核匯總、對 worker 的啟停。
- **Python Research Engine worker:** 以 `cairn worker` 執行,從 PostgreSQL 佇列領取任務(`FOR UPDATE SKIP LOCKED`),在預算內執行,更新狀態。
- **通訊方式:** 透過 PostgreSQL(任務表、`task_event` 事件表)與 worker 的 stdout JSON 事件;不建立額外 RPC 服務。
- **預算雙層強制:** (1) worker 內 `BudgetGuard` 每次 LLM/工具呼叫前檢查;(2) Control Plane 以 `wall_seconds` 逾時終止 worker 並以 `llm_call` 表彙總 token/費用強制每日上限。

### 0.2 新增 migrations
- `<序號>_signal.sql`:`signal(signal_id, rule_id, symbol, period_end, severity, data jsonb, input_claim_ids uuid[], dedup_key, as_of, created_at)`;append-only
- `<序號>_task_events.sql`:`task_event(event_id, task_id, ts, type, detail jsonb)`;`research_task` 增加 `parent_task_id`、`depth`、`signal_ids`、`cooldown_until`、`budget_used jsonb`、`abandon_reason`
- `<序號>_explanation_candidate.sql`:`explanation_candidate(candidate_id, task_id, statement, would_support jsonb, would_refute jsonb, status, created_at)`
- (沿用 Phase 2 的 `gate_request`、`thesis_proposal`)

### 0.3 執行順序
```
T-301(規則框架+R01~R10)→ T-306(校準與測試資料集)
T-302(Gap Analysis + Planner)← T-301
T-303(預算/佇列,TS)← T-302
T-304(反證+矛盾)← T-302
T-305(Gate Bot,TS)← Phase 2 gate_request
T-307(整合迴圈 + 總評測)← 全部
```

---

## T-301 規則引擎與異常規則 R01–R10

**介面:**
```python
class Rule(Protocol):
    rule_id: str
    version: str
    requires: list[str]            # 需要的 metric / source,缺資料 → 規則回傳 NOT_EVALUABLE(不是不觸發)
    def evaluate(self, ctx: RuleContext) -> list[Signal]
# RuleContext: symbol, as_of, repo(唯讀,強制 as_of), config(rules.yaml 的該規則設定)
Signal = {rule_id, symbol, period_end, severity(P0..P3), data{指標值與閾值}, input_claim_ids, dedup_key}
```
**共通規則:**
- 規則為純函式、只讀 Repository;所有數值以 Decimal;結果必須含 `input_claim_ids`
- `NOT_EVALUABLE` 與「未觸發」明確區分並記錄(資料缺口也是資訊)
- 閾值全在 `rules.yaml`(版本化,變更需 Gate:RESEARCH_LOOP §13),每條規則附單元測試(觸發/不觸發/邊界/缺資料)
- `dedup_key = rule_id + symbol + period_end + (規則特定鍵)`

**規則精確定義 [暫定:閾值待 T-306 校準]:**

| ID | 定義 | 需要資料 | 預設閾值 | 預設嚴重度 |
|----|------|----------|----------|-----------|
| R01 | `AR_yoy − Rev_yoy > θ`(AR=期末應收帳款,Rev=單季營收,皆同期 YoY) | 單季營收、應收帳款(≥5 季) | θ=0.10 | P1 |
| R02 | 存貨 YoY > 單季營收 YoY 且存貨天數連 2 季上升 | 存貨、營收、營業成本 | 連續季數=2 | P1 |
| R03 | 單季毛利率與前一季差 `|Δ| ≥ θ`,或連 N 季同向 | 單季毛利率(≥3 季) | θ=0.015、N=2 | P1 |
| R04 | 營業現金流/淨利 `< θ` 連 N 季 | 單季營業現金流(由累計還原)、淨利 | θ=0.7、N=2 | P1 |
| R05 | 月營收 YoY 由正轉負;或連 3 月 MoM 同向且累計幅度 ≥ θ | 月營收(≥15 個月) | θ=0.10 | P1 |
| R06 | Capex/營收 與近 8 季均值差 > k×標準差 | 單季 capex、營收(≥8 季) | k=1 | P2 |
| R07 | 外資(或三大法人合計)淨買賣超連 N 日同向,且成交量 > 20 日均量 × m | 法人買賣(T-108)、量 | N=5、m=1.5 | P2 |
| R08 | 收盤相對 60 日均線偏離 > k×標準差 | 還原收盤價(缺 → NOT_EVALUABLE) | k=2 | P3 |
| R09 | 重大訊息分類命中 `announcement_categories.yaml` 中的類別 | T-109 分類 Claim | 依類別設定 | P0/P1 |
| R10 | 同 `(metric, period)` 的 T2 提案 Claim 與 VERIFIED T0 Claim 差異 > 容差 | T2 Claim(PROPOSED)、T0 Claim | 比率 1% | P1 |

**R09 類別與嚴重度 [待決]:** 初始清單由使用者核可(建議 P0:減資、重大訂單取消、財測大幅下修、重大訴訟、經營權變動;P1:現金增資、處分/取得重大資產、背書保證異常)。
**R10 說明:** 此規則的目的就是比對「未驗證的第二方說法」與官方數字,故允許讀取 PROPOSED 的 T2 Claim;命中即表示 T2 來源可能有誤或定義不同,Signal 帶 cause 提示(`definition|period|source_error|unknown` 由 T-304 的分類器判定)。

**測試:** 每規則 ≥ 5 案例;`NOT_EVALUABLE` 路徑;dedup_key 穩定性;閾值覆寫。
**驗收:** 以 T-306 植入異常資料集,規則召回率 100%。

---

## T-302 Gap Analysis 與 Planner

### A. Gap Analysis(確定性)`engine/planner/gaps.py`
輸出 `Gap` 物件:
| 類型 | 判定 |
|------|------|
| `THESIS_NO_EVIDENCE` | Thesis 沒有任何 supports Claim,或僅 PROPOSED/T3 |
| `THESIS_STALE` | Thesis 最近重評距今 > 該類型期望週期(`staleness.yaml`) |
| `DATA_STALE` | 某 metric 最新資料期間落後於預期公告週期(月營收 > 45 天、季報 > 90 天等)[暫定] |
| `OPEN_CONTRADICTION` | contradiction.status=OPEN |
| `ABANDONED_TASK` | 近 30 天 ABANDONED 且原因為預算耗盡 |
| `COUNTER_PASS_MISSING` | Thesis 有提案但未完成反證回合 |

### B. Planner(LLM)
**輸入:** `signals[]`、`gaps[]`、相關 Thesis(狀態/條件/連結 Claim 摘要)、近期已完成任務標題(避免重複)。
**輸出 schema:**
```json
{"tasks":[{
  "signal_refs": ["<signal_id>"],
  "gap_refs": ["<gap_id>"],
  "question": "應收帳款成長是否高於營收成長?是否代表收款週期拉長?",
  "explanations": [{
    "statement": "收款週期拉長",
    "would_support": ["ar_days 連續上升", "營運現金流/淨利下降"],
    "would_refute": ["應收集中於單一季出貨高峰", "期後回款正常"]
  }],
  "required_evidence": ["revenue_quarterly_single","accounts_receivable","operating_cash_flow","ar_days"],
  "research_actions": ["collect_historical_data","calculate_growth_rates","search_management_explanations","find_counter_evidence"],
  "rationale": "自由文字"
}]}
```
**程式後處理(Planner 無權決定的部分):**
1. `research_actions` 必須屬固定列舉(每個對應工具集:`collect_historical_data|calculate_growth_rates|compare_industry_peers|search_management_explanations|search_news|find_counter_evidence|check_filings|check_flows`);未知值丟棄。
2. `required_evidence` 必須屬受控詞彙。
3. **優先級由程式指派:** 取關聯 Signal 的最高嚴重度;無 Signal 的 Gap 依類型表(`OPEN_CONTRADICTION`→P1、`THESIS_NO_EVIDENCE`→P2、其餘 P3)。Planner 不得變更。
4. **`dedup_key` 由程式計算:** `hash(symbol + sorted(signal.dedup_key) + sorted(gap 類型與目標) )`;冷卻期(預設 7 天)內同 key 不建立,除非出現新的 VERIFIED Claim 於相關 metric。
5. 排序分數 [暫定,**修正 RESEARCH_LOOP §4 的乘積公式**,避免任一項為 0 時整體為 0]:
   `score = 0.40×impact + 0.35×uncertainty + 0.25×staleness`
   - impact ∈ [0,1]:關聯 Thesis 權重和(`thesis_weights.yaml` 依 kind)正規化
   - uncertainty:關聯 Thesis 的信心 LOW=1.0、MEDIUM=0.6、HIGH=0.2;UNVERIFIED 視為 1.0
   - staleness = min(資料年齡/預期週期, 3)/3
   同優先級內以 score 排序;權重係數由 T-306 檢視後調整,並更新 RESEARCH_LOOP.md。
6. 預算依優先級與任務類型從 `budgets.yaml` 配置(P0 較高)。
7. 一次 Planner 呼叫最多產生 N 個任務(預設 5);超出者依 score 截斷。
8. 建立 `research_task`(status=QUEUED)與 `explanation_candidate` 紀錄;`task_event` 記錄來源 Signal/Gap。

**測試(FakeLLM):** 各 Gap 判定;列舉外動作被丟棄;優先級不受 LLM 影響;dedup 與冷卻期;截斷;分數計算。
**驗收:** 人工評分(見 T-306 評分表)通過。

---

## T-303 預算、佇列與停止條件(Control Plane TS + Python worker)

**TS 側(`/control-plane/`):**
1. 排程器:`daily`(收盤後)、`weekly`、事件觸發(新 Evidence 進入且 R09 命中);排程設定檔版本化。
2. 任務佇列管理:優先級排序(P0 > P1 > P2 > P3,同級依 score)、併發上限(預設 1~2 個 worker)、每日上限(`daily_cap`:tokens、tasks、費用)。
3. 預算硬上限:worker 啟動時帶入任務預算(`budget` JSON);Control Plane 監控 `llm_call` 與 `audit_log`(searches/fetches 計數),超限或 `wall_seconds` 逾時 → 終止 worker,任務標 `ABANDONED`(`abandon_reason='budget_exceeded|timeout'`)並寫 `task_event`。
4. 每日預算耗盡 → 停止領取任務(P0 例外額度:每日保留 20% 給 P0)[暫定]。
5. 費用警示:達日上限 80% 推播(經 T-305 通道)。

**Python 側:**
1. `engine/worker/budget.py`:`BudgetGuard`(沿用 T-101 `BudgetHandle`),涵蓋 tokens、searches、fetches、steps、wall_seconds、depth、children;每次呼叫前檢查。
2. 停止條件(任一成立即停):預算耗盡、`completion_criteria` 達成、**連續 2 輪無新增 VERIFIED Claim**、`depth ≥ max_depth`(預設 3)。
3. 衍生子任務:限制 `max_children`(預設 5)與總深度;子任務繼承父任務剩餘預算的一部分(預設 ≤ 40%);子任務也走 dedup。
4. `completion_criteria` 評估器(程式):
   - `numeric_validation_passed`:任務內新 Claim 全數通過 T-103 且 V04 重算一致
   - `evidence_sources_attached`:每個 finding 至少一個 VERIFIED Claim
   - `alternative_explanations_reviewed (>=N)`:explanations 中 `status` 為 supported/refuted/undetermined 的數量 ≥ N
   - `thesis_impact_assessed`:已產生 Thesis 提案或明確「無影響」記錄(含理由與引用)
5. 未完成即停止 → `ABANDONED`,把未解問題寫為 Gap(`ABANDONED_TASK`)供下次分析。

**測試:** 預算每一維度的超限;wall 逾時終止;**失控迴圈壓力測試**(FakeLLM 持續要求更多搜尋/衍生子任務,斷言 100% 在上限內停止);每日上限;P0 保留額度;子任務深度與數量上限。
**驗收:** 壓力測試中預算上限 100% 被遵守,無失控迴圈。

---

## T-304 反證回合與矛盾偵測/分類

### A. 反證回合(`risk_counter` 完整版)
**觸發:** 任何 Thesis 轉換提案產生前,以及 P0/P1 任務完成前。
**輸出 schema:**
```json
{"thesis_id":"...",
 "strongest_counter_argument":"自由文字",
 "required_evidence":["metric 或查詢描述"],
 "search_log":[{"query":"...","tool":"web_search","result_evidence_ids":["..."]}],
 "found_claim_ids":["..."],
 "key_discriminating_data":["能區分不同解釋的關鍵資料"],
 "not_found":["已搜尋未發現的項目"]
}
```
**程式檢查 `counter_pass_done`:** `search_log` 至少 K 次不同查詢(預設 K=3)且涵蓋 ≥ 2 種工具;`not_found` 項目必須對應到 `search_log` 的查詢;`found_claim_ids` 皆存在。通過 → 設定旗標(影響信心上限);失敗 → 旗標為 false,Thesis 信心上限 LOW(DATA_MODEL §5)。

### B. 確定性矛盾偵測 `engine/contradiction/detect.py`
- 對同 `(symbol, metric, period, basis)` 的 VERIFIED Claim,差異超過容差 → `contradiction(detected_by='rule')`
- **cause 分類(程式優先順序):** 
  1. basis 不同(合併/個體、累計/單季、單位)→ `definition`
  2. 期間不一致 → `period`
  3. 其中一筆 `supersedes` 另一筆的 Evidence → `restatement`
  4. 一筆為 T0/T1、另一筆為 TD/T2/T3 且差異超過容差 → `source_error`(較低 tier 視為可疑;TD 與 T0/T1 的差異同時計入 TD 來源的品質監控)
  5. 其餘 → `unknown`
- `definition|period|restatement|source_error` 可由程式標 `RESOLVED` 並附說明;`unknown` 保持 OPEN。

### C. 語意矛盾(定性 Claim)
1. LLM(researcher role)輸入:同一 Thesis 相關的定性 Claim 清單(上限 N=40),輸出候選配對:
```json
{"pairs":[{"claim_a":"...","claim_b":"...","same_proposition":true,"rationale":"..."}]}
```
2. **程式檢查:** 兩 Claim 存在、VERIFIED、同 symbol、期間重疊。
3. **確認:** reviewer(異質模型)獨立判斷是否真為矛盾;兩者皆同意 → 建立 `contradiction(detected_by='llm', cause='unknown', status='OPEN')`。
4. `real_divergence`:無法由程式或 Reviewer 解決者,衍生知識缺口(gap-driven)任務(受 T-303 限制),目標是找「可區分不同解釋的關鍵資料」。
5. 備忘錄必列出 OPEN 矛盾,不得合併掩蓋(Phase 1 已規定,此處強化測試)。

**測試:** 反證回合完整性檢查;cause 分類每條規則;語意矛盾需雙模型確認;不存在的 claim_id 丟棄;OPEN 矛盾出現在備忘錄。
**驗收:** 見 T-306 的矛盾資料集(找出率 ≥ 90%、cause 分類正確率 ≥ 80%)。

---

## T-305 Human Gate 與通知 Bot(TS)

**通道 [待決]:** 使用者選擇 LINE 或 Telegram。初版建議**先實作 Telegram**(Bot API 較單純、按鈕回呼成熟),通道以介面抽象(`Notifier`),LINE 作為第二個實作。確認後回寫本文件。

**流程:**
1. Engine 建立 `gate_request(PENDING)`;Control Plane 輪詢/訂閱後推播。
2. **訊息內容(上限約 1000 字元):** 類型、標的、Thesis 名稱、`舊狀態→新狀態`、原因摘要(程式從 `reason` 截取)、前 3 個關鍵 Claim(metric、期間、格式化值、tier)、備忘錄/diff 連結(若無對外網址,附本機 CLI 指令)。
3. **按鈕:** `核准`/`駁回`/`稍後提醒`。`callback_data` 含 `request_id` 與 **HMAC 簽章的一次性 token**(密鑰僅存於 Control Plane;24 小時有效)。
4. **安全:** 白名單 chat_id/user_id;webhook secret;token 一次性且綁定 request_id;重放或過期 → 拒絕並記 `audit_log`。Bot 不接受自由文字作為核准指令。
5. **結果:** 核准 → 呼叫 engine 套用轉換(經 FSM apply,仍會重新檢查規則);駁回 → 狀態不變、記錄 `decision_note`。全部寫 `audit_log`。
6. **逾時:** 預設 72 小時 → `EXPIRED` 視為駁回並維持原狀態;24/48 小時各提醒一次。
7. **其他通知:** 預算 80% 警示、來源失敗/格式變更、P0 Signal(摘要)、完整性任務失敗。

**測試:** token 簽發/驗證/過期/重放;非白名單使用者;冪等(重複點擊);核准後 FSM 仍檢查規則(嘗試核准一個不合法轉換 → 被 FSM 拒絕);逾時流程。
**驗收:** 以 Bot 測試環境完成「提案 → 推播 → 核准 → 狀態轉換 → 稽核紀錄」完整流程。

---

## T-306 規則校準、測試資料集與評分表

### A. 規則校準
1. 以 2330 近 5 年資料,在每個季度/月/日的歷史 `as_of` 重播 R01–R10(僅確定性部分),輸出 `calibration_report`:每條規則的觸發次數、觸發日期、觸發當時的指標值。
2. 目標 [暫定]:每條 P1 規則平均每年觸發 ≤ 3 次;超出者調整閾值。**調整由使用者核可**,寫入 `rules.yaml` 新版本並附校準報告。
3. 注意:此為閾值校準,不是回測預測力,不得宣稱規則具有預測效果。

### B. 植入異常資料集 `eval/phase3/anomalies/`
- 合成但結構真實的財務序列(明確標註 synthetic),每條規則 ≥ 3 個植入案例(含臨界案例與不應觸發的近似案例),附預期 Signal 清單。

### C. 植入矛盾資料集 `eval/phase3/contradictions/`(10 組)
| # | 類型 | 預期 cause |
|---|------|-----------|
| 1–2 | 合併 vs 個體口徑 | definition |
| 3 | 累計 vs 單季 | definition |
| 4 | 期間錯位(季別標示錯) | period |
| 5 | 財報重編前後 | restatement |
| 6 | T2 新聞數字錯誤 | source_error |
| 7 | 單位錯誤(千元 vs 元) | definition |
| 8–9 | 定性矛盾(管理層樂觀 vs 供應鏈延後拉貨;營收成長 vs 同業下修) | unknown → real_divergence |
| 10 | 無矛盾的近似案例(負例) | 不得觸發 |

### D. Planner 問題評分表 `eval/phase3/planner_rating.csv`
使用者對每個 Planner 產出的任務以 1–5 分評四項:**具體性、可驗證性(所需證據取得得到)、與 Signal/Gap 的相關性、新穎性(非重複或常識)**。通過標準:平均 ≥ 4,且「每項 ≥ 4 分」的任務比例 ≥ 70%(RESEARCH_LOOP 的「有價值且可驗證 ≥ 70%」之具體化)。評分以 ≥ 20 個任務為樣本。

### E. 壓力測試
- 失控迴圈、預算耗盡、大量 Signal(一天 50 個)、Evidence 洪水、LLM 輸出全部不合 schema、Bot 離線。

---

## T-307 整合迴圈與 Phase 3 總評測

**交付:** `engine/loop/cycle.py`:`run_cycle(symbol, as_of)` 實作 RESEARCH_LOOP §2 的 12 步:

```
1 Observe(Gateway→Evidence→Claim→驗證)
2 Detect(rules + staleness + thesis conditions)→ signals
3 Gap Analysis
4 Plan(Planner → 去重 → 優先級 → 預算)→ QUEUED tasks
5 Execute(worker 領取任務;Researcher 依 task.spec)
6 Verify(T-103)
7 Counter-pass(T-304A)
8 Contradiction(T-304B/C)→ 必要時衍生子任務(受限)
9 Propose(Thesis 提案)
10 Gate(T-201/T-305)
11 Version(T-202)
12 Complete?(T-303 停止條件)
```
**整合測試:** 以 FakeLLM + 合成資料跑完整循環,檢驗每一步的狀態與 `task_event`;另有一組 live 冒煙測試(小預算)。

**Phase 3 總驗收:**
- [ ] 植入異常:規則召回率 100%,誤報經人工審可接受(負例不觸發)
- [ ] 植入矛盾:找出率 ≥ 90%,cause 分類正確率 ≥ 80%,負例不觸發
- [ ] 預算壓力測試:上限 100% 被遵守,無失控迴圈
- [ ] Planner 評分:平均 ≥ 4 且 ≥ 70% 任務各項 ≥ 4
- [ ] 反證回合:所有 Thesis 轉換提案皆有 `counter_pass_done` 或信心上限 LOW
- [ ] Gate 流程端到端通過;非白名單與重放被拒
- [ ] 優先級與 dedup_key 皆由程式決定(測試證明 LLM 無法改變)
- [ ] `docs/known_gaps.md` 更新;本文件的 `[暫定]`/`[待決]` 逐項回寫結論

---

## 附錄:Phase 3 未決/待驗證清單
1. 通道選擇(Telegram 或 LINE)與 Bot 部署位置(是否需對外網址)。
2. R09 類別與嚴重度清單、各規則閾值(T-306 校準後定案)。
3. 排序分數權重與 `thesis_weights.yaml`。
4. 預算數字(依 Phase 1~2 實測的 token 與費用修正)、P0 保留額度比例。
5. 語意矛盾偵測的候選配對上限 N 與雙模型確認的成本是否可接受。
6. 子任務預算繼承比例、`max_depth`/`max_children` 預設。
7. Control Plane 與 worker 的 DB 佇列方案在併發下是否足夠(必要時再評估外部佇列)。
8. 是否需要「人工確認後數值化」的指引區間流程(承接 Phase 1 未決 #4)。
9. 來源與條款:若新聞來源限制,R10 與事件研究的資料覆蓋會受影響。

---

## 決議記錄(2026-11-22,與使用者確認)

| 項目 | 決議 |
|------|------|
| Bot 通道 | **先實作 Telegram**;通道以 `Notifier` 介面抽象,LINE 之後再補。T-305 的 `[待決]` 已解 |
| R09 類別與嚴重度 | **採建議清單**:P0=減資、重大訂單取消、財測大幅下修、重大訴訟、經營權變動;P1=現金增資、處分/取得重大資產、背書保證異常。寫入 `announcement_categories.yaml` |
| Gate 逾時與提醒 | **72 小時逾時,24/48 小時提醒**(與 Phase 2 一致) |
| 排序權重、預算數字、子任務預算比例、DB 佇列、語意矛盾配對上限 | **採預設,實作中依實測調整**,調整後回寫本文件與 RESEARCH_LOOP.md |
| 指引區間數值化 | 沿用 Phase 1 決議:不數值化 |
| LLM 供應商 | 可配置介面,不鎖定廠商(見 Phase 1);反證回合與語意矛盾確認的 reviewer 需不同家族 |
| 新聞來源 | 官方為主 + 合法 RSS 標題摘要;R10 與事件研究的覆蓋範圍因此受限,覆蓋缺口記錄於 `docs/known_gaps.md` |
| 獨立來源 | 採叢集計算(見 Phase 2 T-209);T-304 與信心規則沿用 |
