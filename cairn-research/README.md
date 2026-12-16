# cairn-research

## 已實作功能

| 功能 |
|------|
| 專案骨架與開發環境建立(engine/db/tests/docker-compose/Makefile) |
| DB migrations 與來源種子資料(db/migrations/,依 DATA_MODEL §3) |
| Append-only triggers 與 hash chain 驗證工具(engine/store/hashchain.py) |
| Repository API(engine/store/repository.py,所有讀取強制 as_of) |
| Data Gateway 框架(engine/gateway/core.py,唯一對外資料入口) |
| TWSE/TPEx 市場資料 provider 與日價量 parser(gateway/providers/) |
| MOPS 財報/月營收 provider 與手動匯入備援(含格式變更偵測) |
| 財報/月營收 parser(累計→單季、單位、合併/個體、民國年、重編) |
| Metrics Engine 基礎指標與 auto_verify(Phase 0 暫代 Validator) |
| 2330 golden dataset 結構、填寫指引與比對測試(engine/eval/golden/) |
| 重編與 as_of 重播測試(前視違規=0,tests/integration/) |
| LLM Router 與結構化輸出(engine/llm/,llm.yaml,兩個異材家族) |
| Claim Extractor(LLM 路徑)與文字擷取(text_artifact,逐字驗證) |
| Deterministic Validator 完整版(V01–V08,engine/validator/) |
| Prompt Injection 封裝、偵測與 20 則惡意評測集 |
| Researcher(5 roles)與工具綁定(engine/agents/,僅經 Gateway/Repository) |
| Synthesizer 兩階段(LLM draft + 程式渲染,LLM 不打數字) |
| Memo 追溯率檢查器(100% 規則,TraceReport) |
| 籌碼資料 provider(三大法人、融資融券,docs/data_sources/flows.md) |
| 新聞/事件來源接入與重大訊息分類器(domain_tiers.yaml, announcement_classifier) |
| 端到端 CLI 與 Phase 1 評測(engine.run research,eval/phase1/) |
| Thesis FSM、條件 DSL 評估器、信心規則與 Gate CLI(engine/thesis/) |
| research_version 版本管理與 diff 產生(engine/versions/) |
| as_of 重播工具與前視違規檢查器、每日完整性任務(engine.integrity) |
| Adversarial Reviewer(異質模型)與結構化問題清單(engine/agents/reviewer.py) |
| 續跑機制與每日流程(engine.run daily,run_state/run_log) |
| 估值情境模組(確定性,assumption set 版本化,valuations/2330.yaml) |
| Thesis 穩定性測試套件(無合理理由不改變觀點) |
| Phase 2 整合評測與文件(10 個合成交易日模擬) |
| 來源獨立性與轉載偵測(證據叢集,evidence_cluster) |
| 規則引擎與異常規則 R01–R10(engine/rules/,rules.yaml) |
| Gap Analysis(確定性)與 Planner(LLM)(engine/planner/) |
| 預算、佇列與停止條件(Control Plane TS + Python worker,雙層強制) |
| 反證回合(完整版)與矛盾偵測/分類(engine/contradiction/) |
| Human Gate 與通知 Bot(Telegram,Notifier 介面,一次性 token) |
| 規則校準、植入測試資料集與 Planner 評分表(eval/phase3/) |
| 整合研究迴圈(RESEARCH_LOOP §2 十二步)與 Phase 3 總評測 |
| 每日排程、事件觸發與警示通知(Control Plane TS) |
| 預測登記與前向追蹤(Brier/區間命中率,對照基準) |
| 品質儀表板(KPI)與告警通道(對照 RESEARCH_LOOP §12) |
| 全套測試紅燈：instrument 註冊、Thesis 反證重評、golden 資料依賴 |
| thesis_claim_link 無生產流程寫入（Thesis 版本建立時同步寫入支持/反對 Claim 連結） |
| 全量回填歷史 thesis_claim_link（為既有 thesis_version 補寫支持/反對 Claim 連結） |
| 將 llm.yaml 角色配置完整遷移到 .env |
| 擴充 00406A 主動式 ETF 研究來源資料（NAV、持股、權重、衍生品曝露） |
| 00406A 主動式 ETF 專屬資料來源清單與採集欄位 |
| 補齊 00406A 四個關鍵研究問題與反對證據視角 |
| 落地假設卡（Hypothesis Card）與版本歷史機制（Scope v0.2） |
| 00406A ETF 持股 Provider 接入 Playwright 自動化抓取 |
| MOPS 資料來源接入 Playwright 自動化抓取 |
| 手動匯入來源接入 Playwright 自動化抓取 |
| 專案程式碼結構重構（engine/run.py 與 engine/store/repository.py 拆分） |
| 抽象層與介面定義（Repository 抽象類別與介面） |
| CONTRIBUTING.md 與 CHANGELOG.md 文件 |
| 測試覆蓋率提升與測試品質改善 |
| 程式碼格式化與 lint 問題修復（ruff format 全專案） |
| Telegram Gate 安全機制接線（白名單、一次性 HMAC token、webhook secret） |
| KPI CLI 回歸（show 型別錯誤、compute/alert/snapshot placeholder、list/gate 消失） |
| 事件觸發與預測追蹤 CLI（event placeholder、prediction 子命令消失） |
| cairn watchlist 指令與可用性檢查骨架(資料表已併入 T001) |
| 資料來源調查與可用性矩陣 |
| 交易日曆 provider 與測試(補班、颱風假、提早收盤) |
| 指數/大盤 provider 與法人大盤 |
| ETF provider(被動式優先):市價、NAV、單位數、規模 |
| 期貨夜盤 provider 與 parser |
| ETF 持股/衍生品部位 provider(依調查結果決定範圍) |
| 美股 provider(僅免費來源;未決前以介面 + 假資料開發) |
| MarketContext 計算與 M01–M08 市場規則 |
| ETF 規則包 E01–E10 + 校準資料集 |
| 簡報(範本版,不用 LLM):就緒檢查、briefing 表、stance 階段 1 |
| 簡報 LLM 解讀(可選;仍須通過追溯檢查) |
| Telegram 簡報推播(Python Notifier;一般通知;不需核准) |
| 量化層(報酬、波動、相關、Beta、回撤、因子暴露、事件研究、規則回測) |

