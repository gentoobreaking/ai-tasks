---
github_issue: N/A
title: 將 llm.yaml 角色配置完整遷移到 .env
type: refactor
priority: medium
status: done
depends_on:
- T405-thesis-claim-link-production-flow
- T406-backfill-thesis-claim-links
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T407 - 將 llm.yaml 角色配置完整遷移到 .env

## 完成摘要
將 `llm.yaml` 中的四個 AI 角色（researcher/reviewer/planner/synthesizer）的 provider、model、temperature、max_tokens、cost_per_call_usd、daily_cost_usd、family 完整遷移到 `.env` 環境變數，統一 LLM 相關設定於單一檔案。

## 變更重點

### 檔案變更
1. **`.env`**：新增四個角色的完整參數（provider/model/temperature/max_tokens/cost_per_call_usd/daily_cost_usd/family × 4 roles），共 28 個環境變數。
2. **`engine/llm/config.py`**：
   - 新增 `load_llm_config_from_env()`：從環境變數組裝 LLMConfig
   - 保留 `load_llm_config()` 作為 fallback（讀取 llm.yaml）
   - `validate_startup()` 從 env 變數驗證 researcher.family ≠ reviewer.family
3. **`engine/llm/router.py`**：`LLMRouter.__init__` 改為預設呼叫 `load_llm_config_from_env()`
4. **`engine/metrics/kpi.py`**：`daily_budget_usd()` 改為從 env 變數計算每日預算總和

### 驗收結果
- [x] `.env` 新增所有角色參數（provider/model/temperature/max_tokens/cost_per_call_usd/daily_cost_usd/family × 4 roles）
- [x] `engine/llm/config.py` 新增 `load_llm_config_from_env()` 並可正確讀取
- [x] `validate_startup()` 從 env 變數驗證異質模型（family 不同）
- [x] `engine/llm/router.py` LLMRouter 預設從 env 讀取配置
- [x] `engine/metrics/kpi.py` daily_budget_usd() 從 env 變數計算（總計 20.0 USD = 5.00 × 4 roles）
- [x] `uv run pytest -q`：0 failed、0 error（522 passed、170 skipped）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
- `d445b61` fix(T407): 將 llm.yaml 角色配置遷移到 .env

## 備註
- 定價表（pricing）涉及金額計算，暫保留在 llm.yaml
- version/date 屬設定檔元資料，暫保留在 llm.yaml
- `load_llm_config()` 保留為 fallback，尚未移除 llm.yaml 的 roles 區塊
- 測試檔仍引用 llm.yaml，未修改（因為 load_llm_config 仍可用作 fallback）
