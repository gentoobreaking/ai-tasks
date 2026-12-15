---
github_issue: N/A
title: 每日排程、事件觸發與警示通知(Control Plane TS)
type: feat
priority: low
status: done
depends_on:
- T303-budget-queue-stops
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-27
blocked_on:
- "Phase 3 總驗收通過（PHASE3_TASKS.md T-307 全項達成）→ 已滿足 (2026-11-27)"
- "Phase 4 詳細規格補齊（docs/PHASE4_TASKS.md v0.1 已存在，決議記錄 2026-11-24 解除此條件）→ 已滿足 (2026-11-27)"
---

# T401 - 排程與事件觸發

> ⛔ 本任務受外部條件約束：blocked_on 全數滿足前不得開工。排程器挑到時應先逐項驗條件，未滿足則跳過並記錄原因。

## 目標
持續監控的第一步：每日排程、事件觸發、警示（Thesis 變化、P0 事件）。功能設計預先定義如下，解鎖即可開工。

## 驗收標準
- [ ] 每日排程（收盤後）與每週排程：驅動 `engine.run daily` / `run_cycle`；排程設定檔版本化
- [ ] 事件觸發：新公告、月營收、財報、法說會、重大新聞 → 針對事件建立研究任務（trigger: event）
- [ ] 警示（ARCHITECTURE §9）：Gateway 來源失敗、格式變更、預算超限、P0 任務產生、Thesis 進入 INVALIDATED、SUPPORTED→CHALLENGED 由 P0 事件觸發
- [ ] 警示通道經 T-305 的 `Notifier` 推播
- [ ] 驗收：連續 30 個交易日穩定運行，單股單日成本在預算內

## 備註
規格：IMPLEMENTATION_PLAN.md §Phase 4（每日排程、事件觸發、警示）、ARCHITECTURE §9、RESEARCH_LOOP §1（三種觸發）。「連續 30 個交易日」為跨任務的時間性驗收，與 T-402/T-403 共同承擔 Phase 4 總驗收。
