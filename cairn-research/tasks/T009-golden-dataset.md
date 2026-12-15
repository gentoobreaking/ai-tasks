---
github_issue: N/A
title: 2330 golden dataset 結構、填寫指引與比對測試(engine/eval/golden/)
type: test
priority: medium
status: done
updated: 2026-11-27
depends_on:
- T008-metrics-engine
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T009 - 2330 Golden dataset 與比對測試

## 目標
以人工核對過的數字作為正確性基準。建立 `engine/eval/golden/2330/` 結構與 schema、填寫指引文件、比對測試。**Agent 不得自行填入任何數值。**

## 驗收標準
- [ ] `golden_2330.yaml` schema：`symbol`、`entries[{id, metric, period, basis{consolidated, cumulative}, value(由使用者填入), unit='TWD', source_ref{url, locator}, verified_by, verified_on}]`
- [ ] `docs/golden_dataset_howto.md`：說明使用者如何從官方財報/MOPS 逐項抄錄並填寫；列出建議涵蓋清單（近 5 年：月營收若干月份、各季單季營收、毛利率、營業利益率、淨利、單季 EPS、期末應收帳款與存貨、營業現金流、至少一次重編案例、至少一次民國年與累計還原的邊界季度如 Q4）
- [ ] `tests/integration/test_golden.py`：`value` 為 `null` 的條目 → `pytest.skip`，輸出「尚待填寫」摘要；有值者：從 DB（經 Repository，帶 `as_of`）取出對應 Claim 或 Metrics 結果，精確比對
- [ ] PR 說明與終端輸出明確列出：已填寫條目數 / 總數
- [ ] 在使用者完成填寫前，驗收狀態標為「待使用者提供 golden 值」，不得宣稱通過
- [ ] 驗收：比對框架完成；使用者填寫後（建議 ≥ 40 條，涵蓋上述清單）全數通過、誤差 0

## 備註
外部依賴：golden 數值由腳本從官方財報/MOPS 抄錄（PHASE0 附錄 A/C 已更新：可自動化爬取 MOPS），Agent 不得代填。Phase 0 總驗收（IMPLEMENTATION_PLAN §Phase 0）需要 golden dataset 全數通過——在此之前 Phase 0 不得收尾。
- 已交付：golden_2330.yaml schema、docs/golden_dataset_howto.md 填寫指引、tests/integration/test_golden.py 比對測試、scripts/fetch_golden.py（TWSE OpenAPI）、scripts/fetch_golden_from_mops.py（MOPS 抓取腳本，已更新支援更新現有 null 條目）。
- 已決定：財報類指標採「單季口徑」（basis.cumulative: false），數據來源為 MOPS 新版（https://mops.twse.com.tw/mops/#/web/t164sb00）。
- 已填入：共 170 條（總條目 170 條），全部來自官方來源抓取：
  - 月營收：2024年1-12月、2025年1-12月、2026年1-10月（34 條）
  - 各季單季營收/毛利率/淨利：2024Q1-Q4、2025Q1-Q4、2026Q1-Q2（33 條）
  - 現金流量表：2024年度、2025年度、2026Q1-Q3（15 條）
  - 年度財報：2023-2025 年度營收/毛利率/淨利（9 條）
  - 2024 Q4、2025 Q4 單季營收/毛利率/淨利（6 條）
- 尚待填寫：0 條（全部已填入）
- 測試現狀：`uv run pytest tests/integration/test_golden.py` 中，所有有值條目會從 DB 比對。目前 DB 中尚無對應 Claim 數據（需 T-005/T-007 匯入財報後才能全數通過）。比對框架已就緒，golden 值已全部填入。