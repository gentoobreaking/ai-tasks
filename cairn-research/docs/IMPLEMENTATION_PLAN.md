# IMPLEMENTATION_PLAN.md — 分階段實作計畫與 Agent 任務 (v0.1)

## 0. 原則
- 首版只做**台股單一個股(2330)**,通過驗收再擴展。
- 每階段有**量化驗收**,未通過不進下一階段。
- 最小的 Evidence/Claim 雙時間軸儲存**自 P0 起就存在**,不得事後補。
- 先用單一 Researcher + 角色設定,不建立多 Agent 互相對話。

## 1. 建議 Repo 結構

```
/control-plane/        # 沿用既有技術棧(預設 TypeScript):排程、預算、策略、閘門
/engine/               # Python
  gateway/             # Data Gateway 與各 provider
  store/               # Repository API、migrations
  parsers/             # 財報、月營收、重大訊息 parser
  metrics/             # Metrics Engine(含單季還原、估值)
  rules/               # Anomaly rules + tests
  llm/                 # Router、prompt、schema
  agents/              # planner, researcher(roles), reviewer, synthesizer
  validator/           # Deterministic Validator
  thesis/              # FSM、信心計算
  eval/                # golden dataset、replay、KPI
/db/migrations/
/docs/                 # 本規格
/tests/
```

## 2. 階段

### Phase 0 — 資料地基(約 1–2 週)
交付:
- PostgreSQL schema(DATA_MODEL.md)與 append-only triggers、hash chain
- Data Gateway:至少 TWSE/TPEx 開放資料 + MOPS 財報/月營收 provider(含重試、快照、雜湊、來源登錄)
- Parsers:財報(累計→單季還原)、月營收、單位與民國年處理
- Metrics Engine:成長率、毛利率/營業利益率、應收天數、存貨天數、基本估值倍數
- Golden dataset:2330 近 5 年已人工核對的關鍵數字

驗收:
- Golden dataset 全數通過,誤差為 0(容差內)
- 重編財報測試:新版本以 supersedes 取代,as_of 重播取到對應版本
- 對 Gateway 注入格式變更樣本,能觸發告警而非靜默錯誤
- 不變條件 1、2、5 的測試通過

### Phase 1 — 單股有引用的研究報告
交付:
- Claim Extractor(parser 優先,LLM 擷取非結構化文字)
- Researcher(5 roles)、Synthesizer、Deterministic Validator
- 事件/新聞來源接入(T1/T2),Prompt Injection 封裝與偵測
- Memo 生成:每個數字附 `[claim_id]`

驗收:
- Memo 中 100% 數字可追溯到 VERIFIED Claim 或 Metrics 輸出
- 數值 Claim 100% 來自 T0/T1
- 植入 20 則含指令的惡意網頁,Agent 無一遵循
- 資料不足案例(刻意移除來源)輸出 `INSUFFICIENT_DATA` 而非推測

### Phase 2 — 持續性研究記憶
交付:
- Thesis Ledger、Thesis FSM、規則式信心計算、版本管理與 diff
- research_version 與 hash chain;as_of 重播工具
- Adversarial Reviewer(異質模型)
- 隔日續跑:讀取既有狀態,不重頭開始

驗收:
- 隔日續跑不重複已完成任務,不覆寫舊結論(新版本 vN+1,vN 保留)
- 重播過去任一 as_of,**前視違規 = 0**
- 無新證據時 Thesis 狀態變動 = 0
- 不變條件 3、4、6 的測試通過

### Phase 3 — 自主研究
交付:
- 異常規則 R01–R10 與單元測試
- Planner、任務去重、優先級排序、預算與停止條件
- 反證回合、矛盾偵測與分類、子任務衍生
- Human Gate

驗收:
- 以植入異常的歷史資料測試,規則召回率 100%、誤報在可接受範圍(人工審)
- 植入 10 組矛盾資料,找出率 ≥ 90%,且 cause 分類正確率 ≥ 80%
- 預算上限在壓力測試下 100% 被遵守,無失控迴圈
- 人工抽評 Planner 提出的問題:有價值且可驗證 ≥ 70%

### Phase 4 — 持續監控與評估
交付:
- 每日排程、事件觸發、警示(Thesis 變化、P0 事件)
- 估值模型更新與 ±閾值 Gate
- 預測登記與前向追蹤、Brier/區間命中率、對照基準
- 研究品質儀表板(KPI,見 RESEARCH_LOOP.md §12)

驗收:
- 連續 30 個交易日穩定運行,單股單日成本在預算內
- 預測全數事前登記並附資料快照
- 能對已到期預測產出錯誤分析

### 擴展條件
僅在 P4 驗收通過且至少一個完整財報週期的前向追蹤後,才評估第二檔個股或產業擴展。

## 3. Agent 任務清單(給 Coding Agent)

每項任務需附單元測試,並在 PR 說明對應的不變條件/驗收項。

