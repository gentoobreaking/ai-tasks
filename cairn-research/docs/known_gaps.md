# 已知缺口（PHASE1 T-109）

本文件記錄新聞/事件來源的已知缺口，由 T-109 調查結論更新。

## 付費新聞來源（決議 3：不接）

| 來源 | 缺口原因 | 替代方案 |
|------|---------|---------|
| 彭博新聞 (Bloomberg) | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |
| 路透社 (Reuters) | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |
| 其他付費財經新聞 | 付費訂閱，授權不明 | 改用合法免費 RSS 來源 |

## 歷史新聞回補

| 項目 | 缺口原因 | 替代方案 |
|------|---------|---------|
| RSS 歷史條目 | RSS 僅最近期條目，無歷史參數 | 走手動匯入（T-006） |
| 90 天以上重大訊息 | 官方 OpenAPI 僅當期 | 走手動匯入（T-006） |

## 條款不明來源

| 來源 | 狀態 | 說明 |
|------|------|------|
| 各新聞網站 | 待核驗 | 啟用自動化前須先確認 robots.txt 與授權條款；條款不明 → 停下回報 |

---

# Phase 0 已知缺口（T-008 指令 4、指令 5）

## 還原權值價格（close_adj）
| 項目 | 狀態 | 說明 |
|------|------|------|
| 除權息資料源 | **無** | TWSE OpenAPI 無除權息/股利 OpenAPI（`docs/data_sources/twse_tpex.md` 已確認）。T-005 `market.py` 僅產出 `close_raw`。 |
| `close_adj` Claim | **未產出** | 受控詞彙已列入 `MARKET_METRICS`，但無 parser 產出。Phase 0 無法算還原序列。 |
| 估值倍數（pe/pb/dividend_yield） | **退化用 close_raw** | `engine/metrics/registry.py:_price()` 優先吃 `close_adj`，缺時退化 `close_raw`。跨越除權息事件的本益比會失真，**屬已知缺口而非靜默錯誤**，文件已標記。 |

## 股數 / 股利 Claim
| 指標 | 缺口 Claim | 影響 |
|------|-----------|------|
| PB | `shares`（流通股數） | `engine/metrics/registry.py:calc_pb` 需 `shares`，受控詞彙無此 metric → 永遠 INSUFFICIENT_DATA。需 schema 擴展（Phase 2）或手動匯入（T-006）。 |
| Dividend Yield | `dividend_per_share` | 同上。TWSE 無 OpenAPI 股利資料源。 |

## INSUFFICIENT_DATA 的語意邊界
- T-007 parser：缺資料時產 `value_text='INSUFFICIENT_DATA'` Claim，入庫 `unit=NULL`，`value_num=NULL`（通過 `claim_value_chk`）。
- T-008 auto_verify：通過 schema 檢查（受控詞彙有、欄位齊全）但 `value_num=NULL` → 目前 **標記 VERIFIED**（Phase 0 暫時行為）。Phase 1 Validator (T-103 V01) 將改為嚴格拒絕數值 Claim 的 `unit=NULL`，並把 INSUFFICIENT_DATA Claim 直接寫 `status=INSUFFICIENT_DATA`。

## 待補文件
- `engine/metrics/registry.py` docstring 引用 `docs/conventions.md §11`（已完成）。
- T-008 PR 說明：衍生 Claim 落地選擇「僅輸出 + input_claim_ids」。

## Phase 2 已知缺口（T-208 總驗收後更新）

### 評測限制
| 項目 | 說明 |
|------|------|
| 合成資料模擬 | `scripts/simulate_phase2.py` 僅產生合成證據，未接入真實 TWSE/MOPS API（受 T-005/T-006 條款限制） |
| Reviewer 植入缺陷偵測率 | 依 T-204 評測集，暫未達 80% 門檻（Phase 3 校準後回填） |
| 估值假設校準 | `valuations/2330.yaml` 參數為起點建議，待 T-306 校準後由使用者核可 |
| 翻譯與語意層改寫轉載 | T-209 證據叢集對翻譯與語意層改寫的偵測列為已知限制 |

