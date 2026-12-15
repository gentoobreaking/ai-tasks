# 2330 Golden Dataset 填寫指引（PHASE1 T-009）

本文件說明使用者如何從官方財報/MOPS 逐項抄錄並填寫 `engine/eval/golden/2330/golden_2330.yaml`。

## 原則

1. **程序抄錄**：所有 `value` 欄位必須由程序從官方來源抄錄後填入（PHASE0 附錄 A）。
2. **來源必須是官方**：TWSE OpenAPI (`t187ap05_L` 月營收、`t187ap06_L_ci` 綜合損益表)、MOPS 官方財報。不得使用 FinMind、Goodinfo、鉅亨網等第三方鏡像（PHASE0 附錄 C）。
3. **數值精確**：金額以「新台幣整數」為單位（TWD，不含小數）；比率（毛利率等）以小數表示（如 0.35 代表 35%）。
4. **period 欄位**：使用 `YYYY-MM-DD`（該季/該月的期末日期），與 DB 中 Claim 的 `period_end` 對齊。
5. **basis 欄位**：`consolidated` 為合併報表、`cumulative` 為累計口徑。單季營收 `cumulative: false`；若填寫累計營收則 `cumulative: true`。

## 填寫步驟

1. 開啟 `engine/eval/golden/2330/golden_2330.yaml`。
2. 逐條對照官方財報，將數值填入對應 `value` 欄位。
3. 填寫 `source_ref.locator`（頁面/欄位位置，方便日後追溯）。
4. 填寫 `verified_by`（填寫人）與 `verified_on`（填寫日期）。
5. 儲存後執行 `uv run pytest tests/integration/test_golden.py`，確認所有有值的條目全數通過（誤差 0）。

## 建議涵蓋清單（≥ 40 條）

yaml 已預設 56 條建議條目，涵蓋：

| 類別 | 指標 | 期間建議 | 條數 |
|------|------|----------|------|
| 月營收 | `revenue_monthly` | 2024 全年、2025 全年、2026 01–06 月 | 30 |
| 各季單季營收 | `revenue_quarterly_single` | 2024–2026 Q1–Q2（2026 視資料而定） | 10 |
| 毛利率 | `gross_margin` | 2024–2025 全年 | 8 |
| 淨利 | `net_income` | 2024–2025 全年 | 8 |

建議補充（視官方資料可得性）：
- 單季 EPS（`eps`）：近 4–8 季
- 期末應收帳款（`accounts_receivable`）：近 4–8 季
- 期末存貨（`inventory`）：近 4–8 季
- 營業現金流（`operating_cash_flow`）：近 4–8 季
- 至少一次重編案例（同一期間出現 v2 財報）
- 至少一次 Q4（民國年與累計還原的邊界季度）

## 驗收狀態

- 在使用者完成填寫前，T-009 驗收狀態標為「待使用者提供 golden 值」，**不得宣稱通過**。
- 使用者填寫後（建議 ≥ 40 條），執行 `tests/integration/test_golden.py`，全數通過、誤差 0，即視為驗收通過。
- PR 說明與終端輸出須明確列出：已填寫條目數 / 總數。

## yaml schema 參考

```yaml
entries:
  - id: g-001
    metric: revenue_monthly
    period: "2024-01-31"
    basis: {consolidated: true, cumulative: false}
    value: 123456789000      # ← 由使用者填入，null 表示尚待填寫
    unit: TWD
    source_ref:
      url: https://openapi.twse.com.tw/v1/opendata/t187ap05_L
      locator: 2024年1月 營業收入-當月營收
    verified_by: "David"
    verified_on: "2026-11-24"
```
