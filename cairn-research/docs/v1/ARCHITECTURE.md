# ARCHITECTURE.md — Autonomous Equity Research System (v0.1)

## 1. 目的與範圍

建立一套**持續運作的個股研究系統**:追蹤個股、自主提出研究問題、蒐集支持與反對證據、維護可驗證的投資假設,並保存完整版本歷史。

**首版範圍:台股單一個股(預設 2330),不做全市場掃描。**

### Non-goals(明確不做)
- 不做自動下單、不產生交易指令。研究、建議、下單權限完全分離。
- 不做全市場掃描與選股。
- 不做即時(tick 級)資料處理。
- 不追求報告文筆,追求「每個結論可追溯」。

## 2. 設計原則

| # | 原則 | 實作含義 |
|---|------|----------|
| P1 | Deterministic First | 數值計算、期間對齊、單位換算、異常偵測一律用程式;LLM 不心算 |
| P2 | AI 負責研究與推理,系統負責記錄 | LLM 輸出必須落成結構化 Claim/Thesis,經驗證才入庫 |
| P3 | Append-only | Evidence、Claim、Thesis Version 只增不改;更新=新版本 |
| P4 | Bitemporal | 事件期間、公開時間、取得時間分開存;所有查詢強制 `as_of` |
| P5 | 不可靠就標示 | 查不到→`INSUFFICIENT_DATA`,不得補出合理答案 |
| P6 | 獨立驗證 | 產出者不驗證自己;驗證以程式為主,語意審查用不同模型 |
| P7 | 外部內容不可信 | 網頁/新聞當資料,不進入指令通道 |
| P8 | 預算約束 | 所有自主行為有 token/時間/搜尋次數上限與停止條件 |

## 3. 分層架構

```
┌──────────────────────────────────────────────────────────┐
│ Control Plane (TypeScript,沿用既有)                         │
│  Scheduler · Budget · Policy · Task Queue · Gate · Audit   │
└───────────────┬──────────────────────────────────────────┘
                │ (JSON-RPC / HTTP, 結構化任務)
┌───────────────▼──────────────────────────────────────────┐
│ Research Engine (Python)                                  │
│  ┌─────────────── LLM 層 ───────────────┐                 │
│  │ Planner · Researcher(5 roles) · Synthesizer │           │
│  └──────────────────────────────────────┘                 │
│  ┌─────────────── 確定性核心 ─────────────┐                │
│  │ Metrics Engine · Anomaly Detector ·     │               │
│  │ Contradiction Detector · Thesis FSM ·   │               │
│  │ Claim Extractor(parser)                 │               │
│  └────────────────────────────────────────┘                │
│  ┌─────────────── 驗證層 ────────────────┐                 │
│  │ Deterministic Validator · Adversarial Reviewer(異質模型) │
│  └────────────────────────────────────────┘                │
└───────────────┬──────────────────────────────────────────┘
                │
┌───────────────▼──────────────────────────────────────────┐
│ Data Gateway (唯一對外資料入口)                              │
│  Official API · News Search · Web Fetch · (Vendor API)     │
└───────────────┬──────────────────────────────────────────┘
                │
┌───────────────▼──────────────────────────────────────────┐
│ PostgreSQL (+pgvector) · Object Storage(原始快照)          │
│  source · evidence · claim · thesis · research_task · ...   │
└──────────────────────────────────────────────────────────┘
```

**規則:Agent 不得直接爬網站或寫資料庫,一律經 Data Gateway 與 Repository API。**

## 4. 元件職責

| 元件 | 職責 | 是否用 LLM |
|------|------|-----------|
| Data Gateway | 抓取、快取、限速、記錄來源與時間戳、產生內容雜湊與快照 | 否 |
| Claim Extractor | 結構化來源(財報、月營收)用 parser 轉 Claim;非結構化文字才用 LLM 擷取,且標記 `extraction_method=llm` | 部分 |
| Metrics Engine | 成長率、毛利率、單季還原(累計相減)、應收天數、估值倍數、情境估值 | 否 |
| Anomaly Detector | 規則式偵測財務/市場異常,產生研究線索 | 否 |
| Planner | 將線索轉為研究問題與假設;排序任務 | 是 |
| Researcher | 依任務蒐集證據、擷取 Claim、尋找反證 | 是 |
| Contradiction Detector | 同實體/指標/期間的 Claim 衝突偵測;語意衝突由 LLM 提案、Validator 確認 | 部分 |
| Thesis FSM | 假設狀態轉換、信心等級計算(規則式) | 否 |
| Deterministic Validator | 數值重算、單位/期間檢查、as_of 檢查、引用片段比對 | 否 |
| Adversarial Reviewer | 以不同模型家族審查推理與遺漏 | 是 |
| Synthesizer | 由已驗證 Claim 與 Thesis 產生研究備忘錄(僅可引用已入庫 Claim) | 是 |
| Control Plane | 排程、預算、策略、閘門、稽核 | 否 |

