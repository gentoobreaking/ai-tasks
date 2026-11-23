---
github_issue: N/A
title: Synthesizer 兩階段(LLM draft + 程式渲染,LLM 不打數字)
type: feat
priority: high
status: pending
depends_on:
- T103-deterministic-validator
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T106 - Synthesizer 與渲染器

## 目標
由已驗證 Claim 與 Metrics 產出備忘錄，LLM 不打數字。交付 `engine/agents/synthesizer.py`、`engine/agents/renderer.py`、prompts。MemoDraft schema 為下游契約固定（語意不可變）。

## 驗收標準
- [ ] Draft（LLM）輸出 `MemoDraft` JSON：`sections[{id, blocks[{text, claim_ids, metric_refs}]}]`、`insufficient_data[{topic, why}]`
- [ ] 提示詞規定：文字中不得出現阿拉伯數字或中文數字表示的數據（日期與期間名稱除外，如「2026Q3」）；佔位符以外的數字由 T-107 檢查器擋下
- [ ] 佔位符機制：備忘錄數字一律以 `{{claim:<uuid>}}` / `{{metric:<id>}}` 表示，由渲染程式取值並格式化
- [ ] Render（程式）：千分位、單位、百分比小數位數統一規則寫入 `docs/conventions.md`；金額依量級自動切換（億/兆），內部仍為 TWD 整數（決議 5）
- [ ] 引用以腳註式 `[^claim_id]` 附在句尾；文末產生「證據清單」（claim_id、metric、期間、來源 URL、tier、published_at）
- [ ] 佔位符引用的 Claim 必須 VERIFIED 且 `published_at <= as_of`；否則渲染失敗
- [ ] `insufficient_data` 一律原樣輸出為 `INSUFFICIENT_DATA` 區塊
- [ ] 輸入給 LLM 的資料只包含：已 VERIFIED Claim（欄位 id、metric、期間、格式化值、來源 tier）、Metrics 摘要、contradiction 清單、Researcher 的 `open_questions`
- [ ] 固定段落（RESEARCH_LOOP §11）：結論摘要、Thesis 狀態表（Phase 1 先留空殼，標示「Phase 2 啟用」）、關鍵證據、矛盾與未解項、資料不足項、風險、估值與基本倍數、免責聲明（「研究參考，非投資建議」）
- [ ] 測試：佔位符渲染、非法佔位符、未驗證 Claim 被拒、格式化規則、缺資料區塊、段落完整性
- [ ] 驗收：以 cassette 產出 2330 完整備忘錄，渲染成功

## 備註
規格：RESEARCH_LOOP §11、PHASE1 T-106、決議 5。Synthesizer 只能引用已入庫、VERIFIED 的 Claim 與 Metrics Engine 輸出；LLM 不得自行打出數字進入最終備忘錄（§0.1.3）。