### 待補
- `engine/rules/` R01-R10 具體規則實作（T-301 僅完成引擎核心與 rules.yaml）
- `engine/contradiction/` 語意矛盾（LLM + Reviewer 雙模型確認）僅完成確定性偵測
- Phase 3 總驗收（T-302/T-303/T-306/T-307）尚未執行


---

## Phase 4 已知缺口（T-403 KPI 儀表板與告警）

## KPI 資料來源
| KPI | 狀態 | 說明 |
|-----|------|------|
| Evidence Coverage | 已接線（T-405/T-406） | `thesis_claim_link` 現在於 Thesis 版本建立時同步寫入（`Repository.create_thesis_version` 的 `claim_links` 參數，以及 `reassess_thesis` 轉換成功後）。歷史版本可透過 `cairn thesis backfill-claim-links`（`Repository.backfill_thesis_claim_links`）冪等回填，stance 預設為 'context'。Evidence Coverage KPI 可正常計算。 |
| Numeric Traceability | 快照餵入 | `research_version.memo_uri` 為 `local://memo/{symbol}/{as_of}`，無可解析的 memo 內容可重算；改讀 `kpi_snapshot`（`cairn kpi snapshot`）。 |
| Contradiction Recall | 快照餵入 | 需植入矛盾集執行評估後寫入；生產資料無法重算。 |
| Novelty & Usefulness | 快照餵入 | 人工抽評結果，需人工寫入。 |
| Numerical Accuracy | 部分覆蓋 | 以 `engine/eval/golden/2330/golden_2330.yaml` 為基準，只涵蓋 2330。`checked=0` → `INSUFFICIENT_DATA`；有算到的都對但條目未補齊 → `MONITOR`（覆蓋缺口不視為準確度錯誤）。 |
| Forecast Calibration | 需基準 | 已算 Brier score 與區間命中率；「優於基準」需先寫入 `Forecast Baseline` 快照（`interval_hit_rate`），否則為 `MONITOR`。 |
| Cost per Stock-Day | 近似值 | 「被研究過的標的」由 `audit_log.detail->>'symbol'` 推得（T-403 新增的 `Repository.write_audit_log` 供系統任務寫入）；無 audit 記錄的呼叫會低估分母。 |

## 告警通道
| 項目 | 狀態 | 說明 |
|------|------|------|
| Telegram 推播 | 需憑證 | 實作 Bot API `sendMessage`（httpx）。需 `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` / `TELEGRAM_WEBHOOK_SECRET` / `TELEGRAM_ALLOWED_CHAT_IDS`（逗號分隔）；目的地 chat_id 不在白名單時拒絕送出，未設定時 CLI 非零結束並印出 payload，不假裝成功。 |
| Gate callback token | 短期對照表 | `TokenManager` 以 HMAC-SHA256 簽章、24 小時 TTL、一次性使用；因 Telegram callback_data ≤64 bytes，採 16 bytes nonce + 8 bytes 簽章截斷的 opaque token，並在記憶體保存 issued token 對照表。程序重啟後未使用的 token 會失效（需重新推播 Gate 卡片）；尚未持久化到 DB。 |
| `TelegramBriefingNotifier` | 仍為 stub | `control_plane/briefing_notifier.py` 回傳假 `message_id`、未呼叫 Bot API。簡報推播屬 T-513 範圍，尚未改為真實傳送；T-403 只涵蓋 KPI 告警通道。 |
| 告警去重 | **缺口** | 目前每次 `cairn kpi alert` 都會重送同一批未達標 KPI；尚無「同一告警 N 小時內只送一次」的狀態表。長時間運行前需補。 |
| P0 例外額度 | 部分 | 以「預算已達 80% 且仍有 P0 任務在佇列」判定；未實作真正的保留額度扣帳（T-303 的每日上限是總量限制）。 |
| 30 交易日穩定運行 | 未驗 | Phase 4 總驗收項目，需時間累積，非程式可立即證明。 |