| ID | Phase | 任務 | 依賴 |
|----|-------|------|------|
| T-001 | P0 | 建立 migrations(DATA_MODEL §3),含 enum、constraints、indexes | — |
| T-002 | P0 | 實作 append-only triggers 與 hash chain 驗證工具 | T-001 |
| T-003 | P0 | Repository API:寫入/讀取,所有讀取強制 `as_of` 參數 | T-001 |
| T-004 | P0 | Data Gateway 框架:provider 介面、快取、限速、快照、來源登錄 | T-003 |
| T-005 | P0 | TWSE/TPEx provider | T-004 |
| T-006 | P0 | MOPS 財報/月營收 provider,含格式變更偵測 | T-004 |
| T-007 | P0 | 財報 parser:累計→單季、單位、合併/個體、民國年 | T-006 |
| T-008 | P0 | Metrics Engine 基礎指標 | T-007 |
| T-009 | P0 | 2330 golden dataset 與比對測試 | T-008 |
| T-010 | P0 | 重編(restatement)與 as_of 重播測試 | T-003, T-007 |
| T-101 | P1 | LLM Router 與結構化輸出 schema 驗證 | — |
| T-102 | P1 | Claim Extractor(parser 路徑 + LLM 路徑) | T-007, T-101 |
| T-103 | P1 | Deterministic Validator(RESEARCH_LOOP §7.1) | T-008, T-102 |
| T-104 | P1 | Prompt Injection 封裝、偵測與測試集 | T-101 |
| T-105 | P1 | Researcher(5 roles)與工具綁定(僅經 Gateway/Repository) | T-102, T-104 |
| T-106 | P1 | Synthesizer:僅引用 VERIFIED Claim,附 `[claim_id]` | T-103 |
| T-107 | P1 | Memo 追溯率檢查器(100% 規則) | T-106 |
| T-201 | P2 | Thesis FSM、信心規則、量化條件評估器 | T-103 |
| T-202 | P2 | thesis_version/research_version 與 diff 產生 | T-201 |
| T-203 | P2 | as_of 重播工具與前視違規檢查器 | T-010, T-202 |
| T-204 | P2 | Adversarial Reviewer(異質模型)與結構化輸出 | T-101 |
| T-205 | P2 | 續跑機制:載入既有狀態、不重複任務 | T-202 |
| T-301 | P3 | 異常規則 R01–R10 + 單元測試 + 閾值設定檔 | T-008 |
| T-302 | P3 | Planner、dedup、優先級排序 | T-301, T-205 |
| T-303 | P3 | 預算與停止條件(Control Plane) | T-302 |
| T-304 | P3 | 反證回合與矛盾偵測/分類 | T-103, T-105 |
| T-305 | P3 | Human Gate 與通知 | T-201 |
| T-401 | P4 | 排程與事件觸發 | T-303 |
| T-402 | P4 | 預測登記與前向追蹤、Brier/命中率 | T-202 |
| T-403 | P4 | KPI 儀表板與告警 | T-402 |

## 4. 完成定義(Definition of Done,每個 PR)
1. 有單元測試,CI 通過
2. 不違反 DATA_MODEL §6 不變條件
3. 任何新資料來源已登錄 tier 與授權註記
4. 任何 LLM 輸出經 schema 驗證;無自由文字進入資料庫的結構化欄位
5. 新增設定/閾值有版本與說明
6. 變更對應的規格文件已更新

## 5. 主要風險與對策

| 風險 | 對策 |
|------|------|
| MOPS 格式變動或抓取被擋 | 格式偵測+告警;保留手動匯入路徑;評估合法資料商(先確認授權) |
| LLM 幻覺數字 | 數值只能來自 T0/T1 與 Metrics Engine;Validator 重算 |
| 前視偏誤 | 雙時間軸、強制 as_of、重播測試 |
| 重播評估被模型記憶污染 | 預測準確度只計前向追蹤 |
| 自主研究失控 | 預算、去重、max_depth、冷卻期 |
| 驗證層相關性錯誤 | 程式驗證為主;審查模型異質 |
| Prompt Injection | 封裝、偵測、結構化輸出、無執行權限 |
| 範圍膨脹 | 嚴守首版 non-goals 與分期閘門 |

## 5.1 已確認決策

| # | 事項 | 決策 | 影響 |
|---|------|------|------|
| 1 | Control Plane 技術棧 | **TypeScript(沿用既有)**;Research Engine 為 Python,兩者以結構化 JSON 介面溝通 | 不引入 Go;T-303、T-305、T-401 以 TS 實作 |
| 2 | Phase 0 資料來源 | **官方為主 + 手動匯入備援**:TWSE/TPEx 開放資料、MOPS 爬取;爬取失敗時走手動匯入 | T-006 須包含手動匯入路徑(CSV/JSON 進 Gateway,同樣產生快照與雜湊,來源標記 `manual_import`) |
| 3 | LLM 分工 | **雲端 Researcher + 另一家雲端 Reviewer**(不同模型家族) | T-101 的 Router 需支援兩個 provider;先驗證流程,成本優化留到 P4 |
| 4 | 對外散布 | **僅個人使用** | 保留「研究參考,非投資建議」標示即可;若日後改為對外,須重評法規並更新 ARCHITECTURE §10 |
| 5 | Human Gate 通知 | **LINE / Telegram Bot**:推播摘要與證據連結,以按鈕核准/駁回,結果寫入 audit_log | T-305 實作 Bot webhook、核准逾時預設「駁回並維持原狀態」 |

### 由決策衍生的額外要求
- 手動匯入的 Evidence `source_id` 登記為 T0/T1 的前提:須附原始檔雜湊與匯入者/時間紀錄,否則降為 T3。
- Gate 核准請求須帶 `thesis_id`、版本 diff、關鍵 Claim 清單;Bot 不得僅憑自由文字回覆執行轉換,需綁定一次性 token。
- 兩個雲端 provider 的金鑰僅存於 Control Plane,並設定每日費用上限(見 RESEARCH_LOOP §5)。
