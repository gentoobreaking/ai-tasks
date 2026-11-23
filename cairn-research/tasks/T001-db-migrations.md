---
github_issue: N/A
title: DB migrations 與來源種子資料(db/migrations/,依 DATA_MODEL §3)
type: chore
priority: high
status: pending
depends_on:
- T000-project-skeleton
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T001 - DB migrations 與來源種子資料

## 目標
依 DATA_MODEL.md §3 建立完整 schema：純 SQL 檔 + 簡單 runner，可重複執行。交付 `db/migrations/0001_init_types.sql`、`0002_core_tables.sql`、`0003_thesis_tables.sql`、`0004_ops_tables.sql`、`0005_seed_sources.sql` 與 migration runner + `make migrate`。

## 驗收標準
- [ ] `0001_init_types.sql`：五個 enum（source_tier / claim_status / extraction_method / thesis_state / confidence）值與規格逐字一致
- [ ] `0002_core_tables.sql`：`source`、`evidence`、`claim` 三表，含 DATA_MODEL §3 所有欄位、型別、預設值與唯一索引；`claim` 的 `claim_value_chk` 保留（數值 Claim 須 value_num+unit，或定性須 value_text）
- [ ] `0003_thesis_tables.sql`：`thesis`、`thesis_version`、`thesis_claim_link`、`contradiction`
- [ ] `0004_ops_tables.sql`：`research_task`、`research_version`、`prediction`、`audit_log`
- [ ] `0005_seed_sources.sql`：`twse_openapi`(T0)、`tpex_openapi`(T0)、`mops_financials`(T0)、`mops_monthly_revenue`(T0)、`mops_announcements`(T1)、`manual_import`（預設 T3，通過條件後才可升級）；`license_note` 先寫 `TODO: verify`，由 T-005/T-006 實測後更新
- [ ] 補上規格未明列但必要的 index：`evidence(symbol, published_at)`、`evidence(source_id, period_end)`、`claim(symbol, metric, period_end)`、`claim(evidence_id)`、`claim(status)`
- [ ] `evidence` 的 `CHECK (retrieved_at >= published_at - interval '1 day')` 不放進 DDL；改由 Repository 層檢查並寫 `audit_log` 警告（此決定記入 PR 說明）
- [ ] migration runner 附 `schema_migrations` 紀錄表，已套用的 migration 不重跑；`make migrate` 可用
- [ ] 測試（integration）：空 DB 執行全部 migration 成功；重跑不報錯；每個 CHECK/FK/UNIQUE 至少一個違反案例被拒絕；enum 值與規格一致
- [ ] 驗收：`make migrate && make test` 通過；PR 附 schema dump 或 `\d+` 輸出

## 備註
規格：DATA_MODEL §3、PHASE0 T-001。發現規格自身錯誤（FK 順序、缺 index）時：修正 DDL、在 PR 說明列出差異與理由、同步更新 DATA_MODEL.md，不得靜默偏離。