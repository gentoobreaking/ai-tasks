---
github_issue: N/A
title: 修正矛盾分類 supersedes 查詢與 reassess 只處理 OPEN 訊號
type: fix
priority: high
status: pending
depends_on:
- T404-test-suite-red-remediation
- T405-thesis-claim-link-production-flow
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
blocked_on: []
---

# T426 - 修正矛盾分類 supersedes 查詢與 reassess 規則

## 目標
讓矛盾分類真正依 `evidence.supersedes` 判斷 restatement，而不是「evidence_id 不同就當重編」；並讓 Thesis 重評只由 OPEN 矛盾觸發，避免 RESOLVED 訊號把 Thesis 打成 CHALLENGED。

## 現狀分析
- `engine/contradiction/detect.py:74-81`：只要兩筆 Claim 的 `evidence_id` 不同且 basis 相同，就直接回傳 `restatement`，沒有查 `evidence.supersedes`。
- 因 `restatement` 在 `CAUSE_RESOLVABLE` 中，訊號被標為 `RESOLVED`；結果不同來源、同 tier 的真矛盾幾乎永遠不會進入 OPEN。
- 依 `docs/PHASE3_TASKS.md:175-178`，restatement 必須是「其中一筆 supersedes 另一筆的 Evidence」；`source_error` 則是 T0/T1 對 TD/T2/T3 且超過容差。目前 `source_error` 只比 T0/T1 vs T2/T3，漏掉 TD，且 restatement 規則優先於 source_error，會把真正的來源錯誤吃掉。
- `engine/thesis/reassess.py:110-125` 把 `detect_contradictions()` 回傳的所有訊號都視為反證，包含 status=RESOLVED 的 definition/period/restatement/source_error；與「OPEN 矛盾」語意不一致。
- 現有 `tests/unit/test_contradiction_detect.py` 的 restatement 測試使用相同 evidence_id，測不到真正 supersedes 路徑。

## 實作計畫
1. 在 `engine/contradiction/detect.py` 增加可注入的 supersedes 解析介面，例如：
   - `classify_cause(..., evidence_supersedes: Mapping[UUID, UUID | None] | None = None)`。
   - `detect_contradictions(..., evidence_supersedes: Mapping[UUID, UUID | None] | None = None)`。
   - 或傳入 `Callable[[UUID], UUID | None]` resolver；優先選擇不需 DB 的 mapping，方便單元測試。
2. 重排分類順序並修正規則：
   - basis 不同 → definition。
   - period 不同 → period。
   - 只有當 `evidence_supersedes[claim_a.evidence_id] == claim_b.evidence_id`（或反向）→ restatement。
   - 一筆 tier ∈ {T0,T1}、另一筆 ∈ {TD,T2,T3} 且 diff > tolerance → source_error。
   - 其餘 → unknown（保持 OPEN）。
3. 在生產呼叫端（`engine/loop/cycle.py`、`engine/thesis/reassess.py`）從 repo 取得相關 evidence 的 supersedes 對照，傳入 `detect_contradictions`；避免 N+1 查詢，可一次查詢涉及的 evidence_id。
4. `engine/thesis/reassess.py` 只保留 `signal.status == "OPEN"` 的訊號；更新 docstring 與理由字串，明確說明 RESOLVED 不觸發 CHALLENGED。
5. 補測試：
   - 不同 evidence_id、無 supersedes、同 tier → unknown/OPEN。
   - 新 evidence supersedes 舊 evidence → restatement/RESOLVED。
   - T0 vs T2 且超容差 → source_error。
   - T0 vs T1 超容差 → unknown（同為高 tier）。
   - reassess：OPEN unknown → CHALLENGED；RESOLVED definition/period/restatement/source_error → 不變。
6. 更新 `docs/PHASE3_TASKS.md` 或 `docs/known_gaps.md` 中關聯說明（若與實作有落差）。

## 驗收標準
- [ ] `classify_cause` 在 evidence_id 不同但無 supersedes 關係時，不再回傳 restatement。
- [ ] 真正 supersedes 的 evidence 對仍回傳 restatement，且訊號 status=RESOLVED。
- [ ] T0/T1 vs TD/T2/T3 超容差回傳 source_error；同為 T0/T1 或同為低 tier 回傳 unknown。
- [ ] `reassess_thesis` 只對 status=OPEN 的訊號建立 CHALLENGED 版本；RESOLVED 訊號不改變狀態。
- [ ] 新增至少 6 個分類測試與 2 個 reassess 測試，涵蓋上述正反例。
- [ ] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若規格其實允許 RESOLVED 訊號觸發重評，需先在使用者層級確認並改規格；預設依 `docs/RESEARCH_LOOP.md:132`「可由程式解決並標記 RESOLVED」與 OPEN 矛盾區分。
- `engine/loop/cycle.py` 步驟 8 已接線 reassess（T404），修改時需保留冪等的 contradiction 寫入。
- 對應 T-304、T-201 反證回合。
