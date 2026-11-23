---
github_issue: N/A
title: as_of 重播工具與前視違規檢查器、每日完整性任務(engine.integrity)
type: feat
priority: medium
status: pending
depends_on:
- T010-restatement-replay-tests
- T202-research-versioning
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T203 - as_of 重播與前視違規檢查

## 目標
能以過去任一 `as_of` 重現當時的確定性視角，並證明沒有前視。重播對象限定「確定性管線」：Claim 可見性、Metrics、Thesis 條件評估、Anomaly 規則；已發佈的歷史備忘錄以保存版本為準，不重生成。

## 驗收標準
- [ ] `engine/eval/replay.py`：`replay(symbol, as_of_list) -> ReplayReport`；對每個 as_of 計算可見 Claim 集、Metrics、Thesis 條件評估結果
- [ ] `check_temporal(claims_or_versions, as_of)`（T-010 已有基礎）擴充至掃描每個 research_version 引用的所有 Claim、Metrics 輸入、Thesis 連結
- [ ] 每日完整性任務 `engine.integrity.run`：hash chain 驗證 + 全部 research_version 的前視掃描 + 不變條件 1–6 的 SQL 檢查；結果寫 `audit_log`，失敗非零 exit
- [ ] 重播一致性測試：對 5 個歷史 as_of，重播結果與「當時實際保存的 thesis_snapshot 的條件評估」比對（確定性部分一致）
- [ ] 測試/驗收：重播任意 as_of 前視違規 = 0；完整性任務可偵測人工植入的違規（測試用）

## 備註
規格：PHASE2 T-203。對應 KPI：Temporal Violations = 0（RESEARCH_LOOP §12）。歷史重播評估禁止作為預測準確度證據（§12 預測追蹤規則），T-402 沿用此界線。