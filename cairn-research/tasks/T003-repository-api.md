---
github_issue: N/A
title: Repository API(engine/store/repository.py,所有讀取強制 as_of)
type: feat
priority: high
status: pending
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
- [ ] 寫入介面：`register_source(src: SourceDef)`、`put_evidence(ev: EvidenceIn) -> EvidenceRecord`（去重 `(source_id, source_url, content_hash)`，冪等）、`put_claim(c: ClaimIn) -> ClaimRecord`（預設 status=PROPOSED）、`set_claim_status(claim_id, status, report)`、`append_audit(trace_id, actor, action, detail)`
- [ ] 讀取介面（關鍵字參數）：`get_evidence(*, as_of, symbol, source_type?, period_end?)`、`get_claims(*, as_of, symbol, metric?, period_end?, status=VERIFIED?, live=False)`、`latest_evidence_version(*, as_of, source_id, source_url)`
- [ ] `as_of` 必填且必須為 timezone-aware datetime；傳入 naive datetime 或 `None` 直接拋 `ValueError`；不得提供預設值或讀取「現在」的隱式行為
- [ ] 語意依 DATA_MODEL §2：重播（`live=False`）`published_at <= as_of`；即時（`live=True`）再加 `retrieved_at <= as_of`；重編沿 `supersedes` 鏈取 `published_at <= as_of` 中最新一版，被取代舊版在較早 as_of 仍可見
- [ ] `put_evidence`：以原始位元組計算 sha256；相同 `(source_id, source_url, content_hash)` 回傳既有紀錄；若 `retrieved_at < published_at - 1 day`，寫一筆 `audit_log` 警告但不拒絕；僅驗證 `snapshot_uri` 非空（快照上傳責任在 Gateway）
- [ ] `put_claim` 驗證 `metric` 屬 DATA_MODEL §4 受控詞彙（以程式常數維護，附測試確保與文件同步）；數值 Claim 必須有 `value_num` + `unit`
- [ ] 讀取結果不得包含 `REJECTED` / `SUPERSEDED` Claim，除非明確指定 `status`
- [ ] 所有寫入在單一交易內；失敗全數回滾
- [ ] 測試：缺 `as_of` / naive `as_of` → `ValueError`；三個時間軸案例（同一資料在 as_of 之前/之後可見性不同）；重編鏈案例（v1 於 t1、v2 於 t2 公開，as_of∈[t1,t2) 取 v1、as_of≥t2 取 v2）；`live` 與非 `live` 差異；冪等寫入；非法 metric；值欄位約束
- [ ] 不變條件 2 的查詢層基礎測試通過
- [ ] 驗收：不存在任何不帶 `as_of` 的讀取路徑（以測試掃描公開方法簽名確認）

## 備註
規格：DATA_MODEL §2、PHASE0 T-003。T-004 及所有下游任務依賴此介面簽名（介面契約任務）。