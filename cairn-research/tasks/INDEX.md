# Tasks Index — cairn-research

> 依 spec-to-tasks 流程產生。規格來源：`docs/`（ARCHITECTURE / DATA_MODEL / RESEARCH_LOOP / IMPLEMENTATION_PLAN + PHASE0–3_TASKS + SCOPE_v0.2_MULTI_ASSET）。
> assignee: Step 5 ・ Phase 0–3 全數完成；Phase S (T501–T514) 全數完成；Phase 4 (T401–T403) 全數完成（T403 於 2026-12-15 收尾）。
> 2026-12-16 新增品質改善任務 T420–T439（皆 pending），來源為全專案複檢的 P0/P1/P2 建議。檔名規範 `T###-kebab-name.md`。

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
| [T501](T501-s-001-watchlist-cli.md) | cairn watchlist 指令與可用性檢查骨架 | S | high | — |
| [T502](T502-s-002-data-sources.md) | 資料來源調查與可用性矩陣 | S | high | — |
| [T503](T503-s-003-trading-calendar.md) | 交易日曆 provider | S | high | T501 |
| [T504](T504-s-004-index-provider.md) | 指數/大盤 provider 與法人大盤 | S | high | T502, T503 |
| [T505](T505-s-005-etf-provider.md) | ETF provider(被動式優先) | S | high | T502 |
| [T506](T506-s-006-futures-night-provider.md) | 期貨夜盤 provider | S | medium | T502 |
| [T507](T507-s-007-etf-holdings-provider.md) | ETF 持股/衍生品部位 provider | S | medium | T502 |
| [T508](T508-s-008-us-stock-provider.md) | 美股 provider(僅免費來源) | S | medium | T502 |
| [T509](T509-s-009-market-context.md) | MarketContext 與 M01–M08 | S | high | T504, T506 |
| [T510](T510-s-010-etf-rules.md) | ETF 規則包 E01–E10 | S | high | T505 |
| [T511](T511-s-011a-briefing-template.md) | 簡報(範本版,不用 LLM) | S | high | T503, T504, T505, T106, T107 |
| [T512](T512-s-011b-briefing-llm.md) | 簡報 LLM 解讀(可選) | S | medium | T511, T106 |
| [T513](T513-s-012-telegram-briefing-push.md) | Telegram 簡報推播 | S | high | T511 |
| [T514](T514-s-013-quant-layer.md) | 量化層 | S | medium | — |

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
| S-001 | T501 | SCOPE_v0.2_MULTI_ASSET.md §11(S-001) |
| S-002 | T502 | SCOPE_v0.2_MULTI_ASSET.md §11(S-002) |
| S-003 | T503 | SCOPE_v0.2_MULTI_ASSET.md §11(S-003) |
| S-004 | T504 | SCOPE_v0.2_MULTI_ASSET.md §11(S-004) |
| S-005 | T505 | SCOPE_v0.2_MULTI_ASSET.md §11(S-005) |
| S-006 | T506 | SCOPE_v0.2_MULTI_ASSET.md §11(S-006) |
| S-007 | T507 | SCOPE_v0.2_MULTI_ASSET.md §11(S-007) |
| S-008 | T508 | SCOPE_v0.2_MULTI_ASSET.md §11(S-008) |
| S-009 | T509 | SCOPE_v0.2_MULTI_ASSET.md §11(S-009) |
| S-010 | T510 | SCOPE_v0.2_MULTI_ASSET.md §11(S-010) |
| S-011a | T511 | SCOPE_v0.2_MULTI_ASSET.md §11(S-011a) |
| S-011b | T512 | SCOPE_v0.2_MULTI_ASSET.md §11(S-011b) |
| S-012 | T513 | SCOPE_v0.2_MULTI_ASSET.md §11(S-012) |
| S-013 | T514 | SCOPE_v0.2_MULTI_ASSET.md §11(S-013) |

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

Phase 4（已解鎖，T401–T403 全部完成）:
          T303 → T401 ─┐
          T202 → T402 ─┼→ T403
