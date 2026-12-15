---
github_issue: N/A
title: 修復 thesis_claim_link 無生產流程寫入（Thesis 版本建立時同步寫入支持/反對 Claim 連結）
type: fix
priority: high
status: done
depends_on:
- T403-kpi-dashboard-alerts
- T404-test-suite-red-remediation
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T405 - 修復 thesis_claim_link 無生產流程寫入

## 完成摘要
在 Thesis 版本建立時同步寫入 `thesis_claim_link`（支持/反對 Claim 連結 + stance），修復 `docs/known_gaps.md` 與 `engine/metrics/kpi.py` 標記的結構性缺口，讓 KPI「Evidence Coverage」能真正生效。

變更重點：
- `engine/store/repository.py`：
  - `create_thesis_version` 新增 `claim_links` 參數（`list[tuple[claim_id, stance]]`），建立版本後同步寫入 `thesis_claim_link`（`ON CONFLICT DO NOTHING`，冪等）。
  - 新增 `get_thesis_claim_links`（回傳含 stance 的既有連結）與 `link_thesis_claims`（寫入連結）。
- `engine/thesis/reassess.py`：
  - `reassess_thesis` FSM 轉換為 `CHALLENGED` 後，將涉及 Claim 寫入 `thesis_claim_link`：既有連結保留 `stance`，新反證 claim 設 `'contradicts'`。
- `tests/integration/test_thesis_stability.py`：
  - 新增 `test_reassess_writes_thesis_claim_link_stance` 驗證支持性 claim stance=`supports`、反證 claim stance=`contradicts` 皆正確寫入。
- `docs/known_gaps.md`：
  - 移除 Evidence Coverage「結構性缺口」標記（現已透過 T-405 接線）。

## 驗收結果
- [x] `uv run pytest -q`：0 failed、0 error（519 passed、170 skipped；新增 1 測試）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動
- [x] `create_thesis_version` 傳入 `claim_links` 後，`thesis_claim_link` 有對應資料
- [x] `reassess_thesis` 轉換為 CHALLENGED 後，支持性 claim stance='supports'、反證 claim stance='contradicts' 皆寫入
- [x] 現有呼叫者（run.py seed、test_kpi.py）不受新增可選參數影響（測試皆通過）
- [x] `docs/known_gaps.md` 移除 `thesis_claim_link` 無生產流程寫入的缺口描述
- [x] commit 訊息 `fix(T405): ...`

## 相關 commit
- `2265d08` fix(T405): 接線 thesis_claim_link 生產流程（Thesis 版本建立時同步寫入支持/反對 Claim）

## 備註
規格：T-201（Thesis FSM）、T-304（確定性矛盾偵測）、T-403（KPI 儀表板）、S-001（instrument/watchlist）。
歷史版本的 `thesis_claim_link` 仍為空（未回填），僅新建立版本會寫入；如需全量回填需另開任務。