# T404 已知缺口與決策（2026-12-15）

## Root cause A：golden 測試無種子資料 → skip（而非失敗）

| 項目 | 說明 |
|-----|------|
| 症狀 | `tests/integration/test_golden.py` 170 條 golden entry 已填寫 `value`，但 CI DB 未匯入財報 → 全失敗「DB 中未找到對應 Claim」 |
| 決策 | 在 DB 無對應 Claim 時 `pytest.skip` 並載明載入方式（T-005/T-007 匯入）；有資料時仍精確比對，不無條件 skip |
| 檔案 | `tests/integration/test_golden.py`（`test_golden_entry`） |

## Root cause B：evidence.symbol FK 到 instrument（migration 0021）

| 項目 | 說明 |
|-----|------|
| 症狀 | `test_market_providers`、`test_financial_providers`、`test_restatement_replay` 建立證據前未先註冊 `instrument` → `evidence_symbol_fk` 違反 |
| 決策 | 測試建立證據前先 `repo.upsert_instrument(InstrumentIn(...))`；不放寬 FK |
| 檔案 | `tests/integration/test_financial_providers.py`、`tests/integration/test_market_providers.py`、`tests/integration/test_restatement_replay.py` |

## Root cause C：T0 反證 Claim 後 Thesis 未重評

| 項目 | 說明 |
|-----|------|
| 症狀 | `engine/thesis/fsm.py` 僅提案制 `apply()`，沒有流程在出現反證時執行重評 → Thesis 仍 `SUPPORTED` |
| 決策 | 新增 `engine/thesis/reassess.py` 重評入口（contradiction 偵測 → FSM 提案 → 寫入新 `thesis_version`，CHALLENGED + LOW 信心）；研究迴圈步驟 8 呼叫此入口（並修正步驟 8 原本引用不存在的 `sig.detected_by` / `sig.contradiction_id` 的 bug、同一 claim pair 冪等不重複寫入） |
| 測試 | `test_thesis_stability.py::test_stability_t0_counter_claim_challenged` 改為呼叫真實重評入口；反證被標 `REJECTED` 後 `reassess_thesis` 僅讀取 `status="VERIFIED"` claims，不再觸發；`test_loop_contradiction_step_reassesses_thesis` 驗證 `run_cycle` 步驟 8 觸發重評且重跑不重複建立矛盾／版本 |
| 檔案 | `engine/thesis/reassess.py`（新增）、`engine/loop/cycle.py`（步驟 8 接線與冪等化）、`engine/store/repository.py`（新增 `get_thesis_claim_ids`、`has_open_contradiction_between`）、`tests/integration/test_thesis_stability.py` |

## 接線缺口（已揭露，非本任務範圍）

- `thesis_claim_link` 目前無生產流程寫入（T403 已記錄）；`reassess_thesis` 以「連結存在」為前提，測試中直接建立連結。研究迴圈步驟 8 已呼叫 `reassess_thesis`，但在生產流程補上 `thesis_claim_link` 寫入前，重評只會作用於已有連結的 Thesis。
- `reassess_thesis` 已於 T426 改為只處理 `status=OPEN` 的訊號；`RESOLVED` 的 definition/period/restatement/source_error 不觸發 CHALLENGED。`classify_cause` 僅在 `evidence.supersedes` 關係存在時判 `restatement`（由呼叫端一次查詢 supersedes 對照表傳入）；T0/T1 對 TD/T2/T3 超容差判 `source_error`，同為高 tier 或同為低 tier 則為 `unknown`（OPEN）。


# mypy 階段性 baseline（T427，2026-12-17）

