---
github_issue: N/A
title: Thesis 穩定性測試套件(無合理理由不改變觀點)
type: test
priority: medium
status: pending
depends_on:
- T205-daily-rerun
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T207 - Thesis 穩定性測試套件

## 目標
證明「沒有合理理由不會改變觀點」。交付 `tests/integration/test_thesis_stability.py`。

## 驗收標準
- [ ] 同資料同設定連跑兩次：狀態/信心/版本不變
- [ ] 加入與所有 Thesis 無關的 Evidence：Thesis 全無變動
- [ ] 加入僅 T3 來源的支持性 Claim：信心不提升
- [ ] 加入一個 T0 反證 Claim：相關 Thesis 轉為 CHALLENGED（或依條件），且產生 diff
- [ ] 反證被標記為 REJECTED 後：狀態不應因該反證而改變
- [ ] LLM 輸出改為任意內容（以 FakeLLM 隨機化）：FSM 結果仍只取決於程式規則與引用 Claim
- [ ] 全數通過；「無新證據時 Thesis 狀態變動 = 0」

## 備註
規格：PHASE2 T-207。此套件是 Phase 2 總驗收「隔日續跑不重複、不覆蓋」與 KPI Thesis Stability = 0 的證據。