```

Phase S（SCOPE_v0.2_MULTI_ASSET 多標的擴充）:
          T501 ─┐
          T502 ─┼→ T503 ─┐
          T502 ─┼→ T504 ─┐
          T502 ─┼→ T505 ─┐
          T502 ─┼→ T506 ─┐
          T502 ─┼→ T507 ─┐
          T502 ─┼→ T508 ─┤
          T504 ─┘      T509（←T504+T506）
          T505 ────────→ T510（←T505）
          T503+T504+T505+T106+T107 → T511
          T511+T106 → T512
          T511 → T513
          T514（獨立，依賴 M1~M8）

無循環依賴（已用腳本驗證，見第 5 節）。

## 4. 條件式任務（已解鎖完成）

| 任務 | blocked_on 狀態 |
|---|---|
| T401 | 兩條均已滿足（T-307 done；docs/PHASE4_TASKS.md v0.1 已存在）→ done |
| T402 | Phase 3 總驗收已滿足 → done |
| T403 | 兩條均已滿足；依賴 T401/T402 皆完成 → done（2026-12-15） |

## 5. 外部依賴（需使用者提供/決定）

| 項目 | 影響任務 | 說明 |
|---|---|---|
| golden 數值（≥40 條） | T009、T010 | 由使用者從官方財報抄錄；在此之前 T009 驗收標「待使用者提供 golden 值」 |
| `theses_2330_DRAFT.yaml` 核可 | T201 | 候選集已附於 docs/；seed 前須使用者審閱修改 |
| TWSE/TPEx/MOPS/新聞來源條款 | T005、T006、T109 | 條款不明或禁止自動化 → 停下回報，不得繞道 |
| LLM provider 選擇 | T101 | 可配置（llm.yaml），不鎖定廠商；啟動檢查要求 researcher/reviewer 不同家族 |
| 規則閾值校準核可 | T301、T306 | P1 規則每年觸發 ≤3 次之目標；調整由使用者核可 |
| R09 類別與嚴重度 | T301 | 已採建議清單（決議），校準後由使用者確認 |
| 各 ETF 主動/被動屬性、發行投信、追蹤指數（官方資料複核） | T502、T505 | `[待調查]`；以官方資料複核後寫入 etf_profile |
| 每日持股明細是否每日公開（主動式 ETF）、衍生品部位是否公開 | T502、T507 | `[待調查]`；依調查結果決定 E06–E08 範圍 |
| 期交所夜盤資料的取得方式與歷史範圍 | T502、T506 | `[待調查]`；無可靠免費來源則標 UNAVAILABLE |
| 美股免費自動化來源 | T502、T508 | `[待決]`；無可靠免費來源時盤前簡報美股區塊標示資料缺口 |
| 主力集中度、買賣家數官方結構化來源 | T502、T504 | `[待調查]`；無則降為 T2/T3 線索，不列入數值 Claim |
| 各簡報的最晚產出時點、資料就緒條件 | T511 | `[待決]`；暫定盤前 08:30 台北時間 |
| 啟用標的數量上限與每日費用上限 | T501、T511 | `[待決]`；暫定 12 檔含 ETF |

## 6. 驗證結果（2026-11-22）

- [x] 54 張任務書首行為 `---`，frontmatter 完整（github_issue/title/type/priority/status/depends_on/assignee/created/updated）
- [x] 全部 `status: pending`、`assignee: "Step 5"`、`created`/`updated` = 2026-11-22（T307 為 in-progress，已於 2026-11-25 更新）
- [x] `depends_on: []` 為單行格式（無 `- []` 列表項）
- [x] 所有 `depends_on` 參照的檔案皆存在；以拓撲排序檢查無循環
- [x] 規格 Phase 0–3 每個 T-xxx 皆有對應任務書；Phase 4 三張已建並標 blocked_on；SCOPE_v0.2 S-001~S-013 皆有對應任務書
- [x] 驗收標準無「依 §X 全數實作」型態模糊引用（數值例、樣本數、指標目標均已展開為可勾選項）
- [x] 條件式任務（T401–T403）含 ⛔ 約束聲明與 `blocked_on`，priority 皆 low

## 7. 2026-12-16 品質改善任務（T420–T439）

來源：全專案複檢（pytest/mypy/coverage/文件/依賴檢查）後的 P0/P1/P2 建議。所有任務 `status: pending`，依下方依賴圖施工。

### 7.1 任務清單

| 任務 | 標題 | 類型 | 優先級 | 依賴 |
|---|---|---|---|---|
| [T420](T420-telegram-gate-security-wiring.md) | Telegram Gate 安全機制接線 | fix | high | T305, T415 |
| [T421](T421-kpi-cli-regression-fix.md) | 修復 KPI CLI 回歸 | fix | high | T403, T415, T420 |
| [T422](T422-event-prediction-cli-fix.md) | 修復事件觸發與預測追蹤 CLI | fix | high | T401, T402, T415, T420 |
| [T423](T423-watchlist-schedule-briefing-cli-fix.md) | 修復自選清單、排程與簡報 CLI | fix | high | T401, T415 |
| [T424](T424-cli-e2e-tests.md) | CLI E2E 測試框架與回歸案例 | test | high | T421, T422, T423 |
| [T425](T425-telegram-briefing-notifier.md) | Telegram 簡報推播真實化 | fix | high | T420, T513 |
| [T426](T426-contradiction-supersedes-reassess.md) | 矛盾分類 supersedes 與 reassess 修正 | fix | high | T404, T405 |
| [T427](T427-mypy-gate-remediation.md) | 修復 mypy 品質閘門 | fix | high | T420–T423, T425 |
| [T428](T428-github-actions-ci.md) | 建立 GitHub Actions CI | chore | high | T424, T427 |
| [T429](T429-golden-test-seeded-fixtures.md) | Golden dataset 種子 fixture 與實跑 | test | high | T418, T428 |
| [T430](T430-cli-services-control-coverage.md) | 覆蓋率補強：CLI／services／control_plane | test | medium | T420, T424, T425 |
| [T431](T431-provider-parser-coverage.md) | 覆蓋率補強：providers／parsers／clustering | test | medium | T429 |
| [T432](T432-version-worker-thesis-coverage.md) | 覆蓋率補強：versions／worker／thesis／LLM／agents | test | medium | T429 |
| [T433](T433-coverage-threshold-t418-correction.md) | 覆蓋率門檻與 T418 驗收修正 | test | medium | T430–T432 |
| [T434](T434-config-env-alignment.md) | 設定載入統一與依賴對齊 | fix | high | T420, T425 |
| [T435](T435-documentation-alignment.md) | 文件對齊（README 三語／known_gaps／SECURITY） | docs | medium | T433, T434 |
| [T436](T436-dead-code-cleanup.md) | 重複抽象層與 dead code 清理 | refactor | medium | T427, T434 |
| [T437](T437-artifacts-untrack.md) | 執行期產物 .artifacts 退出版控 | chore | low | — |
| [T438](T438-type-ignore-exception-cleanup.md) | type: ignore 與例外處理收斂 | refactor | medium | T427, T436 |
| [T439](T439-integration-test-speedup.md) | 整合測試加速（≤30 秒） | test | low | T424, T429 |
| [T440](T440-mypy-baseline-followup.md) | mypy 階段性 baseline 收斂（T427-followup） | refactor | medium | T427, T436, T438 |

### 7.2 依賴圖

```
P0（功能回歸與安全）
  T420 Gate 安全 ─┬→ T421 KPI CLI ─┐
                  ├→ T422 event/prediction ─┼→ T424 CLI E2E
                  └→ T425 briefing notifier │
  T423 watchlist/schedule/briefing ─────────┘
  T421+T422+T423+T420+T425 → T427 mypy
  T424+T427 → T428 CI
  T418+T428 → T429 golden seed

