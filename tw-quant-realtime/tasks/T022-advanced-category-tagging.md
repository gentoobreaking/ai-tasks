---
github_issue: N/A
title: 進階(advanced)分類標籤引擎（屬性:級距/值）
type: feat
priority: medium
status: pending
depends_on:
- T005-classification-tagger
- T021-advanced-metrics-compute
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T022 - 進階(advanced)分類標籤引擎

## 目標
advanced 維度改用「**屬性:級距或值**」複合值（如 `規模:10-100億`、`配息頻率:月配`、`發行公司:元大`、
`台積電占比:>60%`），由 `etfs` 數值欄位（T021 回填值 + T023 外部資料）映射打標，
`GET /api/categories` 的 advanced 檔數才有意義、分類方格頁可進階篩選。可疊加、無值留白。

## 驗收標準
- [ ] 重新 seed advanced 維度為複合值選項（集中 `buckets.go` 可維護），涵蓋：配息頻率、殖利率、規模、費用率、成立年限、近1月/3月/1年漲跌、風險、折溢價、成交量、台積電占比、集中度、債券年期、信用、主動式發行、經理人、發行公司。
- [ ] 級距定義明確且可測，例：規模 <10 / 10-100 / 100-500 / >500（億）；費用率 <0.3 / 0.3-0.6 / >0.6（%）；殖利率 <3 / 3-5 / 5-7 / >7（%）；台積電占比 0 / <10 / 10-30 / 30-60 / >60（%）；集中度 <30 / 30-50 / 50-70 / >70（%）；債券年期 短(<3)/中(3-7)/長(>7)/不適用。
- [ ] `AdvancedTags(row etf) []Tag`：由 etfs 表列 + dividend_yield 最新年度映射出複合值標籤；數值/欄位缺失即留白，不臆造。
- [ ] `RunTagger`/新增 `RunAdvancedTagger(ctx)` 走訪 etfs 寫 `etf_categories(dimension=advanced)`；冪等覆蓋 `source=auto`，不觸 `source=manual`，與 market/form/direction 疊加並存。
- [ ] 舊「屬性名」advanced 選項（配息頻率/殖利率…無級距的那些列）在 seed 時移除或改為複合值（避免 count=0 的無意義磚）。
- [ ] GET /api/categories 進階分組的檔數由 0 變為實際計數。
- [ ] 測試：給定欄位斷言分級正確（scale=42→`規模:10-100億`、殖利率 6.2→`殖利率:5-7%`、tsmc=65→`台積電占比:>60%`）；缺欄留白。

## 備註
- 對應 plan.txt §二 advanced 細分、§三分類每項標檔數。
- 「發行公司/經理人/主動式發行」與配息頻率、債券年期、信用需 T023 外部資料或推導值才有料；本任務只做映射與打標邏輯。