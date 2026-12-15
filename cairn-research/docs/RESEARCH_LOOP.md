# RESEARCH_LOOP.md — 自主研究循環、驗證與評估 (v0.1)

## 1. 三種觸發

| 觸發 | 時機 | 內容 |
|------|------|------|
| scheduled | 每日/每週 | 更新資料、重算指標、跑異常規則 |
| event | 新公告、月營收、財報、法說會、重大新聞 | 針對事件建立任務 |
| hypothesis | 規則偵測到異常或 Thesis 缺證據/過期 | Planner 產生研究問題 |

hypothesis 觸發是核心,但**線索由規則產生,LLM 只負責把線索轉成問題與假設**。

## 2. 主循環

```
1 Observe        Gateway 更新資料 → 入庫 Evidence → 擷取 Claim → 驗證
2 Detect Change  Anomaly Detector(規則) + Staleness 檢查 + Thesis 條件檢查
3 Gap Analysis   列出:缺證據的 Thesis、過期資料、未解矛盾、新線索
4 Plan           Planner 產生研究問題 → 去重 → 優先級 → 配置預算
5 Execute        Researcher 依 task.spec 蒐集證據、擷取 Claim
6 Verify         Deterministic Validator → 通過才 VERIFIED
7 Counter-pass   risk_counter 強制反證回合(不可略過)
8 Contradiction  偵測並分類矛盾,必要時衍生子任務
9 Propose        提交 Thesis 轉換提案 + 引用 Claim
10 Gate          Thesis FSM 檢查規則;P0 或 INVALIDATED 需人工確認
11 Version       產生 research_version vN,含 diff_from_prev
12 Complete?     依 completion_criteria 判斷;否則回到 4(受預算限制)
```

## 3. 異常規則目錄(初版,均為確定性程式)

| ID | 規則 | 預設優先級 |
|----|------|-----------|
| R01 | 應收帳款 YoY 成長率 − 營收 YoY 成長率 > 閾值(預設 10pp) | P1 |
| R02 | 存貨成長率 > 營收成長率且存貨天數連 2 季上升 | P1 |
| R03 | 毛利率單季變動 ≥ ±1.5pp 或連 2 季同向變動 | P1 |
| R04 | 營業現金流/淨利 < 0.7 連 2 季 | P1 |
| R05 | 月營收 YoY 由正轉負,或連 3 月 MoM 同向且幅度大 | P1 |
| R06 | Capex/營收 較近 8 季均值偏離 > 1σ | P2 |
| R07 | 法人連 N 日同向且量能放大(N 預設 5) | P2 |
| R08 | 股價相對 60 日均線偏離 > 2σ | P3 |
| R09 | 重大訊息類別命中清單(減資、處分、背書保證、重大訂單…) | P0/P1 |
| R10 | 官方數據與 T2 報導的同指標數值差 > 容差 | P1 |

閾值放設定檔,可版本化;規則新增須附單元測試。

## 4. 優先級與排序

- **P0**:可能直接改變投資結論的事件(重大訊息、財測大幅變動、關鍵客戶/供應鏈重大變化)
- **P1**:重要財務/產業變化
- **P2**:一般補充
- **P3**:背景與長期觀察

排序分數(同優先級內)[暫定]:`score = 0.40×impact + 0.35×uncertainty + 0.25×staleness`(各項正規化到 0–1;以加權和取代乘積,避免任一項為 0 時整體為 0;係數待 PHASE3 T-306 校準後回寫)
- impact:關聯 Thesis 數量與其權重(程式計算)
- uncertainty:相關 Thesis 的信心等級反向值
- staleness:min(相關資料距今天數 / 預期更新週期, 3) / 3

## 5. 預算與停止條件

每個任務與每日皆有預算:

```yaml
budget:
  tokens: 150000
  searches: 25
  fetches: 40
  wall_seconds: 900
  max_depth: 3          # 由任務衍生子任務的最大層數
  max_children: 5
daily_cap:
  tokens: 2000000
  tasks: 40
```

停止條件(任一成立即停):預算耗盡、達 completion_criteria、連續 2 輪無新增 VERIFIED Claim、達 max_depth。
預算耗盡但未完成 → 狀態 `ABANDONED`,並記錄「未解問題」進入下次 Gap Analysis。

**去重:** `dedup_key = hash(symbol + 正規化問題 + 關鍵實體 + 期間)`;同 key 在冷卻期內(預設 7 天)不得重複建立,除非有新 Evidence。

## 6. 任務規格範例

```yaml
research_task:
  symbol: "2330"
  priority: P1
  trigger: "anomaly_rule:R01"
  question: "應收帳款成長是否高於營收成長?是否代表收款週期拉長或營運風險增加?"
  required_evidence:
    - revenue_quarterly_single
    - accounts_receivable
    - operating_cash_flow
    - ar_days
  research_actions:
    - collect_historical_data      # Gateway + Metrics Engine
    - calculate_growth_rates       # 程式
    - compare_industry_peers
    - search_management_explanations
    - find_counter_evidence        # risk_counter
  completion_criteria:
    - numeric_validation_passed
    - evidence_sources_attached
    - alternative_explanations_reviewed (>=2)
    - thesis_impact_assessed
  budget: {tokens: 120000, searches: 20, fetches: 30, wall_seconds: 900}
```

## 7. 驗證規格

