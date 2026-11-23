---
github_issue: N/A
title: 規則校準、植入測試資料集與 Planner 評分表(eval/phase3/)
type: test
priority: medium
status: pending
depends_on:
- T301-anomaly-rules
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T306 - 規則校準、測試資料集與評分表

## 目標
以 2330 近 5 年資料校準規則閾值 + 三套植入評測集 + Planner 評分表 + 壓力測試。交付 `eval/phase3/anomalies/`、`eval/phase3/contradictions/`、`eval/phase3/planner_rating.csv`、calibration 報告腳本。

## 驗收標準
- [ ] A. 規則校準：以 2330 近 5 年資料，在每個季度/月/日的歷史 as_of 重播 R01–R10（僅確定性部分），輸出 `calibration_report`（每條規則的觸發次數、觸發日期、觸發當時的指標值）
- [ ] 校準目標 [暫定]：每條 P1 規則平均每年觸發 ≤ 3 次；超出者調整閾值；調整由使用者核可，寫入 `rules.yaml` 新版本並附校準報告
- [ ] 明確註明：此為閾值校準，不是回測預測力，不得宣稱規則具有預測效果
- [ ] B. 植入異常資料集 `eval/phase3/anomalies/`：合成但結構真實的財務序列（明確標註 synthetic），每條規則 ≥ 3 個植入案例（含臨界案例與不應觸發的近似案例），附預期 Signal 清單
- [ ] C. 植入矛盾資料集 `eval/phase3/contradictions/`（10 組）：#1–2 合併 vs 個體口徑 → definition；#3 累計 vs 單季 → definition；#4 期間錯位（季別標示錯）→ period；#5 財報重編前後 → restatement；#6 T2 新聞數字錯誤 → source_error；#7 單位錯誤（千元 vs 元）→ definition；#8–9 定性矛盾（管理層樂觀 vs 供應鏈延後拉貨；營收成長 vs 同業下修）→ unknown → real_divergence；#10 無矛盾的近似案例（負例）→ 不得觸發
- [ ] D. Planner 評分表 `eval/phase3/planner_rating.csv`：使用者對每個 Planner 產出的任務以 1–5 分評四項（具體性、可驗證性（所需證據取得得到）、與 Signal/Gap 的相關性、新穎性（非重複或常識））；通過標準：平均 ≥ 4 且「每項 ≥ 4 分」的任務比例 ≥ 70%；評分以 ≥ 20 個任務為樣本
- [ ] E. 壓力測試腳本：失控迴圈、預算耗盡、大量 Signal（一天 50 個）、Evidence 洪水、LLM 輸出全部不合 schema、Bot 離線
- [ ] 校準結果回寫 `rules.yaml` 與 RESEARCH_LOOP.md（排序權重係數由 T-302 更新）

## 備註
規格：PHASE3 T-306。合成資料一律標註 synthetic，不冒充真實公司數字（全域規則）。使用者核可項：P1 規則閾值調整、R09 類別與嚴重度清單（決議已採建議清單，仍需 T-306 校準後確認）。