T427 修復了非法套件名（移除 `engine/eval/golden/2330/__init__.py`）、`engine/services/`、`engine/run.py`、`engine/store/repository/` 的 strict 型別錯誤（同時修正 `engine/gateway/providers/etf` 套件陰影導致 `EtfProvider` ImportError）。

原始 `uv run mypy engine --no-error-summary` 為 348 errors / 47 files；上述修正後剩 **175 errors / 34 files**，以下逐模組以 `pyproject.toml` 的 `[[tool.mypy.overrides]]` 暫時 `ignore_errors = true`，每列合計 175 errors；扣除本表已忽略模組後為 0 errors（`uv run mypy engine` 回傳 0）。保留 `strict = true` 與 `warn_unreachable = true`。

| 模組 | 錯誤數 | 原因 | 預計清理任務 |
|---|---:|---|---|
| `engine.tests.mocks.mock_repository` | 32 | 未被引用的 dead mock（T436 將刪除/搬移） | T436（刪除/搬移）＋ T440 |
| `engine.planner.planner` | 24 | planner 介面與 Any/object 型別待收斂 | T440（T427-followup） |
| `engine.worker.budget` | 18 | worker budget 型別待收斂 | T440（T427-followup） |
| `engine.integrity.run` | 11 | integrity run 型別待收斂 | T440（T427-followup） |
| `engine.versions.manager` | 10 | versions manager 型別待收斂 | T440（T427-followup） |
| `engine.agents.research_questions` | 9 | agents 資料介面型別待收斂 | T440（T427-followup） |
| `engine.gateway.providers.twse_flows` | 8 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.planner.gaps` | 7 | planner 介面與 Any/object 型別待收斂 | T440（T427-followup） |
| `engine.metrics.valuation` | 6 | metrics 型別待收斂 | T440（T427-followup） |
| `engine.loop.cycle` | 5 | loop cycle 型別待收斂 | T440（T427-followup） |
| `engine.thesis.run` | 5 | thesis 模組型別待收斂 | T440（T427-followup） |
| `engine.gateway.providers.taifex` | 4 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.thesis.proposals` | 4 | thesis 模組型別待收斂 | T440（T427-followup） |
| `engine.agents.researcher` | 3 | agents 資料介面型別待收斂 | T440（T427-followup） |
| `engine.metrics.prediction` | 3 | metrics 型別待收斂 | T440（T427-followup） |
| `engine.thesis.conditions` | 3 | thesis 模組型別待收斂 | T440（T427-followup） |
| `engine.thesis.reassess` | 3 | thesis 模組型別待收斂 | T440（T427-followup） |
| `engine.parsers.etf_holdings` | 2 | parsers 型別待收斂 | T440（T427-followup） |
| `engine.parsers.etf_nav` | 2 | parsers 型別待收斂 | T440（T427-followup） |
| `engine.store.auto_verify` | 2 | auto_verify 型別待收斂 | T440（T427-followup） |
| `engine.agents.claim_extractor` | 1 | agents 資料介面型別待收斂 | T440（T427-followup） |
| `engine.agents.reviewer` | 1 | agents 資料介面型別待收斂 | T440（T427-followup） |
| `engine.contradiction.detect` | 1 | contradiction detect 型別待收斂 | T440（T427-followup） |
| `engine.gateway.providers.etf.price` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.etf_holdings` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.manual_import` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.mops.announcements` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.mops.monthly_revenue` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.mops.mops_financials` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.gateway.providers.us_stock` | 1 | providers 型別（含未使用/未收斂例外）待收斂 | T440（T427-followup） |
| `engine.parser_pipeline` | 1 | pipeline 型別待收斂 | T440（T427-followup） |
| `engine.parsers.flows` | 1 | parsers 型別待收斂 | T440（T427-followup） |
| `engine.thesis.confidence` | 1 | thesis 模組型別待收斂 | T440（T427-followup） |
| `engine.validator.rules` | 1 | validator rules 型別待收斂 | T440（T427-followup） |
| **合計** | **175** | — | — |

