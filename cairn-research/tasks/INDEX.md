# Tasks Index — cairn-research

> 依 spec-to-tasks 流程產生。規格來源：`docs/`（ARCHITECTURE / DATA_MODEL / RESEARCH_LOOP / IMPLEMENTATION_PLAN + PHASE0–3_TASKS）。
> assignee: Step 5 ・ 全部 status: pending（建立日 2026-11-22）・ 檔名規範 `T###-kebab-name.md`。

## 1. 總覽

| 任務 | 標題 | Phase | 優先級 | 依賴 |
|---|---|---|---|---|
| [T000](T000-project-skeleton.md) | 專案骨架與開發環境 | — | high | — |
| [T001](T001-db-migrations.md) | DB migrations 與來源種子資料 | P0 | high | T000 |
| [T002](T002-append-only-hash-chain.md) | Append-only triggers 與 hash chain | P0 | high | T001 |
| [T003](T003-repository-api.md) | Repository API（強制 as_of） | P0 | high | T001 |
| [T004](T004-data-gateway.md) | Data Gateway 框架 | P0 | high | T003 |
| [T005](T005-twse-tpex-provider.md) | TWSE/TPEx provider | P0 | high | T004 |
| [T006](T006-mops-provider.md) | MOPS provider 與手動匯入 | P0 | high | T004 |
| [T007](T007-financials-parser.md) | 財報/月營收 parser | P0 | high | T006 |
| [T008](T008-metrics-engine.md) | Metrics Engine 基礎指標 | P0 | high | T007 |
| [T009](T009-golden-dataset.md) | 2330 golden dataset 與比對測試 | P0 | medium | T008 |
| [T010](T010-restatement-replay-tests.md) | 重編與 as_of 重播測試 | P0 | high | T003, T007 |
| [T101](T101-llm-router.md) | LLM Router 與結構化輸出 | P1 | high | — |
| [T102](T102-claim-extractor.md) | Claim Extractor（LLM 路徑） | P1 | high | T007, T101 |
| [T103](T103-deterministic-validator.md) | Deterministic Validator 完整版 | P1 | high | T008, T102 |
| [T104](T104-prompt-injection-defense.md) | Prompt Injection 防護 | P1 | high | T101 |
| [T105](T105-researcher-roles.md) | Researcher（5 roles） | P1 | high | T102, T104, T108, T109 |
| [T106](T106-synthesizer-renderer.md) | Synthesizer 與渲染器 | P1 | high | T103 |
| [T107](T107-memo-traceability.md) | Memo 追溯率檢查器 | P1 | high | T106 |
| [T108](T108-flows-provider.md) | 籌碼資料 provider | P1 | medium | T005 |
| [T109](T109-news-event-sources.md) | 新聞/事件來源與重大訊息分類 | P1 | high | T004, T104 |
| [T110](T110-e2e-cli-phase1-eval.md) | 端到端 CLI 與 Phase 1 評測 | P1 | high | T105, T106, T107, T109 |
| [T201](T201-thesis-fsm.md) | Thesis FSM、條件評估器、信心規則 | P2 | medium | T103 |
| [T202](T202-research-versioning.md) | research_version 版本管理與 diff | P2 | medium | T201 |
| [T203](T203-replay-integrity.md) | as_of 重播與前視違規檢查 | P2 | medium | T010, T202 |
| [T204](T204-adversarial-reviewer.md) | Adversarial Reviewer（異質模型） | P2 | medium | T101 |
| [T205](T205-daily-rerun.md) | 續跑機制與每日流程 | P2 | medium | T202 |
| [T206](T206-valuation-scenarios.md) | 估值情境模組 | P2 | medium | T202 |
| [T207](T207-thesis-stability-tests.md) | Thesis 穩定性測試套件 | P2 | medium | T205 |
| [T208](T208-phase2-integration.md) | Phase 2 整合評測與文件 | P2 | medium | T203, T204, T205, T206, T207, T209 |
| [T209](T209-source-independence.md) | 來源獨立性與轉載偵測 | P2 | medium | T109, T201 |
| [T301](T301-anomaly-rules.md) | 規則引擎與異常規則 R01–R10 | P3 | medium | T008 |
| [T302](T302-gap-analysis-planner.md) | Gap Analysis 與 Planner | P3 | medium | T301, T205 |
| [T303](T303-budget-queue-stops.md) | 預算、佇列與停止條件 | P3 | medium | T302 |
| [T304](T304-counter-pass-contradictions.md) | 反證回合與矛盾偵測/分類 | P3 | medium | T103, T105 |
| [T305](T305-human-gate-bot.md) | Human Gate 與通知 Bot | P3 | medium | T201 |
| [T306](T306-rule-calibration.md) | 規則校準、測試資料集與評分表 | P3 | medium | T301 |
| [T307](T307-research-loop-integration.md) | 整合研究迴圈與 Phase 3 總評測 | P3 | medium | T302, T303, T304, T305, T306 |
| [T401](T401-scheduling-event-triggers.md) | 排程與事件觸發 | P4 | low | T303 ⛔ |
| [T402](T402-prediction-forward-tracking.md) | 預測登記與前向追蹤 | P4 | low | T202 ⛔ |
| [T403](T403-kpi-dashboard-alerts.md) | KPI 儀表板與告警 | P4 | low | T401, T402 ⛔ |

