---
github_issue: N/A
title: 個股（一般股票）清單同步與名稱補齊
type: feat
priority: medium
status: pending
depends_on:
- T004-etf-listing-sync
- T006-api-assets-categories
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T024 - 個股清單同步與名稱補齊

## 目標
把 TWSE/TPEx 上市/上櫃「一般股票」（非 ETF 的 `00` 前綴）也同步進 `etfs`（`type=stock`、含名稱、上市別），
並讓自選個股的顯示名稱為真實名稱（watchlist 目前只有代碼占位）。ETF 清單邏輯不變。

## 驗收標準
- [ ] 新增個股擷取：TWSE/TPEx 清單中**非** `00` 前綴者 → `ListingItem{Type:"stock"}`，與 ETF 一併寫入 `etfs`；保留 ETF 之 `etf_type`／分類不被覆寫。
- [ ] 排除權證（70–79 前綴）與 ETN，避免汙染股票全集。
- [ ] watchlist 名稱補齊：自選 symbol 若非已存在於股票清單，`EnsureAsset` 補一筆後，另以股票清單回填 `name`（非僅 `symbol`）。
- [ ] 個股可選是否出現在「市場/上市別」方格（以旗標或 type 過濾控制；預設上市/上櫃方格含個股，型態/方向方格僅 ETF）。
- [ ] 同步仍冪等；個股無分類（無名稱關鍵字即留白）不影響 ETF。
- [ ] 測試：mock 清單含 `2330 台積電` → etfs 出現 `type=stock`；自選 `2330` 名稱回填為「台積電」；權證/ETF 不被誤植。

## 備註
- 對應 plan §一「也可以自選股」、§七清單同步（T004 只做 ETF，本任務補個股）。
- 個股之 ETF 專屬欄位（etf_type 等）留空；三大法人/配息/殖利於 T025 補。