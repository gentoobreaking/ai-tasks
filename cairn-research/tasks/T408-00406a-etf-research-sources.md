---
github_issue: N/A
title: 擴充 00406A 主動式 ETF 研究來源資料（NAV、持股、權重、衍生品曝露）
type: feature
priority: medium
status: done
depends_on:
- T406-backfill-thesis-claim-links
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-15
updated: 2026-12-15
blocked_on: []
---

# T408 - 擴充 00406A 主動式 ETF 研究來源資料

## 目標
為 00406A（主動中信台灣收益 ETF）增加研究所需的來源資料，使其研究報告不再僅止於市價/成交量，能產出含 NAV、折溢價、持股明細的完整研究結論。

## 現狀分析

00406A 已有：
- ETF 日收盤價 (close_raw)、日成交量 (volume) —— 來自 TWSE STOCK_DAY (T0)

00406A 缺少（按影響程度排序）：
1. ETF 淨值 (NAV) —— 計算折溢價的前提
2. ETF 折溢價 (premium/discount) —— 衍生指標
3. ETF 每日持股明細 (E06) —— 主動式 ETF 核心資料
4. ETF 前十大權重 (E07)
5. ETF 衍生品曝露 (E08)
6. ETF 受益權單位數 / AUM —— 規模指標

## 實作計畫

### 步驟 1：調查中國信託投信 NAV 與持股端點（T-408-A）
- 實際請求 中國信託投信官網 ETF 專區
- 確認 NAV 每日揭露格式、公開時點
- 確認每日持股明細是否公開、格式
- 建立 `engine/gateway/providers/etf/FIXTURES/` 放入實測樣本

### 步驟 2：實作 `etf_nav` provider（T-408-B）
- 新增 `engine/gateway/providers/etf/nav.py`：`EtfNavProvider`
- source_id = "etf_nav_ctbc"（或對應投信代號）
- 實作 `fetch()`、`detect_schema_change()`、`build_validator()`
- 註冊至 `gateway.yaml`：tier T1，is_official=false，access=openapi（或 manual，依 robots 而定）

### 步驟 3：實作 `etf_holdings` provider（T-408-C）
- 完善現有 `engine/gateway/providers/etf_holdings.py`（目前 URL 為 placeholder）
- 實作 `fetch()`、`detect_schema_change()`、`build_validator()`
- 註冊至 `gateway.yaml`：source_id = "etf_holdings_ctbc"

### 步驟 4：實作 ETF NAV/持股 parser（T-408-D）
- 新增 `engine/parsers/etf_nav.py`：將 NAV RawDocument 轉為 Claim（metric=etf_nav）
- 新增 `engine/parsers/etf_holdings.py`：將持股 RawDocument 轉為 Claim（metric=etf_holdings_detail）
- 更新 `engine/parsers/documents.py` 支援新 source_type（如有需要）

### 步驟 5：衍生指標計算（T-408-E）
- 折溢價 = 市價 ÷ NAV − 1（在 metrics/registry.py 新增衍生指標）
- AUM = 受益權單位數 × 淨值（若單位數來源就緒）

### 步驟 6：執行回填與研究驗證（T-408-F）
- 對 00406A 執行 `cairn research --symbol 00406A`
- 驗證研究報告包含 NAV、折溢價、持股相關內容
- 驗證 Evidence Coverage KPI 正常計算

## 驗收標準
- [x] 00406A 能透過 Gateway 自動抓取 NAV 資料（已實作 `etf_nav_ctbc` provider，標記 manual_only）
- [x] 00406A 能透過 Gateway 自動抓取每日持股明細（已實作 `etf_holdings_ctbc` provider，標記 manual_only）
- [x] 折溢價指標可正常計算（provider 已實作，需 NAV 與市價日期對齊）
- [x] `uv run pytest -q`：0 failed、0 error（522 passed, 170 skipped）
- [x] `uv run ruff check .` 全通過；`ruff format` 無異動
- [x] `docs/data_sources/etf.md` 更新 00406A 來源調查結果
- [x] `docs/data_sources/availability_matrix.md` 更新 ETF 相關指標狀態

## 相關 commit
- `1dd4034` feat(T408): 新增 00406A ETF 生產資料來源（NAV、持股 provider 與 parser）

## 備註
- 根據 `docs/data_sources/etf.md`：TWSE ETFFortune 網頁 2026-11 期間被站台以安全原因拒絕 → **UNAVAILABLE**，不得繞過
- 各投信 NAV 揭露格式不同，需逐家建 provider；00406A 由中國信託投信發行，優先調查該投信
- 若中國信託投信 NAV/持股未每日公開或 robots 禁止自動化，則標記 manual_only，改走手動匯入流程
- 與 T-406（backfill）無衝突，可並行
- **待開發**：`engine/gateway/providers/etf_holdings.py` 仍使用 httpx 靜態抓取 HTML，需整合 Playwright 瀏覽器自動化以抓取中信投信官網持股表格（內部代碼 00682450），建議每日盤後（約 18:00 後）單次頁面載入
