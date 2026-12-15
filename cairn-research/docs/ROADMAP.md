# ROADMAP.md — Cairn Research 路線圖與任務索引(v0.1)

本文件是**里程碑與任務索引的單一來源**;各任務細節在所列文件。時程只用相對規模表示(S/M/L/XL,粗估),完成 M1 後依實際速度重估。名詞見 GLOSSARY.md,維運見 OPERATIONS.md。

## 1. 關鍵路徑與最早價值

最早可用成果是 **M2:盤後簡報 v1(範本版,不使用 LLM)**。路徑:

`T-001 → T-002 / T-003 → T-004(含 DS-001、DS-002)→ S-002(資料來源調查)→ T-005 → S-001 / S-003 → S-004 → T-106a → T-107 → S-011a`

- T-005(TWSE/TPEx)不依賴 T-006(MOPS);財報相關任務(T-006 ~ T-009)可排在 M2 之後。
- **已知風險:** 在「全免費、全自動」的限制下,各資料集是否有可行來源要到 S-002 才會確認。若關鍵資料集沒有可行來源,對應功能縮減,並在簡報中標示資料缺口。
- T-103 拆成 T-103a(確定性檢查,不依賴 LLM)與 T-103b(LLM 路徑檢查,依賴 T-102);T-106 拆成 T-106a(渲染器,不用 LLM)與 T-106b(LLM Draft)。

## 2. 里程碑

| 里程碑 | 內容 | 主要任務 | 驗收重點 | 相對規模 |
|--------|------|----------|----------|----------|
| M0 地基 | 資料庫、不可變性、Repository、Gateway 與來源模組框架、維運基礎 | T-001 ~ T-004、DS-001、DS-002、T-011 | 不變條件 5、強制 `as_of`、備份還原演練通過 | M |
| M1 官方市場資料 | 交易日曆、指數、個股與 ETF 價量、大盤法人可入庫 | S-001 ~ S-004、T-005 | 可用性矩陣完成;資料可以 `as_of` 讀回 | M–L |
| M2 盤後簡報 v1 | 範本版盤後簡報(無 LLM)與 Python 推播 | T-106a、T-107、S-005、S-011a、S-012 | 數字追溯 100%;缺口列出;無補值 | M |
| M3 財報與指標 | MOPS 財報與月營收、parser、Metrics、最小 golden、合理性檢查 | T-006 ~ T-010、T-103a、DS-003 | 最小 golden 誤差 0;V09 植入錯誤全擋下 | L |
| M4 LLM 研究備忘錄 | Phase 1 其餘:LLM Router、Extractor、Researcher、備忘錄 | T-101、T-102、T-103b、T-104、T-105、T-106b、T-108 ~ T-111 | 注入評測遵循 0 次;追溯 100%;成本基準建立 | XL |
| M5 ETF 與盤前簡報 | ETF 規則包、夜盤、盤前簡報 | S-006 ~ S-010、DS-005、S-011a(盤前) | E 規則召回 100%;盤前簡報缺口標示 | L |
| M6 持續性研究記憶 | Phase 2:Thesis、版本、重播、Reviewer、估值、LLM 解讀簡報 | T-201 ~ T-209、S-011b | 前視違規 0;無新證據狀態變動 0 | L |
| M7 自主研究 | Phase 3:規則引擎、Planner、預算、反證、Gate、Control Plane(TS) | T-301 ~ T-307、DS-006 | 預算 100% 遵守;評分與找出率達標 | XL |
| M8 監控與前向評估 | Phase 4;stance 前向校準,通過後才開啟方向性結論 | T-401 ~ T-403 | 預測全數事前登記;校準報告經使用者核可 | M |
| M9 量化層 | 回測與因子工具 | S-013 | 假設事前登記;成本模型;樣本外 | L |

## 3. 任務索引

