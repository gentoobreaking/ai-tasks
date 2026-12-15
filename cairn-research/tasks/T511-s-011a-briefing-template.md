---
github_issue: N/A
title: 簡報(範本版,不用 LLM):就緒檢查、briefing 表、stance 階段 1
type: feat
priority: high
status: done
updated: 2026-11-27
updated: 2026-11-27
updated: 2026-11-27
depends_on:
- T503-s-003-trading-calendar
- T504-s-004-index-provider
- T505-s-005-etf-provider
- T106-synthesizer-renderer
- T107-memo-traceability
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T511 - 簡報(範本版,不用 LLM)

## 目標
實作簡報 v1 範本版（不使用 LLM）：就緒檢查、`briefing` 表、`stance` 階段 1 明細。輸出 Markdown；以 Telegram 推播摘要（一般通知，不需核准；與 Gate 共用 Notifier 但分開頻道/標籤）。CLI：`cairn run briefing --kind pre|post [--date YYYY-MM-DD]`、`cairn briefing show --date …`。

依據 SCOPE_v0.2_MULTI_ASSET.md §8(簡報)、§8.1(排程)、§8.2(盤後結構)、§8.3(盤前結構)、§8.4(stance 階段 1)、§8.5(輸出與儲存)、§11(S-011a)、ROADMAP.md。

## 驗收標準
- [ ] 實作 `briefing` 表：`briefing(briefing_id, kind[pre|post], as_of, trading_date, content_uri, stance_snapshot jsonb, input_claim_ids, gaps jsonb, prev_hash, row_hash)`，append-only、hash chain；與 `research_version` 分開
- [ ] 盤後簡報結構：1.市場總覽(大盤、成交值、法人、MarketContext 旗標)；2.自選清單逐檔卡片(價量、法人、ETF 折溢價與規模、當日 Signal、Thesis 狀態變化)；3.ETF 專區(折溢價與 Tracking Gap、單位數/規模變化、(主動式)持股異動)；4.風險與矛盾(OPEN 矛盾、異常、Gate 待核准事項)；5.資料缺口(必列)；6.明日觀察清單(條件式)
- [ ] 盤前簡報結構：1.昨日盤後結論回顧(引用已存簡報，不重算)；2.隔夜與夜盤(夜盤、美股、匯率，各自標示資料時間與缺口)；3.今日關注(公告/除息/法說會/重大訊息 R09)；4.條件式研究結論(§8.4)；5.資料缺口
- [ ] 排程以交易日曆為準：盤後觸發於各資料源就緒檢查通過；盤前於夜盤與美股資料就緒且開盤前(最晚產出時點[暫定:台北時間 08:30])；非交易日不產出簡報
- [ ] 就緒檢查：資料源公告時間不同，不固定單一時間；逾時未就緒者在簡報中列為缺口並發出簡報，不無限等待
- [ ] stance 階段 1(預設)：只輸出狀態摘要與訊號明細，不輸出偏多/偏空，標示「未校準」；資料不足時輸出 `資料不足`
- [ ] 無 LLM 呼叫；數字追溯 100%(T-107 違規 0)；無補值
- [ ] CLI：`cairn run briefing --kind pre|post [--date YYYY-MM-DD]`、`cairn briefing show --date …`
- [ ] Telegram 推播摘要(一般通知，不需核准；與 Gate 共用 Notifier 但分開頻道/標籤)
- [ ] 測試：非交易日不產出；逾時未就緒仍能產出並標示缺口；stance 未校準不輸出單一方向；數字追溯 100%
- [ ] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §8(簡報)、§8.4(stance 階段 1)、§8.5(輸出與儲存)、§11(S-011a)。S-011a 依賴 S-003(交易日曆)、S-004(指數/大盤)、S-005(ETF)、T-106a(渲染器)、T-107(追溯檢查)。簡報 v1 為「範本 + 確定性資料」版，不使用 LLM；LLM 解讀(S-011b)於 Phase 1/2 之後以可選方式加入。
