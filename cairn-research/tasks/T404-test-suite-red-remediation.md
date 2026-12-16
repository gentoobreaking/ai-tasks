---
github_issue: N/A
title: 修復全套測試紅燈：instrument 註冊、Thesis 反證重評、golden 資料依賴
type: fix
priority: high
status: done
depends_on:
- T403-kpi-dashboard-alerts
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-16
blocked_on: []
---

# T404 - 修復全套測試紅燈：instrument 註冊、Thesis 反證重評、golden 資料依賴

## 完成摘要
全套 `pytest` 收乾至 **0 failed、0 error**（修改前 171 failed）；T404 完成時為 518 passed、170 skipped，後續其他任務新增測試後目前為 **620 passed、170 skipped**。三個根因皆已修復並驗證：

- **A（golden）**：`test_golden.py` 在 DB 無種子資料時改為 `pytest.skip` 並載明載入方式（T-005/T-007 匯入）；有資料時仍精確比對，不無條件 skip（170 條皆 skip，符合「無種子資料」情境）。
- **B（evidence.symbol FK）**：`test_market_providers`、`test_financial_providers`、`test_restatement_replay` 建立證據前先 `repo.upsert_instrument(InstrumentIn(...))`；未放寬 FK。
- **C（Thesis 反證重評）**：新增 `engine/thesis/reassess.py` 重評入口（contradiction 偵測 → FSM 提案 → 寫入新 `thesis_version`，CHALLENGED + LOW 信心）；`Repository` 新增 `get_thesis_claim_ids`、`has_open_contradiction_between`；`test_stability_t0_counter_claim_challenged` 改為呼叫真實重評入口；反證被標 `REJECTED` 後因僅讀取 `status="VERIFIED"` claims 而不再觸發。
- **C 接線（follow-up）**：研究迴圈步驟 8 呼叫 `reassess_thesis`；一併修正該步驟原本引用不存在的 `sig.detected_by` / `sig.contradiction_id` 的 bug，並對同一 claim pair 冪等處理避免重複建立矛盾；新增 `test_loop_contradiction_step_reassesses_thesis` 驗證（含 `max_cycles=2` 不重複降級／建立矛盾）。

## 驗收結果
- [x] `uv run pytest -q`：0 failed、0 error；skipped 僅限 golden 需種子 DB，且每筆理由明確（目前 620 passed / 170 skipped）
- [x] B：三個 provider/replay 測試於建立證據前註冊 `instrument`
- [x] C：`engine/thesis/reassess.py` 重評入口已實作；研究迴圈步驟 8 已呼叫此入口（follow-up commit）
- [x] C：T207 測試改為呼叫真實重評入口，語意不變；新增步驟 8 接線測試
- [x] A：golden 測試在無種子資料時 skip 並載明載入方式；有資料時仍精確比對
- [x] 缺口與決策寫入 `docs/known_gaps.md`（T404 區塊）
- [x] commit 訊息 `fix(T404): ...`（`fbd5081` 與 follow-up commit）

## 相關 commit
- `fbd5081` fix(T404): 修復全套測試紅燈（instrument 註冊、Thesis 反證重評、golden skip）
- 後續：`2d354c5` fix(T404): 將 Thesis 反證重評接入研究迴圈步驟 8

## 備註
規格：T-009（golden 比對）、T-207（Thesis 穩定性）、S-001（instrument/watchlist）、T-304（確定性矛盾偵測）。
`thesis_claim_link` 目前無生產流程寫入（T403 已記錄），本任務的重評入口以「連結存在」為前提；研究迴圈步驟 8 已接線，但生產流程補上連結寫入前，重評僅作用於已有連結的 Thesis，接線缺口維持揭露於 `docs/known_gaps.md`。