追蹤任務：`T440-mypy-baseline-followup`（T427-followup，清除上述 overrides）。



# Golden dataset 種子與 170 條實跑（T429，2026-12-18）

## 根因與決策

| 項目 | 說明 |
|------|------|
| 症狀 | `tests/integration/test_golden.py` 每條 parametrized 測試皆使用乾淨空 DB，找不到 2330 Claim 而全部 `pytest.skip`（170 skipped），沒有真正驗到 golden 數值。 |
| 決策 | 新增 `tests/fixtures/golden_2330.py::seed_2330(conn)`：只從 repo 內 tracked fixtures 經正式 parser（`parse_mops_html_monthly_revenue`、`parse_mops_api_statement`、`parse_twse_openapi_statement`、`build_quarter_claims`）與 Repository 種入 Evidence/Claim；`seeded_repo` fixture 在每條測試交易內呼叫 seed。無網路、不讀 `scripts2/`、不直接 INSERT golden 值。 |
| 月營收覆蓋 | 使用 34 個 tracked `t05st10_ifrs_2330_*.html`（2024-01..2026-10）覆蓋全部 75 條月營收 golden；`t187ap05_L.json.gz` 僅含 11510 當期快照，不足以覆蓋歷史月份。 |
| 財報覆蓋 | 綜合損益表/現金流量表使用 tracked MOPS API JSON（`t164sb04_2330_*.json`、`t164sb05_2330_*.json`）與 OpenAPI `t187ap06_L_ci_2330_115Q3.json`；2026Q3 累計毛利率走 OpenAPI 原始比率，其餘 MOPS 衍生毛利率換算為 TWD 整數後以 `ROUND_HALF_UP` 量化至 4 位小數（對齊 MOPS 二位小數百分比揭露誤差）。 |
| 口徑並存 | 同一 metric/period 可能同時存在年度、Q4 單季、累計等不同口徑 Claim（例如 `g-034` 年度營收與 `g-fetch-2024-12-31-revenue_quarterly_single_q4` Q4 單季；2026Q3 單季與累計）。`test_golden_entry` 改為取出該 metric/period 全部 VERIFIED candidates 後以 value-aware 精確匹配，不再取第一筆；找不到 Claim 改 `pytest.fail` 揭露 `entry_id`/golden/DB 值。 |
| 冪等 | Evidence 以 `(source_id, source_url, content_hash)` 去重、evidence_id 用 fixture 相對路徑 uuid5 決定；Claim 以語意簽章（evidence_id/metric/period/value/unit）比對既有資料，重跑不新增重複 Claim 或 Evidence；所有 seed Claim 為 VERIFIED、無 INSUFFICIENT_DATA，`published_at <= 2026-11-23`。 |
| golden 值修正 | `g-fetch-2025-12-31-gross_margin_q4` 由 `0.6232` 修正為 `0.6233`：2025 Q4 單季營業毛利 = 年度 2,281,293,979 仟元 − 前三季 1,629,307,143 仟元 = 651,986,836 仟元，Q4 單季營收 = 1,046,090,421 仟元，精確比率 0.623260497… 四捨五入至 4 位為 0.6233；原值與精確欄位比值不符。 |
| 測試結果 | `uv run pytest tests/integration/test_golden.py -q`：172 passed、0 skipped（170 條 golden + 摘要 + 冪等測試）；全套 `uv run pytest -q`：915 passed、0 failed、0 error、0 skipped。 |

## 已知限制

- 種子僅涵蓋 2330 且有 tracked fixture 的期間（月營收 2024-01..2026-10；財報 2023 年度..2026Q3）；新增其他標的或期間的 golden 條目時，須先補 tracked fixture，測試缺 Claim 會 fail 而非 skip。
- `seed_2330` 目前於每條 parametrized 測試各執行一次（交易隔離需求）；若 golden 條目持續增加，整合測試耗時優化由 T439 追蹤。
