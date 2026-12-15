---
github_issue: N/A
title: 將 llm.yaml 角色配置完整遷移到 .env
type: refactor
priority: medium
status: pending
depends_on:
- T405-thesis-claim-link-production-flow
- T406-backfill-thesis-claim-links
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T407 - 將 llm.yaml 角色配置完整遷移到 .env

## 目標
將 `llm.yaml` 中的四個 AI 角色（researcher/reviewer/planner/synthesizer）的 provider、model、temperature、max_tokens、cost_per_call_usd、daily_cost_usd、family 完整遷移到 `.env` 環境變數，消除 llm.yaml 對角色配置的依賴，統一 LLM 相關設定於單一檔案。

## 現狀分析

### `llm.yaml` 目前內容
- `version`、`date`：設定檔版本（不適合放 .env）
- `pricing[]`：單價表（provider/model/輸入輸出單價），可選保留或遷移
- `roles.researcher`：provider=openai, model=gpt-4o, temperature=0.2, max_tokens=4096, cost_per_call_usd=0.05, daily_cost_usd=5.00, family=openai
- `roles.reviewer`：provider=anthropic, model=claude-3-5-sonnet-20241022, temperature=0.0, max_tokens=4096, cost_per_call_usd=0.05, daily_cost_usd=5.00, family=anthropic
- `roles.planner`：provider=openai, model=gpt-4o, temperature=0.0, max_tokens=2048, cost_per_call_usd=0.05, daily_cost_usd=5.00, family=openai
- `roles.synthesizer`：provider=anthropic, model=claude-3-5-sonnet-20241022, temperature=0.0, max_tokens=4096, cost_per_call_usd=0.05, daily_cost_usd=5.00, family=anthropic

### 讀取 `llm.yaml` 的程式碼位置
1. `engine/llm/config.py`：
   - `load_llm_config()`：讀取 llm.yaml，建立 LLMConfig（version/date/pricing/roles）
   - `validate_startup()`：檢查 researcher/reviewer family 不同
2. `engine/llm/router.py`：
   - `LLMRouter.__init__` 呼叫 `load_llm_config()`，使用 `config.roles[role]`
3. `engine/metrics/kpi.py`：
   - `daily_budget_usd()`：呼叫 `load_llm_config()` 計算每日預算總和

### 測試引用 llm.yaml 的位置
- `tests/unit/test_llm_router.py`
- `tests/integration/test_llm_router_e2e.py`
- `tests/integration/test_claim_extractor_db.py`
- `tests/unit/test_kpi_alerts.py`

## 重構範圍

### 必須變更
1. **`.env`**：新增四個角色的完整參數（provider/model/temperature/max_tokens/cost_per_call_usd/daily_cost_usd/family），共 4 × 7 = 28 個環境變數，加上 LLM_API_KEY_*、LLM_MODE
2. **`engine/llm/config.py`**：
   - 新增 `load_llm_config_from_env()`：從環境變數組裝 LLMConfig
   - 保留 `load_llm_config()` 作為 fallback（讀取 llm.yaml），或標記為 deprecated
   - `validate_startup()` 改為從 env 變數驗證 researcher.family ≠ reviewer.family
3. **`engine/llm/router.py`**：`LLMRouter.__init__` 改為預設呼叫 `load_llm_config_from_env()`
4. **`engine/metrics/kpi.py`**：`daily_budget_usd()` 改為從 env 變數計算每日預算總和

### 選擇性變更
5. **`llm.yaml`**：移除 `roles` 區塊，僅保留 `version`、`date`、`pricing`；或完全刪除（視定價表需求而定）
6. **測試檔**：更新引用 llm.yaml 的測試，改為模擬環境變數

## 驗收標準
- [ ] `.env` 新增所有角色參數（provider/model/temperature/max_tokens/cost_per_call_usd/daily_cost_usd/family × 4 roles）
- [ ] `engine/llm/config.py` 新增 `load_llm_config_from_env()` 並可正常讀取
- [ ] `validate_startup()` 從 env 變數驗證異質模型（family 不同）
- [ ] `engine/llm/router.py` LLMRouter 預設從 env 讀取配置
- [ ] `engine/metrics/kpi.py` daily_budget_usd() 從 env 變數計算
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動
- [ ] `cairn research --symbol 00406A` 在 LLM_MODE=live 時可正確使用 env 中的 provider/model

## 相關 commit
（待 Git Commit 後填入）

## 備註
- 定價表（pricing）涉及金額計算，建議暫保留在 llm.yaml，或另行評估是否遷移
- version/date 屬設定檔元資料，不適合放 .env，建議保留在 llm.yaml
- 遷移後 llm.yaml 可精簡為僅含 version/date/pricing
