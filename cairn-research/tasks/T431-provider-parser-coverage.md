---
github_issue: N/A
title: 覆蓋率補強：gateway providers／parsers／clustering（0% 模組）
type: test
priority: medium
status: pending
depends_on:
- T429-golden-test-seeded-fixtures
assignee: "OpenCode with DeepSeek V4.1 Flash"
created: 2026-12-16
updated: 2026-12-16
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
- [ ] 上表所有 0% 模組至少達 70%。
- [ ] `mops/announcements.py`、`monthly_revenue.py`、`mops_financials.py`、`etf/nav.py` 至少達 70%。
- [ ] providers/parsers/clustering 群組合計 ≥80%（以 `coverage json` 計算）。
- [ ] 每個模組至少 1 個成功案例與 1 個錯誤案例；schema 變異 fixture 至少覆蓋 3 個。
- [ ] 預設測試不發真實網路請求；`pytest -m "not live"` 可完整執行。
- [ ] `uv run pytest -q`：0 failed、0 error；`ruff check .` 與 `ruff format --check .` 通過。

## 備註
- 若某 provider 的資料來源條款不明，仍可用 fixture 測解析邏輯，但不得新增 live 抓取。
- ETF 持股/淨值 parser 可能與 T412/T414 的 Playwright  scraper 有重疊；先確認現有 fixture 格式。
- 與 T430、T432 合計支撐 T433 的總覆蓋率門檻。
