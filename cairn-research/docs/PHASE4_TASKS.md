# PHASE4_TASKS.md — Phase 4 實作指令:持續監控與評估

版本:v0.1(**初版,多處為暫定設計,實作中必須依實測修正**)　範圍:T-401 ~ T-403
前置:Phase 3 總驗收完成(T-307 全項達成)；Phase 4 詳細規格補齊(本文件)。全域規則沿用 PHASE0_TASKS.md §0、PHASE1_TASKS.md §0.1。
標記:`[暫定]` = 數值/選擇需實測校準;`[待決]` = 需人工決定。

## 0. Phase 4 目標與架構決策

**目標:** 持續監控研究品質與預測準確度，透過排程、事件觸發與儀表板，證明系統可穩定運行並符合 RESEARCH_LOOP §12 全部 KPI。

### 0.1 Control Plane(TypeScript)與 Python 的分工 [暫定]
- **Control Plane(TS):** 排程器(`engine.run daily`/`run_cycle` 的觸發者)、任務佇列所有權、預算硬上限、Human Gate 與 Bot(T-305)、稽核匯總、KPI 儀表板資料匯總、對 Python worker 的啟停。
- **Python Research Engine worker:** 以 `python -m engine.run daily` 執行每日續跑；以 `python -m engine.worker` 執行單一任務；執行預測登記與前向追蹤(T-402)。
- **通訊方式:** 透過 PostgreSQL(任務表、`task_event` 事件表、`prediction` 表)與 worker 的 stdout JSON 事件;不建立額外 RPC 服務。
- **預算雙層強制:** (1) worker 內 `BudgetGuard` 每次 LLM/工具呼叫前檢查;(2) Control Plane 以 `wall_seconds` 逾時終止 worker 並以 `llm_call` 表彙總 token/費用強制每日上限。

### 0.2 新增 migrations
- `0019_schedule.sql`: `schedule(schedule_id, name, cron, enabled, last_run_at, next_run_at, created_at)`; 記錄每日/每週排程設定，版本化。
- `0020_prediction_score.sql`: `prediction_score(prediction_id, brier_score, interval_hit, horizon_end, realized_value, scored_at, created_at)`; 記錄已到期預測的評分結果(Brier score、區間命中率)。
- `0021_valuation_gate.sql`: `valuation_gate(gate_id, symbol, version, interval_change_pct, gate_required, decided_at, decided_by, note)`; 記錄估值區間變動超過閾值(預設 ±15%)的 Gate 請求與結果。
- `0022_kpi_snapshot.sql`: `kpi_snapshot(snapshot_id, as_of, kpi_name, kpi_value, target, met, created_at)`; 記錄各時點 KPI 快照，供儀表板查詢。
- (沿用 Phase 0~3 的 `prediction`、`gate_request`、`research_version`、`prediction`、`contradiction`、`signal`、`audit_log`、`llm_call`、`run_state`、`valuation_assumption_set`)

### 0.3 執行順序
```
T-401(排程與事件觸發) → T-402(預測登記與前向追蹤) → T-403(KPI 儀表板與告警)
```
T-403 依賴 T-401、T-402；T-401 依賴 T-303(預算與停止條件)；T-402 依賴 T-202(research_version)。

---

## T-401 排程與事件觸發(Control Plane TS)

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

**目標:** 持續監控的第一步：每日排程、事件觸發、警示(Thesis 變化、P0 事件)。

**TS 側(`/control-plane/`):**

1. **每日排程(收盤後)：** 驅動 `python -m engine.run daily --symbol 2330 --as-of <交易日>`；每週排程：執行完整 `run_cycle(symbol, as_of)`(T-203)；排程設定檔版本化(`schedule` 表，每次變更即新版本，不得原地修改)。
2. **事件觸發：** 新公告、月營收、財報、法說會、重大新聞 → 針對事件建立研究任務(`trigger: event`，寫入 `research_task`，`trigger='event'`，`dedup_key` 防重複)。
3. **警示(ARCHITECTURE §9)：** Gateway 來源失敗、格式變更、預算超限、P0 任務產生、Thesis 進入 INVALIDATED、SUPPORTED→CHALLENGED 由 P0 事件觸發。
4. **警示通道：** 經 T-305 的 `Notifier` 推播(Telegram/LINE)，訊息內容含標的、類型、摘要、前 3 個關鍵 Claim、備忘錄/diff 連結或本機 CLI 指令。

**測試:** 排程觸發 `engine.run daily` 正確建立 `run_state`；事件觸發正確建立 `research_task`；警示正確推播；非白名單與重放 token 被拒(T-305 安全規則)；排程設定檔變更即新版本。

**驗收:** 連續 30 個交易日穩定運行，單股單日成本在預算內(與 T-402/T-403 共同承擔 Phase 4 總驗收)。

---

## T-402 預測登記與前向追蹤(Python)

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

**目標:** 預測事前登記、前向追蹤、錯誤分析。(DATA_MODEL `prediction` 表已於 T-001 建立)

**Python 側(`engine/metrics/prediction.py` 或對等模組):**

1. **prediction 寫入：** 事前登記(`registered_at`)、`target_metric`(如 EPS_FY2027、price_change_90d)、`forecast`(點估與區間)、`horizon_end`、`data_snapshot_uri`(當時資料快照)；**預測不得事後補登**。
2. **前向追蹤：** 到期計算 `realized` 與 `scored_at`；**僅計 forward**——歷史重播評估禁止作為預測準確度的證據(LLM 訓練資料可能已含未來資訊)，重播僅用於驗證 as_of 管線與前視違規(T-203)。
3. **指標：** Brier score、區間命中率，對照基準(如 0050 / naive)；目標優於基準。
4. **錯誤分析：** 能對已到期預測產出錯誤分析，同時檢查「結論品質」與「過程品質」(證據覆蓋、驗證通過、反證完成)。

