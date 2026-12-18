---
github_issue: N/A
title: 覆蓋率補強：gateway providers／parsers／clustering（0% 模組）
type: test
priority: medium
status: done
depends_on:
- T429-golden-test-seeded-fixtures
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-18
blocked_on: []
---

# T431 - 覆蓋率補強：gateway providers／parsers／clustering

## 目標
針對完全沒有測試或覆蓋率偏低的資料來源與解析器補測試，使用既有 tracked fixtures，確保外部資料格式變異時能快速定位，而不是等到生產才爆炸。

## 現狀分析
2026-12-16 實測 0% 或低覆蓋的重點模組：

| 模組 | 覆蓋率 | 備註 |
|---|---|---|
| `engine/gateway/clustering.py` | 0% | 99 stmts |
| `engine/gateway/providers/etf.py` | 0% | 69 stmts |
| `engine/gateway/providers/etf_holdings.py` | 0% | 65 stmts |
| `engine/gateway/providers/manual_import.py` | 0% | 62 stmts |
| `engine/gateway/providers/news.py` | 0% | 69 stmts |
| `engine/gateway/providers/taifex.py` | 0% | 63 stmts |
| `engine/gateway/providers/twse_flows.py` | 0% | 153 stmts |
| `engine/gateway/providers/mops/announcements.py` | 25.8% | |
| `engine/gateway/providers/mops/monthly_revenue.py` | 25.8% | |
| `engine/gateway/providers/etf/nav.py` | 28.8% | |
| `engine/parsers/etf_holdings.py` | 0% | 33 stmts |
| `engine/parsers/etf_nav.py` | 0% | 33 stmts |
| `engine/gateway/providers/mops/mops_financials.py` | 40.3% | |
| 群組合計 | **59.9%（1481/2474）** | 含已 100% 的 `__init__.py` |

- 已有 fixtures：`engine/gateway/providers/mops/FIXTURES/` 36 個檔案、`providers/FIXTURES/` 12 個、`twse/FIXTURES/` 2 個、`tpex/FIXTURES/` 1 個。
- 目前預設測試不得打真實網路；live 測試以 `@pytest.mark.live` 區分。

## 實作計畫
1. 為每個 0% provider 補至少：
   - 成功解析 tracked fixture 的 happy path（斷言關鍵欄位與型別）。
   - 格式錯誤／缺欄位／HTTP 錯誤的失敗路徑（斷言丟出特定例外或回傳 UNAVAILABLE）。
2. `clustering.py`：補相同事件聚類、不同來源、時間窗邊界、空輸入、重複內容等測試。
3. `mops/announcements.py`、`monthly_revenue.py`、`mops_financials.py`、`etf/nav.py`：補到 ≥70%，特別是 schema 變異 fixture（`*_schema_changed.json`）。
4. `parsers/etf_holdings.py`、`etf_nav.py`：用 ETF 持股/淨值 fixture 補解析與錯誤案例。
5. `manual_import.py`：補 supersedes 鏈、重複匯入、缺欄位、tier 驗證。
6. 所有測試使用 `tmp_path`，不得寫入 repo 的 `.artifacts/`；不得新增網路依賴。

## 驗收標準
- [x] 上表所有 0% 模組至少達 70%。
- [x] `mops/announcements.py`、`monthly_revenue.py`、`mops_financials.py`、`etf/nav.py` 至少達 70%。
- [x] providers/parsers/clustering 群組合計 ≥80%（以 `coverage json` 計算）。
- [x] 每個模組至少 1 個成功案例與 1 個錯誤案例；schema 變異 fixture 至少覆蓋 3 個。
- [x] 預設測試不發真實網路請求；`pytest -m "not live"` 可完整執行。
- [x] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若某 provider 的資料來源條款不明，仍可用 fixture 測解析邏輯，但不得新增 live 抓取。
- ETF 持股/淨值 parser 可能與 T412/T414 的 Playwright  scraper 有重疊；先確認現有 fixture 格式。
- 與 T430、T432 合計支撐 T433 的總覆蓋率門檻。

