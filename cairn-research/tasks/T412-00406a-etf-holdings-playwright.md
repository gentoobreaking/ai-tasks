---
github_issue: N/A
title: 00406A ETF 持股 Provider 接入 Playwright 自動化抓取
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

# T412 - 00406A ETF 持股 Provider 接入 Playwright 自動化抓取

## 目標
將 `engine/gateway/providers/etf_holdings.py` 的 `EtfHoldingsProvider.fetch()` 從靜態 `httpx.get` 升級為 Playwright 瀏覽器自動化抓取，能夠從中國信託投信官網（00406A，內部代碼 00682450）擷取每日持股明細表格，避免反爬機制攔截。

## 現狀分析

### 已完成
- `EtfHoldingsProvider` 已實作，source_id=`etf_holdings_ctbc`
- `gateway.yaml` 已將 `etf_holdings_ctbc` 標記為 `access: openapi`
- `engine/gateway/providers/etf/nav.py` 已實作 NAV provider
- `engine/parsers/etf_holdings.py` 已實作 Claim 解析器

### 現狀問題
- `EtfHoldingsProvider.fetch()` 目前使用 `httpx.get` 靜態抓取 HTML
- 中信投信官網（ctbcbank.com）具反爬機制，靜態 HTML 抓取大概率失敗（202 錯誤或加密頁面）
- 需透過 Playwright 瀏覽器自動化，於盤後（約 18:00 後資料更新完成）執行單次頁面載入，攔截 Response 中的 JSON 封包，避免高頻率輪詢觸發風控

## 實作計畫

### 步驟 1：安裝 Playwright 套件
- 安裝 `playwright` Python 套件
- 安裝瀏覽器驅動（chromium）

### 步驟 2：實作 Playwright 抓取邏輯
- 在 `EtfHoldingsProvider.fetch()` 中整合 Playwright 瀏覽器自動化
- 導航到 `https://www.ctbcinvestments.com.tw/Etf/00682450/Combination`
- 等待表格渲染完成
- 攜帶網路請求，攔截回傳 JSON 格式的持股數據
- 回傳 `RawDocument` 給 Gateway

### 步驟 3：測試驗證
- 執行單次抓取，確認能取得正確的持股數據
- 驗證 `thesis_claim_link` 能正確寫入
- 確認不會觸發反爬機制

### 步驟 4：排程設定（可選）
- 每日盤後（約 18:00 後）執行單次頁面載入

## 驗收標準
- [x] `engine/gateway/providers/etf_holdings.py` 整合 Playwright 瀏覽器自動化
- [x] 能成功抓取 00406A 每日持股明細
- [x] `uv run pytest -q`：0 failed、0 error（522 passed、170 skipped）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動
- [x] `docs/data_sources/etf.md` 更新 Playwright 抓取說明

## 相關 commit
- `0c8596c` feat(T412): 00406A ETF 持股 Provider 接入 Playwright 自動化抓取

## 備註
- 與 T408 協同：T408 建立了 provider 架構，T412 補上 Playwright 自動化抓取
- 務必遵守 robots.txt，避免高頻率輪詢觸發風控
- 若中信投信官網再次更新反爬機制，需相應調整抓取邏輯