---
github_issue: N/A
title: Append-only triggers 與 hash chain 驗證工具(engine/store/hashchain.py)
type: feat
priority: high
status: done
depends_on:
- T001-db-migrations
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T002 - Append-only triggers 與 hash chain

## 目標
資料庫層強制不可變，並提供雜湊鏈驗證工具。交付 `db/migrations/0006_append_only.sql` 與 `engine/store/hashchain.py`（CLI：`python -m engine.store.hashchain verify`）。

## 驗收標準
- [x] `evidence`、`thesis_version`、`research_version`、`audit_log`、`thesis_claim_link` 以 `BEFORE UPDATE OR DELETE` trigger 拋例外，禁止 UPDATE/DELETE
- [x] `claim` 僅允許更新 `status` 與 `validator_report`；status 轉換限於 `PROPOSED→VERIFIED|REJECTED|INSUFFICIENT_DATA`、`VERIFIED→SUPERSEDED`；其餘欄位變更、其他轉換、DELETE 一律拒絕
- [x] `prediction` 僅允許更新 `realized`、`scored_at`，且只能由 NULL 設為非 NULL 一次
- [x] `thesis_version` / `research_version` hash chain：`row_hash = sha256(canonical_json(row_without_row_hash) || prev_hash)`；canonical_json 為鍵排序、UTF-8、無多餘空白、`Decimal`/時間以固定字串格式；同一 `thesis_id`（或 `symbol`）內 `prev_hash` 必須等於前一版本 `row_hash`，第一版 `prev_hash IS NULL`；由 Repository 計算並寫入，DB trigger 再驗證一致性
- [x] `hashchain verify`：遍歷所有鏈、重算並比對，輸出第一個斷裂位置且 exit code 非零
- [x] 測試：對每張受保護表嘗試 UPDATE/DELETE → 失敗；`claim` 合法與非法 status 轉換；手動以超級使用者繞過 trigger 竄改一列後，`verify` 能偵測並指出位置
- [x] 不變條件 5（thesis_version 雜湊鏈完整）測試通過
- [x] 文件註明維運處理方式：備份還原、緊急修正只能以新版本補正，不可改舊列

## 備註
規格：DATA_MODEL §3 append-only 段落、PHASE0 T-002。T-003 的寫入路徑依賴本任務的 hash 計算約定（Repository 負責計算 row_hash）。
**PR 說明（commit 44a7578）——實作要點：**
- `0006_append_only.sql`：保護 evidence/thesis_version/research_version/audit_log/thesis_claim_link 的 UPDATE+DELETE；claim 僅允許 status+validator_report 且轉換限 PROPOSED→VERIFIED|REJECTED|INSUFFICIENT_DATA、VERIFIED→SUPERSEDED（同 status 視為冪等更新，已於 trigger 註記）；prediction 僅 realized/scored_at 各一次 NULL→非 NULL。
- 鏈結 trigger 分為 thesis_version / research_version 兩個函式（plpgsql 的 IF 分支延遲求值；共用函式會因 CASE 預先解析不存在的欄位而失敗）。
- `engine/store/hashchain.py`：canonical_json（鍵排序/UTF-8/Decimal 與時間固定格式）、compute_row_hash（canonical 部分**不含 row_hash 也不含 prev_hash**，prev_hash 以尾端串接——此為本專案慣例，備忘於模組 docstring）、verify（重算全鏈、回報第一個斷裂位置）、CLI `verify` 非零 exit。
- 測試：受保護表 UPDATE/DELETE 全拒、claim 合法/非法轉換與欄位變更、prediction 結算一次、鏈結三種非法（prev_hash 錯/孤兒版/第一版非 NULL）、超級使用者以 session_replication_role 繞過 trigger 竄改後 verify 偵測並指出位置、不變條件 5、CLI 結束碼 0/1。
