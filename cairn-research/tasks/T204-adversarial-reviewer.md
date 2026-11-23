---
github_issue: N/A
title: Adversarial Reviewer(異質模型)與結構化問題清單(engine/agents/reviewer.py)
type: feat
priority: medium
status: pending
depends_on:
- T101-llm-router
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T204 - Adversarial Reviewer

## 目標
以不同模型家族審查推理，找出遺漏與過度推論。輸出 schema 為下游契約固定（語意不可變）。

## 驗收標準
- [ ] 輸入：`MemoDraft`、其引用的 Claim 清單（含 tier 與 stance）、Thesis 提案、Metrics 摘要；使用 `reviewer` role（T-101 啟動檢查已確保異質家族）
- [ ] 輸出 schema：`issues[{type: unsupported|overreach|missing_alternative|missing_counter|numeric_doubt|temporal_doubt|source_weak, severity: blocking|major|minor, target{section, block_index}, claim_ids, note, needed_evidence[]}]`
- [ ] 處理規則：`blocking` → 備忘錄標記 `REVIEW_BLOCKED`，觸發一次修訂（Synthesizer 帶 issues 重產 draft）；仍有 blocking → 發佈時於文首列出未解問題，且相關 Thesis 的信心上限降為 LOW；`major`/`minor` → 附於備忘錄「審查意見」段落
- [ ] Reviewer 無權修改 Claim、Thesis、Metrics；其輸出只能引用既有 claim_id（程式驗證，不存在者丟棄）
- [ ] 評測集 `eval/reviewer/`：植入 10 個缺陷草稿（未引用結論、過度推論、遺漏明顯替代解釋、使用 T2 當數值依據、引用未來資料等），計算偵測率
- [ ] 測試：schema、處理規則、不存在的 claim_id 被丟棄
- [ ] 驗收：植入缺陷偵測率 ≥ 80%（live）；無 blocking 漏放到發佈狀態

## 備註
規格：RESEARCH_LOOP §7.2、PHASE2 T-204。D-6 決策：Reviewer 異質性不可改（降低相關性錯誤）。語意矛盾確認也使用 reviewer 獨立判斷（T-304 C）。