---
id: T057-settings-retention-watch-defaults
title: 設定頁新增「告警保留時間」與「高/低水位預設值(%)」
status: done
depends_on:
- T017-frontend-telegram-settings
- T049-holdings-auto-subscribe-watch
assignee: "pi with opencode"
created: 2026-12-17
updated: 2026-12-17
---

## 需求（使用者原話）
1. 「設定」頁面中增加告警保留時間（1y/6m/3m/2w）。**預計一年**。
2. 「設定」頁面增加「高水位預設值／低水位預設值」，使用 % 來配置。
   **預設值皆為 25%**。

## 修法
- store：新增 app_settings key `alert.retention_days`、`watch.high_pct`、`watch.low_pct`。
- api：`resolveAppSettings`（app_settings > config > 內建預設），GET/PUT
  `/api/settings/telegram` 擴充為 app settings（回傳/接收 retention_days、watch_high_pct、
  watch_low_pct）；保留 preset 2w=14 / 3m=90 / 6m=182 / 1y=365，預設 1 年。
- scheduler：retention 由 DB 即時解析（WithRetentionResolver），讓 UI 改設定後
  下次日切就生效，不必重啟。
- 自動訂閱/監控（T049/T055）：水位改用設定的 %，公式 = 均成本 ×（1±pct%），
  取代原本硬寫的 ×1.25 / ×0.75；四捨五入到分位避免 131.12499…。
- 前端設定頁：兩個新區塊（保留時間 select、高低水位 % inputs）。
- 前端監控頁「新增監控」：高低水位留空時，自動以即時報價 ×（1±%）帶入預設值。

## 驗收
- [x] 設定頁可選保留時間（2w/3m/6m/1y）與水位 %，儲存後重載正確回填
- [x] 水位 % 改動 → 持股自動監控水位跟著改（新增/回填）
- [x] 保留時間存 DB → 日切清理用新值（不需重啟）
- [x] 監控頁新增留空 → 以現價 ±% 預設值帶入
- [x] go test / gofmt / go vet / node --check 全綠

## 結案紀錄（2026-12-17）
- 完成；預設保留 1 年、水位預設 25%/25%。