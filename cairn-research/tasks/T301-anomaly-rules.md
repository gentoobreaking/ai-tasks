---
github_issue: N/A
title: 規則引擎與異常規則 R01–R10(engine/rules/,rules.yaml)
type: feat
priority: medium
status: pending
depends_on:
- T008-metrics-engine
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T301 - 規則引擎與異常規則 R01–R10

## 目標
純函式規則引擎 + 10 條異常規則 + 版本化閾值設定。交付 `engine/rules/`（引擎 + R01–R10）、`rules.yaml`、migration `0013_signal.sql`（signal 表 append-only）。Rule/Signal 介面為下游契約固定（語意不可變）。

## 驗收標準
- [ ] Rule 介面（Protocol）：`rule_id`、`version`、`requires: list[str]`（缺資料 → 規則回傳 `NOT_EVALUABLE`，不是不觸發）、`evaluate(ctx: RuleContext) -> list[Signal]`；RuleContext 含 symbol、as_of、repo（唯讀，強制 as_of）、config（rules.yaml 的該規則設定）
- [ ] Signal 結構：`{rule_id, symbol, period_end, severity(P0..P3), data{指標值與閾值}, input_claim_ids, dedup_key}`；`dedup_key = rule_id + symbol + period_end + (規則特定鍵)`
- [ ] 共通規則：純函式、只讀 Repository；所有數值以 Decimal；結果必須含 `input_claim_ids`；`NOT_EVALUABLE` 與「未觸發」明確區分並記錄（資料缺口也是資訊）；閾值全在 `rules.yaml`（版本化，變更需 Gate）；每條規則附單元測試（觸發/不觸發/邊界/缺資料）
- [ ] R01：`AR_yoy − Rev_yoy > θ`（AR=期末應收帳款，Rev=單季營收，皆同期 YoY）；需單季營收+應收帳款（≥5 季）；預設 θ=0.10、P1
- [ ] R02：存貨 YoY > 單季營收 YoY 且存貨天數連 2 季上升；預設連續季數=2、P1
- [ ] R03：單季毛利率與前一季差 `|Δ| ≥ θ`，或連 N 季同向；預設 θ=0.015、N=2、P1
- [ ] R04：營業現金流/淨利 `< θ` 連 N 季（單季營業現金流由累計還原）；預設 θ=0.7、N=2、P1
- [ ] R05：月營收 YoY 由正轉負；或連 3 月 MoM 同向且累計幅度 ≥ θ；需月營收 ≥15 個月；預設 θ=0.10、P1
- [ ] R06：Capex/營收 與近 8 季均值差 > k×標準差；預設 k=1、P2
- [ ] R07：外資（或三大法人合計）淨買賣超連 N 日同向，且成交量 > 20 日均量 × m；預設 N=5、m=1.5、P2（資料來 T-108）
- [ ] R08：收盤相對 60 日均線偏離 > k×標準差；還原收盤價缺 → `NOT_EVALUABLE`；預設 k=2、P3
- [ ] R09：重大訊息分類命中 `announcement_categories.yaml` 中的類別；P0/P1 依類別設定；初始清單（決議）：P0=減資、重大訂單取消、財測大幅下修、重大訴訟、經營權變動；P1=現金增資、處分/取得重大資產、背書保證異常
- [ ] R10：同 `(metric, period)` 的 T2 提案 Claim 與 VERIFIED T0 Claim 差異 > 容差（預設比率 1%）；允許讀取 PROPOSED 的 T2 Claim；命中即表示 T2 來源可能有誤或定義不同，Signal 帶 cause 提示（`definition|period|source_error|unknown` 由 T-304 分類器判定）；P1
- [ ] 測試：每規則 ≥ 5 案例（觸發/不觸發/臨界/缺資料 NOT_EVALUABLE）；dedup_key 穩定性；閾值覆寫
- [ ] `[暫定]` 閾值待 T-306 校準後由使用者核可，寫入 rules.yaml 新版本
- [ ] 驗收：以 T-306 植入異常資料集，規則召回率 100%（負例不觸發）

## 備註
規格：RESEARCH_LOOP §3、PHASE3 T-301。依賴關係：R07→T-108 籌碼資料；R08→T-008 還原權值價格；R09→T-109 分類 Claim；R10→T-102 擷取的 T2 提案 Claim。閾值變更屬人工閘門事項（RESEARCH_LOOP §13）。