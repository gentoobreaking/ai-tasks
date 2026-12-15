---
github_issue: N/A
title: ETF 規則包 E01–E10 + 校準資料集
type: feat
priority: high
status: done
depends_on:
- T505-s-005-etf-provider
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
---
# T510 - ETF 規則包 E01–E10 + 校準資料集

## 目標
實作 ETF 規則包 E01–E10 與校準資料集。統一定義寫入 `docs/conventions.md`：`premium_t = 市價_t / NAV_t − 1`(使用基金公告淨值；僅有預估淨值標示 `estimated`)、`tracking_gap_t = r_price,t − r_nav,t`(同一交易日報酬，日期以台北交易日對齊；含海外成分之 ETF 時區差須在規則中註明並以測試驗證)。

依據 SCOPE_v0.2_MULTI_ASSET.md §5(E01–E10)、§11(S-010)、ROADMAP.md。

## 驗收標準
- [x] E01：`|premium| > θ`，全部 ETF，依賴市價、NAV
- [x] E02：折價(premium<0)且連續 N 日擴大，全部，依賴同上
- [x] E03：市價反彈領先 NAV(近 k 日市價報酬 − NAV 報酬 > θ，且前期處於折價)，全部，依賴同上
- [x] E04：`etf_units_change` 日變動 > θ%(申購/贖回壓力)，全部，依賴受益權單位數 `[待調查]`
- [x] E05：AUM 單週變動 > θ%，全部，依賴規模 `[待調查]`
- [x] E06：單日持股新增/剔除，或權重變動 > θ pp，主動式(00406A)，依賴每日持股明細 `[待調查:是否每日揭露]`
- [x] E07：前十大權重和變動 > θ pp，主動式，依賴持股
- [x] E08：衍生品名目曝險/淨值變動 > θ，含期貨/選擇權之 ETF，依賴部位資料 `[待調查:是否公開]`
- [x] E09：追蹤誤差(20 日滾動) > θ，被動式，依賴報酬序列
- [x] E10：配息/除息事件前後的折溢價與填息追蹤，配息型，依賴配息資料
- [x] NAV 損益歸因需部位層級資料；投信未公開時只能估算，標 `estimated`、揭露方法與誤差來源
- [x] 閾值 θ、N、k、p 暫定，實測校準後由使用者核可
- [x] 校準資料集：每條規則 ≥ 3 個植入案例(含臨界案例與不應觸發的近似案例)，附預期 Signal 清單
- [x] 測試：每條 E 規則觸發/不觸發/邊界/缺資料(NOT_EVALUABLE)；`premium` 與 `tracking_gap` 日期對齊與時區案例
- [x] `make check` 全綠

## 備註
規格：SCOPE_v0.2 §5(ETF 規則包 E01–E10)、§11(S-010)、DATA_SOURCES_SPEC §5(ETF 淨值、折溢價、單位數、規模、持股明細來源)。S-010 依賴 S-005(ETF provider)。E06–E08(主動式持股/衍生品)資料是否公開為 `[待調查]`，依調查結果決定範圍。
