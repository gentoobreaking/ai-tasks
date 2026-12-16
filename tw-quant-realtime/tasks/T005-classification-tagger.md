---
github_issue: N/A
title: 分類引擎（名稱/指數打標）與手動覆寫 API
type: feat
priority: high
status: done
depends_on:
- T002-sqlite-schema-seed
assignee: "pi with opencode"
created: 2026-12-15
updated: 2026-12-16
---

# T005 - 分類引擎（名稱/指數打標）與手動覆寫 API

## 目標
實作 tagger：依「名稱關鍵字＋追蹤指數名稱＋發行公司命名慣例」為每檔 ETF 打分類標籤，寫入 `etf_categories`（可疊加、不硬分），並提供手動覆寫。模組路徑：`internal/classify/tagger.go`、`internal/store/categories.go`。

## 驗收標準
- [ ] tagger 支援疊加：一檔可同時屬多個維度/多個投資方向，寫入多筆 etf_categories
- [ ] 維度 A（market/form）依 listing_type 與名稱樣式（如「債」「正向/反向/2X」「期」「主動」關鍵字）判型態
- [ ] 維度 B（direction）依名稱/指數關鍵字判定：AI、半導體、科技、電力基建、金融、高股息、ESG、電動車、醫療生技、綠能、航太衛星、REITs、黃金原物料、各市場、債券類、特別股（關鍵字表集中可維護）
- [ ] 欄位不足時**留白不硬猜**，不寫入推測標籤
- [ ] `RunTagger(ctx)` 每次重跑為冪等覆蓋（清空 source=auto 再重建），不觸及 source=manual
- [ ] 手動覆寫：API 可對某 symbol 設 forced category，寫 source=manual；auto 重跑不得覆蓋
- [ ] `GET /api/etfs/:symbol/categories` 回傳該檔分類；分類維度與選項來源於 categories 表
- [ ] 測試：以名稱樣本（如「元大台灣高股息」「國泰美國科技」「期街口道瓊」等）斷言標籤正確，且疊加與留白行為符合預期

## 備註
- 對應 plan.txt §三分類系統、自動判定邏輯；「不硬分、可疊加」是核心需求
- 關鍵字表放獨立檔（keywords.go/JSON）便於擴充
- 每項「標檔數」由 categories 聚合查詢提供，供首頁分類入口（T012）與分類頁（T013）呈現
- 關鍵字需以實際 ETF 命名慣例為準持續校準，寧可留白不臆測