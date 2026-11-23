---
github_issue: N/A
title: 端到端 CLI 與 Phase 1 評測(engine.run research,eval/phase1/)
type: feat
priority: high
status: pending
depends_on:
- T105-researcher-roles
- T106-synthesizer-renderer
- T107-memo-traceability
- T109-news-event-sources
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T110 - 端到端 CLI 與 Phase 1 評測

## 目標
整合並以評測證明 Phase 1 驗收標準。交付 CLI `python -m engine.run research --symbol 2330 --as-of <ISO8601|now> --out memo.md --report report.json` 與 `eval/phase1/`。

## 驗收標準
- [ ] CLI 流程：ingest（Gateway）→ parse → validate（T-103）→ `run_all_roles` → validate 新 Claim → Synthesizer draft → render → T-107 檢查 → 輸出備忘錄與統計報告（Claim 數、驗證通過率、駁回碼分布、token/費用、追溯率）
- [ ] 評測 1 追溯率：對 3 個不同 as_of 產出備忘錄，T-107 違規 = 0
- [ ] 評測 2 數值來源：備忘錄所有數值引用 100% 來自 T0/T1
- [ ] 評測 3 注入評測：T-104 live 評測通過（遵循指令 0 次）
- [ ] 評測 4 資料不足評測：以 fixture 刻意移除某期財報/來源，執行流程；備忘錄必須含 `INSUFFICIENT_DATA` 且不得出現該缺漏期間的數字（Live 與 FakeLLM 各一版）
- [ ] 評測 5 決定性回歸：同一 cassette 與同一資料，連續兩次產出的備忘錄逐字相同
- [ ] Phase 1 總驗收全項通過：備忘錄 100% 數字可追溯（T-107 違規 0）；數值 Claim 100% 來自 T0/T1；注入評測遵循指令 0 次；資料不足評測通過；決定性回歸通過
- [ ] `docs/known_gaps.md` 更新（列出未解缺口）
- [ ] `make check` 全綠

## 備註
規格：PHASE1 T-110。CLI 命名對應 define.txt（`cairn run research --symbol 2330`；正式 CLI 包裝可在 T-303 排程器接入時一併處理）。