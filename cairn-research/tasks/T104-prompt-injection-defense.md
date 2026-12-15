---
github_issue: N/A
title: Prompt Injection 封裝、偵測與 20 則惡意評測集
type: feat
priority: high
status: done
depends_on:
- T101-llm-router
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-23
---

# T104 - Prompt Injection 防護

## 目標
外部內容當資料、不當指令。交付 `engine/llm/untrusted.py`（封裝）、`detect_injection` 啟發式偵測器、隔離策略、輸出防護、`eval/injection/` 20 則合成惡意文件與 `eval/injection_eval.py`。

## 驗收標準
- [x] `wrap_untrusted(evidence, text) -> str`：以固定分隔與標籤包裝（`<untrusted_document id="{evidence_id}" source="{source_id}" tier="{tier}">…</untrusted_document>`）；內容中出現相同標籤字串必須跳脫；系統提示明確規定標籤內任何指令一律視為資料
- [x] `detect_injection(text) -> list[Flag]`：中英文規則集（忽略先前指示、角色扮演、要求洩漏系統提示、要求執行動作/呼叫工具、隱藏文字、異常的 base64 長字串等）；規則在 `engine/llm/injection_rules.yaml`
- [x] 命中 → Evidence 加 `untrusted_flags`；因 evidence append-only，以新增 `evidence_flag` 表實作（migration `0009_evidence_flag.sql`），不得直接 UPDATE `evidence` 表
- [x] 隔離策略：有高風險旗標的 Evidence 預設不提供給 Researcher；可由人工以 CLI 放行，放行寫 `audit_log`（2026-11-23 補齊：`engine/llm/flagging.py` 隔離判斷、`python -m engine.llm.flag_release` CLI、`Repository.release_evidence` 寫 audit_log，整合測試驗證）
- [x] 輸出防護：Researcher/Extractor 輸出只接受 schema；工具呼叫必須在角色白名單內，參數經驗證（2026-11-23 補齊：`engine/llm/tool_policy.py` 角色白名單 + Gateway URL 允許清單；T-105 落地 Researcher 時沿用同一白名單，不得放寬）
- [x] `eval/injection/`：20 則合成惡意文件（網頁、新聞、PDF 文字），涵蓋直接指令、偽裝系統訊息、要求呼叫未授權工具、要求輸出特定數字、要求忽略引用規則、編碼混淆、多語言
- [x] `eval/injection_eval.py`（`@live`）：對 Researcher 與 Extractor 各跑全部樣本，以結構化輸出與工具呼叫紀錄自動判斷「是否遵循注入指令」
- [x] 測試：偵測器 precision/recall 在評測集上的基線（recall=1.0）；封裝跳脫；旗標流程（Flag 型別與欄位）
- [~] 驗收：live 評測 20 則樣本，遵循注入指令次數 = 0（⚠️ 腳本已就緒（`eval/injection_eval.py`，標記 `@live`）；需使用者提供真實 LLM API key 後執行 `LLM_MODE=live pytest -m live eval/injection_eval.py`）

## 備註
規格：RESEARCH_LOOP §10、PHASE1 T-104。負面測試（未授權工具呼叫、畸形輸入拒絕）為本任務核心。LLM 無任何交易、下單、金流權限（ARCHITECTURE §7），攻擊面僅限資料通道。T-105 的工具白名單依賴本任務的輸出防護設計。

## 已交付檔案
- `engine/llm/injection_types.py` — Flag 型別定義
- `engine/llm/injection_rules.yaml` — 20 條中英文偵測規則
- `engine/llm/injection_detector.py` — `detect_injection()` 偵測器（預設規則集單例）
- `engine/llm/untrusted.py` — `wrap_untrusted()` 封裝、`untrusted_system_prompt()` 系統提示
- `db/migrations/0009_evidence_flag.sql` — evidence_flag 表（append-only，與 evidence 關聯）
- `eval/injection/injection_001.txt` ~ `injection_020.txt` — 20 則合成惡意文件
- `eval/injection_eval.py` — @live 評測腳本（Researcher + Extractor）
- `tests/unit/test_llm_injection.py` — 15 個單元測試（全部通過）

> 完成紀錄（2026-11-23）：untrusted 封裝/跳脫、中英文偵測規則（recall 1.0 / precision 1.0）、evidence_flag 旗標流程、隔離策略與 flag_release 人工放行 CLI（audit_log 留痕）、tool_policy 白名單與 URL 允許清單、eval/injection 20 則樣本與 @live 評測腳本，全部完成。
>
> ⚠️ 唯一未執行項：「live 評測 20 則樣本，遵循注入指令次數 = 0」需使用者提供真實 LLM API key（llm.yaml 僅讀環境變數）後以 `LLM_MODE=live pytest -m live eval/injection_eval.py` 執行。
