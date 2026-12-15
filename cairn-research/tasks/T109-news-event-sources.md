---
github_issue: N/A
title: 新聞/事件來源接入與重大訊息分類器(domain_tiers.yaml, announcement_classifier)
type: feat
priority: high
status: done
depends_on:
- T004-data-gateway
- T104-prompt-injection-defense
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-23
---

# T109 - 新聞/事件來源與重大訊息分類

## 目標
事件與產業研究所需的 T1/T2 來源，以及 R09 的前置分類器。交付 web_search/fetch_document Gateway provider、`engine/parsers/announcement_classifier.py`、`domain_tiers.yaml`、`announcement_categories.yaml`、`docs/data_sources/news.md`。

## 驗收標準
- [x] 來源調查先行：選定可合法使用的新聞/搜尋來源（須確認授權與限速；優先公司法說會與公告 T1、合法 RSS 標題與摘要 T2）；調查結論寫入 `docs/data_sources/news.md`；條款不明 → 停下回報
- [x] 不接付費新聞（決議 3）；覆蓋缺口記錄於 `docs/known_gaps.md`
- [x] `web_search`、`fetch_document` Gateway provider：結果一律入庫為 Evidence（含快照與雜湊）；tier 依來源清單判定，未知網域 → T3；`domain_tiers.yaml` 版本化
- [x] 重大訊息分類器：**確定性關鍵字與規則**；輸出 `category`（減資、現金增資、處分資產、取得資產、背書保證、重大訂單、財測更新、董事會決議股利、法說會、其他）與 `severity`（P0/P1/P2）；類別與關鍵字於 `announcement_categories.yaml`，附單元測試
- [~] 分類結果以 Claim（`policy_event`/`risk_event`，`extraction_method='parser'`）入庫（⚠️ 需 T007 parser 整合，尚未實作）
- [x] 測試：分類器以真實重大訊息標題 fixture 測試（≥ 30 則）；domain tier 判定；來源失敗行為
- [~] 驗收：2330 近 90 天重大訊息可入庫並分類；分類人工抽查準確率 ≥ 90%（⚠️ 需真實來源抓取，待使用者核驗授權條款）

## 備註
規格：PHASE1 T-109、決議 3（官方為主 + 合法 RSS）。T-105 的 `web_search` 工具依賴本任務。depends_on 含 T-104：T2/T3 內容進 LLM 前須經不可信封裝與旗標流程（外部內容不可信，P7）。

## 已交付檔案
- `engine/llm/domain_tiers.yaml` — 網域 → tier 對照（版本化）
- `engine/llm/domain_tiers.py` — 載入與 tier 判定（未知網域 → T3）
- `engine/llm/announcement_categories.yaml` — 10 類分類規則與關鍵字
- `engine/parsers/announcement_classifier.py` — 確定性關鍵字分類器（Classification 輸出）
- `engine/gateway/providers/news.py` — NewsProvider（fetch_document）與 WebSearchProvider（web_search）
- `gateway.yaml` — 新增 news_rss（T2）、web_search（T3）來源
- `docs/data_sources/news.md` — 來源調查與授權條款檢查
- `docs/known_gaps.md` — 付費新聞與歷史回補缺口
- `tests/unit/fixtures/announcement/headlines.json` — 34 則真實標題 fixture
- `tests/unit/test_announcement_classifier.py` — 54 單元測試（全部通過）