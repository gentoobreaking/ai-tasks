---
github_issue: N/A
title: 測試覆蓋率提升與測試品質改善
type: fix
priority: medium
status: done
depends_on:
- T415-project-structure-refactor
- T416-abstraction-layer-interface
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T418 - 測試覆蓋率提升與測試品質改善

## 目標
將測試覆蓋率從目前狀態提升至 80%+，並消除 170 個 skipped 測試，確保測試品質與覆蓋率達到專案標準。

## 現狀分析
- 總測試數：522 passed, 170 skipped（約 24.5% 被跳過）
- 170 個 skipped 測試主要為 golden dataset 無種子資料情境
- 缺乏整合測試（end-to-end）
- 缺少錯誤情境測試（例外處理、邊界條件）

## 實作計畫

### 步驟 1：分析 skipped 測試
- 分析 170 個 skipped 測試的原因
- 判斷哪些可以透過 mock 替代外部依賴而執行
- 為無法自動化的測試保留 skip 標記並說明理由

### 步驟 2：新增整合測試
- tests/integration/test_research_pipeline.py - 端到端研究流程測試
- tests/integration/test_kpi_dashboard.py - KPI 儀表板整合測試
- tests/integration/test_research_loop.py - 研究迴圈整合測試

### 步驟 3：新增單元測試補充
- engine/store/repository_test.py - Repository 方法單元測試
- engine/store/thesis_repository_test.py - Thesis Repository 單元測試
- engine/parsers/*_test.py - 各 parser 單元測試

### 步驟 4：設定覆蓋率門檻
- 在 pyproject.toml 新增 coverage 門檻（例如 80%）
- 在 CI 流程中加入覆蓋率檢查

## 驗收標準
- [ ] 測試覆蓋率提升至 80%+
- [ ] skipped 測試數減少 50% 以上
- [ ] 新增至少 3 個整合測試檔案
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
- 792a154 feat(T418): 新增測試覆蓋率提升與測試品質改善
- b7226c2 chore(T418): 補提交 pytest-cov 開發依賴與 uv.lock（原先遺留工作樹未提交）

## 備註
- 依賴 T415（專案結構重構）完成後，新的模組結構更容易編寫單元測試
- 與 T416（抽象層）協同：抽象層完成後，可更容易編寫 mock 測試