## Skip 項目

| Task | 說明 |
|------|------|
| | |

## 開發中

| Task | 名稱 | 說明 |
|------|------|------|
| | | |

## 待實作

| Task | 名稱 | 說明 |
|------|------|------|
| [T423-watchlist-schedule-briefing-cli-fix](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T423-watchlist-schedule-briefing-cli-fix.md) | 修復自選清單、排程與簡報 CLI（enable/run placeholder、briefing 空內容） | |
| [T424-cli-e2e-tests](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T424-cli-e2e-tests.md) | 建立 CLI E2E 測試框架與回歸案例（kpi/event/prediction/watchlist/schedule/briefing） | |
| [T425-telegram-briefing-notifier](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T425-telegram-briefing-notifier.md) | Telegram 簡報推播真實化（移除假成功 stub，補 Bot API 與錯誤處理） | |
| [T426-contradiction-supersedes-reassess](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T426-contradiction-supersedes-reassess.md) | 修正矛盾分類 supersedes 查詢與 reassess 只處理 OPEN 訊號 | |
| [T427-mypy-gate-remediation](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T427-mypy-gate-remediation.md) | 修復 mypy 品質閘門（非法套件名、services/CLI 型別、階段性 baseline） | |
| [T428-github-actions-ci](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T428-github-actions-ci.md) | 建立 GitHub Actions CI 品質閘門（ruff、mypy、pytest、uv lock） | |
| [T429-golden-test-seeded-fixtures](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T429-golden-test-seeded-fixtures.md) | Golden dataset 種子 fixture 與 170 條測試實跑（消除全數 skip） | |
| [T430-cli-services-control-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T430-cli-services-control-coverage.md) | 覆蓋率補強：CLI／services／control_plane（含 Gate token） | |
| [T431-provider-parser-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T431-provider-parser-coverage.md) | 覆蓋率補強：gateway providers／parsers／clustering（0% 模組） | |
| [T432-version-worker-thesis-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T432-version-worker-thesis-coverage.md) | 覆蓋率補強：versions／worker／thesis／integrity／LLM providers／agents | |
| [T433-coverage-threshold-t418-correction](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T433-coverage-threshold-t418-correction.md) | 設定覆蓋率門檻並修正 T418 驗收（63% 實況、170 skipped、無 CI 門檻） | |
| [T434-config-env-alignment](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T434-config-env-alignment.md) | 設定載入統一與依賴對齊（CAIRN_DSN/.env、Garage S3、boto3） | |
| [T435-documentation-alignment](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T435-documentation-alignment.md) | 文件對齊（README 三語、known_gaps、SECURITY 聯絡方式） | |
| [T436-dead-code-cleanup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T436-dead-code-cleanup.md) | 重複抽象層與 dead code 清理（abstract_repository、engine/tests mock、legacy CLI） | |
| [T437-artifacts-untrack](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T437-artifacts-untrack.md) | 執行期產物 .artifacts 退出版控（70 個檔案）與 gitignore 補強 | |
| [T438-type-ignore-exception-cleanup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T438-type-ignore-exception-cleanup.md) | type: ignore 與 except Exception 收斂（engine 43／tests 57／21 處） | |
| [T439-integration-test-speedup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T439-integration-test-speedup.md) | 整合測試加速（目前 49 秒，目標 ≤30 秒） | |

