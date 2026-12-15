---
github_issue: N/A
title: MarketContext 計算與 M01–M08 市場規則
type: feat
priority: high
status: done
depends_on:
- T504-s-004-index-provider
- T506-s-006-futures-night-provider
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---

# T509 - MarketContext 計算與 M01–M08 市場規則

## 目標
實作 MarketContext 計算與 M01–M08 市場規則，每日由確定性程式產生「市場狀態」作為個股與 ETF 研究的背景。輸出 `market_context(as_of, session[pre|post], facts jsonb, flags[], input_claim_ids)`，append-only。

依據 SCOPE_v0.2_MULTI_ASSET.md §4(M01–M08)、§11(S-009)、ROADMAP.md。

## 驗收標準
- [x] 實作 `market_context` 表與讀寫介面（`market_context(as_of, session, facts, flags, input_claim_ids)`，append-only、hash chain）
- [x] M01：夜盤收盤相對日盤收盤漲跌幅 `|Δ| ≥ θ`（夜盤、日盤期貨）
- [x] M02：加權指數收盤相對 60 日均線偏離 > kσ（指數）
- [x] M03：大盤成交值 > 20 日均值 × m（指數量能）
- [x] M04：大盤三大法人合計連續 N 日同向（法人大盤）
- [x] M05：加權指數近 N 日已實現波動率超過歷史百分位 p（指數）
- [x] M06：美股主要指數隔夜變動 `|Δ| ≥ θ`（美股 `[待決]`；無資料 → NOT_EVALUABLE）
- [x] M07：匯率單日變動 `|Δ| ≥ θ`（匯率 `[待調查]`；無資料 → NOT_EVALUABLE）
- [x] M08：夜盤與美股方向背離（兩者同時可評估才判定）
- [x] 資料缺漏 → `NOT_EVALUABLE`，簡報必須列出缺口，不得推測
- [x] 閾值 θ、k、m、N、p 暫定，實測校準後由使用者核可
- [x] 測試：每條 M 規則觸發/不觸發/邊界/缺資料(NOT_EVALUABLE)；market_context append-only 與 hash chain
- [x] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §4(市場情境層)、§11(S-009)。S-009 依賴 S-004(指數/大盤 provider)與 S-006(期貨夜盤 provider)。`market_context` 表定義位於 DATA_MODEL.md §7(M2、M5)。M06(美股)、M07(匯率)資料來源 `[待調查]`/`[待決]`，缺資料時以 NOT_EVALUABLE 處理。
