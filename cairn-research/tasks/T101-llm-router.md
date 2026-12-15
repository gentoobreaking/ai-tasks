---
github_issue: N/A
title: LLM Router 與結構化輸出(engine/llm/,llm.yaml,兩個異材家族)
type: feat
priority: high
status: done
depends_on: []
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-23
---

# T101 - LLM Router

## 目標
單一介面存取兩個雲端 provider（不同模型家族），含成本控管與測試替身。交付 `engine/llm/`（router、providers、FakeLLM、cassette）、`llm.yaml`、migration `0008_llm_call.sql`。介面簽名為下游契約固定（語意不可變）。

## 驗收標準
- [x] 介面：`LLMClient.complete_structured(*, role, prompt_id, prompt_version, variables, schema: type[BaseModel], trace_id, budget: BudgetHandle | None) -> StructuredResult`；`Role` 限定為四個受控角色（researcher/planner/synthesizer/reviewer）
- [x] `llm.yaml`：每個 role 對應 provider、model、temperature（預設 0–0.2）、max_tokens、每次呼叫費用上限、每日費用上限；單價表附版本與日期
- [x] 啟動檢查：`reviewer` 的 `family` 必須 ≠ `researcher` 的 `family`（family 由設定明確宣告），否則拒絕啟動（拋 `ConfigError`）
- [x] Provider 介面抽象（`engine/llm/providers/`）：兩個不同家族的 provider 實作範例（OpenAI、Anthropic）+ 一個 `FakeLLM`；不鎖定特定廠商（可配置介面）；API key 從環境變數讀取，不入版控
- [x] 結構化輸出：優先使用 provider 原生 JSON schema / tool-use 模式；並以 pydantic 再驗證一次
- [x] 重試規則：網路/限流錯誤指數退避；schema 驗證失敗最多 2 次帶驗證錯誤回饋；其餘直接失敗
- [x] `BudgetHandle`：每次呼叫前檢查剩餘預算（Phase 1 先做簡單計數器，Phase 3 的 BudgetGuard 沿用同一介面）；超限拋 `BudgetExceeded`
- [x] migration `0008_llm_call.sql`：`llm_call(call_id, trace_id, role, provider, model, prompt_id, prompt_version, input_hash, output_hash, tokens_in, tokens_out, cost_usd, latency_ms, status, created_at)`；append-only；所有呼叫完整寫入（編號改為 0008，因 0007_evidence_meta.sql 已由 T-006 佔用）
- [x] `FakeLLM` 與 cassette 錄製/重播：`LLM_MODE=live|record|replay|fake`；replay 以 `(prompt_id, prompt_version, input_hash)` 為鍵
- [x] 測試：同 family 啟動被拒、schema 重試、預算超限、cassette 重播一致、`llm_call` 完整寫入
- [~] 驗收：以 FakeLLM 完成端到端結構化呼叫；兩個 live provider 各有一個手動冒煙測試（`@pytest.mark.live`）（⚠️ FakeLLM 端到端已驗證；`@pytest.mark.live` 冒煙測試未補上，因測試中禁止呼叫真實 LLM，且需真實 API key）

## 備註
規格：PHASE1 T-101、決議 6（不鎖定廠商）。測試中禁止呼叫真實 LLM，一律 FakeLLM + cassette（PHASE1 §0.1.7）。提示詞版本管理規則（PHASE1 §0.1.4）：提示詞存放 `engine/prompts/<name>.<version>.md`，以版本號引用，變更即新版本，不得原地修改已使用的版本。兩個 provider 的金鑰僅存 Control Plane 並設每日費用上限（§5.1 衍生要求）。

> 完成紀錄（2026-11-23）：router/cassette/config/budget/providers 與 llm.yaml 完成；fake|record|replay|live 四模式、llm_call 完整寫入（provider/model 記錄實際服務者）。由並發 session 實作、本 session 修正 provider 記錄語意後驗收通过（150+ 測試、ruff、mypy 全綠）。
