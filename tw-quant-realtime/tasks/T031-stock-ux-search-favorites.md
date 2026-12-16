---
github_issue: N/A
title: 個股 UX — ETF 全覽 + 個股搜尋/加入自選（不混入全覽方格）
type: feat
priority: medium
status: done
depends_on:
- T024-stock-universe-sync
- T027-custom-subscriptions-realtime
- T012-frontend-home-categories
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T031 - 個股 UX（ETF 全覧 + 個股搜尋/加入自選）

## 目標
修正「個股也被打 market=上市 → 上市方格混入 1988 支個股」的問題：分類方格只呈 ETF 全覧，
個股改由「搜尋並加入自選/自定義清單」的方式使用。對應先前檢視 #4。

## 驗收標準
- [ ] 分類標籤：個股（type=stock）不打 market/form；市場/型態方格僅回 ETF（以 `type='etf'` 或分類維度過濾）。
- [ ] 新增個股搜尋：`GET /api/assets/search?q=2330`（比對 symbol/name、優先自選與訂閱清單命中、`is_delisted=0`、limit），回傳代碼/名稱/即時價＋是否已自選/訂閱。
- [ ] 自選/訂閱加入：從搜尋結果一鍵加入「自選股」或「自定義訂閱清單」（呼叫 T007/T027 API），前端即時反映。
- [ ] 首頁分類入口維持 ETF 分類；另提供「自選個股／訂閱清單」區塊呈現已加入者。
- [ ] 測試：分類方格 query 以 `type='etf'` 過濾不出現個股 symbol；search 命中 2330/name 匹配；加入自選/清單成功並反映。
- [ ] live：方格頁半導體/槓桿反向等只見 ETF；搜尋 2330 出現且可加入自選，自選看板即時價出現。

## 備註
- 對應先前檢視 #4（市場方格混個股）與產品語意（ETF 全覽、個股為自選）。
- 改動集中於 classify（分類維度加 type 過濾或 symbol 過濾）、assets search 端點與前端。