---
github_issue: N/A
title: Deterministic Validator 完整版(V01–V08,engine/validator/)
type: feat
priority: high
status: pending
depends_on:
- T008-metrics-engine
- T102-claim-extractor
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T103 - Deterministic Validator（完整版）

## 目標
取代 Phase 0 的 `auto_verify`，實作 RESEARCH_LOOP §7.1 全部檢查。交付 `engine/validator/`（每檢查碼獨立可測）。介面簽名為下游契約固定（語意不可變）。

## 驗收標準
- [ ] 介面：`validate(claim: ClaimRecord, *, as_of: datetime, repo: Repository) -> ValidatorReport`；`ValidatorReport = {passed: bool, checks: [{code, passed, detail}], next_status: ClaimStatus}`
- [ ] V01_SCHEMA：metric 屬受控詞彙；value/unit/basis 完整
- [ ] V02_TIER：數值 Claim 的 effective_tier ∈ {T0,T1}；LLM 擷取之定性 Claim 允許 T1/T2 但信心上限見 DATA_MODEL §5
- [ ] V03_SPAN：parser 欄位路徑存在於快照；LLM 路徑逐字驗證通過
- [ ] V04_RECOMPUTE：衍生指標由 Metrics Engine 重算，差異 ≤ 容差
- [ ] V05_UNIT_PERIOD_BASIS：單位換算、單季/累計、合併/個體一致
- [ ] V06_TEMPORAL：`published_at <= as_of`；所用重編版本在 as_of 時已公開
- [ ] V07_CROSS_SOURCE：與同 key 的其他 VERIFIED Claim 比對；差異超過容差 → 建立 `contradiction`（status=OPEN, cause=unknown, detected_by='rule'），不阻擋本 Claim，但標記於報告
- [ ] V08_INJECTION：Evidence 未帶 `untrusted_flags` 的高風險旗標，否則不得從 `PROPOSED` 晉升
- [ ] `next_status` 規則：V01–V06、V08 全通過 → `VERIFIED`；任一失敗 → `REJECTED`（附失敗碼）；資料缺漏無法判定 → `INSUFFICIENT_DATA`
- [ ] 容差集中於 `validator.yaml`（版本化）
- [ ] 批次介面 `validate_pending(symbol, as_of)`：冪等、寫 `audit_log`
- [ ] 移除 `auto_verify` 的使用處（保留檔案並標註 deprecated 一個版本週期）
- [ ] 測試：每個檢查碼的通過/失敗案例；衝突觸發 contradiction；狀態轉換合法性（與 T-002 trigger 一致）；確定性（同輸入同輸出）
- [ ] 驗收：Phase 0 所有 parser Claim 重新驗證後狀態與 `auto_verify` 一致（或有明確解釋的差異）

## 備註
規格：RESEARCH_LOOP §7.1、PHASE1 T-103。產出者不驗證自己（P6）：Validator 只吃 Claim 記錄與 Repository，不呼叫 LLM。LLM 擷取的數值 Claim 須與 T0/T1 結構化資料交叉核對（§7.3），無法核對維持 PROPOSED。