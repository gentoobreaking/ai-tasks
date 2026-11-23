---
github_issue: N/A
title: Researcher(5 roles)與工具綁定(engine/agents/,僅經 Gateway/Repository)
type: feat
priority: high
status: pending
depends_on:
- T102-claim-extractor
- T104-prompt-injection-defense
- T108-flows-provider
- T109-news-event-sources
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T105 - Researcher（5 roles）

## 目標
單一 Agent 程式、五種角色設定，蒐集證據並提交 Claim 提案。交付 `engine/agents/researcher.py`、`engine/agents/roles/<role>.yaml` 五份。輸出 schema（ResearcherOutput）為下游契約固定（語意不可變）。

## 驗收標準
- [ ] 角色設定檔：`engine/agents/roles/<role>.yaml` 含 `role`、`prompt`（如 `researcher_fundamentals@1`）、`allowed_tools`、`output_schema`、`max_steps`、`budget{tokens, fetches, searches}`
- [ ] 五角色：`fundamentals`（財報/月營收/估值）、`industry`（產業/供應鏈/競爭者）、`events`（公告/法說會/新聞）、`market_flow`（股價/法人/融資/量）、`risk_counter`（全部唯讀，專責反證；Phase 1 先做基本版，完整反證回合在 T-304）
- [ ] 工具（皆經 Gateway/Repository，參數驗證）：`get_metric(metric, period, as_of)` 回傳 Metrics 結果與 input_claim_ids；`list_claims(metric?, period?, status?)`；`search_evidence(query, as_of)` 以 SQL 全文檢索（`tsvector`/`pg_trgm`，Phase 1 不做向量檢索）；`web_search(query)` 經 Gateway 的新聞/網頁搜尋 provider（T-109），結果入庫為 T2/T3 Evidence 後才回傳；`fetch_document(url)` 經 Gateway 抓取並入庫，回傳 evidence_id 與已擷取文字
- [ ] 輸出 schema：`{role, findings[{statement_key, claim_ids, note}], new_evidence_ids, open_questions[], insufficient_data[{topic, why}]}`
- [ ] Researcher 不直接寫 DB：工具呼叫皆經 Gateway/Repository API；擷取新 Claim 走 T-102 並由 T-103 驗證
- [ ] `findings.claim_ids` 必須指向存在且 VERIFIED（或明示 PROPOSED 並標記）的 Claim；程式驗證，不存在者丟棄並記錄
- [ ] 找不到資料時必須輸出 `insufficient_data`；提示詞明確禁止推測（評測見 T-110）
- [ ] `run_role(role, symbol, as_of, trace_id)` 與 `run_all_roles(symbol, as_of)`（循序執行，結果合併）
- [ ] 步數、token、fetch、search 上限強制執行（沿用 T-101 的 `BudgetHandle`）
- [ ] 測試（FakeLLM）：工具白名單、參數驗證（非法 URL/期間）、不存在的 claim_id 被丟棄、預算超限、`insufficient_data` 流程、角色設定載入錯誤
- [ ] 驗收：對 2330 以錄製 cassette 完成五個角色的端到端執行，產出可被 Synthesizer 使用的 Claim 集合

## 備註
規格：ARCHITECTURE §5（Researcher 角色設定）、PHASE1 T-105。depends_on 含 T-108/T-109 是依 PHASE1 §0.3 執行順序圖（「資料補強，可與 T-102 並行」→ 匯入 T-105 前的分支）。Researcher 無寫入 DB 權限（ARCHITECTURE §7）。