## 2. 規格任務 ↔ 任務書對照（追溯矩陣）

IMPLEMENTATION_PLAN.md §3 的 Agent 任務清單為規格官方編號（T-0xx 格式）；本目錄檔案為 T0xx 格式（依使用者指定之 `T001-testing.md` 命名規範），對照如下：

| 規格任務 ID | 任務書 | 規格出處 |
|---|---|---|
| （計畫外，必要基礎） | **T000** | PHASE0_TASKS.md §0.3 |
| T-001 | T001 | PHASE0_TASKS.md T-001 |
| T-002 | T002 | PHASE0_TASKS.md T-002 |
| T-003 | T003 | PHASE0_TASKS.md T-003 |
| T-004 | T004 | PHASE0_TASKS.md T-004 |
| T-005 | T005 | PHASE0_TASKS.md T-005 |
| T-006 | T006 | PHASE0_TASKS.md T-006 |
| T-007 | T007 | PHASE0_TASKS.md T-007 |
| T-008 | T008 | PHASE0_TASKS.md T-008 |
| T-009 | T009 | PHASE0_TASKS.md T-009 |
| T-010 | T010 | PHASE0_TASKS.md T-010 |
| T-101 | T101 | PHASE1_TASKS.md T-101 |
| T-102 | T102 | PHASE1_TASKS.md T-102 |
| T-103 | T103 | PHASE1_TASKS.md T-103 |
| T-104 | T104 | PHASE1_TASKS.md T-104 |
| T-105 | T105 | PHASE1_TASKS.md T-105 |
| T-106 | T106 | PHASE1_TASKS.md T-106 |
| T-107 | T107 | PHASE1_TASKS.md T-107 |
| （PHASE1 新增） | T108 | PHASE1_TASKS.md T-108 |
| （PHASE1 新增） | T109 | PHASE1_TASKS.md T-109 |
| （PHASE1 新增） | T110 | PHASE1_TASKS.md T-110 |
| T-201 | T201 | PHASE2_TASKS.md T-201（+決議 condition_mode） |
| T-202 | T202 | PHASE2_TASKS.md T-202 |
| T-203 | T203 | PHASE2_TASKS.md T-203 |
| T-204 | T204 | PHASE2_TASKS.md T-204 |
| T-205 | T205 | PHASE2_TASKS.md T-205 |
| T-206 | T206 | PHASE2_TASKS.md T-206 |
| T-207 | T207 | PHASE2_TASKS.md T-207 |
| T-208 | T208 | PHASE2_TASKS.md T-208 |
| （PHASE2 決議新增） | T209 | PHASE2_TASKS.md 決議 1 / T-209 |
| T-301 | T301 | PHASE3_TASKS.md T-301 |
| T-302 | T302 | PHASE3_TASKS.md T-302 |
| T-303 | T303 | PHASE3_TASKS.md T-303 |
| T-304 | T304 | PHASE3_TASKS.md T-304 |
| T-305 | T305 | PHASE3_TASKS.md T-305（+決議：先 Telegram） |
| T-306 | T306 | PHASE3_TASKS.md T-306 |
| T-307 | T307 | PHASE3_TASKS.md T-307 |
| T-401 | T401 | IMPLEMENTATION_PLAN.md T-401 |
| T-402 | T402 | IMPLEMENTATION_PLAN.md T-402 |
| T-403 | T403 | IMPLEMENTATION_PLAN.md T-403 |

