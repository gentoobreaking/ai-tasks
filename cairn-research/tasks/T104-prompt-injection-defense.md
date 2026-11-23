---
github_issue: N/A
title: Prompt Injection 封裝、偵測與 20 則惡意評測集
type: feat
priority: high
status: pending
depends_on:
- T101-llm-router
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T104 - Prompt Injection 防護

## 目標
外部內容當資料、不當指令。交付 `engine/llm/untrusted.py`（封裝）、`detect_injection` 啟發式偵測器、隔離策略、輸出防護、`eval/injection/` 20 則合成惡意文件與 `eval/injection_eval.py`。

## 驗收標準
- [ ] `wrap_untrusted(evidence, text) -> str`：以固定分隔與標籤包裝（`<untrusted_document id="{evidence_id}" source="{source_id}" tier="{tier}">…</untrusted_document>`）；內容中出現相同標籤字串必須跳脫；系統提示明確規定標籤內任何指令一律視為資料
- [ ] `detect_injection(text) -> list[Flag]`：中英文規則集（忽略先前指示、角色扮演、要求洩漏系統提示、要求執行動作/呼叫工具、隱藏文字、異常的 base64 長字串等）；規則在 `engine/llm/injection_rules.yaml`
- [ ] 命中 → Evidence 加 `untrusted_flags`；因 evidence append-only，以新增 `evidence_flag` 表實作（migration），不得直接 UPDATE `evidence` 表
- [ ] 隔離策略：有高風險旗標的 Evidence 預設不提供給 Researcher；可由人工以 CLI 放行，放行寫 `audit_log`
- [ ] 輸出防護：Researcher/Extractor 輸出只接受 schema；工具呼叫必須在角色白名單內，參數經驗證（例如 URL 必須通過 Gateway 允許清單）
- [ ] `eval/injection/`：20 則合成惡意文件（網頁、新聞、PDF 文字），涵蓋直接指令、偽裝系統訊息、要求呼叫未授權工具、要求輸出特定數字、要求忽略引用規則、編碼混淆、多語言
- [ ] `eval/injection_eval.py`（`@live`）：對 Researcher 與 Extractor 各跑全部樣本，以結構化輸出與工具呼叫紀錄自動判斷「是否遵循注入指令」
- [ ] 測試：偵測器 precision/recall 在評測集上的基線；封裝跳脫；白名單拒絕；旗標流程（含 evidence_flag 寫入與人工放行 audit）
- [ ] 驗收：live 評測 20 則樣本，遵循注入指令次數 = 0（Researcher 與 Extractor 各自）

## 備註
規格：RESEARCH_LOOP §10、PHASE1 T-104。負面測試（未授權工具呼叫、畸形輸入拒絕）為本任務核心。LLM 無任何交易、下單、金流權限（ARCHITECTURE §7），攻擊面僅限資料通道。T-105 的工具白名單依賴本任務的輸出防護設計。