P1（測試與設定）
  T424 → T430 CLI/services/control_plane coverage
  T429 ─┬→ T431 providers/parsers coverage
        └→ T432 versions/worker/thesis coverage
  T430+T431+T432 → T433 coverage threshold / T418 修正
  T420+T425 → T434 設定與依賴
  T433+T434 → T435 文件對齊
  T427+T434 → T436 dead code
  T427+T436 → T438 type/exception 收斂
  T427+T436+T438 → T440 mypy baseline 收斂（T427-followup）
  T424+T429 → T439 測試加速

獨立：T437 .artifacts 退出版控
```

### 7.3 審查發現 → 任務對照

| 審查發現 | 對應任務 |
|---|---|
| T415 重構造成 KPI/event/prediction/watchlist/schedule/briefing 回歸 | T421、T422、T423、T424 |
| Telegram Gate 白名單、HMAC、一次性 token、webhook secret 未接線 | T420 |
| 簡報 Notifier 假成功 stub；T513 驗收不實 | T425 |
| 矛盾分類把不同 evidence 一律當 restatement；reassess 處理 RESOLVED | T426 |
| mypy 被非法套件名中止；348 errors | T427 |
| 無 CI，所有閘門靠手動 | T428 |
| 170 條 golden tests 全 skip | T429 |
| 總覆蓋率 63%、24 個檔案 0%、無門檻 | T430、T431、T432、T433 |
| CAIRN_DSN/.env/Garage/boto3 不一致 | T434 |
| README 三語、known_gaps、SECURITY 過時 | T435 |
| 重複 AbstractRepository、未使用 mock、legacy CLI | T436 |
| 70 個 .artifacts 檔案被追蹤 | T437 |
| 100 處 type: ignore、21 處 except Exception | T438 |
| 全套測試 49 秒 | T439 |

### 7.4 驗證結果（2026-12-16）

- [x] T420–T439 共 20 張任務書，首行皆為 `---`，frontmatter 完整。
- [x] 全部 `status: pending`、`assignee: "OpenCode with DeepSeek V4.1 Flash"`、`created`/`updated` = 2026-12-16。
- [x] `depends_on: []` 僅 T437 使用，且為單行格式。
- [x] 所有 `depends_on` 參照的任務檔皆存在；以拓撲排序檢查無循環。
- [x] 每張任務的驗收標準皆展開為可勾選、可測試項目，未使用「依 §X 全數實作」型態。
- [x] 條件式任務：本批無外部 blocked_on；T437 為獨立任務。
