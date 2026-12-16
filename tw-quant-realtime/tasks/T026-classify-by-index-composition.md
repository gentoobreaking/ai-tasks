---
github_issue: N/A
title: 依「指數/成分組成」補強分類
type: feat
priority: medium
status: pending
depends_on:
- T005-classification-tagger
- T009-import-nav-holdings-industry
assignee: "pi with opencode"
created: 2026-12-16
updated: 2026-12-16
---

# T026 - 依「指數/成分組成」補強分類

## 目標
補強 T005 只用「名稱關鍵字」的不足，以 ETF 的**成分股組成／追蹤指數**推類，疊加於名稱分 fundamental 類之上。
（先前說「受限於來源」偏重：Fugle 不給指數字串，但 T009 持倉本質上就是指數的資料代理，另有 TWSE 概況可查「標的指數」。）

## 驗收標準
- [ ] `ClassifyByHoldings(ctx, symbol) []Tag{("direction"/"form",...)}`：由最新一期持倉推斷方向——例：前 N 大成分屬「半導體」產業且權重逾閾值 → 半導體；前十大皆金融 → 金融；成分多為海外/ADR/美元債券持倉 → 海外成分 / 債券類。產業→方向對照與閾值集中可維護（`holdings_rules.go`）。
- [ ] 若可取得「標的指數」來源（TWSE/TPEx ETF 概況的標的指數欄，或台灣指數公司）：`IndexNameFetcher` 由代碼取得指數名稱 → 回餵既有 `TagsFor`（T005）關鍵字比對（複用不重複造輪）。
- [ ] 疊加語義：`FinalTags = TagsFor(name) ∪ ClassifyByHoldings`（指數名稱若取得到再併一者）→ 併入 `etf_categories`；無推得留白，不覆蓋既有。
- [ ] 個股/持倉不足者：留白、不臆測。
- [ ] 測試：植入半導體權重主導的持倉 → 推得 半導體；植入金融主導 → 金融；植入海外名持倉 → 海外成分；持倉不足留白；名稱與持倉疊加同時落庫。

## 備註
- 對應 plan §三分類「依名稱與指數判定」的「指數」分支（T005 只做了名稱分支）。
- 追蹤指數名稱欄位來源需在實作時確認（TWSE 概況/發行公司公告）；確認不到則以持倉推類為主力即可。
- 產業→方向對照沿用台灣產業分類（半導體、金融、航運…）。