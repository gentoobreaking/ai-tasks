---
github_issue: N/A
title: Phase 2 整合評測與文件(10 個合成交易日模擬)
type: test
priority: medium
status: pending
depends_on:
- T203-replay-integrity
- T204-adversarial-reviewer
- T205-daily-rerun
- T206-valuation-scenarios
- T207-thesis-stability-tests
- T209-source-independence
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T208 - Phase 2 整合評測與文件

## 目標
以 2330 合成資料模擬 10 個連續交易日，自動化執行 `daily`，輸出時間軸報告，證明 Phase 2 總驗收。

## 驗收標準
- [ ] 模擬腳本：2330 合成資料（明確標註 synthetic）含一次財報重編、一次反證、一次估值假設變更；自動化執行 `python -m engine.run daily`，輸出時間軸報告（每 as_of 的版本、狀態、diff 摘要）
- [ ] Phase 2 總驗收全項通過：隔日續跑不重複、不覆寫（版本 vN+1，vN 保留）；重播任一 as_of 前視違規 = 0；無新證據時 Thesis 狀態變動 = 0；不變條件 3、4、6 測試通過且完整性任務可偵測植入違規；Reviewer 植入缺陷偵測率 ≥ 80%；估值假設全部有版本、可追溯
- [ ] `docs/known_gaps.md` 更新
- [ ] PHASE2 附錄未決問題逐項回寫結論（或記錄為已知限制）
- [ ] `make check` 全綠

## 備註
規格：PHASE2 T-208 與總驗收清單。T-209（來源獨立性）雖非總驗收項目，但其叢集結果影響信心計算，列入依賴以確保整合時行为一致。