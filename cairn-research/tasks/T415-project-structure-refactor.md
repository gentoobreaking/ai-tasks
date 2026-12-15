---
github_issue: N/A
title: 專案程式碼結構重構（engine/run.py 與 engine/store/repository.py 拆分）
type: refactor
priority: high
status: pending
depends_on:
- T412-00406a-etf-holdings-playwright
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T412 - 專案程式碼結構重構（engine/run.py 與 engine/store/repository.py 拆分）

## 目標
將 engine/run.py（超過 1300 行）與 engine/store/repository.py（約 1300 行）拆分為多個職責分明的模組，消除「大檔案」問題，提高程式碼可維護性。

## 現狀分析

| 檔案 | 行數 | 問題 |
|------|------|------|
| engine/run.py | ~1300 行 | 混合了 CLI 入口、研究流程、任務分派、API 接口，職責過於分散 |
| engine/store/repository.py | ~1300 行 | 同時處理 thesis、claim、evidence、instrument、watchlist 等多個領域 |

## 實作計畫

### 步驟 1：建立 engine/services/ 目錄結構
- engine/services/research_service.py - 研究流程邏輯（原 run_research_pipeline）
- engine/services/thesis_service.py - Thesis 生命週期管理
- engine/services/kpi_service.py - KPI 計算與告警
- engine/services/briefing_service.py - 簡報生成

### 步驟 2：拆分 engine/store/repository.py
- engine/store/repository.py - 保留 Repository 基礎連線管理
- engine/store/thesis_repository.py - Thesis 相關 CRUD
- engine/store/claim_repository.py - Claim 相關 CRUD
- engine/store/evidence_repository.py - Evidence 相關 CRUD
- engine/store/instrument_repository.py - Instrument/Watchlist 相關 CRUD

### 步驟 3：更新所有呼叫端
- engine/run.py 改為協調各 Service，不再直接包含業務邏輯
- engine/thesis/run.py 等 CLI 入口調整為呼叫 Service 層

## 驗收標準
- [ ] engine/run.py 行數減少至 300 行以內
- [ ] engine/store/repository.py 行數減少至 300 行以內
- [ ] 新增 engine/services/ 目錄與至少 4 個服務模組
- [ ] 新增 engine/store/ 子模組至少 4 個
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
（待 Git Commit 後填入）

## 備註
- 與 T416（抽象層與接口定義）有依賴關係，T416 應先完成或同步進行
- 所有變更應保持向下相容，不破壞現有 CLI 行為