---
github_issue: N/A
title: 反證回合(完整版)與矛盾偵測/分類(engine/contradiction/)
type: feat
priority: medium
status: pending
depends_on:
- T103-deterministic-validator
- T105-researcher-roles
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T304 - 反證回合與矛盾偵測/分類

## 目標
強制反證回合 + 確定性/語意矛盾處理。反證回合輸出 schema 為下游契約固定（語意不可變）。

## 驗收標準
- [ ] A. 反證回合（`risk_counter` 完整版）：觸發 = 任何 Thesis 轉換提案產生前，以及 P0/P1 任務完成前
- [ ] 輸出 schema：`{thesis_id, strongest_counter_argument, required_evidence[], search_log[{query, tool, result_evidence_ids}], found_claim_ids[], key_discriminating_data[], not_found[]}`
- [ ] 程式檢查 `counter_pass_done`：`search_log` 至少 K（預設 3）次不同查詢且涵蓋 ≥ 2 種工具；`not_found` 項目必須對應到 `search_log` 的查詢；`found_claim_ids` 皆存在；通過 → 設定旗標（影響信心上限）；失敗 → 旗標為 false，Thesis 信心上限 LOW
- [ ] B. 確定性矛盾偵測（`engine/contradiction/detect.py`）：對同 `(symbol, metric, period, basis)` 的 VERIFIED Claim，差異超過容差 → `contradiction(detected_by='rule')`
- [ ] cause 分類（程式優先順序）：(1) basis 不同（合併/個體、累計/單季、單位）→ `definition`；(2) 期間不一致 → `period`；(3) 其中一筆 `supersedes` 另一筆的 Evidence → `restatement`；(4) 一筆為 T0/T1、另一筆為 T2/T3 且差異超過容差 → `source_error`（較低 tier 視為可疑）；(5) 其餘 → `unknown`
- [ ] `definition|period|restatement|source_error` 可由程式標 `RESOLVED` 並附說明；`unknown` 保持 OPEN
- [ ] C. 語意矛盾（定性 Claim）：LLM（researcher role）輸入同一 Thesis 相關的定性 Claim 清單（上限 N=40），輸出候選配對 `pairs[{claim_a, claim_b, same_proposition, rationale}]`；程式檢查兩 Claim 存在、VERIFIED、同 symbol、期間重疊；確認由 reviewer（異質模型）獨立判斷是否真為矛盾；兩者皆同意 → 建立 `contradiction(detected_by='llm', cause='unknown', status='OPEN')`
- [ ] `real_divergence`：無法由程式或 Reviewer 解決者，衍生 hypothesis 任務（受 T-303 限制），目標是找「可區分不同解釋的關鍵資料」
- [ ] 備忘錄必列出 OPEN 矛盾，不得合併掩蓋（強化測試）
- [ ] 測試：反證回合完整性檢查；cause 分類每條規則；語意矛盾需雙模型確認；不存在的 claim_id 丟棄；OPEN 矛盾出現在備忘錄
- [ ] 驗收：T-306 的矛盾資料集找出率 ≥ 90%、cause 分類正確率 ≥ 80%（負例不觸發）

## 備註
規格：RESEARCH_LOOP §8/§9、PHASE3 T-304 與決議（獨立來源採叢集計算，T-209；語意矛盾確認的 reviewer 需不同家族）。未完成反證回合，Thesis 信心上限為 LOW（全域規則，T-201 信心計算據此實作）。