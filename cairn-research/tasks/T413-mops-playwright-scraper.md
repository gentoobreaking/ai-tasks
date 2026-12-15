---
github_issue: N/A
title: MOPS 資料來源接入 Playwright 自動化抓取
type: fix
priority: medium
status: pending
depends_on:
- T408-00406a-etf-research-sources
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T413 - MOPS 資料來源接入 Playwright 自動化抓取

## 目標
將 MOPS 資料來源（mops_financials、mops_monthly_revenue、mops_announcements）的 Provider 從手動匯入改為 Playwright 瀏覽器自動化抓取，使 cairn-research 專案能自動化取得 MOPS 財報、月營收、重大訊息等資料，而不需人工手動匯入。

## 現狀分析

### 現狀
- `gateway.yaml` 中 `mops_financials`、`mops_monthly_revenue`、`mops_announcements` 的 `access` 皆為 `manual_only`
- 現有 `engine/gateway/providers/mops/` 尚無 Playwright 自動化實作
- 需透過 Playwright 瀏覽器自動化載入 MOPS 頁面，攔截 JSON 資料

### 需實作內容
1. **engine/gateway/providers/mops/mops_financials.py** - 財報 Provider
2. **engine/gateway/providers/mops/monthly_revenue.py** - 月營收 Provider  
3. **engine/gateway/providers/mops/announcements.py** - 重大訊息 Provider
4. **engine/parsers/mops_financials.py** - 財報 Parser（若現有未涵蓋）
5. **engine/parsers/monthly_revenue.py** - 月營收 Parser（若現有未涵蓋）
6. **gateway.yaml** - 將 mops_financials、mops_monthly_revenue、mops_announcements 的 access 從 manual_only 改為 openapi

## 驗收標準
- [ ] MOPS 財報 Provider 能透過 Playwright 自動抓取財報資料
- [ ] MOPS 月營收 Provider 能透過 Playwright 自動抓取月營收資料
- [ ] MOPS 重大訊息 Provider 能透過 Playwright 自動抓取重大訊息資料
- [ ] 對應 Parser 能將 RawDocument 轉為 Claim
- [ ] `uv run pytest -q`：0 failed、0 error
- [ ] `uv run ruff check .` 全通過；`ruff format` 無異動
- [ ] `docs/data_sources/mops.md` 更新自動化狀態

## 相關 commit
（待 Git Commit 後填入）

## 備註
- 務必遵守 MOPS robots.txt，避免高頻率輪詢觸發風控
- 建議於盤後執行，避免影響線上服務
- 若 MOPS 官網反爬機制更新，需相應調整抓取邏輯