**測試:** 預測寫入 schema(事前登記欄位齊全)；前向追蹤正確計算 Brier score 與區間命中率；錯誤分析輸出結構完整；歷史重播不被用於預測準確度評估。

**驗收:** 預測全數事前登記並附資料快照；能對已到期預測產出錯誤分析。

---

## T-403 KPI 儀表板與告警(Python)

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

**目標:** 研究品質儀表板(RESEARCH_LOOP §12 全部 KPI)與告警通道落地。

**KPI 呈現(RESEARCH_LOOP §12):**

| KPI | 定義 | 目標 |
|-----|------|------|
| Evidence Coverage | 有 VERIFIED Claim 對應的結論比例 | 100% |
| Numeric Traceability | Memo 數字可追溯到 T0/T1 的比例 | 100% |
| Numerical Accuracy | 對 golden dataset 的重算誤差 | 0(容差內) |
| Temporal Violations | as_of 重播中的前視違規數 | 0 |
| Contradiction Recall | 在植入矛盾測試集中的找出率 | ≥ 90% |
| Thesis Stability | 無新證據下的狀態變動次數 | 0 |
| Validator Rejection Rate | 被駁回 Claim 比例(監控趨勢) | 監控 |
| Novelty & Usefulness | 人工抽評:新問題是否有價值且可驗證 | ≥ 70% |
| Forecast Calibration | 預測區間命中率、Brier score,對照基準(如 0050 / naive) | 優於基準 |
| Cost per Stock-Day | 單股單日 token/費用 | 在預算內 |

**儀表板資料來源：** `audit_log`、`llm_call`、`thesis_version`、`research_version`、`prediction`、`contradiction`、`signal`；**查詢一律經 Repository 強制 `as_of`**。

**告警通道：** 接 T-305 `Notifier`；P0 例外額度與日上限 80% 警示(T-303)；Gateway 來源失敗、格式變更、預算超限、P0 任務產生、Thesis 進入 INVALIDATED。

**測試:** 儀表板呈現全部 KPI 當前值；告警可達(測試環境驗證)；查詢強制 `as_of`(不得前視)。

**驗收:** 儀表板呈現全部 KPI 當前值；告警可達(測試環境驗證)。

**實作結果(2026-12-15):** `engine/metrics/kpi.py`(十項 KPI 計算 + `as_of` 強制)、
`engine/metrics/kpi_alerts.py`(告警評估與推播)、`control_plane/telegram_bot.py`
(實際 Bot API `sendMessage`)、`cairn kpi show|compute|alert|snapshot|list|gate`。
外部評估型 KPI(Numeric Traceability、Contradiction Recall、Novelty & Usefulness)
讀 `kpi_snapshot`；其餘由生產資料計算。缺口詳見 `docs/known_gaps.md` §Phase 4
(Evidence Coverage 尚待 `thesis_claim_link` 接線、告警去重未實作)。

---

## Phase 4 總驗收

- [ ] 連續 30 個交易日穩定運行，單股單日成本在預算內(由 T-401/T-402/T-403 共同承擔)
- [ ] 預測全數事前登記並附資料快照(T-402)
- [ ] 能對已到期預測產出錯誤分析(T-402)
- [x] 儀表板呈現全部 KPI 當前值(T-403)（2026-12-15：`cairn kpi show` 十項齊備，缺資料以 `INSUFFICIENT_DATA` 標示）
- [x] 告警可達(測試環境驗證)(T-403)（2026-12-15：`cairn kpi alert` 經 `Notifier` → Telegram Bot API，MockTransport 驗證推播內容與錯誤處理）
- [x] `docs/known_gaps.md` 更新；本文件的 `[暫定]`/`[待決]` 逐項回寫結論（Phase 4 段落已補）

---

## 附錄:Phase 4 未決/待驗證清單

1. 排程器是否需對外公開 webhook(事件觸發的來源驗證與授權)。
2. KPI 儀表板是否為內建網頁或僅 CLI/JSON 輸出(Phase 4 優先 CLI/JSON，網頁留待擴展)。
3. 預測基準(0050 / naive)的資料來源與取得方式(授權與穩定性需先確認)。
4. 單股單日成本預算數字與 P0 保留額度比例(暫定，依 Phase 1~3 實測修正)。
5. 排程設定檔(`schedule` 表)與排程器啟動的同步機制。

---

## 決議記錄(2026-11-24,與使用者確認)

| 項目 | 決議 |
|------|------|
| Phase 4 詳細規格 | 本文件為 Phase 4 詳細規格，解除 T-401/T-403 的「Phase 4 詳細規格補齊」blocked_on 條件 |
| 排程器技術棧 | Control Plane TypeScript(與 T-303/T-305 一致)，不引入新語言 |
| 預測準確度評估 | 僅以前向追蹤計算，歷史重播禁止作為預測準確度證據(RESEARCH_LOOP §12) |
| 儀表板形式 | Phase 4 優先 CLI/JSON 輸出，網頁儀表板留待擴展 |

---

## 與 TASKS 目錄任務書對照

| 規格任務 ID | 任務書 | 規格出處 |
|-------------|--------|----------|
| T-401 | T401 | IMPLEMENTATION_PLAN.md T-401 |
| T-402 | T402 | IMPLEMENTATION_PLAN.md T-402 |
| T-403 | T403 | IMPLEMENTATION_PLAN.md T-403 |

---

## 變更紀錄

| 版本 | 日期 | 變更內容 |
|------|------|----------|
| v0.1 | 2026-11-24 | 初版，細化 T-401/T-402/T-403，新增 migrations 0019~0022，補齊 Phase 4 詳細規格 |
