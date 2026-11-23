---
github_issue: N/A
title: research_version 版本管理與 diff 產生(engine/versions/)
type: feat
priority: medium
status: pending
depends_on:
- T201-thesis-fsm
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T202 - 版本管理與 diff

## 目標
每次有實質變化才建立新研究版本，舊版保留，可比較。交付 `engine/versions/`。

## 驗收標準
- [ ] `create_research_version(symbol, as_of, memo, theses, valuation)`：寫入 `thesis_snapshot`（當時每個 Thesis 的 `(thesis_id, version, state, confidence)`）、`valuation`（T-206 輸出，含全部假設參數與 assumption_set 版本）、`memo_uri`（備忘錄存 Object Storage）、`diff_from_prev`、`prev_hash`/`row_hash`（沿用 T-002）
- [ ] Diff schema：`thesis_changes[{thesis_id, from{state, confidence}, to{state, confidence}, reason, claim_ids}]`、`claims_added`、`claims_superseded`、`metric_changes[{metric, period, from, to}]`、`valuation_changes`、`new_contradictions`、`resolved_contradictions`
- [ ] 「實質變化」定義（可調設定）：(a) 任一 Thesis 狀態或信心變動；(b) 新增 ≥ 1 個 VERIFIED 的 T0/T1 Claim 且影響已連結 Thesis；(c) 估值基礎區間變動超過閾值（預設 ±5%；≥ ±15% 另需 Gate）；(d) 新增或解決矛盾。否則不建立版本
- [ ] Diff 渲染成備忘錄的「與上版差異」段落（程式渲染，數字同樣用佔位符機制）
- [ ] CLI：`engine.versions show <symbol> [--v N]`、`engine.versions diff <symbol> N M`
- [ ] 測試：版本遞增與雜湊鏈（hash chain 連續）；無變化不建立版本；各類變化觸發；diff 正確性；舊版可讀且不變
- [ ] 驗收：不變條件 3、4 測試通過

## 備註
規格：PHASE2 T-202、決議 4（±5% 建版本、±15% 需 Gate，實作中依運行資料調整）。舊版保留是隔日續跑不覆寫結論（T-205）的基礎。