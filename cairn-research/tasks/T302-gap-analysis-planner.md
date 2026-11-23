---
github_issue: N/A
title: Gap Analysis(確定性)與 Planner(LLM)(engine/planner/)
type: feat
priority: medium
status: pending
depends_on:
- T301-anomaly-rules
- T205-daily-rerun
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T302 - Gap Analysis 與 Planner

## 目標
系統自己能發現缺口 → 提出可驗證的研究問題；優先級、dedup、預算由程式決定，LLM 無權。交付 `engine/planner/gaps.py`、`engine/planner/planner.py`、`staleness.yaml`、`thesis_weights.yaml`、`budgets.yaml`、migration `0014_task_events.sql`（含 research_task 擴充）與 `0015_hypothesis.sql`。Planner 輸出 schema 為下游契約固定（語意不可變）。

## 驗收標準
- [ ] Gap 類型與判定：`THESIS_NO_EVIDENCE`（Thesis 沒有任何 supports Claim，或僅 PROPOSED/T3）；`THESIS_STALE`（最近重評距今 > 該類型期望週期，staleness.yaml）；`DATA_STALE`（某 metric 最新資料期間落後於預期公告週期：月營收 > 45 天、季報 > 90 天等 [暫定]）；`OPEN_CONTRADICTION`（contradiction.status=OPEN）；`ABANDONED_TASK`（近 30 天 ABANDONED 且原因為預算耗盡）；`COUNTER_PASS_MISSING`（Thesis 有提案但未完成反證回合）
- [ ] Planner（LLM）輸入：`signals[]`、`gaps[]`、相關 Thesis（狀態/條件/連結 Claim 摘要）、近期已完成任務標題（避免重複）；輸出 schema：`tasks[{signal_refs, gap_refs, question, hypotheses[{statement, would_support, would_refute}], required_evidence, research_actions, rationale}]`
- [ ] 程式後處理：`research_actions` 必須屬固定列舉（`collect_historical_data|calculate_growth_rates|compare_industry_peers|search_management_explanations|search_news|find_counter_evidence|check_filings|check_flows`），未知值丟棄；`required_evidence` 必須屬受控詞彙
- [ ] 優先級由程式指派：取關聯 Signal 的最高嚴重度；無 Signal 的 Gap 依類型表（`OPEN_CONTRADICTION`→P1、`THESIS_NO_EVIDENCE`→P2、其餘 P3）；Planner 不得變更（以測試證明）
- [ ] `dedup_key` 由程式計算：`hash(symbol + sorted(signal.dedup_key) + sorted(gap 類型與目標))`；冷卻期（預設 7 天）內同 key 不建立，除非出現新的 VERIFIED Claim 於相關 metric
- [ ] 排序分數（修正 RESEARCH_LOOP §4 的乘積公式，避免任一項為 0 時整體為 0）：`score = 0.40×impact + 0.35×uncertainty + 0.25×staleness`；impact = 關聯 Thesis 權重和（thesis_weights.yaml 依 kind）正規化；uncertainty = LOW 1.0 / MEDIUM 0.6 / HIGH 0.2、UNVERIFIED 視為 1.0；staleness = min(資料年齡/預期週期, 3)/3；權重係數由 T-306 檢視後調整並更新 RESEARCH_LOOP.md
- [ ] 預算依優先級與任務類型從 `budgets.yaml` 配置（P0 較高）
- [ ] 一次 Planner 呼叫最多產生 N 個任務（預設 5）；超出者依 score 截斷
- [ ] 建立 `research_task`（status=QUEUED）與 `hypothesis` 紀錄；`task_event` 記錄來源 Signal/Gap；`research_task` 擴充 `parent_task_id`、`depth`、`signal_ids`、`cooldown_until`、`budget_used`、`abandon_reason`
- [ ] 測試（FakeLLM）：各 Gap 判定；列舉外動作被丟棄；優先級不受 LLM 影響；dedup 與冷卻期；截斷；分數計算
- [ ] 驗收：人工評分（T-306 評分表）通過

## 備註
規格：RESEARCH_LOOP §1/§4/§5、PHASE3 T-302。原則：線索由規則與資料產生，LLM 只把線索轉成問題與假設。`insufficient_data` 與 `not_found` 的輸出義務由 Researcher（T-105）與風險反證（T-304）落實。