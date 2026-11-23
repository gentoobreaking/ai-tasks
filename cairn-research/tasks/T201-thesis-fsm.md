---
github_issue: N/A
title: Thesis FSM、條件 DSL 評估器、信心規則與 Gate CLI(engine/thesis/)
type: feat
priority: medium
status: pending
depends_on:
- T103-deterministic-validator
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T201 - Thesis FSM、條件評估器、信心規則

## 目標
假設的狀態機由程式執行；LLM 只能「提案」。交付 `engine/thesis/fsm.py`、`engine/thesis/conditions.py`、`engine/thesis/confidence.py`、`engine/thesis/proposals.py`、migrations `0009_gate_request.sql` 與 `0012_thesis_proposal.sql`。

## 驗收標準
- [ ] 條件 DSL：`{"all_of":[{"metric","op",">=","value":"0.55","periods":2,"basis":{...}}, {"any_of":[...]}]}`；運算子 `> >= < <= == between`；邏輯 `all_of`/`any_of`/`not`；`value` 以字串 Decimal 表示、比較不使用 float；`periods` 要求最近 N 個期間皆成立（連續）
- [ ] `evaluate(cond, symbol, as_of, repo) -> EvalResult{satisfied: bool|UNKNOWN, details, input_claim_ids}`；缺資料 → `UNKNOWN`，不得當作 false 或 true
- [ ] FSM `apply(proposal, as_of) -> TransitionResult`：提案含 `thesis_id`、`to_state`、`reason`、`claim_ids`；程式檢查轉換合法（DATA_MODEL §5 轉換表）、引用 Claim 皆 VERIFIED 且 `published_at <= as_of`、→ SUPPORTED 需 validation_conditions satisfied、→ INVALIDATED 需 invalidation_conditions satisfied；不通過 → `Rejected(reason_code)` 並寫 `audit_log`
- [ ] Gate 判定：屬「需人工」的轉換建立 `gate_request(PENDING)`，狀態不變直到核准；CLI `python -m engine.thesis gate list|approve <id>|reject <id> --note`；逾時（預設 72 小時）視為駁回並維持原狀態（決議 5）
- [ ] `condition_mode`：`auto`（依條件評估，既有設計）/ `manual`（條件為 null；程式不自動轉換狀態，任何轉換提案一律建立 `gate_request`，核准後才套用；仍需引用 Claim 與 `change_reason`）——對應 `theses_2330_DRAFT.yaml` 的定性假設（決議 3）
- [ ] 衍生 Metrics 註冊：`theses_2330_DRAFT.yaml` 使用的 `revenue_monthly_yoy`、`ocf_to_net_income`、`capex_to_revenue`、`fcf_ttm`、`pe_percentile_5y` 等須在 Metrics registry 註冊（T-008/T-206 補齊）；未註冊者評估為 `UNKNOWN`
- [ ] 信心等級（純程式）：HIGH = ≥2 個獨立來源的 VERIFIED 支持 Claim 且 ≥1 來自 T0/T1、已完成反證回合、無 OPEN 矛盾；MEDIUM = ≥1 個 T0/T1 的 VERIFIED 支持 Claim 且已完成反證回合；LOW = 其餘；獨立來源以 T-209 的證據叢集計算；LLM 無權指定信心
- [ ] Thesis 建立：初始假設集由使用者編輯 `theses/2330.yaml`（statement、kind、validation/invalidation 條件），CLI `python -m engine.thesis seed theses/2330.yaml` 建立（版本 1，state=UNVERIFIED）；LLM 可提出 `NEW` 提案（寫入 `thesis_proposal`），必須人工核准才建立
- [ ] 每次狀態/信心變動寫入新 `thesis_version`，`change_reason` 必填，`thesis_claim_link` 至少一筆（不變條件 6）
- [ ] 測試：DSL 解析與評估（含 UNKNOWN 傳遞、連續期間、between、巢狀邏輯）；FSM 每條合法/非法轉換；Gate 建立與逾時；信心等級邊界案例；同輸入同輸出
- [ ] 驗收：不變條件 6 測試通過；LLM 路徑無法直接改變狀態（僅能提案，以測試證明）

## 備註
規格：DATA_MODEL §5、PHASE2 T-201 與決議 3/5。外部依賴：`docs/theses_2330_DRAFT.yaml` 候選集（已附於 docs/）須經使用者審閱修改核可後才 seed；未核可時先以 schema/CLI/測試完成，seed 留待核可。P0 事件導致的轉換進入 INVALIDATED 或 SUPPORTED→CHALLENGED 需人工確認（Gate, RESEARCH_LOOP §13）。