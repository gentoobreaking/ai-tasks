---
github_issue: N/A
title: 重編與 as_of 重播測試(前視違規=0,tests/integration/)
type: test
priority: high
status: pending
depends_on:
- T003-repository-api
- T007-financials-parser
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T010 - 重編與 as_of 重播測試

## 目標
驗證雙時間軸與重編邏輯正確，無前視。建立 `tests/integration/test_restatement_replay.py` 與可重用的 `engine/eval/replay.py` 基礎（Phase 2 T-203 擴充）。

## 驗收標準
- [ ] 重編基本案例：同期財報 v1 於 t1 公開、v2 於 t2 公開（`supersedes=v1`）——as_of < t1 → 無資料；t1 ≤ as_of < t2 → v1 與由其導出的 Claim/Metrics；as_of ≥ t2 → v2 與其導出結果
- [ ] v1 Claim 為 `SUPERSEDED` 時，以 as_of 讀取較早時間點仍可見 v1（驗證「狀態」不污染歷史視角；若現行設計做不到，在 PR 提出並修正設計與 DATA_MODEL.md）
- [ ] 單季還原跨版本：Q3 單季 = 前三季(v2) − 上半年(v1)，應被判定為口徑不一致 → 輸出 `INSUFFICIENT_DATA` 或強制使用同版本口徑；預期行為寫入測試與 docs
- [ ] 前視偵測：刻意建立 `published_at` 晚於 as_of 的 Claim 並嘗試被 Metrics 使用 → 必須被擋下（`TemporalViolation`）；實作 `check_temporal(claims, as_of)` 函式並測試
- [ ] 月營收 `published_at` 保守估計不造成前視：as_of 在實際公告前（但在期間結束後）時，該月營收不可見
- [ ] 取得時間 vs 公開時間：`retrieved_at` 晚於 `published_at` 的資料，在 `live=True` 與 `live=False` 下的可見性差異
- [ ] 以 Phase 0 全流程對 2330 任選 3 個歷史 as_of 重播，輸出各 as_of 可見資料清單，斷言前視違規 = 0（以 `check_temporal` 掃描）
- [ ] 合成 fixture 明確標註為 synthetic，不冒充真實公司數字
- [ ] 不變條件 1、2、5 的整合測試通過

## 備註
規格：PHASE0 T-010、DATA_MODEL §2/§6。本任務是 Phase 0 總驗收的前視防線；T-203 將擴充 replay 至 thesis/versions 全鏈掃描。