## 完成報告（2026-12-18）
- 新增 6 個 unit 測試檔：
  - `tests/unit/test_clustering.py`：以 fake repo 覆蓋官方網域獨立叢集、domain/simhash 歸類、retag 分支、獨立叢集計數、tiers 載入與缺檔、NFKC/shingles/simhash。
  - `tests/unit/test_twse_flows_provider.py`：覆蓋三大法人/融資融券兩資料集 fetch、symbol/period 過濾與錯誤、schema 偵測/列載入錯誤、`build_validator`、`_httpx_get`。
  - `tests/unit/test_etf_parsers.py`：覆蓋 ETF NAV/持股 parser 成功與錯誤案例、`document_to_claims` evidence_id 指派、跳過無效列。
  - `tests/unit/test_market_providers_extra.py`：覆蓋 ETF NAV/市價 provider、新聞（`NewsProvider`/`WebSearchProvider`）、TAIFEX provider 成功、schema 與 HTTP 錯誤路徑（http_get 注入/monkeypatch `httpx.get`，不發真實網路）。
  - `tests/unit/test_playwright_providers.py`：注入 fake `playwright.sync_api`（不啟動瀏覽器）覆蓋 ETF 持股、MOPS 重大訊息/月營收/財報、手動匯入 provider 的 fetch 成功與錯誤、browser close 與 schema 偵測。
  - `tests/unit/test_schema_change_fixtures.py`：以 4 組既有 `*_schema_changed.json` fixtures（announcements/monthly_revenue/income_statement/balance_sheet）驗證正常 fixture 通過、變異 fixture 被 `detect_schema_change` 判為缺少必要欄位。
- 測試過程發現並修復 provider/parser 實作 bug：
  - `engine/gateway/providers/taifex.py`：移除不存在的 `RawDocument(symbol=...)` 參數（symbol 改放 meta），並以既有 `lxml` 取代未安裝的 `bs4` 解析表格。
  - `engine/gateway/providers/twse_flows.py`：`DATASETS` 補上 `dataset` 名稱、改用自身 URL→dataset 對照（原本 import 的 `_URL_TO_DATASET` 只有 `twse_openapi` 端點，fetch 會 KeyError/ValueError）。
  - `engine/parsers/etf_holdings.py`：metric 修正為受控詞彙 `etf_holding_weight`（原 `etf_holdings_detail` 不在 CONTROLLED_METRICS，ClaimIn 驗證失敗）；無效日期改為跳過列、非 JSON 統一為 `EtfHoldingsParseError`。
  - `engine/parsers/etf_nav.py`：支援 provider 產出的 ISO 日期，並將無效日期轉為 `EtfNavParseError`。
  - 刪除誤加入的 `engine/gateway/providers/manual_import/__init__.py` 套件目錄；該目錄自我循環 import 且遮蔽同名的 `manual_import.py` provider，刪除後 `ManualImportProvider` 可正常 import/測試。
- 覆蓋率（`uv run pytest -q --no-header --cov=engine --cov=control_plane --cov-report=json:/tmp/cairn_coverage_t431.json`，1069 passed）：
  - `clustering.py` 100.0%（99/99）、`etf/price.py` 100.0%（69/69）、`etf/nav.py` 100.0%（59/59）、`etf_holdings.py` 89.2%（58/65）、`manual_import.py` 98.4%（61/62）、`news.py` 100.0%（69/69）、`taifex.py` 100.0%（59/59）、`twse_flows.py` 92.9%（143/154）。
  - `mops/announcements.py`、`monthly_revenue.py`、`mops_financials.py` 各 98.4%（61/62）。
  - `parsers/etf_holdings.py` 100.0%（38/38）、`parsers/etf_nav.py` 100.0%（39/39）。
  - providers/parsers/clustering 群組合計 **87.7%（2382/2715）**。
  - 既有 `engine/gateway/manual_import.py` 仍為 85.2%（104/122），原有 supersedes/tier 整合測試持續通過。
- 驗證：`uv run ruff check .`、`uv run ruff format --check .`、`uv run mypy engine`（147 files no issues）、`uv run pytest -q` **1069 passed**（0 failed／0 error）、`uv run pytest -q -m "not live"` **1069 passed**；無 live tests 被收集，所有測試不發真實網路請求。
