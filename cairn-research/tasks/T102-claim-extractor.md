---
github_issue: N/A
title: Claim Extractor(LLM 路徑)與文字擷取(text_artifact,逐字驗證)
type: feat
priority: high
status: pending
depends_on:
- T007-financials-parser
- T101-llm-router
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T102 - Claim Extractor（LLM 路徑）與文字擷取

## 目標
從非結構化文件（法說會簡報/逐字稿、年報、重大訊息、新聞）擷取可驗證的 Claim 提案。交付 `engine/parsers/text_extract.py`（PDF/HTML → 純文字 + offset map）、`engine/agents/claim_extractor.py`、prompts、migration `0008_text_artifacts.sql`。

## 驗收標準
- [ ] 文字擷取：產出純文字與「文字位置 ↔ 原始位置（頁碼/HTML 節點）」的 offset map，存入 `text_artifact`（`artifact_id, evidence_id, extractor, extractor_version, text_hash, text_uri, offset_map_uri, created_at`；append-only）；同一 Evidence 與同一 extractor 版本只擷取一次
- [ ] 切塊：依段落/頁切塊（上限約 3,000 tokens，重疊 10%），每塊保留絕對字元 offset
- [ ] 擷取 schema：`proposals[{metric, period{start, end}, value_text, value_num/unit, basis, quote, char_start, char_end, confidence_note}]`
- [ ] 逐字驗證（必做，程式）：`text[char_start:char_end] == quote`（正規化空白後比對）；不符 → 丟棄該提案並記錄；通過者以 `span_ref={artifact_id, char_start, char_end, quote_hash}` 入庫，`extraction_method='llm'`、`status='PROPOSED'`
- [ ] LLM 允許擷取的 metric 只限定性詞彙：`mgmt_guidance`、`capacity_statement`、`customer_demand_statement`、`competitor_progress`、`policy_event`、`risk_event`；數值型財務 metric 不得由 LLM 擷取，LLM 提出者一律丟棄
- [ ] 擷取內容含數字的定性 Claim（例如指引區間）以 `value_text` 保存原句；數值化須另走「人工確認」流程（Phase 1 不做，記錄為已知缺口 docs/known_gaps.md）
- [ ] 重複提案（同 evidence、同 metric、同 quote）去重
- [ ] 自由文字只能進入 `note`/`rationale`/`confidence_note` 欄位，不得進入結構化欄位（§0.1.2）
- [ ] 測試：offset 對應、逐字驗證通過與失敗案例、金融術語邊界（百分比與區間）、非法 metric 丟棄、數值型 metric 丟棄、重複去重
- [ ] 驗收：對 3 份真實法說會/年報 fixture，抽樣人工檢視 ≥ 30 條提案，逐字驗證通過率 100%（失敗者已被丟棄）；人工判斷「語意符合原文」比例 ≥ 90%（結果記錄於 PR）

## 備註
規格：PHASE1 T-102、§0.1 通用規則、決議 1/4。PDF 擷取工具由實作者評估後選定，結果與理由寫入 PR；版面複雜時保留 OCR 備援。parser 路徑（結構化財報/月營收）沿用 T-007，本任務只做 LLM 路徑。