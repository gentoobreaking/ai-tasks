---
github_issue: N/A
title: 即時（盤中）技術分析 — 分時 K 線 + SSE 即時價驅動
type: feat
priority: medium
status: done
depends_on:
- T035-ta-frontend-dashboard
- T011-sse-stream
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T037 - 即時（盤中）技術分析

## 目標
讓技術分析儀表板具備「即時/分時」模式：以 1 分 K（Fugle intraday candles）為序列，套用同一套指標，
盤中由 SSE 即時價驅動最後一根分時 K 與現價即時更新（收盤後定 K）。日 K 模式保留，可切換。

## 驗收標準
- [ ] 後端 `GET /api/assets/:symbol/ta?granularity=intraday`（或 range=today）：以 `FetchIntradayBars`（1 分 K）為序列，轉為 market.DailyBar 後計算 MA/RSI/MACD/KDJ/BOLL，回傳分時序列＋指標（沿用 daily 回應結構，附 granularity 標記）。
- [ ] 前端技術分析頁新增「日 K / 即時分時」切換；即時模式訂閱該 symbol 的 SSE。
- [ ] 每次 SSE quote 即時更新最後一根分時 K 的 close（並更新 high/low）與現價顯示。
- [ ] 指標於即時模式下節流重算（例如每 3 秒），避免逐筆全量計算造成卡頓。
- [ ] 無 Fugle key / 無資料 → 明確提示、不 panic。
- [ ] 測試：ta intraday 轉換函式單測；node --check；live 端點回傳分時序列。

## 備註
- 指標公式沿用 T034（ta 套件），不重造輪子；分時指標以收盤價序列套用同一函式。
- 即時價來源為既有 SSE（T011）＋快取；盤中更新、收盤後為當日定 K。
- 前端自繪 SVG，維持無建置。