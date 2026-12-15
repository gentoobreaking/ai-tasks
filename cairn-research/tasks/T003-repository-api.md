---
github_issue: N/A
title: Repository API(engine/store/repository.py,所有讀取強制 as_of)
type: feat
priority: high
status: done
depends_on:
- T001-db-migrations
assignee: "Step 5"
created: 2026-11-22
updated: 2026-11-22
---

# T003 - Repository API

## 目標
所有讀寫的唯一入口；所有讀取強制 `as_of`。交付 `engine/store/repository.py`、`engine/store/models.py`（dataclass/pydantic 模型）。介面簽名如下游任務契約固定（語意不可變）。

## 驗收標準
- [x] 寫入介面：`register_source(src: SourceDef)`、`put_evidence(ev: EvidenceIn) -> EvidenceRecord`（去重 `(source_id, source_url, content_hash)`，冪等）、`put_claim(c: ClaimIn) -> ClaimRecord`（預設 status=PROPOSED）、`set_claim_status(claim_id, status, report)`、`append_audit(trace_id, actor, action, detail)`
- [x] 讀取介面（關鍵字參數）：`get_evidence(*, as_of, symbol, source_type?, period_end?)`、`get_claims(*, as_of, symbol, metric?, period_end?, status=VERIFIED?, live=False)`、`latest_evidence_version(*, as_of, source_id, source_url)`
- [x] `as_of` 必填且必須為 timezone-aware datetime；傳入 naive datetime 或 `None` 直接拋 `ValueError`；不得提供預設值或讀取「現在」的隱式行為
- [x] 語意依 DATA_MODEL §2：重播（`live=False`）`published_at <= as_of`；即時（`live=True`）再加 `retrieved_at <= as_of`；重編沿 `supersedes` 鏈取 `published_at <= as_of` 中最新一版，被取代舊版在較早 as_of 仍可見
- [x] `put_evidence`：以原始位元組計算 sha256；相同 `(source_id, source_url, content_hash)` 回傳既有紀錄；若 `retrieved_at < published_at - 1 day`，寫一筆 `audit_log` 警告但不拒絕；僅驗證 `snapshot_uri` 非空（快照上傳責任在 Gateway）
- [x] `put_claim` 驗證 `metric` 屬 DATA_MODEL §4 受控詞彙（以程式常數維護，附測試確保與文件同步）；數值 Claim 必須有 `value_num` + `unit`
- [x] 讀取結果不得包含 `REJECTED` / `SUPERSEDED` Claim，除非明確指定 `status`
- [x] 所有寫入在單一交易內；失敗全數回滾
- [x] 測試：缺 `as_of` / naive `as_of` → `ValueError`；三個時間軸案例（同一資料在 as_of 之前/之後可見性不同）；重編鏈案例（v1 於 t1、v2 於 t2 公開，as_of∈[t1,t2) 取 v1、as_of≥t2 取 v2）；`live` 與非 `live` 差異；冪等寫入；非法 metric；值欄位約束
- [x] 不變條件 2 的查詢層基礎測試通過
- [x] 驗收：不存在任何不帶 `as_of` 的讀取路徑（以測試掃描公開方法簽名確認）

## 備註
規格：DATA_MODEL §2、PHASE0 T-003。T-004 及所有下游任務依賴此介面簽名（介面契約任務）。
**PR 說明（commit ff6b063）——實作要點：**
- `engine/store/models.py`：pydantic 模型（SourceDef/EvidenceIn/ClaimIn/EvidenceRecord/ClaimRecord）；DATA_MODEL §4 受控詞彙以 frozenset 常數維護，put_claim 雙重驗證（pydantic validator + 顯式檢查）。
- `engine/store/repository.py`：`Repository(conn_or_dsn)` 支援自持連線或注入連線（巢穴交易時 conn.transaction() 自動轉 savepoint）；讀取一律 keyword-only 且 as_of 無預設值，naive/None → ValueError；重編以 `NOT EXISTS(supersedes 鏈且 published<=as_of)` + `DISTINCT ON (source_id, source_url) ... published_at DESC` 實作，被取代舊版在較早 as_of 仍可見。
- put_evidence 冪等去重 (source_id, source_url, content_hash)；retrieved_at < published_at − 1 天 → audit_log 警告不拒絕（T-001 決議）。
- get_claims 預設只回 VERIFIED；顯式 status=None 才回全部（含 REJECTED/SUPERSEDED）。
- `no_read_without_as_of()` 供簽名掃描測試（KEYWORD_ONLY 且無預設值），測試斷言為空。
- 回傳記錄以欄位順序對映（_to_evidence_record/_to_claim_record），未依賴 ORM。
