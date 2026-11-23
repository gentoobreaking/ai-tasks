# docs/conventions.md — 財報資料處理慣例（PHASE0 T-007）

> 本文件是 parser/指標/Agent 共用的單一真相來源。所有慣例變更必須更新此文件與
> `engine/store/models.py` 的受控詞彙，並以測試保证同步。

## 1. 金額單位：一律 TWD 整數

- 來源揭露單位（元 / 仟元 / 百萬元）由 parser 辨識，經 `engine/parsers/units.py`
  統一換算為 `unit='TWD'` 的整數（Decimal 計算）。
- **換算結果必須為整數**，否則視為解析錯誤並拒絕入庫（不得四捨五入）。
- `TWD_thousand` / `TWD_million` 不得出現在任何 Claim 的 `unit`。
- **例外（每股金額）**：`eps` 為每股金額，保留小數（`unit='TWD'`、
  `value_num=Decimal`）；整數慣例只適用於絕對金額。EPS 亦不得以累計相減推算。

## 2. 單季還原（流量項目）

適用：綜合損益表、現金流量表的流量科目。

| 目標季 | 還原式 |
|---|---|
| Q1 | `cum(Q1)`（無被減項） |
| Q2 | `cum(Q2) − cum(Q1)` |
| Q3 | `cum(Q3) − cum(Q2)` |
| Q4 | `cum(Q4) − cum(Q3)` |

- 來源**已揭露單季欄位**時直接採用（優先於相減），`basis.value_type=single_quarter_disclosed`。
- 相減還原記 `basis.value_type=single_quarter_derived` 與
  `span_ref.derivation`（kind=formula/minuend_span/subtrahend_span/evidence_ids）。
- 被減項若來自不同 Evidence（跨版本），`derivation.cross_evidence=true` 並記錄兩個
  evidence_id；下游（T-010 重播）依此檢查版本一致性。
- 缺任一前期資料 → 輸出 `value_text='INSUFFICIENT_DATA'` 的 Claim，
  `basis.missing` 列出缺少項目，**不得以估算補齊**。

## 3. 時點項目（資產負債表）

應收帳款、存貨、權益總計等**不做相減**，直接取季末時點值
（`basis.value_type=point`，period_start=period_end=季末）。

## 4. 民國年與期間

- 民國年 + 1911 = 西元年；季別期間起訖日集中於 `engine/parsers/calendar_tw.py`。
- Claim 的 `period_start/period_end` 一律西元、含日（單季：季初–季末；
  時點：季末–季末；月營收：月初–月末）。

## 5. 月營收

- 產出 `revenue_monthly` Claim：**當月**一筆（period=該月），**去年同月**一筆
  （period=去年同月，`basis.source_field='營業收入-去年當月營收'`）。
- 上月、累計、去年累計等參考值記於 `basis.reference`，不另立 Claim。
- `published_at` 依 T-004：次月 10 日前，保守以較晚時間估計並標記
  （`meta.published_at_estimated`）；來源有實際公告時間則用之。

## 6. 合併與個體

- `basis.consolidated` 必填；同一 symbol 的 Claim 與還原過程**不得混用**合併與個體
  報表（parser 遇到混用作業直接拒絕）。

## 7. 重編（restatement）

- 同一公司與期間出現新版本 → 新 Evidence 的 `supersedes` 指向舊版；新 Claim 由新
  Evidence 產生。
- 舊 Claim 由 `engine/store/supersede.py:mark_superseded_claims` 標 `SUPERSEDED`
  （DB trigger 僅允許 `VERIFIED → SUPERSEDED`）。
- Phase 0 只實作標記函式；自動觸發屬 Phase 1+（LLM 流程）。

## 8. 追溯（span_ref 與 basis）

- `span_ref`：`statement`、`subject_label`、`row_index`、`column_label`、`column_key`、
  `raw_value`（原始字串）、`source_format`；衍生 Claim 另含 `derivation`（含兩個來源
  span）。供日後 Span match 驗證。
- `basis`：`evidence_id`、`consolidated`、`statement`、`fiscal_year`、`season`、
  `source_unit`、`source_format`，衍生時另含 `derivation`；缺資料時含 `missing`/`reason`。
- `extraction_method='parser'`；`proposed_by='parser:<name>@<version>'`
  （目前 `<name>=financials|monthly_revenue`，`<version>=1.0.0`）。

## 9. 現金流量符號慣例

現金流量項目保留來源符號：流出為負（例：`取得不動產、廠房及設備` 為負值）。
T-008 的 `free_cash_flow = operating_cash_flow + capex`（capex 為負即為相減）。

## 10. 受控詞彙擴展紀錄

- 2026-11-23（T-007）：新增 `gross_profit`、`operating_profit`、`total_equity`
  三個原始值 metric（T-008 毛利率/營業利益率/ROE/PB 所需 Claim 輸入）。
  原始值由 parser（T-007）產出，比率由 T-008 計算，職責不重疊。
## 11. Metrics Engine 口徑（PHASE0 T-008）

### 11.1 期末 vs 平均口徑（AR/INV 天數）
**固定採用「期末口徑」**——直接以期末時點值（應收帳款 / 存貨）除以該期間
營收（或營業成本），不做期初/期末平均。理由：
- T-007 parser 只產出時點值 Claim（`basis.value_type=point`，period_start=period_end=季末），
  沒有前期值可用；無法構造平均。
- 想用平均需另一套 parser 產出期初值，屬 Phase 1+ 工作。

**公式**：
- `ar_days = accounts_receivable / revenue * 365`
- `inventory_days = inventory / cost_of_goods_sold * 365`

> 注意：結果天數與傳入 `revenue`/`cogs` 的**期間長度對應**。若傳入的是單季營收，
> 結果就是「季度內天數」；年化需由呼叫端決定（TTM 或 annualize ×4），
> Metrics Engine **不猜測期間長度**，只做單一除法。呼叫端（T-301、Phase 2）
> 負責選擇期間口徑。

### 11.2 COGS 推導
`cost_of_goods_sold` 不在受控詞彙（擴詞彙需 schema 變更）。T-008 實作：
- 有提供 `cost_of_goods_sold` Claim → 直接使用
- 否則由 `revenue - gross_profit` 推導（兩者皆為 T-007 原始值 Claim）
- 推導結果 ≤ 0 → UNDEFINED

### 11.3 容差規則
集中於 `engine/metrics/tolerances.yaml`（版本 `1.0.0`）：
- 比率類：絕對誤差 ≤ 1e-6
- 金額類：精確相等

呼叫 `Tolerances.load()` 取得物件，用 `.matches(metric, actual, expected)` 比對。

### 11.4 衍生指標的落地方式（T-008 指令 3）
**選擇：僅作為 Metrics 輸出並保存輸入清單**（`MetricResult.input_claim_ids`），
**不寫回 Claim 表**。

理由：
1. 不需要 migration（`extraction_method` 只有 parser/llm/manual，新增 `computed` 需
   migration + DATA_MODEL.md 變更）。
2. 不會污染 append-only 的 claim 表（DB trigger 僅允許 VERIFIED→SUPERSEDED）。
3. 不變條件 3：「memo 數字能追溯到 VERIFIED Claim 或 Metrics Engine 輸出（含輸入
   Claim 清單）」——輸出已含 `input_claim_ids` 即滿足追溯要求。
4. Phase 2 若需要落地再評估是否引入 `computed` extraction_method。

## 12. 已知缺口參照
見 `docs/known_gaps.md` §Phase 0。