## 3. 依賴圖（文字）

```
Phase 0:  T000 → T001 ─┬→ T002
                        └→ T003 ─┬→ T004 ─┬→ T005 → T108
                                │         └→ T006 → T007 ─┬→ T008 → T009
                                │                          └→ T010
                                └────────────────────────────────→ T010

Phase 1:  T101 ─┬→ T102 ─┐
               ├→ T104 ─┼→ T105 → T106 → T107 ─┐
               └→ T103 ─┘                      ├→ T110
               T004 → T109 ────────────────────┘
               T005 → T108

Phase 2:  T201 → T202 ─┬→ T203 ─┐
               │        ├→ T205 → T207 ─┤
               │        └→ T206 ─────────┼→ T208
               ├→ T204 ──────────────────┤
               T209（←T109+T201）────────┘

Phase 3:  T301 → T306
          T301 → T302 → T303
          T302 → T304（←T103+T105）；T305（←T201）
          T302+T303+T304+T305+T306 → T307

Phase 4（⛔ blocked_on Phase 3 總驗收）:
          T303 → T401 ─┐
          T202 → T402 ─┼→ T403
```

無循環依賴（已用腳本驗證，見第 5 節）。

## 4. 條件式任務（延後批次）

| 任務 | blocked_on |
|---|---|
| T401 | Phase 3 總驗收通過；Phase 4 詳細規格補齊 |
| T402 | Phase 3 總驗收通過；至少一個完整財報週期的前向追蹤資料已積累 |
| T403 | Phase 3 總驗收通過；Phase 4 詳細規格補齊 |

## 5. 外部依賴（需使用者提供/決定）

| 項目 | 影響任務 | 說明 |
|---|---|---|
| golden 數值（≥40 條） | T009、T010 | 由使用者從官方財報抄錄；在此之前 T009 驗收標「待使用者提供 golden 值」 |
| `theses_2330_DRAFT.yaml` 核可 | T201 | 候選集已附於 docs/；seed 前須使用者審閱修改 |
| TWSE/TPEx/MOPS/新聞來源條款 | T005、T006、T109 | 條款不明或禁止自動化 → 停下回報，不得繞道 |
| LLM provider 選擇 | T101 | 可配置（llm.yaml），不鎖定廠商；啟動檢查要求 researcher/reviewer 不同家族 |
| 規則閾值校準核可 | T301、T306 | P1 規則每年觸發 ≤3 次之目標；調整由使用者核可 |
| R09 類別與嚴重度 | T301 | 已採建議清單（決議），校準後由使用者確認 |

## 6. 驗證結果（2026-11-22）

- [x] 40 張任務書首行為 `---`，frontmatter 完整（github_issue/title/type/priority/status/depends_on/assignee/created/updated）
- [x] 全部 `status: pending`、`assignee: "Step 5"`、`created`/`updated` = 2026-11-22
- [x] `depends_on: []` 為單行格式（無 `- []` 列表項）
- [x] 所有 `depends_on` 參照的檔案皆存在；以拓撲排序檢查無循環
- [x] 規格 Phase 0–3 每個 T-xxx 皆有對應任務書；Phase 4 三張已建並標 blocked_on
- [x] 驗收標準無「依 §X 全數實作」型態模糊引用（數值例、樣本數、指標目標均已展開為可勾選項）
- [x] 條件式任務（T401–T403）含 ⛔ 約束聲明與 `blocked_on`，priority 皆 low