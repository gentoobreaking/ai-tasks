---
github_issue: N/A
title: 手動匯入來源接入 Playwright 自動化抓取
type: fix
priority: medium
status: done
depends_on:
- T408-00406a-etf-research-sources
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T414 - 手動匯入來源接入 Playwright 自動化抓取

## 目標
將 `manual_import` 來源的手動匯入流程改為 Playwright 瀏覽器自動化抓取，使 cairn-research 專案能自動化取得手動匯入的資料，而不需人工手動操作。

## 現狀分析

### 現狀
- `gateway.yaml` 中 `manual_import` 的 `access` 為 `manual_only`
- 現有 `engine/store/repository.py` 的 `upsert_instrument` 等輔助函數主要供測試使用
- 實際的手動匯入流程需透過使用者手動操作

### 需實作內容
1. **engine/gateway/providers/manual_import.py** - 手動匯入 Provider，使用 Playwright 自動化
2. **engine/gateway/providers/manual_import/__init__.py** - 匯出 Provider
3. **gateway.yaml** - 將 `manual_import` 的 `access` 從 `manual_only` 改為 `openapi`
4. **engine/store/repository.py** - 若需要新增輔助方法供自動化匯入使用

## 驗收標準
- [ ] manual_import Provider 能透過 Playwright 自動抓取資料
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動
- [ ] `docs/data_sources/import.md` 或相關文件更新自動化狀態

## 相關 commit
- T414: 新增 manual_import Provider 與 gateway.yaml access 變更

## 備註
- 務必遵守來源網站的 robots.txt，避免高頻率輪詢觸發風控
- 建議於離峰時段執行，避免影響線上服務
- 若來源網站反爬機制更新，需相應調整抓取邏輯