## 5. Researcher 角色設定(同一 Agent,不同提示與工具集)

| Role | 工具範圍 | 產出 |
|------|----------|------|
| fundamentals | 財報、月營收、估值資料 | 財務 Claim |
| industry | 產業/供應鏈/競爭者資料 | 產業 Claim |
| events | 公告、法說會、新聞 | 事件 Claim |
| market_flow | 股價、法人、融資、量 | 市場 Claim |
| risk_counter | 全部唯讀,專責反證 | 反證 Claim、風險項 |

估值與情境分析是 **Metrics Engine 的模組**(確定性),不是 Agent。

## 6. 資料來源分級與使用規則

| Tier | 定義 | 範例 | 規則 |
|------|------|------|------|
| T0 | 官方結構化資料 | TWSE/TPEx 開放資料、MOPS 結構化財報與月營收 | 數值 Claim 的唯一權威 |
| T1 | 官方文件 | 法說會簡報、年報、重大訊息原文 | 可作數值與定性依據 |
| T2 | 可靠媒體/研究機構 | 主流財經媒體 | 僅供事件線索與定性;**不得作為財務數值唯一來源** |
| T3 | 其他 | 論壇、社群、不明來源 | 僅作線索,標記低可信 |

每個 Source 登錄:更新頻率、可取得歷史範圍、完整性、是否官方、授權/商用限制、API 限制。**MOPS 無穩定官方 API,爬取須有重試、格式變更偵測與告警;第三方資料商須先確認授權與穩定性再採用。**

台股資料處理注意事項(Metrics Engine 與 Parser 必須處理):
- 財報為**累計數**(Q2=H1、Q3=前三季),單季需相減還原
- 單位(千元/百萬元)、合併 vs 個體財報
- 財報重編(restatement):以新 Evidence 取代舊的,保留 supersedes 鏈
- 股價需還原權值;股利以除權息日處理
- 民國年與西元年轉換;月營收於次月 10 日前公告

## 7. 安全與隔離

- 網頁/新聞內容進入 LLM 時以資料區塊包裝並標註不可信;偵測到疑似指令(如「ignore previous」)則記錄並隔離該 Evidence。
- Researcher 無寫入 DB 權限,僅能提交結構化提案給 Repository API,由驗證通過後入庫。
- LLM 無任何交易、下單、金流權限(系統內不存在該能力)。
- 密鑰僅存於 Control Plane,Research Engine 以短效 token 呼叫 Gateway。

## 8. 技術選型(Decision Log)

| ID | 決策 | 理由 | 可改? |
|----|------|------|-------|
| D-1 | Control Plane 用 TypeScript(沿用既有) | 避免多一種語言 | 是 |
| D-2 | Research Engine 用 Python | 資料處理與 LLM 生態 | 否 |
| D-3 | PostgreSQL + pgvector,不引入 Timescale | 單股規模不需要 | 規模擴大再評估 |
| D-4 | 任務佇列用 PostgreSQL(`FOR UPDATE SKIP LOCKED`),不引入 Temporal | 降低運維面 | 是 |
| D-5 | Workflow 先用自建狀態機,不先導入 LangGraph | 先釐清流程再決定 | 是 |
| D-6 | LLM:雲端 Researcher + 另一家雲端 Reviewer(不同模型家族),透過 LLM Router;成本優化與本地模型留到 P4 評估 | 降低相關性錯誤 | Reviewer 異質性不可改 |
| D-8 | Phase 0 資料來源:官方為主(TWSE/TPEx 開放資料、MOPS 爬取)+ 手動匯入備援 | 授權與穩定性風險最低 | 是 |
| D-9 | 僅個人使用,輸出標示「研究參考,非投資建議」 | 無對外散布計畫 | 改為對外須重評法規 |
| D-10 | Human Gate 以 LINE / Telegram Bot 通知與核准(一次性 token、逾時預設駁回) | 手機即時確認 | 是 |
| D-7 | 原始快照存 S3 相容 Object Storage,DB 存雜湊與路徑 | 可重現 | 是 |

## 9. 可觀測性

- 每個任務有 trace id,記錄:輸入、使用的 Evidence、LLM 呼叫(模型、token、成本)、驗證結果、狀態轉換。
- 指標:任務耗時、預算使用率、驗證失敗率、Claim 被駁回率、來源失敗率、單股單日成本。
- 告警:Gateway 來源失敗、格式變更、預算超限、P0 任務產生、Thesis 進入 INVALIDATED。

## 10. 合規備註

輸出含估值區間/買進區間時,一律標示為「研究參考,非投資建議」。若計畫對外散布,須先評估台灣證券投資顧問相關法規。
