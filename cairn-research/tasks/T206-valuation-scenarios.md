---
github_issue: N/A
title: 估值情境模組(確定性,assumption set 版本化,valuations/2330.yaml)
type: feat
priority: medium
status: pending
depends_on:
- T202-research-versioning
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T206 - 估值情境模組

## 目標
合理價值/買進區間由程式從明確假設計算，不由 LLM 估算。交付 `engine/metrics/valuation.py`、migration `0011_valuation_assumptions.sql`、`valuations/2330.yaml` 匯入 CLI。

## 驗收標準
- [ ] `valuation_assumption_set(set_id, symbol, version, params jsonb, created_by, created_at, change_note, prev_hash, row_hash)`：append-only、hash chain
- [ ] 假設集由使用者以 YAML 維護（`valuations/2330.yaml`）：`scenarios`（bear/base/bull：`eps_growth`、`pe{basis: percentile, value}`）、`eps_base{source: ttm_eps, as_of_rule: latest_verified}`、`pe_history_window_years: 5`、`margin_of_safety: "0.15"`；CLI 匯入形成新版本
- [ ] 計算：以 TTM EPS（由已驗證單季 EPS 加總，缺任一季 → `INSUFFICIENT_DATA`）× (1+成長) × 歷史本益比百分位 → 各情境價值；價格區間 = 情境價值 ×(1 ± 安全邊際) 的規則寫入 docs
- [ ] 輸出含：所有參數、輸入 Claim ID、使用的 assumption_set 版本；寫入 `research_version.valuation`
- [ ] LLM 可提出「假設建議」（`thesis_proposal` 類型），須人工修改 YAML 匯入才生效
- [ ] 敏感度表（EPS 成長 × PE）由程式產生
- [ ] 測試：手算案例、缺資料、百分位計算、版本鏈、參數變更造成估值變更並可在 diff 看到
- [ ] 驗收：估值區間變動超過 ±15% 時建立 Gate（接 T-201）；全部輸出標示「研究參考，非投資建議」

## 備註
規格：PHASE2 T-206、RESEARCH_LOOP §13（估值區間變動超過閾值需人工確認）、ARCHITECTURE §10（合規）。估值與情境分析屬 Metrics Engine（ARCHITECTURE §5）。百分位所需 pe_percentile_5y 等衍生 metric 由 T-201/T-008 註冊。