| ID | 任務 | 文件 | 依賴 | 里程碑 |
|----|------|------|------|--------|
| T-001 | migrations(含標的抽象、交易日曆) | PHASE0 | — | M0 |
| T-002 | append-only 與 hash chain | PHASE0 | T-001 | M0 |
| T-003 | Repository(強制 as_of) | PHASE0 | T-001 | M0 |
| T-004 | Gateway 框架與來源模組框架 | PHASE0、DATA_SOURCES | T-003 | M0 |
| T-005 | TWSE/TPEx provider(模組) | PHASE0 | T-004 | M1 |
| T-006 | MOPS provider(模組) | PHASE0 | T-004 | M3 |
| T-007 | 財報 parser | PHASE0 | T-006 | M3 |
| T-008 | Metrics Engine | PHASE0 | T-007 | M3 |
| T-009 | golden dataset(最小集) | PHASE0 | T-008 | M3 |
| T-010 | 重編與重播測試 | PHASE0 | T-003、T-007 | M3 |
| T-011 | 維運基礎(compose、備份還原、日誌) | PHASE0、OPERATIONS | T-001 | M0 |
| DS-001 | 來源模組框架 | DATA_SOURCES | T-003 | M0 |
| DS-002 | conformance 測試與 `cairn sources` | DATA_SOURCES | DS-001 | M0 |
| DS-003 | 交叉驗證、resolve_preferred、TD 品質監控 | DATA_SOURCES | DS-001、T-103a | M3 |
| DS-004 | T-005/T-006 以模組實作 | DATA_SOURCES | DS-001 | M1/M3 |
| DS-005 | 開放資料(TD)模組 | DATA_SOURCES | DS-002、S-002 | M5 |
| DS-006 | 排程拉取與就緒檢查 | DATA_SOURCES | DS-001 | M7 |
| DS-007 | 合理性檢查 V09(併入 T-103a) | DATA_SOURCES | T-103a | M3 |
| T-101 | LLM Router(OpenAI 相容) | PHASE1 | — | M4 |
| T-102 | Claim Extractor | PHASE1 | T-007、T-101 | M4 |
| T-103a | Validator:確定性檢查 | PHASE1 | T-008 | M3 |
| T-103b | Validator:LLM 路徑檢查 | PHASE1 | T-102 | M4 |
| T-104 | Prompt Injection 與 SSRF 防護 | PHASE1 | T-101 | M4 |
| T-105 | Researcher(5 roles) | PHASE1 | T-102、T-104 | M4 |
| T-106a | 渲染器(不用 LLM) | PHASE1 | T-003 | M2 |
| T-106b | LLM Draft | PHASE1 | T-106a、T-101 | M4 |
| T-107 | 備忘錄/簡報追溯檢查 | PHASE1 | T-106a | M2 |
| T-108 | 籌碼資料 provider | PHASE1 | T-005 | M4 |
| T-109 | 新聞來源與重大訊息分類 | PHASE1 | T-004 | M4 |
| T-110 | 端到端 CLI 與 Phase 1 評測 | PHASE1 | T-105、T-106b、T-107、T-108、T-109 | M4 |
| T-111 | LLM 成本量測 | PHASE1 | T-101、T-110 | M4 |
| T-201 | Thesis FSM、條件評估、信心規則 | PHASE2 | T-103a | M6 |
| T-202 | 版本管理與 diff | PHASE2 | T-201 | M6 |
| T-203 | as_of 重播與前視檢查 | PHASE2 | T-010、T-202 | M6 |
| T-204 | Adversarial Reviewer | PHASE2 | T-101 | M6 |
| T-205 | 續跑機制與每日流程 | PHASE2 | T-202 | M6 |
| T-206 | 估值情境模組 | PHASE2 | T-202 | M6 |
| T-207 | Thesis 穩定性測試 | PHASE2 | T-201 | M6 |
| T-208 | Phase 2 整合評測 | PHASE2 | T-201 ~ T-207 | M6 |
| T-209 | 來源獨立性與轉載偵測 | PHASE2 | T-109、T-201 | M6 |
| T-301 | 規則引擎與 R01–R10 | PHASE3 | T-008、T-108、T-109 | M7 |
| T-302 | Gap Analysis 與 Planner | PHASE3 | T-301、T-205 | M7 |
| T-303 | 預算、佇列與停止條件 | PHASE3、CONTRACT | T-302 | M7 |
| T-304 | 反證與矛盾偵測 | PHASE3 | T-103b、T-105 | M7 |
| T-305 | Human Gate 與 Telegram Bot | PHASE3、CONTRACT | T-201 | M7 |
| T-306 | 規則校準與測試資料集 | PHASE3 | T-301 | M7 |
| T-307 | 整合迴圈與 Phase 3 評測 | PHASE3 | T-301 ~ T-306 | M7 |
| T-401 | 排程與事件觸發 | PLAN | T-303 | M8 |
| T-402 | 預測登記與前向追蹤 | PLAN | T-202 | M8 |
| T-403 | KPI 儀表板與告警 | PLAN | T-402 | M8 |
| S-001 | `cairn watchlist` 與可用性檢查 | SCOPE | T-001 | M1 |
| S-002 | 資料來源調查與可用性矩陣 | SCOPE | T-004 | M1 |
| S-003 | 交易日曆 provider | SCOPE | S-001 | M1 |
| S-004 | 指數/大盤 provider 與法人大盤 | SCOPE | S-002、S-003 | M1 |
| S-005 | ETF provider(被動式優先) | SCOPE | S-002 | M2 |
| S-006 | 期貨夜盤 provider | SCOPE | S-002 | M5 |
| S-007 | ETF 持股/衍生品部位 provider | SCOPE | S-002 | M5 |
| S-008 | 美股 provider(僅免費來源) | SCOPE | S-002 | M5 |
| S-009 | MarketContext 與 M01–M08 | SCOPE | S-004、S-006 | M5 |
| S-010 | ETF 規則包 E01–E10 | SCOPE | S-005 | M5 |
| S-011a | 簡報(範本版,不用 LLM) | SCOPE | S-003、S-004、S-005、T-106a、T-107 | M2 |
| S-011b | 簡報 LLM 解讀(可選) | SCOPE | S-011a、T-106b | M6 |
| S-012 | Telegram 簡報推播(Python Notifier) | SCOPE | S-011a | M2 |
| S-013 | 量化層 | SCOPE | M1 ~ M8 | M9 |

## 4. 變更紀錄
- v0.1:由審查改善建立(取代 IMPLEMENTATION_PLAN §3 的任務表)。
