---
github_issue: N/A
title: REST API — assets 與 categories
type: feat
priority: high
status: done
depends_on:
- T004-etf-listing-sync
- T005-classification-tagger
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T006 - REST API — assets 與 categories

## 目標
提供分類與資產查詢 API，供首頁分類入口與分類方格頁使用。模組路徑：`internal/api`（router）、`internal/store`（query）。

## 驗收標準
- [ ] `GET /api/categories` 回傳四維度（market/form/direction/advanced）、各選項與**每項標檔數**（依 etf_categories 聚合，僅計 is_delisted=0）
- [ ] `GET /api/assets?dimension=&value=` 回傳方格列表（預設 is_delisted=0），欄位：symbol、name、price、change_pct、is_new；支援分頁上限
- [ ] `GET /api/assets/:symbol` 回傳基本資料 + 所屬分類陣列
- [ ] 回應為穩定 JSON 結構；錯誤（404/400）有明確狀態碼與訊息
- [ ] 測試：seed 數筆 etfs + categories，斷言 categories 檔數、assets 篩選、單檔查詢正確

## 備註
- 對應 plan.txt §九 API、§三分類
- price/change_pct 先由即時快取（T003/T011）帶入，無即時資料時以最新收盤或 0 呈現，不阻斷 API
- 此為介面契約任務，下游前端（T012/T013）依賴此 JSON 結構