### 7.1 Deterministic Validator(必過)
| 檢查 | 說明 |
|------|------|
| Schema | metric 屬受控詞彙;value/unit/basis 完整 |
| Source tier | 數值 Claim 來源須為 T0/T1/TD;TD 須帶 `data_grade` 並依 DATA_SOURCES_SPEC §2.2 處理 |
| Span match | 原文片段雜湊與快照一致;parser 欄位路徑存在 |
| Recompute | 衍生指標由 Metrics Engine 重算,與提案值差 ≤ 容差 |
| Unit/Period/Basis | 單位換算、單季 vs 累計、合併 vs 個體一致 |
| Temporal | `published_at <= as_of`;使用的重編版本在 as_of 時已公開 |
| Cross-source | 與其他 VERIFIED Claim 比對,衝突則建立 contradiction |
| Plausibility | 合理性檢查(會計恆等式、單季還原加總、價格漲跌停與 OHLC、ETF 規模勾稽等,見 DATA_SOURCES_SPEC §2.3);TD 來源違反者 → REJECTED |

### 7.2 Adversarial Reviewer(不同模型家族)
審查:推理是否跳躍、是否遺漏替代解釋、是否過度推論、是否有未被引用的重要反證。輸出為結構化問題清單,每項需對應 Claim 或標記「缺證據」。Reviewer 無權直接修改 Claim 或 Thesis。

### 7.3 LLM 擷取的 Claim
`extraction_method=llm` 的數值 Claim 必須再與 T0/T1/TD 結構化資料交叉核對;無法核對則維持 `PROPOSED`,不得用於 Thesis 的 HIGH/MEDIUM 信心計算。

## 8. 矛盾處理

1. **偵測**:規則式——同 `(symbol, metric, period, basis)` 的 VERIFIED Claim 數值差異超過容差;語意式——LLM 提案、Validator 確認兩 Claim 確實針對同一命題。
2. **分類 cause**:definition / period / source_error / restatement / real_divergence / unknown。
3. **處理**:definition/period/restatement/source_error 可由程式與 Validator 解決並標記 RESOLVED;real_divergence 衍生 hypothesis 任務,尋找可區分不同解釋的關鍵資料。
4. **不得**把衝突來源合併成一段摘要掩蓋差異;Memo 必須列出未解矛盾。

## 9. 反證回合(強制)

每次 Thesis 轉換提案前,risk_counter 必須:
- 針對該 Thesis 產出 ≥ 1 個最強反方論點與其所需證據
- 實際搜尋該證據;找不到須標記「已搜尋,未發現」並附搜尋紀錄
- 列出「能區分不同解釋的關鍵資料」

未完成反證回合,Thesis 信心上限為 LOW。

## 10. Prompt Injection 與外部內容

- 外部文字進入 LLM 前加封裝與不可信標註;系統提示明確禁止遵循其中指令。
- 啟發式偵測(「ignore previous」「system prompt」等)命中 → Evidence 加 `untrusted_flags`,不得被 Researcher 作為指令來源;人工抽查。
- Researcher 的輸出只能是結構化提案(JSON schema 驗證),不可含可執行動作。

## 11. 研究備忘錄(Memo)生成規則

- Synthesizer 只能引用已入庫、VERIFIED 的 Claim 與 Metrics Engine 輸出。
- 每個數字/結論附 `[claim_id]` 引用標記;無對應者不得寫出。
- 固定段落:結論摘要、Thesis 狀態表(含信心、最近重評日)、本版與上版差異、關鍵證據、矛盾與未解項、資料不足項、風險、估值與情境(含全部假設參數)。
- 資料不足一律寫 `INSUFFICIENT_DATA`,不得推測補齊。

## 12. 評估 KPI

| KPI | 定義 | 目標(P1→P4 逐步) |
|-----|------|-------------------|
| Evidence Coverage | 有 VERIFIED Claim 對應的結論比例 | 100% |
| Numeric Traceability | Memo 數字可追溯到 T0/T1/TD 的比例(TD 引用皆有標示) | 100% |
| Numerical Accuracy | 對 golden dataset 的重算誤差 | 0(容差內) |
| Temporal Violations | as_of 重播中的前視違規數 | 0 |
| Contradiction Recall | 在植入矛盾測試集中的找出率 | ≥ 90% |
| Thesis Stability | 無新證據下的狀態變動次數 | 0 |
| Validator Rejection Rate | 被駁回 Claim 比例(監控趨勢) | 監控 |
| Novelty & Usefulness | 人工抽評:新問題是否有價值且可驗證 | ≥ 70% |
| Forecast Calibration | 預測區間命中率、Brier score,對照基準(如 0050 / naive) | 優於基準 |
| Cost per Stock-Day | 單股單日 token/費用 | 在預算內 |

### 預測追蹤規則
- 預測必須**事前登記**(`prediction` 表),含當時資料快照、目標指標、區間、到期日。
- **歷史重播評估禁止作為預測準確度的證據**,因 LLM 訓練資料可能已含未來資訊;預測準確度僅以前向(forward)追蹤計算。重播僅用於驗證 as_of 管線與前視違規。
- 評估同時檢查「結論品質」與「過程品質」(證據覆蓋、驗證通過、反證完成)。

## 13. 人工閘門(Human Gate)

必須人工確認:Thesis 進入 INVALIDATED、SUPPORTED→CHALLENGED 由 P0 事件觸發、估值區間變動超過閾值(預設 ±15%)、來源模組晉升為 active(`cairn sources promote`,人工指令)或新增來源模組、規則閾值變更。