## Task 列表

| # | 名稱 | 狀態 |
|---|------|------|
| [T0-project-skeleton](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T000-project-skeleton.md) | 專案骨架與開發環境建立(engine/db/tests/docker-compose/Makefile) | ✅ done |
| [T1-db-migrations](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T001-db-migrations.md) | DB migrations 與來源種子資料(db/migrations/,依 DATA_MODEL §3) | ✅ done |
| [T2-append-only-hash-chain](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T002-append-only-hash-chain.md) | Append-only triggers 與 hash chain 驗證工具(engine/store/hashchain.py) | ✅ done |
| [T3-repository-api](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T003-repository-api.md) | Repository API(engine/store/repository.py,所有讀取強制 as_of) | ✅ done |
| [T4-data-gateway](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T004-data-gateway.md) | Data Gateway 框架(engine/gateway/core.py,唯一對外資料入口) | ✅ done |
| [T5-twse-tpex-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T005-twse-tpex-provider.md) | TWSE/TPEx 市場資料 provider 與日價量 parser(gateway/providers/) | ✅ done |
| [T6-mops-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T006-mops-provider.md) | MOPS 財報/月營收 provider 與手動匯入備援(含格式變更偵測) | ✅ done |
| [T7-financials-parser](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T007-financials-parser.md) | 財報/月營收 parser(累計→單季、單位、合併/個體、民國年、重編) | ✅ done |
| [T8-metrics-engine](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T008-metrics-engine.md) | Metrics Engine 基礎指標與 auto_verify(Phase 0 暫代 Validator) | ✅ done |
| [T9-golden-dataset](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T009-golden-dataset.md) | 2330 golden dataset 結構、填寫指引與比對測試(engine/eval/golden/) | ✅ done |
| [T10-restatement-replay-tests](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T010-restatement-replay-tests.md) | 重編與 as_of 重播測試(前視違規=0,tests/integration/) | ✅ done |
| [T101-llm-router](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T101-llm-router.md) | LLM Router 與結構化輸出(engine/llm/,llm.yaml,兩個異材家族) | ✅ done |
| [T102-claim-extractor](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T102-claim-extractor.md) | Claim Extractor(LLM 路徑)與文字擷取(text_artifact,逐字驗證) | ✅ done |
| [T103-deterministic-validator](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T103-deterministic-validator.md) | Deterministic Validator 完整版(V01–V08,engine/validator/) | ✅ done |
| [T104-prompt-injection-defense](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T104-prompt-injection-defense.md) | Prompt Injection 封裝、偵測與 20 則惡意評測集 | ✅ done |
| [T105-researcher-roles](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T105-researcher-roles.md) | Researcher(5 roles)與工具綁定(engine/agents/,僅經 Gateway/Repository) | ✅ done |
| [T106-synthesizer-renderer](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T106-synthesizer-renderer.md) | Synthesizer 兩階段(LLM draft + 程式渲染,LLM 不打數字) | ✅ done |
| [T107-memo-traceability](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T107-memo-traceability.md) | Memo 追溯率檢查器(100% 規則,TraceReport) | ✅ done |
| [T108-flows-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T108-flows-provider.md) | 籌碼資料 provider(三大法人、融資融券,docs/data_sources/flows.md) | ✅ done |
| [T109-news-event-sources](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T109-news-event-sources.md) | 新聞/事件來源接入與重大訊息分類器(domain_tiers.yaml, announcement_classifier) | ✅ done |
| [T110-e2e-cli-phase1-eval](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T110-e2e-cli-phase1-eval.md) | 端到端 CLI 與 Phase 1 評測(engine.run research,eval/phase1/) | ✅ done |
| [T201-thesis-fsm](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T201-thesis-fsm.md) | Thesis FSM、條件 DSL 評估器、信心規則與 Gate CLI(engine/thesis/) | ✅ done |
| [T202-research-versioning](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T202-research-versioning.md) | research_version 版本管理與 diff 產生(engine/versions/) | ✅ done |
| [T203-replay-integrity](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T203-replay-integrity.md) | as_of 重播工具與前視違規檢查器、每日完整性任務(engine.integrity) | ✅ done |
| [T204-adversarial-reviewer](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T204-adversarial-reviewer.md) | Adversarial Reviewer(異質模型)與結構化問題清單(engine/agents/reviewer.py) | ✅ done |
| [T205-daily-rerun](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T205-daily-rerun.md) | 續跑機制與每日流程(engine.run daily,run_state/run_log) | ✅ done |
| [T206-valuation-scenarios](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T206-valuation-scenarios.md) | 估值情境模組(確定性,assumption set 版本化,valuations/2330.yaml) | ✅ done |
| [T207-thesis-stability-tests](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T207-thesis-stability-tests.md) | Thesis 穩定性測試套件(無合理理由不改變觀點) | ✅ done |
| [T208-phase2-integration](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T208-phase2-integration.md) | Phase 2 整合評測與文件(10 個合成交易日模擬) | ✅ done |
| [T209-source-independence](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T209-source-independence.md) | 來源獨立性與轉載偵測(證據叢集,evidence_cluster) | ✅ done |
| [T301-anomaly-rules](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T301-anomaly-rules.md) | 規則引擎與異常規則 R01–R10(engine/rules/,rules.yaml) | ✅ done |
| [T302-gap-analysis-planner](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T302-gap-analysis-planner.md) | Gap Analysis(確定性)與 Planner(LLM)(engine/planner/) | ✅ done |
| [T303-budget-queue-stops](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T303-budget-queue-stops.md) | 預算、佇列與停止條件(Control Plane TS + Python worker,雙層強制) | ✅ done |
| [T304-counter-pass-contradictions](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T304-counter-pass-contradictions.md) | 反證回合(完整版)與矛盾偵測/分類(engine/contradiction/) | ✅ done |
| [T305-human-gate-bot](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T305-human-gate-bot.md) | Human Gate 與通知 Bot(Telegram,Notifier 介面,一次性 token) | ✅ done |
| [T306-rule-calibration](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T306-rule-calibration.md) | 規則校準、植入測試資料集與 Planner 評分表(eval/phase3/) | ✅ done |
| [T307-research-loop-integration](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T307-research-loop-integration.md) | 整合研究迴圈(RESEARCH_LOOP §2 十二步)與 Phase 3 總評測 | ✅ done |
| [T401-scheduling-event-triggers](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T401-scheduling-event-triggers.md) | 每日排程、事件觸發與警示通知(Control Plane TS) | ✅ done |
| [T402-prediction-forward-tracking](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T402-prediction-forward-tracking.md) | 預測登記與前向追蹤(Brier/區間命中率,對照基準) | ✅ done |
| [T403-kpi-dashboard-alerts](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T403-kpi-dashboard-alerts.md) | 研究品質儀表板(KPI)與告警通道(對照 RESEARCH_LOOP §12) | ✅ done |
| [T404-test-suite-red-remediation](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T404-test-suite-red-remediation.md) | 修復全套測試紅燈：instrument 註冊、Thesis 反證重評、golden 資料依賴 | ✅ done |
| [T405-thesis-claim-link-production-flow](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T405-thesis-claim-link-production-flow.md) | 修復 thesis_claim_link 無生產流程寫入（Thesis 版本建立時同步寫入支持/反對 Claim 連結） | ✅ done |
| [T406-backfill-thesis-claim-links](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T406-backfill-thesis-claim-links.md) | 全量回填歷史 thesis_claim_link（為既有 thesis_version 補寫支持/反對 Claim 連結） | ✅ done |
| [T407-llm-config-migrate-to-env](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T407-llm-config-migrate-to-env.md) | 將 llm.yaml 角色配置完整遷移到 .env | ✅ done |
| [T408-00406a-etf-research-sources](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T408-00406a-etf-research-sources.md) | 擴充 00406A 主動式 ETF 研究來源資料（NAV、持股、權重、衍生品曝露） | ✅ done |
| [T409-00406a-etf-data-sources](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T409-00406a-etf-data-sources.md) | 建立 00406A 主動式 ETF 專屬資料來源清單與採集欄位 | ✅ done |
| [T410-00406a-research-questions](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T410-00406a-research-questions.md) | 補齊 00406A 四個關鍵研究問題與反對證據視角 | ✅ done |
| [T411-hypothesis-card-version-history](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T411-hypothesis-card-version-history.md) | 落地假設卡（Hypothesis Card）與版本歷史機制（Scope v0.2） | ✅ done |
| [T412-00406a-etf-holdings-playwright](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T412-00406a-etf-holdings-playwright.md) | 00406A ETF 持股 Provider 接入 Playwright 自動化抓取 | ✅ done |
| [T413-mops-playwright-scraper](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T413-mops-playwright-scraper.md) | MOPS 資料來源接入 Playwright 自動化抓取 | ✅ done |
| [T414-manual-import-playwright-scraper](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T414-manual-import-playwright-scraper.md) | 手動匯入來源接入 Playwright 自動化抓取 | ✅ done |
| [T415-project-structure-refactor](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T415-project-structure-refactor.md) | 專案程式碼結構重構（engine/run.py 與 engine/store/repository.py 拆分） | ✅ done |
| [T416-abstraction-layer-interface](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T416-abstraction-layer-interface.md) | 建立抽象層與介面定義（Repository 抽象類別與介面） | ✅ done |
| [T417-documentation-improvement](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T417-documentation-improvement.md) | 建立 CONTRIBUTING.md 與 CHANGELOG.md 文件 | ✅ done |
| [T418-test-coverage-improvement](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T418-test-coverage-improvement.md) | 測試覆蓋率提升與測試品質改善 | ✅ done |
| [T419-code-formatting](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T419-code-formatting.md) | 程式碼格式化與 lint 問題修復（ruff format 全專案） | ✅ done |
| [T420-telegram-gate-security-wiring](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T420-telegram-gate-security-wiring.md) | Telegram Gate 安全機制接線（白名單、一次性 HMAC token、webhook secret） | ✅ done |
| [T421-kpi-cli-regression-fix](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T421-kpi-cli-regression-fix.md) | 修復 KPI CLI 回歸（show 型別錯誤、compute/alert/snapshot placeholder、list/gate 消失） | ✅ done |
| [T422-event-prediction-cli-fix](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T422-event-prediction-cli-fix.md) | 修復事件觸發與預測追蹤 CLI（event placeholder、prediction 子命令消失） | ✅ done |
| [T423-watchlist-schedule-briefing-cli-fix](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T423-watchlist-schedule-briefing-cli-fix.md) | 修復自選清單、排程與簡報 CLI（enable/run placeholder、briefing 空內容） | 📋 pending |
| [T424-cli-e2e-tests](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T424-cli-e2e-tests.md) | 建立 CLI E2E 測試框架與回歸案例（kpi/event/prediction/watchlist/schedule/briefing） | 📋 pending |
| [T425-telegram-briefing-notifier](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T425-telegram-briefing-notifier.md) | Telegram 簡報推播真實化（移除假成功 stub，補 Bot API 與錯誤處理） | 📋 pending |
| [T426-contradiction-supersedes-reassess](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T426-contradiction-supersedes-reassess.md) | 修正矛盾分類 supersedes 查詢與 reassess 只處理 OPEN 訊號 | 📋 pending |
| [T427-mypy-gate-remediation](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T427-mypy-gate-remediation.md) | 修復 mypy 品質閘門（非法套件名、services/CLI 型別、階段性 baseline） | 📋 pending |
| [T428-github-actions-ci](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T428-github-actions-ci.md) | 建立 GitHub Actions CI 品質閘門（ruff、mypy、pytest、uv lock） | 📋 pending |
| [T429-golden-test-seeded-fixtures](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T429-golden-test-seeded-fixtures.md) | Golden dataset 種子 fixture 與 170 條測試實跑（消除全數 skip） | 📋 pending |
| [T430-cli-services-control-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T430-cli-services-control-coverage.md) | 覆蓋率補強：CLI／services／control_plane（含 Gate token） | 📋 pending |
| [T431-provider-parser-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T431-provider-parser-coverage.md) | 覆蓋率補強：gateway providers／parsers／clustering（0% 模組） | 📋 pending |
| [T432-version-worker-thesis-coverage](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T432-version-worker-thesis-coverage.md) | 覆蓋率補強：versions／worker／thesis／integrity／LLM providers／agents | 📋 pending |
| [T433-coverage-threshold-t418-correction](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T433-coverage-threshold-t418-correction.md) | 設定覆蓋率門檻並修正 T418 驗收（63% 實況、170 skipped、無 CI 門檻） | 📋 pending |
| [T434-config-env-alignment](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T434-config-env-alignment.md) | 設定載入統一與依賴對齊（CAIRN_DSN/.env、Garage S3、boto3） | 📋 pending |
| [T435-documentation-alignment](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T435-documentation-alignment.md) | 文件對齊（README 三語、known_gaps、SECURITY 聯絡方式） | 📋 pending |
| [T436-dead-code-cleanup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T436-dead-code-cleanup.md) | 重複抽象層與 dead code 清理（abstract_repository、engine/tests mock、legacy CLI） | 📋 pending |
| [T437-artifacts-untrack](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T437-artifacts-untrack.md) | 執行期產物 .artifacts 退出版控（70 個檔案）與 gitignore 補強 | 📋 pending |
| [T438-type-ignore-exception-cleanup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T438-type-ignore-exception-cleanup.md) | type: ignore 與 except Exception 收斂（engine 43／tests 57／21 處） | 📋 pending |
| [T439-integration-test-speedup](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T439-integration-test-speedup.md) | 整合測試加速（目前 49 秒，目標 ≤30 秒） | 📋 pending |
| [T501-s-001-watchlist-cli](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T501-s-001-watchlist-cli.md) | cairn watchlist 指令與可用性檢查骨架(資料表已併入 T001) | ✅ done |
| [T502-s-002-data-sources](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T502-s-002-data-sources.md) | 資料來源調查與可用性矩陣 | ✅ done |
| [T503-s-003-trading-calendar](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T503-s-003-trading-calendar.md) | 交易日曆 provider 與測試(補班、颱風假、提早收盤) | ✅ done |
| [T504-s-004-index-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T504-s-004-index-provider.md) | 指數/大盤 provider 與法人大盤 | ✅ done |
| [T505-s-005-etf-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T505-s-005-etf-provider.md) | ETF provider(被動式優先):市價、NAV、單位數、規模 | ✅ done |
| [T506-s-006-futures-night-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T506-s-006-futures-night-provider.md) | 期貨夜盤 provider 與 parser | ✅ done |
| [T507-s-007-etf-holdings-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T507-s-007-etf-holdings-provider.md) | ETF 持股/衍生品部位 provider(依調查結果決定範圍) | ✅ done |
| [T508-s-008-us-stock-provider](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T508-s-008-us-stock-provider.md) | 美股 provider(僅免費來源;未決前以介面 + 假資料開發) | ✅ done |
| [T509-s-009-market-context](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T509-s-009-market-context.md) | MarketContext 計算與 M01–M08 市場規則 | ✅ done |
| [T510-s-010-etf-rules](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T510-s-010-etf-rules.md) | ETF 規則包 E01–E10 + 校準資料集 | ✅ done |
| [T511-s-011a-briefing-template](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T511-s-011a-briefing-template.md) | 簡報(範本版,不用 LLM):就緒檢查、briefing 表、stance 階段 1 | ✅ done |
| [T512-s-011b-briefing-llm](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T512-s-011b-briefing-llm.md) | 簡報 LLM 解讀(可選;仍須通過追溯檢查) | ✅ done |
| [T513-s-012-telegram-briefing-push](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T513-s-012-telegram-briefing-push.md) | Telegram 簡報推播(Python Notifier;一般通知;不需核准) | ✅ done |
| [T514-s-013-quant-layer](https://github.com/gentoobreaking/ai-tasks/blob/main/cairn-research/tasks/T514-s-013-quant-layer.md) | 量化層(報酬、波動、相關、Beta、回撤、因子暴露、事件研究、規則回測) | ✅ done |

**✅ done: 73 | 🔧 in-progress: 0 | ⏭️ skip: 0 | 📋 pending: 17**

> 自動生成於 2026-12-17 00:28
