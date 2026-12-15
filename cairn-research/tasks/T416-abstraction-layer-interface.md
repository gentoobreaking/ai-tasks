---
github_issue: N/A
title: 建立抽象層與介面定義（Repository 抽象類別與介面）
type: refactor
priority: high
status: pending
depends_on:
- T415-project-structure-refactor
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T416 - 建立抽象層與接口定義（Repository 抽象類別與介面）

## 目標
建立 Repository 抽象介面（Abstract Base Class），使 Repository 實作可被輕鬆模擬（mock），提高測試可維護性，並為多資料來源實作奠定基礎。

## 現狀分析

- engine/store/repository.py 直接實作所有 CRUD，沒有抽象介面
- 測試難以獨立測試各模組，因為 Repository 直接連結資料庫
- 沒有明確的介面定義，新資料來源整合時難以確保一致性

## 實作計畫

### 步驟 1：建立抽象基類
- engine/store/abstract_repository.py - 定義 Repository 抽象基類（ABC）
- engine/store/abstract_thesis_repository.py - Thesis 相關介面
- engine/store/abstract_claim_repository.py - Claim 相關介面
- engine/store/abstract_evidence_repository.py - Evidence 相關介面

### 步驟 2：現有 Repository 實作抽象介面
- 讓 engine.store.repository.Repository 繼承對應的 ABC 類別
- 確保所有抽象方法皆被正確實作

### 步驟 3：建立 mock 實作（用於測試）
- engine/tests/mocks/mock_repository.py - 測試用 Repository Mock
- 讓測試不再依賴真實資料庫

## 驗收標準
- [ ] engine/store/ 有抽象基類模組（abstract_repository.py 等）
- [ ] Repository 類別繼承對應的 ABC 基類
- [ ] 所有抽象方法皆被正確實作
- [ ] 新增 mock 測試輔助類別
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動

## 相關 commit
（待 Git Commit 後填入）

## 備註
- 依賴 T415（專案結構重構），應在 T415 完成後或並行進行
- 抽象層設計應遵循依賴倒置原則（Dependency Inversion Principle）